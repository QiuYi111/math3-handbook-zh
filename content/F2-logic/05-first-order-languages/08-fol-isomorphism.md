---
title: 子结构、同构与前束范式
---

本节比较结构。子结构是结构的一部分，其函数在其上封闭，并保持不含量词的公式。同构是元素的重命名，它保持所有公式。本节最后部分将每个公式化为所有量词位于前面的形式，后文各章以此形式衡量公式的复杂程度。

## 子结构

::: definition def:fol-substructure (子结构)
设$\mathfrak{A}$和$\mathfrak{B}$为$\mathcal{L}$-结构。则$\mathfrak{A}$是$\mathfrak{B}$的**子结构**，记作$\mathfrak{A} \subseteq \mathfrak{B}$，当且仅当$A \subseteq B$且：

1. $c^{\mathfrak{A}} = c^{\mathfrak{B}}$ 对每个常量符号 $c$；
2. $f^{\mathfrak{A}}(a_1, \dots, a_n) = f^{\mathfrak{B}}(a_1, \dots, a_n)$，对每个$n$元函数符号$f$和所有$a_1, \dots, a_n \in A$；
3. $R^{\mathfrak{A}} = R^{\mathfrak{B}} \cap A^n$，对每个$n$元关系符号$R$。
:::

::: lean def:fol-substructure
:::

一个子结构由其论域给出：一个非空子集$A \subseteq B$，它包含每个$c^{\mathfrak{B}}$，并且对每个$f^{\mathfrak{B}}$封闭。关系被限制为$A$。对于仅含关系符号的语言，每个非空子集都是某个子结构的论域。

::: example ex:fol-substructures (子结构)
1. $(\mathbb{Z}, <) \subseteq (\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$，且每一个非空有理数集合带上序关系，都是$(\mathbb{Q}, <)$的子结构。
2. 在语言$\{0, +\}$中，偶整数构成$(\mathbb{Z}, 0, +)$的一个子结构。在语言$\{0, 1, +, \cdot\}$中，它们不构成，因为$1$不是偶数。
3. 在@fig:fol-structure-tables的结构$\mathfrak{A}$中，子结构包含$c^{\mathfrak{A}} = 0$，且对$f^{\mathfrak{A}}$封闭，因此它包含$0$、$1$、$2$和$3$。$\mathfrak{A}$的唯一子结构就是$\mathfrak{A}$本身。
:::

::: proposition prop:fol-substructure-qf (子结构保持不含量词的公式)
设$\mathfrak{A} \subseteq \mathfrak{B}$。设$\varphi$为一个不含量词的公式，$s$为$\mathfrak{A}$的一个赋值。则$\mathfrak{A} \models \varphi[s]$当且仅当$\mathfrak{B} \models \varphi[s]$。
:::

::: proof
对$\mathfrak{A}$的赋值也是对$\mathfrak{B}$的赋值，因为$A \subseteq B$。对项归纳可得，对每个项$t$都有$t^{\mathfrak{A}}[s] = t^{\mathfrak{B}}[s]$：由第1条，它对变量和常量符号成立；由第2条，它对函数符号也成立。对于原子公式$R(t_1, \dots, t_n)$，其值元组属于$A^n$，由第3条可知，它在$R^{\mathfrak{A}}$中当且仅当它在$R^{\mathfrak{B}}$中。等式和$\bot$在两者中相同。联结词的情形由归纳法得出。
:::

::: lean prop:fol-substructure-qf
:::

量词不予保留。顺序$(\mathbb{Q}, <)$满足密度句
$$
\delta = \forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y)) ,
$$
及其子结构$(\mathbb{Z}, <)$中不存在：在$0$与$1$之间没有整数。证据$z = 1/2$位于$\mathbb{Q}$中，但不在子结构中。然而，形式为$\forall x_1 \cdots \forall x_n \, \theta$的句子，其中$\theta$无量词，可从$\mathfrak{B}$传递到每一个子结构（@exr:fol-universal-substructure）。

## 同构

::: definition def:fol-isomorphism (结构的同构)
设$\mathfrak{A}$和$\mathfrak{B}$为$\mathcal{L}$-结构。从$\mathfrak{A}$到$\mathfrak{B}$的**同构**是双射函数$h \colon A \to B$，使得：

1. $h(c^{\mathfrak{A}}) = c^{\mathfrak{B}}$ 对每个常量符号 $c$；
2. $h(f^{\mathfrak{A}}(a_1, \dots, a_n)) = f^{\mathfrak{B}}(h(a_1), \dots, h(a_n))$，对每个$n$元函数符号$f$和所有$a_1, \dots, a_n \in A$；
3. 对每个$n$元关系符号$R$和所有$a_1, \dots, a_n \in A$，$(a_1, \dots, a_n) \in R^{\mathfrak{A}}$当且仅当$(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$。

当存在从$\mathfrak{A}$到$\mathfrak{B}$的同构时，称这些结构*同构*，记作$\mathfrak{A} \cong \mathfrak{B}$。
:::

::: lean def:fol-isomorphism
:::

同构会重命名元素，但保留语言所能观察到的一切内容。这里的“双射”意为@def:bijective。同构的逆仍是同构，两个同构的复合仍是同构，因此$\cong$是语言结构上的等价关系。映射$n \mapsto 2n$是从$(\mathbb{Z}, 0, +)$到偶整数子结构的同构，所以一个结构可以与自身的真子结构同构。@fig:fol-isomorphism展示两个图之间的同构。

::: figure fig:fol-isomorphism {fig=f2-fol-isomorphism width=0.95}
语言 $\{E\}$ 的两种结构及其之间的同构 $h$。左侧结构是宇宙为 $\{a, b, c, d\}$ 的图 $\mathfrak{G}$；右侧结构的宇宙是 $\{1, 2, 3, 4\}$。映射 $h$ 将 $a \mapsto 2$、$b \mapsto 3$、$c \mapsto 1$ 和 $d \mapsto 4$ 映射到右侧，且 $\mathfrak{G}$ 的每条边都映射到右侧的一条边，右侧的每条边都来自 $\mathfrak{G}$ 的一条边。
:::

::: theorem thm:fol-isomorphism-invariance (同构保持满足性。)
设$h$是从$\mathfrak{A}$到$\mathfrak{B}$的同构。对每个公式$\varphi$及每个$\mathfrak{A}$的赋值$s$，
$$
\mathfrak{A} \models \varphi[s] \quad \text{if and only if} \quad \mathfrak{B} \models \varphi[h \circ s] .
$$
特别是，同构结构满足相同的句子。
:::

::: proof
首先，对每个项$t$，按$t$作归纳，证明$h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$：对于变量，两边都是$h(s(x))$；对于常量符号，使用条款1；对于$f(t_1, \dots, t_n)$，使用条款2和归纳假设。现在对$\varphi$作归纳，同时对所有$s$成立。

对于$R(t_1, \dots, t_n)$，第3条及关于项的事实可得该结论。对于$t_1 = t_2$：$t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$当且仅当$h(t_1^{\mathfrak{A}}[s]) = h(t_2^{\mathfrak{A}}[s])$成立，因为$h$是单射，而这正是$t_1^{\mathfrak{B}}[h \circ s] = t_2^{\mathfrak{B}}[h \circ s]$。连接词由归纳假设得出。

对于$\forall x \, \psi$：注意$h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$。所以$\mathfrak{A} \models \forall x \, \psi[s]$意味着对每个$a \in A$都有$\mathfrak{A} \models \psi[s(x \mid a)]$，由归纳假设，这相当于对每个$a \in A$都有$\mathfrak{B} \models \psi[(h \circ s)(x \mid h(a))]$。由于$h$是满射，当$a$取遍$A$时，$h(a)$取遍$B$中的所有元素，所以这相当于对每个$b \in B$都有$\mathfrak{B} \models \psi[(h \circ s)(x \mid b)]$，也就是$\mathfrak{B} \models \forall x \, \psi[h \circ s]$。$\exists x \, \psi$的情形相同。
:::

::: lean thm:fol-isomorphism-invariance
:::

证明在每一处只用到了$h$的一项性质。关系条款处理关系符号，单射处理$=$，满射处理量词。examples/F2/fol 中的测试检查该定理在结构$\mathfrak{A}$上的情形，该结构由$\{0, 1, 2, 3\}$的双射变换得到，检查时遍历一组公式和所有赋值。

该定理是证明两个结构不同构的主要工具：找出一个在其中一个结构中为真、在另一个中为假的句子。@fig:fol-zq-orders给出了两个关于序关系的例子。

::: figure fig:fol-zq-orders {fig=f2-fol-zq-orders width=0.95}
三个序通过句子区分。$(\mathbb{N}, <)$有最小元，而$(\mathbb{Z}, <)$没有最小元，因此句子$\exists x \, \forall y \, \neg (y < x)$将它们区分开。$(\mathbb{Z}, <)$在$0$与$1$之间有空隙，而$(\mathbb{Q}, <)$在每个区间内都有一个点，因此密度句子$\delta$将它们区分开。
:::

所以$(\mathbb{N}, <)$、$(\mathbb{Z}, <)$和$(\mathbb{Q}, <)$两两不同构，尽管这三个集合大小相同（见 F1 第10章）。定理的逆命题不成立。序$(\mathbb{Q}, <)$和$(\mathbb{R}, <)$不同构，因为$\mathbb{Q}$可数而$\mathbb{R}$不可数，所以两者之间根本不存在双射。然而它们满足相同的句子，第9章证明了这一点。一阶句子可以区分一些不同构的结构，但不能区分所有结构。

在$n$个元素上，$\{E\}$的一个结构就是$2^{n^2}$种关系之一；如果元素的某个排列把一种关系映到另一种关系上，这两种关系就给出同构的结构。一个尝试所有排列的程序对$n = 1, 2, 3$分别找出$2$、$10$和$104$个等价类，@exr:fol-relations-three则用手算求出$104$。

## 前束范式

一个公式的量词总是可以移到最前面。

::: definition def:fol-prenex (前束范式)
一个公式处于**前束范式**，是指它形如$Q_1 x_1 \, Q_2 x_2 \cdots Q_n x_n \, \theta$，其中每个$Q_i$是$\forall$或$\exists$，变量$x_1, \dots, x_n$互不相同，且$\theta$不含量词。字符串$Q_1 x_1 \cdots Q_n x_n$称为*前缀*，$\theta$称为*母式*。
:::

::: lean def:fol-prenex
:::

例如，密度句$\delta$并非前束范式，而$\forall x \, \forall y \, \exists z \, (x < y \to (x < z \wedge z < y))$是一个与之逻辑等价的前束公式。将公式化为前束范式的步骤如下。

::: lemma lem:fol-prenex-rules (移动量词)
设$x$为一个具有$x \notin \operatorname{FV}(\psi)$的变量。则左边的每一个公式在逻辑上等价于右边的公式：

1. $\neg \forall x \, \varphi$和$\exists x \, \neg \varphi$；$\neg \exists x \, \varphi$和$\forall x \, \neg \varphi$；
2. $\forall x \, \varphi \wedge \psi$和$\forall x \, (\varphi \wedge \psi)$；$\exists x \, \varphi \wedge \psi$和$\exists x \, (\varphi \wedge \psi)$；同样地，把$\wedge$换成$\vee$，并把$\psi$放在$\wedge$或$\vee$的左边；
3. $\forall x \, \varphi \to \psi$和$\exists x \, (\varphi \to \psi)$；$\exists x \, \varphi \to \psi$和$\forall x \, (\varphi \to \psi)$；
4. $\psi \to \forall x \, \varphi$和$\forall x \, (\psi \to \varphi)$；$\psi \to \exists x \, \varphi$和$\exists x \, (\psi \to \varphi)$。
:::

::: proof
第一部分是@prop:fol-valid-examples的第三部分。对于其余部分，固定$\mathfrak{A}$和$s$，并注意到$\psi$在$s(x \mid a)$下成立当且仅当它在$s$下成立，由@thm:fol-coincidence可知，因为$x \notin \operatorname{FV}(\psi)$。我们证明第三部分的第一个等价关系；其余部分类似。

假设 $\mathfrak{A} \models (\forall x \, \varphi \to \psi)[s]$。若 $\varphi$在 $s(x \mid a)$下对某些 $a$不成立，则 $\varphi \to \psi$在 $s(x \mid a)$下成立，且 $\exists x \, (\varphi \to \psi)$成立；否则 $\forall x \, \varphi$成立，因此 $\psi$在 $s$下成立，并在 $s(x \mid a)$下对每个 $a$成立；任取一个 $a \in A$，这存在是因为 $A$非空。反之，设 $\varphi \to \psi$在 $s(x \mid a)$下对某个 $a$成立。若 $\forall x \, \varphi$在 $s$下成立，则 $\varphi$在 $s(x \mid a)$下成立，因此 $\psi$在 $s(x \mid a)$下成立，并在 $s$下成立。
:::

$\forall x \, \varphi \to \psi$的规则把$\forall$变成$\exists$，因为量词位于蕴含式的前提中，如$\neg \forall x \, \varphi \vee \psi$所示。有些规则利用了论域非空这一事实。若论域为空，当$\psi$为假时，$\forall x \, (\varphi \wedge \psi)$为真，而$\forall x \, \varphi \wedge \psi$为假。这是@def:fol-structure要求论域非空的一个原因。

::: theorem thm:fol-prenex (前束范式)
每个公式$\varphi$都逻辑等价于一个与它有相同自由变量的前束范式。
:::

::: proof
首先将每一部分$\psi \leftrightarrow \chi$替换为$(\psi \to \chi) \wedge (\chi \to \psi)$，这是由@prop:fol-valid-examples的第一部分逻辑等价得出的，并使用@lem:fol-replacement。现在对不含$\leftrightarrow$的公式进行归纳。在每一步中，新公式与旧公式的自由变量相同。

原子公式处于前束形式，其前缀为空。若$\varphi = Q x \, \psi$，且$\psi$等价于前束公式$\psi^*$，则由@lem:fol-replacement可知$\varphi$等价于$Q x \, \psi^*$。若变量$x$出现在$\psi^*$的前缀中，先用@prop:fol-renaming把该内部约束变元改名；于是$Q x \, \psi^*$处于前束形式。若$\varphi = \neg \psi$，且$\psi$等价于$Q_1 x_1 \cdots Q_n x_n \, \theta$，则把@lem:fol-prenex-rules的第1部分应用$n$次，使$\neg$向内越过每个量词，并翻转每个$Q_i$。

设$\varphi = \psi \circ \chi$，其中$\circ$是$\wedge$、$\vee$和$\to$之一，并设$\psi^*$和$\chi^*$分别是$\psi$和$\chi$的前束范式。根据@prop:fol-renaming，把$\psi^*$和$\chi^*$的约束变元改名为新变元，使一个公式的任何约束变元都不出现在另一个公式中，并且所有约束变元互不相同。现在设$\psi^* = Q x \, \psi'$。于是$x \notin \operatorname{FV}(\chi^*)$，因此由@lem:fol-prenex-rules的第2和第3部分，把$Q x$移到$\psi^* \circ \chi^*$的前面，当$\circ$是$\to$时翻转。对$\psi^*$的每个量词重复此步骤，然后用第2和第4部分对$\chi^*$的每个量词重复。所得结果处于前束形式。
:::

::: lean thm:fol-prenex
:::

这个证明是一个算法。@fig:fol-prenex-steps在一个公式上运行它。

::: figure fig:fol-prenex-steps {fig=f2-fol-prenex-steps width=0.95}
$\forall x \, R(x, y) \to \neg \exists x \, R(y, x)$的前束范式，逐步推导。每一行都逻辑等价于上一行。右侧标出的规则在第一部分把$\neg$向内推，在第三部分把$\forall x$从前提中抽出作为$\exists x$。然后他们把第二个约束变元$x$改名为$z$，并在第四部分把$\forall z$从结论中抽出。
:::

一个公式有许多前束范式。在@fig:fol-prenex-steps中，我们可以先抽出$\forall z$，得到$\forall z \, \exists x \, (R(x, y) \to \neg R(y, z))$。前缀初步衡量了公式的复杂度。前缀中只有$\forall$的前束公式称为*全称的*，只有$\exists$的称为*存在的*。由@exr:fol-universal-substructure可知，一个在结构中为真的全称句子，在其每个子结构中都为真。

::: check chk:fol-isomorphism
1. 求从$(\{0, 1, 2\}, <)$到自身的所有同构。
2. 给出一个在$(\mathbb{N}, <)$中为真、在$(\{0, 1, 2, 3\}, <)$中为假的句子，再给出一个在$(\{0, 1, 2, 3\}, <)$中为真、在$(\mathbb{N}, <)$中为假的句子。
3. 将$\exists x \, R(x) \to \exists x \, S(x)$以两种不同方式化为前束范式。
:::
