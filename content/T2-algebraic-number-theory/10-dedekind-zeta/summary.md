---
title: 本章小结
---

- 若$a_1 + \dots + a_m = cm + O(m^b)$与$0 \leq b < 1$相乘，则$\sum a_mm^{-s}$在$s = 1$处有一个简单极点，留数为$c$，或当$c = 0$（@thm:dzet-tauberian-easy）时无极点。
- 有界集合 $D \subset \mathbb{R}^n$ 若具有利普希茨边界，则它在 $tD$ 中恰有 $\frac{v(D)}{\operatorname{covol}(\Lambda)}t^n + O(t^{n-1})$ 个属于 $\Lambda$ 的点（@thm:dzet-lattice-count）。
- 一个圆锥$F$包含每个单位轨道的$w_K$个元素，其范数至多为$1$的部分体积为$2^{r_1}\pi^{r_2}R_K$（@lem:dzet-cone）。
- 每个理想类中，范数不超过 $X$ 的理想有 $\kappa_KX + O(X^{1-1/n})$ 个（@thm:dzet-ideal-count）。
- $\zeta_K(s)$在$s = 1$处有留数$\dfrac{2^{r_1}(2\pi)^{r_2}h_KR_K}{w_K\sqrt{\lvert d_K\rvert}}$（@thm:dzet-class-number-formula）。
- $\mathbb{Q}(\zeta_m)$ 的ζ函数是模 $m$ 的全部特征所对应的 $L(s, \chi^*)$ 的乘积（@thm:dzet-factorization）。因此 $L(1, \chi) \neq 0$ 对 $\chi \neq 1$ 成立（@cor:dzet-nonvanishing），且每个与 $m$ 互素的类都包含无穷多个素数（@thm:dzet-dirichlet）。
- 当 $d < -4$ 时，有 $h = -\frac{1}{\lvert d\rvert}\sum a\chi_d(a)$，求和遍历 $0 < a < \lvert d\rvert$。当 $d > 0$ 时，正弦对数的和给出 $h\log\varepsilon$（@thm:dzet-finite-formula）。$\chi_d$ 的高斯和是 $\sqrt d$（@thm:dzet-gauss-sum）。
- 在$\mathbb{Q}$的伽罗瓦扩张中，若扩张次数为$n$，则完全分裂的素数具有狄利克雷密度$\frac1n$（@thm:dzet-split-density），且这些素数决定了该域（@cor:dzet-bauer）。
- 陈述而不证明：$\zeta_K$ 可以延拓到 $\mathbb{C} \setminus \{1\}$，并满足函数方程（@thm:dzet-functional-equation）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{N}(x)$ | $\mathbb{R}^{r_1} \times \mathbb{C}^{r_2}$ 中一点的范数 | @sec:dzet-ideals |
| $F$、$F_1$ | 单位群对应的锥体，以及其中满足 $\mathcal{N}(x) \leq 1$ 的部分 | @sec:dzet-ideals |
| $I_K(X)$、$I_C(X)$ | 范数不超过 $X$ 的理想个数，分别在 $K$ 中和在类 $C$ 中 | @sec:dzet-ideals |
| $\kappa_K$ | $\zeta_K$ 在 $h_K$ 处的留数 | @sec:dzet-ideals |
| $\zeta_K(s)$ | $K$的戴德金ζ函数 | @sec:dzet-formula |
| $\chi^*$ | 蕴含于 $\chi$ 的本原特征 | @sec:dzet-l-functions |
| $L(s, \chi)$ | $\chi$的狄利克雷L函数 | @sec:dzet-l-functions |
| $G_d(k)$ | $\chi_d$的高斯和 | @sec:dzet-quadratic |
| $\Lambda_K(s)$ | $K$ 的完备戴德金ζ函数 | @sec:dzet-functional-equation |
