---
title: 二维
---

## 降维方法

$\mathbb{R}^2$上的函数也可以看成不依赖第三个变量的$\mathbb{R}^3$上的函数。波动方程的解也是如此。哈达玛把从$n + 1$维的公式过渡到$n$维的公式称为**降维法**[@hadamard1923]。我们把它用于基尔霍夫公式。$\mathbb{R}^3$中的球面$\partial B(x, t)$这时位于$\mathbb{R}^2$中圆盘$B(x, t)$的上方，如@fig:pwv-descent所示，球面上的积分就变成圆盘上的积分。

::: theorem thm:pwv-poisson (二维的泊松公式) {lean="none: needs Kirchhoff's formula and the method of descent, which Mathlib does not have"}
设$g \in C^3(\mathbb{R}^2)$，$h \in C^2(\mathbb{R}^2)$。在$\mathbb{R}^2 \times [0, \infty)$上存在唯一的$C^2$类函数$u$，满足$u_{tt} = \Delta u$、$u(x, 0) = g(x)$和$u_t(x, 0) = h(x)$。对于$t > 0$，它是
$$ u(x, t) = \frac{1}{2\pi} \frac{\partial}{\partial t} \int_{B(x, t)} \frac{g(y)}{\sqrt{t^2 - |y - x|^2}} \, dy + \frac{1}{2\pi} \int_{B(x, t)} \frac{h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson}
另一种形式，不包含$t$中的导数，是
$$ u(x, t) = \frac{1}{2\pi t} \int_{B(x, t)} \frac{g(y) + \nabla g(y) \cdot (y - x) + t \, h(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-poisson-disc}
:::

这是**波动方程的泊松公式**。

::: proof
*存在性。* 对$w$在$\mathbb{R}^2$上，令$\bar w(x_1, x_2, x_3) = w(x_1, x_2)$。则$\bar g \in C^3(\mathbb{R}^3)$，$\bar h \in C^2(\mathbb{R}^3)$。设$\bar u$是@thm:pwv-kirchhoff在这组数据下的解。数据在$x_3$平移下不变，所以由@eq:pwv-kirchhoff，$\bar u$也不依赖$x_3$。因此$u(x_1, x_2, t) = \bar u(x_1, x_2, 0, t)$是$C^2$类的，具有正确的初值，并且$u_{tt} = \bar u_{tt} = \Delta \bar u = u_{x_1x_1} + u_{x_2x_2}$。

*唯一性。* 若$u$是$C^2$类解，则$\bar u$是$\mathbb{R}^3 \times [0, \infty)$上的$C^2$类解，其初值为$\bar g$和$\bar h$。这样的解只有一个。

*公式。* 设$x \in \mathbb{R}^2$，$w \in C(\mathbb{R}^2)$，对$y \in B(x, t)$设$\gamma(y) = \sqrt{t^2 - |y - x|^2}$。球面$\partial B\big( (x, 0), t \big)$在$\mathbb{R}^3$中由两个图$y_3 = \pm\gamma(y)$和一个圆组成，该圆的面积为$0$。函数$\gamma$的梯度是$-\frac{y - x}{\gamma}$，所以图的面积元素是
$$ \sqrt{1 + |\nabla \gamma|^2} \, dy = \sqrt{1 + \frac{|y - x|^2}{\gamma^2}} \, dy = \frac{t}{\gamma(y)} \, dy . $$
函数$\bar w$在两个图上取值相同，因此
$$ t \, M_{\bar w}\big( (x, 0), t \big) = \frac{t}{4\pi t^2} \cdot 2 \int_{B(x, t)} w(y) \, \frac{t}{\gamma(y)} \, dy = \frac{1}{2\pi} \int_{B(x, t)} \frac{w(y)}{\sqrt{t^2 - |y - x|^2}} \, dy . $$ {#eq:pwv-disc-mean}
由$w = g$和$w = h$代入@eq:pwv-kirchhoff得@eq:pwv-poisson。对于另一种形式，对@eq:pwv-kirchhoff-surface应用相同的步骤。在球面上，函数$\nabla \bar g(y) \cdot (y - x)$不包含$y_3$，因为$\partial \bar g / \partial y_3 = 0$。
:::

::: figure fig:pwv-descent {fig=n9-pwv-descent width=0.75}
圆盘$B(x, t)$和它上方的半球面。圆盘上在$dy$处上方的一小块球面面积为$\frac{t}{\gamma} \, dy$，其中$\gamma = \sqrt{t^2 - |y - x|^2}$是它的高度。圆盘边缘附近的权重较大。
:::

## 惠更斯原理

两个公式仅有一点不同。在$\mathbb{R}^3$中，积分是在一个球面上进行的，而在$\mathbb{R}^2$中，积分是在整个圆盘上进行的。**惠更斯原理**是指出$u(x, t)$仅依赖于$g$、$\nabla g$和$h$在距离$x$恰好为$ct$的点上的值。

::: proposition prop:pwv-huygens (惠更斯原理和有限速度) {lean="none: needs Kirchhoff's and Poisson's formulas for the wave equation, which Mathlib does not have"}
设$c = 1$，设$u$是$C^2$类解，对应初值$g$属于$C^3$类、$h$属于$C^2$类。

1. 在$\mathbb{R}^3$中设$t > 0$。若$g$和$h$在包含球面$\partial B(x, t)$的某个开集中为$0$，则$u(x, t) = 0$。特别地，若在$B(0, a)$外$g$和$h$都为$0$，则当$t \ge |x| + a$时以及当$0 \le t \le |x| - a$时，都有$u(x, t) = 0$。
2. 在$\mathbb{R}^2$中设$g = 0$，设$h \ge 0$在$B(0, a)$外为$0$，但并非处处如此。设$I = \int_{\mathbb{R}^2} h \, dy$。则对所有$x$和所有$t > |x| + a$
$$ 0 < \frac{I}{2\pi t} \le u(x, t) \le \frac{I}{2\pi \sqrt{t^2 - (|x| + a)^2}} . $$ {#eq:pwv-tail}
惠更斯原理在$\mathbb{R}^3$中成立，在$\mathbb{R}^2$中不成立。
3. 在这两种情况下都设$t > 0$。若$g$和$h$在$B(x, t)$中为$0$，则$u(x, t) = 0$。所以没有任何信号比$1$传得更快。
:::

::: proof
*第1部分。* 在球面$g$上，$\nabla g$和$h$为$0$，由@eq:pwv-kirchhoff-surface得$u(x, t) = 0$。对于第二个结论，令$y \in \partial B(x, t)$。若$t > |x| + a$，则$|y| \ge t - |x| > a$；若$0 < t < |x| - a$，则$|y| \ge |x| - t > a$。两种情况中球面都包含在开集$|y| > a$内。因$u$连续，故等号成立。

*第二部分.* 对于$t > |x| + a$，圆盘$B(x, t)$包含$B(0, a)$。对于$|y| < a$，有$0 \le |y - x| \le |x| + a$，所以权$\frac{1}{\sqrt{t^2 - |y - x|^2}}$介于$\frac1t$和$\frac{1}{\sqrt{t^2 - (|x| + a)^2}}$之间。乘以$h \ge 0$并积分。可得$I > 0$，因为$h$连续，$\ge 0$且不为$0$。圆$\partial B(x, t)$不经过任何满足$h \ne 0$的点，但经过$u(x, t) \ne 0$。

*第三部分.* 由$g$的连续性，$\nabla g$和$h$在闭球上为$0$。所以@eq:pwv-kirchhoff-surface和@eq:pwv-poisson-disc中的积分均为$0$。
:::

::: example ex:pwv-flat-sound (平面中的相同声音)
设$g = 0$，并在单位圆盘上设$h = 1$，在其他区域设$h = 0$。如同@ex:pwv-sound所述，@eq:pwv-poisson是光滑$h_k$的解的极限。在距离$5$处，直到时间$4$为止都听不到声音。然后
$$ u(x, t) = \frac{1}{2\pi} \int_{B(0, 1) \cap B(x, t)} \frac{dy}{\sqrt{t^2 - |y - x|^2}} , \qquad |x| = 5 . $$
数值积分得到：在$t = 5$处为$u = 0.1736$，在$t = 6$处为$0.1828$，在$t = 10$处为$0.0580$，在$t = 20$处为$0.0258$。积分$I$等于$\pi$，所以当$t$很大时，其值约为$\frac{1}{2t}$。它不会再变成$0$。@fig:pwv-sound比较了这两种声音。
:::

::: figure fig:pwv-sound {fig=n9-pwv-sound width=0.85}
在距离中心为$5$处，$g = 0$和$h = 1$在$\mathbb{R}^3$的单位球上（@ex:pwv-sound）以及在$\mathbb{R}^2$的单位圆盘上（@ex:pwv-flat-sound）的解。在$\mathbb{R}^3$中，当$t \le 4$和$t \ge 6$时，解为$0$。
:::

尾波背后有一幅图。$\mathbb{R}^2$中的圆盘对应于$\mathbb{R}^3$中的无限长圆柱。圆柱远端发出的声音到达较晚，但总有一部分的声音在此刻到达。

在直线上，达朗贝尔公式含有$h$在整个区间上的积分。所以该原理对$n = 1$也失效，但对满足$h = 0$的解成立。对奇数$n \ge 3$成立，对偶数$n$失效（@evans2010，第2.4.1节）。@exr:pwv-five讨论了$n = 5$。对于速度$c$，在所有公式中将$t$换为$ct$，将$h$换为$\frac hc$，如@eq:pwv-scale所示。

::: check chk:pwv-poisson
1. 对$g = 0$、$h = 1$使用@eq:pwv-poisson，并验证$u = t$。
2. $\mathbb{R}^3$中的数据在球$B(0, 2)$外为$0$。在满足$|x| = 7$的点处，$u(x, t) \ne 0$可能在哪些时间段成立？
3. 一片大而平的膜在其中心附近被敲击一次。该处膜的初速度为$h \ge 0$。一段时间后，中心会停下来吗？@prop:pwv-huygens怎么说？
:::
