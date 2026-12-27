---
title: 有理函数与倒数函数
---

两个多项式的商通常不是多项式。商给出了一类新的函数，就像分数$\frac{m}{n}$给出了整数之外的新数一样。

## 有理函数

::: definition def:rfn-rational (有理函数)
设函数$f$。如果有多项式$p$和$q$，其中$q$不是零多项式，使得
$$ f(x) = \frac{p(x)}{q(x)} $$
对$f$定义域中的每个$x$都成立。除非题目另有说明，定义域指自然定义域，即所有满足$q(x) \ne 0$的实数$x$。
:::

所以，**有理函数**就是第七章的代数分式，把它看作函数。每个多项式$p$都是有理函数，取$q = 1$即可。浓度$\frac{30t}{t + 20}$、第一章中的函数$\frac{x}{x^2 + 1}$和$\frac{x^3 - 1}{x^2 - 4}$都是有理函数。函数$\frac{1}{\sqrt{x}}$不是有理函数，$|x|$也不是，这里不证明这两点。

由@thm:rft-at-most-n可知，分母$q$最多有$n$个根，其中$n$是分母的次数。因此，有理函数的自然定义域是整个数轴去掉至多$n$个数。

::: example ex:rfn-domain (自然定义域)
（a）$\frac{2x - 1}{x^2 - 5x + 6}$：分母是$(x - 2)(x - 3)$，所以定义域是所有实数$x$，排除 2 和 3。

（b）$\frac{x}{x^2 + 1}$：分母至少为 1，所以定义域是$\mathbb{R}$。

（c）$\frac{x^2 - 1}{x - 1}$：定义域是全体$x \ne 1$。对这些$x$，函数值为$x + 1$，但这个函数不是多项式$x + 1$，因为它在 1 处没有定义。第二节把这个空缺的点叫作“洞”。
:::

## 倒数函数

最简单的非多项式有理函数是倒数函数$f(x) = \frac1x$，其定义域为$x \ne 0$。

::: proposition prop:rfn-reciprocal (倒数函数)
设$f(x) = \frac1x$，其中$x \ne 0$。

1. $f$是奇函数，并且对每个$x \ne 0$都有$f(f(x)) = x$。
2. $f$在$(0, \infty)$上是递减的，并在$(-\infty, 0)$上是递减的。
3. $f$的值域是所有$y \ne 0$。
4. 对每个$M > 0$：如果$0 < |x| < \frac1M$，则$|f(x)| > M$；如果$|x| > M$，则$|f(x)| < \frac1M$。
:::

::: proof
1. $f(-x) = \frac{1}{-x} = -\frac1x = -f(x)$，和 $f(f(x)) = \frac{1}{1/x} = x$。

2. 设$0 < a < b$。则$f(a) - f(b) = \frac1a - \frac1b = \frac{b - a}{ab} > 0$，因为$b - a > 0$且$ab > 0$，所以$f(a) > f(b)$。对$a < b < 0$作同样的计算也成立，因为仍有$ab > 0$。

3. 值$\frac1x$永远不等于 0，因为$x \cdot \frac1x = 1$。对$y \ne 0$，数$x = \frac1y$满足$f(x) = y$。

4. 如果$0 < |x| < \frac1M$，那么$|f(x)| = \frac{1}{|x|} > M$。如果$|x| > M$，那么$|f(x)| = \frac{1}{|x|} < \frac1M$。
:::

第一部分说明$f$是自身的反函数（@prop:finv-self），所以图像关于直线$y = x$对称。第四部分是主要结论：在 0 附近，函数值的绝对值很大；远离 0 时，函数值的绝对值很小。图像沿正$y$轴向上延伸，沿负$y$轴向下延伸，并在两端趋近于$x$轴。它从不与任一坐标轴相交。这条曲线是双曲线，它的两部分称为双曲线的两支。

函数$g(x) = \frac{1}{x^2}$在 0 附近和远离 0 时的变化方式相同，只有一处不同。它是偶函数，且函数值为正，所以两支都在$x$轴上方。@fig:rfn-reciprocal展示了这两个图像。

::: figure fig:rfn-reciprocal {fig=s17-rfn-reciprocal width=1}
（a）$y = \frac1x$的图像。它的一支在平面的第一象限，另一支在第三象限，虚线$y = x$是对称轴。（b）$y = \frac{1}{x^2}$的图像。两支都在$x$轴上方，图像关于$y$轴对称。
:::

## 平移后的双曲线

在第二章中，我们写出了$\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$（@ex:tr-fraction-moved）。它的图像是把$\frac1x$的图像纵向拉伸 3 倍，向右平移 2 个单位，再向上平移 1 个单位得到的。对任意两个一次多项式的商，也都可以这样做。

::: proposition prop:rfn-moebius (一次多项式的商)
设$f(x) = \frac{ax + b}{cx + d}$，其中$c \ne 0$，并设$D = ad - bc$。则对每个$x \ne -\frac{d}{c}$，
$$ f(x) = \frac{a}{c} - \frac{D}{c^2} \cdot \frac{1}{x + \frac{d}{c}}. $$
若$D \ne 0$，则$f$的图像是$\frac1x$的图像纵向伸缩$\frac{|D|}{c^2}$倍，当$D > 0$时关于$x$轴翻转，再平移，使它的中心为点$\left(-\frac dc, \frac ac\right)$。若$D = 0$，则$f$在其定义域上恒等于常数$\frac ac$。
:::

::: proof
用$cx + d$除$ax + b$，商是数$\frac ac$，且
$$ ax + b = \frac ac (cx + d) + b - \frac{ad}{c} = \frac ac (cx + d) - \frac{D}{c}. $$
除以$cx + d = c\left(x + \frac dc\right)$：
$$ f(x) = \frac ac - \frac{D}{c} \cdot \frac{1}{c\left(x + \frac dc\right)} = \frac ac - \frac{D}{c^2} \cdot \frac{1}{x + \frac dc}. $$
这是$A \cdot \frac{1}{x - h} + k$，其中$A = -\frac{D}{c^2}$、$h = -\frac dc$、$k = \frac ac$；由@thm:tr-combined可知如何平移。若$D = 0$，则第二项为 0。
:::

中心$\left(-\frac dc, \frac ac\right)$是两条直线$x = -\frac dc$和$y = \frac ac$的交点。由@thm:eo-centre可知，图像关于这个点对称，因为$\frac{A}{t}$在$t$上是奇函数。图像靠近这两条直线，如@fig:rfn-moved所示。

::: figure fig:rfn-moved {fig=s17-rfn-moved width=0.6}
$y = \frac{3x - 1}{x - 2} = 3 + \frac{5}{x - 2}$的图像。它是把$\frac1x$的图像纵向拉伸 5 倍，再平移，使其中心为$(2, 3)$得到的。虚线$x = 2$和$y = 3$在中心处相交。
:::

::: example ex:rfn-moebius (三个一次分式)
（a）$\frac{3x - 1}{x - 2}$：这里$3x - 1 = 3(x - 2) + 5$，所以值为$3 + \frac{5}{x - 2}$。中心是$(2, 3)$，两支位于中心的右上方和左下方，与$\frac1x$相同。

（b）$\frac{x}{1 - x}$：这里$x = -(1 - x) + 1$，所以值为$-1 + \frac{1}{1 - x} = -1 - \frac{1}{x - 1}$。中心是$(1, -1)$，负号使两支的方向翻转：它们位于中心的左上方和右下方。

(c) $\frac{2x + 4}{x + 2}$: 这里 $D = 2 \cdot 2 - 4 \cdot 1 = 0$，而且确实 $2x + 4 = 2(x + 2)$。该函数对每一个 $x \ne -2$ 的值都是 2。它的图像是一条直线 $y = 2$，不包含点 $(-2, 2)$。
:::

这个命题也给出了值域。若$D \ne 0$，则项$\frac{1}{x + d/c}$取除 0 以外的所有值（@prop:rfn-reciprocal），所以$f$取除$\frac ac$以外的所有值。这就是我们在@ex:dom-range-fraction中为$\frac{x + 1}{x - 2}$求得的值域。

::: pitfall pit:rfn-decreasing (每支上都递减)
函数$\frac1x$在$(-\infty, 0)$上和$(0, \infty)$上都递减。不说区间而说“$\frac1x$是递减的”是错误的，由此从$-1 < 2$推出$\frac{1}{-1} > \frac12$也是错误的。比较两个函数值时，先要检查这两个数是否在同一支上。
:::

::: check chk:rfn-reciprocal
1. 求$\frac{x + 3}{x^2 - 9}$、$\frac{1}{x^2 + 2x + 2}$和$\frac{x^2}{x^3 - x}$的自然定义域。
2. 将$\frac{2x + 5}{x + 1}$写成$k + \frac{A}{x - h}$。给出其图像的中心及其值域。
3. 对哪些$x$，$\frac{1}{x^2} > 100$成立？对哪些$x$，$\frac{1}{x^2} < 0.01$成立？
:::
