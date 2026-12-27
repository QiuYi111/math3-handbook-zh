---
title: 配对、并集与幂集
---

分离公理只能得到更小的集合：它给出的每个集合都是你已有集合的子集。把它用在$\emptyset$上得不到新东西，因为$\emptyset$的每个子集都是$\emptyset$。要构造更大的集合，我们需要一些断言存在更大集合的公理。本节给出其中三条。借助它们，我们可以从$\emptyset$出发构造出集合$\{\emptyset\}$、$\{\emptyset, \{\emptyset\}\}$，以及所有能用花括号写出的有限集合。

## 配对

::: definition def:zfc-pairing (配对公理)
**配对公理**指出，对于任意集合$a$和$b$，存在一个集合，包含两者：
$$ \forall a \, \forall b \, \exists c \, (a \in c \wedge b \in c) . $$
:::

::: lean def:zfc-pairing
:::

公理给出某个集合$c$，其中含有$a$和$b$，可能还含有其他元素。然后分离公理从中分离出$\{x \in c : x = a \vee x = b\}$，它恰好含有元素$a$和$b$。由外延性可知它是唯一的，我们把它记作$\{a, b\}$，即$a$和$b$的*对*。当$a = b$时，我们得到$\{a, a\} = \{a\}$，即$a$的*单元素集*。

许多书籍将公理表述为“恰好”：存在一个集合，其元素恰好是$a$和$b$。公理的弱形式在模型中更容易验证，结合分离公理后可得到强形式。我们对并集和幂集也采用相同的模式。

::: example ex:zfc-first-sets (第一组集合)
由$\emptyset$，配对得$\{\emptyset\}$，然后得到$\{\{\emptyset\}\}$和$\{\emptyset, \{\emptyset\}\}$。这些集合都不同。集合$\emptyset$没有元素，集合$\{\emptyset\}$和$\{\{\emptyset\}\}$各有一个元素，且它们不同是因为$\emptyset \ne \{\emptyset\}$。集合$\{\emptyset, \{\emptyset\}\}$有两个元素。因此配对产生无限多个集合，但每个集合至多有两个元素。
:::

## 并集

::: definition def:zfc-union (并集公理)
**并集公理**指出，对每个集合$A$，都存在一个集合，它包含$A$的每个元素的每个元素：
$$ \forall A \, \exists U \, \forall Y \, \forall x \, \bigl( (x \in Y \wedge Y \in A) \to x \in U \bigr) . $$
:::

::: lean def:zfc-union
:::

由分离公理得到集合$\bigcup A = \{x \in U : \exists Y \in A \; x \in Y\}$，即$A$的*并集*。它的元素是$A$中各元素的元素。对于两个集合，$A \cup B = \bigcup \{A, B\}$。这是 F1 的并集，需要两条公理：配对公理构成$\{A, B\}$，并集公理把它展开。@fig:zfc-pairing-union把这两条公理都展示为树上的操作。

::: figure fig:zfc-pairing-union {fig=f3-zfc-pairing-union width=0.95}
把集合画成树：一个节点的子节点就是它的元素。左图：对$\{a, b\}$，它是一个新的根节点，下面是$a$和$b$。右图：并集$\bigcup A$去掉了$A$的顶层。它的元素是$A$的根节点的孙节点；若某个元素出现在两个子节点下，只计一次。
:::

::: example ex:zfc-union-small (一个并集)
设 $A = \{\{1, 2\}, \{2, 3\}, \{4\}\}$。则 $\bigcup A = \{1, 2, 3, 4\}$。设 $B = \{\emptyset, \{\emptyset\}\}$。它的元素是 $\emptyset$，其中没有元素，以及 $\{\emptyset\}$，其元素是 $\emptyset$。所以 $\bigcup B = \{\emptyset\}$。另外，对每个集合 $a$，都有 $\bigcup \emptyset = \emptyset$ 和 $\bigcup \{a\} = a$。
:::

通过配对与并集，我们可以得到每一个可以列出的有限集合。集合$\{a, b, c\}$是$\{a, b\} \cup \{c\}$，而$\{a_1, \dots, a_n\}$是$\{a_1, \dots, a_{n-1}\} \cup \{a_n\}$。这是一种在元语言中的递归：对于你写出的每一个列表，公理都会给出相应的集合。第二章将自然数表示为集合，然后“对于每一个$n$”便成为理论内部的一个陈述。

## 幂集

::: definition def:zfc-power-set (幂集公理)
**幂集公理**指出，对每个集合$A$，都存在一个集合，该集合包含$A$的每一个子集：
$$ \forall A \, \exists P \, \forall x \, (x \subseteq A \to x \in P) . $$
:::

::: lean def:zfc-power-set
:::

由分离公理得到$\mathcal{P}(A) = \{x \in P : x \subseteq A\}$，它是$A$的*幂集*，其元素恰好是$A$的所有子集。由@thm:cantor-power-set可知，它比$A$更大：不存在从$A$到$\mathcal{P}(A)$的满射。因此，幂集公理是第一条只使集合的大小增大、而不只是使其元素个数增加的公理。

::: example ex:zfc-power-small (小集合的幂集)
$\mathcal{P}(\emptyset) = \{\emptyset\}$，因为$\emptyset$的唯一子集是$\emptyset$。那么$\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$和
$$ \mathcal{P}(\{\emptyset, \{\emptyset\}\}) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\} . $$
每一步从$A$到$\mathcal{P}(A)$，都把含$n$个元素的集合变为含$2^n$个元素的集合，所以元素个数依次是$0, 1, 2, 4, 16, 65536$，等等。第1.7节用程序来计算这些集合。
:::

幂集公理并不像看起来那么无害。它说$A$的所有子集构成一个集合，但没有说有哪些子集。当$A$有限时，我们可以把它们列出来。对于$A = \omega$（第1.5节中的自然数集），$\omega$的子集既包括我们能定义的所有集合，也包括许多我们无法定义的集合。关于$\mathcal{P}(\omega)$的问题，例如第8章的连续统假设，不能由这些公理判定。

## 乘积需要这些公理

F1 的乘积$A \times B$是一个有序对构成的集合。第2章把有序对$(a, b)$定义为集合$\{\{a\}, \{a, b\}\}$。若$a \in A$且$b \in B$，则$\{a\}$和$\{a, b\}$是$A \cup B$的子集，所以$(a, b)$是$\mathcal{P}(A \cup B)$的子集。因此，$A \times B$是从$\mathcal{P}(\mathcal{P}(A \cup B))$中分离出来的。本节和第1.3节的四条公理都用到了。

::: check chk:zfc-pairing-union
1. 计算$\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$和$\bigcup \bigcup \{\{\{\emptyset\}\}\}$。
2. 证明对每个集合$A$，都有$\bigcup \mathcal{P}(A) = A$。
3. 存在$\{a, b, c\}$使用了哪些公理？
:::
