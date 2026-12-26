---
title: 分数乘分数
---

现在我们来乘不是单位分数的分数。求$\frac{4}{5}$的$\frac{2}{3}$。

## 分三步看面积模型

看@fig:mul-area-steps。我们用一个大正方形表示“1”。

1. 在 (a) 中，把正方形竖着切成 5 个相等的列。涂出其中的 4 列。这就是 $\frac{4}{5}$。
2. 在 (b) 中，把整个正方形横着切成 3 个相等的行。在涂色部分中，让最上面的 2 行画上斜线。这就是涂色部分的$\frac{2}{3}$。
3. 在 (c) 中，数一数。正方形有 $3 \times 5 = 15$ 个相等的小格。既涂色又画了斜线的小格有 $2 \times 4 = 8$ 个。

::: figure fig:mul-area-steps {fig=s5-mul-area-steps width=0.95}
$\frac{2}{3}$ 的 $\frac{4}{5}$。(a) 涂出 $\frac{4}{5}$。(b) 横着切成 3 行，在涂色部分中用斜线画出 2 行。(c) 15 个小格中有 8 个既涂色又画了斜线。
:::

所以 $\frac{2}{3} \times \frac{4}{5} = \frac{8}{15}$。分子 8 是 $2 \times 4$。分母 15 是 $3 \times 5$。

这幅图就是面积模型。正方形边长为 1，面积是 1。所求答案就是下面这个长方形的面积：宽$\frac{4}{5}$，高$\frac{2}{3}$。

::: proposition prop:mul-fractions (两个分数相乘)
对于分数 $\frac{a}{b}$ 和 $\frac{c}{d}$，
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
分子乘分子，分母乘分母。
:::

::: proof (为什么这样算)
用 @fig:mul-area-steps 的面积模型。把正方形竖着切成 $d$ 个相等的列，涂出其中 $c$ 列。这就是 $\frac{c}{d}$。把整个正方形横着切成 $b$ 个相等的行。现在正方形有 $b \times d$ 个相等的小格，所以每个小格是 $\frac{1}{b \times d}$。在涂色的列中取 $b$ 行中的 $a$ 行。这些小格组成 $a$ 行、每行 $c$ 个小格，共 $a \times c$ 个小格。所以 $\frac{c}{d}$ 的 $\frac{a}{b}$ 是 $\frac{a \times c}{b \times d}$。
:::

这个规则对整数也适用。整数$n$就是$\frac{n}{1}$，所以$3 \times \frac{2}{5} = \frac{3}{1} \times \frac{2}{5} = \frac{6}{5}$。这就是第8章的方法。

::: example ex:mul-three-quarters-five-sixths (六分之五的四分之三)
求 $\frac{3}{4} \times \frac{5}{6}$。分子相乘：$3 \times 5 = 15$。分母相乘：$4 \times 6 = 24$。所以积是 $\frac{15}{24}$。15 和 24 都能除以 3，所以化成最简分数是 $\frac{15}{24} = \frac{5}{8}$。
:::

## 顺序不影响结果

$\frac{4}{5}$的$\frac{2}{3}$和$\frac{2}{3}$的$\frac{4}{5}$一样吗？看@fig:mul-two-orders。在 (a) 中，正方形表示$\frac{4}{5}$的$\frac{2}{3}$，就像@fig:mul-area-steps那样。在 (b) 中，我们换个顺序：竖着涂出正方形的$\frac{2}{3}$，再横着给其中的$\frac{4}{5}$画上斜线。两个正方形都有 15 个相等的小格，而且都有 8 个小格既涂色又画了斜线。

::: figure fig:mul-two-orders {fig=s5-mul-two-orders width=0.85}
(a) $\frac{2}{3}$ 的 $\frac{4}{5}$。(b) $\frac{4}{5}$ 的 $\frac{2}{3}$。每个正方形 15 个小格中都有 8 个既涂色又画了斜线。
:::

规则说的也是一样：$2 \times 4 = 4 \times 2$和$3 \times 5 = 5 \times 3$。所以$\frac{2}{3} \times \frac{4}{5} = \frac{4}{5} \times \frac{2}{3}$。和整数一样，分数可以按任意顺序相乘。选一个你觉得更容易的顺序。比如，$\frac{3}{4}$的$\frac{1}{2}$和$\frac{1}{2}$的$\frac{3}{4}$一样，而且四分之三的一半很容易看出来：就是八分之三。

## Lan 的丝带

Lan 有一条长$\frac{3}{4}$ m 的丝带。她用其中的$\frac{2}{3}$做礼物。这段有多长？看@fig:mul-ribbon。1 米被切成 4 个四分之一米，Lan 有其中的 3 个。3 个四分之一米的三分之二是 2 个四分之一米。

::: figure fig:mul-ribbon {fig=s5-mul-ribbon width=0.95}
1 米分成 4 个四分之一米。Lan 的丝带是涂色的 3 个四分之一米。它的三分之二，就是画斜线的 2 个四分之一米，是$\frac{1}{2}$ m。
:::

所以她用了$\frac{2}{4} = \frac{1}{2}$ m。用规则算：$\frac{2}{3} \times \frac{3}{4} = \frac{6}{12} = \frac{1}{2}$。图和规则得到同样的答案。

::: example ex:mul-garden (一块花园)
一块正方形花园，长 1 m、宽 1 m。本在长$\frac{3}{5}$ m、宽$\frac{1}{2}$ m 的地方种豆子。种豆子这部分的面积是多少？面积是$\frac{3}{5} \times \frac{1}{2} = \frac{3}{10}$平方米。
:::

::: pitfall pit:mul-common-denominator (不需要通分)
做加法$\frac{2}{3} + \frac{4}{5}$时，需要通分（第6章）。做乘法时，不需要。有些读者会把$\frac{2}{3} \times \frac{4}{5}$改写成$\frac{10}{15} \times \frac{12}{15}$，然后写成$\frac{120}{15}$。这是错的。直接把两个分数的分子相乘、分母相乘。
:::

::: check chk:mul-fraction-times
1. 求 $\frac{2}{3} \times \frac{2}{5}$。画出面积模型。
2. 求$\frac{3}{4}$的$\frac{3}{4}$。
3. 一个长方形长 $\frac{5}{6}$ m，宽 $\frac{1}{3}$ m。它的面积是多少？
:::
