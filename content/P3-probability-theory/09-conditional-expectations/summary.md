---
title: 本章小结
---

- 在概率为正的事件划分上，$\mathbb{E}[X \mid \mathcal{G}]$是每个单元（@prop:cexp-partition，@alg:cexp-partition）上$X$的平均值。一般情况下，它是$\mathcal{G}$可测的变量，具有定义性质@eq:cexp-defining，几乎必然唯一。对于初始例子，从$k = 4$开始，每次新增二进制信息层，误差都会减半。
- 对于$X \in L^2$，$\mathbb{E}[X \mid \mathcal{G}]$是闭子空间$L^2(\mathcal{G})$（@thm:cexp-l2-projection）上的正交投影，因此在均方意义下是最佳预测量（@prop:cexp-best-predictor）。截断与单调收敛将其推广到$L^1$（@thm:cexp-existence-l1）。
- 规则：线性性、单调性、取期望、已知量提取以及塔法则（@thm:cexp-properties）。独立性给出常数$\mathbb{E}[X]$（@prop:cexp-independent）。接着是条件詹森不等式（@thm:cexp-conditional-jensen）、$L^p$中的压缩性（@prop:cexp-contraction）以及条件收敛定理（@prop:cexp-convergence）。
- $\mathbb{P}(A \mid \mathcal{G}) = \mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$（@def:cexp-conditional-probability）仅几乎必然满足公理：对每一组事件序列都有一个零测集，且这些零测集可以覆盖$\Omega$（@ex:cexp-bad-versions）。
- $\mathcal{A}$ 和 $\mathcal{B}$ 在给定 $\mathcal{G}$ 的条件下相互条件独立，当条件概率的乘法法则成立（@def:cexp-conditional-independence），或者当 $\mathcal{B}$ 对预测 $\mathcal{A}$ 的贡献等于 $\mathcal{G}$ 时（@prop:cexp-ci-forms）。一枚具有均匀随机偏差的硬币的抛掷，在给定偏差的情况下是条件独立的，但并非完全独立。拉普拉斯法则给出 $\frac{S_n + 1}{n + 2}$ 作为下一次出现正面的概率（@prop:cexp-random-bias）。
- 若一个概率核（@def:cexp-kernel）同时对每一个$B$给出$\mathbb{P}(X \in B \mid Y)$的一个版本，则称它为正规条件律（@def:cexp-regular）。它对实值$X$存在（@thm:cexp-regular-exists），并能分解期望（@thm:cexp-disintegration）。它在单个零测点上的取值没有意义，且收缩条件的极限取决于它们如何收缩（@prop:cexp-borel-kolmogorov）。
- 对于高斯向量，$\mathbb{E}[X \mid Y]$关于$Y$是仿射的，条件分布是高斯分布，其方差不依赖于$Y$（@prop:cexp-gaussian）。卡尔曼滤波利用每次新的测量更新隐藏状态的条件均值和方差（@prop:cexp-kalman、@eq:cexp-kalman、@alg:cexp-kalman）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{E}[X \mid \mathcal{G}]$ | 给定σ-代数$\mathcal{G}$时$X$的条件期望 | @sec:cexp-partition |
| $\mathbb{E}[X \mid Z]$ | 给定$\sigma(Z)$的条件期望 | @sec:cexp-partition |
| $L^2(\mathcal{G})$ | 对$\mathcal{G}$可测的平方可积随机变量 | @sec:cexp-projection |
| $\mathbb{P}(A \mid \mathcal{G})$ | 条件概率 $\mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$ | @sec:cexp-probability |
| $\operatorname{Var}(X \mid \mathcal{G})$ | 条件方差 | @sec:cexp-properties |
| $\kappa(y, B)$ | 概率核，或给定$Y = y$时$X$的正规条件律 | @sec:cexp-regular |
| $\mathbb{P}_Y$ | $Y$的分布 | @sec:cexp-regular |
| $m_k$, $p_k$ | 卡尔曼滤波中状态的条件均值和方差 | @sec:cexp-gaussian |
| $p_k^-$, $g_k$ | 测量前的方差，以及第 $k$ 步卡尔曼滤波器的增益 | @sec:cexp-gaussian |
| $q$ | 状态噪声的方差 | @sec:cexp-gaussian |
| $r$ | 测量噪声的方差 | @sec:cexp-gaussian |
