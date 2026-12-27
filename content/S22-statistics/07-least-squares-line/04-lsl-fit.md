---
title: 这条直线拟合得有多好？
---

每组满足$\sigma_x > 0$的点对都有一条最小二乘线，即使是圆形的散点图或呈抛物线形的点。所以我们需要方法来描述直线拟合得有多好。本节测量残差的大小，并观察它们的分布规律。

## 最佳直线的残差是什么

::: theorem thm:lsl-residuals (最小二乘线的残差)
设$e_1, \dots, e_n$为满足$\sigma_x > 0$和$\sigma_y > 0$的点对的最小二乘线的残差。则：

1. 残差之和为0，因此它们的平均值为0；
2. $\sum_{i=1}^{n} (x_i - \bar{x}) e_i = 0$;
3. $e_i^2$的平均值是$\sigma_y^2 (1 - r^2)$，因此残差的标准差是$\sigma_e = \sigma_y \sqrt{1 - r^2}$。
:::

::: proof
由@sec:lsl-line，$e_i = (y_i - \bar{y}) - b(x_i - \bar{x})$，其中$b = r\frac{\sigma_y}{\sigma_x}$。

1. $y$与$x$的偏差相加为0，所以$\sum e_i = 0 - b \cdot 0 = 0$。

2. 由@prop:sig-add、@prop:sig-factor和@prop:crr-formula可知，
$$ \sum (x_i - \bar{x}) e_i = \sum (x_i - \bar{x})(y_i - \bar{y}) - b \sum (x_i - \bar{x})^2 = n r \sigma_x \sigma_y - r\frac{\sigma_y}{\sigma_x} \cdot n\sigma_x^2 = 0 . $$

3. 由@thm:lsl-line得$\sum e_i^2 = n\sigma_y^2(1 - r^2)$。两边除以$n$。由第1部分可知，残差的平均值为0，所以残差平方的平均值就是它的方差。
:::

第2部分说明，残差与$x$没有线性关联：如果$\sigma_e > 0$，那么由@prop:crr-formula可知，残差与$x$的相关系数为0。这条直线已经去掉了所有线性趋势，剩下的部分没有趋势。

第3部分给出了典型偏差的大小。对于饮料，$\sigma_e = 27.97 \sqrt{1 - 0.9662^2} = 7.2$杯饮料。对于五名学生，$\sigma_e = 5\sqrt{2} \cdot \sqrt{0.19} = 3.08$分。

## 方差的比例

::: definition def:lsl-r2 (决定系数)
最小二乘直线的**决定系数**是
$$ 1 - \frac{\text{residual sum of squares of the line}}{\text{residual sum of squares of the line } y = \bar{y}} . $$
:::

直线$y = \bar{y}$是不使用$x$时最好的直线，它的残差平方和是$n\sigma_y^2$（@prop:lsl-constant）。最小二乘直线的残差平方和是$n\sigma_y^2(1 - r^2)$。所以决定系数是
$$ 1 - \frac{n\sigma_y^2 (1 - r^2)}{n\sigma_y^2} = r^2 . $$
它表示这条直线用$x$解释了$y$的方差的多大比例，而$1 - r^2$是留在残差里的比例。

::: proposition prop:lsl-split (方差分为两部分)
最小二乘直线的预测值$\hat{y}_i$的平均值是$\bar{y}$，方差是$r^2 \sigma_y^2$。所以
$$ \sigma_y^2 = r^2 \sigma_y^2 + \sigma_y^2 (1 - r^2) , $$
预测的方差加上残差的方差。
:::

::: proof
这里$\hat{y}_i = \bar{y} + b(x_i - \bar{x})$。$x$的偏差之和为0，所以$\hat{y}_i$的平均值是$\bar{y}$。它们的偏差是$b(x_i - \bar{x})$，所以由@prop:sig-factor可知，它们的方差是$b^2 \sigma_x^2 = r^2 \frac{\sigma_y^2}{\sigma_x^2} \sigma_x^2 = r^2 \sigma_y^2$。由@thm:lsl-residuals可知，残差的方差是$\sigma_y^2 (1 - r^2)$。两者相加等于$\sigma_y^2$。
:::

::: example ex:lsl-r2 (饮料的例子)
对于饮料，$r^2 = 0.9662^2 = 0.934$。温度解释了大约93%的销售量方差。残差平方和是623.6，而直线$y = \bar{y}$的残差平方和是$12\sigma_y^2 = 9390.7$。对于@ex:lsl-tests中的两个测验，$r^2 = 0.37$：第一个测验只能解释第二个测验方差的约三分之一。
:::

::: pitfall pit:lsl-r2 (r的平方小于r)
相关系数为0.5听起来像是解释了一半的方差，但它只能解释方差的$0.5^2 = 25\%$。残差的标准差是$\sigma_y$的$\sqrt{1 - 0.25} = 0.87$，所以相关系数为0.5时，预测的典型误差只缩小了13%。
:::

## 残差图

$r^2$和$\sigma_e$说明残差有多大。它们不能说明直线是不是合适的形式。为此，我们画出残差图。

::: definition def:lsl-residual-plot (残差图)
一条直线的**残差图**是点$(x_i, e_i)$的散点图：每个点的横坐标是它的$x$值，纵坐标是它的残差。
:::

由@thm:lsl-residuals可知，最小二乘直线的残差平均值为0，并且与$x$没有线性关联。当直线是合适的形式时，残差图是围绕0的一条没有规律的带。残差图中出现曲线、越来越宽的扇形，或一个远离其他点的孤立点，都是警示信号。@fig:lsl-residuals展示了一个好的残差图和一个差的残差图。

::: figure fig:lsl-residuals {fig=s22-lsl-residuals width=1}
安斯康姆数据@anscombe1973中集合I和集合II的残差图，它们共用直线$y = 3 + 0.5x$。集合I没有规律。集合II的残差呈拱形，所以曲线比直线更适合集合II。
:::

::: example ex:lsl-anscombe (具有相同直线的两组数据)
集合I和集合II来自@fig:crr-anscombe，它们有相同的最小二乘直线$y = 3 + 0.5x$和相同的$r^2 = 0.816^2 = 0.67$。@fig:lsl-residuals显示了它们的残差图。对于集合I，残差在所有$x$处都在0的上下散落。对于集合II，两端为负，中间为正。直线以规律的方式偏离，所以直线对集合II来说是错误的形式。
:::

::: check chk:lsl-fit
某对数据的最小二乘直线有$r = -0.8$，且$\sigma_y = 15$。(a) 这条直线解释了$y$的方差的多少比例？(b) 求残差的标准差。(c) 残差图呈扇形：$x$小的残差也小，$x$大的残差也大。这说明什么？
:::
