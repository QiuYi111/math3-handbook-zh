---
title: 函数作为集合
---

F1把函数$f \colon A \to B$描述为一种规则：它给$A$的每个元素恰好指定$B$中的一个元素（@def:function），并把该规则的图像画成一组有序对。在ZFC中，除了集合没有别的规则，所以函数就是它的图像。这不会丢失信息：图像相同的两个函数在每个点上取值相同，因此在F1中它们也是同一个函数。

::: definition def:zrel-function (函数)
一个*函数*是关系$f$，它满足：对每个$x \in \operatorname{dom} f$，恰好有一个$y$使$(x, y) \in f$成立。我们用$f(x)$表示这个$y$。从$A$到$B$的函数写作$f \colon A \to B$，它是一个函数$f$，满足$\operatorname{dom} f = A$且$\operatorname{ran} f \subseteq B$。
:::

::: lean def:zrel-function
:::

该条件是说，在$f$的数对中，没有两个的第一个坐标相同而第二个坐标不同。@fig:zrel-function-graph用一个小函数说明了这一点：在$A \times B$的网格中，每一列恰好有$f$中的一个点。

::: figure fig:zrel-function-graph {fig=f3-zrel-function-graph width=0.9}
函数是一组数对。左图：函数$f \colon \{1, 2, 3\} \to \{x, y\}$满足$f(1) = x$、$f(2) = y$和$f(3) = x$，用箭头表示。右图：同一函数表示为集合$f = \{(1, x), (2, y), (3, x)\}$，它是$A \times B$的六个点中的三个。每一列恰好有一个实心点，这正是@def:zrel-function的条件。
:::

集合$f$确定了定义域$A$，但没有确定陪域$B$：上面的函数也可以看作从$\{1, 2, 3\}$到$\{x, y, z\}$的函数。当陪域重要时，例如要说明$f$是满射，我们把它和函数一起写出，如“$f \colon A \to B$是满射”。

两个函数$f$和$g$作为集合相等时就相等。由外延公理，当它们定义域相同，且对定义域中每个$x$都有$f(x) = g(x)$时，它们相等。若$f$和$g$是函数，则复合$g \circ f$、双射的逆以及第2.2节的限制$f \restriction C$都是函数，其值与F1相同。

## 所有函数的集合

::: proposition prop:zrel-functions-set (从集合A到集合B的函数构成一个集合)
对任意集合$A$和$B$，恰好存在一个集合$B^A$，它的元素是从$A$到$B$的函数。
:::

::: proof
每个函数$f \colon A \to B$是一组数对$(x, y)$，满足$x \in A$和$y \in B$，所以$f \subseteq A \times B$且$f \in \mathcal{P}(A \times B)$。“$f$是从$A$到$B$的函数”是一个含参数$A$和$B$的公式。分离公理给出
$$ B^A = \{f \in \mathcal{P}(A \times B) : f \text{ is a function from } A \text{ to } B\} . $$
外延公理保证唯一性。
:::

::: lean prop:zrel-functions-set
:::

::: example ex:zrel-small-exponents (小型的函数集合)
1. 设 $A = B = \{0, 1\}$。从 $A$ 到 $B$ 有四个函数：$\{(0, 0), (1, 0)\}$、$\{(0, 0), (1, 1)\}$、$\{(0, 1), (1, 0)\}$ 和 $\{(0, 1), (1, 1)\}$。因此 $B^A$ 有 $2^2 = 4$ 个元素。
2. 对每个$B$，空集是从$\emptyset$到$B$的函数：它是一组数对，定义域是$\emptyset$，又因为它没有元素，所以元素条件自动成立。它是唯一的，所以$B^{\emptyset} = \{\emptyset\}$。
3. 对于$A \ne \emptyset$，不存在从$A$到$\emptyset$的函数，因为$A$中的元素没有值。所以$\emptyset^A = \emptyset$。
:::

符号$B^A$符合F1的计数：如果$A$有$m$个元素，且$B$有$n$个元素，那么$B^A$有$n^m$个元素。利用第2.4节的自然数，$2 = \{0, 1\}$，所以$2^A$是从$A$到$\{0, 1\}$的函数构成的集合。这样的函数是子集$\{x \in A : f(x) = 1\}$的指示函数，这给出了$2^A$与$\mathcal{P}(A)$之间的双射，正是F1用来数子集的那个双射。

## 家庭、并集和积

F1中的索引族$(A_i)_{i \in I}$现在是一个定义域为$I$的函数$i \mapsto A_i$。它的并集就是该函数值域的并集：
$$ \bigcup_{i \in I} A_i = \textstyle\bigcup \{A_i : i \in I\} , $$
由并集公理，这是一个集合。它的积是从每个$A_i$中选取一个元素的函数构成的集合：
$$ \prod_{i \in I} A_i = \{f \in (\textstyle\bigcup_{i \in I} A_i)^I : f(i) \in A_i \text{ for each } i \in I\} . $$
由@prop:zrel-functions-set和分离公理，它是一个集合。当$I = \{0, 1\}$时，积是由函数$f$构成的集合，满足$f(0) \in A_0$和$f(1) \in A_1$，且映射$f \mapsto (f(0), f(1))$是到$A_0 \times A_1$的双射。所以两个积在这个双射下一致。序列$(a_0, a_1, \dots)$是定义域为$\omega$的函数，长度为$n$的列表是定义域为$n = \{0, \dots, n - 1\}$的函数。

非空集合的积一定非空吗？对有限多个集合，答案是肯定的：依次从每个集合中选一个元素，公理就给出了这个函数。对无限的族，积中的一个元素是从每个$A_i$中选一个元素、但不按任何规则的函数，而ZF并不总能证明这样的函数存在。选择公理（@def:zfc-choice）说它存在。

有了选择公理，答案就是肯定的。设$\mathcal{F} = \{A_i : i \in I\}$，它是由非空集合组成的集合。选择公理给出一个函数$c$，定义域为$\mathcal{F}$，且对每个$X \in \mathcal{F}$有$c(X) \in X$。于是
$$ f = \{(i, y) \in I \times \textstyle\bigcup_{i \in I} A_i : y = c(A_i)\} $$
是一个具有$f(i) = c(A_i) \in A_i$的函数，因此$f$是乘积中的一个元素。

第7章证明了逆命题：如果每个由非空集合组成的族的积都非空，那么选择公理成立。因此，“每个由非空集合组成的族的积都非空”是选择公理的又一种形式。

## 由公式给出的函数

实际上，函数常常由一个公式给出：$f(x)$是满足$\psi(x, y)$的唯一$y$。如果我们知道一个包含所有值的集合$B$，分离公理就给出$f = \{(x, y) \in A \times B : \psi(x, y)\}$。如果不知道这样的$B$，替换公理（@def:zfc-replacement）给出所有值构成的集合，然后同样的步骤就行得通。这就是为什么第2.5节和第4章的递推在值不落在某个预先给定的集合中时，需要替换公理。

::: check chk:zrel-functions
1. $\{(0, 1), (1, 1), (0, 0)\}$是函数吗？$\{(0, 1), (1, 1)\}$是函数吗？
2. $\{0, 1, 2\}^{\{0, 1\}}$有多少个元素？列出其中两个作为数对集合。
3. 写出$A_0 = \{0\}$与$A_1 = \{0, 1\}$的积$\prod_{i \in \{0, 1\}} A_i$。
:::
