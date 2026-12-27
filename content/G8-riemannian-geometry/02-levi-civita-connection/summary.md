---
title: 本章小结
---

- 联络把$X$和截面$s$映为$\nabla_X s$。它对$X$中的函数是线性的，并满足$s$中的乘积法则（@def:lcc-connection）。两个联络之差是张量，且每个丛都有联络（@prop:lcc-affine）。
- 在$\nabla_X s_j = \omega^i_j(X) s_i$和$\nabla s = dy + \omega y$的坐标系中。在坐标系变换$\omega' = a^{-1} da + a^{-1} \omega a$（@prop:lcc-connection-matrix）下。
- 在一条曲线上存在一个导数$D_t$（@thm:lcc-along-curve）。方程$D_t s = 0$给出了纤维之间的线性同构$P_c$（@thm:lcc-parallel-transport），它们决定了$\nabla$（@prop:lcc-from-transport）。
- 联络可以传递到和、对偶、张量积、同态与拉回上（@prop:lcc-induced）。联络是度量的，当且仅当平行移动保持内积（@prop:lcc-metric）。
- 曲率形式为$\Omega = d\omega + \omega \wedge \omega$（@thm:lcc-structure）。曲率处处为零，当且仅当每点附近存在平行标架（@thm:lcc-flat）。
- 曲率是水平提升的括号的竖直部分，差一个符号（@prop:lcc-horizontal）。平坦丛对应于同态$\pi_1(M, p) \to \mathrm{GL}(r)$，在同构共轭下相等（@thm:lcc-flat-bundles）。形式$\operatorname{tr} \Omega$是闭的，其类只依赖于丛（@prop:lcc-bianchi）。
- 黎曼流形恰好有一个无挠的度量联络（@thm:lcc-levi-civita）。公式@eq:lcc-koszul和@eq:lcc-christoffel可算出它。在子流形上，它就是切向部分（@prop:lcc-submanifold）。
- 在标准正交标架中，$d\theta^i = -\omega^i_j \wedge \theta^j$连同反对称的$\omega$确定了它（@thm:lcc-cartan-first）。对于双不变度量和左不变向量场，$\nabla_X Y = \frac{1}{2} [X, Y]$（@prop:lcc-biinvariant）。
- $\operatorname{Hess} f$是梯度的导数（@def:lcc-hessian），而$\operatorname{div} X$是$\nabla X$的迹（@prop:lcc-divergence）。$X$是基灵场，当且仅当$\nabla X$是反对称的（@prop:lcc-killing）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\nabla_X s$ | 兰兰沿$X$的$s$的协变导数 | @sec:lcc-connections |
| $\omega^i_j$ | 框架中的联络形式 | @sec:lcc-connections |
| $\Gamma^k_{ij}$ | 图中克里斯托费尔符号 | @sec:lcc-connections |
| $P_c$ | 沿曲线$c$的平行移动 | @sec:lcc-curves |
| $R(X, Y)$ | $\nabla$的曲率 | @sec:lcc-curvature |
| $\Omega^i_j$ | 框架中的曲率形式 | @sec:lcc-curvature |
| $\operatorname{Hol}_p(\nabla)$ | 兰兰在$p$处的平行移动群 | @sec:lcc-holonomy |
| $T(X, Y)$ | $\nabla$的扭率 | @sec:lcc-levi-civita |
| $\operatorname{Hess} f$ | $f$的海森矩阵 | @sec:lcc-frames |
