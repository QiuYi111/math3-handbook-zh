---
title: 答案与解法
---

## 自我检测

::: answer chk:lsl-residuals
预测值为 1、2、3、4，所以残差是$0, 1, -1, 2$，残差平方和为$0 + 1 + 1 + 4 = 6$。最佳水平线是$y = \bar{y} = 3$。它的残差是$-2, 0, -1, 3$，平方和为$4 + 0 + 1 + 9 = 14$。
:::

::: answer chk:lsl-line
斜率是 $b = 0.5 \cdot \frac{10}{8} = 0.625$千克每厘米，且 $a = 65 - 0.625 \cdot 170 = -41.25$。这条线是 $\hat{y} = -41.25 + 0.625x$。当身高为180厘米时，预测体重为 $-41.25 + 112.5 = 71.25$千克。
:::

::: answer chk:lsl-regression
(a) z分数为 2，所以预测的z分数为$0.5 \cdot 2 = 1$，即 70 分。(b) z分数为$-1.5$，预测的z分数为$-0.75$，即 52.5 分。(c) 根据@prop:crr-swap和第二条直线，预测的第一次得分为 70，而不是 80。
:::

::: answer chk:lsl-fit
(a) $r^2 = 0.64$，因此为64%。(b) $\sigma_e = 15\sqrt{1 - 0.64} = 15 \cdot 0.6 = 9$。(c) 直线中的残差平方和随$x$增大而增大。对于较大的$x$，预测结果不如单一数值$\sigma_e$所示那样可靠。
:::

::: answer chk:lsl-predict
(a) $-67.2 + 7.25 \cdot 26 = 121.3$，约为121杯。(b) 不是：15度在数据的22到35的范围之外，所以这是外推。(c) 这条线是用饮酒杯数预测温度的线，而不是把饮酒杯数作为$x$解出来的线。
:::

## 练习题

::: solution exr:lsl-from-summary
$b = -0.6 \cdot \frac{6}{4} = -0.9$和$a = 50 - (-0.9) \cdot 20 = 68$。这条线是$\hat{y} = 68 - 0.9x$，对于$x = 25$它预测$68 - 22.5 = 45.5$。
:::

::: solution exr:lsl-residuals-small
预测值为 2.5、4、5.5、7。残差是 $0.5, 1, -1.5, 1$，残差平方和是 $0.25 + 1 + 2.25 + 1 = 4.5$。
:::

::: solution exr:lsl-z
(a) $0.7 \cdot (-1.5) = -1.05$。(b) $0.7 \cdot 2 = 1.4$。(c) 0：$x$取均值时，预测值为$y$的均值。
:::

::: solution exr:lsl-share
(a) $r^2 = 0.09$和$\sqrt{0.91} = 0.95$。(b) $r^2 = 0.81$和$\sqrt{0.19} = 0.44$。(c) $r^2 = 0.49$和$\sqrt{0.51} = 0.71$。$r$的符号不起作用。
:::

::: solution exr:lsl-extrapolate
(b) 和 (d) 是外推：它们位于 0 到 12 个月范围之外。(a) 和 (c) 位于该范围内。
:::

::: solution exr:lsl-pattern
(a) 直线是合适的形式。(b) 关系是弯曲的，所以曲线比直线拟合得更好。(c) 直线周围的离散程度随$x$增大而增大，所以对于较大的$x$，预测不太可靠。
:::

::: solution exr:lsl-four-points
均值是$\bar{x} = 2.5$和$\bar{y} = 5$。偏差是$-1.5, -0.5, 0.5, 1.5$和$-2, 0, -1, 3$。乘积之和为$3 + 0 - 0.5 + 4.5 = 7$，$x$偏差的平方和为5。所以$b = \frac{7}{5} = 1.4$和$a = 5 - 1.4 \cdot 2.5 = 1.5$。直线是$y = 1.5 + 1.4x$。它的残差是$0.1, 0.7, -1.7, 0.9$，平方和为$0.01 + 0.49 + 2.89 + 0.81 = 4.2 < 4.5$。
:::

::: solution exr:lsl-five
解@exr:crr-five，得$\sum (x_i - \bar{x})(y_i - \bar{y}) = -34$和$\sum (x_i - \bar{x})^2 = 40$。所以$b = -0.85$和$a = 6 + 0.85 \cdot 6 = 11.1$。直线为$y = 11.1 - 0.85x$。残差为$-0.4, -0.7, 2, -0.3, -0.6$。它们的和为0，残差平方和为$0.16 + 0.49 + 4 + 0.09 + 0.36 = 5.1$。另外，$r^2 = 0.922^2 = 0.85$，且$n\sigma_y^2 (1 - r^2) = 34 \cdot 0.15 = 5.1$。和$\sum (x_i - \bar{x}) e_i = 1.6 + 1.4 + 0 - 0.6 - 2.4 = 0$。
:::

::: solution exr:lsl-check-data
这里$\sigma_x = \sqrt{5}$和$\sigma_y = \frac{\sqrt{5}}{2}$，所以$b = -0.8 \cdot \frac{1}{2} = -0.4$和$a = 2.5 + 0.4 \cdot 4 = 4.1$。这条线是$y = 4.1 - 0.4x$。
:::

::: solution exr:lsl-fahrenheit
由$t = 1.8x + 32$得$x = \frac{t - 32}{1.8}$。因此$y = a + \frac{b}{1.8}(t - 32) = \left(a - \frac{32b}{1.8}\right) + \frac{b}{1.8} t$。斜率是每华氏度$\frac{7.2455}{1.8} = 4.03$杯，截距是$-67.16 - 128.81 = -195.97$。
:::

::: solution exr:lsl-study-back
斜率是$r \frac{\sigma_x}{\sigma_y} = 0.9 \cdot \frac{\sqrt{2}}{5\sqrt{2}} = 0.18$。直线是$\hat{x} = 3 + 0.18(y - 60)$。对于70分，它预测$3 + 1.8 = 4.8$小时。解$70 = 46.5 + 4.5x$得$x = 5.22$，离均值3更远。
:::

::: solution exr:lsl-slope-sums
由@thm:lsl-line和@prop:crr-formula，得$b = r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n}\sum x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} \cdot \frac{\sigma_y}{\sigma_x}$，这就是该公式。对于四个点，$\sum x_i y_i = 3 + 10 + 12 + 32 = 57$，所以$b = \frac{14.25 - 12.5}{1.25} = 1.4$。
:::

::: solution exr:lsl-add-trend
由@exr:lsl-slope-sums可知，新斜率是$\frac{\frac{1}{n} \sum x_i (y_i + k x_i) - \bar{x}(\bar{y} + k\bar{x})}{\sigma_x^2}$。分子是$\left(\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}\right) + k\left(\frac{1}{n}\sum x_i^2 - \bar{x}^2\right)$。第二个括号是$\sigma_x^2$，由@prop:crr-formula结合$y = x$和@prop:crr-swap，或直接得出。因此，新斜率是$b + k$。
:::

::: solution exr:lsl-product
$b_1 = r \frac{\sigma_y}{\sigma_x}$ 和 $b_2 = r \frac{\sigma_x}{\sigma_y}$，所以 $b_1 b_2 = r^2$。
:::

::: solution exr:lsl-tests-80
用直线：$23.3 + 0.614 \cdot 80 = 72.4$。用z分数：$z_x = \frac{80 - 59.7}{9.76} = 2.08$，所以预测的z分数是$0.605 \cdot 2.08 = 1.26$，分数是$59.95 + 1.26 \cdot 9.91 = 72.4$。
:::

::: hint exr:lsl-median
分为区间$c \le 1$、$1 \le c \le 2$、$2 \le c \le 10$和$c \ge 10$。在每个区间上，$T$是$c$的线性函数：例如，在$1 \le c \le 2$上$T(c) = 11 - c$，在$2 \le c \le 10$上$T(c) = c + 7$。所以$T$降到2之后又上升。$T(2) = 9$，而均值$\frac{13}{3}$给出$T = \frac{34}{3} = 11.3$。
:::

::: hint exr:lsl-origin
和是$\sum (y_i - b x_i)^2 = b^2 \sum x_i^2 - 2b \sum x_i y_i + \sum y_i^2$，是关于$b$的二次式，首项系数为正。配方，或使用@thm:mm-quadratic-extreme。对于五名学生，$b = \frac{945}{55} = 17.2$。
:::

::: hint exr:lsl-orthogonal
写$\hat{y}_i = \bar{y} + b(x_i - \bar{x})$。于是$\sum \hat{y}_i e_i = \bar{y} \sum e_i + b \sum (x_i - \bar{x}) e_i$。由@thm:lsl-residuals，两个和都是0。
:::

::: hint exr:lsl-mean-point
由@thm:lsl-line的证明，$Q(b) - Q(b^*) = n\sigma_x^2 (b - b^*)^2$。在@fig:lsl-slope中，$n\sigma_x^2 = 10$且$b^* = 4.5$，所以斜率为2的直线的残差平方和是$47.5 + 10 \cdot 6.25 = 110$。
:::

::: hint exr:lsl-galton
斜率是$r$乘以儿童的标准差再除以父母均值的标准差：$\frac{2}{3} = r \cdot \frac{\sigma}{\sigma / \sqrt{2}} = r\sqrt{2}$。所以$r = \frac{2}{3\sqrt{2}} = 0.47$。对于离散程度，使用@prop:lsl-split：预测值的方差为$r^2 \sigma^2$，残差的方差为$(1 - r^2)\sigma^2$。
:::
