---
title: 练习
---

所有变分场在一个开集$U \subset \mathbb{R}^n$中都具有维数$m$，除非题目另有说明。

::: exercise exr:vrfd-position {level=1}
求$\operatorname{div}_S X$在$X(y) = y$处的值，以及$X(y) = Ay$的值（其中矩阵为$A$）。
:::

::: exercise exr:vrfd-segment {level=1}
由@eq:vrfd-delta证明@eq:vrfd-segment，不使用@prop:vrfd-smooth。
:::

::: exercise exr:vrfd-five-rays {level=1}
平面内从$0$出发的五条射线，方向为$e_1$、$\pm e_2$和$\frac{1}{\sqrt2}(-1, \pm 1)$。后四条射线的权重为$1$。如果这个变分场是平稳的，第一条射线的权重必须是多少？它在$0$处的密度是多少？
:::

::: exercise exr:vrfd-cone-density {level=1}
设$M \subset \mathbb{R}^3$为半顶角为$\beta \in (0, 90°)$的锥面$\{ x_3 = |x| \cos \beta \}$。求$\mathbf{v}(M)$在$0$处的密度。$\mathbf{v}(M)$是否平稳？
:::

::: exercise exr:vrfd-line {level=2}
设$m = n = 1$，并设$V$是区间$U$内的平稳变分场。证明$V = 0$或$V = \mathbf{v}(U, c)$，其中$c > 0$为常数。
:::

::: exercise exr:vrfd-far-line {level=2}
设$V$是$\mathbb{R}^2$中的一条直线，与$x$的距离为$d > 0$。对$\rho < d < \sigma$计算@thm:vrfd-monotonicity中精确公式的两边。
:::

::: exercise exr:vrfd-no-compact {level=2}
证明$\mathbb{R}^n$中非零的平稳变分场$V \ne 0$没有紧支集。
:::

::: exercise exr:vrfd-hull {level=2}
设$V$是$\mathbb{R}^n$中的变分场，其支撑$M$是紧集。设$K$是紧集，使得$V$在$\mathbb{R}^n \setminus K$上平稳。证明$M$位于$K$的凸包内。利用：该凸包是所有包含$K$的闭球的交集。
:::

::: exercise exr:vrfd-sphere {level=2}
求$\mathbb{R}^n$中半径为$R$的球面上由@eq:vrfd-smooth-curvature给出的$\vec H$。用场$X(y) = y$检验该常数。
:::

::: exercise exr:vrfd-many-planes {level=2}
对$k \ge 1$，设$V_k$是$\mathbb{R}^3$中平面$\{ x_3 = \frac ik \}$的和，取$1 \le i \le k$中的所有平面，每个平面重数为$\frac1k$。求极限$V$。它是否平稳？是否可求长？为什么这不与@thm:vrfd-rectifiability和@thm:vrfd-integral-compactness矛盾？
:::

::: exercise exr:vrfd-union {level=2}
证明两个平稳变分场的和仍是平稳的。设$\mathbf{v}(M_1)$和$\mathbf{v}(M_2)$是平稳的。$\mathbf{v}(M_1 \cup M_2)$是否平稳？给出证明或举出反例。
:::

::: exercise exr:vrfd-minimal-equation {level=2}
设$u$是球$B(0, r) \subset \mathbb{R}^m$上的$C^2$函数，满足$\operatorname{div} \frac{\nabla u}{W} = 0$，其中$W = \sqrt{1 + |\nabla u|^2}$。证明当$\varphi \in C_c^1(B(0, r))$时，对任意数$c$，
$$ \int \varphi^2 \frac{|\nabla u|^2}{W} \, dx \le 4 \int |\nabla \varphi|^2 \, \frac{(u - c)^2}{W} \, dx . $$
:::

::: exercise exr:vrfd-best-plane {level=2}
设$Q = \int_{B(x, r) \times \mathbf{G}(n, m)} P_S \, dV$。证明当$T$由$Q$的$m$个最大特征值对应的特征向量张成时，$E(x, r, T)$最小。计算从$x$出发、夹角为$120°$的三条线段的最小附加量。
:::

::: exercise exr:vrfd-rectangle {level=2 compute=true}
一个矩形的四个角点，宽为$w$，高为$1$。分别用两种单元列表运行@alg:vrfd-gradient，两种列表均取自@fig:vrfd-network。求$w = 1.5$的长度。对哪些$w$两种网络都存在？哪一种更短？
:::

::: exercise exr:vrfd-isoperimetric {level=3}
设$M$为带边界的紧致$C^2$子流形，$M \subset \overline{B}(0, R)$，具有$\vec H = 0$和$\partial M \subset \partial B(0, R)$。设$A = \mathcal{H}^m(M)$和$L = \mathcal{H}^{m-1}(\partial M)$。

1. 证明$A \le \frac Rm L$。等号何时成立？
2. 设 $0 \in M$。证明 $L \ge m \, \omega_m^{1/m} A^{(m-1)/m}$，即 $m$维球的等周不等式。
:::

::: exercise exr:vrfd-lean {level=3 lean=true}
设$u, v, w$是实内积空间中的单位向量，且$u + v + w = 0$。在 Lean 中证明$u \cdot v = -\frac12$。因此夹角为$120°$。
:::

::: exercise exr:vrfd-density-limit {level=3}
设$V_j \to V$在$U$中，所有平均曲率都以$\Lambda$为界；设$x_j \to x$在$U$中，且取零点集。证明$\limsup_j \Theta^m(\lVert V_j \rVert, x_j) \le \Theta^m(\lVert V \rVert, x)$。举一个严格不等式的例子。
:::

::: exercise exr:vrfd-harmonic-decay {level=4 source=simon1983a}
设$h$在$\mathbb{R}^m$的闭单位球的邻域内是调和的，且$l(z) = h(0) + \nabla h(0) \cdot z$。证明对$0 < \theta < 1$，
$$ \theta^{-m} \int_{B(0, \theta)} |\nabla h - \nabla l|^2 \, dz \le \theta^2 \int_{B(0, 1)} |\nabla h - \nabla l|^2 \, dz , $$ {#eq:vrfd-best-decay}
并且等号恰对次数不超过$2$的多项式$h$成立。这说明@thm:vrfd-decay中的指数有什么含义？
:::

## 讨论

1. 有限周长集、流和变分场都可以描述一个肥皂泡。它们各自遗漏了什么？
2. @thm:vrfd-allard 中的常数 $\delta$ 来自反证法的证明。计算机能否使用该定理来检验一个给定的曲面是否光滑？
3. 平衡是第一阶条件。本章中哪些图示处于平衡状态且没有最短长度？

项目：弯曲金属框架，例如立方体和棱柱，将其浸入肥皂水中。拍摄三片薄膜交汇处的边缘，并测量角度。然后将一个框架表示为一系列三角形，让@alg:vrfd-gradient找到薄膜。
