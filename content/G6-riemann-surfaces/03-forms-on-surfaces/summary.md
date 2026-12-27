---
title: 本章小结
---

- 每一个复$1$形式在黎曼面上可表示为一种类型$(1, 0)$的形式、局部$f \, dz$，以及一种类型$(0, 1)$的形式、局部$f \, d\bar{z}$的和。一个光滑函数恰好是全纯的当且仅当$\bar{\partial} f = 0$（@def:sdf-type，@def:sdf-dolbeault，@prop:sdf-holomorphic-dbar）。
- 一个全纯或亚纯微分在局部是$f \, dz$，带有$f$全纯或亚纯的性质。它在一点的阶数与坐标系无关（@def:sdf-holomorphic-differential，@def:sdf-meromorphic-differential，@def:sdf-order）。
- 在亏格为$g \geq 1$的$y^2 = h(x)$上，$x^j \, dx/y$带有$0 \leq j \leq g - 1$是全纯且线性无关的。在一条光滑平面曲线，次数为$d \geq 3$的情况下，形式$P \, dx/f_y$带有$\deg P \leq d - 3$构成一个维数为$(d - 1)(d - 2)/2$（@prop:sdf-hyperelliptic-differentials，@thm:sdf-plane-curve-differentials）的空间。
- 在亏格为$g$的紧致曲面上，若存在非常数的亚纯函数，则每个非零亚纯微分的度为$2g - 2$（@thm:sdf-degree）。
- 一种类型为$(1, 0)$的微分形式恰好在它是全纯时是闭形式。闭形式的周期仅依赖于同调类，该形式在$X$上是$dF$当且仅当所有周期都是$0$（@thm:sdf-closed，@thm:sdf-period-map，@def:sdf-period）。
- $dz$在$\mathbb{C}/\Lambda$上的周期是$\Lambda$。$dx/y$在具有三个实根的三次曲线上的实周期是$2 \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_1 - e_2})$（@ex:sdf-torus-periods，@eq:sdf-agm-period，@alg:sdf-agm，@alg:sdf-loop-integral）。
- 微分的留数不依赖于坐标系，在紧致曲面上，所有留数的和为 $0$（@def:sdf-residue，@prop:sdf-residue-chart，@thm:sdf-residue-theorem）。
- 星算子将余向量旋转90度，并且仅依赖于复结构。内积$\int \omega \wedge \star \bar{\eta}$定义在具有紧支撑的光滑$1$形式上。这两种类型是正交的，且对于非零的全纯$\omega$在紧致曲面上有$i \int \omega \wedge \bar{\omega} > 0$（@def:sdf-star，@prop:sdf-star-conformal，@def:sdf-inner-product，@thm:sdf-positivity，@prop:sdf-orthogonal）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\omega^{1,0}$ | $1$-形式$\omega$的类型$(1, 0)$部分；类型$(0, 1)$的部分是$\omega^{0,1}$ | @sec:sdf-forms |
| $\partial \omega$ | 对于一个函数 $f$，$\partial f$是 $df$ 的类型为 $(1, 0)$ 的部分；对于一个 $1$-形式，$\partial \omega = d(\omega^{0,1})$ | @sec:sdf-forms |
| $\bar{\partial} \omega$ | 多尔博算子：对一个函数 $f$，$\bar{\partial} f$ 是 $df$ 的 $(0, 1)$ 型部分；对一个 $1$-形式，$\bar{\partial} \omega = d(\omega^{1,0})$ | @sec:sdf-forms |
| $\Omega(X)$ | $X$ 上全纯微分构成的向量空间 | @sec:sdf-holomorphic |
| $\operatorname{ord}_p \omega$ | 亚纯微分 $\omega$ 在 $p$ 处的阶 | @sec:sdf-holomorphic |
| $\deg(\omega)$ | $\omega$ 的阶之和 | @sec:sdf-degree |
| $\operatorname{per}_\omega$ | 闭形式 $\omega$ 的周期映射 $H_1(X, \mathbb{Z}) \to \mathbb{C}$ | @sec:sdf-integration |
| $\operatorname{Res}_p \omega$ | $\omega$在$p$处的留数 | @sec:sdf-residues |
| $\star \omega$ | 星算子作用于$1$型微分形式，$\star (P \, dx + Q \, dy) = - Q \, dx + P \, dy$ | @sec:sdf-star |
| $\langle \omega, \eta \rangle$ | 紧支集的 $1$-形式的内积 $\int_X \omega \wedge \star \bar{\eta}$ | @sec:sdf-star |
