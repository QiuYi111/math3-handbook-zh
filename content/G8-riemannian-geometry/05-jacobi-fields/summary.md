---
title: 本章小结
---

- 测地线族具有变分场 $J'' + R(J, \gamma')\gamma' = 0$，每一个解都来自一个族（@thm:jac-equation）。这些解构成一个维度为 $2n$ 的空间。对于其中两个解，$\langle J', V \rangle - \langle J, V' \rangle$ 保持不变（@lem:jac-wronskian）。
- $d(\exp_p)_{tv}(tw)$是具有$J(0) = 0$和$J'(0) = w$（@prop:jac-dexp）的雅可比场。对于常曲率情形，它是$\mathrm{sn}_k(t) E(t)$（@prop:jac-constant）。
- 与$p$共轭的点是$\exp_p$的临界值。重数至多为$n - 1$，而且在一条紧测地线（@thm:jac-conjugate-critical）上只有有限多个。
- $|J|^2 = t^2 - \frac{1}{3} K t^4 + O(t^5)$（@prop:jac-taylor）若$K \le 0$，则无共轭点且$|J| \ge t|w|$（@prop:jac-nonpositive）。
- $U = A'A^{-1}$满足$U' + U^2 + R_\gamma = 0$（@prop:jac-radial）。所以，若$\operatorname{Ric} \ge 0$（@prop:jac-volume-density），则$\theta^{1/(n-1)}$在第一个共轭点之前是凹向上的。
- 如果沿射线的平行移动把$R$带到$\bar{R}$，那么$\exp_{\bar{p}} \circ \, L \circ (\exp_p)^{-1}$是正规球之间的等距映射（@thm:jac-cartan）。曲率相等且为常数即可（@thm:jac-local-isometry）。
- 基灵场是雅可比场（@prop:jac-killing）。在$\mathbb{C}P^n$中，$\frac{\pi}{2}$处有共轭点，重数为$1$；$\pi$处有共轭点，重数为$2n - 1$（@ex:jac-cpn）。
- 超曲面$\mathbb{R}^n$的焦点是其曲率中心（@ex:jac-centres）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J$ | 沿测地线的雅可比场 | @sec:jac-equation |
| $R_\gamma$ | 对称映射 $X \mapsto R(X, \gamma')\gamma'$ | @sec:jac-equation |
| $A'A^{-1}$ | 径向曲率方程的矩阵 $U$ | @sec:jac-volume |
| $\theta$ | 体积密度 $\det A$ | @sec:jac-volume |
