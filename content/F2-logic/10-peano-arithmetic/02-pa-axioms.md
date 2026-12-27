---
title: 罗宾逊算术与皮亚诺算术
---

本节确定语言，并写出两组公理。第一组是有限条关于后继、加法和乘法的事实。第二组为每个公式加上@sec:pa-two-kinds的归纳公理。

## 语言与标准模型

::: definition def:pa-language (算术语言)
*算术语言*$\mathcal{L}_A$有一个常数符号$0$，一个一元函数符号$S$，两个二元函数符号$+$和$\cdot$，以及一个二元关系符号$<$。
:::

::: lean def:pa-language
:::

这是第五章的$\mathcal{L}_{\mathrm{ar}}$和第八章的$\mathcal{L}_A$。我们在变元之间写$x + y$、$x \cdot y$和$x < y$，用$x \leq y$表示$x < y \vee x = y$，用$x \neq y$表示$\neg (x = y)$。

::: definition def:pa-standard-model (标准模型)
**算术的标准模型**是$\mathcal{L}_A$-结构$\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$，其论域为$\mathbb{N}$，其中$0$表示数$0$，$S(n) = n + 1$，$+$、$\cdot$和$<$具有其通常的含义。它的理论$\operatorname{Th}(\mathfrak{N})$称为*真算术*。
:::

::: lean def:pa-standard-model
:::

::: definition def:pa-numeral (数字)
对每一个$n \in \mathbb{N}$，**数词**$\bar{n}$是通过递归定义的闭合项：$\bar{0} = 0$和$\overline{n + 1} = S(\bar{n})$。
:::

::: lean def:pa-numeral
:::

所以$\bar{3}$是$S(S(S(0)))$。在$\mathfrak{N}$中，由对$n$的归纳法，$\bar{n}$的值是$n$。在另一个结构$\mathfrak{M}$中，$\bar{n}^{\mathfrak{M}}$的值是从$0^{\mathfrak{M}}$出发，经过$n$步$S^{\mathfrak{M}}$得到的元素。

## 罗宾逊算术

::: definition def:pa-robinson (罗宾逊算术)
**罗宾逊算术** $\mathsf{Q}$ 是这八个公式的全称闭包组成的集合。

| 姓名 | 公理 |
|---|---|
| Q1 | $S(x) \neq 0$ |
| Q2 | $S(x) = S(y) \to x = y$ |
| Q3 | $x \neq 0 \to \exists y \, (x = S(y))$ |
| Q4 | $x + 0 = x$ |
| Q5 | $x + S(y) = S(x + y)$ |
| Q6 | $x \cdot 0 = 0$ |
| Q7 | $x \cdot S(y) = x \cdot y + x$ |
| Q8 | $x < y \leftrightarrow \exists z \, (x + S(z) = y)$ |
:::

::: lean def:pa-robinson
:::

公理 Q1 到 Q7 是 R. M. 罗宾逊提出的。Q8 通过和运算定义了序关系，因为我们的语言包含符号 $<$。每个公理在 $\mathfrak{N}$ 中都成立。Q4 到 Q7 是第 7 章 F1 中对和与积的递归定义。

要证明$\mathsf{Q} \vdash \sigma$，我们将证明$\mathsf{Q}$的每个模型都满足$\sigma$。于是$\mathsf{Q} \models \sigma$，再由@cor:henk-strong-completeness得$\mathsf{Q} \vdash \sigma$。证明中，我们用语言中的项来命名模型中的元素，并用$0$、$S$、$+$、$\cdot$和$<$表示它们在模型中的值。本章一直使用这种方法。

::: proposition prop:pa-numerals (Q 用数码计算)
对所有 $n, m \in \mathbb{N}$：

1. $\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$ 和 $\mathsf{Q} \vdash \bar{n} \cdot \bar{m} = \overline{n m}$；
2. 如果 $n \neq m$，那么 $\mathsf{Q} \vdash \bar{n} \neq \bar{m}$；
3. $\mathsf{Q} \vdash \neg (x < 0)$和$\mathsf{Q} \vdash x < S(y) \leftrightarrow (x < y \vee x = y)$；所以对于$n \geq 1$，$\mathsf{Q} \vdash x < \bar{n} \leftrightarrow (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \overline{n - 1})$；
4. 如果$n < m$，则$\mathsf{Q} \vdash \bar{n} < \bar{m}$，且如果$n \geq m$，则$\mathsf{Q} \vdash \neg (\bar{n} < \bar{m})$。
:::

::: proof
设$\mathfrak{M}$为$\mathsf{Q}$的一个模型。以下各归纳都在理论之外，对$\mathbb{N}$中的数$m$或$n$进行。理论$\mathsf{Q}$没有归纳公理。

1. 对于$m = 0$，$\bar{n} + \bar{0} = \bar{n}$由Q4得出。对于该步骤，由Q5及归纳假设得$\bar{n} + \overline{m + 1} = \bar{n} + S(\bar{m}) = S(\bar{n} + \bar{m}) = S(\overline{n + m}) = \overline{n + m + 1}$。对于乘积，由Q6得$\bar{n} \cdot \bar{0} = 0$，由Q7及假设与和的部分得$\bar{n} \cdot S(\bar{m}) = \bar{n} \cdot \bar{m} + \bar{n} = \overline{n m} + \bar{n} = \overline{n m + n}$。
2. 设 $n < m$，并对 $n$ 进行归纳。若 $n = 0$，则由 Q1 得 $\bar{m} = S(\overline{m - 1}) \neq 0$。若 $n \geq 1$ 且 $\bar{n} = \bar{m}$，则得 $S(\overline{n - 1}) = S(\overline{m - 1})$，因此由 Q2 得 $\overline{n - 1} = \overline{m - 1}$，与假设矛盾。
3. 由Q8，$x < 0$表示为$x + S(z) = 0$对某个$z$成立。但由Q5和Q1得$x + S(z) = S(x + z) \neq 0$。接着，$x < S(y)$表示为$x + S(z) = S(y)$对某个$z$成立，即$S(x + z) = S(y)$，即由Q2得$x + z = y$。由Q3，$z = 0$或$z = S(w)$。若$z = 0$，则由Q4得$x = y$。若$z = S(w)$，则得$x + S(w) = y$，因此$x < y$。逆命题沿相同步骤倒推。最后的结论由对$n$的归纳法得出。
4. 如果 $n < m$，那么 $\bar{n}$是 $\bar{m}$在第3部分列表中的一个项。如果 $n \geq m$且 $\bar{n} < \bar{m}$，那么对某个 $k < m \leq n$有 $\bar{n} = \bar{k}$，这与第2部分矛盾。
:::

所以$\mathsf{Q}$判定每个不含变元的句子。这样的句子比较闭项。由第1部分，每个闭项在$\mathsf{Q}$中都等于某个数码；第2部分和第4部分判定这个比较。@sec:pa-proves把这一点推广到含受限量词的句子。

## Q 不能证明什么

$\mathsf{Q}$证明关于特定数的事实。它不证明像$x + y = y + x$这样的普遍规律。为此，我们构造一个该规律不成立的模型。

::: proposition prop:pa-q-not-commutative (一个加法不可交换的Q模型)
$\mathsf{Q} \nvdash \forall x \, \forall y \, (x + y = y + x)$.
:::

::: proof
设$M = \mathbb{N} \cup \{a, b\}$，加入两个新元素$a$和$b$。称$a$和$b$为*新*元素。定义$\mathfrak{M}$上的运算如下。在$\mathbb{N}$上，运算是通常的。设$S(a) = a$和$S(b) = b$。对于加法，当$y$是新的时，有$x + y = y$；当$x$是新的且$n \in \mathbb{N}$成立时，有$x + n = x$。对于乘法，有$x \cdot 0 = 0$，当$x$是新的时，有$x \cdot n = x$；当$y$是新的且$n \geq 1$成立时，有$n \geq 1$、$0 \cdot y = 0$和$n \cdot y = y$；当$x$和$y$都是新的时，有$x \cdot y = x$。由Q8定义$<$。

Q1、Q2 和 Q3 成立：$S$是单射，$0$不是$S$的值，且$a = S(a)$、$b = S(b)$。Q4 对每个$x$成立。对于 Q5，若$y$是新的，则因$S(y) = y$，两边都等于$y$。若$y \in \mathbb{N}$且$x$是新的，则两边都等于$x$。在$\mathbb{N}$上，Q5 是通常的法则。Q6 和 Q7 的验证类似。例如，对新的$x$和$y$，有$x \cdot S(y) = x \cdot y = x$和$x \cdot y + x = x + x = x$。所以$\mathfrak{M} \models \mathsf{Q}$。但$a + b = b$和$b + a = a$。所以$\mathfrak{M}$不满足$\forall x \, \forall y \, (x + y = y + x)$；由可靠性（@thm:fnd-soundness），$\mathsf{Q}$不能证明它。
:::

@fig:pa-q-countermodel展示了这个结构。同一个模型还表明，$\mathsf{Q}$既不证明$S(x) \neq x$，也不证明$\neg (x < x)$，因为$a + S(a) = a$。

::: figure fig:pa-q-countermodel {fig=f2-pa-q-countermodel width=0.95}
$\mathsf{Q}$的模型，见@prop:pa-q-not-commutative。数字$0, 1, 2, \dots$及其后继箭头，以及两个新点$a$和$b$，每个点都是自己的后继。表格给出新点的$x + y$：右边是新元素时由新元素决定，给新元素加一个数则新元素不变。因此$a + b = b$，而$b + a = a$。
:::

## 皮亚诺算术

::: definition def:pa-induction-schema (归纳法原理)
设$\varphi(x, y_1, \dots, y_m)$是$\mathcal{L}_A$的一个公式。它的*归纳公理*$\mathrm{I}_\varphi$是句子
$$ \forall y_1 \cdots \forall y_m \, \Bigl( \bigl( \varphi(0, \bar{y}) \wedge \forall x \, (\varphi(x, \bar{y}) \to \varphi(S(x), \bar{y})) \bigr) \to \forall x \, \varphi(x, \bar{y}) \Bigr) , $$
其中$\bar{y}$表示$y_1, \dots, y_m$。**归纳模式**是所有公式$\varphi$对应的句子$\mathrm{I}_\varphi$组成的集合。
:::

::: lean def:pa-induction-schema
:::

一组形状相同的公理，每个公式对应一条公理，称为**公理模式**。归纳模式是无限的，但程序可以列出它的成员，并能判定一个给定的句子是否属于它。@fig:pa-induction-schema列出了前几个成员。变量$y_j$是参数。在模型$\mathfrak{M}$中，公理$\mathrm{I}_\varphi$表示：由$\varphi$定义、参数取自$M$的集合，若包含$0$且在$S$下封闭，则它等于整个$M$。

::: figure fig:pa-induction-schema {fig=f2-pa-induction-schema width=0.95}
归纳模式是一列公理，每个公式$\varphi$对应一条。每条公理覆盖其公式所定义的集合。这一列无限延伸，但只能触及可定义的集合；这些集合以点的形式画在模型的各个子集之中。
:::

::: definition def:pa-peano-arithmetic (皮亚诺算术)
**皮亚诺算术** $\mathsf{PA}$ 是由$\mathsf{Q}$的公理和归纳模式组成的句子集合。
:::

::: lean def:pa-peano-arithmetic
:::

$\mathsf{PA}$的每条公理在$\mathfrak{N}$中都成立：每个$\mathrm{I}_\varphi$都成立，因为$\mathbb{N}$对所有子集都满足归纳。$\mathfrak{N} \models \mathsf{PA}$，所以$\mathsf{PA}$是一致的（@cor:fnd-consistent-if-model）。与第九章一样，$\operatorname{Cn}(\mathsf{PA})$是$\mathsf{PA}$所推出的句子组成的集合。它包含在$\operatorname{Th}(\mathfrak{N})$中。第十一章将表明，这两个集合不同。

::: check chk:pa-axioms
1. 利用$\mathsf{Q}$的公理推导$\bar{1} + \bar{1} = \bar{2}$，并注明每一步所使用的公理。
2. $\mathsf{Q}$的哪条公理在$(\mathbb{Z}, 0, x \mapsto x + 1, +, \cdot, <)$中不成立？序关系仍由 Q8 给出吗？
3. 写出关于 $\varphi(x, y)$ 等于 $y + x = x + y$ 的归纳公理 $\mathrm{I}_\varphi$。在模型中，它涉及哪个集合？
:::
