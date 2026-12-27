---
title: 无穷公理与替换公理
---

由第1.3节和第1.4节的公理从$\emptyset$得到的每个集合都是有限的。配对、并集和幂集都把有限集变成有限集，分离公理则使集合变小。因此，这些公理都不能给出无限集合，第1.7节也说明了它们做不到这一点。本节增加两条公理。无穷公理给出一个无限集合。替换公理给出一个集合在任意由公式定义的函数下的像。

## 归纳集与无穷

对一个集合$x$，令$S(x) = x \cup \{x\}$，即$x$的*后继*。由配对公理和并集公理可知它也是一个集合。从$\emptyset$出发，取后继得到
$$ \emptyset, \quad S(\emptyset) = \{\emptyset\}, \quad S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}, \quad \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}, \quad \dots $$
这些集合分别有$0, 1, 2, 3, \dots$个元素。第二章把它们作为自然数$0, 1, 2, 3, \dots$，满足$n + 1 = S(n)$。

::: definition def:zfc-inductive (归纳集)
一个集合$I$是**归纳集**，如果$\emptyset \in I$，并且对每个$x \in I$，都有$S(x) \in I$。
:::

::: lean def:zfc-inductive
:::

一个归纳集包含$\emptyset$，$S(\emptyset)$，$S(S(\emptyset))$，依此类推。这些集合都不同（@exr:zfc-successors-differ），因此一个归纳集是无限的。到目前为止的公理中，并没有说明这样的集合存在。

::: definition def:zfc-infinity (无穷公理)
**无穷公理**指出：存在一个归纳集：
$$ \exists I \, \bigl( \emptyset \in I \wedge \forall x \, (x \in I \to S(x) \in I) \bigr) . $$
:::

::: lean def:zfc-infinity
:::

在公式中，$\emptyset \in I$代表$\exists e \, (e \in I \wedge \forall z \, \neg (z \in e))$，$S(x) \in I$代表同类的一个公式。归纳集可以含有比$\emptyset, S(\emptyset), \dots$这些集合更多的元素。最小的归纳集没有其他元素。它是所有归纳集的交集，由@prop:zfc-intersection-set可知这是一个集合：取一个归纳集$I$，并令
$$ \omega = \{x \in I : x \in J \text{ for each inductive set } J\} . $$
第二章证明了$\omega$是归纳集，它包含于每个归纳集，并且它是F1中的集合$\mathbb{N}$，带有归纳原理。这里我们只需要它的存在性。

## 替换

设$A$为一个集合，$F$为一个类函数，由公式$\psi(x, y)$给出，使得对每个$x \in A$，恰有一个$y$满足$\psi(x, y)$。我们用$F(x)$表示这个$y$。像$F[A] = \{F(x) : x \in A\}$是否是一个集合？到目前为止的公理并未说明这一点。分离公理需要一个包含所有值$F(x)$的集合，而目前没有任何东西能提供这样的集合。

::: definition def:zfc-replacement (替换公理方案)
**替换公理模式**对每个公式$\psi(x, y, p_1, \dots, p_k)$都有一条公理，其中$B$不是自由变元。它说：对所有$p_1, \dots, p_k$和$A$，如果每个$x \in A$都恰好有一个$y$满足$\psi(x, y, p_1, \dots, p_k)$，那么存在一个集合$B$，它包含每个$x \in A$对应的这个$y$。
:::

::: lean def:zfc-replacement
:::

再结合分离公理，$B$就给出像$F[A] = \{y \in B : \exists x \in A \; \psi(x, y)\}$。所以替换公理说的是：一个集合在类函数下的像是集合。你把$A$中的每个元素$x$换成$F(x)$，结果仍然是一个集合。@fig:zfc-replacement画出了这个情形。

::: figure fig:zfc-replacement {fig=f3-zfc-replacement width=0.9}
替换。一个类函数$F$，由公式给出，将左边集合$A$中的每一个元素映射到右边类$\mathbf{V}$中的一个集合。这些值构成集合$F[A]$，用边界表示。$A$中的两个元素可能有相同的值，因此$F[A]$的元素个数可能少于$A$，但绝不会更多。
:::

::: example ex:zfc-replacement-tower (一个需要替换公理的集合)
设$F(0) = \omega$，并且对每个$n \in \omega$，有$F(n + 1) = \mathcal{P}(F(n))$。由替换公理，像$\{\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots\}$是集合，它的并集是一个比每个$\mathcal{P}^n(\omega)$都大的集合。要用替换公理，我们需要一个公式$\psi(n, y)$，它表示“$y = F(n)$”。第二章用递归定理来表述：$y = F(n)$当且仅当存在一个函数$f$，其定义域为$S(n)$，满足$f(0) = \omega$，并且对每个$k < n$有$f(k + 1) = \mathcal{P}(f(k))$，以及$f(n) = y$。没有替换公理，策梅洛公理不能证明这个集合存在（@exr:zfc-fraenkel）。
:::

替换是ZFC中字母F所代表的公理，它也包含了两个更早的公理。

::: proposition prop:zfc-replacement-separation (分离与替换)
每一个分离公理都可由替换公理和$\emptyset$的存在推出。
:::

::: proof
设$A$为一个集合，$\varphi(x)$为一个公式。若不存在$x \in A$满足$\varphi$，则$\{x \in A : \varphi(x)\} = \emptyset$。否则，固定$a \in A$使得$\varphi(a)$成立，并令
$$ \psi(x, y) \;=\; (\varphi(x) \wedge y = x) \vee (\neg \varphi(x) \wedge y = a) . $$
对每一个$x \in A$，都恰有一个这样的$y$：当$\varphi(x)$成立时，是集合$x$本身；否则是$a$。因此，$\psi$定义了一个从$A$到自身的类函数$F$。其像集$F[A]$包含每个满足$\varphi(x)$的$x \in A$，以及值$a$，该值也满足$\varphi$。它不包含其他元素。所以$F[A] = \{x \in A : \varphi(x)\}$，且由替换公理可知这是一个集合。
:::

::: lean prop:zfc-replacement-separation
:::

::: proposition prop:zfc-pairing-from-replacement (替换中的配对)
配对公理可由替换公理、幂集公理以及$\emptyset$的存在性推导得出。
:::

::: proof
集合$\mathcal{P}(\mathcal{P}(\emptyset)) = \{\emptyset, \{\emptyset\}\}$有两个元素。设$a$和$b$为集合，且$\psi(x, y)$是$(x = \emptyset \wedge y = a) \vee (x \ne \emptyset \wedge y = b)$。它定义了一个在$\{\emptyset, \{\emptyset\}\}$上的类函数，其值为$a$和$b$，因此由替换公理可知$\{a, b\}$是一个集合。
:::

::: lean prop:zfc-pairing-from-replacement
:::

分离与配对不再需要作为公理，因为我们已有替换公理。大多数书籍仍保留它们，因为它们使用方便，而且能展示理论中各个部分的作用。@fig:zfc-axiom-map显示了哪些公理能推出哪些结果。

::: figure fig:zfc-axiom-map {fig=f3-zfc-axiom-map width=0.9}
哪些公理证明哪些公理。从一组公理指向某条公理的箭头，表示这组公理证明了它。替换公理加空集证明分离公理，替换公理加幂集公理证明配对公理。分离公理加任意一个集合证明空集的存在。无穷公理和并集公理不能由其他公理推出。
:::

::: check chk:zfc-infinity-replacement
1. 写出$S(S(S(\emptyset)))$，并数一数它的元素个数。
2. 集合$\{\emptyset, \{\emptyset\}\}$是归纳集吗？理由是什么？
3. 设$F(x) = \{x\}$。$F[\{\emptyset, \{\emptyset\}\}]$是什么？这需要替换公理吗，还是配对公理和并集公理就够了？
:::
