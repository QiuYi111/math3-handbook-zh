---
title: 滤子、超滤子和斯通定理
---

无限布尔代数可能没有原子，所以@thm:bool-finite-representation的证明不能推广。M. H. Stone 在 1936 年证明，每个布尔代数都同构于一个集合代数[@stone1936]。他的证法用极大理想代替原子，而我们使用其对偶概念。有限代数中的一个原子$a$由位于它上方的所有元素所组成的集合决定，这些集合有一种描述，在每个布尔代数中都有意义。它们就是超滤子。

## 滤子

::: definition def:bool-filter (滤子)
布尔代数$B$的一个**滤子**是子集$F \subseteq B$，满足：$1 \in F$；若$a, b \in F$，则$a \wedge b \in F$；若$a \in F$且$a \leq b$，则$b \in F$。若$0 \notin F$，则称该滤子是真滤子。
:::

::: lean def:bool-filter
:::

滤子是一组“大”元素，当它不包含所有元素时就是真滤子。例子：

1. 对每个$a \in B$，集合$\{b : a \leq b\}$是滤子，称为由$a$生成的主滤子。当$a \neq 0$时，它是真滤子。
2. 在$\mathcal{P}(\mathbb{N})$中，余有限集构成一个非主的真滤子。
3. 在$\mathcal{L}_V$中，对公式集$\Gamma$，满足$\Gamma \models \varphi$的等价类$[\varphi]$构成一个滤子。由@prop:plf-consequence-unsat，它恰好当$\Gamma$可满足时为真滤子。

对偶概念是理想：它含有$0$，对$\vee$封闭，并对“下方”封闭。

若$F$是滤子，且$b \in B$，则集合$\{c : u \wedge b \leq c \text{ for some } u \in F\}$是滤子。它是包含$F$和$b$的最小滤子，即由$F$和$b$生成的滤子。它恰好在每个$u \in F$都满足$u \wedge b \neq 0$时是真滤子。

## 超滤子

::: definition def:bool-ultrafilter (超滤子)
$B$的**超滤子**是一个真滤子$U$，它不包含于任何其他真滤子中。我们用$\operatorname{Ult}(B)$表示$B$的超滤子的集合。
:::

::: lean def:bool-ultrafilter
:::

所以，超滤子是全体真滤子所成的集合在$\subseteq$下的极大元。在有限布尔代数中，超滤子就是由原子生成的主滤子（@fig:bool-ultrafilter）。

::: figure fig:bool-ultrafilter {fig=f2-bool-ultrafilter width=0.55}
立方体$\mathcal{P}(\{a, b, c\})$标出了包含$a$的超滤子。它是位于原子$\{a\}$之上的元素集合，且对于每一对$A$及其补集，恰好包含其中一个。
:::

::: proposition prop:bool-ultrafilter-char (超滤子)
设$U$是$B$的真滤子，则以下条件等价：

1. $U$是一个超滤子；
2. 对每个$a \in B$，$a \in U$或$a' \in U$；
3. 对所有$a, b \in B$，若$a \vee b \in U$则$a \in U$或$b \in U$。
:::

::: proof
我们证明 1 与 2 等价；@exr:bool-ultrafilter-char再加证 3。设$U$是超滤子，且$a \notin U$。由$U$和$a$生成的滤子比$U$大，所以它不是真滤子，于是对某个$u \in U$有$u \wedge a = 0$。于是$u = u \wedge (a \vee a') = u \wedge a'$，所以$u \leq a'$且$a' \in U$。反之，设$U$满足 2，并设$G \supseteq U$是包含某个$a \in G \setminus U$的滤子。于是$a' \in U \subseteq G$，所以$0 = a \wedge a' \in G$，且$G$不是真滤子。
:::

::: lean prop:bool-ultrafilter-char
:::

超滤子也可以用另一种方式刻画为到$\mathbf{2}$的同态。若$g \colon B \to \mathbf{2}$是同态，则$\{a : g(a) = 1\}$是超滤子。若$U$是超滤子，则定义函数：$a \in U$时取$g_U(a) = 1$，否则取$g_U(a) = 0$。这个函数是同态：它保持$\wedge$，因为$U$是滤子；它保持补，依据是@prop:bool-ultrafilter-char。对于$\mathcal{L}_V$，这说明超滤子又是真值赋值：$v$给出由$v$所满足的公式的等价类构成的超滤子。

## 超滤子引理

::: lemma lem:bool-ultrafilter-exists (超滤子引理，可数情形)
设$B$为一个可数的布尔代数。每个$B$的真滤子$F$都包含在一个超滤子中。
:::

::: proof
把 $B$ 的元素列成 $b_0, b_1, b_2, \dots$。设 $F_0 = F$。给定一个真滤子 $F_k$，如果它真，则令 $F_{k+1}$ 为由 $F_k$ 和 $b_k$ 生成的滤子，否则为由 $F_k$ 和 $b_k'$ 生成的滤子。在这种情况下第二个是真滤子：如果 $u \wedge b_k = 0$ 和 $w \wedge b_k' = 0$ 与 $u, w \in F_k$，那么 $u \leq b_k'$ 和 $w \leq b_k$，所以 $u \wedge w \leq b_k' \wedge b_k = 0$ 和 $0 \in F_k$，这是假的。

设$U$为链$F_0 \subseteq F_1 \subseteq \dots$的并集。每个滤子条件最多涉及两个元素，它们位于一个$F_k$中，因此$U$是一个滤子，且$0 \notin U$成立。对每个$k$，$b_k$或$b_k'$属于$F_{k+1} \subseteq U$。由@prop:bool-ultrafilter-char知，$U$是一个超滤子。
:::

::: lean lem:bool-ultrafilter-exists
:::

这个证明按列表顺序对每个元素作一次决定。对于不可数的$B$，例如$\mathcal{P}(\mathbb{N})$，不存在这样的列表。引理仍然成立，但它的证明需要佐恩引理，本章的“链接”一节给出了证明。

## 斯通表示定理

::: theorem thm:bool-stone (斯通表示定理)
设$B$是布尔代数，其中每个真滤子都包含于某个超滤子中，例如可数布尔代数。设$X = \operatorname{Ult}(B)$和$s(a) = \{U \in X : a \in U\}$。则$s$是从$B$到$\mathcal{P}(X)$的单射同态。因此$B$与$X$的子集所成的布尔代数$s(B)$同构。
:::

::: proof
对于一个超滤子$U$，$a \wedge b \in U$当且仅当$a \in U$且$b \in U$，因为$U$是滤子，所以$s(a \wedge b) = s(a) \cap s(b)$。由@prop:bool-ultrafilter-char可知，$a$和$a'$中恰好一个属于$U$，所以$s(a') = X \setminus s(a)$。因此$s$是一个同态。

设$a \neq b$。则$a \not\leq b$或$b \not\leq a$；设$a \not\leq b$。则$a \wedge b' \neq 0$，否则$a = a \wedge (b \vee b') = a \wedge b$。$a \wedge b'$的主滤子是真滤子，因此包含于某个超滤子$U$中。于是$a \in U$且$b' \in U$，所以$b \notin U$。因此$U \in s(a) \setminus s(b)$，且$s(a) \neq s(b)$。
:::

::: lean thm:bool-stone
:::

映射$s$是$B$的**斯通表示**。对于有限布尔代数$B$，超滤子就是原子的主滤子，且$s$是$h$中的映射@thm:bool-finite-representation。对于$\mathcal{L}_V$，$X$是$V$上真值赋值的集合，$s([\varphi])$是满足$\varphi$的赋值的集合。因此每个公式由满足它的赋值的集合表示，序关系$\models$变为赋值集合的包含，如第一章所述。

::: check chk:bool-ultrafilters
1. 列出 $\mathcal{P}(\{a, b, c\})$ 的超滤子。
2. $\{A \subseteq \{a, b, c\} : a \in A \text{ and } b \in A\}$是一个滤子吗？它是超滤子吗？
3. 在$\mathcal{L}_{\{p, q\}}$中，哪个超滤子对应于赋值$p = 1$、$q = 0$？说出它包含的原子。
:::
