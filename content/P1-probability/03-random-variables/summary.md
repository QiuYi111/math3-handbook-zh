---
title: 本章小结
---

- 随机变量是一个函数 $X : \Omega \to \mathbb{R}$，使得对每个博雷尔集 $B$，集合 $\{X \in B\}$ 都是事件（@def:random-variable）。只需验证集合$\{X \le x\}$（@prop:rv-halflines）。随机变量的和、积、最大值，以及连续或单调函数仍是随机变量。
- 分布$\mu_X(B) = \mathbb{P}(X \in B)$是$\mathbb{R}$上博雷尔集族的概率（@def:distribution）。不同的随机变量可以具有相同的分布，且$\mathbb{R}$上的每一个概率都是某个随机变量的分布。
- 分布函数$F_X(x) = \mathbb{P}(X \le x)$非减、右连续，并且从0变到1（@thm:cdf-properties）。它在$x$处的跳跃为$\mathbb{P}(X = x)$。每个具有这些性质的函数都是分布函数（@thm:quantile-transform）。
- 分布函数决定分布（@thm:cdf-determines-distribution）。证明用到如下唯一性定理：在半直线上一致的测度相等。
- 一个离散随机变量定义在可数集上。它的概率质量函数$p_X(x) = \mathbb{P}(X = x)$非负，且总和为1，而$\mathbb{P}(X \in B)$等于$p_X$在$B$上的和（@prop:pmf-sums-to-one）。
- 密度$f_X$给出$F_X(x) = \int_{-\infty}^{x} f_X$（@def:density）。概率是面积，单个点的概率为0，且当$f_X$连续时$F_X' = f_X$成立。密度值不是概率，可能超过1。
- 有些随机变量既不是离散的，也没有密度：例如交通灯等待时间这样的混合分布，或分布函数连续的康托尔分布。
- 对于$Y = g(X)$，从事件$\{g(X) \le y\}$求出$F_Y$。对于一个光滑的一对一函数$g$，设其反函数为$h$，则$f_Y(y) = f_X(h(y)) \lvert h'(y) \rvert$（@thm:density-transform）。
- 分位数函数$F^{-1}(u) = \inf \{ x : F(x) \ge u \}$满足$F^{-1}(u) \le x$，当且仅当$u \le F(x)$（@prop:rv-quantile-switch）。若$U$在$(0, 1)$上服从均匀分布，则$F^{-1}(U)$的分布函数是$F$。这是模拟随机变量的第一种方法。
- 样本的经验分布函数接近真实的分布函数；在@sec:rv-quantiles的实验中，最大距离$D_n$以$\frac{1}{\sqrt n}$的速度缩小。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_X$ | 随机变量 $X$的分布，对博雷尔集合的概率 $B \mapsto \mathbb{P}(X \in B)$ | @sec:rv-distributions |
| $X \sim \mu$ | 随机变量 $X$ 服从分布 $\mu$ | @sec:rv-distributions |
| $F_X(x)$ | $X$的分布函数，函数$x \mapsto \mathbb{P}(X \le x)$ | @sec:rv-distribution-functions |
| $p_X(x)$ | $X$的概率质量函数，函数 $x \mapsto \mathbb{P}(X = x)$ | @sec:rv-discrete |
| $f_X(x)$ | $X$的一个密度 | @sec:rv-densities |
| $F_X^{-1}(u)$ | $X$的分位数函数，函数$u \mapsto \inf \{ x : F_X(x) \ge u \}$在$(0, 1)$上的定义 | @sec:rv-quantiles |
