---
title: 本章小结
---

- 对于 $q \le e^{\sqrt{\log x}}$，函数 $\psi(x; q, a)$ 的值是它的份额 $\frac{x}{\varphi(q)}$，减去至多一个例外零点对应的项，再加 $O(x e^{-\kappa \sqrt{\log x}})$（@thm:ansg-exceptional）。这里的常数都可以算出。
- 四个 L 函数的乘积的系数 $b(n) \ge 0$ 满足 @lem:ansg-four-factors。如果这个乘积的留数很小，那么它在 $1$ 左侧不可能很小（@lem:ansg-disc）。
- 对每个 $\varepsilon > 0$，都有 $L(1, \chi) \ge C(\varepsilon) q^{-\varepsilon}$（@thm:ansg-siegel）。所以实零点满足 $\beta \le 1 - C(\varepsilon) q^{-\varepsilon}$（@cor:ansg-zero）。
- 对 $\varepsilon < \frac12$ 证明没有给出数 $C(\varepsilon)$（@def:ansg-ineffective）。除至多一个例外，有显式界（@thm:ansg-tatuzawa）。
- 对于 $q \le (\log x)^A$，所有类都分到相等的份额，误差为 $O_A(x e^{-\kappa \sqrt{\log x}})$（@thm:ansg-siegel-walfisz）。$\mu(n) \chi(n)$ 的和有同样的界（@cor:ansg-mobius）。
- 类数 $h(D)$ 增长得比 $|D|^{\frac12 - \varepsilon}$ 快（@cor:ansg-class-number），但只有 @thm:ansg-goldfeld-gross-zagier 是有效的。
- 每个充分大的 $n$ 都是一个质数加上一个无平方因子数（@thm:ansg-prime-squarefree）。每个与 $q$ 互素的类中都含有一个不超过 $K(\varepsilon) \exp(q^\varepsilon)$ 的质数（@cor:ansg-least-prime）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa$ | 误差项指数中的常数 | @sec:ansg-exceptional-term |
| $\beta_1$, $\chi_1$ | 一个特殊的零点及其特征 | @sec:ansg-exceptional-term |
| $F(s)$, $b(n)$ | 四个级数的乘积及其系数 | @sec:ansg-siegel |
| $\lambda$ | 此乘积在 1 处的留数 | @sec:ansg-siegel |
| $C(\varepsilon)$ | 西格尔定理中的常数，不可有效计算 | @sec:ansg-siegel |
| $h(D)$ | 类数 | @sec:ansg-class-number |
| $R(n)$, $S(n)$ | 表示的个数及其因数 | @sec:ansg-applications |
