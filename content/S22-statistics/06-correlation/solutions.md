---
title: 答案与解法
---

## 自我检测

::: answer chk:crr-association
(a) 正相关：较重的包裹运费更高。(b) 无相关：鞋码与名字毫无关系。(c) 负相关：速度越高，时间越短。形状是曲线，因为时间等于路程除以速度。
:::

::: answer chk:crr-coefficient
均值是 $\bar{x} = 4$ 和 $\bar{y} = 2.5$。偏差是 $-3, -1, 1, 3$ 和 $1.5, -0.5, 0.5, -1.5$。它们的乘积是 $-4.5, 0.5, 0.5, -4.5$，总和为 $-8$，平均值为 $-2$。也已知 $\sigma_x = \sqrt{20 / 4} = \sqrt{5}$ 和 $\sigma_y = \sqrt{5 / 4} = \frac{\sqrt{5}}{2}$，所以 $\sigma_x \sigma_y = 2.5$。由 @prop:crr-formula 得 $r = \frac{-2}{2.5} = -0.8$。
:::

::: answer chk:crr-properties
(a) 两种改变都乘以正数，因此$r = 0.6$乘以@prop:crr-units。(b) 变换$y' = 100 - y$的因子是$-1$，因此$r = -0.6$。(c) 由@prop:crr-swap，$r = 0.6$。
:::

::: answer chk:crr-limits
(a) 不是。人小时候长得快，约18岁就停止生长，所以点云沿一条曲线，而不是直线。(b) 就目前的数据而言，不是。停业的那一天是远在点云下方的一个有影响的点。它属于另一种情况，所以我们把它去掉，并在报告中说明。(c) 不是。国家平均值的相关性是生态相关性，不能说明某一个人的情况。它也不能证明因果关系。
:::

::: answer chk:crr-cause
(a) 火灾多的城镇买的消防车更多。(b) 城镇的大小：大城镇火灾多，消防车也多。(c) 不是。这项调查是观察性研究，两种解释都符合数据，而消防车并不会引起火灾。
:::

## 练习题

::: solution exr:crr-direction
(a) 正相关。对于小树，直线是合适的；但老树长得慢，所以点云弯曲。(b) 如果其他条件都不变，则是负相关。(c) 无相关。(d) 距离在童年时增长，到老年时下降，所以点云是一条有顶点的曲线，直线是不合适的形状。
:::

::: solution exr:crr-four
均值是 $\bar{x} = \bar{y} = 2.5$，两个标准差都是 $\sqrt{5 / 4} = \sqrt{1.25}$。$x$的偏差是 $-1.5, -0.5, 0.5, 1.5$，$y$的偏差是 $-0.5, -1.5, 1.5, 0.5$。每个偏差的乘积是 0.75，因此每个标准分数的乘积是 $\frac{0.75}{1.25} = 0.6$。均值是 $r = 0.6$。
:::

::: solution exr:crr-five
均值是$\bar{x} = \bar{y} = 6$。偏差是$-4, -2, 0, 2, 4$和$3, 1, 2, -2, -4$。乘积之和为$-12 - 2 + 0 - 4 - 16 = -34$，其平均数为$-6.8$。平方和分别为$\sigma_x^2 = \frac{40}{5} = 8$和$\sigma_y^2 = \frac{34}{5} = 6.8$。因此$r = \frac{-6.8}{\sqrt{8 \cdot 6.8}} = \frac{-6.8}{7.376} = -0.922$。

用第二个公式：$\sum x_i y_i = 18 + 28 + 48 + 32 + 20 = 146$，所以$\frac{1}{5} \sum x_i y_i - \bar{x}\bar{y} = 29.2 - 36 = -6.8$，再次得到$r = -0.922$。
:::

::: solution exr:crr-match
(a) 0. (b) 0.99. (c) $-0.9$. (d) 0.3.
:::

::: solution exr:crr-units
(a) 0.8，因为两个因子都是正的（@prop:crr-units）。(b) $-0.8$，因为臂展的因子是$-1$。(c) 0.8，由@prop:crr-swap。
:::

::: solution exr:crr-true
(a) 错：@ex:crr-parabola中的点满足$r = 0$，但$y$由$x$固定。(b) 错：由@prop:crr-units，$r$不变。(c) 对：强度是$|r|$接近1的程度，而$0.8 > 0.6$。(d) 错：由@thm:crr-line，这些点在一条上升的直线上，例如$y = 2x + 5$，而不在$y = x$上。
:::

::: solution exr:crr-two-points
满足$x_1 \ne x_2$的两个点在经过它们的直线上，斜率为$\frac{y_2 - y_1}{x_2 - x_1} \ne 0$。另外，$\sigma_x > 0$且$\sigma_y > 0$，因为每个列表中的值不全相同。由@thm:crr-line，当斜率为正时$r = 1$，即较大的$x$与较大的$y$对应；否则$r = -1$。
:::

::: solution exr:crr-differences
z分数为$\frac{1}{\sqrt{2}}(-2, -1, 0, 1, 2)$和$\frac{1}{\sqrt{2}}(-2, -1, 1, 0, 2)$。差值为$0, 0, \frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}, 0$。它们的平方和为$\frac{1}{2} + \frac{1}{2} = 1$，其平均数为$\frac{1}{5} = 0.2$。另外$2(1 - r) = 2(1 - 0.9) = 0.2$。
:::

::: solution exr:crr-spoil
现在 $\bar{x} = 3$ 和 $\bar{y} = \frac{10}{5} = 2$。偏差是 $-2, -1, 0, 1, 2$ 和 $-1, 0, 1, 2, -2$。乘积是 $2, 0, 0, 2, -4$，其和为 0。所以 $r = 0$。一个远离直线的点可使 $r$ 从 1 变为 0。
:::

::: solution exr:crr-deviations
由@prop:sig-add和@prop:sig-factor，
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} (x_i - \bar{x}) \, y_i - \bar{y} \sum_{i=1}^{n} (x_i - \bar{x}) . $$
偏差之和为0，正如@prop:zsc-mean-sd的证明中所示。所以最后一个和为0。由@prop:crr-formula，得$r = \frac{\frac{1}{n} \sum (x_i - \bar{x}) \, y_i}{\sigma_x \sigma_y}$。
:::

::: solution exr:crr-symmetric
把点配成对$(\bar{x} + d, y)$和$(\bar{x} - d, y)$。这一对点的偏差乘积为$d(y - \bar{y})$和$-d(y - \bar{y})$，其和为0。位于直线$x = \bar{x}$上的那个点，其乘积为0。所以所有乘积之和为0，由@prop:crr-formula得$r = 0$。@ex:crr-parabola中的抛物线具有这一性质。
:::

::: solution exr:crr-classes
偏差是$-2, 0, 2$和$-6, -1, 7$，乘积之和为$12 + 0 + 14 = 26$，平均值为$\frac{26}{3}$。另外$\sigma_x^2 = \frac{8}{3}$和$\sigma_y^2 = \frac{86}{3}$。因此$r = \frac{26 / 3}{\sqrt{8 \cdot 86} / 3} = \frac{26}{26.23} = 0.991$。这是生态相关。它并不表示学生之间的相关性，该相关性可能弱得多，如@ex:crr-schools所示。
:::

::: solution exr:crr-range
在六天里，$\bar{x} = 31.67$，$\sigma_x = 1.97$，$\bar{y} = 162$，$\sigma_y = 17.18$和$r = 0.905$。温度的变化范围较小，因此云层沿直线方向较短。数据点围绕直线的散布保持大致不变，所以云看起来更圆，且$r$更小。
:::

::: solution exr:crr-confound
(a) 城镇规模：大城镇有更多教堂，也有更多犯罪。(b) 年龄：年龄较大的孩子手更大，拼写也更好。(c) 下雨：下雨天人们会买伞，而且路面湿滑危险。
:::

::: hint exr:crr-mean-point
新加入的一对数据，两个偏差都是 0，因此偏差乘积之和不变，平均数也不变。平方和也不变，所以$\sigma_x^2$变为$\frac{n}{n + 1} \sigma_x^2$，$\sigma_y^2$也是如此。将其代入@prop:crr-formula。对研究数据，新的$r$是$\frac{45 / 6}{(5/6) \cdot 10} = 0.9$。
:::

::: hint exr:crr-sum-list
$s_i$的平均值是$\bar{x} + \bar{y}$，并且$s_i - \bar{s} = (x_i - \bar{x}) + (y_i - \bar{y})$。证明$(x_i - \bar{x})(s_i - \bar{s})$的平均值是$\sigma^2 (1 + r)$，并且$\sigma_s^2 = 2\sigma^2 (1 + r)$。然后使用@prop:crr-formula。
:::

::: hint exr:crr-cauchy
平均数为 0 时，标准差分别是$\sigma_a = \sqrt{\frac{1}{n} \sum a_i^2}$和$\sigma_b = \sqrt{\frac{1}{n} \sum b_i^2}$。证明$r = \frac{\sum a_i b_i}{\sqrt{\sum a_i^2 \sum b_i^2}}$，并把不等式$|r| \le 1$两边平方。
:::

::: hint exr:crr-zero-cases
取$x = -2, -1, 0, 1, 2$和$y = x^3 - cx$。在$\bar{x} = 0$的条件下，$r = 0$的条件是$\sum x_i y_i = 0$。求$c$。一个答案是$c = 3.4$，对应的点是$(-2, -1.2)$、$(-1, 2.4)$、$(0, 0)$、$(1, -2.4)$、$(2, 1.2)$。
:::

::: hint exr:crr-robinson
在一个州或一个行政区内部，除了颜色之外，还有很多其他因素会影响一个人是否能阅读。在大量人群的平均值中，这些其他因素会相互抵消，平均值主要保留了地区之间的差异。想想1930年各地区之间还存在哪些不同，比如学校情况。较大群体的平均值会减少个体差异，因此它们更接近一条直线。
:::

::: hint exr:crr-quartet
使用相同的五个$x$值于两个列表中。则$x$的平均值和标准差一致。由@prop:crr-formula可知，还需匹配$\sum y_i$、$\sum y_i^2$和$\sum x_i y_i$：三个方程用于五个未知数。固定第二个列表中的两个值，求解其余数值。
:::
