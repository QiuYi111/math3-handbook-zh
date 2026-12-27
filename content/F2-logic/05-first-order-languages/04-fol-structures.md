---
title: 结构
---

语言是一张符号表。结构赋予这些符号意义。结构有一个对象集合，供变量在其上取值，并为每个符号指定一个元素、一个函数或一个关系。本节定义结构，并给出本章其余部分要用到的例子。

## 语言的结构

::: definition def:fol-structure (结构)
设 $\mathcal{L}$ 为一种语言。一个 $\mathcal{L}$-**结构** $\mathfrak{A}$ 包括：

1. 一个非空集合$A$，即$\mathfrak{A}$的全域；
2. 对$\mathcal{L}$的每个常量符号$c$，一个元素$c^{\mathfrak{A}} \in A$；
3. 对$\mathcal{L}$的每个$n$元函数符号$f$，一个函数$f^{\mathfrak{A}} \colon A^n \to A$；
4. 对$\mathcal{L}$的每个$n$元关系符号$R$，一个关系$R^{\mathfrak{A}} \subseteq A^n$。

元素$c^{\mathfrak{A}}$、函数$f^{\mathfrak{A}}$和关系$R^{\mathfrak{A}}$分别是$c$、$f$和$R$在$\mathfrak{A}$中的*解释*。
:::

::: lean def:fol-structure
:::

这里$A^n$是$n$个$A$的笛卡尔积（@def:cartesian-product）。函数$A^n \to A$是@def:function中的函数；$R^{\mathfrak{A}} \subseteq A^n$是F1（@def:relation）中一个$n$元的关系。我们用花体字母$\mathfrak{A}$、$\mathfrak{B}$和$\mathfrak{N}$表示结构，用拉丁字母$A$、$B$和$N$表示其论域。如果语言是有限的，我们会把结构写成元组，如$\mathfrak{A} = (A, c^{\mathfrak{A}}, f^{\mathfrak{A}}, R^{\mathfrak{A}})$所示，并且常常用函数或关系的常用名称代替$f^{\mathfrak{A}}$或$R^{\mathfrak{A}}$。

定义中有两个选择。第一，论域非空。每个结构中都有一个元素，因此句子$\exists x \, (x = x)$在每个结构中都为真，而@lem:fol-prenex-rules需要这一条件。第二，$=$没有解释。等号是逻辑符号，在每个结构中表示元素的相等。

## 示例

::: example ex:fol-structures (结构)
1. *算术标准模型*$\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$是$\mathcal{L}_{\mathrm{ar}}$-结构，其论域是$\mathbb{N}$，其中$0^{\mathfrak{N}}$是数$0$，$S^{\mathfrak{N}}(n) = n + 1$，$+$、$\cdot$和$<$具有其通常的含义。
2. 对于语言$\{0, 1, +, \cdot\}$，结构$\mathbb{Z}_5$的论域是模$5$的剩余类$\{0, 1, 2, 3, 4\}$，带有模$5$的加法和乘法，如F1第6.5节和第9章所述。结构$\mathbb{Z}_6$相同，只是模数为$6$。
3. 对于语言$\{<\}$，结构$(\mathbb{N}, <)$、$(\mathbb{Z}, <)$、$(\mathbb{Q}, <)$、$(\mathbb{R}, <)$和$(\{0, 1, 2, 3\}, <)$将$<$解释为通常的顺序。结构$(\{1, 2, \dots, 6\}, \mid)$将$<$解释为“整除”关系。
4. 对于语言$\{E\}$，结构是集合$G$配上一个关系$E^{\mathfrak{G}} \subseteq G^2$：一个有向图，当$(a, b) \in E^{\mathfrak{G}}$时，存在从$a$指向$b$的边。结构$\mathfrak{G}$的@fig:fol-digraph-structure具有宇宙$\{a, b, c, d\}$以及边$(a, b)$、$(b, c)$、$(c, a)$和$(d, a)$。
5. 对于语言$\{c, f, R\}$，结构$\mathfrak{A}$的@fig:fol-structure-tables具有宇宙$\{0, 1, 2, 3\}$，带有$c^{\mathfrak{A}} = 0$，函数$f^{\mathfrak{A}}$带有$0 \mapsto 1$，$1 \mapsto 2$，$2 \mapsto 3$和$3 \mapsto 1$，以及
$$
R^{\mathfrak{A}} = \{(0, 1), (0, 3), (1, 2), (2, 2), (2, 3), (3, 1)\} .
$$
:::

::: figure fig:fol-structure-tables {fig=f2-fol-structure-tables width=0.95}
语言$\{c, f, R\}$的结构$\mathfrak{A}$由表格给出。常量$c^{\mathfrak{A}}$是一个元素；函数$f^{\mathfrak{A}}$是一张只有一行的表；关系$R^{\mathfrak{A}}$是一张表，当$(a, b) \in R^{\mathfrak{A}}$时，第$a$行第$b$列记作$1$。右侧把同样的数据画成图：实线箭头表示$R^{\mathfrak{A}}$，虚线箭头表示$f^{\mathfrak{A}}$。
:::

::: figure fig:fol-digraph-structure {fig=f2-fol-digraph-structure width=0.7}
语言$\{E\}$的结构$\mathfrak{G}$，其论域为$\{a, b, c, d\}$，有四条边。只含一个二元关系符号的结构就是一个有向图，而有向图就是语言$\{E\}$的结构。
:::

一个有限结构是一份有限的数据。如果$A$有$n$个元素，那么集合$A$上语言$\{c, f, R\}$的结构要从$n$个元素中为$c$选一个，从$n^n$个函数中为$f$选一个，并从$2^{n^2}$个关系中为$R$选一个。所以这样的结构共有$n \cdot n^n \cdot 2^{n^2}$个，对于$n = 4$，这个数是$67\,108\,864$。许多这样的结构只是元素名称不同；@sec:fol-isomorphism把它们按同构来计数。

## 一个集合，多种结构

结构不只是它的论域。集合$\{0, 1, 2, 3\}$上的序结构是$(\{0, 1, 2, 3\}, <)$，还有语言$\{c, f, R\}$的结构$\mathfrak{A}$，以及语言$\{<\}$的$2^{16}$个结构，每个结构对应集合上的一个关系。同一个语言还可以有许多种不同的结构：序语言$\{<\}$既有$(\mathbb{Q}, <)$，也有$(\{1, \dots, 6\}, \mid)$，还可以把每个有向图看作它的结构，只需用$<$代替$E$。语言中的句子可以对所有这些结构作陈述，而@sec:fol-satisfaction定义了句子在其中每一个结构中是否为真。

语言$\mathcal{L}'$的结构会给每个更小的语言$\mathcal{L} \subseteq \mathcal{L}'$一个结构：保留论域和$\mathcal{L}$中符号的解释，其余的一概不管。这叫作结构到$\mathcal{L}$的*约化*。例如，$(\mathbb{N}, <)$是$\mathfrak{N}$到$\{<\}$的约化。反过来，也可以用新符号的解释来扩展结构。第7章用新的常量符号扩展结构，每个元素对应一个。

在包 examples/F2/fol 中，类型`Structure`存储一个有限结构，其论域为$\{0, 1, \dots, n - 1\}$。它有大小$n$，把函数符号和关系符号映到作用于元素列表的 Go 函数上；常量符号是零元函数符号。测试用这种方式构建了$\mathbb{Z}_5$、结构$\mathfrak{A}$、图$\mathfrak{G}$，以及四个元素上的序。

::: check chk:fol-structures
1. 在$\mathfrak{A}$中计算$f^{\mathfrak{A}}(f^{\mathfrak{A}}(c^{\mathfrak{A}}))$，并列出满足$(b, 2) \in R^{\mathfrak{A}}$的元素$b$。
2. 语言$\{<\}$中论域为$\{0, 1, 2\}$的结构有多少个？其中有多少个把$<$解释为严格全序？
3. 语言$\{c, f, R\}$有论域为$\varnothing$的结构吗？论域只有一个元素时呢？
:::
