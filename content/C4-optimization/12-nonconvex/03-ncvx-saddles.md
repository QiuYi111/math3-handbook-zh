---
title: 二阶条件与鞍点
---

一个ε-平稳点可能是鞍点。本节将第三章的二阶条件转化为方法的目标，并追踪梯度下降法在某个鞍点附近的行进过程。

## 二阶驻点

设$f$属于$C^2$类。由@prop:kkt-second-order-unconstrained可知，局部极小值点$x^*$具有$\nabla f(x^*) = 0$，且其海森矩阵$\nabla^2 f(x^*)$为半正定；临界点若其海森矩阵为正定，则是严格局部极小值点。在有约束条件下，@thm:kkt-second-order检验拉格朗日函数在临界锥上的海森矩阵。我们以第一个条件作为目标。记对称矩阵$H$的最小特征值为$\lambda_{\min}(H)$，因此$H$为半正定当且仅当$\lambda_{\min}(H) \ge 0$。

::: definition def:ncvx-second-order-stationary (二阶驻点)
设$f \colon \mathbb{R}^n \to \mathbb{R}$属于$C^2$类。若$\nabla f(x) = 0$且$\lambda_{\min}(\nabla^2 f(x)) \ge 0$，则称点$x$是$f$的**二阶驻点**。设海森矩阵以常数$\rho$满足利普希茨条件，且$\varepsilon > 0$。称点$x$为ε-二阶驻点，若
$$ \lVert \nabla f(x) \rVert \le \varepsilon \qquad \text{and} \qquad \lambda_{\min} \big( \nabla^2 f(x) \big) \ge -\sqrt{\rho \varepsilon} . $$ {#eq:ncvx-eps-second-order}
:::

::: lean def:ncvx-second-order-stationary
:::

两个容差的量级相同：$\sqrt{\rho \varepsilon}$的单位与海森矩阵相同。这一缩放来自Y. Nesterov和B. Polyak的牛顿法三次正则化，该方法能求出此类点[@nesterov2018第4.1节]。

::: definition def:ncvx-strict-saddle (严格鞍点)
设$f$属于$C^2$类。函数$f$的临界点$x$是一个**严格鞍点**，当且仅当$\lambda_{\min}(\nabla^2 f(x)) < 0$。
:::

::: lean def:ncvx-strict-saddle
:::

在严格鞍点处，存在方向$d$使$d^{\mathsf T} \nabla^2 f(x) d < 0$，这是负曲率方向，且$f$沿该方向二阶下降。所以严格鞍点不是局部极小值点。$C^2$函数的每个临界点，要么是二阶驻点，要么是严格鞍点。问题在于，二阶驻点未必是局部极小值点。函数$f(x, y) = x^2 + y^3$只有一个临界点$0$，其海森矩阵为$\operatorname{diag}(2, 0)$，是半正定的。但当$y < 0$时$f(0, y) = y^3 < 0$。@sec:ncvx-hard表明，一般情形下没有高效的检验能判定这类情况。二阶驻点是方法能够达到的目标。

## 一个具有一个鞍点的函数

函数
$$ f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4 $$ {#eq:ncvx-saddle}
是本章的模型（@fig:ncvx-opening），其海森矩阵为$\operatorname{diag}(1, 3y^2 - 1)$。

::: proposition prop:ncvx-saddle-example (在具有鞍点的函数上的梯度下降) {lean="none: the claims on the critical points and the runs of gradient descent need a long analysis of this function"}
对于函数 @eq:ncvx-saddle：

1. 临界点是$(0, 0)$，它是严格鞍点，以及$(0, \pm 1)$，它们是两个全局极小值点，此时$f = -\frac14$。
2. 在带状区域$S = \{ (x, y) : \lvert y \rvert \le \sqrt3 \}$上，梯度是利普希茨连续的，其利普希茨常数为$L = 8$，以步长$t = \frac18$进行梯度下降法将把$S$映射到自身。
3. 从$S$内出发，若$y_0 > 0$，步长$\frac18$的梯度下降收敛到$(0, 1)$；若$y_0 < 0$，收敛到$(0, -1)$；若$y_0 = 0$，收敛到鞍点$(0, 0)$。
:::

::: proof
1. 当$x = 0$且$y(y^2 - 1) = 0$时，梯度为零。在$0$处，海森矩阵为$\operatorname{diag}(1, -1)$，所以$0$是严格鞍点。在$(0, \pm 1)$处，它是$\operatorname{diag}(1, 2)$。由于$-\frac12 y^2 + \frac14 y^4 = \frac14 (y^2 - 1)^2 - \frac14$，有$f \ge -\frac14$，等号恰在$(0, \pm 1)$处成立。
2. 在$S$上，海森矩阵的特征值为$1$和$3y^2 - 1 \in [-1, 8]$，所以梯度在凸集$S$上是利普希茨的，常数为$L = 8$。取$t = \frac18$走一步，把$(x, y)$映为$(\frac78 x, \varphi(y))$，且
$$ \varphi(y) = y - \frac{y^3 - y}{8} = \frac{y (9 - y^2)}{8} . $$
函数$\varphi$是奇函数，且在$[-\sqrt3, \sqrt3]$上$\varphi'(y) = (9 - 3y^2)/8 \ge 0$。所以$\varphi$在该区间上递增，且$\lvert \varphi(y) \rvert \le \varphi(\sqrt3) = 3\sqrt3/4 < \sqrt3$。
3. 第一个坐标满足$(\frac78)^k x_0 \to 0$。$\varphi$的不动点是$y(1 - y^2) = 0$的解，即$0$和$\pm 1$。设$0 < y < 1$。则$\varphi(y) - y = y(1 - y^2)/8 > 0$且$\varphi(y) < \varphi(1) = 1$，所以序列$y_k$递增且始终小于$1$。其极限是$(0, 1]$中的不动点，所以为$1$。若$1 < y_0 \le \sqrt3$，同理$y_k$递减趋于$1$。负的$y_0$由对称性得到。$y_0 = 0$给出对所有$k$成立的$y_k = 0$。
:::

这个带状区域很重要。若从$y_0 = 3$出发，步长对局部曲率而言太大：$\varphi(3) = 0$，此后迭代点会收敛到鞍点。

## 稳定流形

从这些起点出发，迭代收敛到鞍点。这样的起点构成直线 $y = 0$。它是映射 $g(x, y) = (\frac78 x, \varphi(y))$ 的不动点 $0$ 的稳定流形。导数 $Dg(0) = \operatorname{diag}(\frac78, \frac98)$ 有一个特征值小于 $1$，另一个大于它，因此 $0$ 是 $g$ 的双曲不动点。对于流，N4 证明：这样的集合是切于稳定方向的流形（@thm:lzn-stable-manifold）。@fig:ncvx-stable-manifold 给出了鞍点附近的路径。

::: figure fig:ncvx-stable-manifold {fig=c4-ncvx-stable-manifold width=0.8}
从$x_0 = \pm 1.2$出发，在$y_0 \in \{0, \pm 0.002, \pm 0.02, \pm 0.1, \pm 0.35\}$中每个起点上，以接近$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$鞍点处的步长$\frac18$【原文如此，疑为“步长】做梯度下降：每一步$x$乘以$\frac78$，而在鞍点附近，$y$约乘以$\frac98$。满足$y_0 = 0$的路径停留在直线$y = 0$（即稳定流形）上，并收敛到鞍点。其余路径会靠近鞍点，然后沿$y$轴滑向$(0, \pm 1)$；$\lvert y_0 \rvert$越大，离开得越早。
:::

直线$y = 0$的面积为零，所以随机抽取的初始点以概率$1$避开它。测试`TestRandomStarts`从$[-1, 1]^2$中均匀抽取$1000$个初始点，随机种子为$12$；函数`Run`对每个初始点以步长$\frac18$运行梯度下降，直到$\lVert \nabla f \rVert \le 10^{-10}$。所有初始点都终止于各自$y_0$那一侧的极小点：$504$个在$(0, 1)$，$496$个在$(0, -1)$。迭代点平均在鞍点距离$\frac12$以内花费$3.60$步，最多$56$步。最长的一次运行用了$173$步。

## 缓慢逃离

靠近稳定流形的起点最终会逃逸，但时间较晚。在鞍点附近，$y$每步大约增长$\frac98$倍，因此从$y_0 = \delta$开始，迭代需要约$\log(1/(2\delta))/\log(9/8)$步才能达到$\lvert y \rvert = \frac12$。从$(1, \delta)$可知，在距离鞍点$\frac12$范围内的迭代次数为$9, 29, 48, \dots, 224$次，对应$\delta = 10^{-1}, 10^{-2}, \dots, 10^{-12}$（`TestSlowEscape`）。在$\delta$中每增加一个因子$10$，大约需要$19.5$步，正如@fig:ncvx-slow-escape所示。

::: figure fig:ncvx-slow-escape {fig=c4-ncvx-slow-escape width=0.8}
从$(1, \delta)$出发，以步长$\frac18$对@eq:ncvx-saddle的鞍点做梯度下降，其迭代点落在鞍点距离$\frac12$以内的个数，随$\delta = 10^{-1}, \dots, 10^{-12}$变化（横轴为对数坐标）。圆点是这些计数$9, 29, 48, \dots, 224$。直线是$\log(1/(2\delta))/\log(\frac98)$，在$\delta$每变化一个因子$10$时的斜率为$19.55$。在鞍点附近花费的时间按$\log(1/\delta)$增长。
:::

该常数为$1/\log(1 + t \lvert \lambda_{\min} \rvert)$，当负曲率较弱时值较大，路径可能连续经过多个鞍点。

::: check chk:ncvx-saddles
设$f(x, y) = x^2 + y^3$定义在带状区域$\lvert y \rvert \le \frac16$上。证明$0$是一个二阶驻点，但不是局部极小点。从$(1, y_0)$出发、步长取$t = \frac14$且满足$0 < y_0 \le \frac16$时做梯度下降。迭代点会去向哪里？收敛到$0$的初始点集合面积是否为零？@def:ncvx-strict-saddle中的哪个假设失效？
:::
