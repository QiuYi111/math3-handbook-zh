---
title: 非标准模型
---

第8章构造了一个与$\mathfrak{N}$不同构的$\operatorname{Th}(\mathfrak{N})$模型。本节只用$\mathsf{PA}$的公理，求出这类可数模型的序型。

## 标准元素与非标准元素

::: definition def:pa-standard-element (标准元素)
设 $\mathfrak{M}$ 是 $\mathsf{PA}$ 的一个模型。$M$ 的元素若是某个数字符号的值 $\bar{n}^{\mathfrak{M}}$，就称为*标准*元素，否则称为*非标准*元素。所有标准元素组成的集合称为 $\mathfrak{M}$ 的*标准部分*。模型含有非标准元素时，称为*非标准*模型。
:::

::: lean def:pa-standard-element
:::

::: proposition prop:pa-standard-initial (标准部分是一个起始段)
设 $\mathfrak{M} \models \mathsf{PA}$。

1. 映射$n \mapsto \bar{n}^{\mathfrak{M}}$是单射的，并保持$0$、$S$、$+$、$\cdot$和$<$。
2. 若$b < \bar{n}^{\mathfrak{M}}$，则$b$为标准的。每个非标准元素位于每个标准元素之上。
3. $\mathfrak{M} \cong \mathfrak{N}$ 当且仅当 $\mathfrak{M}$ 不是非标准的。
:::

::: proof
第1部分要证的是@prop:pa-numerals。在第2部分中，由@prop:pa-numerals的第3部分可知，$b$是$\bar{0}, \dots, \overline{n - 1}$的一个值。如果$c$是非标准的，并且$n \in \mathbb{N}$，那么$c \neq \bar{n}^{\mathfrak{M}}$，而$c < \bar{n}^{\mathfrak{M}}$会使$c$变成标准元素。因此由@prop:pa-order的第2部分得$\bar{n}^{\mathfrak{M}} < c$。第3部分：如果每个元素都是标准的，那么第1部分中的映射是满射，因而是同构。如果$h \colon \mathfrak{N} \to \mathfrak{M}$是同构，那么对$n$作归纳可得$h(n) = \bar{n}^{\mathfrak{M}}$，因此每个元素都是标准的。
:::

所以，$\mathsf{PA}$的一个模型以$\mathbb{N}$的一个副本开头；它若有非标准元素，这些元素都在这个副本之上。由紧致性，它们确实存在。

::: theorem thm:pa-nonstandard-exists (非标准模型存在)
设$T$是$\mathcal{L}_A$语言中在$\mathfrak{N}$中为真的句子集合，例如$\mathsf{PA}$或$\operatorname{Th}(\mathfrak{N})$。则$T$有一个可数的非标准模型。
:::

::: proof
这是用$T$代替$\operatorname{Th}(\mathfrak{N})$的@prop:lsk-nonstandard-n的证明。加上一个常数$c$，并令$T' = T \cup \{ \bar{n} < c : n \in \mathbb{N} \}$。$T'$的一个有限部分仅在$n \leq m$处提及$\bar{n} < c$，而$\mathfrak{N}$与$c = m + 1$是它的模型。由@thm:lsk-compactness和@cor:henk-countable-model可知，$T'$有一个可数模型。在该模型中，$c$位于每个标准元素之上，因此它是非标准的。
:::

::: lean thm:pa-nonstandard-exists
:::

## 块

固定$\mathsf{PA}$的一个非标准模型$\mathfrak{M}$。非标准元素$c$位于$\bar{n}$之上，因此由 Q8 和@prop:pa-add-commutative，存在元素$d$使$c = d + \bar{n}$成立，并且由消去律可知这个元素是唯一的。把$d$记作$c - \bar{n}$。如果对某个$n \in \mathbb{N}$，$b = a + \bar{n}$或$a = b + \bar{n}$成立，就记作$a \sim b$：这两个元素相距有限步。$\sim$的等价类称为$\mathfrak{M}$的*块*。

::: lemma lem:pa-blocks (块)
设$\mathfrak{M}$是$\mathsf{PA}$的一个非标准模型。

1. $\sim$是一个等价关系，标准部分是其一个类。
2. 设$c$为非标准的。映射$k \mapsto c + \bar{k}$（其中$k \geq 0$）和映射$k \mapsto c - \overline{(-k)}$（其中$k < 0$）合起来，是从$(\mathbb{Z}, <)$到$c$所在块的序同构。
3. 若$a < b$和$a \not\sim b$，则$a' < b'$对每个$a' \sim a$和每个$b' \sim b$成立。
:::

::: proof
1. $a = a + \bar{0}$的定义是对称的，且$(a + \bar{m}) + \bar{n} = a + \overline{m + n}$由结合律和@prop:pa-numerals得出。标准元素是$0 + \bar{n}$。
2. 该映射保持顺序，依据 @prop:pa-order 的第5部分。每个 $b \sim c$ 都是 $c + \bar{n}$ 或 $c - \bar{n}$，因此该映射是满射的。根据 @prop:pa-order 的第3部分，不存在严格位于 $c + \bar{k}$ 和 $c + \overline{k + 1} = S(c + \bar{k})$ 之间的元素。
3. 首先，对每个$n$，$a + \bar{n} < b$。否则$a < b \leq a + \bar{n}$，于是对某个$S(z) \leq \bar{n}$有$b = a + S(z)$。此时由@prop:pa-standard-initial可知$S(z)$是标准的，并且$a \sim b$。现在对某个$m$和$n$，有$a' \leq a + \bar{m}$和$b' \geq b - \bar{n}$，其中$b$是非标准的，因为它位于另一个块中的$a$之上。如果$b - \bar{n} \leq a + \bar{m}$，那么$b \leq a + \overline{m + n}$，而这已被排除。所以$a' \leq a + \bar{m} < b - \bar{n} \leq b'$。
:::

依第3部分，这些块是有序的：当一个块的所有元素都位于另一个块之下时，该块位于其下方。标准部分是最小的块。@fig:pa-z-blocks展示了一个非标准元素及其周围的两个块。

::: figure fig:pa-z-blocks {fig=f2-pa-z-blocks width=0.95}
非标准模型的三个块。$c$所在的块包含$\dots, c - 1, c, c + 1, \dots$，它是$\mathbb{Z}$的一个副本。其下方是$d$所在的块，其中有$c = d + d$或$c = d + d + 1$；其上方是$c + c$所在的块。任意两个块之间都有无穷多个块。
:::

## 序类型

在$\mathbb{Q} \times \mathbb{Z}$上规定顺序：当$p < p'$，或当$p = p'$且$k < k'$时，$(p, k) < (p', k')$。其中每个有理数对应一个$\mathbb{Z}$的副本，这些副本按$\mathbb{Q}$的顺序排列。$\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$的顺序是$\mathbb{N}$在最前，$\mathbb{Q} \times \mathbb{Z}$在它之上。

::: theorem thm:pa-order-type (可数非标准模型的序型)
设$\mathfrak{M}$是$\mathsf{PA}$的一个可数非标准模型。则$(M, <^{\mathfrak{M}})$与$\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$同构。
:::

::: proof
设$B$为除标准部分外的所有块的集合，按上述方式排序。它是可数且非空的。我们证明它是一个无端点的稠密序。

*没有最小的块。* 设$c$为非标准的。由@prop:pa-division，对某个$d$有$c = d + d$或$c = d + d + \bar{1}$。于是$d$是非标准的，因为标准元素的和是标准的。如果$d \sim c$，那么对某个$n$有$c = d + \bar{n}$，消去后得$d = \bar{n}$或$d + \bar{1} = \bar{n}$。这两种情况都使$d$成为标准的。所以$d$所在的块位于$c$所在的块之下。

*没有最大的块。* 如果$c + c = c + \bar{n}$，那么由消去律得$c = \bar{n}$。所以$c + c \not\sim c$，并且$c + c$所在的块位于$c$所在的块之上。

*稠密性。* 设$a < b$位于不同的非标准块中，并且设$b = a + e$。由于$a \not\sim b$，$e$是非标准的。把$e = f + f$或$e = f + f + \bar{1}$写出来，并设$d = a + f$。像第一步那样，$f$是非标准的。现在$d = a + f$，并且$b = d + f$或$b = d + f + \bar{1}$。所以$d$比$a$高出非标准的一段，比$b$低出非标准的一段，它所在的块严格位于这两个块之间。

由康托尔定理（@thm:dfn-cantor），存在同构$g \colon (\mathbb{Q}, <) \to B$。对每个$p \in \mathbb{Q}$，在块$g(p)$中选一个元素$c_p$。把$n \in \mathbb{N}$映到$\bar{n}^{\mathfrak{M}}$，把$(p, k)$映到$g(p)$中由@lem:pa-blocks第2部分（取$c = c_p$）给出的元素。这个映射是双射，因为每个元素恰好属于一个块。它在每个块内保持顺序，这由@lem:pa-blocks保证；它在块与块之间保持顺序，这由$g$的选取保证。
:::

这个证明使用$\mathsf{PA}$时，只用到加法法则、顺序和除以$\bar{2}$。对于不可数模型，这些块仍然组成一个没有端点的稠密序，但它不再是$\mathbb{Q}$的副本。

::: check chk:pa-nonstandard
1. 设$c$为非标准的。证明$c - \bar{1}$为非标准的。是否存在最小的非标准元素？
2. 在@thm:pa-order-type的证明中，为何两个标准元素的和仍是标准元素？
3. 设$c$为非标准的。$c$和$c \cdot c$位于同一个块中吗？
:::
