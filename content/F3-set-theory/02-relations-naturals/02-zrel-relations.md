---
title: 乘积与关系作为集合
---

在F1中，笛卡尔积$A \times B$是所有满足$a \in A$且$b \in B$的有序对$(a, b)$组成的集合（@def:cartesian-product）。现在有序对是集合，所以我们必须问：这些有序对组成的整体是不是一个集合？第一章的公理都不能直接构造它。只要找出一个包含所有这些有序对的集合，分离公理就能把它切出来。幂集公理给出这样的集合。

## 积

::: proposition prop:zrel-product-set (积是一个集合)
对任意集合$A$和$B$，恰有一个集合，其元素是满足$a \in A$且$b \in B$的有序对$(a, b)$。
:::

::: proof
设 $a \in A$ 和 $b \in B$。那么 $\{a\}$ 和 $\{a, b\}$ 都是 $A \cup B$ 的子集，因此是 $\mathcal{P}(A \cup B)$ 的元素。所以 $(a, b) = \{\{a\}, \{a, b\}\}$ 是 $\mathcal{P}(A \cup B)$ 的子集，也是 $\mathcal{P}(\mathcal{P}(A \cup B))$ 的元素。用公式 $\exists a \in A \; \exists b \in B \; z = (a, b)$ 进行分离，从该集合中取出满足该公式的元素 $z$。由外延公理，这样的集合只有一个。
:::

::: lean prop:zrel-product-set
:::

::: definition def:zrel-product (乘积)
集合 $A$ 和集合 $B$ 的乘积是 @prop:zrel-product-set 的集合：
$$ A \times B = \{z \in \mathcal{P}(\mathcal{P}(A \cup B)) : \exists a \in A \; \exists b \in B \; z = (a, b)\} . $$
:::

::: lean def:zrel-product
:::

证明用了五个公理：得到$A \cup B$时用的配对公理和并集公理，两次幂集公理，一次分离公理，以及用于唯一性的外延公理。@fig:zrel-product-inside展示了一个小例子中各集合的大小。集合$\mathcal{P}(\mathcal{P}(A \cup B))$很大，乘积只占其中很小一部分。

::: figure fig:zrel-product-inside {fig=f3-zrel-product-inside width=0.95}
双重幂集中的乘积，取$A = \{a, b\}$和$B = \{c\}$。左图：$A \cup B = \{a, b, c\}$的八个子集，其中四个用强调色标出，它们成对出现。右图：$\mathcal{P}(\mathcal{P}(A \cup B))$有$2^8 = 256$个元素。分离公理只保留其中为有序对的两个$(a, c)$和$(b, c)$，去掉像$\{\{a\}\}$这样的集合，它是$(a, a)$，但$a \notin B$。
:::

::: example ex:zrel-product-small (一个小例子中的乘积)
设$A = \{0, 1\}$和$B = \{0\}$，其中$0 = \emptyset$和$1 = \{0\}$。则
$$ A \times B = \{(0, 0), (1, 0)\} = \{\{\{0\}\}, \{\{1\}, \{0, 1\}\}\} . $$
一个有$m$个元素的集合与一个有$n$个元素的集合的乘积有$mn$个元素，如F1（@prop:sets-product-size）所示。因为由@thm:zrel-pair，不同的$a$和$b$选择给出不同的有序对。
:::

## 关系

F1把$A \times B$的一个子集称为从$A$到$B$的关系（@def:relation）。在ZFC中，我们还希望不先指定$A$和$B$就能谈论关系，所以把任何由有序对组成的集合称为关系。

一个*关系*是一个集合$R$，其元素都是有序对。我们用$x \mathrel{R} y$表示$(x, y) \in R$。它的*定义域*和*值域*是
$$ \operatorname{dom} R = \{x : \exists y \; (x, y) \in R\}, \qquad \operatorname{ran} R = \{y : \exists x \; (x, y) \in R\} . $$

它们被写成类。它们是集合吗？分离需要一个包含它们的集合，并集公理给出了这样的集合。若$(x, y) \in R$，则$\{x, y\} \in (x, y)$，所以$\{x, y\} \in \bigcup R$，进而$x, y \in \bigcup \bigcup R$。因此
$$ \operatorname{dom} R = \{x \in \textstyle\bigcup \bigcup R : \exists y \; (x, y) \in R\}, $$
对$\operatorname{ran} R$也一样。两者都由分离公理成为集合，并且$R \subseteq \operatorname{dom} R \times \operatorname{ran} R$。

::: example ex:zrel-union-union (关系的并集)
设$R = \{(0, 1), (1, 2)\}$，其中$2 = \{0, 1\}$。数对的元素是$\{0\}$、$\{0, 1\}$、$\{1\}$和$\{1, 2\}$，所以
$$ \textstyle\bigcup R = \{\{0\}, \{0, 1\}, \{1\}, \{1, 2\}\}, \qquad \bigcup \bigcup R = \{0, 1, 2\} . $$
这里$\operatorname{dom} R = \{0, 1\}$，$\operatorname{ran} R = \{1, 2\}$，而$\bigcup \bigcup R$是它们的并集。这对每个关系都成立：第一个并集把数对展开成集合，第二个并集把集合$\{x\}$和$\{x, y\}$展开。
:::

## 关系的运算

F1对关系的运算以同样的方式得到集合。每个新的关系都是从我们已有的乘积中分离出来的。

- $R$的逆是$R^{-1} = \{(y, x) : (x, y) \in R\}$，是$\operatorname{ran} R \times \operatorname{dom} R$的一个子集。
- $R$ 与 $S$ 的复合是 $S \circ R = \{(x, z) : \exists y \; ((x, y) \in R \wedge (y, z) \in S)\}$，它是 $\operatorname{dom} R \times \operatorname{ran} S$ 的一个子集。
- $R$ 在集合 $C$ 上的限制是 $R \restriction C = \{(x, y) \in R : x \in C\}$，它是 $R$ 的一个子集。
- $C$ 在 $R$ 作用下的像为 $R[C] = \{y : \exists x \in C \; (x, y) \in R\}$，是 $\operatorname{ran} R$ 的一个子集。

每行里，花括号中的集合被写成一个类，其后的话命名一个包含这个集合的集合。从这个集合中分离，就得到作为集合的新关系。这是全章的通用方法：要证明一个汇集是集合，就找一个包含它的集合，再把它分出来。

## 等价关系与商集

集合$A$上的等价关系是一个关系$E \subseteq A \times A$，它具有自反性、对称性和传递性，正如F1第6章所述。由分离公理，$a \in A$的类是$[a] = \{x \in A : x \mathrel{E} a\}$，它是$A$的一个子集。商集是这些类构成的集合：
$$ A/E = \{X \in \mathcal{P}(A) : \exists a \in A \; X = [a]\} . $$
每一类都是$A$的一个子集，因此商集是从$\mathcal{P}(A)$中截取出来的。这一步是在第2.7节中构建$\mathbb{Z}$和$\mathbb{Q}$的步骤，所以F1（@def:quotient-set）的商集是ZF中的集合。

::: check chk:zrel-relations
1. 把$\{0, 1\} \times \{1\}$的元素列为库拉托夫斯基对。
2. 对于$R = \{(0, 1), (1, 1)\}$，计算$\bigcup R$、$\bigcup \bigcup R$、$\operatorname{dom} R$和$R^{-1}$。
3. 分离公理在哪个集合中为关系$R$找到$R \circ R$？
:::
