---
title: 本章小结
---

- 具有可测系数$A$的方程$-A : D^2 u = f$没有弱形式。对$A = I + b \, \frac{x \otimes x}{|x|^2}$，函数$|x|^\gamma - 1$是带有$f = 0$的狄利克雷问题的第二个解。它属于$W^{2,p}(B_1)$当且仅当$p < \frac{n}{2 - \gamma}$，而该极限低于$n$（@prop:eks-nonuniqueness）。
- 在上接触集的一个点处，有一个平面从上方与图形相切（@def:eks-contact）。这些平面的斜率构成一个球体（@lem:eks-contact），该球体的体积至多等于$|\det D^2 u|$的积分。
- 若$u \le 0$在$\partial U$上成立，则亚历山德罗夫最大值原理用$C_n \, \frac{d}{a_0} \, \lVert f_+ \rVert_{L^n}$给出$\max u$的界，对$u \in W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$成立，且积分只取在$u$较大的集合上（@thm:eks-abp）。它在有界漂移下也成立（@prop:eks-abp-drift）。
- 对$c \ge 0$，$W^{2,n}_{\mathrm{loc}}(U) \cap C(\bar U)$中的强解唯一（@cor:eks-uniqueness）。在小体积区域内，$c$可取任意符号（@prop:eks-small-volume）。
- 若$A$在$\bar U$上连续且$\partial U$光滑，则对每个$f \in L^p(U)$、$p \ge n$、$p > 1$，$Lu = f$在边界$\partial U$上满足$u = 0$，在$W^{2,p}(U)$中恰有一个解（@thm:eks-solvability）。
- 一个障碍（@lem:eks-barrier）和最大值原理表明：若超解$u \ge 0$在$Q_3$内某处至多为$1$，则它在$Q_1$中测度至少为$\mu$的集合上不超过$M$（@lem:eks-measure）。
- 一个覆盖引理（@lem:eks-covering）将其推广到所有尺度。因此$|\{ u > t \} \cap Q_1|$按$t^{-\varepsilon}$衰减（@thm:eks-weak-harnack）。若$\frac{a_1}{a_0}$很大，指数必须很小（@ex:eks-decay）。
- 解满足哈纳克不等式（@thm:eks-harnack），且是赫尔德连续的（@thm:eks-holder），其常数只依赖于$n$、$a_0$和$a_1$。
- $F(D^2 u) = 0$的解之差满足系数有界的线性方程。因此$C^2$类解在$C^{1,\gamma}$中有估计，无需$F$的凸性（@prop:eks-c1-estimate）。
- 九个网格点恰在$a_{11}, a_{22} \ge |a_{12}|$时足以构成单调格式。对一切旋转坐标轴都成立，当且仅当特征值之比不超过$3 + 2 \sqrt2$（@prop:eks-nine-points）。对光滑解，误差为$h^2$阶（@prop:eks-convergence）。权重给出随机游走的概率（@eq:eks-walk）。

## 记号

| 记号 | 含义 | 小节 |
| --- | --- | --- |
| $A : D^2 u$ | 系数$a_{ij}$与$u$的二阶导数乘积之和 | @sec:eks-opening |
| $\Gamma^+$ | 函数的上接触集，即平面从上方与图形相切的点 | @sec:eks-abp |
| $C_n$ | 亚历山德罗夫最大值原理中的常数$1/(n \omega_n^{1/n})$ | @sec:eks-abp |
| $Q_l$ | 中心为0、边长为$l$的闭立方体 | @sec:eks-measure |
| $Q_l(x_0)$ | 中心为$x_0$、边长为$l$的闭立方体 | @sec:eks-measure |
| $\varphi$ | 障碍函数，在$Q_3$上至少为2，在$Q_1$外为下解 | @sec:eks-measure |
| $M$ | 障碍的最大值，即测度估计中的高度 | @sec:eks-measure |
| $\mu$ | 超解低于$M$的$Q_1$部分的测度的下界 | @sec:eks-measure |
| $\varepsilon$ | 超解取大值的集合衰减中的指数 | @sec:eks-covering |
| $\mathcal{S}$ | 对称的$n \times n$矩阵空间 | @sec:eks-nonlinear |
| $F$ | 对称矩阵的函数，即完全非线性方程的左边 | @sec:eks-nonlinear |
| $F_{ij}$ | $F$对其矩阵第$ij$个元素的导数 | @sec:eks-nonlinear |
| $\delta_e^2 u$ | 网格函数沿方向$e$的二阶差分 | @sec:eks-computing |
| $w_e$ | 方向$e$在差分格式中的权重 | @sec:eks-computing |
| $L_h$ | 步长为$h$的差分算子 | @sec:eks-computing |
