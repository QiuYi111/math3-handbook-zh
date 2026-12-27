---
title: 公式
---

我们从第7章的结尾开始。设$a \ne 0$。由@prop:cs-equivalent，方程$ax^2 + bx + c = 0$的解与下式的解相同：
$$ \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$
左边是一个平方，右边是一个数。所以@prop:cs-shifted-square成立。剩下的工作只是将右边的平方根以良好的形式写出。

## 公式的推导

设$D = b^2 - 4ac$。假设$D \ge 0$。右边的平方根是
$$ \sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{\sqrt{4a^2}} = \frac{\sqrt{D}}{2|a|}, $$
根据商的平方根法则（@prop:surd-quotient）和法则$\sqrt{t^2} = |t|$（取$t = 2a$，见@prop:surd-sqrt-square），可得所以解为
$$ x + \frac{b}{2a} = \pm\frac{\sqrt{D}}{2|a|}. $$
绝对值不影响结果。如果$a > 0$，那么$2|a| = 2a$。如果$a < 0$，那么$2|a| = -2a$，负号只是交换数对$\pm$中的两个数。两种情况下，数对$\pm\frac{\sqrt{D}}{2|a|}$都是数对$\pm\frac{\sqrt{D}}{2a}$。所以
$$ x = -\frac{b}{2a} \pm \frac{\sqrt{D}}{2a} = \frac{-b \pm \sqrt{D}}{2a}. $$

::: definition def:qf-formula (求根公式)
**求根公式**：对于方程$ax^2 + bx + c = 0$（其中$a \ne 0$），求根公式是
$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}. $$ {#eq:qf-formula}
符号$\pm$给出两个数：一个带$+$，一个带$-$。
:::

我们把这些步骤归纳成一个定理。每一步都是等价变换，所以这个公式给出全部根，而且只给出根。

::: theorem thm:qf-formula (求根公式)
设$a$、$b$和$c$是数，且$a \ne 0$。再设$b^2 - 4ac \ge 0$。那么$ax^2 + bx + c = 0$的根是
$$ x_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a} \quad\text{and}\quad x_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}, $$
方程没有其他根。
:::

::: proof
设$D = b^2 - 4ac$。于是$D \ge 0$。

| 步骤 | 原因 |
|---|---|
| $ax^2 + bx + c = 0$ | 给定的方程 |
| $\iff \left(x + \frac{b}{2a}\right)^2 = \frac{D}{4a^2}$ | @prop:cs-equivalent |
| $\iff x + \frac{b}{2a} = \sqrt{\frac{D}{4a^2}}$ 或 $x + \frac{b}{2a} = -\sqrt{\frac{D}{4a^2}}$ | @prop:cs-shifted-square，因为 $\frac{D}{4a^2} \ge 0$ |
| $\iff x + \frac{b}{2a} = \frac{\sqrt{D}}{2a}$ 或 $x + \frac{b}{2a} = -\frac{\sqrt{D}}{2a}$ | $\sqrt{\frac{D}{4a^2}} = \frac{\sqrt{D}}{2\lvert a\rvert}$，以及 $\pm\frac{1}{2\lvert a\rvert}$ 是配对 $\pm\frac{1}{2a}$ |
| $\iff x = \frac{-b + \sqrt{D}}{2a}$ 或 $x = \frac{-b - \sqrt{D}}{2a}$ | 减去 $\frac{b}{2a}$ |

$\iff$表示公式的上下两行有相同的解。所以第一行的解恰好是最后一行的两个数。
:::

当$D = 0$时，两个数$x_1$和$x_2$是同一个数$-\frac{b}{2a}$，方程只有一个根。第2节讨论这种情况和$D < 0$的情况。@fig:qf-steps汇总推导的步骤。

::: figure fig:qf-steps {fig=s15-qf-steps width=1}
求根公式的推导分五步。每个箭头都是一步，且不改变解：除以$a$，移常数项，加上$x$项系数一半的平方，写成平方形式，再开平方。
:::

## 公式的应用

要使用这个公式，先把方程写成标准形式$ax^2 + bx + c = 0$。然后连同符号读出$a$、$b$和$c$，计算$b^2 - 4ac$，再把数值代入@eq:qf-formula。

::: example ex:qf-opening
解 $2x^2 + 3x - 1 = 0$。

这里 $a = 2$，$b = 3$，$c = -1$。所以 $b^2 - 4ac = 9 - 4 \cdot 2 \cdot (-1) = 9 + 8 = 17$，并且
$$ x = \frac{-3 \pm \sqrt{17}}{4}. $$
这与开头的解一致。
:::

::: example ex:qf-whole
解 $x^2 - 5x + 6 = 0$。

这里 $a = 1$，$b = -5$，$c = 6$。所以 $b^2 - 4ac = 25 - 24 = 1$，并且
$$ x = \frac{5 \pm 1}{2}, $$
所以 $x = 3$ 或 $x = 2$。因式分解能更快地得到相同的根：$x^2 - 5x + 6 = (x - 2)(x - 3)$。
:::

::: example ex:qf-simplify
解 $3x^2 - 2x - 2 = 0$。

这里 $b^2 - 4ac = 4 + 24 = 28$，$\sqrt{28} = 2\sqrt{7}$。所以
$$ x = \frac{2 \pm 2\sqrt{7}}{6} = \frac{1 \pm \sqrt{7}}{3}. $$
我们把分子和分母都除以2。分子有两项，这两项都被除以2。
:::

::: example ex:qf-negative-a
解 $-x^2 + 4x - 1 = 0$。

这里 $a = -1$，$b = 4$，$c = -1$。所以 $b^2 - 4ac = 16 - 4 = 12$，且 $\sqrt{12} = 2\sqrt{3}$。然后
$$ x = \frac{-4 \pm 2\sqrt{3}}{-2} = 2 \mp \sqrt{3}. $$
根是 $2 - \sqrt{3}$ 和 $2 + \sqrt{3}$。我们也可以先将方程乘以 $-1$：$x^2 - 4x + 1 = 0$ 与它有相同的根，且首项系数为正。
:::

最后一个例子中的符号$\mp$表示“负或正”。这一对与$\pm$是同一对，只是顺序相反。

::: pitfall pit:qf-bar
公式的分数线画在整个分子$-b \pm \sqrt{D}$的下方。形式 $x = -b \pm \frac{\sqrt{D}}{2a}$ 是错误的。对于 $x^2 - 5x + 6 = 0$，它会得出 $5 \pm \frac{1}{2}$，而 $5.5$ 不是根。在计算器上计算时，要给分子加上括号。
:::

::: pitfall pit:qf-signs
看系数的符号。在$x^2 - 5x + 6 = 0$中，系数$b$是$-5$，所以$-b = 5$和$b^2 = 25$。在$2x^2 + 3x - 1 = 0$中，系数$c$是$-1$，所以$-4ac = +8$。公式中的大多数错误都是符号错误。
:::

## 小数的验算

含根号的方程的根很难精确检验。用小数检验则很快。对于@ex:qf-simplify中的$x = \frac{1 + \sqrt{7}}{3} \approx 1.2153$：
$$ 3 \cdot 1.2153^2 - 2 \cdot 1.2153 - 2 \approx 4.4309 - 2.4306 - 2 = 0.0003. $$
结果接近于 0，这正是应有的情况。它并不正好是 0，因为 $1.2153$ 是一个近似值。

::: check chk:qf-formula
1. 用公式求解：(a) $x^2 + 4x - 21 = 0$ (b) $2x^2 - 5x + 1 = 0$ (c) $-3x^2 + x + 1 = 0$。
2. 将$5x = 2 - 3x^2$化为标准形式，并求解。
3. 一个学生解了$x^2 + 3x - 4 = 0$，并写出$x = -3 \pm \frac{5}{2}$。找出错误，并给出根。
4. 为什么这个公式要求$a \ne 0$？当$a = 0$时会怎样？
:::
