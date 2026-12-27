---
title: 费马三次曲线上的一条条直线
---

## 含有许多条直线的曲面

哪些直线位于该曲面上
$$ x^3 + y^3 + z^3 + w^3 = 0 $$ {#eq:cubs-fermat}
在$\mathbb{P}^3$中，哪些直线位于该曲面上？其中一条很容易看出。若$y = -x$且$w = -z$，则立方项两两抵消。所以点$[s : -s : t : -t]$所在的直线位于该曲面上。还有其他方法让立方项抵消。我们可以把$x$与$z$配对，或者与$w$配对。还可以用其他的立方根：若$\omega^3 = 1$且$x = -\omega y$，则$x^3 + y^3 = 0$也成立。

设 $\operatorname{char} k \ne 3$。则方程 $\omega^3 = 1$在 $k$中有三个解。对于 $x$与 $y$的配对以及 $z$与 $w$的配对，得到直线
$$ x + \omega y = z + \omega' w = 0 , \qquad \omega^3 = \omega'^3 = 1 . $$ {#eq:cubs-fermat-lines}
这些是$3 \cdot 3 = 9$条直线。其余两种配对各自给出$9$条直线（@fig:cubs-opening）。一种配对中的直线不是另一种配对中的直线：在直线@eq:cubs-fermat-lines上，坐标$x$和$z$独立，坐标$x$和$w$也独立。总共我们找到了$27$条直线。

::: figure fig:cubs-opening {fig=g7-cubs-opening width=0.95}
把四个变量两两配对有三种方式，每种方式各有九条直线。每个格子代表一条直线，其$\omega$和$\omega'$取给定值，其中$\zeta$是$1$的立方根且不等于$1$。三个标出的格子是实直线。
:::

::: proposition prop:cubs-fermat (费马三次曲线上的一条条直线) {lean="none: the 27 lines of the Fermat cubic need the solution of the equations of a line in the surface over k with char k not 3, a computation that Mathlib does not give as a short proof"}
设$\operatorname{char} k \ne 3$。曲面$x^3 + y^3 + z^3 + w^3 = 0$恰好包含$27$条直线：直线@eq:cubs-fermat-lines以及其他两种配对给出的直线。
:::

::: proof
设$L$为曲面的一条直线。在$L$上，坐标是线性形式$x, y, z, w \in k[s, t]$，它们张成所有线性形式构成的二维空间，且$x^3 + y^3 = -(z^3 + w^3)$。

第一种情况：$x^3 + y^3 = 0$在$L$上。这个形式是三个因子$x + \omega y$的乘积。因此其中一个因子在$L$上恒为$0$。$z^3 + w^3$也是如此。所以$L$是直线@eq:cubs-fermat-lines中的一条。

第二种情况：$x^3 + y^3 \ne 0$在$L$上。我们首先证明$x$和$y$线性无关。如果不是这样，那么它们都是一个线性形式$g$的倍数。于是三个因子$z + \omega' w$都整除$g^3$的一个倍数，所以它们都是$g$的倍数。于是$z$和$w$也是$g$的倍数，四个坐标不能张成整个空间。矛盾。

所以$z = \alpha x + \beta y$和$w = \gamma x + \delta y$，其中系数是常数。我们比较$x^3 + y^3 + z^3 + w^3 = 0$中的系数，并在可以除以$3$的地方用它去除：
$$ \alpha^3 + \gamma^3 = -1 , \quad \alpha^2\beta + \gamma^2\delta = 0 , \quad \alpha\beta^2 + \gamma\delta^2 = 0 , \quad \beta^3 + \delta^3 = -1 . $$ {#eq:cubs-fermat-system}
假设四个常数中没有一个是$0$。中间两个方程给出$\alpha/\beta = \gamma/\delta$。因此$z$和$w$成比例，且$z^3 + w^3$是某个常数乘以立方项。但$x^3 + y^3$有三个不同的因式。所以其中一个常数是$0$。若$\beta = 0$，则$\delta^3 = -1$，于是得到$\gamma = 0$和$\alpha^3 = -1$。然后得到$z = \alpha x$和$w = \delta y$，且$L$是$x$与$z$配对的直线。情形$\gamma = 0$相同。若$\alpha = 0$或$\delta = 0$，则同样地得到$\alpha = \delta = 0$和$\beta^3 = \gamma^3 = -1$。因此$L$是$x$与$w$配对的直线。
:::

在$\mathbb{R}$上，$1$的立方根只有$1$。因此$27$条直线中只有三条是实直线，每种配对一条。但我们仍然能看到这个模式的一部分：这三条直线两两相交。例如$x + y = z + w = 0$和$x + z = y + w = 0$相交于$[1 : -1 : -1 : 1]$。这三条直线都在平面$x + y + z + w = 0$上。

证明用到了这个特殊的方程。对于其他三次曲面，我们没有直线的公式。$27$这个数是不是这个方程的特殊性质？以下几节会说明它并不是。

::: check chk:cubs-opening
1. 给出三条实直线上各点的坐标。
2. 曲面上的哪些直线经过点$[1 : -1 : 0 : 0]$？它们位于哪个平面内？
3. 特征为$3$时，曲面@eq:cubs-fermat是什么？它包含多少条直线？
:::
