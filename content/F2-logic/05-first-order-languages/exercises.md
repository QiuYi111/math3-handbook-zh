---
title: 练习
---

::: exercise exr:fol-terms-formulas {level=1}
在语言$\mathcal{L}_{\mathrm{ar}}$中，判断每个字符串是项、公式还是都不是。将每个项和公式用通常的记法写出。

1. $+ S x \cdot y 0$
2. $S + x$
3. ${<} S 0 + x y$
4. $\forall x = x$
5. $\exists x \, ({<} x y \to \forall y = x y)$
6. $\forall 0 \, {<} 0 0$
7. $\neg = \cdot x x S 0$
:::

::: exercise exr:fol-free-variables {level=1}
在语言$\{c, f, R\}$中，为每个公式找出$\operatorname{FV}(\varphi)$，并说明哪些公式是句子。

1. $\forall x \, (R(x, y) \to \exists y \, R(y, x))$
2. $\exists x \, R(x, x) \wedge R(x, c)$
3. $\forall x \, \forall y \, (R(x, y) \to R(f(y), f(x)))$
4. $\exists z \, (f(z) = x) \to \forall x \, (f(z) = x)$

然后给出一个公式$\varphi$，满足$\operatorname{FV}(\varphi) = \{x\}$，并且其中$x$也有约束出现。
:::

::: exercise exr:fol-evaluate-four {level=1}
在@fig:fol-structure-tables的结构$\mathfrak{A}$中判断每个句子，并给出见证或反例。

1. $f(c) = f(f(f(f(c))))$
2. $\forall x \, \exists y \, (R(x, y) \wedge \neg (y = x))$
3. $\forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))$
4. $\exists x \, R(x, c)$

在@fig:fol-digraph-structure的图$\mathfrak{G}$中判断每个句子。

5. $\forall x \, \forall y \, \forall z \, ((E(x, y) \wedge E(y, z)) \to E(z, x))$
6. $\exists x \, \exists y \, (E(x, y) \wedge E(y, x))$
7. $\forall x \, (\exists y \, E(y, x) \to \exists y \, E(x, y))$
:::

::: exercise exr:fol-evaluate-z5 {level=1}
在$\mathbb{Z}_5$和$\mathbb{Z}_6$中判断语言$\{0, 1, +, \cdot\}$的每个句子。

1. $\forall x \, \exists y \, (x + y = 0)$
2. $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$
3. $\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$
4. $\exists x \, (x \cdot x = 1 + 1 + 1 + 1)$
5. $\forall x \, (x + x + x + x + x = 0)$
6. $\forall x \, \exists y \, (y \cdot y = x)$
:::

::: exercise exr:fol-count-structures {level=1}
1. 语言$\{c, f, R\}$中，论域为$\{0, 1\}$的结构有多少个？
2. 对于一个只有一个常量符号和一个二元函数符号的语言，若其论域是事先固定的、有$n$个元素，那么这样的结构有多少个？计算$n = 2$时的数目。
3. 有多少个以$\{0, 1, 2\}$为论域的$\{E\}$的结构是$\forall x \, \forall y \, (E(x, y) \to E(y, x))$的模型？
:::

::: exercise exr:fol-write-sentences {level=2}
为每个性质写出一个句子。

1. 在空语言中：论域中恰好有三个元素。
2. 在语言$\{<\}$中：$<$是一个具有最小元素且没有最大元素的严格全序。
3. 在$\{0, 1, +, \cdot\}$中：每个元素都有平方根；除了$0$之外，每个元素恰好有两个平方根。
4. 在$\{E\}$语言中：某个顶点恰好有一条出边。
5. 在语言$\{c, f, R\}$中：$f$是一个双射。

$\mathbb{Z}_5$中第3部分的哪些句子为真？
:::

::: exercise exr:fol-coincidence-terms {level=2}
1. 设$s_1$和$s_2$在$\operatorname{var}(t)$上一致。通过对$t$的归纳，证明$t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$。
2. 给出一个结构、一个公式$\varphi$，以及两个赋值，它们在除$\operatorname{FV}(\varphi)$中一个变量以外的每个变量上都一致，使得一个赋值满足$\varphi$，而另一个不满足。
3. 解释句子$\mathfrak{A} \models \sigma$的定义在哪里用到了@thm:fol-coincidence。
:::

::: exercise exr:fol-countermodel {level=2}
为每个公式给出一个反模型。

1. $\forall x \, (R(x) \vee S(x)) \to (\forall x \, R(x) \vee \forall x \, S(x))$
2. $(\exists x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$
3. $\forall x \, \exists y \, R(x, y) \to \exists x \, R(x, x)$
4. $(\forall x \, \exists y \, R(x, y) \wedge \forall x \, \forall y \, \forall z \, ((R(x, y) \wedge R(y, z)) \to R(x, z))) \to \exists x \, R(x, x)$

然后证明第4部分的公式在每个有限结构中为真。
:::

::: exercise exr:fol-z-q-addition {level=2}
1. 给出语言$\{0, +\}$的一个句子，它在$(\mathbb{Q}, 0, +)$中为真、在$(\mathbb{Z}, 0, +)$中为假。由此得出这两个结构不同构。
2. 给出$\{0, +\}$的一个句子，它在$(\mathbb{Z}_5, 0, +)$中为真、在$(\mathbb{Z}, 0, +)$中为假。
3. 设$2\mathbb{Z}$为偶数集合。证明$(\mathbb{Z}, 0, +)$和$(2\mathbb{Z}, 0, +)$满足相同的句子。
:::

::: exercise exr:fol-valid-or-not {level=2}
判断每个公式是否有效。给出证明或反模型。

1. $\exists x \, (R(x) \wedge S(x)) \to (\exists x \, R(x) \wedge \exists x \, S(x))$
2. $\forall x \, (R(x) \to S(x)) \to (\exists x \, R(x) \to \exists x \, S(x))$
3. $(\forall x \, R(x) \to \forall x \, S(x)) \to \forall x \, (R(x) \to S(x))$
4. $\neg \exists y \, \forall x \, (R(x, y) \leftrightarrow \neg R(x, x))$
5. $\forall x \, (x = c) \to \forall x \, \forall y \, (x = y)$
6. $\exists x \, \exists y \, \neg (x = y)$
:::

::: exercise exr:fol-count-models {level=2 compute=true}
使用 examples/F2/fol 中的函数`CountModels`，或你自己编写的程序，对$n = 1, 2, 3, 4$，统计论域为$\{0, 1, \dots, n - 1\}$的模型个数：

1. 偏序关系的语言$\{<\}$中的公理，其中$<$读作$\leq$：自反性、反对称性和传递性；
2. 等价关系的公理。

用 F1 第6章解释等价关系的个数。对你的程序来说，计算$n = 4$需要多长时间，为什么$n = 5$要长得多？
:::

::: exercise exr:fol-simultaneous-substitution {level=3}
*同时代入*$\varphi[t_1/x_1, \dots, t_n/x_n]$，对于互不相同的变量$x_1, \dots, x_n$，一步就把每个$x_i$的每处自由出现替换为$t_i$。

1. 像@def:fol-term-substitution中那样，通过对项和公式的递归来定义它。
2. 证明$R(x, y)[y/x, x/y] = R(y, x)$，而$(R(x, y)[y/x])[x/y] = R(x, x)$。因此，同时代入不是逐个变量依次代入。
3. 为同时代入定义“可代入”。证明：若每个$t_i$在$\varphi$中可代入$x_i$，则$\mathfrak{A} \models \varphi[t_1/x_1, \dots, t_n/x_n][s]$当且仅当$\mathfrak{A} \models \varphi[s']$，其中对每个$i$，$s'(x_i) = t_i^{\mathfrak{A}}[s]$，而对其余变量$y$，$s'(y) = s(y)$。
:::

::: exercise exr:fol-homomorphism-positive {level=3}
设$h \colon A \to B$是一个双射函数，满足@def:fol-isomorphism的第1条和第2条，以及第3条的一个方向：若$(a_1, \dots, a_n) \in R^{\mathfrak{A}}$，则$(h(a_1), \dots, h(a_n)) \in R^{\mathfrak{B}}$。

1. 设$\varphi$只由除$\bot$以外的原子公式用$\wedge$、$\vee$、$\forall$和$\exists$构造而成。证明$\mathfrak{A} \models \varphi[s]$蕴涵$\mathfrak{B} \models \varphi[h \circ s]$。
2. 举一个这样的$h$，以及一个含$\neg$的公式，它在$\mathfrak{A}$中为真、在$\mathfrak{B}$中为假。
3. 第1部分的证明在哪里用到了$h$是满射这一条件？是否用到了$h$是单射？
:::

::: exercise exr:fol-prenex-forms {level=3}
1. 求$(\forall x \, R(x) \wedge \exists x \, S(x)) \to \exists x \, (R(x) \wedge S(x))$的前束范式。
2. 求$\neg \forall x \, (R(x) \to \exists y \, S(x, y))$的前束范式。
3. 求$\exists x \, R(x) \leftrightarrow \exists y \, S(y)$的前束范式，并统计其中的量词个数。
4. 用反例说明$\forall x \, R(x) \vee \forall x \, S(x)$与$\forall x \, (R(x) \vee S(x))$不逻辑等价。@thm:fol-prenex的证明中哪一步防止了这一错误？
:::

::: exercise exr:fol-relations-three {level=3}
$\{0, 1, 2\}$的置换$\pi$把一个$\{0, 1, 2\}$上的关系$E$映为$\pi(E) = \{(\pi(a), \pi(b)) : (a, b) \in E\}$；当某个$\pi$把一个关系映到另一个关系上时，这两个关系就$\{E\}$而言给出同构的结构。

1. 证明：满足$\pi(E) = E$的关系$E$是$\pi$在数对集合上的若干轨道的并。并对六种置换逐一计算满足$\pi(E) = E$的关系个数。
2. 使用Burnside计数引理，它指出类的数量等于这六个数值的平均值，从而证明共有$104$个同构类。
3. 对$\{0, 1\}$做同样的事，并通过列出各类来核对答案$10$。
:::

::: exercise exr:fol-universal-substructure {level=3}
*全称*句是形如$\forall x_1 \cdots \forall x_n \, \theta$的句子，其中$\theta$不含量词；*存在*句是形如$\exists x_1 \cdots \exists x_n \, \theta$的句子。

1. 证明：若$\mathfrak{A} \subseteq \mathfrak{B}$成立，且在$\mathfrak{B}$中一个全称语句为真，则它在$\mathfrak{A}$中也为真。
2. 证明：如果$\mathfrak{A} \subseteq \mathfrak{B}$成立，且存在句在$\mathfrak{A}$中为真，则它在$\mathfrak{B}$中也为真。
3. 由此可得：严格全序的任一非空子集，配上限制到该子集上的序，仍构成严格全序。
4. 证明密度句$\delta$不与任何全称句在逻辑上等价。
:::

::: exercise exr:fol-tarski-sequences {level=4 source=tarski1971}
本题用序列的满足定义代替赋值的定义。阅读原文献中满足的定义，并与@def:fol-satisfaction比较。设$\mathfrak{A}$为一个结构。把*序列*定义为函数$\mathbb{N} \to A$，于是序列$(a_0, a_1, a_2, \dots)$把$a_i$指定给变量$v_i$。

1. 证明$s \mapsto (s(v_0), s(v_1), \dots)$是从赋值到序列的双射。
2. 写出@def:fol-satisfaction的第6条和第7条在序列上的形式：一个序列满足$\forall v_i \, \varphi$，当且仅当每一个至多在第$i$个位置与它不同的序列都满足$\varphi$。
3. 证明一个句子要么被所有序列满足，要么不被任何序列满足。
4. 解释为什么真不能只靠对句子的递归来定义：哪一条子式在定义时需要用到某个不是句子的公式的真？
:::

::: exercise exr:fol-many-sorted {level=4 source=enderton2001}
一个*多类型*语言包含一组类型、每种类型的变量，以及论元和取值具有给定类型的符号。一个结构对每个类型$i$都有一个非空论域$A_i$，而对类型为$i$的变量，量词的范围是$A_i$。例如，域上的向量空间是一个有两种类型的结构：标量和向量。

1. 将多类型语言$\mathcal{L}$转换为单类型语言$\mathcal{L}^*$：对每个类型$i$引入一个新的单目关系符号$S_i$。把$\mathcal{L}$的每个公式$\varphi$转换为$\mathcal{L}^*$的公式$\varphi^*$：对类型为$i$的$x$，把$\forall x \, \psi$替换为$\forall x \, (S_i(x) \to \psi^*)$，并把$\exists x \, \psi$替换为$\exists x \, (S_i(x) \wedge \psi^*)$。
2. 将多类型结构$\mathfrak{A}$转化为$\mathcal{L}^*$-结构$\mathfrak{A}^*$，论域为各$A_i$的并集，并假定各$A_i$互不相交。说明如何解释一个函数符号在其类型之外的取值。
3. 证明：对于$\mathcal{L}$中的每一个句子$\sigma$，$\mathfrak{A} \models \sigma$当且仅当$\mathfrak{A}^* \models \sigma^*$。
4. 写出$\mathcal{L}^*$的一组句子，使其模型（在忽略第2部分中的选择的意义下）恰为结构$\mathfrak{A}^*$。
:::
