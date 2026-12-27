---
title: 本章小结
---

- 有限维子空间中的最佳逼近总是存在（@thm:bap-existence）。它在2-范数下唯一（@prop:bap-unique-2-norm），在1-范数下未必唯一；在最大范数下，它从$\mathcal{P}_n$中选取时是唯一的。
- 使用单项式基进行最小二乘法会得到希尔伯特矩阵，其条件数每增加一行约增长30倍（@def:bap-hilbert，@fig:bap-hilbert）。正交基使正规方程变为对角形式（@eq:bap-ls-orth）。
- 正交多项式满足三项递推关系（@thm:bap-three-term），它们的零点是实数、互不相同，且都在区间内部（@prop:bap-zeros-real）。勒让德多项式是$w = 1$的情形。
- $T_n(\cos \theta) = \cos n\theta$定义了切比雪夫多项式（@def:bap-chebyshev-t）。它们满足$T_{n + 1} = 2x T_n - T_{n - 1}$，且$2^{1 - n} T_n$在区间$[-1, 1]$上关于最大范数是次数为$n$的首一多项式中最小的（@thm:bap-chebyshev-minimal）。
- $p$是次数为$n$的最优一致逼近，当且仅当$f - p$在$n + 2$个点上等振荡（@thm:bap-equioscillation）。在任何$n + 2$个点上发生等振荡都会给出$E_n(f)$的一个下界（@prop:bap-de-la-vallee-poussin），而雷梅斯算法利用这一性质来计算最优逼近。
- $f$的切比雪夫系数在$f^{(\nu)}$具有有界变差（@prop:bap-bv-decay）时衰减如$k^{-\nu - 1}$，在$f$在伯恩斯坦椭圆$E_\rho$内部解析（@thm:bap-analytic-decay）时衰减如$\rho^{-k}$。
- Chebyshev 插值多项式与最佳逼近之间至多相差因子$2 + \frac{2}{\pi} \log(n + 1)$（@prop:bap-near-best），所以实际上我们在 Chebyshev 点处插值，并用 Clenshaw 算法求值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $E_n(f)$ | 用次数不超过$n$的多项式对$f$的最佳一致逼近的误差 | @sec:bap-normed |
| $H_n$ | 阶数为$n$的希尔伯特矩阵，其元素为$1/(i + j + 1)$ | @sec:bap-least-squares |
| $P_k$ | 度为$k$的勒让德多项式 | @sec:bap-least-squares |
| $T_n$ | 度为$n$的切比雪夫多项式，具有$T_n(\cos \theta) = \cos n\theta$ | @sec:bap-chebyshev |
| $a_k$ | $f$的切比雪夫系数 | @sec:bap-series |
| $E_\rho$ | 斯特凡诺夫椭圆，是圆 $\lvert z \rvert = \rho$ 在 $x = \frac{1}{2}(z + z^{-1})$ 作用下的像 | @sec:bap-series |
