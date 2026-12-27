---
title: 平方根的法则
---

怎样求$\sqrt{36 \cdot 49}$？你可以算出$36 \cdot 49 = 1764$，再找它的根。但有一个更简便的方法：$\sqrt{36} \cdot \sqrt{49} = 6 \cdot 7 = 42$，并且$42^2 = 1764$。这是一条一般法则的一个例子。

## 积的平方根

::: theorem thm:sqr-product (积的平方根)
设$a \ge 0$和$b \ge 0$。则$\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$。
:::

::: proof
我们使用@thm:sqr-one-root：我们证明$\sqrt{a} \cdot \sqrt{b}$等于0或正数，且它的平方是$ab$。两个根都等于0或正数，因此它们的乘积是0或正数。它的平方是
$$
\left(\sqrt{a} \cdot \sqrt{b}\right)^2 = \sqrt{a} \cdot \sqrt{b} \cdot \sqrt{a} \cdot \sqrt{b} = \left(\sqrt{a}\right)^2 \cdot \left(\sqrt{b}\right)^2 = a \cdot b.
$$
只有一个数是0或正数，其平方为$ab$，这个数是$\sqrt{ab}$。所以$\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$。
:::

@fig:sqr-product展示了用方块表示的规则。边长为6的正方形由3行3个方块组成，每个方块是边长为2的正方形。面积是$4 \cdot 9 = 36$，边长是$2 \cdot 3 = 6$。所以$\sqrt{4 \cdot 9} = \sqrt{4} \cdot \sqrt{9}$。

::: figure fig:sqr-product {fig=s12-sqr-product width=0.5}
九块面积为4的瓷砖组成一个面积为$4 \cdot 9 = 36$的正方形。它的边长是$2 \cdot 3 = 6$。
:::

这个规则双向成立。从左到右读，它将一个大根分解为若干小根；从右到左读，它将两个根合并为一个根。

::: example ex:sqr-product (使用乘积法则)
1. $\sqrt{1600} = \sqrt{16 \cdot 100} = \sqrt{16} \cdot \sqrt{100} = 4 \cdot 10 = 40$.
2. $\sqrt{2} \cdot \sqrt{8} = \sqrt{16} = 4$，尽管$\sqrt{2}$和$\sqrt{8}$都不是整数。
3. $\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$。用$\sqrt{2} \approx 1.414$，可得$\sqrt{50} \approx 7.07$。
4. $\sqrt{3^4 \cdot 7^2} = \sqrt{3^4} \cdot \sqrt{7^2} = 3^2 \cdot 7 = 63$，因为 $\left(3^2\right)^2 = 3^4$。
:::

最后一个例子给出了一个判断平方数的方法。把一个整数写成质数的乘积。如果每个质因数出现的次数都是偶数，这个数就是平方数，把每个指数除以2就能求出它的平方根。例如，$576 = 2^6 \cdot 3^2$，所以$\sqrt{576} = 2^3 \cdot 3 = 24$。

## 商的平方根

::: proposition prop:sqr-quotient (商的平方根)
设$a \ge 0$和$b > 0$。则$\sqrt{\dfrac{a}{b}} = \dfrac{\sqrt{a}}{\sqrt{b}}$。
:::

::: proof
这个数$\frac{\sqrt{a}}{\sqrt{b}}$是0或正数，因为$\sqrt{a} \ge 0$和$\sqrt{b} > 0$。它的平方是$\frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$。由@thm:sqr-one-root可知，它是$\sqrt{\frac{a}{b}}$。
:::

所以$\sqrt{\frac{9}{25}} = \frac{3}{5}$，并且$\sqrt{0.49} = \sqrt{\frac{49}{100}} = \frac{7}{10} = 0.7$。

## 和的平方根

求和没有这样的法则。@fig:sqr-sum-not比较了$\sqrt{9} + \sqrt{16}$和$\sqrt{9 + 16}$。面积为9和16的两个正方形并排放置，边长分别是$3 + 4 = 7$。一个面积为$9 + 16 = 25$的正方形，边长是5。所以$\sqrt{9 + 16} = 5$，但$\sqrt{9} + \sqrt{16} = 7$。

::: figure fig:sqr-sum-not {fig=s12-sqr-sum-not width=0.75}
（a）面积为9和16的两个正方形，边长分别是3和4，合起来是7。（b）面积为25的正方形，边长是5，小于7。
:::

::: pitfall pit:sqr-sum (和的平方根)
和的平方根不是平方根的和：$\sqrt{a + b}$不等于$\sqrt{a} + \sqrt{b}$。一个例子就足以说明一条法则是错误的，而$\sqrt{9 + 16} = 5 \ne 7$就是这样的例子。第9章你会再次遇到这个错误，它会出现在直角三角形的边（@pit:pyth-sum）中。
:::

## 方程 x² = c

哪些数$x$满足$x^2 = 4$？2和$-2$满足。@fig:sqr-equation画出了$y = x^2$的图像，以及一条高度为$c$的直线。$x^2 = c$的解，就是这条直线与曲线相交的位置。

::: figure fig:sqr-equation {fig=s12-sqr-equation width=0.9}
（a）直线$y = 4$与曲线相交两次，交于$x = -2$和$x = 2$。（b）直线$y = 0$与曲线相切一次，切于$x = 0$。（c）直线$y = -1$与曲线不相交。
:::

::: theorem thm:sqr-equation (方程 x² = c)
1. 如果$c > 0$，方程$x^2 = c$恰有两个解：$x = \sqrt{c}$和$x = -\sqrt{c}$。
2. 如果$c = 0$，它恰有一个解：$x = 0$。
3. 如果$c < 0$，则无解。
:::

::: proof
设$c \ge 0$。如果$x^2 = c$，那么由@prop:sqr-root-abs得$|x| = \sqrt{x^2} = \sqrt{c}$。所以$x = \sqrt{c}$或$x = -\sqrt{c}$。两个数都是解，因为$\left(\sqrt{c}\right)^2 = c$且$\left(-\sqrt{c}\right)^2 = c$。当$c > 0$时，这两个解不同，因为$\sqrt{c} > 0$。当$c = 0$时，两个解都是0。如果$c < 0$，那么没有任何数的平方是$c$，根据@prop:sqr-square-nonneg。
:::

::: example ex:sqr-equation (解含平方的方程)
1. 由$x^2 = 81$得$x = 9$或$x = -9$。
2. 由$2x^2 = 50$得$x^2 = 25$，所以$x = 5$或$x = -5$。
3. 由$x^2 + 7 = 3$得$x^2 = -4$。方程无解。
4. 一块正方形地砖的面积是$0.09\ \text{m}^2$。它的边长$s$满足$s^2 = 0.09$，所以$s = 0.3$或$s = -0.3$。边长不能是负数，所以边长是$0.3$米，也就是30厘米。
:::

::: check chk:sqr-rules
1. 计算$\sqrt{25 \cdot 64}$和$\sqrt{3} \cdot \sqrt{12}$。
2. 计算$\sqrt{\frac{16}{81}}$和$\sqrt{0.0025}$。
3. $\sqrt{36 + 64} = 6 + 8$成立吗？计算两边。
4. 解$x^2 = 121$、$x^2 = 0$和$3x^2 = -12$。
:::
