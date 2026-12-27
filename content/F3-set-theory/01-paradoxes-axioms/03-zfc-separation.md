---
title: 外延性、分离公理和空集
---

$\{1, 2\}$和$\{2, 1, 1\}$是同一个集合吗？在F1中答案是肯定的，因为集合由它的元素决定（@prop:extensionality）。在ZFC中，这是第一个公理。第二个公理是第1.1节中概括原理的安全形式。有了这两个公理，我们就得到空集、交集和差集，以及集合论的第一个定理：不存在包含所有集合的集合。

## 外延性

::: definition def:zfc-extensionality (外延公理)
**外延公理**说：具有相同元素的两个集合相等：
$$ \forall a \, \forall b \, \bigl( \forall x \, (x \in a \leftrightarrow x \in b) \to a = b \bigr) . $$
:::

::: lean def:zfc-extensionality
:::

反过来，相等的集合具有相同的元素，这是逻辑法则：相等的对象具有相同的性质。所以，集合由它的元素决定，其他都不重要：无论我们按什么顺序列出元素，也无论我们列出元素多少次。集合$\{1, 2\}$和$\{2, 1, 1\}$具有相同的元素，所以它们相等。

外延性是证明两个集合相等的工具。要证明$a = b$，就证明$a \subseteq b$和$b \subseteq a$。这是F1第4.2节的方法，现在它建立在一个公理之上。

## 分离公理

::: definition def:zfc-separation (分离公理模式)
对每个公式$\varphi(x, p_1, \dots, p_k)$，只要$b$在其中不是自由的，**分离公理模式**就有下面的公理：
$$ \forall p_1 \dots \forall p_k \, \forall A \, \exists b \, \forall x \, \bigl( x \in b \leftrightarrow (x \in A \wedge \varphi(x, p_1, \dots, p_k)) \bigr) . $$
:::

::: lean def:zfc-separation
:::

$\varphi$的公理说明：对每个集合$A$以及参数的每种取法，类$\{x \in A : \varphi(x)\}$都是集合。由外延性，这个集合是唯一的，我们记作$\{x \in A : \varphi(x)\}$。与朴素概括原理的区别在于集合$A$。分离公理并不构成具有某个性质的所有集合的集合，而是从你已有的集合中截出具有该性质的集合。@fig:zfc-separation展示了这一区别。

::: figure fig:zfc-separation {fig=f3-zfc-separation width=0.9}
左：分离。在给定集合 $A$ 中，满足 $\varphi$ 的元素构成集合 $\{x \in A : \varphi(x)\}$，用阴影表示。右：朴素公理从所有集合构成的类 $\mathbf{V}$ 中，取出具有性质 $\varphi$ 的集合。这个类没有边界，结果未必是集合。
:::

分离是一个模式：每个公式$\varphi$对应一条公理。一个有无穷多条公理的理论并无问题。证明是有限的，因此仅使用其中有限多条公理。

## 空集

分离需要一个集合作为起点。本书的逻辑假设至少存在一个对象，而第1.5节的无穷公理也给出了一个集合。因此，存在某个集合$A$。

::: proposition prop:zfc-empty-unique (空集)
存在一个且仅有一个不含任何元素的集合。
:::

::: proof
设$A$为一个集合。对公式$x \ne x$使用分离公理，得到集合$e = \{x \in A : x \ne x\}$存在。每个$x$都满足$x = x$，所以$e$没有元素。若$e'$是另一个没有元素的集合，则$e$与$e'$有相同的元素，由外延性得$e = e'$。
:::

::: lean prop:zfc-empty-unique
:::

我们用$\emptyset$表示这个集合。这个证明展示了一种常见的模式：一条公理给出具有某种性质的集合，外延性使这个集合唯一，于是我们可以给它命名。

## 交集与差集

对于集合$A$和$B$，由分离公理得
$$ A \cap B = \{x \in A : x \in B\}, \qquad A \setminus B = \{x \in A : x \notin B\} . $$
两者都是$A$的子集。并集$A \cup B$不是这种形式，因为它的元素不一定属于某个给定的集合。第1.4节由此得到并集，依据是并集公理。

分离公理也能给出非空集合族的交集。如果$\mathcal{F}$是一个集合，且$\mathcal{F} \ne \emptyset$，则它的交集是所有这样的集合构成的类：这些集合属于$\mathcal{F}$的每一个成员。

::: proposition prop:zfc-intersection-set (集合族的交集)
设$\mathcal{F}$为一个非空集合。则类$\bigcap \mathcal{F} = \{x : \forall F \in \mathcal{F} \; x \in F\}$是一个集合。
:::

::: proof
选取$A \in \mathcal{F}$。类中的每个$x$都属于$A$。所以该类等于$\{x \in A : \forall F \in \mathcal{F} \; x \in F\}$，由以$\mathcal{F}$为参数的分离公理可知它是一个集合。
:::

::: lean prop:zfc-intersection-set
:::

该证明对$\mathcal{F} = \emptyset$不成立。每个集合$x$都满足“对每一个$F \in \emptyset$，都有$x \in F$”，因此$\bigcap \emptyset$将是所有集合的类。根据下一个定理，这样的类不是集合。

## 不存在包含所有集合的集合。

::: theorem thm:zfc-no-universal-set (不存在所有集合的集合。)
对于每一个集合$A$，集合$\{x \in A : x \notin x\}$不是集合$A$的元素。因此，没有任何集合包含所有集合，且所有集合构成的类$\mathbf{V}$是一个真类。
:::

::: proof
设$r = \{x \in A : x \notin x\}$，由分离公理可知它是一个集合。假设$r \in A$。若$r \in r$，则$r$在$A$中，且满足$x \notin x$，因此$r \notin r$。若$r \notin r$，则$r$在$A$中，且满足$x \notin x$，因此$r \in r$。两种情形都不成立，所以$r \notin A$。若某个集合$U$包含所有集合，则$r = \{x \in U : x \notin x\}$将是$U$的元素，而证明的前一部分排除了这种情况。
:::

::: lean thm:zfc-no-universal-set
:::

这是罗素的论证，现在其中包含一个集合$A$。在朴素公理下，该论证导致矛盾。在分离公理下，它成为一个定理：每个集合都遗漏某个集合。这样，公理把第1.1节的每个悖论都转化为一个证明：某个类是真正的类。

::: example ex:zfc-separation-small (一个小例子)
设 $A = \{\emptyset, \{\emptyset\}\}$。它的两个元素都不是自身的元素，因此 $r = \{x \in A : x \notin x\} = A$。事实上 $A \notin A$，因为 $A$ 有两个元素，而它们都不是 $A$。定理对每个集合说的是同样的事：某个集合（这里就是$A$本身）不在$A$中。
:::

::: check chk:zfc-separation
1. 用外延性证明$\{a, a\} = \{a\}$，其中$\{a\}$是以$a$为唯一元素的集合。
2. 把$A \setminus (A \setminus B)$写成由$A$经分离得到的集合，并证明它等于$A \cap B$。
3. 设 $\mathcal{F} = \{\{1, 2, 3\}, \{2, 3, 4\}, \{3, 4, 5\}\}$。计算 $\bigcap \mathcal{F}$。
:::
