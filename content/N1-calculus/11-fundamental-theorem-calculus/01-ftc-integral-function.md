---
title: 定积分作为积分上限的函数
---

在第十章中，积分区间的端点是固定的。本章中，积分上限是变化的。本章始终假设$f$在$[a, b]$上可积。由可加性（@thm:integral-properties）可知，它在每个满足$a < x \le b$的区间$[a, x]$上也可积，因此下面的定义是有意义的。

::: definition def:integral-function (积分函数)
设$f$在$[a, b]$上可积。$f$以$a$为基点的**积分函数**是函数$F : [a, b] \to \mathbb{R}$，其中
$$ F(x) = \int_a^x f(t) \, dt . $$ {#eq:ftc-integral-function}
特别地，$F(a) = 0$。
:::

@eq:ftc-integral-function中字母 $t$ 是哑变量，就像和式 $\sum_{k=1}^{n} a_k$ 的指标 $k$ 一样。值 $F(x)$ 取决于 $x$，而与积分变量的名称无关。在 $[a, b]$ 中另取一个基点 $c$，就得到函数 $x \mapsto \int_c^x f$，由 @eq:ri-additivity-any-order，它等于 $F(x) - F(c)$。它与 $F$ 相差一个常数。

::: example ex:ftc-integral-functions (两个积分函数)
1. 对于$[0, b]$上的$f(t) = t$，其积分函数是$F(x) = \int_0^x t \, dt = x^2/2$，依据@exr:ri-integral-x。
2. 在$[-1, 1]$上，令$f(t) = -1$对$t < 0$，且$f(t) = 1$对$t \ge 0$。对于$x \le 0$，有$F(x) = \int_{-1}^x (-1) \, dt = -(x + 1)$。对于$x > 0$，由可加性得$F(x) = F(0) + \int_0^x 1 \, dt = -1 + x$。因此$F(x) = |x| - 1$。函数$f$在 0 处不连续，有跳跃，但$F$在该处连续，并有一个角点。
:::

第二个例子说明了一个一般事实。积分使函数更光滑：一个跳跃（$f$）变成$F$上的一个角点。下一个命题说明$F$总是连续的，并给出了$F$的变化的上界。

::: proposition prop:integral-function-continuous (积分函数是连续的)
设$f$在$[a, b]$上可积，且对所有$t \in [a, b]$有$|f(t)| \le B$，令$F$为其积分函数。则
$$ |F(y) - F(x)| \le B \, |y - x| \qquad\text{for all } x, y \in [a, b] . $$ {#eq:ftc-lipschitz}
特别地，$F$在$[a, b]$上是一致连续的。
:::

::: proof
设 $x < y$。由可加性，得 $F(y) - F(x) = \int_x^y f$。在 $[x, y]$ 上有 $-B \le f(t) \le B$，因此由 @eq:ri-integral-bounds
$$ -B(y - x) \le \int_x^y f \le B(y - x) , $$
这就是@eq:ftc-lipschitz。当$x > y$时，交换两个点；当$x = y$时，两边都为 0。已知$\varepsilon > 0$，若$B > 0$则取$\delta = \varepsilon/B$，若$B = 0$则取任一$\delta > 0$。于是由$|y - x| < \delta$可得$|F(y) - F(x)| < \varepsilon$，所以$F$是一致连续的。
:::

::: lean prop:integral-function-continuous
:::

不等式@eq:ftc-lipschitz有直观的图示。位于$x$与$y$之间的区域落在一个矩形内：宽为$|y - x|$，在坐标轴上下各高$B$。因此该区域的有向面积的绝对值至多为$B |y - x|$。

::: pitfall pit:ftc-dummy-variable
不要写成$\int_a^x f(x) \, dx$。此时字母$x$既表示上限，而它是个固定的数，又表示从$a$到$x$变化的变量。在@eq:ftc-integral-function中，这两个角色用了两个不同的字母。和式也有同样的规则：$\sum_{k=1}^{k} a_k$没有意义。
:::

::: check chk:ftc-integral-function
1. 求$f(t) = 2t + 1$在$[0, 3]$上的积分函数。利用线性性质和@exr:ri-integral-x。
2. 在$[0, 2]$上，令$f(t) = 1$对$t \le 1$，且$f(t) = 3$对$t > 1$。求其积分函数$F$，以及使@eq:ftc-lipschitz成立的最小$B$。
3. 狄利克雷函数$D$在$[0, 1]$上有界。它有积分函数吗？
:::
