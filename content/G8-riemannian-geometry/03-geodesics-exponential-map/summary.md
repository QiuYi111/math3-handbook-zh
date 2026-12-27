---
title: 本章小结
---

- 测地线是一条具有 $D_t \gamma' = 0$（@def:rgeo-geodesic）的曲线。在局部坐标系中，它是 @eq:rgeo-geodesic。其速度恒定，等距映射将测地线映射到测地线。
- 对每个$v \in TM$，存在一条定义在最大区间上的测地线$\gamma_v$。曲线$\gamma_v'$是$TM$上一个光滑向量场的流。在紧致流形上，它们对所有时间都有定义（@thm:rgeo-geodesic-flow）。
- $\mathbb{R}^n$、$S^n$和$\mathbb{H}^n$的测地线由@eq:rgeo-models给出。
- $\exp_p(v) = \gamma_v(1)$在$0$附近是微分同胚，在$0$处的导数为$1$（@prop:rgeo-exp-local）。在每一点附近都有一个半径，对所有中心都适用（@lem:rgeo-uniformly-normal）。
- 在中心处的法坐标中，有$g_{ij} = \delta_{ij}$和$\Gamma^k_{ij} = 0$（@prop:rgeo-normal-coordinates）。
- 一个连通流形的局部等距映射由其在一点的取值及其导数唯一确定（@thm:rgeo-isometry-rigidity）。等距映射不动点的分量是完全测地的（@prop:rgeo-fixed-set）。
- 从$p$出发的射线总与测地球面正交（@thm:rgeo-gauss-lemma）。所以，在正规球内有：径向测地线是最短曲线，并且$d(p, \exp_p v) = |v|$（@thm:rgeo-locally-shortest）。
- 一小段测地线是最短的，而速率恒定的最短曲线是测地线（@cor:rgeo-shortest-is-geodesic）。在紧流形上$\operatorname{inj}(M) > 0$（@prop:rgeo-injectivity-compact）。
- 第一个变分@eq:rgeo-first-variation表明，能量的临界曲线是测地线（@cor:rgeo-critical）。连接子流形的最短曲线与它们垂直（@cor:rgeo-perpendicular）。
- 小球是强凸的（@thm:rgeo-convex）。所以每个流形都有良好的覆盖（@cor:rgeo-good-cover）。
- Killing 场$X$给出常数$\langle X, \gamma' \rangle$（@prop:rgeo-killing-clairaut）。对于双不变度量，测地线是$g \exp(tX)$（@prop:rgeo-lie-group）。
- 在某个时刻是水平的测地线始终是水平的，并且它的投影是测地线（@prop:rgeo-horizontal）。$\mathbb{CP}^n$的所有测地线都是闭曲线，长度为$\pi$（@ex:rgeo-cpn）。
- 阶数为$4$的步骤沿着测地线进行（@alg:rgeo-flow），而牛顿步骤在两点之间找到一条测地线（@alg:rgeo-shooting）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\gamma_v$ | 在时刻$0$速度为$v$的测地线 | @sec:rgeo-geodesics |
| $UM$ | $M$的单位切丛 | @sec:rgeo-geodesics |
| $\exp_p$ | 在 $p$ 处的指数映射 | @sec:rgeo-exp |
| $B_\rho(p)$ | 距离$d$的开球 | @sec:rgeo-gauss |
| $\operatorname{inj}(p)$ | 在$p$处的单射半径 | @sec:rgeo-gauss |
| $L(c)$ | 曲线$c$的长度 | @sec:rgeo-first-variation |
| $E(c)$ | 曲线$c$的能量 | @sec:rgeo-first-variation |
