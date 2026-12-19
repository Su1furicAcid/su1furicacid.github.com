---
title: Why low precision Transformer training fails?
date: 2026-09-05
summary: ICLR'26 论文《Why Low Precision Transformer Training Fails》的阅读笔记
tags:
  - Program Verification
  - Floating Point Arithmetic
---

# Why low precision Transformer training fails?

这篇文章发表在 ICLR'26 上，和 AI Infra 和浮点误差分析都有比较强的关系，恰好这两个都是我最近相对比较熟悉的话题（感觉已经好久没有写过 15-779 的博客了）。

## Problems in NanoGPT

[Issue #303](https://github.com/karpathy/nanoGPT/issues/303) 报告了这样的问题：在 OpenWebText 数据集上使用 FlashAttention 训练 GPT-2 的时候会出现 loss 飙升而不收敛的问题。Issue #524、#554 也报告了类似问题。

文章深入研究了这个 issue，分析造成 loss 突然飙升的原因，并给出了对应的修复方案。

## BF16, Ties-to-Even

BF16 包含 1 位符号位，8 位指数位和 7 位尾数位，这意味着它在可表示的数值范围上与 FP32 相当，但是在精度上低于 FP16。得益于神经网络的精度不敏感性，BF16 在表示范围和开销上取得了不错的平衡，因此常常作为默认的训练和推理精度。

向偶舍入指当理想中某个高精度的数无法被当前浮点数格式精确表示时，会选择向最近的浮点数舍入，如果相邻的浮点数一样近，那么就向末尾是偶数 0 的那个浮点数舍入。比如要把 1.0101 舍入成小数点后 2 位，那么会向 1.01 舍入（最近的），要把 1.0110 做相同舍入的话，会舍入到 1.10（偶数）。

之所以选择向偶舍入，是因为如果每个处于中间的数字都向较小的数字舍入，那么此类误差会不断累积，向偶舍入在统计学上就不存在这个问题。（当然如果数据分布保证是正负对称的，那么向 0 舍入也是一个可选方案，不过向 0 舍入还会带来一些别的问题，比如整体数据的幅度都会向 0 萎缩或者增长等等。）

## Training Using Flash-Attention

这里讨论的是 FlashAttention 2 的实现。

标准的 Attention 的计算方法是：$O=\text{softmax}(\alpha \mathbf{Q} \mathbf{K}^T)\mathbf{V}$。定义注意力分数 $\mathbf{S} = \alpha \mathbf{Q} \mathbf{K}^T$。

FlashAttention 2 的前向传播通过在线 Softmax 方法计算 Attention：$\text{softmax}(\textbf{S}) = \frac{e^{\mathbf{S} - m}}{\Sigma e^{\mathbf{S} - m}}$，$m$ 是一个统计量，表示 $\mathbf{S}$ 中的最大值。定义归一化因子 $\l = \Sigma e^{\mathbf{S} - m}$ 和未归一化的注意力权重 $\mathbf{P} = e^{\mathbf{S} - m}$。FlashAttention 在外层循环对于每个 $\mathbf{Q}_i$，动态维护 $m$ 和 $l$。对于 $m$ 来说，假如最大值有变化，那么就顺手给前面的值乘上一个修正量 $e^{m_{old} - m_{new}}$，对于 $l$ 来说，先加起来所有的 $\mathbf{P}\mathbf{V}$ 再最后除这个计算出的 $l$。

FlashAttention 2 的反向传播过程复用相同的分块策略：梯度 $d\mathbf{O}$，推导出 $d\mathbf{V} = \mathbf{P}^Td\mathbf{O}$，$d\mathbf{P} = d\mathbf{O}\mathbf{V}^T$，标准 softmax 的反向公式是 $dS_{ij}=P_{ij}(dP_{ij}-\Sigma_kP_{ik}dP_{ik})$，再代入上面的梯度得到 $d\mathbf{S}=\mathbf{P} \otimes (d\mathbf{P}-\delta), \delta=rowsum(d\mathbf{O} \otimes \mathbf{O})$。再计算 $d\mathbf{Q} = d\mathbf{S}\mathbf{K}$。

## Reason 1 共同的低秩张量

他们认为是低精度的 $\delta$ 的计算导致了 loss 飙升，而且这个现象仅仅存在于少数注意力头上。

首先我们通过反向传播计算不同精度的 $\delta$ 会对查询矩阵 $\mathbf{Q}$ 的计算有什么影响：

$$
\begin{aligned}
d\mathbf{Q}_{hp} - d\mathbf{Q}_{lp} &= (d\mathbf{S}_{hp} - d\mathbf{S}_{lp})\mathbf{K} \\
&= \Bigl(\alpha \mathbf{P} \circ (d\mathbf{P} - \boldsymbol{\delta}_{hp}) - \alpha \mathbf{P} \circ (d\mathbf{P} - \boldsymbol{\delta}_{lp})\Bigr)\mathbf{K} = \Bigl(\alpha \mathbf{P} \circ (\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})\Bigr)\mathbf{K} \\
&= \alpha \cdot \mathrm{diag}(\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})(\mathbf{P}\mathbf{K}).
\end{aligned}
$$

$\text{diag}$ 在这里指代一个对角矩阵。这意味着梯度的计算和 $\delta$ 的误差成正比关系。

查询投影矩阵的梯度 $d\mathbf{W}^Q$ 由输入特征 $\mathbf{X}$ 与查询梯度 $d\mathbf{Q}$ 的外积给出。不同精度下 $\mathbf{W}^Q$ 的梯度之差可表示为：

$$
\begin{aligned}
d\mathbf{W}^Q_{hp} - d\mathbf{W}^Q_{lp}
&= (d\mathbf{Q}_{hp} - d\mathbf{Q}_{lp})^\top \mathbf{X}
= \alpha (\mathbf{P}\mathbf{K})^\top \mathrm{diag}(\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})\mathbf{X}, \\
&= \alpha \sum_{T=1}^N (\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})[T] \cdot (\mathbf{P}\mathbf{K})[T]^\top \mathbf{X}[T],
\end{aligned}
\tag{2}
$$

其中 $(\mathbf{P}\mathbf{K})[T]$ 与 $\mathbf{X}[T]$ 分别是对应矩阵的第 $T$ 行向量。该式表明，总梯度误差是若干秩-1矩阵的加权和，权重由 $\boldsymbol{\delta}$ 的误差给出。

通过实验可视化发现，这些秩-1矩阵之间存在高度相似性，可以近似成一个共同的矩阵 $R$，那么梯度误差可以近似写成：

$$
d\mathbf{W}^Q_{hp} - d\mathbf{W}^Q_{lp} \approx \alpha \sum_{T=1}^N (\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})[T]\,\mathbf{R},
\tag{3}
$$

这意味着梯度误差完全受某个标量项支配。只要这个标量项非 0，那么这个误差就会持续累积，并最终导致实验失败。

## Reason 2 低精度舍入带来的误差

$\mathbf{O} = \mathbf{P}\mathbf{V}$，对应到 FlashAttention 里的未归一化写法就是：

$$
\bar{\mathbf{P}} = \exp(\mathbf{S} - \mathrm{rowmax}(\mathbf{S})), \qquad \bar{\mathbf{O}} = \bar{\mathbf{P}}\mathbf{V}, \qquad \mathbf{O} = \bar{\mathbf{O}} / \mathrm{rowsum}(\bar{\mathbf{P}}).
$$

在崩溃前的训练步上（比如论文剖析的第 6619 步、token $T=718$），作者观察到 $\sum_{T=1}^N (\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp})[T]$ 的累积和持续为正。拆开 $\boldsymbol{\delta}_{lp} - \boldsymbol{\delta}_{hp} = \mathrm{rowsum}\bigl(d\mathbf{O} \circ (\mathbf{O}_{lp} - \mathbf{O}_{hp})\bigr)$ 后，他们在特定特征维度（第 20、29 维）上发现 $d\mathbf{O}$ 和输出误差 $\mathbf{O}_{lp} - \mathbf{O}_{hp}$ 一致为负，负负得正，使得 $\boldsymbol{\delta}$ 累积正向的误差。

进一步的消融把问题定位在了 $\bar{\mathbf{O}} = \bar{\mathbf{P}}\mathbf{V}$ 这一步：仅把这一乘积改成全程 FP32 就解决了训练崩溃的问题。追踪第 20 维单元素点积 $\bar{\mathbf{O}}[T, 20] = \sum_{t=1}^N \bar{\mathbf{P}}[T, t]\mathbf{V}[t, 20]$ 的前缀误差，可以看到误差并不是平滑抖动，每一次跳变都发生在 $\bar{\mathbf{P}}[T, t] = 1$ 的位置上（也就是 $\mathbf{S}[T, t]$ 恰好命中当前行最大值，$\exp(0)=1$）。

两个同号、同指数的精确 BF16 数相加会发生有效数字溢出（-1.xxxx + -1.yyyy = -10.zzzz），需要右移 1 位、指数加 1 重新规格化，相当于 ULP 翻倍。原本 BF16 的最低位被看作舍入位，当舍入位为 0 时和恰好落在新的 BF16 格点上，否则恰好落在两个相邻 BF16 数的中点上。这两种情况分别都是 50% 的概率。因为点积是在 FP32 里累加的，在这两个大数相加之前，累加器里已经混进了来自其他小权重 token 的微小残差 $r$（几乎全部都是负数），那么这 50% 的中点被破坏，向偶舍入就失效了，在这里的舍入几乎全部是向更小的数字去舍入的。从而造成了系统性的误差。
