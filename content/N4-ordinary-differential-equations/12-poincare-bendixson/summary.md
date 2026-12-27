---
title: 本章小结
---

- 一个周期轨道是某个非恒定周期解的轨道（@def:pbt-periodic-orbit）。极限环是没有任何其他周期轨道邻近的周期轨道，它可以吸引或排斥（@def:pbt-limit-cycle）。线性系统没有极限环。系统@eq:pbt-polar以单位圆为吸引极限环（@ex:pbt-polar），范德波尔方程@eq:pbt-van-der-pol在半径为$2$的圆附近有一个极限环（@fig:pbt-opening）。
- 一个解的$\omega$-极限集，是它在任意晚的时刻都会无限接近的点的集合（@def:pbt-omega-limit，@eq:pbt-omega-intersection）。如果解位于紧集中，它的极限集非空、紧致、连通且不变，并且解会趋于该极限集（@thm:pbt-limit-set）。在平面上，它可能是一个点、一个闭轨道，或者由鞍点串成的闭轨道（@fig:pbt-omega）。
- 横截线是一段线段，向量场处处沿同一方向穿过它（@def:pbt-transversal）。在它附近，流构成一个流盒（@lem:pbt-flow-box）。由约旦曲线定理，解与横截线的相交次序是单调的（@thm:pbt-monotone），所以极限集或周期轨道至多与它相交一次（@prop:pbt-one-crossing）。
- 庞加莱-本迪克松定理：如果一个解保持在紧集内，并且它的$\omega$-极限集不含平衡点，那么该极限集就是一条周期轨道（@thm:pbt-poincare-bendixson）。当平衡点只有有限个时，极限集是一个平衡点、一条周期轨道，或者由轨道连接起来的一组平衡点（@cor:pbt-general）。
- 陷闭区域是指流不会离开的紧集（@def:pbt-trapping）；只需检查它的边界即可（@lem:pbt-boundary）。如果一个陷闭区域内的平衡点全都排斥，其中就存在周期轨道（@thm:pbt-trapping）。由此得到圆环情形下的闭轨道（@ex:pbt-annulus）、塞尔科夫糖酵解模型中的闭轨道（@ex:pbt-glycolysis），以及在李纳德平面中借助能量估计，对每个$\mu > 0$的范德波尔方程得到的闭轨道（@prop:pbt-van-der-pol）。
- 周期轨道的庞加莱映射，把横截线上的一个点映到它的下一次交点（@def:pbt-poincare-map）。该映射在轨道处的导数，等于沿轨道积分散度的指数（@thm:pbt-cycle-stability，@eq:pbt-multiplier）。当这个导数小于$1$时，该周期轨道吸引。李纳德定理对一类方程给出唯一的吸引周期轨道，范德波尔方程就在这一类中（@prop:pbt-lienard）。@alg:pbt-poincare-map计算了这个映射及其不动点。
- 对于大的$\mu$，范德波尔周期是一种松弛振荡，其在三次曲线部分变化缓慢，在跳跃部分变化迅速，周期接近$(3 - 2\ln 2)\mu$（@fig:pbt-relaxation）。
- 该定理在环面上不成立，因为在环面上轨道可以是稠密的；该定理在三维空间中也不成立，因为有界解可以是混沌的，例如洛伦兹系统（@sec:pbt-next）。
