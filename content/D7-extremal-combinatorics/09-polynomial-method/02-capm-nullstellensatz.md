---
title: 一个不恒为零的多项式
---

## 网格上的零点

一个一元$t$次多项式如果不是零多项式，在域中至多有$t$个零点。所以，在由$t + 1$个元素组成的每组点上，它都有一个取值不为0的点。有多个变量时能说什么呢？多项式$xy$在两条整条直线上都为0，所以只统计零点个数没有用。我们把变量放在网格上。

对于有限集$S_1, \dots, S_m \subseteq F$，*网格*$S_1 \times \dots \times S_m$是由所有满足$s_i \in S_i$的点$(s_1, \dots, s_m)$组成的集合。单项式$x_1^{t_1} \cdots x_m^{t_m}$的[总次数]{.idx}是$t_1 + \dots + t_m$，多项式$f \ne 0$的总次数$\deg f$是其各单项式总次数的最大值。施瓦茨–齐佩尔引理（@thm:gmx-schwartz-zippel）说，当$\lvert S \rvert > \deg f$时，$f$在网格$S^m$上很少取0。下一个定理要求更弱：如果已知$f$的一个系数，那么集合$S_i$可以小得多。最简单的情形说明如何从函数值中读出一个系数。

::: example ex:capm-two-by-two (在2×2网格上$xy$的系数)
设$f(x, y) = a + bx + cy + dxy + ex^2 + gy^2$为总次数不超过2的多项式，则
$$ f(1, 1) - f(1, 0) - f(0, 1) + f(0, 0) = d . $$
$a$、$bx$、$cy$、$ex^2$和$gy^2$这些项都消掉了，因为其中每一项都不依赖于某个变量。所以，如果$d \ne 0$，那么$f$不会在$\{0, 1\}^2$的4个点上全为0。多项式还可能含有$x^2$和$y^2$，我们对它们不需要任何信息。
:::

::: theorem thm:capm-nullstellensatz (组合零点定理)
设$F$为一个域，$m \ge 1$，且$f \in F[x_1, \dots, x_m]$。设$t_1, \dots, t_m \ge 0$为整数，使得$\deg f = t_1 + \dots + t_m$成立，且$x_1^{t_1} \cdots x_m^{t_m}$在$f$中的系数不为0。设$S_1, \dots, S_m$为$F$的有限子集，且对所有$i$有$\lvert S_i \rvert > t_i$。则存在一点$s \in S_1 \times \dots \times S_m$，满足$f(s) \ne 0$。
:::

这是 N. 阿隆的**组合零点定理**[@alon1999]。证明将系数表示为$f$在网格上的值的和，且带有固定权重，如同示例所示。

::: proof
我们可以从集合$S_i$中移除元素，因此令$\lvert S_i \rvert = t_i + 1$。

*一个变量。* 设$S \subseteq F$含有$t + 1$个元素。对每个$a \in S$，令
$$ w_S(a) = \prod_{b \in S, \, b \ne a} \frac{1}{a - b} . $$
我们声称$\sum_{a \in S} w_S(a) \, a^k$在$0 \le k < t$时为0，在$k = t$时为1。这个多项式
$$ g(x) = \sum_{a \in S} a^k \prod_{b \in S, \, b \ne a} \frac{x - b}{a - b} $$
（接上文：“这个多项式”）次数至多为$t$，并且在每个$a \in S$处的值都是$a^k$。所以$g(x) - x^k$的次数至多为$t$，且有$t + 1$个零点，因此它是零多项式。$g(x)$中$x^t$的系数是$\sum_a w_S(a) a^k$。在$x^k$中，当$k < t$时这个系数是0，当$k = t$时是1。

*多个变量。* 我们来证明
$$ \sum_{s \in S_1 \times \dots \times S_m} w_{S_1}(s_1) \cdots w_{S_m}(s_m) \, f(s) = \text{the coefficient of } x_1^{t_1} \cdots x_m^{t_m} \text{ in } f . $$ {#eq:capm-coefficient}
两边关于$f$都是线性的，所以只需考虑单项式$f = x_1^{k_1} \cdots x_m^{k_m}$，其中$k_1 + \dots + k_m \le t_1 + \dots + t_m$。左边是$m$个和的乘积$\sum_{a \in S_i} w_{S_i}(a) a^{k_i}$。如果对所有$i$都有$k_i = t_i$，那么每个因子都是1。否则，对某个$i$有$k_i < t_i$，因为对所有$i$都有$k_i \ge t_i$，再结合和的上界，就得到对所有$i$都有$k_i = t_i$。于是这个$i$对应的因子是0。所以@eq:capm-coefficient成立。

右边不等于0。所以网格上的某个值$f(s)$不等于0。
:::

@fig:capm-nullstellensatz展示了一种只剩一个点的情形。多项式$f = (x^2 + y^2 - 1)(x^2 + y^2 - 2)$在$\mathbb{R}$上的总次数为4，且$x^2 y^2$的系数为2。因此它不可能在整个$\{-1, 0, 1\}^2$上恒为0，事实上$f(0, 0) = 2$成立。原点在@eq:capm-coefficient中的权重是$w_S(0)^2 = \big( \frac{1}{(0 + 1)(0 - 1)} \big)^2 = 1$。

::: figure fig:capm-nullstellensatz {fig=d7-capm-nullstellensatz width=1}
网格$\{-1, 0, 1\}^2$和$f = (x^2 + y^2 - 1)(x^2 + y^2 - 2)$的零点集，即两个半径分别为$1$和$\sqrt 2$的圆。它们经过网格中的八个点。空心点是唯一满足$f \ne 0$的点。
:::

::: pitfall pit:capm-top-degree (这个单项式必须具有最高次数。)
设$f = x^2 - x$为任意域上的多项式，且$S = \{0, 1\}$。单项式$x$的系数为$-1 \ne 0$，且$\lvert S \rvert > 1$。但$f$在$S$上恒为0。该定理不适用，因为$f$的总次数是2，不是1。在证明中，高次单项式无法控制：这里$k = 2 > t = 1$。始终检查两件事：$t_i$之和等于$f$的总次数，并且每个$S_i$都有超过$t_i$个元素。
:::

要使用这个定理，我们寻找一个多项式$f$，如果我们的结论不成立，则该多项式在整个网格上恒为0。然后我们计算其中一个系数。

## 覆盖立方体

几个平面能覆盖$\mathbb{R}^3$中立方体的八个顶点？两个就够了：$x_1 = 0$和$x_1 = 1$。现在让平面覆盖七个顶点，漏掉最后一个顶点。@fig:capm-cube展示了用三个平面的两种方法。

::: figure fig:capm-cube {fig=d7-capm-cube width=1}
三个平面覆盖了立方体的所有顶点但不包括原点。（a）$x_1 = 1$、$x_2 = 1$和$x_3 = 1$。（b）$x_1 + x_2 + x_3 = k$对应$k = 1, 2, 3$。图中显示了平面$k = 3$的一小部分。
:::

::: theorem thm:capm-cube-cover (阿隆与弗雷迪)
设$n \ge 1$。设$H_1, \dots, H_m$为$\mathbb{R}^n$中的超平面，它们合起来恰好包含立方体$\{0, 1\}^n$除一个顶点外的所有顶点。则$m \ge n$。对每个$n$，都有$n$个这样的超平面。
:::

::: proof
*充分性。* 超平面$x_i = 1$（$i = 1, \dots, n$）覆盖除$(0, \dots, 0)$外的每个顶点。当$n = 1$时，这是直线$\mathbb{R}$上的点1，是一个0维超平面。

*必要性。* 映射$x_i \mapsto 1 - x_i$把立方体映到自身，并把超平面映到超平面。因此可以假设缺失的顶点是$0$。于是$H_j$有方程$a_j \cdot x = b_j$，其中$a_j \in \mathbb{R}^n$，$b_j \ne 0$，而$a \cdot x$是通常的内积。除以$b_j$，得到$b_j = 1$。假设$m < n$。设
$$ f(x) = \prod_{j=1}^{m} (1 - a_j \cdot x) - \prod_{i=1}^{n} (1 - x_i) . $$
第一个乘积的总次数至多为$m < n$。因此$f$的总次数为$n$，且$f$中$x_1 x_2 \cdots x_n$的系数是$-(-1)^n \ne 0$。由@thm:capm-nullstellensatz取$t_i = 1$和$S_i = \{0, 1\}$可知，存在顶点$s$使$f(s) \ne 0$。当$s = 0$时，两个乘积都为1，所以$f(0) = 0$。对其他顶点，第一个乘积为0，因为$s$落在某个$H_j$中；第二个乘积也为0，因为某个$s_i$等于1。所以$f$在整个立方体上恒为0，矛盾。
:::

对每个$n$，两个超平面就能覆盖整个立方体。因此，恰好漏掉一个顶点代价很高。N. 阿隆和Z. 弗雷迪于1993年证明了该定理，适用于更一般的网格[@alonfuredi1993]。如果其他每个顶点必须被覆盖两次，就需要再增加一个超平面（@exr:capm-double-cover）。

::: check chk:capm-nullstellensatz
1. 设$f = x^2 y + x y^2 + 1$，其中变量在$\mathbb{R}$上取值。$S_1$和$S_2$必须有多大，才能使@thm:capm-nullstellensatz给出一个满足$f \ne 0$的点？
2. 在@thm:capm-nullstellensatz的证明中，哪里用到了$F$是域？
3. 在@thm:capm-cube-cover的证明中，当$m = n$时哪里出了问题？
:::
