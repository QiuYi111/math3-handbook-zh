---
title: 练习
---

::: exercise exr:npt-first-terms {level=1}
写出每个数列的前五项。

(a) $a_n = 3n - 1$ (b) $b_n = n^2 + 1$ (c) $c_n = (-1)^n n$ (d) $d_n = \frac{1}{n + 1}$
:::

::: exercise exr:npt-find-formula {level=1}
为每个数列找出第$n$项的公式。

(a) $4, 8, 12, 16, \dots$ (b) $10, 7, 4, 1, \dots$ (c) $\frac12, \frac23, \frac34, \frac45, \dots$ (d) $-1, 1, -1, 1, \dots$ (e) $2, 5, 10, 17, 26, \dots$
:::

::: exercise exr:npt-step-formula {level=1}
汤姆有7张邮票，之后每个月再买5张。写出他邮票数列的前五项、第$n$项的公式，以及$a_{50}$。
:::

::: exercise exr:npt-is-term {level=1}
(a) 150 是$a_n = 4n + 2$中的一项吗？152 呢？

72 是$b_n = n^2 - n$的一项吗？80 是吗？
:::

::: exercise exr:npt-table {level=1}
写出$3, 4, 7, 12, 19, 28$的一阶差和二阶差。然后为这个数列找出一个二次公式。
:::

::: exercise exr:npt-dots-line {level=1}
画出$a_n = 10 - 3n$对应的点$n = 1, \dots, 5$。这些点位于哪条直线上？它的斜率是多少？
:::

::: exercise exr:npt-up-down {level=1}
哪些数列递增，哪些递减，哪些既不递增也不递减？

(a) $5 - 2n$ (b) $\frac{1}{n^2}$ (c) $n^2 - 4n$ (d) $\frac{n - 1}{n}$
:::

::: exercise exr:npt-sticks {level=2}
@fig:npt-sticks展示了用火柴棒摆成的三角形。边长为1、2、3、4的三角形分别用3、9、18、30根火柴棒。找出边长为$n$的三角形所用火柴棒数的二次公式。边长为10的三角形用多少根火柴棒？
:::

::: figure fig:npt-sticks {fig=s20-npt-sticks width=0.85}
边长为1、2、3和4的三角形，由火柴棒构成。它们分别使用3、9、18和30根火柴棒。
:::

::: exercise exr:npt-three {level=2}
一个数列有二次公式，且$a_1 = 2$，$a_2 = 7$，$a_3 = 16$。用两种方法求这个公式：用二阶差，以及用三个方程组成的方程组。然后计算$a_{10}$。
:::

::: exercise exr:npt-cubes {level=2}
(a) 写出前六个立方数 $1, 8, 27, \dots$ 及其一阶差分、二阶差分和三阶差分。

（b）证明$a_n = n^3$的一阶差是$3n^2 + 3n + 1$，且所有三阶差都是6。
:::

::: exercise exr:npt-pancake {level=2}
直线切一个圆形煎饼，最多可得：1刀时2块，2刀时4块，3刀时7块，4刀时11块。假设二阶差分保持为1。求出$n$刀时最多可得的块数公式，并计算10刀时的值。
:::

::: exercise exr:npt-hundred {level=2}
找出一个公式，使其前四项为$1, 4, 9, 16$，第五项为 100。
:::

::: exercise exr:npt-big-term {level=2}
990 是$a_n = n^2 - 3n$中的一项吗？1000 呢？找出所找到的每一项的位置。
:::

::: exercise exr:npt-towards-two {level=2}
设 $a_n = \frac{2n + 1}{n + 3}$。

（a）证明这个数列是递增的。

（b）证明对每个$n$，都有$a_n < 2$。

从哪个位置开始，$a_n$在$0.01$中距离2？
:::

::: exercise exr:npt-ratios {level=2}
使用比值判别法。每个数列从哪个位置开始递减？

(a) $\frac{n}{3^n}$ (b) $\frac{2^n}{n!}$，其中 $n! = 1 \cdot 2 \cdots n$
:::

::: exercise exr:npt-no-quadratic {level=2}
证明没有任何形如$pn^2 + qn + r$的公式对每个$n \ge 1$都给出$2^n$。利用@prop:npt-quadratic。
:::

::: exercise exr:npt-third {level=3}
设$(a_n)$是数列，它的三阶差都等于数$s$。证明：对某些数$p$、$q$和$r$，有$a_n = \frac{s}{6}n^3 + pn^2 + qn + r$。
:::

::: exercise exr:npt-hexagons {level=3}
中心六边形数$1, 7, 19, 37, \dots$数的是六边形里的点：中心有一个点，外面一圈圈分别是6、12、18、……个点。证明对每个$n$，第$n$个六边形都有$3n^2 - 3n + 1$个点。
:::

::: exercise exr:npt-sums {level=3}
设$(a_n)$的一阶差是常数，设$S_n = a_1 + a_2 + \dots + a_n$是它的前$n$项之和。证明$(S_n)$的二阶差是常数。用这个结论求$1 + 2 + \dots + n$的公式。
:::

## 讨论

1. 一道题要求写出$2, 4, 6, \dots$的下一项。一位朋友说10，并给出一个符合的规则。这位朋友错了吗？怎样才算一个好的答案？
2. 在整数序列在线百科全书 oeis.org 上查找$1, 2, 4, 8, 16, 31$。哪些问题会引出这个数列？
3. 项目：自己设计一个瓷砖或点阵图案。数出前五个图形，用差分找出公式，再用图画证明它，就像本章用棋盘格颜色来证明瓷砖图案那样。
