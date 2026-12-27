---
title: 溢出
---

在非标准模型中，标准部分包含$0$，并在$S$下封闭，但它不是整个模型。由归纳公理，没有任何公式能定义它。本节把这一点变成寻找非标准元素的工具。

::: theorem thm:pa-overspill (溢出)
设$\mathfrak{M}$为$\mathsf{PA}$的一个非标准模型，设$\varphi(x, y_1, \dots, y_m)$为一个公式，且$b_1, \dots, b_m \in M$。如果对每个$n \in \mathbb{N}$都有$\mathfrak{M} \models \varphi[\bar{n}^{\mathfrak{M}}, \bar{b}]$，那么就存在非标准的$c$，使得对每个$a \leq c$都有$\mathfrak{M} \models \varphi[a, \bar{b}]$。
:::

::: proof
设$\psi(x)$为$\forall z \, (z \leq x \to \varphi(z, \bar{b}))$，参数为$\bar{b}$。每个标准元素都满足$\psi$，因为它下方的元素都是标准的（@prop:pa-standard-initial）。如果$M$中的每个元素都满足$\psi$，那么任取非标准的$c$即可。否则，由最小数原理（@prop:pa-least-number），存在最小的元素$e$使$\neg \psi(e)$成立。于是$e$是非标准的，且$e \neq 0$，所以由 Q3，存在$c$使$e = S(c)$成立。$c$也是非标准的，因为$S$把标准元素映为标准元素。并且$\psi(c)$成立，因为$c < e$，而$e$是最小的。所以$\varphi$对每个$a \leq c$成立。
:::

这种非标准模型的性质称为**溢出**。名称表明，该公式在全体标准部分成立，会溢出到非标准部分。@fig:pa-overspill展示了示意图。

::: figure fig:pa-overspill {fig=f2-pa-overspill width=0.95}
溢出。公式$\varphi$在每个标准数$0, 1, 2, \dots$处成立，图中用实心点表示。在$\mathsf{PA}$的一个模型中，它不能正好在标准部分的末端停止，所以它会在一段区间上成立，一直延伸到某个非标准元素$c$。
:::

::: proposition prop:pa-standard-not-definable (标准部分是不可定义的)
设$\mathfrak{M}$为$\mathsf{PA}$的一个非标准模型。$\mathfrak{M}$的标准部分在$\mathfrak{M}$中不可定义，即使带有参数。非标准元素的集合同样不可定义。
:::

::: proof
如果$\varphi(x, \bar{b})$恰好在标准元素处成立，那么由@thm:pa-overspill，它在某个非标准元素处也成立。如果$\varphi(x, \bar{b})$定义了非标准元素组成的集合，那么$\neg \varphi(x, \bar{b})$就会定义标准部分。
:::

由@lem:pa-blocks可知，非标准元素的集合非空，且没有最小元素。这并不违背最小数原理，因为该原理只涉及可定义集合。同样，标准部分的每个上界都是非标准元素，但它没有最小上界（@exr:pa-no-sup）。@fig:pa-standard-cut展示了标准部分与其余部分之间的分割。

::: figure fig:pa-standard-cut {fig=f2-pa-standard-cut width=0.95}
标准部分作为初始段。$0, 1, 2, \dots$中的数向左无限延伸。在右边，每个非标准元素$c$都有一个前驱$c - 1$，而这个前驱也是非标准的，因此切口之后没有第一个元素，也没有公式能标记它。
:::

## 用溢出原理寻找元素

溢出原理把一族有限事实变成一个非标准元素。这些有限事实通常是成立的$\Sigma_1$句，由@prop:pa-delta-zero-absolute可知，它们在$\mathsf{PA}$的每个模型中都成立。

::: proposition prop:pa-divisible-element (一个能被所有标准数整除的数)
设$\mathfrak{M}$是$\mathsf{PA}$的一个非标准模型。存在非标准的$d \in M$，使得对每个$n \geq 1$，$\bar{n}^{\mathfrak{M}}$都整除$d$。
:::

::: proof
设$\varphi(x)$为公式
$$ \exists y \, \bigl( y \neq 0 \wedge \forall z < S(x) \; (z \neq 0 \to \exists w < S(y) \; (z \cdot w = y)) \bigr) , $$
它说的是，存在非零的$y \neq 0$，它能被$1, 2, \dots, x$中的每个数整除。对每个$n \in \mathbb{N}$，句子$\varphi(\bar{n})$在$\mathfrak{N}$中为真，取$y = n!$即可。它是$\Sigma_1$句，所以$\mathfrak{M} \models \varphi(\bar{n})$。由@thm:pa-overspill可知，对某个非标准的$c$，$\mathfrak{M} \models \varphi[c]$成立。设$d$是$y$的见证。每个满足$n \geq 1$的标准$\bar{n}$都小于$c$，因此能整除$d$。而$d$是非标准的：如果$d = \bar{m}^{\mathfrak{M}}$，那么在$\mathfrak{M}$中$\overline{m + 1}$整除$\bar{m}$；由@prop:pa-delta-zero-absolute可得，在$\mathbb{N}$中$m + 1$整除$m \neq 0$，这是错误的。
:::

元素$d + \bar{1}$则除了$\bar{1}$外没有标准因数：如果$\bar{n}$与$n \geq 2$同时整除$d$和$d + \bar{1}$，那么它也会整除$\bar{1}$。因此，非标准模型中存在没有小素因子的非标准数。@exr:pa-nonstandard-prime以同样的方式找到一个非标准素数。

::: check chk:pa-overspill
1. 设$\mathfrak{M}$是非标准的，再设$d \in M$也是非标准的。利用溢出原理，证明某个非标准的$c$满足$c \cdot c < d$。
2. 为什么在@prop:pa-divisible-element的证明中需要$d \neq 0$？
3. 在非标准模型中，偶数元素的集合是否可定义？标准偶数元素的集合是否可定义？
:::
