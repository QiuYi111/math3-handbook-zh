---
title: 实数集合的类
---

我们按照定义它们所需的内容对实数集进行分类。本节使用ZF公理系统加上可数选择公理（@sec:cho-weak-forms）。

## 这些空间

我们使用所有自然数序列构成的集合$\mathcal{N} = \omega^\omega$（@def:cplt-baire-sequence-space），及其闭子集$\mathcal{C} = 2^\omega$，即二进制序列的集合，称为*康托空间*。本章中，$\mathcal{N}$的元素称为*实数*。有限自然数序列的集合是$\omega^{<\omega}$。$s \in \omega^{<\omega}$的长度是$\operatorname{len}(s)$，序列$s$接在$t$之后得到$s^\frown t$，而$x \restriction n$是$x$的前$n$项构成的序列。对于$s \in \omega^{<\omega}$，令

$$ [s] = \{x \in \mathcal{N} : s \subseteq x\} , $$

所有以$s$开头的$x$的集合。这些集合是基本开集。$[s]$的补集是其他基本开集的并集，因此每个$[s]$也是闭集。

由@thm:cplt-nn-irrationals可知，空间$\mathcal{N}$与$(0, 1)$中的无理数集同胚。因此，除可数集外，我们说的就是直线。我们也使用乘积$\mathcal{N}^k$。它们与$\mathcal{N}$同胚：我们把两个序列$x$和$y$合并为一个序列$x_0, y_0, x_1, y_1, \dots$。自然数$m$视为序列$(m, 0, 0, \dots)$。下文中的$X$是这类空间之一。

## 博雷尔集

我们从开集出发，允许取可数并和补集。这样就得到层次。

::: definition def:dsdt-borel (博雷尔层次结构)
对于$1 \le \alpha < \omega_1$，$X$的子集类$\boldsymbol{\Sigma}^0_\alpha$、$\boldsymbol{\Pi}^0_\alpha$和$\boldsymbol{\Delta}^0_\alpha$由递归定义：

- 一个集合是$\boldsymbol{\Sigma}^0_1$当且仅当它是开集；
- 一个集合是$\boldsymbol{\Pi}^0_\alpha$当且仅当它的补集是$\boldsymbol{\Sigma}^0_\alpha$；
- 对于$\alpha > 1$，一个集合是$\boldsymbol{\Sigma}^0_\alpha$，如果它是并集$\bigcup_{i \in \omega} A_i$，其中每个$A_i$对某个$\beta_i < \alpha$是$\boldsymbol{\Pi}^0_{\beta_i}$；
- 一个集合是$\boldsymbol{\Delta}^0_\alpha$，如果它既是$\boldsymbol{\Sigma}^0_\alpha$又是$\boldsymbol{\Pi}^0_\alpha$。

这是**博雷尔层次**，其成员是$X$的博雷尔集。
:::

所以$\boldsymbol{\Pi}^0_1$集是闭集。$\boldsymbol{\Sigma}^0_2$集是闭集的可数并，而$\boldsymbol{\Pi}^0_2$集是开集的可数交。若$\beta < \alpha$，则每个$\boldsymbol{\Sigma}^0_\beta$或$\boldsymbol{\Pi}^0_\beta$集都是$\boldsymbol{\Delta}^0_\alpha$。对于$\beta = 1$，这成立，因为每个开集都是闭集$[s]$的可数并。

博雷尔集对可数并和补集封闭，所以在步骤$\omega_1$不会产生新集合。因为设$A_i$的层级为$\alpha_i$。由可数选择可知$\omega_1$是正则的，所以$\alpha = \sup_i (\alpha_i + 1)$是可数的，且$\bigcup_i A_i$的层级至多为$\alpha$。连续映射的原像保持层级：若$f : X \to Y$是连续的，且$B \subseteq Y$是$\boldsymbol{\Sigma}^0_\alpha$，则由归纳法可知$f^{-1}(B)$是$\boldsymbol{\Sigma}^0_\alpha$。@fig:dsdt-hierarchy展示了这些层级。

::: example ex:dsdt-infinitely-many (无穷多个一)
设$P \subseteq \mathcal{C}$为包含无限多个1的序列的集合。因此，对每个$n$，存在一个$m > n$满足$x_m = 1$，且
$$ P = \bigcap_{n \in \omega} \ \bigcup_{m > n} \{x \in \mathcal{C} : x_m = 1\} . $$ {#eq:dsdt-infinitely-many}
中间的集合是开集，所以$P$是$\boldsymbol{\Pi}^0_2$。它不是$\boldsymbol{\Sigma}^0_2$。假设$P = \bigcup_i F_i$，其中$F_i$是闭集。$P$的补集是可数的，因此它是可数多个单点闭集的并。这些闭集一起覆盖了$\mathcal{C}$。每个闭集的内部都是空的，因为$P$和它的补集都与每个$[s]$相交。这与Baire纲定理（@thm:baire-category）矛盾。
:::

::: figure fig:dsdt-hierarchy {fig=f9-dsdt-hierarchy width=0.98}
这些类。每一类都包含在它右边的所有类中。博雷尔集有$\omega_1$个层级。之后是射影类。
:::

集合$U \subseteq \mathcal{N} \times X$有*截面*$U_a = \{x \in X : (a, x) \in U\}$。如果$U$属于$\Gamma$，且它的截面恰好是$X$中属于$\Gamma$的子集，则称它对集合类$\Gamma$是*全称的*。这样的集合表明各个层级是不同的。

对于$a \in \mathcal{N}$，设$(a)_i$为实数$m \mapsto a(\langle i, m \rangle)$，其中$\langle i, m \rangle$是数对的可计算编号。因此，一个实数$a$编码了一个实数序列$(a)_0, (a)_1, \dots$。

::: proposition prop:dsdt-borel-strict (层次不同)
对于$1 \le \alpha < \omega_1$，存在一个关于$\boldsymbol{\Sigma}^0_\alpha$的全称集，并且某个$\boldsymbol{\Sigma}^0_\alpha$实数集不是$\boldsymbol{\Pi}^0_\alpha$。
:::

::: proof
*全称集。* 设$X = \mathcal{N}$，并设$s_0, s_1, \dots$是$\omega^{<\omega}$的一个列表。对于$\alpha = 1$，设$(a, x) \in U^1$，当且仅当存在$i$使得$a(i) = 1$且$s_i \subseteq x$。设$\alpha > 1$，并设$\beta_0, \beta_1, \dots$是满足$1 \le \beta < \alpha$的序数$\beta$的列表，其中每个$\beta$出现无穷多次。设$(a, x) \in U^\alpha$，当且仅当存在$i$使得$((a)_i, x) \notin U^{\beta_i}$。映射$(a, x) \mapsto ((a)_i, x)$是连续的，所以$U^\alpha$是$\boldsymbol{\Sigma}^0_\alpha$。由层级$\boldsymbol{\Pi}^0_{\gamma_j}$的集合$A_j$构成的每个并都是一个截面：对于不同的$j$，取不同的$i$满足$\beta_i = \gamma_j$，并取$A_j$的补集的一个编码作为$(a)_i$。对于其余的$i$，设$(a)_i$为整个空间的编码。

*对角线。* 设$D = \{x : (x, x) \in U^\alpha\}$。它是$\boldsymbol{\Sigma}^0_\alpha$，因为它是连续映射的原像。如果$D$的补集是$\boldsymbol{\Sigma}^0_\alpha$，它就会是一个截面$U^\alpha_a$。于是$a \in D \iff (a, a) \in U^\alpha \iff a \notin D$，矛盾。
:::

## 投影

Lebesgue于1905年写道：平面上的博雷尔集到直线的投影仍是博雷尔集@lebesgue1905。这是错的。这些投影构成一个新类（@fig:dsdt-analytic）。

::: definition def:dsdt-projective (解析集与射影集)
如果存在闭集$F \subseteq X \times \mathcal{N}$使得（下式成立），则集合$A \subseteq X$是**解析集**，或$\boldsymbol{\Sigma}^1_1$：
$$ x \in A \quad \Longleftrightarrow \quad \text{there is a } y \in \mathcal{N} \text{ with } (x, y) \in F . $$ {#eq:dsdt-projection}
对于$n \ge 1$，一个集合是$\boldsymbol{\Pi}^1_n$，如果它的补集是$\boldsymbol{\Sigma}^1_n$。集合$A \subseteq X$是$\boldsymbol{\Sigma}^1_{n + 1}$，如果它是某个$\boldsymbol{\Pi}^1_n$集合$B \subseteq X \times \mathcal{N}$的投影，所以$x \in A$当且仅当对某个$y$有$(x, y) \in B$。一个集合是$\boldsymbol{\Delta}^1_n$，如果它既是$\boldsymbol{\Sigma}^1_n$又是$\boldsymbol{\Pi}^1_n$。对于某个$n$是$\boldsymbol{\Sigma}^1_n$的集合称为**射影集**。$\boldsymbol{\Pi}^1_1$集称为*余解析集*。（这些词与解析函数无关。）
:::

::: figure fig:dsdt-analytic {fig=f9-dsdt-analytic width=0.8}
一个解析集$A$是某个闭集$F$的影子。点$x$在$A$中，当且仅当它上方的直线与$F$相交。这条直线上的点$y$称为见证点。点$x'$不在$A$中，当且仅当它所在的整条直线不与$F$相交。
:::

纸上的图可能造成误导：平面上闭且有界的集合的“影子”是闭集。但$\mathcal{N}$不是紧集。

许多书把解析集定义为波兰空间在连续映射下的像。这是等价的。如果$A$非空，且对连续映射$f$有$A = f(\mathcal{N})$，则$f$的图像是闭集，而$A$是它的投影。非空波兰空间是$\mathcal{N}$在连续映射下的像（@thm:cplt-polish-image），而@eq:dsdt-projection中的闭集$F$是波兰空间。

## 机器可以书写的代码

关于集合论模型的问题，我们必须知道定义使用了哪个*参数*。集合$Z$上的*树*是由$Z$中元素的有限序列组成的集合，它包含每个成员的所有初始段。树$T$的*分支*是无限序列$z$，对所有$n$有$z \restriction n \in T$，分支的集合记为$[T]$。我们把有限个对组成的序列写成两个等长序列构成的序对$(s, t)$。因此，对于$\omega \times \omega$上的树$T$，

$$ [T] = \{(x, y) \in \mathcal{N}^2 : (x \restriction n, y \restriction n) \in T \text{ for all } n\} . $$ {#eq:dsdt-branches}

集合$[T]$是闭集。每个闭集$F \subseteq \mathcal{N}^2$都有这种形式，其中$T$是所有满足$(x, y) \in F$的$(x \restriction n, y \restriction n)$构成的集合。对于$\mathcal{N}^k$的子集，我们用$\omega^k$上的树，方法相同。

设$a \in \mathcal{N}$。数与有限序列之间的关系*从$a$可判定*，如果存在一个判定它的程序。程序可以查询值$a(i)$，并且对每个输入都在有限步后停机。

::: definition def:dsdt-lightface (带参数的类)
设$a \in \mathcal{N}$。集合$A \subseteq \mathcal{N}^k$是$\Sigma^1_1(a)$，如果它是$[T]$，其中$T$是$\omega^k \times \omega$上的树，且从$a$可判定。类$\Pi^1_n(a)$、$\Sigma^1_{n + 1}(a)$和$\Delta^1_n(a)$由它按照@def:dsdt-projective中的方式取补集和投影得到。如果$a = (0, 0, 0, \dots)$，我们写$\Sigma^1_n$、$\Pi^1_n$和$\Delta^1_n$。这些细体字母是一个**lightface类**的名字，而粗体字母的类是*粗体类*。
:::

$\omega \times \omega$上的每棵树都可以从某个$a$中判定，因为一个实数可以列出其元素。因此，一个集合是$\boldsymbol{\Sigma}^1_n$当且仅当它对某个$a$是$\Sigma^1_n(a)$。但只有可数多个集合是$\Sigma^1_n$，因为程序的数量是可数的。

关于实数$x, y, \dots$的陈述*对$a$是算术的*，如果我们用“且”“或”“非”以及自然数量词，从可由程序用$x, y, \dots$和$a$的值判定的关系中得到它。@ex:dsdt-infinitely-many中的定义就是一个：对每个$n$，存在$m > n$满足$x_m = 1$。

::: proposition prop:dsdt-closure (关于类的规则)
设 $a \in \mathcal{N}$ 和 $n \ge 1$。

1. 对$a$是算术的每个集合都是$\Delta^1_1(a)$。
2. $\Sigma^1_n(a)$和$\Pi^1_n(a)$对有限并、有限交、量词“存在一个$m \in \omega$”以及“对所有$m \in \omega$”封闭。
3. $\Sigma^1_n(a)$对“存在一个$y \in \mathcal{N}$”封闭，且$\Pi^1_n(a)$对“对所有$y \in \mathcal{N}$”封闭。
4. 如果$A$属于这些类别中的某一类，且一个程序从$x$和$a$的值计算出$f(x)$的值，那么$f^{-1}(A)$也属于同一类。
5. $\Sigma^1_n(a)$和$\Pi^1_n(a)$中的集合是$\Delta^1_{n + 1}(a)$。

这些规则也适用于粗体类。$f$可以是任意连续映射，可数并和可数交不会超出$\boldsymbol{\Sigma}^1_n$和$\boldsymbol{\Pi}^1_n$。因此，每一个贝尔集都是$\boldsymbol{\Delta}^1_1$。
:::

::: proof
一种正规形式。一个集合$A$是$\Sigma^1_1(a)$当且仅当存在一个关系$R$与
$$ x \in A \iff \exists y \, \forall k \ R(x, y, k) , $$ {#eq:dsdt-normal-form}
其中，程序从$k$以及$x$、$y$和$a$的值判定$R(x, y, k)$。每棵树都给出这样一个$R$。反之，在长度为$n$的序列对$(s, t)$上运行该程序，对每个$k < n$且至多执行$n$步。如果程序要求$s$或$t$之外的项，就停止它。设$T$为程序从不回答“否”的那些对的集合。那么$T$是一棵可从$a$判定的树。对$(x, y)$来说，它是分支当且仅当$R(x, y, k)$对所有$k$成立，因为“否”会在有限步之后出现。

*$n = 1$的情形。* 我们把量词合并起来。对于“存在一个$m$”，我们在$y$前写$m$。对于“存在一个$z$”，我们把$y$和$z$编码为一个实数。对于“对所有$m$”，我们使用
$$ \forall m \, \exists y \, \forall k \ R(x, m, y, k) \iff \exists z \, \forall m \, \forall k \ R(x, m, (z)_m, k) , $$ {#eq:dsdt-skolem}
其中，可数选择为每个$y$选取一个$m$，而一对$(m, k)$的编码使两个量词中的一个成立。（对于规则1无需选择：$y$是自然数，我们取最小的那个。）“或”和“且”是关于$m \in \{0, 1\}$的量词。如果我们把一个可计算的$f(x)$放入$R$中，程序仍然能决定它。因此，规则2到4对$\Sigma^1_1(a)$成立，并由补集关系对$\Pi^1_1(a)$成立。程序能够决定的关系属于两类，因此根据规则2，每个算术集合都属于这两类。

*从$n$到$n + 1$这一步。* $\Sigma^1_{n + 1}(a)$集具有形式$\exists y \, B(x, y)$，其中$B$在$\Pi^1_n(a)$中，且$\Pi^1_n(a)$满足这些规则。用同样的公式可证它对$\Sigma^1_{n + 1}(a)$成立。

*规则5。* 我们可以添加一个不出现在其中的关于实数的量词。因此，每个$\Sigma^1_n(a)$集都是$\Pi^1_{n + 1}(a)$，每个$\Pi^1_n(a)$集都是$\Sigma^1_{n + 1}(a)$。集合$\forall k \, R$是算术集，所以它是$\Pi^1_1(a)$。因此$\exists y \, \forall k \, R$是$\Sigma^1_2(a)$，其余部分由取补集和投影归纳得出。

*粗体类。* 一个连续映射可从某个$a$计算：一个实数可以列出所有满足$f([s]) \subseteq [t]$的配对$(s, t)$。令每个$m$对应$A_m$为$\Sigma^1_n(a_m)$。一个实数$a$编码所有$a_m$以及程序的编号。于是$\{(m, x) : x \in A_m\}$是$\Sigma^1_n(a)$，规则2适用。开集和闭集是析集的@eq:dsdt-normal-form情形，其中不含$y$，因此所有博雷尔集都是析集。它们的补集是博雷尔集，因此也是析集。
:::

## 一个不是博雷尔集的析集

::: theorem thm:dsdt-analytic-not-borel (苏斯林)
存在一个$\Sigma^1_1$集$U \subseteq \mathcal{N} \times \mathcal{N}$，它对所有析集都是万有集。集合$D = \{x : (x, x) \in U\}$是析集，不是余析集，因此它不是博雷尔集。
:::

::: proof
设$(s, t) \mapsto \langle s, t \rangle$是同长度有限序列对的一个可计算编号。对$a \in \mathcal{N}$，令$T_a$为满足对所有$i \le \operatorname{len}(s)$都有$a(\langle s \restriction i, t \restriction i \rangle) = 0$的所有对$(s, t)$组成的集合。每个$T_a$都是一棵树，每棵树都是某个$a$的$T_a$。令
$$ U = \{(a, x) : \exists y \, \forall i \ a(\langle x \restriction i, y \restriction i \rangle) = 0\} . $$ {#eq:dsdt-universal}
这是@eq:dsdt-normal-form的形式，因此$U$是$\Sigma^1_1$。它的各截面是集合$[T_a]$的投影。这些就是实数上所有的析集。

由规则4，集合$D$是析集。假设它的补集是析集，那么它是某个截面$U_a$，并且
$$ a \in D \iff (a, a) \in U \iff a \in U_a \iff a \notin D , $$ {#eq:dsdt-diagonal}
矛盾。博雷尔集的补集是博雷尔集，因此是析集。所以$D$不是博雷尔集。
:::

同样的证明对每一层都适用。如果$V$对$\mathcal{N}^2$的$\boldsymbol{\Sigma}^1_n$子集是万有的，那么满足存在$y$使$(a, x, y) \notin V$成立的所有$(a, x)$的集合，对$\boldsymbol{\Sigma}^1_{n + 1}$是万有的。因此，射影层级在每一层都有新的集合。

::: check chk:dsdt-classes
1. 对于集合$x \in \mathcal{N}$，它的每个数至多出现有限次，它的定义给出的是哪一层级？
2. 为什么实数的可数集是$\boldsymbol{\Sigma}^0_2$？
3. 满足$y$是$x$的重排的对$(x, y)$组成的集合：用一个关于实数的量词把它写出来。你能不用量词也把它写出来吗？
4. 在@thm:dsdt-analytic-not-borel的证明中，为什么把$D$本身而不是它的补集代进去，得不到矛盾？
:::
