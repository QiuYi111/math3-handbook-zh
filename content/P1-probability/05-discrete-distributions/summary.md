---
title: 本章小结
---

- 伯努利变量以概率$p$取值1，其余情况取值0。在$n$次独立试验中成功次数服从$\operatorname{Bin}(n, p)$，其期望为$np$，方差为$np(1-p)$（@def:binomial，@thm:binomial-mean-variance）。二项分布的概率先上升至$\lfloor (n+1)p \rfloor$，然后下降（@prop:dl-binomial-mode）。
- 首次成功所在的试验$T$服从$\operatorname{Geom}(p)$，满足$\mathbb{P}(T > n) = (1-p)^n$，均值为$1/p$，方差为$(1-p)/p^2$（@def:geometric，@prop:dl-geometric-mean-variance）。它具有无记忆性，并且是$\{1, 2, \ldots\}$上唯一具有无记忆性的分布（@thm:geometric-memoryless，@exr:dl-memoryless-characterization）。
- 第$r$次成功所在的试验服从$\operatorname{NegBin}(r, p)$，它是$r$个独立几何间隔之和，均值为$r/p$（@def:negative-binomial，@prop:dl-negative-binomial-sum）。
- 不放回抽取得到$\operatorname{Hyp}(N, K, n)$。其均值为$np$，其中$p = K/N$，这与有放回时相同；其方差小了因子$\frac{N-n}{N-1}$（@def:hypergeometric，@prop:dl-hypergeometric-mean-variance）。当罐子很大时，它接近二项分布（@prop:hypergeometric-binomial-limit）。
- $\operatorname{Poisson}(\lambda)$满足$\mathbb{P}(X = k) = e^{-\lambda} \lambda^k / k!$，其均值和方差都是$\lambda$（@def:poisson，@thm:poisson-mean-variance）。
- 稀有事件定律：若$np_n \to \lambda$，则$\operatorname{Bin}(n, p_n)$趋近于$\operatorname{Poisson}(\lambda)$（@thm:poisson-limit）。随机时刻下，区间内的计数服从泊松分布，等待时间的尾部呈$e^{-\lambda t}$（@prop:dl-slots-limit）。
- 泊松分布符合博尔蒂凯茨的马踢数据：均值0.61与方差0.608几乎相等，预测的频数接近观测频数（@sec:dl-rare-events）。
- @sec:dl-table表格列出了六个定律，@fig:dl-law-table展示了它们通过和、特殊情形及极限之间的关系。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Ber}(p)$ | 成功概率为$p$的伯努利分布 | @sec:dl-binomial |
| $\operatorname{Bin}(n, p)$ | 二项分布表示在$n$次独立试验中成功的次数 | @sec:dl-binomial |
| $\operatorname{Geom}(p)$ | 第一次成功试验的几何分布 | @sec:dl-geometric |
| $\operatorname{NegBin}(r, p)$ | 第$r$次成功的试验的负二项分布 | @sec:dl-geometric |
| $\operatorname{Hyp}(N, K, n)$ | 不放回抽样的超几何分布，表示在 $n$ 次抽取中红球的数量 | @sec:dl-hypergeometric |
| $\operatorname{Poisson}(\lambda)$ | 均值为$\lambda$的泊松分布 | @sec:dl-poisson |
