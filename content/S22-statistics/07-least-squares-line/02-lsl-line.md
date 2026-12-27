---
title: 最小二乘线
---

现在我们让直线倾斜。我们寻找使$y = a + bx$的残差平方和最小的数$a$和$b$。我们分两步做：先对固定斜率$b$求最佳截距$a$，再求最佳斜率。

## 固定斜率时的最佳截距

固定斜率$b$。$y = a + bx$的残差是
$$ e_i = (y_i - b x_i) - a . $$
所以$a$对列表$w_i = y_i - b x_i$来说，相当于@prop:lsl-constant中的常数$c$。由@prop:sig-add和@prop:sig-factor，这个列表的平均数是$\bar{w} = \bar{y} - b\bar{x}$。由@prop:lsl-constant，最佳截距是$a = \bar{y} - b\bar{x}$。

有了这个截距，直线就是$y = \bar{y} + b(x - \bar{x})$。它经过均值点$(\bar{x}, \bar{y})$。所以对每个斜率，该斜率下的最佳直线都经过均值点。这条直线的残差是
$$ e_i = (y_i - \bar{y}) - b(x_i - \bar{x}) . $$

## 最佳斜率

::: theorem thm:lsl-line (最小二乘线)
设$(x_1, y_1), \dots, (x_n, y_n)$为具有$\sigma_x > 0$和$\sigma_y > 0$的点对，设$r$为其相关系数。在所有直线$y = a + bx$中，恰好有一条使残差平方和最小。它的直线是
$$ b = r \, \frac{\sigma_y}{\sigma_x} , \qquad a = \bar{y} - b\bar{x} . $$
它经过均值点，其残差平方和为 $n\sigma_y^2 (1 - r^2)$。
:::

::: proof
设$S(a, b)$为直线$y = a + bx$的残差平方和，又设$b^* = r \frac{\sigma_y}{\sigma_x}$和$a^* = \bar{y} - b^* \bar{x}$。

第1步：根据本节第一部分，$S(a, b) \ge S(\bar{y} - b\bar{x}, b)$对所有$a$和$b$成立，当且仅当$a = \bar{y} - b\bar{x}$。

第2步：写出$Q(b) = S(\bar{y} - b\bar{x}, b)$。对残差$(y_i - \bar{y}) - b(x_i - \bar{x})$平方后相加，并加上@prop:sig-add和@prop:sig-factor：
$$ Q(b) = \sum (y_i - \bar{y})^2 - 2b \sum (x_i - \bar{x})(y_i - \bar{y}) + b^2 \sum (x_i - \bar{x})^2 . $$
三个和分别是$n\sigma_y^2$、$n r \sigma_x \sigma_y$（由@prop:crr-formula）和$n\sigma_x^2$。所以
$$ Q(b) = n \left( \sigma_x^2 b^2 - 2 r \sigma_x \sigma_y \, b + \sigma_y^2 \right) . $$
将括号除以$\sigma_x^2$，并用@thm:cs-complete配成完全平方：
$$ b^2 - 2 r \frac{\sigma_y}{\sigma_x} b + \frac{\sigma_y^2}{\sigma_x^2} = \left( b - r\frac{\sigma_y}{\sigma_x} \right)^2 + \frac{\sigma_y^2}{\sigma_x^2} (1 - r^2) . $$
乘回 $n\sigma_x^2$：
$$ Q(b) = n\sigma_x^2 (b - b^*)^2 + n\sigma_y^2 (1 - r^2) . $$
由@prop:cs-least、$Q(b) \ge n\sigma_y^2(1 - r^2)$，等号成立当且仅当$b = b^*$。

步骤3：对于所有$a$和$b$，步骤1和步骤2得到$S(a, b) \ge Q(b) \ge Q(b^*) = S(a^*, b^*)$。如果$S(a, b) = S(a^*, b^*)$，则两个不等式都变为等式。然后由步骤2得$b = b^*$，由步骤1得$a = \bar{y} - b^* \bar{x} = a^*$。因此，直线$y = a^* + b^* x$是唯一的最佳直线。由步骤1可知，它经过均值点。
:::

::: definition def:lsl-line (最小二乘线)
由@thm:lsl-line给出的直线，是这些点对的**最小二乘直线**。许多书称它为$y$对$x$的回归直线。
:::

@fig:lsl-slope显示了五名学生的第2步。所有直线都经过均值点$(3, 60)$。残差平方和是斜率$b$的二次函数，在$b = 4.5$处最小。

::: figure fig:lsl-slope {fig=s22-lsl-slope width=1}
(a) 五名学生和过均值点的三条直线，斜率分别为 2、4.5 和 7。(b) 过$(3, 60)$、斜率为$b$的直线的残差平方和是$10(b - 4.5)^2 + 47.5$。
:::

::: example ex:lsl-study (五名学生的直线)
对于@ex:crr-study中的五名学生，$r = 0.9$，$\sigma_x = \sqrt{2}$，$\sigma_y = 5\sqrt{2}$，$\bar{x} = 3$和$\bar{y} = 60$。由@thm:lsl-line，
$$ b = 0.9 \cdot \frac{5\sqrt{2}}{\sqrt{2}} = 4.5 , \qquad a = 60 - 4.5 \cdot 3 = 46.5 . $$
最小二乘线是$y = 46.5 + 4.5x$：每多学习一小时，平均分数增加4.5分。其残差平方和为$5 \cdot 50 \cdot (1 - 0.81) = 47.5$，如我们在@ex:lsl-residuals中所求。
:::

::: example ex:lsl-drinks (饮料的直线)
在12天里，$\bar{x} = 28.5$，$\sigma_x = 3.731$，$\bar{y} = 139.33$，$\sigma_y = 27.97$和$r = 0.9662$。然后
$$ b = 0.9662 \cdot \frac{27.97}{3.731} = 7.25 , \qquad a = 139.33 - 7.2455 \cdot 28.5 = -67.2 . $$
最小二乘线是$y = -67.2 + 7.25x$。在30度的日子里，它预测$-67.2 + 7.25 \cdot 30 = 150$杯饮料，四舍五入到最接近的整数。
:::

## 用z分数表示的直线

最小二乘直线在z分数中有简洁形式。将$\hat{y} = \bar{y} + r \frac{\sigma_y}{\sigma_x}(x - \bar{x})$减去$\bar{y}$，再除以$\sigma_y$：
$$ \frac{\hat{y} - \bar{y}}{\sigma_y} = r \cdot \frac{x - \bar{x}}{\sigma_x} . $$
用文字表述：$y$的预测z分数是$r$倍的$x$的z分数。比平均值高一天一个标准差的温度，预计会比平均值多卖$r = 0.97$个标准差。这种形式解释了斜率：$x$的一个标准差对应$r$个$y$的标准差，即对应$r\sigma_y$个$y$单位。除以$\sigma_x$个$x$单位，得到斜率$r\frac{\sigma_y}{\sigma_x}$。

::: remark rem:lsl-formula
由@prop:crr-formula，得$r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$。这种斜率的形式无需$\sigma_y$。对五名学生而言，它给出$\frac{189 - 180}{2} = 4.5$。
:::

::: pitfall pit:lsl-units (斜率具有单位)
相关系数$r$没有单位，但斜率$b$具有$y$每单位$x$的单位：每度饮品数，或每小时点数。单位改变会改变斜率。在华氏度时，饮品直线每度上升$\frac{7.25}{1.8} = 4.03$饮品，具有相同的$r$。
:::

::: check chk:lsl-line
对于这个镇上的成年人，身高均值为 170 厘米，标准差为 8 厘米（虚构数值）。体重均值为 65 千克，标准差为 10 千克，且 $r = 0.5$。求用身高预测体重的最小二乘直线，并求出身高为 180 厘米的成年人的预测体重。
:::
