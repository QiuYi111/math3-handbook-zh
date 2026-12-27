---
title: 若尔当分解
---

在@fig:bv-opening中，上升部分减去下降部分得到$f(3) - f(0)$。如果我们在一个递增函数中计算到$x$的上升部分，而在另一个函数中计算到$x$的下降部分，那么$f$等于它们的差加上$f(0)$。本节为每个有界变差函数使这一思想变得精确。

## 变差函数

::: definition def:bv-variation-function (变差函数)
设$f \in BV[a, b]$。其**变差函数**为$v(x) = V_a^x(f)$，对$a < x \le b$成立，且$v(a) = 0$。
:::

::: lean def:bv-variation-function
:::

由@prop:bv-additive，$v(y) - v(x) = V_x^y(f)$对$a \le x < y \le b$成立。所以$v$是递增的，且其增长速度至少与$f$的变化速度一样快：
$$ |f(y) - f(x)| \le V_x^y(f) = v(y) - v(x) . $$ {#eq:bv-variation-dominates}
若$f$递增，则变差函数为$f - f(a)$。对$[-1, 1]$上的$f(x) = |x|$，变差函数为$v(x) = x + 1$，因为$|x|$先下降$1$，再上升$1$。

## 若尔当定理

::: theorem thm:bv-jordan (若尔当分解)
函数$f \colon [a, b] \to \mathbb{R}$有界变差，当且仅当它是两个递增函数之差。对$f \in BV[a, b]$，设变差函数为$v$，则函数
$$ p = \tfrac12 (v + f - f(a)) , \qquad n = \tfrac12 (v - f + f(a)) $$ {#eq:bv-jordan}
是递增的，在$a$处为零，并满足$f = f(a) + p - n$和$p + n = v$。
:::

::: proof
若$f = g - h$，其中$g$和$h$递增，则$V_a^b(f) \le V_a^b(g) + V_a^b(h) = g(b) - g(a) + h(b) - h(a)$，这是有限值。反之，设$f \in BV[a, b]$和$x < y$。由@eq:bv-variation-dominates，
$$ 2 \big( p(y) - p(x) \big) = v(y) - v(x) + f(y) - f(x) \ge 0 , $$
同样地，$2 (n(y) - n(x)) = v(y) - v(x) - (f(y) - f(x)) \ge 0$。因此，$p$和$n$都是递增的。这些恒等式来自@eq:bv-jordan，而$v(a) = 0$给出$p(a) = n(a) = 0$。
:::

::: lean thm:bv-jordan
:::

$(p, n)$是$f$的**若尔当分解**。函数$p$为正变差，即$f$到$x$的总上升量；$n$为负变差，即总下降量。@fig:bv-jordan展示了开篇示例函数的正、负变差。该分解不唯一：给$p$和$n$同加一个递增函数，会得到另一组分解。@exr:bv-jordan-minimal精确说明它在什么意义下是最小的。

::: figure fig:bv-jordan {fig=n3-bv-jordan width=0.85}
函数$f(x) = \sin(\pi x) + x/2$在$[0, 3]$上（实线），其正变差$p$（虚线）和负变差$n$（点线）。当$f$上升时，$p$随之上升，$n$保持水平。当$f$下降时，$n$上升。在终点$p(3) = 3.79$，$n(3) = 2.29$，且$f(3) = p(3) - n(3) = 1.5$。
:::

因为递增函数在每点都有单侧极限（@prop:cont-monotone-one-sided），有界变差函数也有。因为递增函数的间断点至多可数（@prop:monotone-discontinuities-countable），有界变差函数也是如此。因为递增函数黎曼可积（@thm:monotone-integrable），有界变差函数也黎曼可积。这些关于单调函数的事实都由该定理推广到$BV[a, b]$。

## 变差函数的连续性

连续的有界变差函数应有连续的变差函数：函数在它不跳跃的点处不可能增加变差。

::: proposition prop:bv-variation-continuous (连续点处的变差函数)
设$f \in BV[a, b]$，其变差函数为$v$，$x \in [a, b]$。则$v$在$x$处连续，当且仅当$f$在$x$处连续。因此，连续的有界变差函数是两个连续的递增函数之差。
:::

::: proof
若$v$在$x$处连续，则由@eq:bv-variation-dominates知$f$也连续。反之，设$f$在$x < b$处连续，且$\varepsilon > 0$。我们证明，对$x$附近的$y > x$，$v(y) - v(x) < 2 \varepsilon$。取$\delta > 0$，使得当$|y - x| < \delta$时$|f(y) - f(x)| < \varepsilon$；取$[x, b]$的划分$P$，使$V(f, P) > V_x^b(f) - \varepsilon$。由@eq:bv-refinement，可在$P$中加一点，使其在$x$后的第一个点$x_1$满足$x_1 < x + \delta$。于是
$$ V_x^b(f) - \varepsilon < V(f, P) = |f(x_1) - f(x)| + V(f, P \cap [x_1, b]) < \varepsilon + V_{x_1}^b(f) . $$
由@prop:bv-additive得$v(x_1) - v(x) = V_x^b(f) - V_{x_1}^b(f) < 2 \varepsilon$。由于$v$递增，对$x < y \le x_1$有$v(y) - v(x) < 2\varepsilon$。因此$v$在$x$处右连续。左连续的证明相同，只需用$[a, x]$的划分。最后一个结论由@eq:bv-jordan得到，因为此时$p$和$n$都连续。
:::

::: check chk:bv-jordan
1. 求$f(x) = \cos x$在$[0, 2\pi]$上的变差函数和若尔当分解。
2. 在$[0, 3]$上将$f(x) = x^2 - 2x$写成两个递增函数之差的两种不同方式。
3. 设$f$在$[0, 1)$上为$0$，在$[1, 2]$上为$1$。求其变差函数，并检验@prop:bv-variation-continuous在$x = 1$处是否成立。
:::
