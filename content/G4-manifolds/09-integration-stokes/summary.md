---
title: 本章小结
---

- 流形的定向，是给每个切空间连续地选定一个定向（@def:stk-orientation）。定向图册的坐标变换具有正雅可比行列式（@def:stk-oriented-atlas）。球面和环面可定向，但开莫比乌斯带不可定向（@prop:stk-mobius）；$\mathbb{R}P^n$可定向，当且仅当$n$为奇数（@prop:stk-projective）。
- 流形可定向，当且仅当它有一个体积形式，即一个处处不为$0$的$n$-形式（@thm:stk-volume-form-orientable）。每个流形都有定向双覆盖$\widetilde{M}$，它是可定向的（@prop:stk-double-cover）。对$\mathbb{R}P^2$而言，它是$S^2$。定向流形的边界取“外法向量在前”的定向（@def:stk-boundary-orientation）。
- 具有连续单位法向量的超曲面可定向，每个正则水平集也可定向（@prop:stk-level-set-orientable）。$\mathbb{R}^n$中每个紧致超曲面都可定向（@thm:stk-compact-hypersurface），因此$\mathbb{R}P^2$和克莱因瓶都不是$\mathbb{R}^3$中的超曲面。@eq:stk-winding的值$W(x)$证明了若尔当-布劳威尔分离定理（@thm:stk-jordan-brouwer）。
- 紧支撑的$n$-形式在定向$n$-流形上的积分，是借助单位分解写成坐标图上的积分之和（@def:stk-integral）。它与这些选择无关，并随定向改变符号（@thm:stk-integral-well-defined）。只需一个坐标图，它遗漏一个零测集即可（@lem:stk-null-sets）。球面的面积为$4\pi$，环面的面积为$4\pi^2 Rr$。
- 斯托克斯定理：对有边界的定向流形上的紧支撑$(n-1)$-形式，有$\int_M d\omega = \int_{\partial M} \omega$（@thm:stk-stokes）。恰当形式在无边界紧致流形上的积分为$0$（@prop:stk-exact-zero），紧致流形不能光滑地收缩到其边界上（@prop:stk-no-retraction）。
- 在$\mathbb{R}^2$和$\mathbb{R}^3$中，斯托克斯定理给出了格林定理、散度定理以及经典斯托克斯定理（@prop:stk-green、@prop:stk-gauss、@prop:stk-classical-stokes）。
- 定向黎曼流形有体积形式$dV_g$，其表达式为@eq:stk-volume-chart。向量场的散度由$\mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g$定义（@def:stk-divergence），散度定理成立（@thm:stk-divergence），也有格林恒等式（@prop:stk-green-identities）。群$SO(3)$在其双不变度量下的体积为$16\sqrt{2}\pi^2$。
- 在曲面上，标架的联络形式满足$d\theta = -K \, dA$（@eq:stk-connection-curvature）。结合斯托克斯定理，得到G3中的局部高斯-博内定理。
- 由计算机计算，微分形式的积分是若干坐标图积分的和，采用高斯-勒让德法则（@alg:stk-integrate），并且可以比较斯托克斯定理两边的结果（@alg:stk-stokes-check）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\widetilde{M}$ | 流形$M$的定向双覆盖 | @sec:stk-volume-forms |
| $\int_M \omega$ | 一个具有紧支集的$n$-形式在定向$n$-流形上的积分 | @sec:stk-integration |
| $dV_g$ | 一个定向黎曼流形的黎曼体积形式 | @sec:stk-riemannian |
| $\operatorname{div} X$ | 向量场在黎曼流形上的散度 | @sec:stk-riemannian |
