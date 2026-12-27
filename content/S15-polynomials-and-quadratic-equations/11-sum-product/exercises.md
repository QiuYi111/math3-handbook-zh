---
title: 练习
---

::: exercise exr:vieta-read {level=1}
计算判别式。如果有根，不解方程，求出两根之和与两根之积。

(a) $x^2 - 7x + 10 = 0$ (b) $2x^2 + 5x - 3 = 0$ (c) $x^2 + 4x - 1 = 0$ (d) $3x^2 - x + 2 = 0$
:::

::: exercise exr:vieta-mental {level=1}
用“和与积都正确”的两个数，心算求解。

(a) $x^2 - 8x + 15 = 0$ (b) $x^2 + 3x - 28 = 0$ (c) $x^2 - x - 30 = 0$ (d) $x^2 + 11x + 24 = 0$
:::

::: exercise exr:vieta-other-root {level=1}
(a) 数2是方程$x^2 - 11x + 18 = 0$的一个根。利用两根之积求另一个根。

(b) 验证2是方程$4x^2 + 3x - 22 = 0$的一个根，并求另一个根。
:::

::: exercise exr:vieta-build {level=1}
写出一个具有整数系数且根为给定值的二次方程。

(a) $4$和$-9$ (b) $\frac12$和$3$ (c) $3 + \sqrt2$和$3 - \sqrt2$ (d) 重根$-\frac13$
:::

::: exercise exr:vieta-numbers {level=1}
求两个数，使其和与积分别为给定值，或证明这样的数不存在。

(a) 和为 13，积为 40 (b) 和为 6，积为 7 (c) 和为 4，积为 5 (d) 和为$-1$，积为$-12$
:::

::: exercise exr:vieta-one-root {level=1}
用@prop:vieta-one-root来求解。

(a) $7x^2 - 9x + 2 = 0$ (b) $3x^2 + 5x + 2 = 0$ (c) $x^2 - 2027x + 2026 = 0$ (d) $5x^2 + 4x - 1 = 0$
:::

::: exercise exr:vieta-symmetric {level=2}
设$r$和$s$是方程$x^2 - 3x - 5 = 0$的两个根。不解出根，求：

(a) $r^2 + s^2$ (b) $\frac1r + \frac1s$ (c) $(r - s)^2$ (d) $r^3 + s^3$ (e) $\frac{r}{s} + \frac{s}{r}$
:::

::: exercise exr:vieta-new-equation {level=2}
设$r$和$s$是$x^2 - 4x + 2 = 0$的根。写出一个具有整数系数且以这些根为根的方程：

(a) $r + 1$ 和 $s + 1$ (b) $\frac1r$ 和 $\frac1s$ (c) $r^2$ 和 $s^2$
:::

::: exercise exr:vieta-signs {level=2}
不解方程，判断方程有两个正根、两个负根、异号的根，还是没有根。

(a) $x^2 - 9x + 13 = 0$ (b) $2x^2 + 7x + 4 = 0$ (c) $5x^2 - 2x - 9 = 0$ (d) $x^2 + 2x + 5 = 0$

对于(c)，哪个根离0更远？
:::

::: exercise exr:vieta-rectangle {level=2}
(a) 一个矩形的周长是50厘米，面积是150厘米$^2$。求它的边长。

(b) 是否存在周长是20厘米、面积是30厘米$^2$的矩形？用@prop:vieta-converse说明，也用@prop:mm-square-largest说明。
:::

::: exercise exr:vieta-error {level=2}
兰兰解$3x^2 - 10x + 3 = 0$得到根$3$和$\frac13$。小明解$x^2 + 4x - 21 = 0$得到根$7$和$-3$。用韦达定理检验两人的答案，并改正错误的一个。
:::

::: exercise exr:vieta-parameter-root {level=2}
数$-\frac32$是方程$2x^2 + mx - 6 = 0$的一个根。求$m$和另一个根。
:::

::: exercise exr:vieta-twice {level=2}
(a) 求$k$，使得方程$x^2 - 9x + k = 0$的一个根是另一个根的两倍。

(b) 求$k$，使得方程$x^2 - 9x + k = 0$的一个根比另一个根大5。
:::

::: exercise exr:vieta-babylon {level=2 source=oconnor2000z}
一块古巴比伦泥板提出问题：求一个面积为60的矩形，它的长比宽多7。抄写员计算：7的一半是3.5；它的平方是12.25；加上60得72.25；它的平方根是8.5。于是长是$8.5 + 3.5$，宽是$8.5 - 3.5$。

（a）完成计算，并验证矩形的面积是否正确。

(b) 设宽为$w$。用@fig:vieta-babylon解释抄写员的每一步，或者用恒等式$w(w + 7) = (w + 3.5)^2 - 3.5^2$来解释。

(c) 像@ex:vieta-difference那样，用@prop:vieta-converse解同一个问题。
:::

::: exercise exr:vieta-power-sums {level=3}
设$r$和$s$是方程$x^2 - x - 1 = 0$的两个根，且$r > s$，并设$p_n = r^n + s^n$。

(a) 证明：当$n \ge 2$时，$p_n = p_{n-1} + p_{n-2}$。并计算$p_1, p_2, \ldots, p_8$。

(b) 证明$-1 < s < 0$。

(c) 解释为什么$r^8$比47略小。哪个整数最接近$r^8$？
:::

::: exercise exr:vieta-relation {level=3}
对于$m \ge 1$，设$r$和$s$是方程$x^2 - 2(m + 1)x + m^2 + 3 = 0$的两个根，如@ex:vieta-parameter中那样。求一个不含$m$的、联系$r$和$s$的方程。用$m = 2$来检验它。
:::

::: exercise exr:vieta-positive-roots {level=3}
考虑@ex:vieta-opposite中的$(m - 1)x^2 + 2x + m + 3 = 0$。求所有$m$，使得这个方程有两个不同的正根。
:::

::: exercise exr:vieta-integer-roots {level=3}
求所有整数$a$，使得方程$x^2 - ax + 2a = 0$的两个根都是整数（重根也算）。提示：证明两个根$r$和$s$满足$(r - 2)(s - 2) = 4$。
:::

::: exercise exr:vieta-common-root {level=3}
求所有$m$，使得方程$x^2 + mx + 1 = 0$和$x^2 + x + m = 0$有一个公共根。求出这个公共根。
:::

::: exercise exr:vieta-cubic {level=4}
设$r$、$s$和$q$是数。

（a）展开 $(x - r)(x - s)(x - q)$。推导：若对每一个 $x$都有 $x^3 + bx^2 + cx + d = (x - r)(x - s)(x - q)$，则
$$ r + s + q = -b, \qquad rs + rq + sq = c, \qquad rsq = -d. $$
(b) 验证公式$x^3 - 6x^2 + 11x - 6 = (x - 1)(x - 2)(x - 3)$。

(c) 证明 $r^2 + s^2 + q^2 = b^2 - 2c$。

(d) 证明$x^3 - 3x^2 + 5x - 1$不能写成$(x - r)(x - s)(x - q)$的乘积形式，其中$r$、$s$和$q$是实数。
:::

## 讨论

1. 韦达公式给出根的和与积，但不能给出根本身。什么时候这样就够了？找出本章中一个能仅通过这些公式解答的问题。
2. 向同学解释：为什么古巴比伦方法和求根公式是同一种方法。
3. 为什么@prop:vieta-symmetric中的表达式必须是对称的？包含$S$和$P$的公式能否得到$r - s$？
4. 在含参数的问题中，某个$m$的值可能满足条件却仍是错误的。你该如何防范这种错误？
