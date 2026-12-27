---
title: 角与台阶
---

十二个基本函数中有两个在不同的区间上遵循不同的规则：绝对值函数和向下取整函数。它们的图像分别有拐角和跳跃，而且在模型中很有用。

## 绝对值

S17的绝对值分为两部分：
$$ |x| = \begin{cases} x & \text{if } x \ge 0, \\ -x & \text{if } x < 0. \end{cases} $$
它是数轴上从$x$到 0 的距离。在@fig:twf-abs-floor的一侧，它的图像由两条射线组成：位于$y$轴一侧的是射线$y = -x$，另一侧的是射线$y = x$。这两条射线在原点相接，形成一个角。该函数对所有实数都有定义，值域是$y \ge 0$，唯一的零点是$x = 0$。它在$x \le 0$上递减，在$x \ge 0$上递增。

::: figure fig:twf-abs-floor {fig=s24-twf-abs-floor width=0.95}
左边是函数$y = |x|$的图像，其顶点在原点。右边是函数$y = \lfloor x \rfloor$的图像。每一步包含左端点（实心点），不包含右端点（空心点）。
:::

::: proposition prop:twf-abs-root (用根号表示绝对值)
对每个实数$x$，$|x| = \sqrt{x^2}$和$|-x| = |x|$。所以绝对值函数是偶函数。
:::

::: proof
数$\sqrt{x^2}$就是$y \ge 0$，其中$y^2 = x^2$。数$|x|$$\ge 0$，并且$|x|^2 = x^2$，因为$|x|$是$x$或$-x$。所以$|x| = \sqrt{x^2}$。于是$|-x| = \sqrt{(-x)^2} = \sqrt{x^2} = |x|$。
:::

抛物线$y = x^2$在顶点处是圆滑的，而函数$|x|$的图像有一个尖角。第九章用斜率来度量图像的陡峭程度。在$|x|$的尖角处，斜率从$-1$跳到 1，图像在尖角点处没有斜率。

## 向下取整函数

一个实数$x$的下取整是小于或等于$x$的最大整数。它记作$\lfloor x \rfloor$。例如，$\lfloor 2.7 \rfloor = 2$，$\lfloor 2 \rfloor = 2$和$\lfloor -2.3 \rfloor = -3$。在数轴上，$\lfloor x \rfloor$是$x$左边最近的整数，或者当$x$为整数时就是$x$本身。

在@fig:twf-abs-floor的一侧，$\lfloor x \rfloor$的图像是一个阶梯。在区间$n \le x < n + 1$上，函数的值恒为$n$。在每个整数处，函数值向上跳 1。每个阶梯左端的实心点表示$\lfloor n \rfloor = n$，右端的空心点表示这个阶梯不包含点$(n + 1, n)$。

::: proposition prop:twf-floor (在$x - 1$与$x$之间)
对每一个实数 $x$，
$$ x - 1 < \lfloor x \rfloor \le x. $$
:::

::: proof
设$n = \lfloor x \rfloor$。根据定义，$n \le x$。数$n + 1$是大于$n$的整数，所以不满足$\le x$，因为$n$是满足该条件的最大整数。所以$n + 1 > x$，即$n > x - 1$。
:::

所以阶梯位于直线$y = x - 1$和$y = x$之间。向下取整函数对每个实数都有定义。它的值域是所有整数的集合。它的零点是满足$0 \le x < 1$的$x$：这是一个完整的区间。它从不递减：如果$a < b$，那么$\lfloor a \rfloor \le \lfloor b \rfloor$。但它不是严格递增的，因为它在每一级台阶上都是常数。

::: pitfall pit:twf-floor-negative (负数的向下取整)
向下取整不是“直接去掉小数部分的数”。对于$2.7$，两者相同：都得到 2。对于$-2.3$，直接去掉小数部分得到$-2$，但$-2 > -2.3$，所以$-2$不在$-2.3$的左侧。向下取整的结果是$\lfloor -2.3 \rfloor = -3$。同样地，$\lfloor -0.5 \rfloor = -1$，而$\lfloor 0.5 \rfloor = 0$。所以向下取整函数既不是偶函数，也不是奇函数。
:::

## 取整

要把一个数舍入到最接近的整数，就取离它最近的整数；如果这个数正好在两个整数中间，就向上舍入。用向下取整函数，这可以写成一个公式：
$$ r(x) = \left\lfloor x + \tfrac{1}{2} \right\rfloor. $$

::: example ex:twf-round (用向下取整函数取整)
$r(1.3) = \lfloor 1.8 \rfloor = 1$、$r(1.7) = \lfloor 2.2 \rfloor = 2$和$r(2.5) = \lfloor 3 \rfloor = 3$。由@prop:twf-floor，有$x + \frac{1}{2} - 1 < r(x) \le x + \frac{1}{2}$，所以$|r(x) - x| \le \frac{1}{2}$：取整最多把一个数移动半个单位。@fig:twf-round给出了$r$的图像。它是把向下取整的阶梯向左平移$\frac{1}{2}$得到的。
:::

::: figure fig:twf-round {fig=s24-twf-round width=0.55}
$r(x) = \lfloor x + \frac{1}{2} \rfloor$的图像，四舍五入到最接近的整数。每一步从$n - \frac{1}{2}$到$n + \frac{1}{2}$，并始终位于虚线$y = x$附近$\frac{1}{2}$范围内。
:::

## 按重量计的价格

很多价格是分档上涨的。邮局可能按信件每 20 克计费，不足 20 克也按一整段 20 克计算。停车场可能按每开始的一个小时收费。

::: example ex:twf-postage (按重量计的信件)
信件每 20 克（不足 20 克按一整段 20 克计）收费 1.20 欧元。一封 45 克的信有三段：0 到 20 克、20 到 40 克、40 到 60 克。所以费用是$3 \times 1.20 = 3.60$欧元。如果重量$w$（单位为克）不是 20 的倍数，已开始的段数是$\left\lfloor \frac{w}{20} \right\rfloor + 1$，价格是
$$ P(w) = 1.20 \left( \left\lfloor \tfrac{w}{20} \right\rfloor + 1 \right). $$
当$w = 45$时，这得到$1.20 \times (2 + 1) = 3.60$。一封恰好 40 克的信只有两段，但这个公式给出三段：20 的倍数是特殊情况，需要单独的规则。@exr:twf-ceiling给出了适用于所有重量的统一公式。
:::

::: check chk:twf-corners-steps
1. 计算 $\lfloor 3.99 \rfloor$、$\lfloor -3.99 \rfloor$、$\lfloor \pi \rfloor$ 和 $\lfloor -\pi \rfloor$。
2. 解$\lfloor x \rfloor = -2$，并在数轴上画出解集。
3. 解 $|x - 1| = 3$。
4. 在@ex:twf-postage中，59克的信件费用是多少？61克的信件费用是多少？
:::
