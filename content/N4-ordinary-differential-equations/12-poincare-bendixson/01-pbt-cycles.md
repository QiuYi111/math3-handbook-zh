---
title: 周期轨道与极限环
---

本章中，$W$是$\mathbb{R}^2$中的开集，$\mathbf{f} \colon W \to \mathbb{R}^2$属于$C^1$类，我们研究自治系统
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:pbt-system}
及其流$\varphi$（@def:exu-flow）。第11章发现，保守系统以及Lotka-Volterra系统的中心附近有闭合轨道族。本节讨论另一种闭合轨道，它们会吸引附近的轨道。

## 周期轨道

::: definition def:pbt-periodic-orbit (周期轨道)
若解$\mathbf{x}$是@eq:pbt-system的解，定义在$\mathbb{R}$上，不是常数，且存在$T > 0$使$\mathbf{x}(t + T) = \mathbf{x}(t)$对所有$t$成立，则称它是周期解。满足条件的最小的$T$称为它的周期，它的轨道称为**周期轨道**，也叫闭轨道。
:::

::: lean def:pbt-periodic-orbit
:::

由@exr:exu-periodic，若一条非常数解在$t_1 < t_2$两个时刻经过同一点，且不是常数，它就是周期解，并且存在最小周期。用流的记号说，若$\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$，且$\varphi_t(\boldsymbol{\xi}) \ne \boldsymbol{\xi}$对所有$0 < t < T$成立，则$\boldsymbol{\xi}$位于周期为$T$的周期轨道上。在Mathlib中，对映射$\varphi_T$来说这就是`Function.IsPeriodicPt`。周期轨道$\Gamma$是区间$[0, T]$的像，它是一条$C^1$类的简单闭曲线，其切向量$\mathbf{f}$处处不为零。当$\mathbf{f}$属于$C^2$类且该曲线内部在$W$内时，由@thm:phpl-orbit-encloses，其内部含有平衡点。

第11章的闭合轨道成族出现。对于单摆和Lotka-Volterra系统，每条闭合轨道都是某个第一积分的等值线，附近的等值线也是闭合轨道。线性中心也是如此。事实上，线性系统$\mathbf{x}' = A\mathbf{x}$绝不会有孤立的闭合轨道：如果$\mathbf{x}(t)$是周期的，那么对每个$c > 0$，$c\,\mathbf{x}(t)$也是周期的。

::: definition def:pbt-limit-cycle (极限环)
周期轨道$\Gamma$是**极限环**，如果$\Gamma$的某个邻域内没有其他周期轨道。如果它有邻域$U$，使得对每个$\boldsymbol{\xi} \in U$，当$t \to \infty$时$\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \Gamma) \to 0$，则称它是*吸引的*；如果同样的结论在$t \to -\infty$时成立，则称它是*排斥的*。
:::

::: lean def:pbt-limit-cycle
:::

## 极坐标形式的极限环

最简单的极限环来自在极坐标$x = r \cos \theta$、$y = r \sin \theta$下容易写出的系统。沿满足$r > 0$的解对$r^2 = x^2 + y^2$和$\tan \theta = y / x$求导，得到
$$ r r' = x x' + y y' , \qquad r^2 \theta' = x y' - y x' . $$ {#eq:pbt-polar-rules}

::: example ex:pbt-polar (吸引的圆)
考虑
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x . $$ {#eq:pbt-polar}
由@eq:pbt-polar-rules，$r r' = r^2 (1 - r^2)$和$r^2 \theta' = r^2$成立，所以对$r > 0$
$$ r' = r (1 - r^2) , \qquad \theta' = 1 . $$
这两个方程互不耦合。角度以速度$1$转动，而$r$在$u = r^2$中满足逻辑方程：$u' = 2u(1 - u)$，其解为
$$ r(t) = \big( 1 + (r_0^{-2} - 1) e^{-2t} \big)^{-1/2} , \qquad r(0) = r_0 > 0 . $$ {#eq:pbt-polar-solution}
当$r_0 = 1$时，这是单位圆$\Gamma$上的周期解$(\cos(t + \theta_0), \sin(t + \theta_0))$，周期为$2\pi$。当$0 < r_0 < 1$时半径增大到$1$，当$r_0 > 1$时半径减小到$1$。因此除平衡点$\mathbf{0}$外，每条轨道都螺旋趋近于$\Gamma$，如@fig:pbt-polar所示。唯一的周期轨道是$\Gamma$，因为周期轨道的半径是周期的，而在除$\Gamma$以外的每条轨道上半径都是单调的。所以$\Gamma$是吸引极限环。
:::

::: figure fig:pbt-polar {fig=n4-pbt-polar panels=2 width=1.0}
系统@eq:pbt-polar。（a）两条轨道螺旋趋近于单位圆（加粗）；一条从原点附近出发，另一条从外部出发。（b）对几个初始半径，@eq:pbt-polar-solution的半径$r(t)$：它增大或减小到$1$。
:::

同样的论证适用于$r' = r\,h(r)$、$\theta' = 1$，其中$h$是任意$C^1$类函数。若$\rho > 0$是$h$的零点，则圆$r = \rho$是一条周期轨道。当$h$在$\rho$处从$+$变为$-$时它吸引；当$h$从$-$变为$+$时它排斥。当$h$不变号时，它从一侧吸引、从另一侧排斥。例如，$r' = r(1 - r)(2 - r)$在$r = 1$处有一个排斥圆，在$r = 2$处有一个吸引圆。

第10章通过LaSalle原理（@ex:lyap-lasalle-circle）研究了$x_1' = x_2$、$x_2' = -x_1 + x_2(1 - x_1^2 - x_2^2)$的极限环；第9章发现当焦点失去稳定性时会诞生小的极限环（@thm:lzn-hopf）。在所有这些例子中，极限环都是圆或接近圆的，且事先已知。对于范德波尔方程来说则不然。

## 范德波尔振子

设$\mu > 0$。**范德波尔方程**$x'' - \mu (1 - x^2) x' + x = 0$是系统
$$ x' = y , \qquad y' = -x + \mu (1 - x^2) y , $$ {#eq:pbt-van-der-pol}
第11章把它记作@eq:phpl-van-der-pol。它唯一的平衡点是$\mathbf{0}$，在这一点雅可比矩阵$\begin{pmatrix} 0 & 1 \\ -1 & \mu \end{pmatrix}$的迹为$\mu > 0$，行列式为$1$。两个特征值的实部都为正，所以$\mathbf{0}$排斥（@prop:lzn-repelling）：当$\mu < 2$时是不稳定焦点，当$\mu \ge 2$时是不稳定节点。

无阻尼振子的能量$E = \frac12 (x^2 + y^2)$可解释其余部分。沿解有
$$ \frac{d E}{dt} = x y + y \big( -x + \mu (1 - x^2) y \big) = \mu (1 - x^2) y^2 . $$
在带形区域$|x| < 1$内摩擦输入能量，在带外摩擦输出能量。小轨道大部分时间处在带内，于是变大；大轨道大部分时间处在带外，于是变小。介于两者之间，我们预期存在一条闭合轨道，在一圈中能量的输入与输出相平衡。@fig:pbt-opening展示了$\mu = 1$时的情形。@sec:pbt-trapping证明了它对每个$\mu > 0$都存在（@prop:pbt-van-der-pol），@sec:pbt-poincare-map则说明它唯一，且吸引除$\mathbf{0}$以外的所有其他轨道。

当$\mu$较小时，极限环接近半径为$2$的圆，其周期接近$2\pi$。简单的能量平衡可以说明原因。在圆$x = R \cos t$上，按$y = -R \sin t$，转一圈获得的能量是
$$ \int_0^{2\pi} \mu (1 - R^2 \cos^2 t) R^2 \sin^2 t \, dt = \mu \pi R^2 \Big( 1 - \frac{R^2}{4} \Big) , $$
它在$R = 2$时为零。这些数据说明了这一点：当$\mu = 0.1$时循环达到$|x| = 2.0001$，当$\mu = 1$时达到$|x| = 2.009$。当$\mu$较大时，循环的形状会改变，如@sec:pbt-poincare-map所示。

::: check chk:pbt-cycles
1. 求$r' = r (r^2 - 1)(4 - r^2)$、$\theta' = 1$的周期轨道，并指出哪些是吸引的。
2. 为何线性系统$\mathbf{x}' = A\mathbf{x}$不能有极限环？
3. 在范德波尔系统中，伴随$\mu = 1$，能量$E$在点$(2, 1)$是增加还是减少？
:::
