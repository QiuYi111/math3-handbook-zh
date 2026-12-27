---
title: 绝对值与平方根
---

解$\lvert 2x - 3 \rvert < x$和$\sqrt{x + 2} > x$。这两个不等式都不是多项式不等式或有理不等式。我们有两种工具。第一种是按绝对值内表达式的符号分情况讨论。第二种是两边平方，可以去掉绝对值符号和根号。只有在两边都非负时，平方才是可逆的。本节将证明何时可以这样做。

## 等价不等式

::: definition def:sgn-equivalent (等价不等式)
设$D$是一个实数集合。在$x$上的两个不等式，如果在$D$中解集相同，则称它们在$D$上是**等价不等式**：也就是说，$D$中每一个使其中一个不等式成立的数，也使另一个不等式成立。
:::

例如，由@prop:ine-moves，$x + 3 > 5$和$x > 2$在整个数轴上等价。在第3节中，$\frac{x}{x^2 + 1} \le \frac{1}{2}$和$2x \le x^2 + 1$等价，因为我们乘以了正数$2(x^2 + 1)$。但$\frac{6}{x} > x - 1$和$6 > x^2 - x$在所有满足$x \ne 0$的【?】上不等价：数$-1$是第二个不等式的解，但不是第一个不等式的解（@pit:sgn-multiply）。

## 两边平方

::: proposition prop:sgn-square (两边平方)
设$u \ge 0$和$v \ge 0$。则$u < v$当且仅当$u^2 < v^2$，且$u \le v$当且仅当$u^2 \le v^2$。
:::

::: proof
我们有$v^2 - u^2 = (v - u)(v + u)$。先设$u + v > 0$。那么由@prop:sgn-product，$v^2 - u^2$的符号与$v - u$相同。所以$v - u > 0$当且仅当$v^2 - u^2 > 0$，$v - u \ge 0$当且仅当$v^2 - u^2 \ge 0$。再设$u + v = 0$。因为$u \ge 0$且$v \ge 0$，这推出$u = v = 0$。此时$u < v$和$u^2 < v^2$都不成立，而$u \le v$和$u^2 \le v^2$都成立。
:::

所以，在两边都非负的集合$D$上，两边平方得到等价的不等式。因为$\lvert a \rvert^2 = a^2$，这适用于任意两个绝对值之间的不等式：$\lvert a \rvert < \lvert b \rvert$当且仅当$a^2 < b^2$。

::: example ex:sgn-abs-square (两个绝对值)
解 $\lvert x - 1 \rvert < \lvert x + 3 \rvert$。

两边都非负，所以由@prop:sgn-square，该不等式在整个数轴上等价于$(x - 1)^2 < (x + 3)^2$。这是$x^2 - 2x + 1 < x^2 + 6x + 9$，即$-8 < 8x$，所以$x > -1$。由@prop:abs-distance，该不等式表示$x$离1比离$-3$更近。1和$-3$的中点是$-1$，离1更近的点在中点右侧。
:::

::: example ex:sgn-square-non (非例：一边为负)
我们有$-3 < 2$，但$(-3)^2 = 9$而$2^2 = 4$，所以$9 > 4$。因为有一边为负，平方改变了顺序。所以$u < v$和$u^2 < v^2$在整个数轴上不等价。@prop:sgn-square中的条件$u \ge 0$和$v \ge 0$是必要的。
:::

## 按情况讨论绝对值

只有一边含绝对值时，可以分情况讨论。由@prop:abs-cases，当$A \ge 0$时$\lvert A \rvert = A$；当$A < 0$时$\lvert A \rvert = -A$。每种情况下绝对值符号都可以去掉。解集是两种情况解集的并集。

::: example ex:sgn-abs-cases (绝对值与一条直线)
解 $\lvert 2x - 3 \rvert < x$。

情形$x \ge \frac{3}{2}$。则$2x - 3 \ge 0$，不等式为$2x - 3 < x$，即$x < 3$。此情形给出$\frac{3}{2} \le x < 3$。

情形$x < \frac{3}{2}$。则$2x - 3 < 0$，不等式为$-(2x - 3) < x$，即$3 < 3x$，因此$x > 1$。此情形得到$1 < x < \frac{3}{2}$。

解集是两个情况的并集，$(1, 3)$。@fig:sgn-abs表明函数$y = \lvert 2x - 3 \rvert$的图像恰好在该区间内位于直线$y = x$之下。
:::

::: figure fig:sgn-abs {fig=s17-sgn-abs width=0.75}
$y = \lvert 2x - 3 \rvert$的图像与直线$y = x$相交于$x = 1$和$x = 3$。在这两点之间，绝对值函数的图像位于直线下方。
:::

我们也可以用@prop:abs-basic来解@ex:sgn-abs-cases。对于$x > 0$，不等式$\lvert 2x - 3 \rvert < x$说明$-x < 2x - 3 < x$。对于$x \le 0$，没有解，因为$\lvert 2x - 3 \rvert$永远不大于数$x \le 0$。

## 平方根

平方根$\sqrt{A}$只有在$A \ge 0$时才有值，此时$\sqrt{A} \ge 0$。所以含$\sqrt{A}$的不等式的自然定义域，是满足$A \ge 0$的集合的一部分（@def:dom-natural）。

::: proposition prop:sgn-sqrt (含平方根的不等式)
设$A$和$B$为数。

1. $\sqrt{A} < B$当且仅当$A \ge 0$、$B > 0$且$A < B^2$。
2. $\sqrt{A} > B$当且仅当$B < 0$且$A \ge 0$，或者$B \ge 0$且$A > B^2$。
:::

::: proof
第一部分：设 $\sqrt{A} < B$。则 $\sqrt{A}$ 有值，因此 $A \ge 0$，且 $B > \sqrt{A} \ge 0$。$\sqrt{A}$ 和 $B$ 均非负，所以由 @prop:sgn-square 得 $A = (\sqrt{A})^2 < B^2$。现在设 $A \ge 0$、$B > 0$ 和 $A < B^2$。则 $(\sqrt{A})^2 < B^2$ 中两个数均非负，且 @prop:sgn-square 得 $\sqrt{A} < B$。

第二部分。设$\sqrt{A} > B$。则$A \ge 0$。若$B < 0$，则属于第一种情况。若$B \ge 0$，则两边都非负，由@prop:sgn-square得$A > B^2$。下面证逆命题。若$B < 0$且$A \ge 0$，则$\sqrt{A} \ge 0 > B$。若$B \ge 0$且$A > B^2$，则$A > 0$，且$B^2 < (\sqrt{A})^2$，其中$B \ge 0$和$\sqrt{A} \ge 0$。由@prop:sgn-square得$B < \sqrt{A}$。
:::

::: example ex:sgn-sqrt-greater (根号图像在直线上方)
解 $\sqrt{x + 2} > x$。

我们对$A = x + 2$和$B = x$应用@prop:sgn-sqrt的第2部分。

情形$x < 0$。我们需要$x + 2 \ge 0$，因此此情形给出$-2 \le x < 0$。

当$x \ge 0$时，需要$x + 2 > x^2$，即$x^2 - x - 2 < 0$，也就是$(x - 2)(x + 1) < 0$。由@prop:dom-two-factors，这等价于$-1 < x < 2$。结合$x \ge 0$，本情况得到$0 \le x < 2$。

解集是它们的并集，即$[-2, 2)$。@fig:sgn-sqrt展示了两幅图像。
:::

::: figure fig:sgn-sqrt {fig=s17-sgn-sqrt width=0.75}
$y = \sqrt{x + 2}$的图像从$(-2, 0)$开始，并在$[-2, 2)$区间内位于$y = x$直线之上。它们在$(2, 2)$处相交。在$[-2, -1]$区间内，该直线位于$x$轴之下，若我们一次性对两边平方，则会丢失这部分解。
:::

::: example ex:sgn-sqrt-less (一条线下面的根)
解 $\sqrt{6 - x} < x$。

我们使用@prop:sgn-sqrt的第一部分，结合$A = 6 - x$和$B = x$。我们需要$6 - x \ge 0$，所以$x \le 6$，以及$x > 0$。我们也需要$6 - x < x^2$，即$x^2 + x - 6 > 0$，或者$(x + 3)(x - 2) > 0$。这意味着$x < -3$或$x > 2$。三个条件共同得出$2 < x \le 6$。作为检验，在$x = 6$处得到$\sqrt{0} = 0 < 6$，这是正确的。
:::

::: pitfall pit:sgn-squaring (平方一条可能为负的边)
如果我们直接对$\sqrt{x + 2} > x$两边平方，得到$x + 2 > x^2$，解集为$(-1, 2)$。这会丢失$[-2, -1]$中的解，例如$x = -2$，其中$\sqrt{0} = 0 > -2$。在该处平方是不允许的，因为右边$x$为负（@ex:sgn-square-non）。同样的错误也出现在从$x^2 > 4$到$x > 2$的过程中，它丢失了$x = -3$。正确的步骤是$\lvert x \rvert > 2$，因此$x < -2$或$x > 2$。
:::

::: check chk:sgn-abs-roots
1. 解 $\lvert x - 2 \rvert \le \lvert x + 4 \rvert$。
2. 解 $\lvert x + 1 \rvert > 2x$。
3. 解 $\sqrt{2x + 3} < x$。
:::
