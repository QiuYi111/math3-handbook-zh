---
title: 韦达公式
---

方程$x^2 - 10x + 21 = 0$的根是3和7，因为$x^2 - 10x + 21 = (x - 3)(x - 7)$。两根之和是$10$，即$x$的系数取相反数。两根之积是$21$，即常数项。本节证明：每个有实数根的二次方程都具有这个性质。

## 两个根，正确计数

由@thm:qf-discriminant可知，当$a \ne 0$且$D = b^2 - 4ac$时，方程$ax^2 + bx + c = 0$在$D > 0$时有两个不同的根，在$D = 0$时有一个根，在$D < 0$时没有根。对于两根之和与积，我们希望有根时总是有两个数。因此作如下约定：当$D = 0$时，唯一的根$-\frac{b}{2a}$是重根（@def:qf-double-root），我们把它计两次，称两根为$r = s = -\frac{b}{2a}$。

按照这个约定，当$D \ge 0$时，方程总有两个根$r$和$s$，求根公式给出这两个根：
$$ r = \frac{-b + \sqrt{D}}{2a}, \qquad s = \frac{-b - \sqrt{D}}{2a}. $$
当$D = 0$时，两个公式得到同一个数。

## 公式

::: theorem thm:vieta-formulas (韦达公式)
设 $a \ne 0$，且方程 $ax^2 + bx + c = 0$的判别式为 $D = b^2 - 4ac \ge 0$，根为 $r$ 和 $s$（重根计两次）。则
$$ r + s = -\frac{b}{a}, \qquad rs = \frac{c}{a}. $$
:::

这些是**韦达公式**，以十六世纪的法国律师弗朗索瓦·韦达命名。对于一个首项系数为1的方程 $x^2 + px + q = 0$，它们说明：根的和是 $-p$，根的积是 $q$。

::: proof
设$d = \sqrt{D}$。由求根公式，$r = \frac{-b + d}{2a}$和$s = \frac{-b - d}{2a}$。于是
$$ r + s = \frac{(-b + d) + (-b - d)}{2a} = \frac{-2b}{2a} = -\frac{b}{a}. $$
计算积时，我们用平方差公式（@thm:sp-difference-squares）：
$$ rs = \frac{(-b + d)(-b - d)}{4a^2} = \frac{b^2 - d^2}{4a^2} = \frac{b^2 - (b^2 - 4ac)}{4a^2} = \frac{4ac}{4a^2} = \frac{c}{a}. $$
这里$d^2 = D$，因为$D \ge 0$。
:::

证明使用了求根公式。另一种证明仅利用$r$和$s$是根这一事实。当根不相同时，该方法成立。

::: proof (第二证法：对于两个不同的根)
设$r \ne s$。两者都是根，所以
$$ ar^2 + br + c = 0 \quad \text{and} \quad as^2 + bs + c = 0. $$
将第二个方程从第一个方程中减去：$a(r^2 - s^2) + b(r - s) = 0$，所以$(r - s)\big(a(r + s) + b\big) = 0$。因式$r - s$不为0，所以$a(r + s) + b = 0$（由零积性质@thm:zp-zero-product）。这得到$r + s = -\frac{b}{a}$。现在$b = -a(r + s)$，且第一个方程变为
$$ c = -ar^2 - br = -ar^2 + a(r + s)r = ars. $$
所以 $rs = \frac{c}{a}$。
:::

::: example ex:vieta-check
方程$2x^2 - 7x + 3 = 0$有$D = 49 - 24 = 25$，其根为$\frac{7 \pm 5}{4}$，即$3$和$\frac12$。韦达公式预测和为$-\frac{-7}{2} = \frac72$，积为$\frac32$。确实$3 + \frac12 = \frac72$和$3 \cdot \frac12 = \frac32$。
:::

$x^2 - 10x + 21 = 0$的根显示了图中（@fig:vieta-parabola）的公式。抛物线的轴（$y = x^2 - 10x + 21$）位于两根之间（@prop:par-factored-axis），在$x = \frac{r + s}{2} = 5$处，即两根和的一半。顶点的高度为$21 - 25 = -4$。

::: figure fig:vieta-parabola {fig=s15-vieta-parabola width=0.8}
抛物线$y = x^2 - 10x + 21$与$x$轴相交于根 3 和 7。其对称轴$x = 5$位于两根之和的一半，每个根到对称轴的距离为 2。
:::

::: pitfall pit:vieta-no-roots (无根时的公式)
韦达定理要求方程有实根。方程$x^2 + x + 1 = 0$有$D = 1 - 4 = -3 < 0$，因此没有实数根。数$-1$和$1$不是“两根之和与两根之积”。使用公式前，先计算判别式。
:::

## 因式分解形式

第六章根据给定的根写出了方程（@prop:zp-given-roots）。现在反过来：根据多项式的根，把它分解为因式。

::: theorem thm:vieta-factor (利用根进行因式分解)
设$a \ne 0$和$D = b^2 - 4ac \ge 0$，再设$r$和$s$是$ax^2 + bx + c = 0$的根（重根计两次）。那么对任意数$x$
$$ ax^2 + bx + c = a(x - r)(x - s). $$
:::

::: proof
由@thm:vieta-formulas、$b = -a(r + s)$和$c = ars$。所以
$$ ax^2 + bx + c = ax^2 - a(r + s)x + ars = a\big(x^2 - (r + s)x + rs\big) = a(x - r)(x - s). $$
最后一步是展开 $(x - r)(x - s) = x^2 - rx - sx + rs$。
:::

该定理把每个满足$D \ge 0$的二次多项式分解成一次因式的乘积，根不是整数时也一样。

::: example ex:vieta-factor
(a) 因式分解 $6x^2 - x - 15$。这里 $D = 1 + 360 = 361 = 19^2$，根为 $\frac{1 \pm 19}{12}$，即 $\frac53$ 和 $-\frac32$。由 @thm:vieta-factor，
$$ 6x^2 - x - 15 = 6\left(x - \frac53\right)\left(x + \frac32\right) = 3\left(x - \frac53\right) \cdot 2\left(x + \frac32\right) = (3x - 5)(2x + 3). $$
(b) 因式分解 $x^2 - 4x + 1$。约化判别式是 $D' = 4 - 1 = 3$，根为 $2 \pm \sqrt3$。所以 $x^2 - 4x + 1 = (x - 2 - \sqrt3)(x - 2 + \sqrt3)$。
:::

当$D < 0$时，无法在实数范围内因式分解。假设对实数$r$和$s$有$ax^2 + bx + c = a(x - r)(x - s)$。那么$x = r$使右边等于0，所以$r$是一个根。但当$D < 0$时没有实数根。因此，例如$x^2 + x + 1$不能分解为两个实系数一次因式的乘积。

::: example ex:vieta-other-root
数$-2$是$3x^2 + 5x - 2 = 0$的一个根，因为$12 - 10 - 2 = 0$。求另一个根，不用公式。

根的乘积是 $\frac{c}{a} = -\frac23$。所以另一个根是 $s = -\frac23 \div (-2) = \frac13$。用和来验证：$-2 + \frac13 = -\frac53 = -\frac{b}{a}$。
:::

::: check chk:vieta-formulas
1. 先检查判别式，再求两根之和与两根之积：(a) $x^2 - 9x + 14 = 0$ (b) $4x^2 + 4x - 3 = 0$ (c) $x^2 - 2x + 5 = 0$。
2. 5 是方程 $x^2 - 3x - 10 = 0$的一个根。利用韦达定理求另一个根。
3. 用它的根分解因式：$2x^2 - 3x - 2$。
4. 证明 $x^2 - 6x + 7 = (x - 3 - \sqrt2)(x - 3 + \sqrt2)$。
:::
