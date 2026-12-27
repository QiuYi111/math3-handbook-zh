---
title: 幂集与乘积
---

本节从已知集合构造两个新集合。第一个集合收集一个集合的所有子集。第二个集合收集由两个集合各取一个元素构成的有序对。这两个集合都比原来的集合大得多，我们来数它们的元素个数。

## 幂集

::: definition def:power-set (幂集)
集合$A$的**幂集**是$A$的所有子集组成的集合：
$$ \mathcal{P}(A) = \{S \mid S \subseteq A\} . $$
:::

所以$S \in \mathcal{P}(A)$和$S \subseteq A$意思相同。$\mathcal{P}(A)$的元素是集合。根据@prop:sets-subset-basics，空集和$A$总是其中的两个。

::: example ex:sets-small-power-sets (几个小的幂集)
$\mathcal{P}(\{1, 2\}) = \{\varnothing, \{1\}, \{2\}, \{1, 2\}\}$有4个元素。$\mathcal{P}(\{1\}) = \{\varnothing, \{1\}\}$有2个元素。$\mathcal{P}(\varnothing) = \{\varnothing\}$有1个元素：空集只有一个子集，就是它自己。而$\mathcal{P}(\{1, 2, 3\})$有8个元素
$$ \varnothing, \ \{1\}, \ \{2\}, \ \{3\}, \ \{1, 2\}, \ \{1, 3\}, \ \{2, 3\}, \ \{1, 2, 3\} . $$
:::

数字 1、2、4、8 表明存在一个规律，且这个规律成立。

::: proposition prop:sets-power-set-size (子集的个数)
如果有限集合$A$有$n$个元素，那么$\mathcal{P}(A)$有$2^n$个元素。
:::

::: proof
把$A = \{a_1, a_2, \dots, a_n\}$中的$a_i$写成互不相同的形式。要选出$A$的一个子集$S$，需要回答$n$个问题：$a_1$在$S$中吗？$a_2$在$S$中吗？依此类推，直到$a_n$。每个问题有两个答案：在或不在。所以共有$2 \cdot 2 \cdots 2 = 2^n$种答案列表。每种答案列表对应一个子集，即所有答案为“在”的$a_i$组成的集合。两种不同的答案列表对应不同的子集，因为它们在某个$a_i$上的答案不同，于是$a_i$在一个子集中而不在另一个子集中。每个子集都能由一种答案列表得到：就是它自己的答案列表。所以子集和答案列表一一对应，共有$2^n$个子集。
:::

::: lean prop:sets-power-set-size
:::

第七章给出一个不依赖学校所学计数法则的归纳法证明，且@exr:sets-power-set-induction为此做准备。@fig:power-set-cube展示了问题$n = 3$的答案列表，这些列表构成立方体的顶点。一个顶点$(x_1, x_2, x_3)$以$x_i = 1$表示“是”，以$x_i = 0$表示“否”，代表一个子集。

::: figure fig:power-set-cube {fig=f1-power-set-cube width=0.55}
$\{1, 2, 3\}$的八个子集是立方体的顶点。每个坐标表示一个元素是否在子集中：1表示在，0表示不在。一条边连接只差一个元素的两个子集，标记的路径依次加上1、2、3。
:::

## 有序对

一个集合没有顺序：$\{1, 2\} = \{2, 1\}$。很多时候顺序是重要的。平面中的点$(1, 2)$并不等于点$(2, 1)$。

::: definition def:sets-ordered-pair (有序对)
**有序对** $(a, b)$由一个第一项 $a$和一个第二项 $b$组成。当两个有序对的第一项相等且第二项也相等时，这两个有序对相等：
$$ (a, b) = (c, d) \quad\text{if and only if}\quad a = c \text{ and } b = d . $$
:::

所以$(1, 2) \neq (2, 1)$，而$\{1, 2\} = \{2, 1\}$。另外，$(1, 1)$是有两个相等项的有序对，而$\{1, 1\} = \{1\}$只有一个元素。同样地，有序三元组$(a, b, c)$有三项，长度为$n$的列表$(a_1, \dots, a_n)$按顺序有$n$项。

::: remark rem:sets-kuratowski
有序对可以用集合来构造。1921年，卡齐米日·库拉托夫斯基提出了$(a, b) = \{\{a\}, \{a, b\}\}$。这个集合能记住哪一项在前：$a$在它的两个元素中都出现，$b$只在其中一个中出现，除非$a = b$。按照这个定义，@def:sets-ordered-pair中的规则就成了一条定理，@exr:sets-kuratowski要求你证明它。本书只使用这条规则。
:::

## 笛卡尔积

::: definition def:cartesian-product (笛卡尔积)
两个集合$A$和$B$的**笛卡尔积**是所有这样的有序对组成的集合：第一项属于$A$，第二项属于$B$：
$$ A \times B = \{(a, b) \mid a \in A \text{ and } b \in B\} . $$
:::

这个名字纪念勒内·笛卡尔，他用一对数来描述平面中的每一个点。学校几何中的平面是$\mathbb{R} \times \mathbb{R}$，我们写作$\mathbb{R}^2$。同样地，$A \times A$是$A^2$，而$A_1 \times \dots \times A_n$是所有形如$(a_1, \dots, a_n)$的列表构成的集合，其中对每个$i$都有$a_i \in A_i$。

::: example ex:sets-small-product (两个小集合的乘积)
设$A = \{1, 2, 3\}$，$B = \{p, q\}$。那么
$$ A \times B = \{(1, p), (2, p), (3, p), (1, q), (2, q), (3, q)\}, $$
共有$3 \cdot 2 = 6$个元素。@fig:product-grid把它们画成点阵。乘积$B \times A$包含有序对$(p, 1)$、$(p, 2)$等。这些是不同的有序对，所以$A \times B \neq B \times A$。
:::

::: figure fig:product-grid {fig=f1-product-grid width=0.55}
乘积$\{1, 2, 3\} \times \{p, q\}$画成网格：横轴上是$A$的元素，纵轴上是$B$的元素，每一对对应一个点。阴影行包含第二项为$q$的有序对，即集合$A \times \{q\}$。
:::

::: proposition prop:sets-product-size (有序对的个数)
如果$A$有$m$个元素，且$B$有$n$个元素，那么$A \times B$有$mn$个元素：$\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$。
:::

::: proof
对于每一个$b \in B$，第二项为$b$的配对都是$(a, b)$与$a \in A$。这样的配对共有$m$个，对应每一个$a$，且它们互不相同，因为它们的第一项不同。对于$B$中两个不同的元素$b$和$b'$，$b$行与$b'$行没有共同的配对，因为它们的第二项不同。每一对$A \times B$都位于其第二项所对应的行中。因此，$A \times B$是$n$个互不相交的$m$对组成的行的并集，共有$mn$个元素。
:::

如果$A$或$B$为空，则根本没有配对：$A \times \varnothing = \varnothing \times B = \varnothing$。这与计数$m \cdot 0 = 0$一致。

::: check chk:sets-power-products
1. 列出$\mathcal{P}(\{a, b, c\})$中恰好有两个元素的子集。$\mathcal{P}(\mathcal{P}(\{1\}))$有多少个元素？
2. 列出$\{0, 1\} \times \{0, 1\}$中的所有元素。$\{0, 1\}^3$有多少个元素？
3. $(1, \{2\})$是$\{1, 2\} \times \mathcal{P}(\{2\})$的元素吗？
:::
