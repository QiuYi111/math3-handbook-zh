---
title: 西蒙斯锥与伯恩斯坦问题
---

$\mathbb{R}^3$中面积最小的曲面没有角点和尖端。在$\mathbb{R}^8$中这不对，第一个例子是三维球面乘积上的锥体。@fig:scon-opening展示了三个此类锥面的问题。具有锥体对称性的每个曲面都对应四分之一平面中的一条曲线，而锥体对应其中的对角线。从同一点到坐标轴的另一条曲线，费用会更低吗？

::: figure fig:scon-opening {fig=n20-scon-opening width=0.95}
四分之一平面中权重为$(uv)^k$的曲线。从$(1, 1)$到$0$的直线是锥面。另一条曲线是平衡曲面，终点在轴上。(a)$k = 1$：它的费用低于对角线。(b)$k = 2$：它的费用比对角线低$0.00003$。(c)$k = 3$：在计算中，从轴上出发的平衡曲线不与对角线相交。由@prop:scon-curves知，对角线的费用最低。
:::

本章证明本卷的主要定理：在$\mathbb{R}^n$中，周长最小的集合在$n \le 7$时边界光滑，在$n$较大时，其奇点集的维数至多为$n - 8$。本章还证明数值$8$是正确的。另一个问题有相同的答案：定义在整个$\mathbb{R}^m$上、且图像为极小曲面的函数，在$m \le 7$时是仿射的。

## 目标

学完本章后，你可以：

- 把具有对称性的曲面面积计算为加权长度；
- 计算面积的二阶变分，并检验一个极小超曲面的稳定性；
- 推导西蒙斯恒等式，并在例子中检验；
- 证明：当$3 \le n \le 7$时，$\mathbb{R}^n$中的稳定极小锥是超平面；
- 由第11章的定理证明周长极小集的边界正则性定理；
- 证明：若存在向量场，其散度具有定号性，则该集合具有最小周长；
- 证明伯恩斯坦定理在$7$维以内成立，以及莫泽定理在所有维数下成立；
- 区分哪些较新的结果已发表，哪些仍是断言；
- 计算加权长度最小的曲线，以及二阶变分的第一个特征值。

## 先决条件

来自G4：向量场的流与流形上的斯托克斯定理（@thm:stk-stokes）。来自N11：极小曲面方程（@def:eql-minimal-surface），以及系数有界可测的方程的刘维尔定理（@cor:edg-liouville）。

来自第3章：面积公式（@thm:arco-area）。来自第6章：周长（@def:fper-perimeter），高斯-格林公式（@eq:fper-normal），以及光滑边界集合的周长（@prop:fper-lipschitz）。

来自第11章：周长极小集及其奇点集（@def:mnsr-minimizer、@cor:mnsr-reduced-regular），锥作为极限（@thm:mnsr-cones、@cor:mnsr-regular-cone），与直线的乘积（@lem:mnsr-product），维数约化（@thm:mnsr-dimension-reduction），低维中的锥（@prop:mnsr-cones-low），以及图像（@thm:mnsr-graph-minimizes）。第12.5节还提到了@thm:mnsr-epsilon，两个习题用到@prop:mnsr-density和@thm:mnsr-lipschitz-smooth。

“第12.3节”等说法指本章。始终用$n$表示空间的维数，所以超曲面的维数是$n - 1$。平均曲率$H$是主曲率的*和*。$\mathbb{R}^n$中单位球的体积是$\omega_n$，$S^k$是$\mathbb{R}^{k+1}$中的单位球面。集合$E$在开集$W$中的周长是$P(E; W)$。
