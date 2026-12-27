---
title: 凸函数
---

$x^2$的图像向上弯曲：每一条弦都位于图像上方。这种性质称为凸性。它有一个不涉及导数的定义，对于二阶可导函数，这意味着$f'' \ge 0$。

::: definition def:convex-function (凸函数)
设$I$为一个区间。当函数$f : I \to \mathbb{R}$满足下式时，称它为**凸函数**：
$$ f\big(tx + (1 - t)y\big) \le t f(x) + (1 - t) f(y) $$ {#eq:mvt-convex}
对所有$x, y \in I$和所有$t \in [0, 1]$成立。当$-f$为凸函数时，它是**凹函数**。当不等式对$x \ne y$和$0 < t < 1$严格成立时，它是严格凸的。
:::

当$t$从0变到1时，点$tx + (1 - t)y$在$y$与$x$之间的线段上移动。式@eq:mvt-convex的右边是过$(x, f(x))$和$(y, f(y))$的弦在该点处的高度。所以，当图像位于每条弦的下方时，$f$是凸的，如@fig:mvt-convex-chord所示。直线$mx + c$既是凸的也是凹的，此时@eq:mvt-convex取等号。

::: figure fig:mvt-convex-chord {fig=n1-convex-chord width=0.8}
一个凸函数$f(x) = \tfrac14 x^2 - \tfrac12 x + 1$及其从$x = 0$到$y = 3$的弦。对于$t = \tfrac13$，点$z = tx + (1 - t)y = 2$在图上的值为$f(z) = 1$，低于弦上的值$t f(x) + (1 - t) f(y) = \tfrac32$。
:::

定义比较弦的斜率。对于$x < y$在$I$中，写出$s(x, y) = \big(f(y) - f(x)\big)/(y - x)$表示弦的斜率。

::: lemma lem:mvt-three-chords (弦的斜率)
设$f$在$I$上是凸的，且$x < z < y$是$I$上的点。则
$$ s(x, z) \le s(x, y) \le s(z, y) . $$
反之，若对所有这样的点都有$s(x, z) \le s(z, y)$，则$f$是凸的。
:::

::: proof
写出$z = tx + (1 - t)y$，其中$t = (y - z)/(y - x) \in (0, 1)$。那么$z - x = (1 - t)(y - x)$和$y - z = t(y - x)$。凸性说明$f(z) \le t f(x) + (1 - t) f(y)$。两边减去$f(x)$：$f(z) - f(x) \le (1 - t)\big(f(y) - f(x)\big)$。除以$z - x = (1 - t)(y - x)$得到$s(x, z) \le s(x, y)$。改为两边减去$f(y)$：$f(y) - f(z) \ge t\big(f(y) - f(x)\big)$。除以$y - z = t(y - x)$得到$s(x, y) \le s(z, y)$。对于逆命题，不等式$s(x, z) \le s(z, y)$乘以$t(1 - t)(y - x)$后即为$t\big(f(z) - f(x)\big) \le (1 - t)\big(f(y) - f(z)\big)$，而这正是$f(z) \le t f(x) + (1 - t) f(y)$。
:::

::: lean lem:mvt-three-chords
:::

::: proposition prop:convex-second-derivative (凸性与导数)
设$f$在开区间$I$上可导。

1. $f$在$I$上是凸函数当且仅当$f'$在$I$上是递增的。
2. 若$f$在$I$上二阶可导，则$f$在$I$上是凸函数，当且仅当对所有$x \in I$都有$f''(x) \ge 0$。
3. 若$f$在$I$上是凸函数，则$f(x) \ge f(c) + f'(c)(x - c)$对所有$x, c \in I$成立：图像位于每条切线之上。
:::

::: proof
1. 设$f$为凸函数，且$x < y$在$I$中。由@lem:mvt-three-chords知，对$x < z < y$有$s(x, z) \le s(x, y)$。当$z \to x^+$时，左边趋于$f'(x)$，所以$f'(x) \le s(x, y)$，因为极限保持非严格不等式。同样，由$s(x, y) \le s(z, y)$和$z \to y^-$可得$s(x, y) \le f'(y)$。所以$f'(x) \le f'(y)$。反之，设$f'$递增，且$x < z < y$。由@thm:mean-value，对$\xi_1 < z < \xi_2$有$s(x, z) = f'(\xi_1)$和$s(z, y) = f'(\xi_2)$。所以$s(x, z) \le s(z, y)$，再由@lem:mvt-three-chords知$f$是凸的。
2. 由@prop:derivative-sign-monotone应用于$f'$，导数$f'$在$I$上递增当且仅当$f'' \ge 0$在$I$上成立。然后使用第1部分。
3. 对于$x > c$，第一部分的证明得到$f'(c) \le s(c, x)$；乘以$x - c > 0$。对于$x < c$，它得到$s(x, c) \le f'(c)$；乘以$x - c < 0$，不等号方向改变。两种情形都得到$f(x) - f(c) \ge f'(c)(x - c)$。
:::

第三部分说明凸函数的图像在其切线上方，如@fig:mvt-convex-tangent所示。

::: figure fig:mvt-convex-tangent {fig=n1-convex-tangent width=0.8}
@fig:mvt-convex-chord的凸函数及其在$-1$、$1$和$3$处的切线，用彩色绘制。每条切线都在图像下方，并且只与图像相切于一点。
:::

第二部分可以判断许多函数是否为凸函数。函数$x^2$和$x^4$在$\mathbb{R}$上是凸的，因为$2 \ge 0$和$12x^2 \ge 0$。函数$1/x$在$(0, \infty)$上是凸的，满足$(1/x)'' = 2/x^3 > 0$，在$(-\infty, 0)$上是凹的。函数$\sqrt x$在$(0, \infty)$上是凹的，满足$(\sqrt x)'' = -\tfrac14 x^{-3/2} < 0$。函数$|x|$由三角不等式可知是凸的，但在0处不可导。因此@def:convex-function比该判别法更一般。

凸性可以从两个点推广到多个点。一个带权平均值 $t_1 x_1 + \dots + t_n x_n$ 由 $t_i \ge 0$ 和 $t_1 + \dots + t_n = 1$ 构成，是数字 $x_i$ 的加权平均。它介于最小值和最大值 $x_i$ 之间，因此它位于包含所有 $x_i$ 的每一个区间内。

::: proposition prop:jensen-finite (詹森不等式)
设$f$在区间$I$上是凸函数。$x_1, \dots, x_n \in I$，且$t_1, \dots, t_n \ge 0$满足$t_1 + \dots + t_n = 1$。则
$$ f\Big(\sum_{i=1}^{n} t_i x_i\Big) \le \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: proof
对$n$用数学归纳法。$n = 1$，两边都是$f(x_1)$。设$n \ge 2$，并假设对$n - 1$个点的命题成立。若$t_n = 1$，其他权重都是0，两边都是$f(x_n)$。否则$s = 1 - t_n > 0$。设$y = \sum_{i < n} (t_i/s) x_i$，它是$x_1, \dots, x_{n-1}$的加权平均，所以$y \in I$。于是$\sum_i t_i x_i = s y + t_n x_n$，其中$s + t_n = 1$。先由@def:convex-function，再由$n - 1$个点的命题，
$$ f(s y + t_n x_n) \le s f(y) + t_n f(x_n) \le s \sum_{i < n} \frac{t_i}{s} f(x_i) + t_n f(x_n) = \sum_{i=1}^{n} t_i f(x_i) . $$
:::

::: example ex:mvt-jensen (由詹森不等式得到平均数)
取所有权重$t_i = 1/n$。

1. 对于$f(x) = x^2$，詹森不等式给出$\big(\tfrac1n \sum x_i\big)^2 \le \tfrac1n \sum x_i^2$：均值的平方不超过平方的均值。
2. 对于$(0, \infty)$上的$f(x) = 1/x$和正数$x_i$，它给出$n / \sum x_i \le \tfrac1n \sum 1/x_i$。反过来就是$n / \sum (1/x_i) \le \tfrac1n \sum x_i$。左边是调和平均，因此调和平均不超过算术平均。
:::

对于第16章的凹函数$\ln$，同样的想法给出算术平均与几何平均的不等式；@exr:mvt-jensen-amgm给出了推导。

::: check chk:mvt-convex
1. $x^4 - x$在$\mathbb{R}$上是凸函数吗？
2. 在哪些区间上$x^3 - 3x$是凸函数，哪些区间上是凹函数？
3. 证明对所有实数$a, b, c$成立$(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$。
:::
