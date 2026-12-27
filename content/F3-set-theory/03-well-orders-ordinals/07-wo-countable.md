---
title: 可数序数
---

@fig:wo-opening中的序数都是可数的：每个都是可数集合上良序的序型。它们也都画在有理数区间$[0, 1]$内。这并非偶然。本节证明每个可数序数都是某个有理数良序集的序型，为一些较大的可数序数给出这样的集合，并命名第一个不可数序数。

序数称为*可数*的，如果它是F1意义下的可数集合（F1，第10.3节）：有限，或与$\mathbb{N}$等势。序数$n$、$\omega$、$\omega + 1$、$\omega \cdot 2$和$\omega^2$都是可数的。最后一个是$\mathbb{N} \times \mathbb{N}$的序型，由F1（@prop:card-product-countable），它是可数的。

## 有理数中的可数序

::: theorem thm:wo-countable-in-q (可数序嵌入ℚ)
设$(A, <)$是可数线性序。则存在递增映射$f : A \to \mathbb{Q}$。它的像是$\mathbb{Q}$的子集，与$A$同构。特别地，每个可数序数都是$\mathbb{Q}$的某个良序子集的序型，甚至是$\mathbb{Q} \cap (0, 1)$的某个良序子集的序型。
:::

::: proof
把$A$的元素列为$a_0, a_1, a_2, \dots$，不重复（若$A$有限，则为有限列表）。用$n$上的递归定义$f(a_n)$，使每一步$f$在$\{a_0, \dots, a_n\}$上都递增。令$f(a_0) = 0$。假设$f(a_0), \dots, f(a_{n-1})$已经定义。令$L$为$f(a_i)$中满足$i < n$且$a_i < a_n$的元素组成的集合，令$U$为$f(a_i)$中满足$i < n$且$a_i > a_n$的元素组成的集合。$L$的每个元素都在$U$的每个元素之下，因为$f$到目前为止是递增的。令
$$ f(a_n) = \begin{cases} (\max L + \min U)/2 & \text{if } L \text{ and } U \text{ are nonempty,} \\ \max L + 1 & \text{if only } L \text{ is nonempty,} \\ \min U - 1 & \text{if only } U \text{ is nonempty,} \\ 0 & \text{if } n = 0 . \end{cases} $$
于是$f(a_n)$在$L$的每个元素之上，在$U$的每个元素之下，所以$f$在$\{a_0, \dots, a_n\}$上递增。因此$f$在$A$上递增。为了落在$(0, 1)$中，先用$x \mapsto \tfrac{1}{2} + \tfrac{x}{2(1 + |x|)}$这个递增映射接在$f$之后，它把$\mathbb{Q}$映入$\mathbb{Q} \cap (0, 1)$。
:::

::: lean thm:wo-countable-in-q
:::

证明只用到$\mathbb{Q}$的一个性质：两个有理数之间还有第三个有理数，并且没有最小或最大的有理数。除$A$的列表外，证明不做任何选择，因为每个值都由公式给出。这是康托尔“来回”论证的一半，该论证证明每个非空、可数、稠密、无端点的线性序都与$\mathbb{Q}$同构（@exr:wo-embed-in-q）。

反过来并不费力：$\mathbb{Q}$的子集是可数的，因为$\mathbb{Q}$是可数的。所以，可数序数恰好是$\mathbb{Q}$的良序子集的序型。用$\mathbb{R}$代替$\mathbb{Q}$也一样成立：$\mathbb{R}$的良序子集可数，尽管$\mathbb{R}$不可数（@exr:wo-real-countable）。

## 大可数序数的图示

@thm:wo-countable-in-q的证明给出了一个有理数集合，但没有给出图。对于@fig:wo-opening中的序数，我们可以做得更好，用一条规则来放置这些点。

*序数$\omega$。* 把$n$放在$1 - 2^{-n}$处。点$0, \tfrac{1}{2}, \tfrac{3}{4}, \tfrac{7}{8}, \dots$向1攀升，但永远达不到1。

*序数$\omega^2$。* 把$[0, 1)$切成若干块$I_j = [1 - 2^{-j}, 1 - 2^{-(j+1)})$，其中$j = 0, 1, 2, \dots$。每块是长度为$2^{-(j+1)}$的半开区间。在$I_j$中放入缩小后的$\omega$的一个副本，如上所述。$I_j$中的副本在$I_{j+1}$中的副本之前，所以顺序是$\mathbb{N} \times \mathbb{N}$上的字典序，序型为$\omega^2$。@fig:wo-omega-squared-q画出了最前面的几个副本。

::: figure fig:wo-omega-squared-q {fig=f3-wo-omega-squared-q width=0.95}
序数$\omega^2$画成有理数集。一个缩放后的$\omega$副本填满$[0, \tfrac{1}{2})$，并向$\tfrac{1}{2}$聚集；下一个副本填满$[\tfrac{1}{2}, \tfrac{3}{4})$，依此类推。这些副本向1聚集，而1不在这个集合中。
:::

*序数 $\omega^n$。* 同样的步骤再做一次，得到 $\omega^3$：在每一块 $I_j$ 中放入一份 $\omega^2$ 的集合副本。对 $n$ 作归纳可知，存在一个有有理数集 $Q_n \subseteq [0, 1)$，其类型为 $\omega^n$，其中 $\omega^n$ 表示 $\mathbb{N}^n$ 在字典序中的类型。

*序数$\omega^\omega$。* 对每一个$j$，把$Q_j$按比例缩小后的一份副本放入区域$I_j$。这样得到：先是一份$\omega^0 = 1$的副本，然后是一份$\omega^1$的副本，再是一份$\omega^2$的副本，依此类推，一个接一个。它的类型称为$\omega^\omega$。如第五章所示，它是大于所有$\omega^n$的最小序数。

*序数$\varepsilon_0$。* 第五章为每个序数$\alpha$定义了$\omega^\alpha$。$\omega$个$\omega^\alpha$依次排列的类型是$\omega^{\alpha + 1}$，与上节相同。极限步骤则是把各块一个接一个叠放，就像$\omega^\omega$的情况那样。这样就得到序数$\omega^{\omega^\omega}$，然后是$\omega^{\omega^{\omega^\omega}}$，依此类推。大于所有这些序数的最小序数称为$\varepsilon_0$。第五章说明，它是最小的满足$\omega^\varepsilon = \varepsilon$的序数$\varepsilon$，并且是可数的。所以由@thm:wo-countable-in-q可知，它也是某个有理数集的类型。它就是第五章古德斯坦定理背后的那个序数。

这些集合都是由简单规则给出的有理数集，并且都是良序的。它们之间的序型增长得很快，但都是可数的，并且都包含在$[0, 1)$中。

## 第一个不可数序数

所有序数都是可数的吗？并非如此。可数序数是$\mathbb{N}$的某个子集上的良序的类型，而$\mathbb{N}$的子集上的良序构成一个集合$\mathcal{W}$，它是$\mathcal{P}(\mathbb{N} \times \mathbb{N})$的子集。由替换公理，$\mathcal{W}$中元素的序型构成一个集合。
$$ \omega_1 = \{\operatorname{type}(R) : R \in \mathcal{W}\} , $$
……即所有可数序数构成的集合。它是传递的，因为可数序数的元素是它的子集，所以也可数。由@prop:wo-sup可知它是一个序数。如果$\omega_1$可数，那么$\omega_1 \in \omega_1$，但这是假的。所以$\omega_1$是最小的不可数序数：比它小的序数都是它的元素，因而都是可数的。

这个论证不用选择公理。第六章对任意集合代替$\mathbb{N}$的情形也这样论证，称为哈托格斯定理，并在那里把序数$\omega_1$用作第一个不可数基数。

::: pitfall
由@exr:wo-real-countable可知，序数$\omega_1$不是$\mathbb{Q}$或$\mathbb{R}$的任何子集的类型。所以本节把序数画成$[0, 1)$中的一排点，这种方法到$\omega_1$为止。把$\omega_1$画成一条直线，必须用不可数多个点，并且每个点的左边只有可数多个点。
:::

::: check chk:wo-countable
1. 对按$3, 0, 1, 4, 2$列出的顺序$\mathbb{N}$，给出@thm:wo-countable-in-q证明中的前五个值$f(a_0), \dots, f(a_4)$。
2. 在$\omega^2$的集合中，哪个有理数代表点$(2, 1)$？
3. $\omega + 5$是$\omega_1$的元素吗？$\omega_1$是$\omega_1 + 1$的元素吗？
:::
