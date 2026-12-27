---
title: 指数
---

在两个变量的情形中，零点的阶必须把$x$和$y$区别对待。在图厄的证明中，$p_2/q_2$比$p_1/q_1$更接近$\alpha$，所以一个因子$y - \alpha$抵得上很多个因子$x - \alpha$。

设$K$为特征为$0$的域；此处取$K = \mathbb{R}$就够了。对$P \in K[x, y]$和整数$i, j \geq 0$，令
$$ \partial_{ij}P = \frac1{i!\,j!}\,\frac{\partial^{i+j}P}{\partial x^i\,\partial y^j} . $$ {#eq:dsie-divided}
这是一个*除式导数*。它把$x^ay^b$映到$\binom ai\binom bjx^{a-i}y^{b-j}$。因此它保持整数系数，并使系数至多增大到原来的$2^{a+b}$倍。在点$\beta = (\beta_1, \beta_2)$处的泰勒公式是
$$ P = \sum_{i,j}\partial_{ij}P(\beta)\,(x - \beta_1)^i(y - \beta_2)^j . $$ {#eq:dsie-taylor}

::: definition def:dsie-index (索引)
设$d = (d_1, d_2)$，其中实数$d_1, d_2 > 0$，并设$\beta \in K^2$。多项式$P \neq 0$在$\beta$处、权重为$1/d_1$和$1/d_2$的**指数**是
$$ i_{(d;\beta)}(P) = \min\Bigl\{\frac i{d_1} + \frac j{d_2} : \partial_{ij}P(\beta) \neq 0\Bigr\} . $$ {#eq:dsie-index}
多项式$0$的指数是$\infty$。若$d$和$\beta$固定，记作$\operatorname{ind}P$。
:::

最小值存在，因为$P$只有有限多个泰勒系数，且不全为零。$\operatorname{ind}P = 0$当且仅当$P(\beta) \neq 0$。当$d_1 = d_2 = 1$时，指数就是零点的阶。

::: example ex:dsie-index (两组权重)
设$P = x^4 - y$，$\beta = (0, 0)$。非零系数在$(4, 0)$和$(0, 1)$处。取权重$1$和$1$，指数为$\min(4, 1) = 1$。取权重$\frac14$和$1$，两项各贡献$1$。取权重$\frac18$和$1$，指数为$\frac12$，来自$x^4$。
:::

## 法则

::: proposition prop:dsie-index-rules (指数的法则) {lean="none: Mathlib has weighted orders of power series in several variables, but not this index"}
设$d$和$\beta$固定，设$P, Q \in K[x, y]$。我们用$t + \infty = \infty$。

1. $\operatorname{ind}(P + Q) \geq \min(\operatorname{ind}P, \operatorname{ind}Q)$.
2. $\operatorname{ind}(PQ) = \operatorname{ind}P + \operatorname{ind}Q$.
3. $\operatorname{ind}(\partial_{ij}P) \geq \operatorname{ind}P - \frac i{d_1} - \frac j{d_2}$.
:::

::: proof
可以取$\beta = (0, 0)$，因为平移变量不改变任何泰勒系数。于是$P = \sum a_{ij}x^iy^j$，$Q = \sum b_{ij}x^iy^j$。称$\frac i{d_1} + \frac j{d_2}$为$(i, j)$的权重。若干对的权重之和等于各自权重之和。若其中一个多项式是$0$，三条法则都成立。因此设$P, Q \neq 0$。

(1) $P + Q$在某一位置的系数不为零，仅当同一位置上$P$或$Q$的系数不为零。

(2) 设$s = \operatorname{ind}P$，$t = \operatorname{ind}Q$。$PQ$在$e$处的系数是乘积$a_{e'}b_{e''}$之和，其中$e' + e'' = e$。若它不为零，则其中至少一个乘积不为零，且$e$的权重至少为$s + t$。因此$\operatorname{ind}(PQ) \geq s + t$。

为证另一个不等式，设$e_1$为权重为$s$、且$a_{e_1} \neq 0$的项中第一坐标最小的那一个。它是唯一的，因为权重和第一坐标确定一对。同样，对$Q$和$t$选取$e_2$。设$e' + e'' = e_1 + e_2$，其中$a_{e'}b_{e''} \neq 0$。$e'$和$e''$的权重分别至少为$s$和$t$，而两权重之和为$s + t$，所以它们的权重正好是$s$和$t$。于是它们的第一坐标分别至少等于$e_1$和$e_2$的第一坐标，而两组第一坐标之和相同。所以$e' = e_1$，$e'' = e_2$，且$PQ$在$e_1 + e_2$处的系数为$a_{e_1}b_{e_2} \neq 0$。

(3) $\partial_{ij}P$在$(u, v)$处的系数是$\binom{u+i}i\binom{v+j}ja_{u+i,v+j}$。若它不为零，则$(u + i, v + j)$的权重至少为$\operatorname{ind}P$。因此$(u, v)$的权重至少为$\operatorname{ind}P - \frac i{d_1} - \frac j{d_2}$。
:::

法则1和法则3都可以取严格不等号。当$d = (1, 2)$时，多项式$x + y$和$-y$的指数都是$\frac12$，而它们的和$x$的指数是$1$。当$d = (1, 1)$时，$x + y^3$的指数是$1$，而$\partial_{01}(x + y^3) = 3y^2$的指数是$2$。

## 三角形

一点处指数大，就是对$P$的系数提出一串线性条件：所有满足$\frac i{d_1} + \frac j{d_2} < t$的$\partial_{ij}P(\beta)$都必须为零。在以$(i, j)$为坐标点的平面里，这些条件填满一个三角形，三个顶点是$(0, 0)$、$(td_1, 0)$和$(0, td_2)$。若$P$关于两个变量的次数分别不超过$d_1$和$d_2$，所有点都落在一个面积为$d_1d_2$的矩形里。当$t \leq 1$时，三角形的面积是$\frac{t^2}2d_1d_2$。所以指数至少为$t$要占去全部系数的约$\frac{t^2}2$。在@fig:dsie-newton-triangle中，这就是$77$个点中的$25$个。

::: figure fig:dsie-newton-triangle {fig=t8-dsie-newton-triangle width=0.8}
$77$个单项式，在$x$中次数不超过$10$，在$y$中次数不超过$6$，位于点$(0, 0)$，权重$d = (10, 6)$。指数至少为$\frac45$会去掉$25$个满足$\frac i{10} + \frac j6 < \frac45$的空心项。实心的可以留下。
:::

图厄的多项式形状不同。它在$y$中的次数为$1$，且$P(x, \alpha)$在$\alpha$处有$m$阶零点。取$\beta = (\alpha, \alpha)$和$d = (m, 1)$。于是
$$ P(x, y) = P_0(x) - yP_1(x) = P(x, \alpha) - (y - \alpha)P_1(x) . $$ {#eq:dsie-split}
第一部分含$(x - \alpha)^i$型的项，其中$i \geq m$；第二部分的每一项都含因子$y - \alpha$。所以$P$在$(\alpha, \alpha)$处的指数至少为$1$。由法则3，导数$\partial_{j0}P$的指数至少为$1 - \frac jm$。这一损失就是图厄计划中第3步的代价。

::: check chk:dsie-index
1. 计算$x^2y + y^3$在$(0, 0)$处、分别对$d = (1, 1)$和$d = (2, 1)$的指数。
2. 对$d = (4, 10)$，$(x - 1)^2(y - 2)^5$在$(1, 2)$处和在$(1, 1)$处的指数各是多少？
3. 设 $\operatorname{ind}P \neq \operatorname{ind}Q$。证明规则1是等式。
:::
