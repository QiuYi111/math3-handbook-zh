---
title: 本章小结
---

- 挠点是有限阶的点。阶为 2 的点满足$y = 0$（@prop:tors-order-two），阶为 3 的点是拐点，即$\psi_3$（@prop:tors-order-three-flex）的根。
- 除法多项式$\psi_n$由递推关系构造（@def:tors-division-polynomial，@alg:tors-division）。在特征 0 下，它们恰好在$E[n] \setminus \{O\}$上为零，并且$x(nP) = \phi_n/\psi_n^2$（@prop:tors-division-recursion）。在$\mathbb{C}$上，$E[n] \cong (\mathbb{Z}/n\mathbb{Z})^2$。
- 在系数为整数的$y^2 = x^3 + ax + b$上，有限阶点的坐标是整数，且$y = 0$或$y^2 \mid 4a^3 + 27b^2$（@thm:tors-nagell-lutz）。这给出有限的候选点列表（@alg:tors-nagell-lutz），而$y^2 = x^3 + 1$的挠子群为$\mathbb{Z}/6\mathbb{Z}$（@prop:tors-x3-plus-1）。
- 证明使用了点的子群$E(p^k)$，这些点的$x$满足$v_p(x) \leq -2k$。在坐标$t = x/y$中，加法是模$p^{5k}$的加法，且$E(p)$没有挠元素，对每个素数$p$（包括 2）都是如此（@thm:tors-filtration）。
- 模素数$p \nmid 2(4a^3 + 27b^2)$的约化是一个同态，其核为$E(p)$，在挠点上单射，因此挠群的阶整除每个$\#\tilde{E}(\mathbb{F}_p)$（@thm:tors-reduction-injective，@alg:tors-reduce）。若某条曲线的某个整数系数方程满足$p \nmid \Delta$，则称该曲线在$p$处具有良约化（@def:tors-good-reduction）。
- 整数点不一定具有有限阶：$y^2 = x^3 + 17$有十六个整数点，且挠子群平凡。西格尔定理指出，整数点只有有限多个（@thm:tors-siegel）。
- 马祖尔定理列出了在$\mathbb{Q}$（@thm:tors-mazur）上的十五种可能的扭点群。塔特标准型为每种（@prop:tors-tate-normal-form）给出一条曲线。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $E(\mathbb{Q})_{\mathrm{tors}}$ | $E(\mathbb{Q})$的挠子群，即其有限阶点 | @sec:tors-points |
| $E[n]$ | 椭圆曲线的$n$-挠子群，即满足$nP = O$的点$P$ | @sec:tors-points |
| $\psi_n$ | 除法多项式$\psi_n$，在$E[n]$中除$O$外的点处为零 | @sec:tors-division |
| $\phi_n$ | 多项式$x\psi_n^2 - \psi_{n+1}\psi_{n-1}$，即$x(nP)$的分子 | @sec:tors-division |
| $\tilde{E}$ | 整数系数曲线的模$p$约化，即定义在$\mathbb{F}_p$上的一条曲线 | @sec:tors-reduction |
| $\tilde{P}$ | $E(\mathbb{Q})$中一个点的模$p$约化，即约化曲线上的一点 | @sec:tors-reduction |
