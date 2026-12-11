---
title: "[Quant] 2-Bit KV Cache 残差量化笔记：从 Pre-RoPE 聚类到算子落地"
slug: 2bit-kv-cache-quantization
description: "梳理 2-bit KV Cache 量化从通道隔离（KIVI）到 Pre-RoPE 在线 k-means 残差平滑（Quant VideoGen）的演进脉络、张量手算推演与流式分块设计。"
date: 2026-12-10T17:00:00+08:00
draft: false
categories:
    - Infra
    - Quant
tags:
    - Infra
    - Quant
    - KV Cache
    - K-Means
    - RoPE
math: true
---

在长上下文 LLM、多模态理解以及自回归长视频生成的推理中，KV Cache 的显存膨胀和 HBM 访存带宽往往是卡住吞吐与序列长度上限的瓶颈。把传统的 `FP16/BF16` KV Cache 压到 **2-bit（INT2）**，理论上能砍掉 80% 以上的显存占用与访存流量。

但 2-bit 的离散分辨率实在太低，直接量化几乎必崩。这篇笔记把 2-bit KV Cache 量化的演进路线顺一遍，重点拆解 **Pre-RoPE 在线 $k$-means 减质心 + 2-bit 残差量化** 的几何原因、完整 Tensor Shape 与手算过程、与生成式推荐（TIGER / OneRec）多层码本 RVQ 的差异，以及落到流式推理引擎里的分块架构。

## 为什么朴素 2-Bit 量化会直接算崩

均匀标量量化本质上是在连续区间 $[x_{\min}, x_{\max}]$ 上画一把等距尺子。2-bit 拢共只有 $2^2 = 4$ 个刻度（`{0, 1, 2, 3}`），对应 3 段间隔，单格步长为：

$$
s = \frac{x_{\max} - x_{\min}}{2^2 - 1} = \frac{x_{\max} - x_{\min}}{3}
$$

反量化还原为：

$$
\hat{x} = q \times s + x_{\min}, \quad q \in \{0, 1, 2, 3\}
$$

问题在于 Transformer 隐空间里的激活分布极不均匀，经常出现幅值比正常元素大几十倍的离群点（Outliers / Attention Sinks）。只要同一量化分组里混进一个极端大数，整把尺子的跨度 $(x_{\max} - x_{\min})$ 就会被瞬间撑开。

拿一组 4 维切片手算一下就能看出来：假设向量切片是 `[3.14, -10.20, 50.50, 0.80]`，总跨度达到 `60.70`，2-bit 的单格步长直接飙到 $s = 60.70 / 3 \approx 20.23$。这时候 `3.14` 和 `0.80` 四舍五入后全都落进第 `1` 格，反量化出来双双变成 $-10.20 + 1 \times 20.23 = 10.03$。单个元素的绝对误差高达 `7 ~ 9`，后面算注意力内积 $Q \hat{K}^\top$ 基本就全乱了。

## 从通道隔离到在线聚类平滑：五代演进脉络

怎么在只有 4 个刻度的限制下管住高动态范围和离群点，近几年的工作大致走了五步：

### 1. 早期 4-Bit 探索与通道离群现象（FlexGen / Atom, 2023）

早期量化工作集中在静态权重（GPTQ、AWQ）。*FlexGen* (ICML 2023) 等工作转向 KV Cache 时发现，INT4（16 个刻度）还能维持精度，一旦下探到 INT2 模型就开始吐乱码。很快大家定位到了原因：**Key Cache 的巨幅异常值往往持续出现在少数固定特征通道上**，如果按传统 Per-Token 方式画尺子，每个 Token 的刻度都会被这几个异常通道撑坏。

### 2. 免校准 Per-Channel 基线的确立（KVQuant & KIVI, 2024 初）

2024 年初几乎同时出来的两篇工作确立了 **“Key 按通道（Per-Channel）量化、Value 按 Token（Per-Token）量化”** 的常规做法——既然异常值钉死在固定通道，那就沿着通道维单独画尺子，把大数值关在它自己的通道里，不去污染其他维度。

- **KVQuant (NeurIPS 2024)**：指出了 Key 必须在乘旋转位置编码之前量化（Pre-RoPE），同时把约 1% 的极端孤立离群点抽出来用稀疏 `FP16` 矩阵单独存。缺点是需要离线校准集，而且非结构化稀疏乘加在 GPU 上很难跑满带宽。
- **KIVI (ICML 2024)**：去掉了离线校准和稀疏矩阵，设计了一个很实用的 **`FP16` 滑动残差窗口**（比如长度 $R=128$）。刚生成的最新 Token 保持全精度，每攒满 128 个历史 Token 再沿通道维批量压成 2-bit 封存，兼顾了局部上下文精度和规整访存，成了后面大家默认对比的免训练基线。

### 3. 正交旋转与低秩误差补偿（QuaRot / GEAR, 2024–2025）

在做多步数学推理或超长上下文大海捞针时，纯 KIVI 2-bit 还是会掉点。*QuaRot* 在量化前乘一个 Hadamard 正交变换矩阵，把尖峰通道的能量摊平到所有维度；*GEAR* 则用 SVD 低秩分解加稀疏矩阵去拟合补偿 2-bit 量化留下的残差。

### 4. 在线 $k$-means 引入 KV Cache（ClusterKV, 2025）

*ClusterKV* 开始在 Pre-RoPE 语义空间里对历史 Key 跑在线 $k$-means（Decode 阶段每走 $m$ 步异步更新一次聚类）。不过它走的是**稀疏注意力召回**路线，并不是低比特量化——核心思路是只挑跟当前 Query 最接近的几个簇算 Attention 来省带宽。

### 5. 在线 $k$-means 残差平滑 + 2-Bit 量化（Quant VideoGen + Flash-KMeans, 2026）

到了自回归视频扩散模型（比如 LongCat-Video-13B、HY-WorldPlay-8B，几百帧视频的 KV Cache 动辄超过 30 GB），直接把文本里好用的 *KIVI* 或 *QuaRot* 搬过去，生成超过 100 帧后画面就会崩解（PSNR 掉 7～8 dB）。原因在于连续去噪过程对量化误差累积非常敏感，而 *KIVI* 按固定时间窗口和通道分组的做法，完全没利用视频和长序列里“同一背景、同一主体跨时间反复出现”的高维语义冗余。

UC Berkeley 和 MIT Song Han 团队在 **Quant VideoGen (ICML 2026)** 里把在线聚类和 2-bit 量化接在了一起：

1. **减质心语义平滑**：在 Pre-RoPE 空间先对 KV 块跑在线 $k$-means，让每个向量减去所属簇的质心 $\mathbf{r}_i = \mathbf{x}_i - \boldsymbol{\mu}_{z_i}$，把原本大幅值、高方差的激活变成紧贴在 $0$ 附近的微小残差，再做对称 2-bit 量化。
2. **渐进式残差量化（PRQ）**：思路源自信号处理里的经典残差向量量化（RVQ, ICASSP 1982）。如果减一轮质心（QVG 基础版）后残差方差还是偏大，可以对残差继续跑第 2～4 轮 $k$-means 减质心（QVG-Pro），最后再落到 2-bit 标量量化上，用少量额外质心换更高的保真度。
3. **质心热启动与底层算子融合**：用前一个时空块的质心初始化下一块聚类，收敛开销降到原来的 $1/3$；底层配合同团队的 **Flash-KMeans**（`FlashAssign` 在线分块 `argmin` 省掉 $N \times K$ 距离矩阵的 HBM 读写，`Sort-Inverse Update` 通过排序分段归约消除质心更新时的原子写冲突），把端到端在线聚类的额外耗时压到了 4% 以内。

## 为什么聚类减质心必须在 Pre-RoPE 空间做

用 RoPE 的模型里，Value 天然不带位置编码，而位置 $m$ 上的 Key 向量生成分两步：先过线性投影得到只含语义/视觉内容的 $\mathbf{k}_{\text{pre}}^{(m)} = \mathbf{W}_K \mathbf{x}_m$，再把 $d$ 维两两配对当成 $d/2$ 个二维复平面，乘上角度为 $m\theta_j$ 的分块对角旋转矩阵 $\mathbf{R}_{\Theta, m}$，得到 $\mathbf{k}_{\text{post}}^{(m)} = \mathbf{R}_{\Theta, m} \mathbf{k}_{\text{pre}}^{(m)}$。

在线 $k$-means 和减质心这一步必须卡在乘 $\mathbf{R}_{\Theta, m}$ **之前**做：

![为什么聚类减质心要在 Pre-RoPE 执行](pre-rope-vs-post-rope.png)

### 避免位置旋转打散同语义簇

假设序列里 `pos=2`、`pos=50`、`pos=300` 三个位置出现了语义几乎一样的 Token（比如图中的同一实体词“小狗”，或者不同帧里的同一块背景）：

- **在 Pre-RoPE 空间（右图）**：没乘位置角之前，向量方向和模长完全由语义决定，三个点天然聚成一团。跑完 $k$-means 后质心 $\mathbf{c}$ 就在簇中心，减出来的残差 $\mathbf{r} = \mathbf{k}_{\text{pre}} - \mathbf{c} \approx \mathbf{0}$，幅值收缩超过 90%，再用 2-bit 去刻画几乎没有损失。
- **在 Post-RoPE 空间（左图）**：三个原本重合的向量分别被硬转了 $2\theta$、$50\theta$、$300\theta$，散到了圆周的不同象限。这时候强行求均值，质心 $\mathbf{c}$ 会坍缩到原点附近，减完质心的残差跨度和原向量差不多大，2-bit 步长照样被撑爆。

### 阻断通道离群值向相邻维度传染

Pre-RoPE 阶段 Key 的异常大数值基本固定在少数维度上。一旦乘上二维旋转矩阵：

$$
\begin{pmatrix} k_{2j}^{\text{post}} \\ k_{2j+1}^{\text{post}} \end{pmatrix} = \begin{pmatrix} \cos m\theta_j & -\sin m\theta_j \\ \sin m\theta_j & \cos m\theta_j \end{pmatrix} \begin{pmatrix} k_{2j}^{\text{pre}} \\ k_{2j+1}^{\text{pre}} \end{pmatrix}
$$

随位置 $m$ 变化的三角函数权重会把原本孤立在第 $2j$ 维的大数值周期性地混进正常的第 $2j+1$ 维，把配对通道也污染掉。

### Decode 时的位置还原与内积拆分技巧

既然显存里存的是 Pre-RoPE 形态的“质心 + 2-bit 残差”，Decode 算 Attention 时，融合算子可以在寄存器里先拼出 $\hat{\mathbf{k}}_{\text{pre}}^{(m)} = \boldsymbol{\mu}_{z_m} + \hat{\mathbf{r}}_m$，再现场补乘旋转矩阵：

$$
\hat{\mathbf{k}}_{\text{post}}^{(m)} = \mathbf{R}_{\Theta, m} \left( \boldsymbol{\mu}_{z_m} + \hat{\mathbf{r}}_m \right)
$$

利用旋转矩阵的正交性 $(\mathbf{R}_{\Theta, m})^\top = \mathbf{R}_{\Theta, -m}$ 和点积的线性分配律，当前步 Query $\mathbf{q}_{\text{post}}^{(t)} = \mathbf{R}_{\Theta, t} \mathbf{q}_{\text{pre}}^{(t)}$ 与历史 Key 的内积还能拆成两项：

$$
\left(\mathbf{q}_{\text{post}}^{(t)}\right)^\top \hat{\mathbf{k}}_{\text{post}}^{(m)} = \left(\mathbf{R}_{\Theta, t-m} \mathbf{q}_{\text{pre}}^{(t)}\right)^\top \boldsymbol{\mu}_{z_m} + \left(\mathbf{R}_{\Theta, t-m} \mathbf{q}_{\text{pre}}^{(t)}\right)^\top \hat{\mathbf{r}}_m
$$

在没有相对旋转的分支（如 Value 聚合或局部近似）里，利用 $\mathbf{q}^\top (\boldsymbol{\mu}_{z_m} + \hat{\mathbf{r}}_m) = \mathbf{q}^\top \boldsymbol{\mu}_{z_m} + \mathbf{q}^\top \hat{\mathbf{r}}_m$，甚至能先把 Query 和 $C$ 个质心的内积算成一张小表复用，省掉几千个 Token 上的重复向量加法。

## 几个容易混淆的设计细节

### 簇编号 $z_i$ vs. 2-Bit 量化值 $q_{i,j}$

这套方案先后做了“向量级聚类”和“逐元素标量舍入”两步，产出的两类整数含义完全不同：

| 对比维度 | $k$-means 簇编号 $z_i \in \{0, \dots, C-1\}$ | 2-Bit 残差量化值 $q_{i,j} \in \{0, 1, 2, 3\}$ |
| :--- | :--- | :--- |
| **粒度与数量** | 向量级：每条 128 维向量只产 **1 个**簇编号 | 标量级：每条 128 维残差向量产出 **128 个** 2-bit 整数 |
| **数值属性** | 无序字典索引：`簇 5` 和 `簇 6` 在空间里可能隔得很远，没有大小比例关系 | 有序等距刻度：代表落在数轴第几格，每加 `1` 对应真实值增加 $1 \times s$ |
| **还原方式** | 去共享内存质心表查出整条 128 维向量 `M[z_i]` | 寄存器内直接做乘加反量化，不查表 |
| **承担角色** | 找回共性主干 $\boldsymbol{\mu}_{z_i}$ | 补上个体微小偏离 $\hat{\mathbf{r}}_i$，相加得到 $\hat{\mathbf{k}}_i$ |

### 为什么减质心后可以省掉零点 `min`

如果不减质心直接量化，某组原始激活可能整体偏在正半轴（比如 `[+10.0, +16.0]`）。这时候如果不存起点 $x_{\min}$ 硬画对称尺子，区间就得拉到 `[-16.0, +16.0]`，负半轴的一半刻度全浪费了，所以非对称量化每组必须存 `(Scale s, Zero-Point min)` 两个参数。

而跑完 $k$-means 减掉质心后，因为质心 $\boldsymbol{\mu}_k = \frac{1}{|C_k|}\sum_{i \in C_k} \mathbf{x}_i$ 本身就是簇内样本的算术均值，减出来的残差 $\mathbf{r}_i = \mathbf{x}_i - \boldsymbol{\mu}_k$ **在统计上严格以 $0$ 为均值中心**，正负两侧天然围绕 $0$ 近似对称分布。工程上直接取组内最大绝对值 $r_{\max} = \max |\mathbf{r}|$ 做对称量化（4 个状态映射到 $\{-1.5s, -0.5s, +0.5s, +1.5s\}$），每组只存 1 个 `FP8` 的缩放因子 $s$ 就够了，元数据体积直接砍半，反量化也少一次加法。

### 和生成式推荐 TIGER / OneRec 残差量化的区别

生成式推荐（比如 TIGER 的 `RQ-VAE`、OneRec 的 `RQ-KMeans`）也在用“聚类 $\rightarrow$ 取残差 $\rightarrow$ 再聚类”，比如用 3 层 256 码本把商品 Embedding 压成 `(100, 101, 102)` 这样的 Semantic ID。两者数学源头都是 RVQ，但目标和精度要求完全不是一回事：

| 对比维度 | 生成式推荐 TIGER / OneRec（纯 RVQ） | 2-Bit KV Cache 残差量化 |
| :--- | :--- | :--- |
| **压缩形态** | 纯向量符号化：每层把整条 128 维残差替换成 1 个 8-bit 簇 ID，丢弃各维具体偏差 | 混合压缩：减 1 次（或多轮）簇质心后，对全部 128 个维度逐一做 2-bit 标量量化 |
| **单向量体积** | 3～4 个整数 Token（**24～32 bits**，均摊 `< 0.25 bit/维`） | 1 个簇 ID + 128 个 2-bit + 分组 Scale（约 **320+ bits**，均摊 `2.5~2.8 bits/维`） |
| **是否还原浮点** | 不需要高精度还原，目的是构造有层次前缀的离散词表供模型自回归预测 ID | 每次算 Attention 都得在线还原出 $\hat{\mathbf{K}}, \hat{\mathbf{V}}$ 做矩阵乘，压到 24 bits 早就崩了 |
| **运行阶段** | 离线对全库商品建好静态索引树，线上推理只加载静态 Trie 树做受限 Beam Search | 在线推理过程中跟着序列/视频帧生成实时聚类并封存 |
| **核心聚类痛点** | **簇容量不均**：大簇挤进太多商品导致 ID 碰撞和去重位膨胀 | **簇内激活离群点**：极少数高范数 Token 拉偏质心并撑爆同组 2-bit 步长 |

## 全链路 Tensor Shape 与手算推演

拿标准 7B/8B 模型的 GQA 配置把整条链路的 Shape 和数值走一遍：设 Batch $B=1$，隐藏维 $D_{\text{model}}=4096$，Query 头数 $H_q=32$，KV 头数 $H_{kv}=8$，单头原生维度 `head_dim = 128`，精度 `BF16`，序列长度 $N=1024$。

### 阶段 0：QKV 投影与单头切片

输入隐状态 $\mathbf{X}$ 形状为 `[1, 1024, 4096]` (`BF16`)，过线性投影并拆头转置后：

- $\mathbf{Q}_{\text{post}}$（已乘 RoPE）：`[1, 32, 1024, 128]`，算完当前层即释放；
- $\mathbf{K}_{\text{pre}}$（暂不乘 RoPE）：`[1, 8, 1024, 128]`，待压缩入库；
- $\mathbf{V}$（无 RoPE）：`[1, 8, 1024, 128]`，压缩流程与 $\mathbf{K}_{\text{pre}}$ 相同。

8 个 KV 头彼此独立并行，下面只看其中 **1 个 KV Head 的 Key 矩阵 $\mathbf{K}_{\text{head}}$**，Shape 为 **`[1024, 128]`**，同时跟踪第 0 号 Token 的前 4 维数值：

$$
\mathbf{k}_0[0:4] = [3.14,\ -10.20,\ 50.50,\ 0.80]
$$

### 阶段 1：沿序列维在线 $k$-means 减质心

对 `[1024, 128]` 沿 $N=1024$ 序列维聚成 $C = 16$ 个簇：

- **质心表 $\mathbf{M}$**：Shape 为 **`[16, 128]`**（`BF16` 全精度常驻）；
- **簇编号向量 $\mathbf{z}$**：逻辑 Shape 为 `[1024]`（取值 `0~15`），每两个 4-bit 打包进 1 个字节，物理落盘 Shape 为 **`[512]` (`uint8`)**；
- **片上残差 $\mathbf{R} = \mathbf{K}_{\text{head}} - \mathbf{M}[\mathbf{z}]$**：Shape 为 `[1024, 128]`，只留在片上 SRAM/寄存器里，不写回 HBM。

接着算刚才那 4 维切片：假设第 0 号 Token 分到了第 `5` 号簇（记下 `z[0] = 5`），质心 $\boldsymbol{\mu}_5$ 前 4 维为 `[3.00, -10.10, 50.20, 0.90]`，相减得残差：

$$
\mathbf{r}_0[0:4] = [3.14 - 3.00,\ -10.20 - (-10.10),\ 50.50 - 50.20,\ 0.80 - 0.90] = [+0.14,\ -0.10,\ +0.30,\ -0.10]
$$

原本跨度高达 `60.70` 的一组数，减完质心后动态区间缩小了 150 多倍，只剩 `[-0.10, +0.30]`。

### 阶段 2：分组 2-Bit 量化与 Bit-Packing

工程实现里通常把 $d=128$ 按组大小 $g=32$ 切成 4 组（逻辑形状 `[1024, 4, 32]`），每组算一个缩放因子：

- **缩放因子 $\mathbf{S}$**：Shape 为 **`[1024, 4]`**（对称量化存 `FP8` 的 $\mathbf{S}$ 即可；非对称量化则再多存一份 `[1024, 4]` 的 $\mathbf{R}_{\min}$）；
- **打包残差 $\mathbf{Q}_R$**：逻辑上是 `[1024, 128]` 的 2-bit 整数，每 4 个元素塞进 1 个 `uint8`，物理落盘 Shape 为 **`[1024, 32]` (`uint8`)**，随后释放原始 `BF16` 矩阵。

拿上面的 4 维残差 `[+0.14, -0.10, +0.30, -0.10]` 走一遍标量舍入（这里按非对称区间演示，对称量化同理）：

- 范围 $r_{\min} = -0.10,\ r_{\max} = +0.30$，步长 $s = (0.30 - (-0.10)) / 3 \approx 0.1333$，4 个刻度落在 `-0.10, +0.0333, +0.1667, +0.3000`；
- 逐项计算 $q = \text{round}((r - r_{\min}) / s)$：
  - `+0.14` $\rightarrow \text{round}(0.24 / 0.1333) = \text{round}(1.80) = 2$（二进制 `10`）
  - `-0.10` $\rightarrow 0$（二进制 `00`）
  - `+0.30` $\rightarrow 3$（二进制 `11`）
  - `-0.10` $\rightarrow 0$（二进制 `00`）
- 4 个浮点数最终拼成 **1 个字节 `10_00_11_00`** 落进显存。

### 阶段 3：Decode 片上反量化、加质心与补乘 RoPE

解码到第 1025 个 Token 时，新来的 $\mathbf{Q}_{\text{new}}$ 形状为 `[1, 32, 1, 128]`。自定义 Attention Kernel 在寄存器里顺次做完三步：

1. **反量化出残差**：
   $$\hat{\mathbf{r}}_0[0:4] = [2, 0, 3, 0] \times 0.1333 + (-0.10) = [+0.1667,\ -0.10,\ +0.30,\ -0.10]$$
2. **按 `z[0]=5` 查表加回质心 $\boldsymbol{\mu}_5$**：
   $$\hat{\mathbf{k}}_{\text{pre}, 0}[0:4] = [3.00,\ -10.10,\ 50.20,\ 0.90] + [+0.1667,\ -0.10,\ +0.30,\ -0.10] = [3.1667,\ -10.20,\ 50.50,\ 0.80]$$
   对比原始真值 `[3.14, -10.20, 50.50, 0.80]`，第一维误差只有 `0.0267`，后三维完全一致。
3. **补乘 $\text{RoPE}(0)$ 并做 GQA 广播**：8 个 KV 头广播对齐到 32 个 Query 头，和 $\mathbf{Q}_{\text{new}}$ 完成内积输出 `[1, 32, 1, 128]`。

### 单头 `[1024, 128]` 的显存账单

按对称量化口径把四部分存储加起来对比原生 `BF16`（$1024 \times 128 \times 16 = 2,097,152\text{ bits}$，即 **16.00 bits/元素**）：

| 存储项 | 物理 Shape 与类型 | 总开销 (bits) | 均摊位宽 (bits/元素) |
| :--- | :--- | :--- | :--- |
| 2-bit 打包残差 $\mathbf{Q}_R$ | `[1024, 32]` `uint8` | 262,144 | 2.00 |
| 分组对称步长 $\mathbf{S}$ | `[1024, 4]` `FP8` | 32,768 | 0.25 |
| 簇质心表 $\mathbf{M}$ | `[16, 128]` `BF16` | 32,768 | 0.25 |
| 簇编号索引 $\mathbf{z}$ | `[512]` `uint8` (4-bit 打包) | 4,096 | ~0.03 |
| **合计** | — | **331,776** | **2.53（省 84.2%）** |

就算换成非对称双参数多存一份 `FP8` 零点，等效位宽也只有 **2.78 bits/元素**。

## 在线推理系统里的几个工程问题

### 簇数 $C$ 怎么定

$C$ 的取值主要受两条硬约束限制：

1. **字节对齐**：为了避免 GPU 读簇索引时跨字节移位，$C$ 基本都取 2 的幂。像 *Quant VideoGen* 单个视频块有几千个时空 Token，直接取 $C = 256$（刚好 1 个 `uint8`）；中等块大小（$256 \sim 1024$）一般取 $C = 16$（半字节 4-bit）。
2. **质心显存摊销**：`BF16` 质心表摊到每个元素上的额外位宽是 $\Delta b = \frac{16C}{N_{\text{chunk}}}$ bits。要想把这项开销压在 `0.1 ~ 0.3 bits` 以内，平均每个簇至少得覆盖 $50 \sim 100$ 个 Token（$N_{\text{chunk}} / C \ge 50$）。遇到变长块时也可以按固定簇容量 $M=64$ 动态取 $C = \max(1, \lfloor N_{\text{chunk}} / M \rfloor)$。

### 流式生成时什么时候触发聚类？分布漂移怎么处理？

如果只在 Prefill 的 100 个 Token 上跑一次静态 $k$-means，后面 Decode 生成的 1000 个新词全硬套这套旧质心，一旦生成话题转移，残差就会迅速变大。

实际流式系统里用的是 **“全精度活跃缓冲区 + 按块独立封存”**（把 *KIVI* 的滑动窗口和 *Quant VideoGen* 的分块聚类结合起来）。假设封存阈值设为 $W = 256$、块内簇数 $C = 16$，看一个“输入 100 Token、输出 1000 Token”的过程：

1. **Prefill 结束（100 < 256）**：系统留一个容量上限 $W=256$ 的 `BF16` 活跃缓冲区。100 没装满，Prefill 阶段根本不跑 $k$-means 也不量化，直接原样留在缓冲区里，自然避开了短序列样本不够或 $N < C$ 的边界退化。（反过来如果输入是 1100 Token 的长 Prompt，Prefill 就直接把前 1024 个切成 4 个 256 块并行聚类封存，末尾 76 个留进活跃缓冲区。）
2. **Decode 到第 156 个新词（攒满 $100 + 156 = 256$）**：触发一次局部在线 $k$-means，算出专属于 Block 1 的质心表 $\mathbf{M}^{(1)}$，减质心压成 2-bit 后封存为历史块 1，同时清空活跃缓冲区接纳第 157 个词。
3. **Decode 后续推进（第 412、668、924 步）**：每攒满 256 个新词就单独跑一次局部聚类（用上一块质心 $\mathbf{M}^{(b-1)}$ 热启动加速收敛），各自生成贴合当前语义分布的 $\mathbf{M}^{(2)}, \mathbf{M}^{(3)}, \mathbf{M}^{(4)}$。已经封存的老块绝不回头重算，避免反复反量化引入累积舍入误差。
4. **最终显存布局**：4 个独立的 2-bit 历史块（共 1024 Token）加上末尾 `BF16` 缓冲区（最新 76 Token），算 Attention 时分块拼接（Tiled Attention）即可。

### 接进 vLLM / `vllm-gr` 的改造门槛与适用边界

即便推理框架原生支持 `--kv-cache-dtype fp8`，也没法改个配置就跑这套方案，底层至少要动三处：

- **异构 Paged 显存池**：原生 `FP8` 只是同形状字节替换，而这里需要同时管理位打包 `uint8` 残差、旁路 `BF16` 质心表、4-bit 簇索引和分组 `FP8` Scale；
- **寄存器级融合 Attention Kernel**：必须在片上循环里一口气做完“查质心 + 2-bit 解包乘加 + 在线补乘 RoPE”，如果先在 HBM 里还原出完整 `BF16` 再调原算子，光访存就变成负优化了；
- **缓存挂载点前移**：KV 写入拦截必须挪到 RoPE 之前。

另外要注意场景边界：这套动态缓冲区在生成式推荐引擎（如 `vllm-gr` 跑 `OneRec-1.7B`）的 **Decode 阶段**是用不上的。因为每个商品的 Semantic ID 只有 3 个码本 Token，受限 Beam Search 整个 Decode 总共只走 2～3 步，每条分支的 `Suffix KV` 只有两三个 Token，永远攒不满聚类窗口。生成式推荐真要用聚类压缩，主战场在 **Prefill 阶段对上万 Token 的用户历史行为序列（Prompt KV）做一次性压缩或簇路由**。

## 一点延伸想法：带离群点聚类 $(k, z)$-Means 与残差量化

看 *Quant VideoGen* 和 *Flash-KMeans* 的源码实现时注意到一个挺有意思的点：*Flash-KMeans* 严格等价于标准 Lloyd's $k$-means，没有改目标函数；但标准 $k$-means 的平方欧氏距离对极端异常点非常脆弱。

在一个容量为 $W$ 的待封存 KV 块里，只要混进极少数（比如占比 $<1\%$ 的 $z$ 个）高范数离群 Token：

1. **质心被拉偏**：离群点会把所在簇的均值质心 $\boldsymbol{\mu}_k$ 往外拽，导致簇内所有正常内点的残差整体变大；
2. **同组步长被撑爆**：离群点自己减掉质心后的残差 $\|\mathbf{x}_{\text{outlier}} - \boldsymbol{\mu}_k\|_\infty$ 依然很大，还是会把所在分组的 2-bit 步长 $s$ 撑开，连累同组其他维度的分辨率。

一个很自然的改进思路是在分块封存阶段把标准 Lloyd 换成**带离群点聚类 $(k, z)$-means**（或截尾均值过滤）：在线识别并剥离块内最极端的 $z$ 个离群 Token（例如 $z = 0.01W$），把这 1% 的 Token 直接扔进旁路稀疏 `BF16` 槽位（均摊下来只多占约 `0.16 bit/元素`），对剩下 99% 紧致的内点做质心平滑和对称 2-bit 量化。这样不仅在系统上能保住 2-bit 步长，理论上也能顺着 $(k, z)$-means 的截尾代价上界，推导出簇内残差均方误差的收缩率以及最终 Self-Attention 输出矩阵扰动 $\|\text{Attn}(Q, K, V) - \text{Attn}(Q, \hat{K}, \hat{V})\|_F$ 的紧致上界。

## Reference

- **FlexGen** — Ying Sheng et al., *[FlexGen: High-Throughput Generative Inference of Large Language Models with a Single GPU](https://arxiv.org/abs/2303.06865)*, ICML 2023.
- **Atom** — Yilong Zhao et al., *[Atom: Low-bit Quantization for Efficient and Accurate LLM Serving](https://arxiv.org/abs/2310.19102)*, MLSys 2024.
- **KVQuant** — Coleman Hooper et al., *[KVQuant: Towards 10 Million Context Length LLM Inference with KV Cache Quantization](https://arxiv.org/abs/2401.18079)*, NeurIPS 2024.
- **KIVI** — Zirui Liu et al., *[KIVI: A Tuning-Free Asymmetric 2bit Quantization for KV Cache](https://arxiv.org/abs/2402.02750)*, ICML 2024.
- **GEAR** — Hao Kang et al., *[GEAR: An Efficient KV Cache Compression Recipe for Near-Lossless Generative Inference of LLM](https://arxiv.org/abs/2403.05527)*, arXiv 2024.
- **QuaRot** — Saleh Ashkboos et al., *[QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs](https://arxiv.org/abs/2404.00456)*, NeurIPS 2024.
- **ClusterKV** — Guangda Liu et al., *[ClusterKV: Manipulating LLM KV Cache in Semantic Space for Recallable Compression](https://arxiv.org/abs/2412.03213)*, arXiv 2024.
- **Quant VideoGen** — Haocheng Xi et al., *[Quant VideoGen: Auto-Regressive Long Video Generation via 2-Bit KV-Cache Quantization](https://arxiv.org/abs/2602.02958)*, ICML 2026.
- **Flash-KMeans** — Shuo Yang et al., *[Flash-KMeans: Fast and Memory-Efficient Exact K-Means](https://arxiv.org/abs/2603.09229)*, arXiv 2026.
- **RoPE** — Jianlin Su et al., *[RoFormer: Enhanced Transformer with Rotary Position Embedding](https://arxiv.org/abs/2104.09864)*, Neurocomputing 2024 / arXiv 2021.
- **RVQ** — Biing-Hwang Juang and Augustine H. Gray Jr., *[Multiple Stage Vector Quantization for Speech Coding](https://doi.org/10.1109/ICASSP.1982.1171604)*, ICASSP 1982.
- **TIGER** — Shashank Rajput et al., *[Recommender Systems with Generative Retrieval](https://arxiv.org/abs/2305.05065)*, NeurIPS 2023.
- **OneRec** — Jiaxin Deng et al., *[OneRec: Unifying Retrieve and Rank with Generative Recommender and Iterative Preference Alignment](https://arxiv.org/abs/2502.18965)*, arXiv 2025.
