---
title: 紧致性的应用
---

本节把@sec:lsk-compactness中的模式应用四次。前两个结论讨论论域的大小。第三个结论把句子从特征为$0$的域转移到特征为足够大的素数的域。第四个结论构造了算术真句子的一个模型，它不是自然数。

## 有限模型与无限模型

::: proposition prop:lsk-large-finite-models (大的有限模型会产生一个无限模型)
设$T$是一个句子集，使得对每个$n$，$T$都有一个至少含$n$个元素的有限模型。那么$T$有无限模型。
:::

::: proof
设$T' = T \cup \{\lambda_n : n \geq 1\}$，并设@prop:fol-at-least-n的语句$\lambda_n$。 $T'$ 的一个有限子集 $T_0$ 仅在 $n$ 不超过某界 $m$ 时包含 $\lambda_n$。由假设，$T$ 有一个至少含 $m$ 个元素的有限模型，且由 @prop:fol-at-least-n，它对每个 $n \leq m$ 满足 $\lambda_n$。因此它是 $T_0$ 的模型。由 @thm:lsk-compactness，$T'$ 有一个模型 $\mathfrak{A}$。它是 $T$ 的模型，且满足每个 $\lambda_n$，所以由 @prop:fol-at-least-n 的第 3 部分，它的论域是无限的。@fig:lsk-finite-models 说明了 @ex:lsk-infinite 的情形。
:::

::: lean prop:lsk-large-finite-models
:::

::: figure fig:lsk-finite-models {fig=f2-lsk-finite-models width=0.95}
@ex:lsk-infinite理论的模型。它的有限模型分别有$2$、$4$、$6$、$\dots$个元素，且成对出现。有限模型一对一对地出现。$T \cup \{\lambda_n : n \geq 1\}$的一个有限子集命名了有限多个$\lambda_n$，而其中有一个有限模型使这些命名成立。右侧是由@prop:lsk-large-finite-models给出的无限模型，其中包含无穷多对。
:::

@fig:lsk-finite-models展示了@ex:lsk-infinite理论的证明。一个结果是，在一阶逻辑中无法用一句话或多句话表达“有限”。

::: proposition prop:lsk-finite-not-axiomatizable (有限性不是一阶的)
设$\mathcal{L}$为一种语言。不存在$\mathcal{L}$的语言句子集合$T$，其模型恰好是具有有限论域的$\mathcal{L}$-结构。也不存在一个句子，其模型恰好是具有无限论域的结构。
:::

::: proof
假设$T$的模型恰好是有限结构。那么对每个$n$，一个有$n$个元素、且$\mathcal{L}$中符号有任意解释的结构，都是$T$的模型。根据@prop:lsk-large-finite-models，$T$有无限模型，这与假设矛盾。再假设句子$\sigma$的模型恰好是无限结构。那样$\{\neg \sigma\}$的模型就是有限结构，而这是第一部分已排除的情况。
:::

::: lean prop:lsk-finite-not-axiomatizable
:::

所以集合$\{\lambda_n : n \geq 1\}$表示“无限”，但其中任何一个有限部分都不能表示“无限”。一个没有有限模型的理论，仍可能对每个有限规模都作出说明。这就是@prop:lsk-large-finite-models的内容：一个理论的有限模型要么在某个规模处停止，要么该理论也有无限模型。

## 特征为0的域和特征为p的域

设$\mathcal{L}_{\mathrm{ring}} = \{0, 1, +, -, \cdot\}$有常数符号$0$和$1$，一元函数符号$-$，以及二元函数符号$+$和$\cdot$。域公理是用这种语言写出的句子。设$F$是下列句子的集合，其中$x + y$表示$+(x, y)$，依此类推：
$$ \forall x \, \forall y \, \forall z \, ((x + y) + z = x + (y + z)), \quad \forall x \, \forall y \, (x + y = y + x), \quad \forall x \, (x + 0 = x), \quad \forall x \, (x + (-x) = 0), $$
$$ \forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z)), \quad \forall x \, \forall y \, (x \cdot y = y \cdot x), \quad \forall x \, (x \cdot 1 = x), $$
$$ \forall x \, \forall y \, \forall z \, (x \cdot (y + z) = x \cdot y + x \cdot z), \quad \neg (0 = 1), \quad \forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1)) . $$
$F$的模型是域。每个域，连同它的$0$、$1$、取负、加法和乘法，都是$F$的模型。对$n \geq 1$，令$\chi_n$为含$n$个$1$的句子$1 + 1 + \cdots + 1 = 0$。如果一个域满足$\chi_p$，其中$p$是素数，就说它有特征$p$；如果它对每个$n \geq 1$都满足$\neg \chi_n$，就说它有特征$0$。在域中，满足$\chi_n$的最小$n$，如果存在，是素数。如果$n = ab$且$a, b < n$，那么$a \cdot 1$和$b \cdot 1$的乘积是$n \cdot 1 = 0$，但域中不存在两个非零元素的乘积为$0$。所以每个域的特征是$0$，或是某个素数。域$\mathbb{Q}$的特征是$0$。模素数$p$的整数构成特征为$p$的域$\mathbb{F}_p$。

::: proposition prop:lsk-char-p (从特征为0到大特征)
设$\sigma$是$\mathcal{L}_{\mathrm{ring}}$中的一个句子，它在每个特征为$0$的域中都成立。那么存在一个数$N$，使得对每个素数$p > N$，$\sigma$在每个特征为$p$的域中都成立。
:::

::: proof
特征为$0$的域是$F \cup \{\neg \chi_n : n \geq 1\}$的模型。所以$F \cup \{\neg \chi_n : n \geq 1\} \models \sigma$。根据@cor:lsk-compactness-consequence，存在一个有限子集，它有相同的推论，并且对这个有限子集，$N$取某个值时，它包含于$F \cup \{\neg \chi_n : n \leq N\}$中。设$K$是特征为$p > N$的域。那么对每个$n \leq N$，$K$都满足$\neg \chi_n$，因为在$K$中，满足$\chi_n$的最小$n$是$p$。所以$K$是$F \cup \{\neg \chi_n : n \leq N\}$的模型，并且$K \models \sigma$。
:::

::: lean prop:lsk-char-p
:::

反过来不成立。这个句子
$$ \exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0) $$
在每个素数特征$p$的域中都成立。事实上，$\mathbb{F}_p$包含在这样的域中；当$p$为奇数时，在$\mathbb{F}_p$中，$(p + 1)/2$个平方$x^2$和$(p + 1)/2$个值$-1 - y^2$不可能全都不同。当$p = 2$时，取$x = 1$和$y = 0$。但这个句子在$\mathbb{Q}$中不成立，在那里$x^2 + y^2 + 1 > 0$。@exr:lsk-compute给出了更多这类数据。

## 一个非标准的算术模型

设$\mathcal{L}_A = \{0, S, +, \cdot, <\}$有常数符号$0$、一元函数符号$S$、两个二元函数符号和一个二元关系符号。设$\mathfrak{N}$是$\mathcal{L}_A$-结构，其论域为$\mathbb{N}$，$0$是其中的数，$n \mapsto n + 1$是其中的映射，加法和乘法取通常的运算，序取通常的序。对每个$n \in \mathbb{N}$，数词$\bar{n}$是含$n$个符号$S$的闭项$S(S(\cdots S(0) \cdots))$，它在$\mathfrak{N}$中的值是$n$。对于结构$\mathfrak{A}$，$\mathfrak{A}$的理论是$\mathfrak{A}$中所有真句子组成的集合$\operatorname{Th}(\mathfrak{A})$。所以$\operatorname{Th}(\mathfrak{N})$是算术中所有真句子组成的集合。

::: definition def:lsk-nonstandard-model (非标准模型)
算术的**非标准模型**是$\operatorname{Th}(\mathfrak{N})$的模型，且不与$\mathfrak{N}$同构。
:::

::: proposition prop:lsk-nonstandard-n (非标准模型存在)
存在$\operatorname{Th}(\mathfrak{N})$的一个模型$\mathfrak{M}$，它有一个元素$c$，使得对每个$n \in \mathbb{N}$，$\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} c$都成立。每个这样的$\mathfrak{M}$都是非标准模型，并且可以取为可数的。
:::

::: proof
给$\mathcal{L}_A$添加一个新的常数符号$c$，并令$T = \operatorname{Th}(\mathfrak{N}) \cup \{\bar{n} < c : n \in \mathbb{N}\}$。如果$T$的一个有限子集包含$\bar{n} < c$，那么这只对某个上限$m$以内的$n$成立。把$c$解释为$m + 1$的结构$\mathfrak{N}$，是这个子集的一个模型。根据@thm:lsk-compactness，$T$有模型；又因为语言可数，根据@cor:henk-countable-model，它也有可数模型。去掉$c$的解释，把结果记作$\mathfrak{M}$，并用$c$表示元素$c^{\mathfrak{M}}$。

假设$h$是从$\mathfrak{N}$到$\mathfrak{M}$的同构。对$n$归纳，得$h(n) = \bar{n}^{\mathfrak{M}}$：$h(0) = 0^{\mathfrak{M}}$，以及$h(n + 1) = S^{\mathfrak{M}}(h(n))$。因此，$\mathfrak{M}$的每个元素都是某个数词的值。但$c$不是：若$c = \bar{n}^{\mathfrak{M}}$，则$\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} \bar{n}^{\mathfrak{M}}$；而$\neg (\bar{n} < \bar{n})$在$\mathfrak{N}$中为真，所以也在$\mathfrak{M}$中为真。
:::

模型$\mathfrak{M}$满足算术的每个真句子。例如，$\forall x \, (x = 0 \vee \exists y \, (x = S(y)))$在$\mathfrak{N}$中为真，所以$c$在$\mathfrak{M}$中有前驱，而这个前驱又大于所有数词。下面这个句子也成立：“$<$是以$0$为最小元的线性序，并且$S(x)$是紧跟在$x$后面的元素”。第10章研究这类模型的序。即使所有真句子组成的集合，也不能唯一确定$\mathbb{N}$。

::: check chk:lsk-uses
1. 线性序理论在每个有限规模上都有模型。@prop:lsk-large-finite-models给出了什么？你以前见过这样的模型吗？
2. 设 $\sigma$为 $\forall x \, (x + x = 0 \to x = 0)$。在特征为 $0$的每一个域中是否成立？在哪些素数 $p$下，在 $\mathbb{F}_p$中成立？与 @prop:lsk-char-p比较。
3. 在@prop:lsk-nonstandard-n的模型$\mathfrak{M}$中，$c + c$是否大于所有数词？是否存在元素$d$，使得$d + d = c$或$d + d = S(c)$？请使用一个在$\mathfrak{N}$中为真的句子。
:::
