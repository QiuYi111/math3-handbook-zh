---
title: 本章小结
---

- 单元格 $A$ 的信息为 $-\log \mu(A)$，$H(\xi)$ 是其均值。链式法则为 $H(\xi \vee \eta) = H(\xi) + H(\eta \mid \xi)$，更多知识会带来更小的条件熵。
- $h_\mu(T, \xi) = \lim \frac1n H(\xi_0^{n-1}) = H(\xi \mid \xi_1^\infty)$，且$h_\mu(T)$是有限划分的上确界。同构系统具有相同的熵。
- 一个生成器达到上确界。伯努利移位具有$H(p)$，马尔可夫移位具有$-\sum \pi_i P_{ij} \log P_{ij}$。
- $h_\mu(T^k) = k \, h_\mu(T)$，乘积相加，自然扩展不会产生任何变化。
- 对于一个遍历系统，长度为$n$的随机词出现的概率约为$e^{-nh}$，除了极小的概率外。大约$e^{nh}$个词承载了几乎全部的质量。
- 对于具有有界扭曲的扩张区间映射 $h_\mu(T) = \int \log \lvert T' \rvert \, d\mu$。
- $\frac1n \log R_n \to h$ 几乎处处成立，因此一个序列显示熵。当 $n > \frac{\log N}{h}$ 时，基于块的估计会失效。
- $h(T) = \sup_\mu h_\mu(T)$ 对于紧度量空间上的连续映射。在不可约的有限型子移位上，帕里测度是唯一达到上确界的测度。

| 系统 | 混合 | 特征值 | 熵 |
| --- | --- | --- | --- |
| 按无理数$\alpha$旋转 | 否 | $e^{2\pi i n \alpha}$ | $0$ |
| 二倍映射 | 是 | 仅 $1$ | $\log 2$ |
| 伯努利移位对 $p$ | 是 | 仅 $1$ | $H(p)$ |
| 猫映射 | 是 | 仅 $1$ | $\log \frac{3 + \sqrt 5}{2}$ |

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\xi$, $\eta$, $\zeta$ | 有限或可数划分 | @sec:kse-partitions |
| $\xi \vee \eta$ | 两个划分的并 | @sec:kse-partitions |
| $\sigma(\xi)$ | $\xi$ 的单元并集构成的 σ-代数 | @sec:kse-partitions |
| $H(\xi)$, $H(p)$ | 分区的熵，以及概率向量的熵 | @sec:kse-partitions |
| $H(\xi \mid \mathcal{A})$, $H(\xi \mid \eta)$ | 条件熵 | @sec:kse-partitions |
| $I(\xi \mid \mathcal{A})$ | 信息函数 | @sec:kse-partitions |
| $\phi$ | $\phi(t) = -t \log t$，带有 $\phi(0) = 0$ | @sec:kse-partitions |
| $\xi_m^n$ | $T^{-j}\xi$ 的并集，对应 $m \le j \le n$；$\xi$ 的过去是 $\xi_1^\infty$ | @sec:kse-entropy |
| $h_\mu(T, \xi)$, $h_\mu(T)$ | 一个划分的熵，以及系统的熵 | @sec:kse-entropy |
| $R_n$ | 第一个$n$个符号的词的返回时间 | @sec:kse-returns |
| $\widehat{H}_n$ | 词长为$n$的词语频率的熵 | @sec:kse-returns |
| $h(T)$ | 独立熵 | @sec:kse-variational |
