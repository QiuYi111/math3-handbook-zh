---
title: 本章小结
---

- 紧自伴算子有特征值$\lVert T \rVert$或$-\lVert T \rVert$（@prop:cst-norm-eigenvalue）。所以它有一个标准正交的特征向量序列，满足$T x = \sum_n \mu_n \langle e_n, x \rangle e_n$和$\mu_n \to 0$（@thm:cst-spectral）。在可分空间上，存在完备的特征向量系（@cor:cst-eigenbasis）。
- 正特征值是瑞利商（@prop:cst-rayleigh-bound、@thm:cst-min-max）的极小值的极大值。瑞利-里茨界来自子空间上的矩阵问题（@alg:cst-rayleigh-ritz）。
- 函数作用于特征值（@eq:cst-function），正算子有唯一的正平方根（@prop:cst-square-root）。奇异值$s_n(T)$是$T^* T$的特征值的平方根（@def:cst-singular-values），它们给出施密特展开（@thm:cst-schmidt）。
- 希尔伯特-施密特算子具有 $\sum_n \lVert T u_n \rVert^2 < \infty$（@def:cst-hilbert-schmidt）。它是紧算子，具有 $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n^2$（@prop:cst-hs-compact）。在 $L^2[0, 1]$上，这些是具有平方可积核的积分算子（@thm:cst-hilbert-schmidt-kernel）。
- 梅尔彻核的特征函数级数（@def:cst-positive-kernel）一致收敛，且特征值之和等于对角线的积分（@thm:cst-mercer）。具有$\sum_n s_n < \infty$的算子是迹类算子（@def:cst-trace-class）。
- 方程$f - \lambda T f = g$用特征函数求解；当$1/\lambda$是特征值时，有相容条件（@thm:cst-hilbert-schmidt-solution）。弦有$N(t) = \lfloor \sqrt t/\pi \rfloor$个小于$t$的特征值（@prop:cst-weyl-string）。
- 正则施图姆-刘维尔问题的格林算子在$L^2_w$上是紧自伴的，所以特征函数是完备的（@prop:cst-sturm-liouville），且N4的极小-极大公式成立（@prop:cst-strm-minmax）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_n$、$e_n$ | 紧自伴算子的非零特征值及标准正交特征向量 | @sec:cst-theorem |
| $R_T(x)$ | 瑞利商$\langle x, T x \rangle / \langle x, x \rangle$ | @sec:cst-min-max |
| $\mu_n^{+}$、$e_n^+$ | 按递减顺序排列的正特征值及其特征向量 | @sec:cst-min-max |
| $f(T)$ | 紧自伴算子的函数 | @sec:cst-functions |
| $s_n(T)$ | 紧算子的奇异值 | @sec:cst-functions |
| $\tilde e_n$ | 施密特展开中的向量$T e_n / s_n$ | @sec:cst-functions |
| $\lVert T \rVert_{\mathrm{HS}}$ | 希尔伯特-施密特范数 | @sec:cst-hilbert-schmidt |
| $\operatorname{tr} T$ | 正迹类算子的迹 | @sec:cst-mercer |
| $N(t)$ | 满足$\lambda \le t$的特征值的个数 | @sec:cst-integral-equations |
| $T_G$ | 施图姆-刘维尔问题的格林算子 | @sec:cst-link-n4 |
| $L^2_w$ | $L^2[a, b]$带权重$w$ | @sec:cst-link-n4 |
| $D(y, z)$ | 施图姆-刘维尔问题的能量形式 | @sec:cst-link-n4 |
