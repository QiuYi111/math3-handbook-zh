---
title: 本章小结
---

- 一个函数是局部可积的，当它在每个紧集上的积分有限（@def:ldiff-locally-integrable）。它在球上的平均值$A_r f(x)$关于$x$连续，而对连续函数$f$，这些平均值在每一点都趋于$f(x)$（@prop:ldiff-continuous-averages）。
- 从有限个球中，按半径贪心选取，可选出互不相交的球，使它们的 3 倍球覆盖并集，因此并集的测度至多是它们总测度的$3^n$倍（@thm:ldiff-vitali-lemma，@alg:ldiff-vitali）。对于半径有界的无穷族，可数互不相交子族可行，因子为$5$。
- 极大函数$Mf(x)$是$x$周围球上$|f|$的最大平均值（@def:ldiff-maximal）。它是下半连续的，并且除非几乎处处$f = 0$成立，否则它不可积（@prop:ldiff-maximal-not-integrable）。
- 极大不等式$m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1$属于弱型（@thm:ldiff-maximal-inequality）。对$p > 1$，它给出$\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$（@prop:ldiff-maximal-lp）。对于长度为$N$的序列，前缀和在$O(N^2)$步内给出极大函数（@alg:ldiff-maximal）。
- 对$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，几乎每一点都是勒贝格点，因此$A_r f(x) \to f(x)$几乎处处成立（@thm:ldiff-lebesgue-differentiation，@def:ldiff-lebesgue-point）。证明将$f$分成连续部分和在$L^1$中较小的部分，并用极大不等式控制第二部分。
- 可测集的几乎每一点都是密度点，而其外部的几乎每一点密度为$0$（@def:ldiff-density-point，@thm:ldiff-density）。
- 平均值也在集合收缩良好时收敛于勒贝格点，例如单侧区间和二进制区间（@def:ldiff-shrink-nicely，@prop:ldiff-nicely）。所以第九章中的二进制比值几乎处处趋于密度。平滑化也在勒贝格点处收敛（@prop:ldiff-approximate-identity）。
- 若$f \in L^1[a, b]$，则其积分几乎处处有导数$f$。一个函数等于其导数的积分，当且仅当它绝对连续（@def:ldiff-absolutely-continuous，@thm:ldiff-ftc）。康托尔函数连续且递增，但不是绝对连续的（@prop:ldiff-cantor）。有界导数，例如沃尔泰拉函数的导数，满足$\int_a^b F' = F(b) - F(a)$（@cor:ldiff-bounded-derivative）。
- 对$\mathbb{R}$上满足$\lambda \perp m$的测度$\nu = g \cdot m + \lambda$，比值$\nu(E_k) / m(E_k)$几乎处处趋于$g$，而$\lambda$没有贡献（@prop:ldiff-measure-derivative）。因此单调函数几乎处处可导，且$\int_a^b F' \le F(b) - F(a)$，有界变差函数也如此（@thm:ldiff-monotone）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ | 局部可积函数在 $\mathbb{R}^n$ 上的空间 | @sec:ldiff-averages |
| $A_r f$ | $f$在球$B(x, r)$上的平均，作为$x$的函数 | @sec:ldiff-averages |
| $Mf$ | 函数$f$的哈代-利特伍德极大函数 | @sec:ldiff-maximal |
