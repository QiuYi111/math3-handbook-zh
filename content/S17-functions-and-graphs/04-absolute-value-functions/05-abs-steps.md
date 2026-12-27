---
title: 阶梯函数与取整函数
---

@ex:dom-fare中的出租车起步价10元，每行驶1千米（不足1千米按1千米计）收费2元。行驶3.2千米按4千米计费。规则“向上取整到下一个整数”是一个有无数段的分段函数。本节我们给它起名并给出公式，同时介绍与它相对的规则“向下取整”。

## 一个数的取整

::: definition def:abs-floor (取整（函数）)
实数$x$的取整，是不大于$x$的最大整数。记作$\lfloor x \rfloor$。
:::

函数$x \mapsto \lfloor x \rfloor$，定义域为$\mathbb{R}$，称为**取整函数**。例如，$\lfloor 3.7 \rfloor = 3$、$\lfloor 5 \rfloor = 5$、$\lfloor \pi \rfloor = 3$和$\lfloor -3.7 \rfloor = -4$。最后一个值需要特别注意。不大于$-3.7$的整数是$-4$、$-5$、$-6$等，其中最大的是$-4$。取整是向下、向数轴的左侧取，而不是向 0 取。

每个实数都有取整值：存在不大于$x$的整数，其中有一个最大的。我们在此不加证明地使用这一事实。N1 第一章从实数的公理出发证明了它。

::: proposition prop:abs-floor-char (用不等式求下取整函数)
设$x$为一个实数，$n$为一个整数。

1. $\lfloor x \rfloor = n$当且仅当$n \le x < n + 1$。
2. $x - 1 < \lfloor x \rfloor \le x$.
3. 对每个整数 $k$，$k \le x$ 当且仅当 $k \le \lfloor x \rfloor$。
:::

::: proof
1. 设$\lfloor x \rfloor = n$。由定义可知$n \le x$。整数$n + 1$大于$n$，所以它不大于$x$，且$x < n + 1$。反之，设$n \le x < n + 1$。则$n$是不大于$x$的整数。任何满足$m \le x$的整数$m$都有$m < n + 1$，所以$m \le n$，因为$n$与$n + 1$之间没有整数。因此$n$是最大的，且$\lfloor x \rfloor = n$。
2. 第一部分取$n = \lfloor x \rfloor$得$\lfloor x \rfloor \le x < \lfloor x \rfloor + 1$。右边的不等式给出$x - 1 < \lfloor x \rfloor$。
3. 若$k \le x$，则$k$是不大于$x$的整数之一，所以$k \le \lfloor x \rfloor$。若$k \le \lfloor x \rfloor$，则由第2部分得$k \le x$。
:::

第一部分把含有取整函数的方程转化为不含取整函数的不等式，第三部分用来数整数。

::: example ex:abs-floor-solve (含有取整函数的方程)
解$\lfloor 2x - 1 \rfloor = 3$。

由@prop:abs-floor-char，方程成立当且仅当$3 \le 2x - 1 < 4$，即$4 \le 2x < 5$，或$2 \le x < 2.5$。因此解集是区间$[2, 2.5)$。验证：代入$x = 2.4$得$\lfloor 3.8 \rfloor = 3$，代入$x = 2.5$得$\lfloor 4 \rfloor = 4$。
:::

::: example ex:abs-floor-count (数倍数)
$1, 2, \dots, 100$中有多少个 7 的倍数？

这些倍数是$7k$，其中整数$k \ge 1$且$7k \le 100$，即$k \le \frac{100}{7}$。由@prop:abs-floor-char的第3部分，这意味着$k \le \left\lfloor \frac{100}{7} \right\rfloor = 14$，因为$\frac{100}{7} = 14.28\dots$。所以$k = 1, 2, \dots, 14$，共有14个倍数。一般地，$1, 2, \dots, N$中恰有$\left\lfloor \frac Nd \right\rfloor$个$d$的倍数。
:::

## 整数可以移出取整函数

::: proposition prop:abs-floor-shift (加一个整数)
对每一个实数$x$和每一个整数$m$，都有$\lfloor x + m \rfloor = \lfloor x \rfloor + m$。
:::

::: proof
设 $n = \lfloor x \rfloor$。由 @prop:abs-floor-char得 $n \le x < n + 1$。加上 $m$得 $n + m \le x + m < (n + m) + 1$。数 $n + m$是整数，因此 @prop:abs-floor-char得 $\lfloor x + m \rfloor = n + m$。
:::

::: pitfall pit:abs-floor-sum (和的地板)
只有整数能移到地板符号外。一般地，$\lfloor x + y \rfloor \ne \lfloor x \rfloor + \lfloor y \rfloor$：对于$x = y = 0.5$，左边是$\lfloor 1 \rfloor = 1$，右边是$0 + 0 = 0$。同样地，$\lfloor -x \rfloor \ne -\lfloor x \rfloor$一般不成立：$\lfloor -3.7 \rfloor = -4$，但$-\lfloor 3.7 \rfloor = -3$。
:::

## 阶梯函数

取整函数（向下取整）的图像像阶梯一样，如@fig:abs-floor所示。在每个区间$[n, n + 1)$上，其值为常数$n$。在每个整数点处，图像向上跳1。每个台阶的左端有一个实心点，右端有一个空心点。

::: figure fig:abs-floor {fig=s17-abs-floor width=0.7}
$y = \lfloor x \rfloor$在$-3 \le x < 3$上的图像。每一步包含其左端点（实心点），不包含其右端点（空心点）。
:::

::: definition def:abs-step (阶梯函数)
当一个函数的定义域被划分为互不重叠的区间，且函数在每个区间上为常数时，这个函数叫做阶梯函数。
:::

**阶梯函数**的图像由水平线段组成。地板函数就是其中之一，上一节的电话套餐在$0 \le m \le 100$上的图像也是如此。出租车计费需要“向上取整”。$x$的天花板$\lceil x \rceil$是大于或等于$x$的最小整数。所以$\lceil 3.2 \rceil = 4$，$\lceil 3 \rceil = 3$，$\lceil -3.2 \rceil = -3$。在@exr:abs-ceiling中你证明$\lceil x \rceil = -\lfloor -x \rfloor$。

::: example ex:abs-fare-formula (用一个公式表示出租车费)
行驶$d$公里的费用，在$d > 0$时，是$F(d) = 10 + 2\lceil d \rceil$。对于$d = 3$，这给出$10 + 6 = 16$；对于$d = 3.2$，这给出$10 + 8 = 18$，如@ex:dom-fare所示。在每个区间如$3 < d \le 4$上，收费是不变的，所以$F$是一个阶梯函数。其图像是@fig:abs-opening的(b)图。这里实心点位于阶梯的右端。
:::

## 小数部分

差$x - \lfloor x \rfloor$是$x$的小数部分。根据@prop:abs-floor-char的第2部分，它位于$[0, 1)$中。对于$x = 3.7$，它是0.7；对于$x = -3.7$，它是$-3.7 - (-4) = 0.3$。由@prop:abs-floor-shift可知，$(x + 1) - \lfloor x + 1 \rfloor = x - \lfloor x \rfloor$。因此，小数部分每经过1就重复一次，其图像是一排等高的齿，如@fig:abs-frac所示。

::: figure fig:abs-frac {fig=s17-abs-frac width=0.7}
小数部分$y = x - \lfloor x \rfloor$在$-2 \le x < 3$上的图像。每个齿从左端高度为0的实心点上升到右端高度为1的空心点。
:::

地板符号也可以用来四舍五入到最近的整数。$\left\lfloor x + \frac12 \right\rfloor$是最接近$x$的整数，其中半数向上取整。对于$x = 2.3$，它是$\lfloor 2.8 \rfloor = 2$；对于$x = 2.6$，它是$\lfloor 3.1 \rfloor = 3$。

::: check chk:abs-steps
1. 求$\lfloor 7.99 \rfloor$、$\lfloor -0.2 \rfloor$、$\lfloor -6 \rfloor$、$\lceil 7.01 \rceil$和$\lceil -0.2 \rceil$。
2. 求$\lfloor x \rfloor = -2$和$\lfloor 3x \rfloor = 4$。
3. 在$1, 2, \dots, 250$中，有多少个6的倍数？
4. 求5.25、$-5.25$和$\frac{17}{3}$的小数部分。
:::
