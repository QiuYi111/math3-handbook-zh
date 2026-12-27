---
title: 更高次与更多变量
---

Thue 的指数来自关于$y$的次数为$1$的多项式。本节中的计数说明了其他多项式能给出什么。它们不是证明，因为它们省略了困难的一步，即非零值。

## 第二个变量的次数更高

*Siegel.* 设关于$y$的次数为$s$。该多项式约有$(s + 1)k$个系数，而$P(x, \alpha)$的$m$阶零点要用掉其中$nm$个。因此$k$接近$\frac{nm}{s+1}$。一个值的分母是$q_1^kq_2^s$。当$q_2$接近$q_1^m$时，这个分母是$q_1^{k+sm}$，而该值约为$q_1^{-\tau m}$。所以我们需要
$$ \tau > \frac n{s+1} + s . $$ {#eq:dsie-siegel-count}

*Dyson and Gelfond.* 现在只要求索引大，而不要求$P(x, \alpha)$的零点。设$P$在$d_1$和$d_2$中的次数分别至多为两者，且$q_1^{d_1}$接近$q_2^{d_2}$。由@sec:dsie-index，在$(\alpha, \alpha)$处索引至少为$t \leq 1$时，会占用$n$个坐标各自系数中$\frac{t^2}2$的部分。因此我们可以让每个$t$满足
$$ n\,\frac{t^2}2 < 1 . $$ {#eq:dsie-dyson-count}
满足$\frac i{d_1} + \frac j{d_2} \geq t$的泰勒项至多约为$q_1^{-\tau i}q_2^{-\tau j} \leq q_1^{-\tau td_1}$。分母是$q_1^{d_1}q_2^{d_2}$，接近$q_1^{2d_1}$。因此我们需要$\tau t > 2$；当$t$接近$\sqrt{2/n}$时，这就是$\tau > \sqrt{2n}$。

::: theorem thm:dsie-dyson (戴森、格尔丰德) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
设$\alpha$为一个次数为$n \geq 2$的实代数数，且设$\tau > \sqrt{2n}$。则仅有有限个分数满足$\lvert\alpha - p/q\rvert < q^{-\tau}$。
:::

这是**Dyson 定理**[@dyson1947; @gelfond1960]。我们不证明它，因为第8章的 Roth 定理已包含它。

## 更多变量

有两个变量时，计数无法对$n \geq 3$给出$2$：面积$\frac{t^2}2$不允许$t$更大。因此取$m$个变量、$m$个好的分数，以及次数$d_i$，使所有$q_i^{d_i}$大小大致相同。设$V_m(t)$为立方体$[0, 1]^m$中满足$x_1 + \dots + x_m \leq t$的那部分的体积。两个条件变成
$$ n\,V_m(t) < 1, \qquad \tau t > m . $$ {#eq:dsie-many}
没有因子$n$时，我们可以取$t$接近$\frac m2$，从而得到$\tau > 2$。现在，高维立方体的体积集中在中间附近。若$x$是立方体中的随机点，则其各坐标之和的均值为$\frac m2$，方差为$\frac m{12}$。由切比雪夫不等式
$$ V_m\bigl(\tfrac m2 - \eta m\bigr) \leq \frac{m/12}{\eta^2m^2} = \frac1{12\eta^2m} . $$ {#eq:dsie-chebyshev}
对每个固定的$\eta > 0$，它趋于$0$。因此当$m$足够大时，不论$n$是什么，我们都可以取$t = (\frac12 - \eta)m$；于是@eq:dsie-many要求$\tau > 1/(\frac12 - \eta)$。这可以任意接近$2$。@fig:dsie-slice展示了从正方形到立方体的第一步。

::: figure fig:dsie-slice {fig=t8-dsie-slice width=0.9}
正方形中坐标的平均值与$\frac12$相差不超过$\frac1{20}$的部分，以及立方体中这样的部分。在正方形中它的面积是$0.19$，在立方体中它的体积是$0.223$。当维数为$20$时，它是$0.56$。
:::

对于$n = 3$，计数在$m = 2$、$3$和$4$处给出指数$2.449$、$2.357$和$2.296$，在$m = 20$处仍为$2.119$。多变量的代价在第3步。关于$m$个变量的多项式可以在$(p_1/q_1, \dots, p_m/q_m)$处高阶消失，而@sec:dsie-wronskian的行列式不足以排除它。第8章的 Roth 引理可以做到这一点。

::: check chk:dsie-more
1. 设$n = 9$和$s = 2$。方程@eq:dsie-siegel-count允许怎样的$\tau$？
2. 计算$V_2(t)$在$0 \leq t \leq 1$上的值，以及$V_3(t)$在$0 \leq t \leq 1$上的值。
3. 对于$\eta = \frac1{20}$，哪个$m$使@eq:dsie-chebyshev的右边小于$\frac13$？
:::
