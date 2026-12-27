---
title: 零点与类
---

秩、判别式和哈塞不变量决定了一个形式是否有零点，以及其所属的类。我们从秩为$2$的形式的值开始。

::: lemma lem:lqfm-binary-values (二元形式的值) {lean="none: the proof needs the symbol as a norm condition, which this library has not stated yet"}
设$K$为特征不为$2$的局部域，设$Q$为$K$上秩为$2$的非退化形式，且$x \in K^\times$。则
$$ Q \text{ represents } x \quad \text{if and only if} \quad \bigl( x, -d(Q) \bigr) = \varepsilon(Q) . $$ {#eq:lqfm-binary-values}
若$d(Q) \neq -1$，则$Q$所表示的$x$恰好是一半平方类的并集。
:::

::: proof
设$Q = \langle a, b \rangle$。方程$ax_1^2 + bx_2^2 = x$有解，当且仅当$\langle xa, xb \rangle$表示$x^2$，或者等价地说，$1$。所以条件是$(xa, xb) = 1$，根据符号$(xa, xb) = (x, x)(x, ab)(a, b) = (x, -ab)(a, b)$的规则。这证明了第一个结论。如果$-ab$不是平方数，则由@thm:lqfm-symbol，$x \mapsto (x, -ab)$在$K^\times/K^{\times 2}$上取到两个值的次数相同。
:::

::: theorem thm:lqfm-isotropy (一个形式何时有零？) {lean="none: the proof needs the values of binary forms and Witt cancellation, which this library has not stated yet"}
设$Q$是特征不为$2$的局部域$K$上秩为$n \geq 1$的非退化二次型，且$d = d(Q)$和$\varepsilon = \varepsilon(Q)$。则$Q$等距于各向同性，当且仅当属于以下情形之一：

- $n = 2$ 和 $d = -1$；
- $n = 3$ 和 $\varepsilon = (-1, -d)$；
- $n = 4$，以及 $d \neq 1$ 或 $\varepsilon = (-1, -1)$；
- $n \geq 5$.
:::

::: proof
*思路。* 秩为$3$时，是计算一个符号。秩为$4$时，我们问两个二元形式是否有共同值，而@lem:lqfm-binary-values把这个问题转化为$\mathbb{F}_2$上的线性代数。秩为$5$时，我们分离出一个变量，使其余部分满足$d \neq 1$。

*秩为$1$和$2$。* 对于$n = 1$，没有零。对于$n = 2$，该结论就是@prop:lqfm-isotropic的第2部分。

*秩为$3$。* 设$Q = \langle a, b, c \rangle$。由@eq:lqfm-ternary，条件为$(-ac, -bc) = 1$。我们展开乘积。由于因子$(-1, c)$、$(c, -1)$和$(c, c)$相等，因此将它们合并为一项$(-1, c)$，于是得到
$$ (-ac, -bc) = (-1, -1)\,(-1, abc)\,(a, b)(a, c)(b, c) = (-1, -d)\,\varepsilon . $$
这等于$1$，当且仅当$\varepsilon = (-1, -d)$。

*秩为$4$，共同值。* 设$Q = \langle a_1, a_2, a_3, a_4 \rangle$，并令$R = \langle a_1, a_2 \rangle$和$S = \langle -a_3, -a_4 \rangle$。我们断言：$Q$是各向同性的，当且仅当存在$x \in K^\times$，使得$R$和$S$都表示它。如果存在这样的$x$，则$R(y) = x = S(z)$给出$Q$的零$(y, z)$。现在设$(y, z)$是$Q$的零，且$t = R(y) = S(z)$。若$t \neq 0$，取$x = t$。若$t = 0$，则形式$R$和$S$中至少有一个有零，因为$y$和$z$不全为$0$。这个形式是普遍的，因此它表示另一个形式的每个值。

*秩为$4$，线性代数。* 设$r = -d(R) = -a_1a_2$和$s = -d(S) = -a_3a_4$。由@lem:lqfm-binary-values，我们寻找$x$，满足
$$ (x, r) = \varepsilon(R) \quad \text{and} \quad (x, s) = \varepsilon(S) . $$ {#eq:lqfm-common-value}
每个条件都有一个解，因为每个形式都表示某物。

- 若$r = 1$，则第一个条件对某个$x$成立，且与$x$无关。因此它对所有$x$成立，于是存在公共解。情形$s = 1$相同。
- 如果$r$和$s$不是$1$和$r \neq s$，那么@cor:lqfm-duality有一个公共解。
- 若$r = s \neq 1$，则存在公共解，当且仅当$\varepsilon(R) = \varepsilon(S)$。

若$d \neq 1$，则$r \neq s$，因为$d = a_1a_2a_3a_4 = rs$。所以$Q$是各向同性的。设$d = 1$，使$r = s$。此时，$Q$是各向同性的，当且仅当$\varepsilon(R) = \varepsilon(S)$。对$r = s = 1$也成立，因为此时两个符号都是$1$。

*秩为$4$，符号。* 设$d = 1$和$D = a_1a_2 = a_3a_4$。由@eq:lqfm-hasse-sum，并由@eq:lqfm-hasse-scale取$c = -1$、用于$S$，得$\varepsilon = \varepsilon(R)(a_3, a_4)(D, D)$和$\varepsilon(S) = (a_3, a_4)(-1, -1)(-1, D)$。因$(D, D) = (D, -1)$，得$\varepsilon = \varepsilon(R)\,\varepsilon(S)\,(-1, -1)$。所以$\varepsilon(R) = \varepsilon(S)$意味着$\varepsilon = (-1, -1)$。

*秩至少为$5$。* 只需找到$n = 5$的一个零，因为可以把其他变量设为$0$。由@lem:lqfm-binary-values，形式$\langle a_1, a_2 \rangle$至少表示一半的平方类。至少有$4$个类，因此它至少表示$2$个。其中一个是类$a \neq d(Q)$。由@eq:lqfm-split得$Q \cong \langle a \rangle \perp Q'$，其中$Q'$的秩为$4$，且$d(Q') = a\,d(Q) \neq 1$。所以$Q'$是各向同性的，$Q$也是。
:::

该证明不使用残差域的性质。因此它也适用于$\mathbb{Q}_2$及其扩张。

::: example ex:lqfm-sums-of-squares (平方和)
设$Q_n = x_1^2 + \dots + x_n^2$是$\mathbb{Q}_p$上的形式。则$d = 1$和$\varepsilon = 1$。

- $n = 3$：有零，当且仅当$(-1, -1) = 1$。这对奇$p$成立，对$p = 2$不成立。
- $n = 4$：由$d = 1$，条件仍为$1 = (-1, -1)$。所以$x^2 + y^2 + z^2 + w^2$在奇$p$时有零，在$\mathbb{Q}_2$中没有零。
- $n = 5$：每个 $\mathbb{Q}_p$ 中都有一个零。在 $\mathbb{Q}_2$ 中有一个零是 $(2, 1, 1, 1, \sqrt{-7})$，因为 $4 + 1 + 1 + 1 = 7$ 和 $-7 \equiv 1 \pmod 8$。

在 $\mathbb{R}$ 上，$Q_n$ 没有零。因此，该定理的最后一种情况对 $\mathbb{R}$ 来说不成立。
:::

::: corollary cor:lqfm-values (哪些数被表示？) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
设$Q$如定理所述，且$a \in K^\times$。则$Q$表示$a$，当且仅当属于以下情形之一：

- $n = 1$ 和 $a = d$；
- $n = 2$ 和 $(a, -d) = \varepsilon$；
- $n = 3$，以及 $a \neq -d$ 或 $\varepsilon = (-1, -d)$；
- $n \geq 4$.

特别是，每个秩至少为$4$的形式都是普遍的。
:::

::: proof
情形$n = 1$是明确的，情形$n = 2$就是那个引理。对于$n \geq 3$，我们使用@cor:lqfm-represents：我们问$Q' = Q \perp \langle -a \rangle$是否各向同性。对于$n \geq 4$，$Q'$的秩至少为$5$。对于$n = 3$，形式$Q'$具有$d(Q') = -ad$和$\varepsilon(Q') = \varepsilon \cdot (d, -a)$。若$a \neq -d$，则$d(Q') \neq 1$，且$Q'$是各向同性的。若$a = -d$，则条件是$\varepsilon \cdot (d, d) = (-1, -1)$。这意味着$\varepsilon = (-1, -1)(-1, d) = (-1, -d)$。
:::

秩为$3$的形式表示所有类，或除一个类外的所有类。如果它没有零，则缺失的类是$-d$。例如，$x^2 + y^2 + z^2$在$\mathbb{Q}_2$上表示每个不是$-1$乘平方的数。缺失的数具有$4^m(8t + 7)$的形式，其中$m \in \mathbb{Z}$且$t \in \mathbb{Z}_2$。关于三个平方数的定理（$\mathbb{Z}$证明）具有相同的例外。

::: example ex:lqfm-ternary-places (形式 $\langle 1, 1, -a \rangle$)
对于哪些$a$，$x^2 + y^2 = az^2$有零点？条件是$(a, -1) = 1$。@fig:lqfm-ternary展示了五个位置上具有这一性质的类$a$。对于$p = 5$，四个类都是良态的，因为$-1$是平方数。对于$p = 3$和$p = 7$，估值为偶数的类是良态的。对于$p = 2$，它们分别是$1$、$5$、$2$和$10$。对于$a = 3$，不良位置是$2$和$3$，如我们所知。对于$a = 105$，它们是$3$和$7$。位置$5$是良态的，而$2$是良态的，因为$105 \equiv 1 \pmod 8$。
:::

::: figure fig:lqfm-ternary {fig=t5-lqfm-ternary width=0.95}
在地方 $2, 3, 5, 7$ 和 $\infty$ 处，平方类为 $a$。填满的方框表示 $x^2 + y^2 = az^2$ 在该字段中有一个零。对于 $p = 3$ 和 $p = 7$，类 $-1$ 是非平方单位的类，而对于 $p = 5$，该类是 $2$。
:::

## 分类

::: theorem thm:lqfm-classification (秩、判别式和哈塞不变量) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
两个特征不为 $2$ 的局部域上的非退化二次型 $K$ 当且仅当它们具有相同的秩、相同的判别式和相同的哈斯不变量。
:::

::: proof
等价形式具有相同的不变量，由@def:form-congruent和@thm:lqfm-hasse-invariant可知。反之，设$Q$和$Q'$具有相同的秩$n$以及相同的$d$和$\varepsilon$。我们对$n$进行归纳。当$n = 1$时，两个形式均为$\langle d \rangle$。

设 $n \geq 2$。由 @cor:lqfm-values可知，一个形式所表示的数仅依赖于 $n$、$d$ 和 $\varepsilon$。因此存在一个 $a \in K^\times$，它同时被两个形式表示。由 @eq:lqfm-split得 $Q \cong \langle a \rangle \perp Q_1$和$Q' \cong \langle a \rangle \perp Q_1'$。形式 $Q_1$与$Q_1'$均有秩 $n - 1$，判别式 $ad$，且由 @eq:lqfm-remove-one知它们具有相同的哈塞不变量 $\varepsilon \cdot (a, ad)$。由归纳假设得 $Q_1 \cong Q_1'$。所以 $Q \cong Q'$。
:::

::: proposition prop:lqfm-existence (哪些不变量会出现) {lean="none: the proof needs the isotropy theorem, which this library has not stated yet"}
设$K$为特征不等于$2$的局部域。对于$n \geq 1$、$d \in K^\times/K^{\times 2}$和$\varepsilon \in \{1, -1\}$，存在一个秩为$n$的形式，其不变量满足这些条件，除了两种情况：

- $n = 1$ 和 $\varepsilon = -1$；
- $n = 2$，$d = -1$和$\varepsilon = -1$。

如果$K^\times/K^{\times 2}$有$N$个元素，那么有$N$个秩为$1$的类，$2N - 1$个秩为$2$的类，以及每个秩为$n \geq 3$的类有$2N$个。
:::

::: proof
对于$n = 1$我们有$\varepsilon = 1$由定义，而$\langle d \rangle$的判别式为$d$。

设 $n = 2$。若 $d = -1$，则其形式为 $H$，且 $\varepsilon(H) = 1$。若 $d \neq -1$，则由 @thm:lqfm-symbol可知存在一个 $a$，满足 $(a, -d) = \varepsilon$。形式 $\langle a, ad \rangle$的判别式为 $d$，哈塞不变量为 $(a, ad) = (a, -d) = \varepsilon$，由 @eq:lqfm-rules得之。

设 $n = 3$。我们选取一个类 $a \neq -d$。由情形 $n = 2$可知，存在一个秩为 $2$的型 $Q'$，满足 $d(Q') = ad \neq -1$和 $\varepsilon(Q') = \varepsilon \cdot (a, ad)$。则 $\langle a \rangle \perp Q'$具有不变量 $d$和 $\varepsilon$。

对于$n \geq 4$，我们向秩为$3$的形式中添加$n - 3$个$1$项。这不会改变$d$和$\varepsilon$，因为$(1, c) = 1$。类的数量随之由@thm:lqfm-classification决定。
:::

::: example ex:lqfm-counts ($\mathbb{Q}_p$的班级数量)
对于奇数$p$，我们有$N = 4$。因此，存在$4$、$7$、$8$和$8$类，其秩分别为$1$、$2$、$3$和$4$。对于$p = 2$，我们有$N = 8$，对应的数值为$8$、$15$、$16$和$16$。在$\mathbb{R}$上，存在$n + 1$类，其秩为$n$，依据@thm:form-sylvester。

@fig:lqfm-classes在每个$\mathbb{Q}_5$上的对角形式如下。秩为$1$到$4$之间的无理性类共有$4$、$6$、$4$和$1$种。每一种都是来自列表$\langle 1 \rangle$、$\langle 2 \rangle$、$\langle 5 \rangle$、$\langle 10 \rangle$中不同形式的和。
:::

::: figure fig:lqfm-classes {fig=t5-lqfm-classes width=1.0}
按秩、判别式 $d$ 和哈斯不变量 $\varepsilon$ 对 $\mathbb{Q}_5$ 上的二次型类进行分类，每类对应一个对角型。填满的方框表示各向异性类，交叉的方框表示不出现的值。在秩为 $1$ 时是 $\varepsilon = -1$，秩为 $2$ 时是 $d = -1 = 1$ 与 $\varepsilon = -1$。
:::

::: corollary cor:lqfm-anisotropic (各向异性形式) {lean="none: the proof needs the classification by rank, discriminant and Hasse invariant, which this library has not stated yet"}
设$K$如上所述，设$K^\times/K^{\times 2}$有$N$个元素。至等价类为止，存在$N$个秩为$1$的无向型，$2(N - 1)$个秩为$2$的无向型，$N$个秩为$3$的无向型，恰好一个秩为$4$的无向型，且不存在秩为$5$或更高的无向型。秩为$4$的那个无向型具有$d = 1$和$\varepsilon = -(-1, -1)$。
:::

::: proof
这是一个包含@thm:lqfm-isotropy和@prop:lqfm-existence的计数。在秩$2$时，所有具有$d \neq -1$的类都是各向异性的。在秩$3$时，每个$d$对应一个$\varepsilon$的值。在秩$4$时，仅剩下具有$\varepsilon = -(-1, -1)$的$d = 1$。
:::

::: check chk:lqfm-classification
1. 下列哪些形式在$\mathbb{Q}_2$处有零：$\langle 1, 1, 7 \rangle$、$\langle 3, 3, 3 \rangle$、$\langle 1, 1, 1, 5 \rangle$、$\langle 1, 1, 2, 2 \rangle$？
2. $\langle 1, 2, 3 \rangle$ 和 $\langle 1, 1, 6 \rangle$ 在 $\mathbb{Q}_2$ 上、在 $\mathbb{Q}_3$ 上以及在 $\mathbb{Q}_5$ 上是否等价？
3. 哪个班级不能表示形式$\langle 1, 3, 3 \rangle$除以$\mathbb{Q}_3$？
:::
