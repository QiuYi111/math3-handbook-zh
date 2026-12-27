---
title: 超积
---

@thm:lsk-compactness的证明通过推导找到了$T$的一个模型，但并没有显示出任何模型。本节直接从$T$的各个有限子集的模型出发，构造这个模型。所用的工具是超积：它把许多结构合成一个结构，在这个结构中，一个句子成立，当且仅当它在“大多数”给定的结构中成立。第二章的超滤子说明了“大多数”的含义。这里所用的超滤子引理是选择公理的一种形式，本节随意使用选择公理。

我们用$\varphi(x_1, \dots, x_n)$表示自由变量在$x_1, \dots, x_n$中的公式。对结构$\mathfrak{A}$中的元素$a_1, \dots, a_n$，当$\mathfrak{A} \models \varphi[s]$对某个赋值$s$成立，且对每个$k$都有$s(x_k) = a_k$时，记号写作$\mathfrak{A} \models \varphi[a_1, \dots, a_n]$。根据巧合引理（@thm:fol-coincidence），$s$在其他变量上的取值无关紧要。本章其余部分使用这个记号。

## 一个集合上的超滤子

设$I$为非空集合。*$I$上的超滤子*是$I$的所有子集构成的布尔代数$\mathcal{P}(I)$的一个超滤子（@def:bool-ultrafilter）。由@def:bool-filter和@prop:bool-ultrafilter-char，$I$的子集构成的集合$U$是$I$上的超滤子，当且仅当：

1. $I \in U$ 和 $\emptyset \notin U$；
2. 如果$X \in U$和$Y \in U$，那么$X \cap Y \in U$；
3. 如果$X \in U$和$X \subseteq Y \subseteq I$，那么$Y \in U$；
4. 对每个$X \subseteq I$，$X \in U$或$I \setminus X \in U$成立。

把$X \in U$读作“$X$是大的”。由第1部分和第2部分，$X$和$I \setminus X$不可能都是大的。由@prop:bool-ultrafilter-char的第3部分，如果$X \cup Y$是大的，那么$X$或$Y$是大的。对每个$i_0 \in I$，集合$\{X \subseteq I : i_0 \in X\}$是一个超滤子，称为$i_0$上的*主*超滤子。如果$\{i_0\} \in U$，那么$U$是$i_0$上的主超滤子。确实，集合$X \in U$与$\{i_0\}$相交，因为$X \cap \{i_0\} \in U$不是空的。包含$i_0$的集合也包含$\{i_0\}$，因此由第3部分，它属于$U$。$U$中的有限集是有限多个集合$\{i\}$的并，所以其中有一个属于$U$。因此，不是主的超滤子不包含任何有限集；由第4部分，它包含每个补集有限的集合。第2章末尾说明了，在每个无限集上都存在这样的超滤子。下一个引理给出我们需要的超滤子。

::: lemma lem:lsk-fip (包含一个族的超滤子)
设$\mathcal{X}$是$I$的子集组成的集合，使得$\mathcal{X}$中任意有限多个成员的任意交$X_1 \cap \dots \cap X_k$（其中$k \geq 1$）都是非空的。那么存在$I$上的超滤子$U$，满足$\mathcal{X} \subseteq U$。
:::

::: proof
设$G$是$I$的子集族$Y$，使得对某些$k \geq 1$和$X_1, \dots, X_k \in \mathcal{X}$，$Y = I$或$Y \supseteq X_1 \cap \dots \cap X_k$。则$G$是$\mathcal{P}(I)$的一个滤子：它包含$I$，对超集封闭，且若$Y \supseteq X_1 \cap \dots \cap X_k$和$Y' \supseteq X'_1 \cap \dots \cap X'_l$，则$Y \cap Y'$包含所有$X_j$与$X'_j$的交集。它是真滤子，因为每个这样的交集均非空。由超滤子引理（@thm:bool-ultrafilter-lemma），$G$包含于一个超滤子$U$，且$\mathcal{X} \subseteq G \subseteq U$。
:::

::: lean lem:lsk-fip
:::

## 结构的超积

设$(\mathfrak{A}_i)_{i \in I}$是若干个$\mathcal{L}$-结构的集合，其域为$A_i$。*积*$\prod_{i \in I} A_i$是定义在$I$上的函数$a$的集合，且满足$a(i) \in A_i$对每个$i$成立。将$I$看作一组列，其中$\mathfrak{A}_i$位于第$i$列；积中的元素$a$从每一列中选取一个元素$a(i)$。对于积中的公式$\varphi(x_1, \dots, x_n)$和$a_1, \dots, a_n$，令
$$ \| \varphi[a_1, \dots, a_n] \| = \{ i \in I : \mathfrak{A}_i \models \varphi[a_1(i), \dots, a_n(i)] \} $$
设$\varphi$成立的列的集合为。

::: definition def:lsk-ultraproduct (超积)
设$U$是$I$上的超滤子。对$a, b \in \prod_{i \in I} A_i$，当$\{i \in I : a(i) = b(i)\} \in U$成立时，记$a \sim_U b$，并把$a$的类记作$[a]$。**超积**$\prod_{i \in I} \mathfrak{A}_i / U$是$\mathcal{L}$-结构$\mathfrak{A}$，其论域为$A = \{[a] : a \in \prod_{i \in I} A_i\}$，且满足：

1. $c^{\mathfrak{A}} = [a]$，其中 $a(i) = c^{\mathfrak{A}_i}$ 对每个 $i$ 成立；
2. $f^{\mathfrak{A}}([a_1], \dots, [a_n]) = [b]$，其中 $b(i) = f^{\mathfrak{A}_i}(a_1(i), \dots, a_n(i))$ 对每个 $i$ 成立；
3. 当$\| R(x_1, \dots, x_n)[a_1, \dots, a_n] \| \in U$时，$([a_1], \dots, [a_n]) \in R^{\mathfrak{A}}$。

当所有$\mathfrak{A}_i$均为同一结构$\mathfrak{B}$时，超积称为*超幂*$\mathfrak{B}^I / U$。
:::

::: lean def:lsk-ultraproduct
:::

关系$\sim_U$是一个等价关系。它具有自反性，因为$I \in U$；由形式可知它具有对称性。由第2条和第3条可知它具有传递性，因为$\{i : a(i) = b(i)\} \cap \{i : b(i) = c(i)\} \subseteq \{i : a(i) = c(i)\}$。该定义不依赖于代表元的选取。如果对$k = 1, \dots, n$，$a_k \sim_U a'_k$，那么对一切$k$满足$a_k(i) = a'_k(i)$的列的集合是$n$个大集合的交集，因此也是大集合。在这些列中，第2条的两边相等，第3条的两边也相等。因此第2条的两个值等价，而第3条的两个集合要么都大，要么都不大，这由列表的第3条可知。

如果$U$是$i_0$的主超滤子，则$a \sim_U b$表示$a(i_0) = b(i_0)$，且超积同构于$\mathfrak{A}_{i_0}$。因此，只有非主超滤子才能产生新的结构。@fig:lsk-ultraproduct展示了各列。

::: figure fig:lsk-ultraproduct {fig=f2-lsk-ultraproduct width=0.95}
一个超积。结构$\mathfrak{A}_0, \mathfrak{A}_1, \mathfrak{A}_2, \dots$按列排列。超积中的元素$[a]$在每一列中选取一个元素；当两个这样的选取在某个大集合的列中一致时，它们表示同一个元素。句子$\sigma$在某些列中为真，在其他列中为假。它为真的列构成集合$\| \sigma \|$，而$\sigma$在超积中成立，当且仅当这个集合属于$U$。
:::

::: example ex:lsk-ultrapower-n (自然数的超幂)
设$U$是$\mathbb{N}$上的非主超滤子，设$\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$是@sec:lsk-uses中结构$\mathfrak{N}$的超幂。$\mathfrak{M}$中的元素是自然数序列$(a(0), a(1), a(2), \dots)$的等价类。根据@def:lsk-ultraproduct的第1条和第2条，数词$\bar{n}$在$\mathfrak{M}$中的值是常值序列$(n, n, n, \dots)$的等价类。设$d = [(0, 1, 2, 3, \dots)]$。对每个$n$，使$n < i$的列集合$i$的补集是有限集，因此它属于$U$，且$\bar{n}^{\mathfrak{M}} <^{\mathfrak{M}} d$。所以$d$大于所有数词，正如@prop:lsk-nonstandard-n中的元素$c$那样。下一个定理表明$\mathfrak{M}$是$\operatorname{Th}(\mathfrak{N})$的模型。
:::

## Łoś定理

各项的值逐列计算。设$t(x_1, \dots, x_n)$为项，$\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$。则$t$在$\mathfrak{A}$中于$[a_1], \dots, [a_n]$处的值为$[b]$，其中$b(i)$是$t$在$\mathfrak{A}_i$中于$a_1(i), \dots, a_n(i)$处的值。这由对$t$的归纳法，从@def:lsk-ultraproduct的第1条和第2条可得。公式的真假由超滤子决定，如下一定理所述。

::: theorem thm:lsk-los (Łoś)
设$U$是定义在$I$上的超滤子，设$\mathfrak{A} = \prod_{i \in I} \mathfrak{A}_i / U$，且设$\varphi(x_1, \dots, x_n)$为一个公式。对所有$a_1, \dots, a_n \in \prod_{i \in I} A_i$，
$$ \mathfrak{A} \models \varphi[[a_1], \dots, [a_n]] \quad \text{if and only if} \quad \| \varphi[a_1, \dots, a_n] \| \in U . $$
特别地，一个句子$\sigma$在$\mathfrak{A}$中为真，当且仅当$\{i \in I : \mathfrak{A}_i \models \sigma\} \in U$。
:::

我们称@thm:lsk-los为**Łoś定理**。我们用$\vec{a}$表示$a_1, \dots, a_n$，用$[\vec{a}]$表示$[a_1], \dots, [a_n]$。

::: proof
对$\varphi$中联结词和量词的个数进行归纳。

1. 原子公式。$\| \bot \| = \emptyset \notin U$，且$\bot$在$\mathfrak{A}$中为假。对$t = u$，$t$和$u$在$[\vec{a}]$处的值分别为$[b]$和$[b']$，而$b(i)$和$b'(i)$是第$i$列中的值。因此$\mathfrak{A} \models (t = u)[[\vec{a}]]$当且仅当$\{i : b(i) = b'(i)\} \in U$，并且这个集合是$\| (t = u)[\vec{a}] \|$。对$R(t_1, \dots, t_m)$，同样的论证使用@def:lsk-ultraproduct的第3条。
2. $\neg \varphi$。$\mathfrak{A} \models \neg \varphi[[\vec{a}]]$当且仅当$\| \varphi[\vec{a}] \| \notin U$，这由归纳假设可得。由性质列表的第1条和第4条，这当且仅当其补集$\| \neg \varphi[\vec{a}] \|$属于$U$。
3. $\varphi \wedge \psi$。$\| (\varphi \wedge \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cap \| \psi[\vec{a}] \|$。由第2条和第3条，它属于$U$当且仅当这两个集合都属于$U$。由归纳假设，这当且仅当$\mathfrak{A}$同时满足$\varphi$和$\psi$。
4. $\varphi \vee \psi$. $\| (\varphi \vee \psi)[\vec{a}] \| = \| \varphi[\vec{a}] \| \cup \| \psi[\vec{a}] \|$两个集合的并集属于$U$当且仅当其中之一属于该集合，这可由列表的第3条及@prop:bool-ultrafilter-char.
5. $\exists y \, \varphi(\vec{x}, y)$. 假设 $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}]]$。则 $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$ 对某个 $b$ 成立，且由归纳假设得 $\| \varphi[\vec{a}, b] \| \in U$。这个集合包含于 $\| \exists y \, \varphi[\vec{a}] \|$，因此属于 $U$。反之，设 $X = \| \exists y \, \varphi[\vec{a}] \| \in U$。对每个 $i \in X$，选取 $b(i) \in A_i$ 满足 $\mathfrak{A}_i \models \varphi[\vec{a}(i), b(i)]$，并对 $i \notin X$，令 $b(i)$ 为 $A_i$ 中任意元素。则 $X \subseteq \| \varphi[\vec{a}, b] \|$，所以该集合属于 $U$，且由归纳假设得 $\mathfrak{A} \models \varphi[[\vec{a}], [b]]$。因此 $\mathfrak{A} \models \exists y \, \varphi[[\vec{a}]]$。

$\varphi \to \psi$、$\varphi \leftrightarrow \psi$和$\forall y \, \varphi$的情形类似，@exr:lsk-los-forall要求读者证明它们。定理的最后一句对应情形$n = 0$。
:::

::: lean thm:lsk-los
:::

@fig:lsk-los-step展示了情况5。这是证明中唯一涉及选择的地方：每列选一个见证者，这使用了选择公理。

::: figure fig:lsk-los-step {fig=f2-lsk-los-step width=0.9}
Łoś定理中$\exists y \, \varphi$的步骤。在大集合$X = \| \exists y \, \varphi[\vec{a}] \|$的每一列$i$中，选取一个见证元$b(i)$（实心点）。在$X$之外，元素$b(i)$任意选取（空心点）。超积中的元素$[b]$与$[\vec{a}]$一起满足$\varphi$，因为$\varphi$在$X$的所有列中成立。
:::

对于超幂$\mathfrak{B}^I / U$，一个句子或在所有列中成立，或在所有列中都不成立。因此，超幂恰好满足$\mathfrak{B}$所满足的句子。在@ex:lsk-ultrapower-n中，超幂$\mathfrak{M}$是$\operatorname{Th}(\mathfrak{N})$的一个模型，且含有一个大于所有数词的元素：这是一个不需要推导、也不需要紧致性定理的非标准模型。

## 由超积得到紧致性

::: corollary cor:lsk-compactness-ultraproduct (用超积证明紧致性)
设$T$为句子集，且$T$的每个有限子集都有模型。则$T$的有限子集的模型的超积是$T$的模型。
:::

::: proof
设$I$为$T$的有限子集组成的集合，并对每个$\Delta \in I$选取$\Delta$的一个模型$\mathfrak{A}_\Delta$。对$\sigma \in T$，令$X_\sigma = \{\Delta \in I : \sigma \in \Delta\}$。这些集合中任意有限多个都有公共元素：$\{\sigma_1, \dots, \sigma_k\} \in X_{\sigma_1} \cap \dots \cap X_{\sigma_k}$。由@lem:lsk-fip，存在$I$上的超滤子$U$，它包含每个$X_\sigma$。令$\mathfrak{A} = \prod_{\Delta \in I} \mathfrak{A}_\Delta / U$。对$\sigma \in T$和$\Delta \in X_\sigma$，$\mathfrak{A}_\Delta$是$\Delta$的模型，因此$\mathfrak{A}_\Delta \models \sigma$。所以$\{\Delta : \mathfrak{A}_\Delta \models \sigma\}$包含$X_\sigma$且属于$U$。由@thm:lsk-los，$\mathfrak{A} \models \sigma$。
:::

这个证明不使用推导，并且适用于任意大小的语言。它就是 Mathlib 中的紧致性证明。它使用超滤子引理之处，正是第一个证明使用完备性定理之处。

## 展望：无穷小量

设$\mathfrak{R}$是实数域，其语言为$\{0, 1, +, -, \cdot, <\}$中的序语言；设$U$是$\mathbb{N}$上的非主超滤子。超幂$\mathfrak{R}^{\mathbb{N}} / U$满足$\mathfrak{R}$所满足的每个句子。因此，它是有序域，其中每个正元素都有平方根，且每个奇次多项式在其中都有根。元素$\varepsilon = [(1, \tfrac{1}{2}, \tfrac{1}{3}, \dots)]$是正的。对每个实数$r > 0$，满足$\tfrac{1}{i + 1} < r$的列$i$的集合只有有限个补元素，因此$\varepsilon$小于常数序列$r$所在的类。所以$\varepsilon$是无穷小正数。用这样的数代替极限做微积分，这就是非标准分析的研究内容。《N3 实分析》对此作了展望。

::: check chk:lsk-ultraproducts
1. 设$I = \{0, 1, 2\}$。证明$I$上的每个超滤子都是主超滤子。
2. 在@ex:lsk-ultrapower-n中，$[(0, 1, 0, 1, 0, 1, \dots)]$等于$\bar{0}^{\mathfrak{M}}$还是等于$\bar{1}^{\mathfrak{M}}$？在$\mathfrak{N}$中为真的哪个句子迫使二者之一成立？
3. 在证明@cor:lsk-compactness-ultraproduct时，为什么不能把$U$取为某个有限子集$\Delta$的主超滤子？
:::
