---
title: 本章小结
---

- 流形$M$上的向量场给每一点指定一个切向量$X_p \in T_pM$；如果它在每个坐标卡中的分量都是光滑的，就称它是光滑的（@def:vff-vector-field）。$\mathbb{R}^N$中与子流形相切的场限制到子流形上仍是光滑场（@prop:vff-restriction）。$S^2$上的旋转场、环面上的常向量场，以及每个奇数维球面$S^{2n - 1}$上的场@eq:vff-odd-field，都是例子；后两类没有零点（@prop:vff-odd-spheres）。
- 光滑场通过$(Xf)(p) = X_p f$作用于函数，且光滑场恰好是$C^\infty(M)$（@prop:vff-derivation）的导数。
- 积分曲线是一条具有$\gamma'(t) = X_{\gamma(t)}$（@def:vff-integral-curve）的曲线。在局部坐标系中，这构成一组常微分方程，且每个点恰好位于一条最长的积分曲线上（@thm:vff-integral-curves）。$S^2$的纬线是旋转场的曲线。在环面中，$\partial/\partial u + \alpha \, \partial/\partial v$的曲线对于有理数$\alpha$是闭合的，对于无理数$\alpha$是稠密的（@prop:vff-kronecker）。$x^2 \, d/dx$在$\mathbb{R}$上的曲线在有限时间内逃逸。
- 流动$\theta(t, p)$沿着通过$p$的最大曲线在时间$t$（@def:vff-flow）进行。其定义域是开集，$\theta$是光滑的，$\theta_s \circ \theta_t = \theta_{s + t}$，且每一个$\theta_t$都是一个微同胚$M_t \to M_{-t}$，将$X$映射到自身（@thm:vff-fundamental-flows）。旋场$S^2$的流动是旋转$R_t$。
- 一个场在所有其曲线定义于$\mathbb{R}$（@def:vff-complete）时称为完备的。具有紧支集的场是完备的，因此每一个定义在紧流形上的场都是完备的（@thm:vff-compact-complete）。一条在有限时间内终止的曲线会离开每一个紧集（@prop:vff-escape）。完备场等同于一参数微分同胚群（@prop:vff-one-parameter）。
- 当$dF_p(X_p) = Y_{F(p)}$（@def:vff-related）时，$M$上的场$X$与$N$上的$Y$由$F$相联系。微分同胚将每个场向前推送（@def:vff-pushforward），相关的场有相关的曲线和流（@prop:vff-related-flows）。球极投影图卡将$S^2$绕$z$轴的旋转场带到平面的旋转场$(-u^2, u^1)$。
- 李括号$[X, Y]f = X(Yf) - Y(Xf)$仍然是一个向量场（@def:vff-lie-bracket），在坐标表示下其公式为@eq:vff-bracket-coordinates。它具有双线性与反对称性，满足雅可比恒等式，并保持相关向量场的性质（@thm:vff-bracket-jacobi）。$S^2$的旋转场的括号为$[L_x, L_y] = -L_z$及其循环形式（@prop:vff-rotation-brackets）。
- 依照$X$、$Y$、$-X$和$-Y$，在时间$t$时错过起点$t^2 [X, Y] + O(t^3)$（@prop:vff-bracket-gap）。括号是$Y$沿$X$流的导数（@prop:vff-lie-derivative）。两个完整场的流动可交换，当且仅当它们的括号为$0$（@thm:vff-commuting-flows）。
- 在$X_p \ne 0$附近有一个坐标系，其中$X = \partial/\partial x^1$（@thm:vff-flow-box）。极坐标就是旋转场的一种坐标系。在零点附近，这些曲线可以是源、汇、鞍点或中心（@fig:vff-singular-points）。
- G3在规则曲面上的切向量场是本章的向量场，Poincaré与Hopf关于G3的定理计算它们的零点（@sec:vff-link-g3）。
- 由计算机计算时，流动采用四阶龙格-库塔法（$4$（@alg:vff-flow)），括号部分则通过中心差分法以及四个流动值之间的间隔（@alg:vff-bracket）来计算。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathfrak{X}(M)$ | 光滑向量场构成的向量空间 $M$ | @sec:vff-fields |
| $\theta_t$ | 向量场在时间$t$时的流动，是一个从$M_t$到$M_{-t}$的映射 | @sec:vff-flows |
| $F_*X$ | 兰兰由一个微分同胚$X$推动的向量场$F$ | @sec:vff-related |
| $[X, Y]$ | 向量场 $X$ 与 $Y$ 的李括号 | @sec:vff-bracket |
