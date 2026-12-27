---
title: 本章小结
---

- $g$在一点处的二阶导数给出$\frac{1}{12} n^2(n^2-1)$个数，这些数不能通过坐标选择消去。它们是$R$的分量（@prop:rcur-dimension），具有@prop:rcur-symmetries中的对称性。
- $R = 0$，当且仅当$M$局部等距于$\mathbb{R}^n$（@thm:rcur-flat）。
- 截面曲率决定了$R$（@prop:rcur-sectional-determines）。空间$S^n$、$\mathbb{R}^n$和$\mathbb{H}^n$的曲率分别为$K = 1$、$0$和$-1$（@ex:rcur-models）。
- $\operatorname{Ric}$和$\operatorname{scal}$是$R$的迹，且$\operatorname{div} \operatorname{Ric} = \frac{1}{2} d \operatorname{scal}$（@thm:rcur-bianchi）。当$n \ge 3$时，只依赖于点的曲率是常数（@thm:rcur-schur）。$R = P \odot g + W$（@prop:rcur-decomposition）。
- 在法坐标系中，$g_{ij} = \delta_{ij} - \frac{1}{3} R_{iklj} x^k x^l + O(|x|^3)$（@thm:rcur-normal-expansion）。小球的体积比为$1 - \frac{\operatorname{scal}}{6(n+2)} r^2 + O(r^4)$（@cor:rcur-small-balls）。
- $K_M = K_N + \langle \mathrm{II}(u, u), \mathrm{II}(v, v) \rangle - |\mathrm{II}(u, v)|^2$（@thm:rcur-gauss-codazzi）。$K(\sigma)$是$\exp_p(\sigma)$在$p$处的高斯曲率（@cor:rcur-riemann-meaning）。
- $\Omega = d\omega + \omega \wedge \omega$在标架中计算$K$（@thm:rcur-cartan-second），例如对$dr^2 + f^2 g_N$（@prop:rcur-warped）。关于$e^{2u} g$见@prop:rcur-conformal。
- 双不变度量满足$K = \frac{1}{4} |[X, Y]|^2$（@prop:rcur-biinvariant）。黎曼浸没不会降低水平平面的曲率（@thm:rcur-oneill）。$\mathbb{C}P^n$从$1$到$4$的曲率为$K$（@cor:rcur-cpn）。
- 对紧曲面上的每个度量，都有$\int_M K \, dA = 2\pi \chi(M)$（@thm:rcur-gauss-bonnet）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R(X, Y, Z, W)$ | 作为$4$重线性形式的曲率张量 | @sec:rcur-tensor |
| $R_{ijkl}$ | 它在坐标系中的分量 | @sec:rcur-tensor |
| $K(\sigma)$ | 平面$\sigma$的截面曲率 | @sec:rcur-sectional |
| $\operatorname{Ric}$ | Ricci 曲率 | @sec:rcur-ricci |
| $\operatorname{scal}$ | 标量曲率 | @sec:rcur-ricci |
| $h \odot k$ | 由两个对称形式构成的@eq:rcur-odot形式 | @sec:rcur-ricci |
| $W$ | 韦伊曲率张量 | @sec:rcur-ricci |
| $\mathrm{II}(X, Y)$ | 第二基本形式 | @sec:rcur-submanifolds |
| $\vec{H}$ | 平均曲率向量 | @sec:rcur-submanifolds |
