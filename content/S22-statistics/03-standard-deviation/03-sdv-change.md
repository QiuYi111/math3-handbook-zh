---
title: 改变单位
---

数据常常改变单位。分数会加分，分钟会变成小时，测验成绩会被缩放。第二章说明了平均数会怎样变化（@prop:dst-linear）。标准差的规则更简单。

## 相加与相乘

::: proposition prop:sdv-linear (a + bx 的标准差)
设列表$x_1, \ldots, x_n$的标准差为$\sigma_x$，并且对数字$a$和$b$有$y_i = a + b x_i$。那么列表$y_1, \ldots, y_n$的标准差为$\sigma_y = |b| \, \sigma_x$。
:::

::: proof
由@prop:dst-linear，$\bar{y} = a + b\bar{x}$。因此每个偏差是$y_i - \bar{y} = (a + b x_i) - (a + b \bar{x}) = b(x_i - \bar{x})$。然后
$$ \sigma_y^2 = \frac{1}{n} \sum_{i=1}^{n} b^2 (x_i - \bar{x})^2 = b^2 \sigma_x^2 , $$
由@prop:sig-factor。取平方根：$\sigma_y = \sqrt{b^2} \, \sigma_x = |b| \, \sigma_x$。
:::

两个特殊情况最为常用。将同一个数$a$加到每个数值上，会使数据列表整体平移，但不会改变其离散程度，因此标准差保持不变。将每个数值乘以$b$，会使标准差乘以$|b|$。@fig:sdv-units展示了这两种情况。

::: figure fig:sdv-units {fig=s22-sdv-units width=1}
列表 $x$ = 1, 2, 4, 7, 11，列表 $x + 5$ 和 列表 $2x$。每条条带从均值下方一个标准差延伸到均值上方一个标准差。加上5会移动条带，而加倍会使它的长度变为原来的两倍。
:::

::: example ex:sdv-hours (从分钟换算成小时)
等待时间的标准差是13.87分钟。将每项等待时间以小时表示时，它是其分钟值的$\frac{1}{60}$，因此标准差为$\frac{13.87}{60} \approx 0.231$小时。如果每个等待时间减少10分钟，标准差仍保持13.87分钟。
:::

::: pitfall pit:sdv-negative (标准差永不为负。)
对于$y = 100 - x$，规则给出$\sigma_y = |-1| \, \sigma_x = \sigma_x$，而不是$-\sigma_x$。列表翻转了，但它的离散程度不变。
:::

## 平均值使均方和最小

在第二章中，中位数使距离之和最小（@prop:dst-median-min）。均值对平方也有同样的作用。下一个恒等式精确说明了当以不同于均值的数$c$来测量时，均方如何增长。

::: proposition prop:sdv-min (相对 c 的均方偏差)
对于每一份列表和每个数字 $c$，
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - c)^2 = \sigma^2 + (\bar{x} - c)^2 . $$
左边的值恰好在$c = \bar{x}$时最小，其最小值为$\sigma^2$。
:::

::: proof
写成$x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$并平方：
$$ (x_i - c)^2 = (x_i - \bar{x})^2 + 2(\bar{x} - c)(x_i - \bar{x}) + (\bar{x} - c)^2 . $$
对$i$求平均。前几项得到$\sigma^2$。中间各项得到$2(\bar{x} - c) \cdot \frac{1}{n} \sum (x_i - \bar{x}) = 0$，依据@prop:dst-deviations。最后一项对每个$i$都相同，其平均值为$(\bar{x} - c)^2$。平方$(\bar{x} - c)^2$在$c = \bar{x}$时恰好为0，其他情况为正。
:::

@fig:sdv-parabola显示的是列表 1, 2, 4, 7, 11 的抛物线。把它与第二章的@fig:dst-absdev比较：距离之和有尖角，在中位数处最小；均方和是光滑的，在平均值处最小。这两个中心回答的是两个不同的问题。

::: figure fig:sdv-parabola {fig=s22-sdv-parabola width=0.85}
均方偏差$Q(c)$随$c$变化，曲线对应列表 1, 2, 4, 7, 11。它是抛物线$13.2 + (5 - c)^2$，在平均值 5 处最小。
:::

::: check chk:sdv-change
1. 分数平均数为61，标准差为8。每个学生加5分。求新的平均数和标准差。
2. 长度数据的标准差是4.2厘米。换算成毫米后，标准差是多少？
3. 列表 2, 4, 9 的方差是$\frac{26}{3}$。用@prop:sdv-min求$\frac13 \sum (x_i - 4)^2$，并直接验证。
:::
