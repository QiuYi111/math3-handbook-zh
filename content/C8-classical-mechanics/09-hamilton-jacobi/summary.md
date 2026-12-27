---
title: 本章小结
---

- 一个具有可逆混合偏导数的函数$S(q, P)$，通过$p = \partial S/\partial q$、$Q = \partial S/\partial P$（@prop:hjac-generating）在每一点附近生成一个标准映射。接近恒等映射的映射都属于这一类型。恒等映射没有函数$S(q, Q)$（@prop:hjac-types）。
- 如果$S$依赖于$t$，则新的哈密顿函数为$H + \partial S/\partial t$（@prop:hjac-time）。
- 哈密顿-雅可比方程的完全积分有$n$个参数。它无需解微分方程，就能给出某点附近的所有运动（@thm:hjac-jacobi）。
- 沿从固定起点出发的运动，作用量满足$d\mathcal{S} = p\,dq - H\,dt$（@thm:hjac-principal-function），其中初始动量是终点$(q, t)$的光滑函数。特征函数满足$dW = p\,dq + t\,dE$。
- 对于链和某些商，变量可以分离（@prop:hjac-separation）。然后通过求积分得到运动（@alg:hjac-quadrature）。
- 在德拉诺依变量下，$H = -mk^2/(2\Lambda^2)$，并且只有$\ell$变化（@prop:hjac-delaunay）。对于圆轨道和位于平面$x_3 = 0$内的轨道，这些变量失效。
- 两个固定中心在椭圆坐标下可以分离，共焦椭圆和双曲线围出轨道（@prop:hjac-two-centers）。
- 动量为$dS$的运动是垂直于波前$S = \text{const}$的射线（在动能度量下）。在$S$光滑的地方，它们是雅可比度量下的最短曲线（@prop:hjac-fronts）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S$ | 生成函数，或完全积分 | @sec:hjac-opening |
| $K$ | 新坐标下的哈密顿函数 | @sec:hjac-equation |
| $\mathcal{S}$ | 哈密顿主函数 | @sec:hjac-principal-function |
| $W$ | 哈密顿特征函数 | @sec:hjac-principal-function |
| $w_j$ | 分离出的动量 | @sec:hjac-separation |
| $\Lambda$, $\ell$ | 第一德拉诺依动量$\sqrt{mka}$，以及平近点角 | @sec:hjac-kepler |
| $g$ | 从升交点到最近点的角度 | @sec:hjac-kepler |
| $h$ | 升交点经度 | @sec:hjac-kepler |
| $\xi$ | 椭圆坐标 $\xi > 0$ | @sec:hjac-two-centers |
| $\eta$ | 椭圆坐标的角度 | @sec:hjac-two-centers |
