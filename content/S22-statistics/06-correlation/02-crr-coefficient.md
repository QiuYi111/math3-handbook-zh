---
title: 相关系数
---

我们想用一个数来表示线性关联的方向和强度。它不应依赖$x$和$y$的单位，也不应依赖作图方式。第5章给了我们一个没有单位的工具：z分数。

## z分数的乘积

过$\bar{x}$作一条竖直线，过$\bar{y}$作一条水平线，如@fig:crr-quadrants所示。它们相交于均值点$(\bar{x}, \bar{y})$，并把图分成四部分。

::: figure fig:crr-quadrants {fig=s22-crr-quadrants width=0.6}
带有直线$x = \bar{x}$和$y = \bar{y}$的饮料数据，两条直线都经过均值点。在标有$+$的区域中，两个z分数符号相同，乘积为正。12个点中有10个位于这些区域。
:::

设$z_{x,i}$是$x_i$在$x$值列表中的z分数，$z_{y,i}$是$y_i$在$y$值列表中的z分数。位于右上部分的点，两个z分数都为正。位于左下部分的点，两个z分数都为负。在这两种情况下，乘积$z_{x,i} z_{y,i}$都为正。在另外两部分中，两个z分数符号相反，乘积为负。

关联为正时，大多数点位于右上和左下两部分，多数乘积为正。关联为负时，多数乘积为负。没有关联时，点分布在四个部分，正、负乘积相互抵消。因此，乘积的平均值可以度量关联。

::: definition def:crr-r (相关系数)
设$(x_1, y_1), \dots, (x_n, y_n)$是值对，其中$\sigma_x > 0$，$\sigma_y > 0$。这些值对的**相关系数**是它们z分数乘积的平均值：
$$ r = \frac{1}{n} \sum_{i=1}^{n} z_{x,i} \, z_{y,i} = \frac{1}{n} \sum_{i=1}^{n} \frac{x_i - \bar{x}}{\sigma_x} \cdot \frac{y_i - \bar{y}}{\sigma_y} . $$
:::

我们常简称为“相关”。z分数没有单位，所以$r$也没有单位。当所有$x$值都相等时，$\sigma_x = 0$，这些值对没有相关系数。此时图是一列竖直的点，$x$无法告诉我们关于$y$的任何信息。

一个点在两个方向上都远离均值时，会得到较大的乘积。一个点靠近其中一条线时，无论另一个坐标如何，其乘积都接近于0。因此，在两个方向上都远离均值的点贡献最大。

## 一个小例子

::: example ex:crr-study (学习时间与成绩)
五名学生给出了他们为一次测验学习的小时数和测验成绩，这些数字是虚构的。求$r$。

| 学生 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 学习时间 $x$ | 1 | 2 | 3 | 4 | 5 |
| 成绩 $y$ | 50 | 55 | 65 | 60 | 70 |

均值是$\bar{x} = 3$和$\bar{y} = 300 / 5 = 60$。$x$的偏差是$-2, -1, 0, 1, 2$，它们的平方和为10，所以$\sigma_x = \sqrt{10 / 5} = \sqrt{2}$。$y$的偏差是$-10, -5, 5, 0, 10$，它们的平方和为250，所以$\sigma_y = \sqrt{250 / 5} = 5\sqrt{2}$。

$x$的z分数是$\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, 0, \frac{1}{\sqrt{2}}, \frac{2}{\sqrt{2}}$。$y$的z分数是偏差除以$5\sqrt{2}$：$\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0, \frac{2}{\sqrt{2}}$。乘积是$2, \frac{1}{2}, 0, 0, 2$，总和为4.5。所以
$$ r = \frac{4.5}{5} = 0.9 . $$
学得较多的学生往往得分较高，这五个点贴近一条上升的直线。
:::

对于@fig:crr-opening中的12天，同样的计算得到$\bar{x} = 28.5$度、$\sigma_x = 3.73$度、$\bar{y} = 139.3$杯饮料和$\sigma_y = 28.0$杯饮料。这12个乘积的平均值是$r = 0.966$。

## 手算公式

定义需要算出每一个z分数。用计算器时，第二个公式往往更简短。它只用$x_i$、$y_i$和$x_i y_i$的和。

::: proposition prop:crr-formula (r 的第二个公式)
对于满足$\sigma_x > 0$和$\sigma_y > 0$的数对，
$$ r = \frac{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sigma_x \sigma_y} = \frac{\frac{1}{n} \sum_{i=1}^{n} x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} . $$
:::

::: proof
第一种形式可以由定义利用@prop:sig-factor得到：积的每一项中，因子$\frac{1}{\sigma_x \sigma_y}$都相同，所以可以提到求和号外。

对于第二种形式，展开各项：$(x_i - \bar{x})(y_i - \bar{y}) = x_i y_i - \bar{x} y_i - \bar{y} x_i + \bar{x}\bar{y}$。由@prop:sig-add、@prop:sig-factor和@prop:sig-constant，
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} x_i y_i - \bar{x} \sum_{i=1}^{n} y_i - \bar{y} \sum_{i=1}^{n} x_i + n\bar{x}\bar{y} . $$
$y_i$的和与$x_i$的和分别是$n\bar{y}$和$n\bar{x}$。所以右边等于$\sum x_i y_i - n\bar{x}\bar{y} - n\bar{x}\bar{y} + n\bar{x}\bar{y} = \sum x_i y_i - n\bar{x}\bar{y}$。再除以$n$。
:::

::: example ex:crr-study-again (再看学习数据)
在@ex:crr-study中，乘积$x_i y_i$为50、110、195、240和350，总和为945。所以$\frac{1}{n} \sum x_i y_i = 189$，$\bar{x}\bar{y} = 3 \cdot 60 = 180$。另外，$\sigma_x \sigma_y = \sqrt{2} \cdot 5\sqrt{2} = 10$。由@prop:crr-formula，$r = \frac{189 - 180}{10} = 0.9$，与前面一致。
:::

::: pitfall pit:crr-rounding (第二个公式中的四舍五入)
在第二个公式中，$\frac{1}{n} \sum x_i y_i$和$\bar{x}\bar{y}$这两个数往往都很大，且彼此接近。如果先把它们四舍五入，它们的差可能损失大部分数位。应保留全部数字到计算结束，或者使用含偏差的第一种形式。
:::

::: remark rem:crr-other-divisor
许多书和计算器在计算标准差与乘积的和时，使用的除数是$n - 1$。这两处改动在商中抵消，所以得到的$r$相同。
:::

::: check chk:crr-coefficient
求四个数对$(1, 4)$、$(3, 2)$、$(5, 3)$、$(7, 1)$的相关系数。
:::
