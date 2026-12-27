---
title: 本章小结
---

- 不动点的稳定集是正向轨道趋于它的点的集合，不稳定集则是反向轨道趋于它的点的集合。两者都是不变集；对于双曲不动点，它们是局部部分的像的并集（@prop:stm-global）。对于映射@eq:stm-parabola-map，稳定集是抛物线$y = x^2$，它与$E^s$相切（@prop:stm-parabola、@fig:stm-parabola）。
- 双曲线性映射经过小的利普希茨扰动后，仍然保持不稳定锥不变，并拉伸锥内点的差；同时压缩像落在稳定锥内的点的差（@def:stm-cone、@prop:stm-cone-invariant、@fig:stm-cones）。它把以$E^u$为底、利普希茨常数为$1$的图，映成另一个这样的图，这就定义了图变换（@lem:stm-graph-image、@def:stm-graph-transform）。
- 图变换是压缩映射，它的不动点就是反向轨道有界的点集（@prop:stm-global-graph、@fig:stm-graph-transform）。通过截断得到不稳定流形定理：在双曲不动点附近，局部不稳定集和局部稳定集分别是$E^u$和$E^s$上的利普希茨图，其上的轨道按几何速率收敛（@thm:stm-unstable-manifold）。
- 局部流形与映射有一样光滑，并与$E^u$和$E^s$相切（@thm:stm-smooth）。证明把图变换与切平面变换结合起来，并使用纤维压缩引理（@lem:stm-fiber-contraction）。全局流形是局部流形的像的并集（@eq:stm-global-manifolds），而@alg:stm-unstable通过迭代一个基本段来计算它们（@fig:stm-opening）。
- 佩龙方法把给定稳定部分的轨道写成@eq:stm-sum的不动点，并用压缩映射求解（@prop:stm-perron、@fig:stm-perron）。它的积分形式@eq:stm-perron-flow证明了流的稳定流形定理（@thm:stm-stable-manifold-flows）。
- 流的一条双曲周期轨道，其稳定流形和不稳定流形由轨道上各点的局部稳定流形和局部不稳定流形拼成；稳定流形上的每一点都有渐近相位（@thm:stm-periodic-orbit）。在$\mathbb{R}^3$中，它们要么都是圆环，要么都是莫比乌斯带（@ex:stm-twisted-cycle、@fig:stm-saddle-cycle）。
- 同宿点位于同一个不动点的同一条流形上，异宿点位于两个不同不动点的流形上（@def:stm-homoclinic-point）。横截同宿点有无穷多个同宿像，这些像聚集于不动点，并将流形折叠成一团缠绕（@def:stm-transverse，@prop:stm-homoclinic-accumulates，@fig:stm-homoclinic，@fig:stm-tangle）。
- 当具有同宿环的平面哈密顿系统受到周期扰动时，Melnikov函数@eq:stm-melnikov的简单零点给出横截同宿点（@thm:stm-melnikov，@alg:stm-melnikov）。阻尼强迫Duffing方程在$\gamma / \delta$超过@eq:stm-duffing-threshold时出现缠绕现象（@ex:stm-duffing，@fig:stm-melnikov）。
- 当导数的特征值位于虚轴上时，与$E^c$相切的中心流形决定系统的动力学行为，它可以由@eq:stm-center-equation经幂级数求出（@def:stm-center-manifold，@thm:stm-center-manifold）。约化方程@eq:stm-reduced决定稳定性（@ex:stm-center-reduction，@fig:stm-center）。中心流形不一定唯一（@prop:stm-center-nonunique）。
