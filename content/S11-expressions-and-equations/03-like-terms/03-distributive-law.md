---
title: 分配律
---

$6 \cdot 47$等于多少？你可以心算出来。把$47$拆成$40 + 7$。然后算$6 \cdot 40 = 240$和$6 \cdot 7 = 42$，再算$240 + 42 = 282$。@fig:lik-mental说明了这样做为什么对：一个$6$乘$47$的长方形被分成两个长方形。

::: figure fig:lik-mental {fig=s11-lik-mental width=0.6}
一个$6$乘$47$的长方形，分成一个$6$乘$40$的长方形和一个$6$乘$7$的长方形。两个面积$240$和$42$加起来等于整个面积，所以$6 \cdot 47 = 282$。
:::

这幅图使用了矩形的面积：长乘以宽。我们全章都会使用这样的图，因此给它们一个名字。

::: definition def:lik-area-model (面积模型) {lean="none: a picture for a product, not a statement"}
一个乘积的**面积模型**，就是以两个因数为边长的长方形，它的面积就是乘积。当一边是和时，用一条线把长方形分成几部分，和中的每一项对应一部分。
:::

## 定律

@fig:lik-mental的分法适用于所有正数，不只限于$6$、$40$和$7$。我们用字母把它写出来。

::: proposition prop:lik-distributive (分配律)
对于任意数$a$、$b$和$c$，都有$a(b + c) = ab + ac$。
:::

::: lean prop:lik-distributive
:::

这条规则就是**分配律**。括号前的因数$a$要分别乘到括号里的每一项。@fig:lik-area-law用面积模型说明了这一点。

::: figure fig:lik-area-law {fig=s11-lik-area-law width=0.55}
一个高为$a$、宽为$b + c$的矩形，被分成两部分，面积分别为$ab$和$ac$。这里$a = 2$、$b = 4$、$c = 3$，因此可以数出格子数：$14 = 8 + 6$。
:::

::: proof
我们证明正数$a$、$b$和$c$的法则。画一个高为$a$、宽为$b + c$的矩形，如图@fig:lik-area-law所示。它的面积是$a(b + c)$。一条线把它分成一个$a$×$b$的矩形和一个$a$×$c$的矩形。它们的面积分别是$ab$和$ac$。这两部分正好覆盖整个矩形，且不重叠，所以它们的面积之和等于整个矩形的面积：$a(b + c) = ab + ac$。
:::

::: remark rem:lik-other-numbers (其他数)
矩形的一边不能为负数或零，因此面积法的证明仅适用于正数。该法则对所有数都成立。事实上，符号规则（如$(-2) \cdot 3 = -6$）正是被设定成使该法则始终成立。例如，$(-2)(3 + 5) = (-2) \cdot 8 = -16$，以及$(-2) \cdot 3 + (-2) \cdot 5 = -6 - 10 = -16$。因为$ba = ab$，该法则也得出$(b + c)a = ba + ca$。因为$b - c = b + (-c)$，它给出$a(b - c) = ab - ac$。
:::

## 展开括号

分配律把一个乘积变成一个和。取$3(x + 2)$。它是三个$x + 2$，如@fig:lik-three-copies所示。合并$(x + 2) + (x + 2) + (x + 2)$中的同类项：有三个$x$方块和六个单位方块。所以$3(x + 2) = 3x + 6$。

::: figure fig:lik-three-copies {fig=s11-lik-three-copies width=0.5}
三个$x + 2$，每个环里一个。它们共有三个$x$方块和六个单位方块，所以$3(x + 2) = 3x + 6$。
:::

@fig:lik-area-bracket与面积模型得到相同结果。矩形的高度为$3$，宽度为$x + 2$。它的两个部分的面积分别为$3 \cdot x = 3x$和$3 \cdot 2 = 6$。

::: figure fig:lik-area-bracket {fig=s11-lik-area-bracket width=0.5}
$3(x + 2)$的面积模型。高为$3$、宽为$x + 2$的矩形分为两部分，面积分别为$3x$和$6$。
:::

::: definition def:lik-expand (展开) {lean="none: the name of a step of work, not a statement"}
**展开**一个带括号的乘积，是根据分配律将其写成若干项的和：你将括号前的因数分别乘以括号内的每一项。
:::

::: example ex:lik-expand (展开括号)
展开 $4(2x - 5)$ 和 $-2(x + 3)$。

$$
\begin{aligned} 4(2x - 5) &= 4 \cdot 2x + 4 \cdot (-5) && \text{multiply each term, with its sign} \\ &= 8x - 20 && \text{work out the products} \end{aligned}
$$

$$
\begin{aligned} -2(x + 3) &= (-2) \cdot x + (-2) \cdot 3 && \text{multiply each term} \\ &= -2x - 6 && \text{use the rules of signs} \end{aligned}
$$

对照$x = 1$：$4(2 - 5) = -12$和$8 - 20 = -12$；$-2(1 + 3) = -8$和$-2 - 6 = -8$。
:::

这个定律说的是一个因数乘以一个和。在$3 \cdot (2x)$中，括号里只有一项，而且这项本身是乘积，所以没有需要分配的地方。只需乘一次：$3 \cdot (2x) = 6x$。如果把两个因数都乘以$3$，就会得到$(3 \cdot 2)(3x) = 18x$，这是错的：当$x = 1$时，值是$6$，不是$18$。

::: pitfall pit:lik-first-term-only (3(x + 2) 不等于 3x + 2)
这个因数要乘以括号里的每一项，不能只乘第一项。当$x = 1$时，$3(x + 2) = 3 \cdot 3 = 9$，但$3x + 2 = 5$。正确结果是$3x + 6$，当$9$时，它等于$x = 1$。从因数向括号里的每一项画一个箭头。
:::

## 括号前的减号

表达式$-(x - 4)$是$x - 4$的相反数。它等于$(-1)(x - 4)$，因此分配律给出$(-1) \cdot x + (-1) \cdot (-4) = -x + 4$。括号内的每一项都改变符号。用方块表示时，你会将每个方块变为它的相反数，如@fig:lik-minus-bracket所示。

::: figure fig:lik-minus-bracket {fig=s11-lik-minus-bracket width=0.7}
$x - 4$的方块，以及图（b）中每个方块的反面。$x - 4$的相反数是$-x + 4$：一个$-x$方块和四个单位方块。
:::

::: example ex:lik-minus (去掉括号前的减号)
化简 $10 - (x - 4)$。

第1步：把减号写成因数$-1$：$10 + (-1)(x - 4)$。

第2步：展开：$(-1)(x - 4) = -x + 4$。

第3步：合并同类项：$10 - x + 4 = 14 - x$。

用$x = 1$检验：$10 - (1 - 4) = 10 + 3 = 13$，$14 - 1 = 13$。
:::

::: pitfall pit:lik-minus-bracket (-(x - 4) 等于 -x + 4，而不是 -x - 4)
括号前的减号会改变括号内每一项的符号，最后一项也一样。当$x = 0$时，$-(x - 4) = -(-4) = 4$，但$-x - 4 = -4$。正确结果$-x + 4$当$x = 0$时是$4$。
:::

::: check chk:lik-expand
1. 展开 $5(x + 4)$。
2. 展开 $-3(2a - 1)$。
3. 去括号：$-(3 - m)$。
4. 用分配律心算$8 \cdot 53$。
:::
