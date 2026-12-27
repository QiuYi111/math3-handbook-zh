---
title: 练习
---

::: exercise exr:abs-evaluate {level=1}
计算。

(a) $|-7|$ (b) $|3 - 8|$ (c) $|-2| \cdot |5|$ (d) $|2 - \pi|$ (e) $|-3| - |-5|$ (f) $|(-3) - (-5)|$
:::

::: exercise exr:abs-without-bars {level=1}
分两种情况，去掉横线写出每个表达式：$|x + 3|$和$|5 - 2x|$。
:::

::: exercise exr:abs-sentences {level=1}
用绝对值写出每个句子。

(a) 数$x$与 7 的距离是 4 个单位。(b) 数$x$与$-3$的距离小于 1 个单位。(c) 数$x$与 0.5 的距离至少为 2 个单位。
:::

::: exercise exr:abs-corners {level=1}
对于每个图形，给出顶点、开口方向和值域。

(a) $y = |x + 4|$ (b) $y = -|x - 1| + 3$ (c) $y = 2|x| - 5$ (d) $y = |3x - 6|$
:::

::: exercise exr:abs-basic-solve {level=1}
求解。

(a) $|x - 5| = 2$ (b) $|x + 2| \le 3$ (c) $|2x| > 6$ (d) $|x - 1| = 0$ (e) $|x| = -1$
:::

::: exercise exr:abs-floor-values {level=1}
计算$\lfloor 2.5 \rfloor$、$\lfloor -2.5 \rfloor$、$\lfloor -0.01 \rfloor$、$\lfloor \sqrt{10} \rfloor$、$\lceil -1.5 \rceil$和$\lceil 4 \rceil$。
:::

::: exercise exr:abs-solve-cases {level=2}
分情况讨论，并检验每一个答案。

(a) $|x - 3| = 2x$ (b) $|2x + 1| = x + 5$
:::

::: exercise exr:abs-closer {level=2}
用两种方法解$|x - 2| < |x + 4|$：距离法，以及两边平方法。
:::

::: exercise exr:abs-sum-graph {level=2}
设 $f(x) = |x| + |x - 4|$。

(a) 将$f$分段表示，并绘制其图像。

(b) 求$f(x) = 6$、$f(x) = 4$和$f(x) = 3$。
:::

::: exercise exr:abs-three-pieces {level=2}
设
$$f(x) = \begin{cases} x + 3 & \text{if } x < -1, \\ x^2 + 1 & \text{if } -1 \le x \le 1, \\ 4 - 2x & \text{if } x > 1. \end{cases}$$
(a) 求$f(-3)$、$f(-1)$、$f(0)$、$f(1)$和$f(3)$。

(b) 画出图像。各部分连接在一起吗？

(c) 求$f$的值域。
:::

::: exercise exr:abs-find-v {level=2}
形如$y = a|x - h| + k$的图像，顶点在$(-1, 3)$，且经过$(1, -1)$。求$a$、$h$和$k$，并求根。
:::

::: exercise exr:abs-fold-ex {level=2}
画出$y = |x^2 - 2x - 3|$和$y = x^2 - 2|x| - 3$的图像。给出根，以及不在$x$轴上的最低点或最高点。
:::

::: exercise exr:abs-floor-eq {level=2}
求解。

(a) $\left\lfloor \frac x2 \right\rfloor = 3$ (b) $\left\lfloor x + \frac12 \right\rfloor = 4$ (c) $\lfloor x \rfloor^2 = 4$
:::

::: exercise exr:abs-parking {level=2}
停车场每开始停一小时收费3元，但一天最多收15元。设$P(t)$为停车$t$小时的收费，其中$0 < t \le 24$。

(a) 求$P(0.5)$、$P(2)$、$P(2.1)$、$P(4.5)$和$P(10)$。

(b) 用向上取整符号和$\min$写出$P(t)$。从什么时间开始收费保持为15元？

（c）画出$P$在$0 < t \le 6$范围内的图像。
:::

::: exercise exr:abs-reverse {level=3}
证明：对所有实数$a$和$b$，$\big||a| - |b|\big| \le |a - b|$。用它说明$|x| - |x - 2|$的值域在$[-2, 2]$内。
:::

::: exercise exr:abs-ceiling {level=3}
天花板函数$\lceil x \rceil$是大于或等于$x$的最小整数。

（a）证明对任意实数$x$，都有$\lceil x \rceil = -\lfloor -x \rfloor$。

（b）证明当$x$不是整数时，$\lceil x \rceil = \lfloor x \rfloor + 1$成立。
:::

::: exercise exr:abs-min-sum {level=3}
求$S(x) = |x - 1| + |x - 2| + |x - 6|$的最小值，以及达到最小值时的$x$。用两种方法证明你的答案：分段法和三角不等式。
:::

::: exercise exr:abs-hermite {level=3}
证明：对每个实数$x$，都有$\lfloor x \rfloor + \left\lfloor x + \frac12 \right\rfloor = \lfloor 2x \rfloor$。
:::

::: exercise exr:abs-write-abs {level=3}
（a）设$c(x) = 0$对应$x < 0$，$c(x) = x$对应$0 \le x \le 2$，$c(x) = 2$对应$x > 2$。证明$c(x) = \frac{|x| - |x - 2| + 2}{2}$。

(b) 帐篷函数当$|x| \le 1$时是$T(x) = 1 - |x|$，当$|x| > 1$时是$T(x) = 0$。证明$T(x) = \frac{|x + 1| - 2|x| + |x - 1|}{2}$。
:::

::: exercise exr:abs-gauss {level=4 source=miller2026fn}
取整函数在数论中有悠久的历史。高斯在1808年用括号$[x]$表示它，伊弗森在1962年引入了符号$\lfloor x \rfloor$和“地板函数”这个名称。本题计算$100! = 1 \cdot 2 \cdot 3 \cdots 100$中因子2和5的个数。

（a）说明$100!$中因子2的个数为$\left\lfloor \frac{100}{2} \right\rfloor + \left\lfloor \frac{100}{4} \right\rfloor + \left\lfloor \frac{100}{8} \right\rfloor + \dots$，并计算它。

$100!$末尾有多少个零？

(c) 证明：对每个实数$x$和每个正整数$n$，都有$\left\lfloor \frac{\lfloor x \rfloor}{n} \right\rfloor = \left\lfloor \frac xn \right\rfloor$。用它说明为什么$\left\lfloor \frac{\lfloor 100/2 \rfloor}{2} \right\rfloor = \left\lfloor \frac{100}{4} \right\rfloor$。
:::

## 讨论

1. 绝对值是一个数到0的距离，而$|a - b|$是两个数之间的距离。本章中还有哪些规则可以用数轴上的距离来解释？
2. 为什么函数$|x|$的图像有尖角，而函数$x^2$的图像有圆润的底部？比较两个函数在$x = 0$附近的变化值。
3. 在分情况讨论的解法中，某一种情况可能得出一个不是解的数。这种情况为什么会发生？图形如何提醒你？
4. 从日常生活中找出按分段规则定义或呈阶梯状的函数：价格、税、分数或邮资。哪些函数有跳跃？在哪里跳跃？
