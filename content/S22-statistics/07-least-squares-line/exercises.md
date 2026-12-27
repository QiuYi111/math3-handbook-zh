---
title: 练习
---

::: exercise exr:lsl-from-summary {level=1}
有些数据对具有$\bar{x} = 20$、$\sigma_x = 4$、$\bar{y} = 50$、$\sigma_y = 6$和$r = -0.6$。求最小二乘直线，并预测$x = 25$时的$y$。
:::

::: exercise exr:lsl-residuals-small {level=1}
对于四个点 $(1, 3)$、$(2, 5)$、$(3, 4)$、$(4, 8)$ 和直线 $y = 1 + 1.5x$，求预测值、残差以及残差平方和。
:::

::: exercise exr:lsl-z {level=1}
两个变量有$r = 0.7$。预测 z 分数为$x$等于 (a) $-1.5$、(b) 2、(c) 0 的点的$y$的 z 分数。
:::

::: exercise exr:lsl-share {level=1}
对于每个相关系数，求最小二乘直线解释的$y$的方差比例，以及残差标准差占$\sigma_y$的比例：(a) $r = 0.3$，(b) $r = -0.9$，(c) $r = 0.7$。
:::

::: exercise exr:lsl-extrapolate {level=1}
用从出生到12个月的婴儿体重拟合了一条直线。哪些预测是外推？(a) 6个月时的体重。(b) 3岁时的体重。(c) 2周时的体重。(d) 20岁时的体重。
:::

::: exercise exr:lsl-pattern {level=1}
说明每个残差图对这条直线说明了什么。(a) 围绕0的一条没有规律的带。(b) U形：两端残差为正，中间为负。(c) 从左到右越来越宽的带。
:::

::: exercise exr:lsl-four-points {level=2}
求四个点@exr:lsl-residuals-small的最小二乘直线及其残差平方和。验证该值小于直线$y = 1 + 1.5x$的平方和。
:::

::: exercise exr:lsl-five {level=2}
对于五组数据$(2, 9)$、$(4, 7)$、$(6, 8)$、$(8, 4)$、$(10, 2)$的@exr:crr-five，求出最小二乘直线、残差、残差平方和以及$r^2$。检验@thm:lsl-residuals的三个部分。
:::

::: exercise exr:lsl-check-data {level=2}
求四个点$(1, 4)$、$(3, 2)$、$(5, 3)$、$(7, 1)$的最小二乘直线，其中@chk:crr-coefficient，且$r = -0.8$。
:::

::: exercise exr:lsl-fahrenheit {level=2}
冷饮直线是关于$y = a + bx$的，气温以摄氏度为单位（见$x$）。写出以华氏度为温度$t$的直线，其中$t = 1.8x + 32$。求其关于$a = -67.16$和$b = 7.2455$的斜率与截距。
:::

::: exercise exr:lsl-study-back {level=2}
对于@ex:crr-study中的五名学生，求出根据分数预测学习时长的最小二乘直线。预测一名得分为70分的学生的学习时长，并与通过求解$y = 46.5 + 4.5x$得到的$x$的值进行比较。
:::

::: exercise exr:lsl-slope-sums {level=2}
证明最小二乘直线的斜率为$b = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$。将其应用于@exr:lsl-residuals-small中的四个点。
:::

::: exercise exr:lsl-add-trend {level=2}
设点对$(x_i, y_i)$的最小二乘直线的斜率为$b$。证明点对$(x_i, y_i + k x_i)$的最小二乘直线的斜率为$b + k$。
:::

::: exercise exr:lsl-product {level=2}
设$b_1$为预测$y$由$x$所作直线的斜率，$b_2$为预测$x$由$y$所作直线的斜率，形式为$\hat{x} = \bar{x} + b_2 (y - \bar{y})$。证明$b_1 b_2 = r^2$。
:::

::: exercise exr:lsl-tests-80 {level=2}
在@ex:lsl-tests中，第二次测验的直线是$\hat{y} = 23.3 + 0.614x$，包含$\bar{x} = 59.7$、$\sigma_x = 9.76$、$\bar{y} = 59.95$、$\sigma_y = 9.91$和$r = 0.605$。预测一名第一次测验得80分的学生的第二次得分，有两种方法：使用这条直线，以及使用标准分数。
:::

::: exercise exr:lsl-median {level=3}
对于数列 1, 2, 10，有 $T(c) = |1 - c| + |2 - c| + |10 - c|$。证明 $T$在 $c = 2$（中位数）处最小，并将 $T(2)$与 $T$（平均数）进行比较。
:::

::: exercise exr:lsl-origin {level=3}
有些直线必须通过原点，例如在固定单价每千克的情况下，质量与价格之间的连线。证明在直线$y = bx$中，当并非所有$x_i$都为零时，残差平方和最小的是$b = \frac{\sum x_i y_i}{\sum x_i^2}$。
:::

::: exercise exr:lsl-orthogonal {level=3}
证明最小二乘直线的预测值与残差满足$\sum_{i=1}^{n} \hat{y}_i e_i = 0$。
:::

::: exercise exr:lsl-mean-point {level=3}
一条直线经过均值点，其斜率$b$不同于最小二乘法的斜率$b^*$。它的残差平方和比最小二乘直线大多少？使用证明@thm:lsl-line中$Q(b)$的公式，并在@fig:lsl-slope中的斜率为2的直线中验证之。
:::

::: exercise exr:lsl-galton {level=4 source=galton1886}
高尔顿发现，成年子女身高偏离平均值的程度，大约是父母平均身高偏离程度的三分之二@galton1886。假设父母平均身高的标准差为$\frac{\sigma}{\sqrt{2}}$，其中$\sigma$是子女身高的标准差（本题的假设）。求$r$。然后解释为何回归效应不会使子女的身高分布比父母更分散。
:::

## 谈谈它

1. 向朋友解释，为什么最佳直线使用残差的平方而不是残差本身。举出两条残差和均为0的直线。
2. 学校为考试成绩最低的学生提供额外辅导。在下一次考试中，这些学生平均成绩更好。这能否证明辅导有效？你应该与什么作比较？
3. 一项研究发现，睡眠时间与学生成绩之间的相关系数为$r = 0.4$。一家报纸称“睡眠解释了40%的成绩”。请改正这句话。
4. 项目。取实际的配对数据，例如本班同学的臂展与身高，或来自免费 OpenIntro 书籍的数据集[@diez2019]。求出最小二乘直线、$r^2$以及残差的标准差。绘制残差图，并说明直线是否是合适的形式。
