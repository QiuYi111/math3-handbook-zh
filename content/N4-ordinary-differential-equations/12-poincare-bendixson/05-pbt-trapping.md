---
title: 捕获区域
---

要使用@thm:pbt-poincare-bendixson，我们需要一个始终处于紧集中的解，以及理由说明其极限集不包含平衡点。这两点都来自流动进入且无法离开的区域。

::: definition def:pbt-trapping (捕获区域)
一个**捕获区域**是@eq:pbt-system的一个紧集$K \subseteq W$，该集合是正不变的：对所有$\boldsymbol{\xi} \in K$和$t \ge 0$，存在$\varphi_t(\boldsymbol{\xi})$且位于$K$中。
:::

::: lean def:pbt-trapping
:::

只需检查边界即可。

::: lemma lem:pbt-boundary (检查边界)
设$K \subseteq W$为紧集，且假设边界$K$上的每一点$\mathbf{q}$都有一个$\delta > 0$，满足$\varphi_t(\mathbf{q}) \in K$对$0 \le t < \delta$成立。则$K$是一个捕获区域。
:::

::: proof
设 $\boldsymbol{\xi} \in K$，设 $t^*$为时间 $s$在存在区间内满足 $\varphi_t(\boldsymbol{\xi}) \in K$的上确界，对于 $0 \le t \le s$。当解保持在紧集 $K$中时，由 @thm:exu-blowup可知其不会终止，因此若 $t^* < \infty$，则解在 $t^*$处存在，且 $\mathbf{q} = \varphi_{t^*}(\boldsymbol{\xi}) \in K$因为 $K$是闭集。若 $\mathbf{q}$是 $K$的内点，则由连续性可知解在 $K$中再持续一段很短的时间。若 $\mathbf{q}$位于边界上，则由假设可知解在 $K$中持续到 $t^* \le t < t^* + \delta$。这两种情况均与 $t^*$的选择矛盾，故 $t^* = \infty$。
:::

该假设在边界的一段光滑部分上的某一点$\mathbf{q}$成立，当$\mathbf{f}(\mathbf{q})$严格指向$K$时，在边界本身是轨道一段的部分也成立。在角点以及$\mathbf{f}$与边界相切的点上，则需要单独考虑。

## 一个环形区域

::: example ex:pbt-annulus (环形中的一个循环)
考虑
$$ x' = x - y - x^3 , \qquad y' = x + y - y^3 . $$ {#eq:pbt-annulus}
由@eq:pbt-polar-rules，
$$ r r' = x^2 - x^4 + y^2 - y^4 = r^2 - r^4 c(\theta) , \qquad c(\theta) = \cos^4 \theta + \sin^4 \theta , $$
且$c(\theta) = 1 - \frac12 \sin^2 2\theta$位于$[\frac12, 1]$中。也$r^2 \theta' = x y' - y x' = r^2 + x y (x^2 - y^2)$，因此
$$ \theta' = 1 + \tfrac14 r^2 \sin 4\theta \ge 1 - \tfrac14 r^2 . $$
在圆$r = \frac12$上得到$r' = \frac12 (1 - \frac14 c) > 0$，在圆$r = \frac32$上得到$r' = \frac32 (1 - \frac94 c) < 0$，因为$\frac94 c \ge \frac98$。因此，向量场在两条圆周上都严格指向闭环形区域$K = \{ \frac12 \le r \le \frac32 \}$，因此由@lem:pbt-boundary可知$K$是捕获区域。在$K$中有$\theta' \ge 1 - \frac{9}{16} > 0$，所以$K$内没有平衡点。对任意$\boldsymbol{\xi} \in K$，极限集$\omega(\boldsymbol{\xi})$都位于$K$内，由@thm:pbt-poincare-bendixson可知它是周期轨道。

只有一个。在周期轨道半径最小的点处，$r' = 0$，因此$r^2 c(\theta) = 1$和$r \ge 1$。在半径最大的点处，同样有$r^2 c(\theta) = 1$，且$r \le \sqrt 2$。所以，$K$中的每一条周期轨道都位于环形区域$D = \{ 0.9 < r < 1.5 \}$内，其中的发散量$2 - 3r^2$为负。由@exr:phpl-dulac-annulus并取杜拉克函数$B = 1$可知，圆环$D$内至多有一条闭轨道。算出的周期轨道周期为$6.8513$，并达到$|x| = 1.1470$。
:::

## 排斥的平衡点

一个捕获区域可以包含平衡点，只要没有极限集能包含它们。

::: theorem thm:pbt-trapping (捕获区域中的周期轨道)
设$K$是一个包含非平衡点的捕获区域，且$K$内的每一个平衡点均为排斥型：其雅可比矩阵的两个特征值的实部均大于零。则$K$中包含一个周期轨道。
:::

::: proof
设$\boldsymbol{\xi} \in K$为一个非平衡点，其解在$K$中保持$t \ge 0$。假设$\omega(\boldsymbol{\xi})$包含一个平衡点$\mathbf{p}$，且令$\delta$、$C$和$\mu$如@prop:lzn-repelling所述。存在时间$t_k \to \infty$满足$|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{p}| < \delta$，然后
$$ |\boldsymbol{\xi} - \mathbf{p}| = |\varphi_{-t_k}(\varphi_{t_k}(\boldsymbol{\xi})) - \mathbf{p}| \le C e^{-\mu t_k} \delta \to 0 . $$
所以$\boldsymbol{\xi} = \mathbf{p}$，矛盾。因此$\omega(\boldsymbol{\xi})$中没有平衡点，由@thm:pbt-poincare-bendixson可知，它是在$K$中的周期轨道。
:::

在平面内，一个$2 \times 2$矩阵的两个特征值实部都为正，当且仅当它的迹和行列式都为正（@sec:lsys-planar）。该定理并未说明有多少个周期轨道；由@thm:phpl-orbit-encloses可知，每个周期轨道都环绕一个平衡点。

::: example ex:pbt-glycolysis (糖酵解中的振荡现象)
塞尔科夫提出的糖酵解步骤模型，即细胞中糖的分解过程，是
$$ x' = -x + a y + x^2 y , \qquad y' = b - a y - x^2 y , $$ {#eq:pbt-glycolysis}
其中$x$和$y$是两种化学物质ADP和F6P的浓度，且$a, b > 0$。两条零线分别为$y = x / (a + x^2)$，其中$x' = 0$，和$y = b / (a + x^2)$，其中$y' = 0$。将两式相加得$(x + y)' = b - x$，所以唯一的平衡点是$\mathbf{p} = (b, b / (a + b^2))$。其雅可比矩阵为
$$ \begin{pmatrix} -1 + 2xy & a + x^2 \\ -2xy & -(a + x^2) \end{pmatrix} , $$
它在$\mathbf{p}$处的行列式为$a + b^2 > 0$，迹为
$$ \tau = -\frac{b^4 + (2a - 1) b^2 + a + a^2}{a + b^2} . $$
对于$a = 0.08$和$b = 0.6$，分子是$0.1296 - 0.3024 + 0.0864 = -0.0864$，所以$\tau > 0$且$\mathbf{p}$排斥。

一个捕获区域是@fig:pbt-glycolysis的五边形$K$，由五条线段围成。

- 在$x = 0$和$0 \le y \le b/a$这一侧，我们有$x' = a y \ge 0$。
- 在边$y = 0$上，我们有$y' = b > 0$。
- 在$y = b/a$和$0 \le x \le b$这一侧，我们有$y' = -x^2 b / a \le 0$。
- 从角点$(b, b/a)$出发，一条斜率为$-1$的边下降到零线$y = x/(a + x^2)$。在其上$x \ge b$，所以$(x + y)' = b - x \le 0$。
- 从那里开始，一条竖直的边向下延伸至$x$轴。在该边上$y \le x / (a + x^2)$，因此$x' \le 0$。

所以，在每一点处，向量场都指向$K$内部，或沿其边界指向。向量场与边界相切的点需要单独检查@lem:pbt-boundary，@exr:pbt-glycolysis-corners正是这样做的。由@thm:pbt-trapping可知，$K$包含一个周期轨道。计算出的周期轨道周期为$9.6226$，其中$x$在$0.245$和$1.518$之间。浓度发生振荡，就像在酵母细胞中一样。
:::

::: figure fig:pbt-glycolysis {fig=n4-pbt-glycolysis width=0.7}
糖酵解模型@eq:pbt-glycolysis，其中$a = 0.08$，$b = 0.6$。五边形$K$（灰色）是捕获区域，零线为虚线，平衡点$\mathbf{p}$是排斥的。来自内部和外部的解都趋向该周期轨道（强调色）。
:::

## 范德波尔周期轨道

对于范德波尔系统，任何圆或多边形都不能作为捕获区域，因为流绕原点转向，且摩擦项变号。该方程是 **李纳德方程** $x'' + g(x) x' + h(x) = 0$在$g(x) = \mu (x^2 - 1)$，$h(x) = x$时的情形，李纳德的变量替换给出了更好的平面。设
$$ F(x) = \mu \Big( \frac{x^3}{3} - x \Big) , \qquad y = x' + F(x) . $$
于是对$x'' - \mu (1 - x^2) x' + x = 0$的每个解都有$y' = x'' + \mu (x^2 - 1) x' = -x$，所以
$$ x' = y - F(x) , \qquad y' = -x . $$ {#eq:pbt-lienard-plane}
映射$(x, x') \mapsto (x, x' + F(x))$是平面的微分同胚，它把@eq:pbt-van-der-pol的轨道映到@eq:pbt-lienard-plane的轨道，所以周期轨道一一对应。该系统是对称的：由于$F$是奇函数，$(x(t), y(t))$是解当且仅当$(-x(t), -y(t))$是解。

::: proposition prop:pbt-van-der-pol (范德波尔方程有一个周期轨道。)
对每个$\mu > 0$，范德波尔系统@eq:pbt-van-der-pol都有一条周期轨道。
:::

::: proof
我们在@eq:pbt-lienard-plane的平面中考虑，记$E = \frac12 (x^2 + y^2)$，于是
$$ \frac{dE}{dt} = x (y - F(x)) - y x = -x F(x) , \qquad dE = F(x) \, dy . $$ {#eq:pbt-lienard-energy}
在$x > 0$中，第二种形式沿解成立，其中$y' = -x < 0$，且$y$可以作为一个参数。

*半轨道。* 设$\alpha > 0$。从$(0, \alpha)$出发的解向右运动，且$x' = \alpha > 0$。当它位于曲线$y = F(x)$上方时，它向右下方运动。由于那里有$y \le \alpha$，所以$x$保持在$F(x) = \alpha$的根之下，且$y' = -x$远离$0$，因此解会到达曲线。它竖直穿过曲线，然后在曲线下方继续向左下方运动，直到到达$y$轴上的点$(0, -\beta)$，其中$\beta > 0$。称这条半轨道为$\Gamma_\alpha^+$。在它上面，$x$先增大到最大值再减小，而$y$减小。

*能量平衡。* 沿 $\Gamma_\alpha^+$，
$$ \tfrac12 (\beta^2 - \alpha^2) = \Delta E . $$
设$b = 2\sqrt3$，其中$F(b) = 6 \sqrt3 \mu$，$b^2/2 = 6$，并设$\alpha \ge 7 + 6\sqrt3 \mu$。在$[0, b]$上有$F \le F(b)$。在$\Gamma_\alpha^+$的上半部分，当$y \ge \alpha - 6$且$0 \le x \le b$时，有$y - F(x) \ge 1$和$|dy/dx| = x / (y - F(x)) \le x$，所以$y \ge \alpha - x^2/2 \ge \alpha - 6$。因此，半轨道在点$(b, y_1)$处到达$x = b$，其中$y_1 \ge \alpha - 6$，并在点$(b, y_2)$处回到$x = b$，其中$y_2 < F(b)$。在这两点处把$\Gamma_\alpha^+$分成三段。

1. 在第一段上，$dt = dx / (y - F)$，其中$y - F \ge 1$，且$-x F(x) = \mu x^2 (1 - x^2/3)$仅在$0 < x < \sqrt 3$时为正。所以
$$ \Delta E_1 \le \int_0^{\sqrt3} \mu x^2 \Big( 1 - \frac{x^2}{3} \Big) dx = \frac{2\sqrt3}{5} \mu . $$
2. 在第二段$x \ge b$中，所以$F(x) \ge F(b)$，且$y$从$y_1$降到$y_2$。由@eq:pbt-lienard-energy，
$$ \Delta E_2 = -\int_{y_2}^{y_1} F \, dy \le -6\sqrt3 \mu \, (y_1 - y_2) \le -6\sqrt3 \mu \, (\alpha - 6 - 6\sqrt3 \mu) . $$
3. 在第三段上，$0 \le x \le b$，且$-F(x) \le -F(1) = \frac23 \mu$，同时$y$从$y_2 < 6\sqrt3\mu$降到$-\beta$。所以
$$ \Delta E_3 = \int_{-\beta}^{y_2} (-F) \, dy \le \tfrac23 \mu \, (6\sqrt3 \mu + \beta) . $$

相加，并写出$\frac23 \mu \beta = \frac23 \mu (\beta - \alpha) + \frac23 \mu \alpha$，
$$ (\beta - \alpha) \Big( \frac{\beta + \alpha}{2} - \frac{2\mu}{3} \Big) \le c - \Big( 6\sqrt3 - \frac23 \Big) \mu \alpha , $$ {#eq:pbt-lienard-balance}
其中$c = \frac{2\sqrt3}{5} \mu + 36\sqrt3 \mu + (108 + 4\sqrt3) \mu^2$不依赖于$\alpha$。选取$\alpha$充分大，使右边为负，且$\alpha > \frac23 \mu$。若$\beta \ge \alpha$，则左边至少为$0$。所以$\beta < \alpha$。

*捕获区域。* 由对称性，从$(0, -\alpha)$出发的解沿镜像$\Gamma_\alpha^- = -\Gamma_\alpha^+$运动到$(0, \beta)$。由于$y$在每条半轨道上单调，$\Gamma_\alpha^+$是图像$x = X(y) > 0$，$-\beta < y < \alpha$，而$\Gamma_\alpha^-$是图像$x = -X(-y)$，$-\alpha < y < \beta$。令$X_+ = X$在$(-\beta, \alpha)$上取值，在其他处取$X_+ = 0$，并令$X_-(y) = X_+(-y)$。于是
$$ K = \{ (x, y) : -\alpha \le y \le \alpha , \ -X_-(y) \le x \le X_+(y) \} $$
是紧集。它的边界由两条半轨道和两条线段$\{0\} \times [\beta, \alpha]$与$\{0\} \times [-\alpha, -\beta]$组成，如@fig:pbt-trapping所示。半轨道上的解一直留在该轨道上，直到到达$y$轴。在上线段上，向量场为$(y, 0)$，其中$y > 0$；在下线段上，向量场为$(y, 0)$，其中$y < 0$；两种情况下都指向$K$内部。由@lem:pbt-boundary可知，$K$是捕获区域。

*平衡点。* @eq:pbt-lienard-plane的唯一平衡点是$\mathbf{0}$，其雅可比矩阵为$\begin{pmatrix} \mu & 1 \\ -1 & 0 \end{pmatrix}$，迹$\mu$和行列式$1$都为正。所以它是排斥的，由@thm:pbt-trapping可知，$K$中存在周期轨道。
:::

::: figure fig:pbt-trapping {fig=n4-pbt-trapping width=0.7}
$K$（灰色）是@prop:pbt-van-der-pol在 Lienard 平面中、对$\mu = 1$的证明所用的捕获区域，其中$\alpha = 4$。从$(0, 4)$出发的半轨道穿过三次曲线$y = F(x)$（虚线），在$(0, -\beta)$处到达$y$轴，其中$\beta < 4$；其镜像闭合该区域。周期轨道（强调色）位于其内部。证明中的粗略界在这里需要$\alpha > 18.3$。
:::

映射$\alpha \mapsto \beta$给出了证明的另一种视角。当$\alpha$较小时，半轨道留在带域$|x| < \sqrt 3$内，那里$dE/dt = -x F(x) > 0$，所以$\beta > \alpha$。当$\alpha$较大时，证明给出$\beta < \alpha$。该映射连续，所以有不动点$\alpha^*$，从$(0, \alpha^*)$出发的半轨道及其镜像构成闭轨道。该证明只给出存在性。唯一性需要对该映射做更细致的研究，@sec:pbt-poincare-map给出了这一结果。

::: check chk:pbt-trapping
1. 闭合圆盘$r \le 2$是否是@eq:pbt-polar的捕获区域？它是否满足@thm:pbt-trapping的条件？
2. 对于@ex:pbt-annulus所表示的环形区域，为何@thm:pbt-poincare-bendixson可直接适用，而无需使用@thm:pbt-trapping？
3. 在$\mu = 1$的李纳德平面中，计算$dE/dt$在点$(2, 0)$处的值。能量会增加吗？
:::
