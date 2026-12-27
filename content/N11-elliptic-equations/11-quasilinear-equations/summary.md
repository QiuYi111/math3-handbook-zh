---
title: 本章小结
---

- $u$的图像是皂膜，当且仅当$\operatorname{div} \frac{\nabla u}{W} = 0$（@def:eql-minimal-surface）。在两个半径分别为$1$和$R$的环之间，当高度不超过$\operatorname{arcosh} R$时，每个高度都恰好存在一个径向膜（@ex:eql-catenoid）。
- 对于$Qu = - \sum a_{ij}(\nabla u) \, \partial_{ij} u$，两个解的差满足一个线性方程。因此可以比较解，狄利克雷问题至多有一个解，且$\min g \le u \le \max g$（@thm:eql-comparison，@cor:eql-unique）。
- 设$T$连续且紧致。若所有满足$x = t \, T(x)$且具有$0 \le t \le 1$的解均位于同一个球内，则$T$存在不动点（@thm:eql-leray-schauder）。对于狄利克雷问题，只要$C^{1,\gamma}(\bar U)$中对所有$tg$有界即可（@thm:eql-reduction）。
- 仿射函数都是方程$Qu = 0$的解。若在每个边界点处，导线两侧各有一个平面包围边值，且其斜率至多为$K$，则$|u(x) - u(x_0)| \le K |x - x_0|$（@prop:eql-boundary-gradient）。在半径为$R$的均匀凸区域上，取$K = \sup |\nabla g| + R \sup |D^2 g|$时该结论成立（@lem:eql-bounded-slope）。
- 一个解及其平移解也可以进行比较。因此，边界处斜率的界在内部也成立（@prop:eql-gradient-maximum）。
- 若$\operatorname{div} \nabla G(\nabla u) = 0$和$|\nabla u| \le K$成立，则$u$的导数满足系数有界可测的线性方程。德·乔吉–纳什–莫泽定理给出一直到边界的$[\nabla u]_\gamma$估计（@thm:eql-gradient-holder）。
- 在光滑的均匀凸区域上，每条光滑的边界曲线恰好承载一个膜。它是光滑的，并且在所有图像中面积最小（@thm:eql-minimal-surface）。对每个密度$G$也成立：只要它的矩阵$D^2 G$正定（@cor:eql-divergence-type）。
- 在环$1 < |x| < R$上，外高度为$0$的膜高度不会超过$\operatorname{arcosh} R$（@prop:eql-annulus）。膜不能固定在一个点上（@cor:eql-puncture）。右端项很强时也可以导致没有解（@ex:eql-one-dimension）。
- 每步中冻结系数都会减小面积，接近末尾时误差最多缩小为原来的$\frac{M^2}{1 + M^2}$倍（@prop:eql-frozen，@eq:eql-frozen-rate）。牛顿法的误差按平方减小。方程无解时，两种方法也会在网格上找到一个极小值（@ex:eql-no-film）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W$ | 一个斜率为 $s$ 的图形的 $\sqrt{1 + s^2}$ 值，其在单位面积上的面积 | @sec:eql-opening |
| $\mathcal{A}(u)$ | 函数图像的面积 $u$ | @eq:eql-area |
| $c$ | 两环之间电影的数量，其垂直拉力除以 $2 \pi$ | @eq:eql-first-integral |
| $\operatorname{arcosh} x$ | $\cosh$的逆函数，取值至少为0，当且仅当$\log\bigl(x + \sqrt{x^2 - 1}\bigr)$成立于$x \ge 1$ | @eq:eql-catenoid |
| $Q$ | 一个系数依赖于梯度的拟线性椭圆算子，如Qu | @def:eql-quasilinear |
| $T$ | 兰兰-施劳德定理的映射，对于狄利克雷问题，系数为$a_{ij}(\nabla v)$的解为$Tv$ | @eq:eql-frozen-problem |
| $l^\pm$ | 两个包围边界点处边界值的仿射函数 | @eq:eql-bounded-slope |
| $K$ | 边界平面斜率的上界，因而也是解的梯度的上界 | @eq:eql-bounded-slope |
| $V_g$ | 在网格的每个三角形上都是线性的、且具有给定边界值的连续函数 | @sec:eql-computing |
