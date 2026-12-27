---
title: 两边底数相同
---

某些指数方程无需新工具。方程 $2^x = 32$ 的解为 $x = 5$，因为 $32 = 2^5$。在本节中，我们将这一思想转化为一种方法，并证明该方法能求出所有解。

## 指数方程

::: definition def:xeq-equation (指数方程)
**指数方程**是未知数出现在指数中的方程，例如$2^x = 32$、$3 \cdot 2^x = 50$或$4^x - 6 \cdot 2^x + 8 = 0$。
:::

方程$x^2 = 9$不是指数方程：其中未知数是底数。区别很重要。方程$x^2 = 9$有两个解，分别是$3$和$-3$。方程$2^x = 8$只有一个解，因为函数$x \mapsto 2^x$是一对一的。

## 比较指数

::: proposition prop:xeq-compare (同一底数的幂)
设$b > 0$且$b \ne 1$。对所有实数$s$和$t$，
$$ b^s = b^t \quad \text{exactly when} \quad s = t. $$
:::

::: proof
若$s = t$，则$b^s = b^t$。反过来，当$b > 1$时，由@thm:expf-shape知函数$x \mapsto b^x$是一对一的，所以$b^s = b^t$可得$s = t$。当$0 < b < 1$时，$\frac{1}{b} > 1$且$b^x = \left(\frac{1}{b}\right)^{-x}$。所以由$b^s = b^t$得$\left(\frac{1}{b}\right)^{-s} = \left(\frac{1}{b}\right)^{-t}$，进而得$-s = -t$，所以$s = t$。
:::

不把底数取为1是有原因的：对所有$1^s = 1^t$和$s$，都有$t$。所以方法如下：把两边都写成同一底数$b \ne 1$的幂，再令指数相等。每一步都得到与原方程等价的方程，所以既不会丢解，也不会多出解。

::: example ex:xeq-four-eight
解 $4^{x + 1} = 8^x$。

4 和 8 都是 2 的幂：$4 = 2^2$和$8 = 2^3$。根据幂的法则，
$$ 4^{x + 1} = \left(2^2\right)^{x + 1} = 2^{2x + 2} \qquad \text{and} \qquad 8^x = \left(2^3\right)^x = 2^{3x}. $$
所以方程为$2^{2x + 2} = 2^{3x}$。由@prop:xeq-compare知，它等价于$2x + 2 = 3x$，所以$x = 2$。验证：$4^3 = 64$和$8^2 = 64$。@fig:xeq-four-eight画出了这两条曲线。
:::

::: figure fig:xeq-four-eight {fig=s18-xeq-four-eight width=0.65}
曲线$y = 4^{x + 1}$和$y = 8^x$在一点$(2, 64)$相交。该点左侧，第一条曲线在上方；右侧，第二条曲线在上方。
:::

::: example ex:xeq-roots
解（a）$9^x = \frac{1}{27}$和（b）$25^x = 5\sqrt{5}$。

（a）$9^x = 3^{2x}$和$\frac{1}{27} = 3^{-3}$。所以$2x = -3$和$x = -\frac{3}{2}$。

（b）$25^x = 5^{2x}$和$5\sqrt{5} = 5^1 \cdot 5^{1/2} = 5^{3/2}$，其中用到第二章的有理指数。所以$2x = \frac{3}{2}$和$x = \frac{3}{4}$。
:::

::: example ex:xeq-quadratic-exponent
解 $2^{x^2 - 3x} = \frac{1}{4}$。

写出$\frac{1}{4} = 2^{-2}$。然后$x^2 - 3x = -2$，所以$x^2 - 3x + 2 = (x - 1)(x - 2) = 0$。解为$x = 1$和$x = 2$。这里指数方程有两个解，因为指数$x^2 - 3x$两次取到值$-2$。@fig:xeq-quadratic-exponent展示了这一点。
:::

::: figure fig:xeq-quadratic-exponent {fig=s18-xeq-quadratic-exponent width=0.65}
曲线$y = 2^{x^2 - 3x}$与直线$y = \frac{1}{4}$相交于$x = 1$和$x = 2$。曲线的最低点位于$x = \frac{3}{2}$，高度为$2^{-9/4} \approx 0.21$。
:::

::: pitfall pit:xeq-different-bases (底数不同的指数)
兰兰这样解$4^{x + 1} = 8^x$：“两边相等，所以指数相等：$x + 1 = x$。这是错误的，因此方程无解。”但@prop:xeq-compare需要两边都有相同的底数。底数4和8不同，而$4^3 = 8^2$表明不同的指数也可能得到相等的幂。首先将两边都写成以2为底，如@ex:xeq-four-eight所示。
:::

## 幂的乘积与和

指数运算法则常能把方程化为$b^s = b^t$的形式。

::: example ex:xeq-product
解方程$2^x \cdot 4^{x - 1} = 32$。

由乘积法则，左边是$2^x \cdot 2^{2x - 2} = 2^{3x - 2}$。右边是$2^5$。所以$3x - 2 = 5$，$x = \frac{7}{3}$。
:::

::: example ex:xeq-common-factor
解方程$3^{x + 2} + 3^x = 90$。

这里左边是幂的和，乘积法则不适用于和。但$3^{x + 2} = 9 \cdot 3^x$，所以左边是$9 \cdot 3^x + 3^x = 10 \cdot 3^x$。方程变为$10 \cdot 3^x = 90$，所以$3^x = 9 = 3^2$，$x = 2$。
:::

并非每一个方程都能用此法求解。方程$2^x = 5$要求将2变为5的指数，而2的任何简单次幂都不等于5。由@thm:expf-range可知，存在唯一一个解，位于2与3之间。下一节会给出它的名称。

::: check chk:xeq-same-base
1. 解$5^{2x - 1} = 125$和$\left(\frac{1}{2}\right)^x = 16$。
2. 解 $27^x = 9^{x + 2}$。
3. 解 $3^{x^2} = 81$。
4. 解 $2^{x + 3} - 2^x = 56$。
:::
