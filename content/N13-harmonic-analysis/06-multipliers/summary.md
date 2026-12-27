---
title: 本章小结
---

- 有界$m$是$L^p$上的乘子，当且仅当$\lVert T_m f \rVert_p \le C \lVert f \rVert_p$成立。当$p$与$p'$时范数相等，而$p = 2$时最小。这些范数在$\xi$的线性变换下不变，界在取极限时保持（@prop:hml-rules）。
- $\mathcal{M}_1$由测度的变换组成（@prop:hml-one）。符号$e^{i\xi^2}$只是$p = 2$的乘子（@prop:hml-chirp）。
- 沿半空间、区间和多边形的截断，其界与它们的大小和位置无关（@prop:hml-polygon）。在直线上，有界变差就足够（@prop:hml-bounded-variation）。
- 若$|m| \le A$，且$m$在每个二进区间上的总变差至多为$A$，则$\lVert m \rVert_{\mathcal{M}_p} \le C_p A$（@thm:hml-marcinkiewicz）。
- 在$\mathbb{R}^n$中，对$|\beta| \le [\frac n2] + 1$的条件$|\partial^\beta m| \le A |\xi|^{-|\beta|}$就足够，或其在每个倍频区间上的均方（@thm:hml-mikhlin）。
- 对于$1 < p < \infty$，空间$H^{k,p}$和$W^{k,p}$相等，导数$\partial_j^k$控制其余所有项（@thm:hml-bessel-potential）。
- 若每个变量各有自己的尺度，那么每个变量中至多一阶的导数和二进矩形就是正确的条件（@thm:hml-product）。它给出热方程的估计（@eq:hml-heat-estimate）。
- 在整数点处连续的乘子给出环面上的一个乘子，且其范数不更大（@thm:hml-transference）。因此正方形上的傅里叶和级数在$L^p$中收敛（@cor:hml-square-sums）。
- 幂法对偶数$p$（@prop:hml-lower-bound）给出真正的下界。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $T_m$ | 符号为$m$的算子 | @sec:hml-opening |
| $\mathcal{M}_p$ | 多重乘子在$L^p$上的空间及其范数 | @sec:hml-rules |
| $V(m)$ | $m$ 在直线上的变化 | @sec:hml-half-spaces |
| $J_s$ | 符号为$(1 + \lvert \xi \rvert^2)^{s/2}$的算子 | @sec:hml-derivatives |
| $H^{s,p}$ | 关于$u$的 Bessel 势空间，其中$J_s u \in L^p$ | @sec:hml-derivatives |
| $W^{k,p}$ | 在$L^p$中具有直到$k$阶导数的函数 | @sec:hml-derivatives |
| $\tilde T_m$ | 托勒斯上的算子，其乘子为 $m(k)$ | @sec:hml-transference |
