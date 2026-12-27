---
title: 练习
---

::: exercise exr:lsk-small-claims {level=1}
使用@thm:lsk-compactness或@cor:lsk-compactness-consequence。

1. 设$T$为一个理论，$\sigma$为在$T$的每个无限模型中都为真的一个句子。证明存在一个数$n$，使得$\sigma$在$T$的每个至少有$n$个元素的模型中为真。
2. 设$\mathcal{L} = \{ < \}$。证明$\operatorname{Th}(\mathbb{N}, <)$有一个模型，其中存在一个元素，它下方有无穷多个元素。
3. 设$T$有一个模型，其中对每个$n \geq 1$，$P$恰好有$n$个元素。证明$T$有一个模型，其中$P$是无限的。
:::

::: exercise exr:lsk-q-substructures {level=1}
下列$(\mathbb{Q}, <)$的子结构中哪些是初等子结构：$(\mathbb{Z}, <)$；带序的正有理数；区间$(0, 1)$内带序的有理数；集合$\{0\}$？使用塔斯基-沃特检验和@ex:lsk-q-in-r的方法。
:::

::: exercise exr:lsk-finite-filters {level=1}
设$I$是含$n$个元素的有限集。证明$\mathcal{P}(I)$的每个真滤子都是某个非空集合$X \subseteq I$的主滤子$\{ Y : X \subseteq Y \}$。计算$I$上的真滤子和超滤子的个数，并列出$I = \{0, 1, 2\}$时的情形。
:::

::: exercise exr:lsk-finite-ultrapower {level=1}
设$\mathfrak{A}$是有限结构，$U$是集合$I$上的超滤子。证明@prop:lsk-diagonal的对角嵌入是从$A$到$A^I / U$的双射。因此$\mathfrak{A}^I / U \cong \mathfrak{A}$。提示：函数$a \colon I \to A$只取有限多个值。
:::

::: exercise exr:lsk-finite-variants {level=2}
设$\mathcal{L}$为一种语言。

1. 证明不存在一组句子，其模型恰好是元素个数为偶数的有限结构。
2. 证明无限结构是$\{ \lambda_n : n \geq 1 \}$的模型，但不是有限句集的模型。
:::

::: exercise exr:lsk-char-zero {level=2}
证明不存在$\mathcal{L}_{\mathrm{ring}}$的有限句子集，使其模型恰好是特征为$0$的域。提示：有限句子集可以用一个句子代替，而@prop:lsk-char-p适用于这个句子。
:::

::: exercise exr:lsk-shifted-n {level=2}
设$\mathfrak{B} = (\mathbb{N}, <)$，设$\mathfrak{A}$是它在$\mathbb{N} \setminus \{0\}$上的子结构。证明$n \mapsto n - 1$是从$\mathfrak{A}$到$\mathfrak{B}$的同构，所以$\mathfrak{A} \equiv \mathfrak{B}$。然后给出一个公式$\varphi(x)$和一个元素$a \in A$，使得$\mathfrak{A} \models \varphi[a]$成立而$\mathfrak{B} \models \varphi[a]$不成立。塔斯基-沃特检验漏掉了哪个见证？
:::

::: exercise exr:lsk-char-p-converse {level=2}
设$\sigma$是$\mathcal{L}_{\mathrm{ring}}$的句子，并且对无穷多个素数$p$，它在每个特征为$p$的域中都为真。用@prop:lsk-char-p证明$\sigma$在某个特征为$0$的域中为真。举一个例子，说明$\sigma$不必在每个特征为$0$的域中都为真。
:::

::: exercise exr:lsk-compute {level=2 compute=true}
编写一个程序，用来评估语言$\{0, 1, +, \cdot\}$的句子在$\mathbb{F}_p$中的真假，例如使用 examples/F2/fol 中的`Structure`和`True`。对每个素数$p < 200$，评估：$\neg (1 + 1 = 0)$；$\exists x \, (x \cdot x = 1 + 1)$；$\exists x \, (x \cdot x + 1 = 0)$；$\exists x \, (x \cdot x + 1 + 1 = 0)$；后三者的析取；$\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$；$\forall x \, (x \cdot x \cdot x = x)$；$\forall x \, \exists y \, (y \cdot y \cdot y = x)$；$\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$。在你的数据中，哪些句子对所有足够大的$p$都成立？其中哪些在$\mathbb{Q}$中成立？与@prop:lsk-char-p和@exr:lsk-char-p-converse比较，并找出倒数第二个句子在哪些素数处不成立的规律。
:::

::: exercise exr:lsk-ultrapower-order {level=2}
设$\mathfrak{M} = \mathfrak{N}^{\mathbb{N}} / U$如@ex:lsk-ultrapower-n所述，其中$d = [(0, 1, 2, 3, \dots)]$和$e = [(0, 2, 4, 6, \dots)]$。证明$d + d = e$和$d < e$在$\mathfrak{M}$中成立。句子$\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$在$\mathfrak{N}$中为真。证明：若偶数集合属于$U$，则$d$在$\mathfrak{M}$中是偶数，否则是奇数。
:::

::: exercise exr:lsk-los-forall {level=3}
完成@thm:lsk-los的证明：证明$\varphi = (\psi \to \chi)$、$\varphi = (\psi \leftrightarrow \chi)$和$\varphi = \forall y \, \psi$三种情形。使用@sec:lsk-ultraproducts中列出的超滤子性质。每种情形用到了哪个性质，哪种情形对不是超滤子的滤子会不成立？
:::

::: exercise exr:lsk-automorphisms {level=3}
设$\mathfrak{A} \subseteq \mathfrak{B}$。假设对每个有限集合$F \subseteq A$和每个$b \in B$，都存在从$\mathfrak{B}$到$\mathfrak{B}$的同构$h$，使得对每个$a \in F$和$h(b) \in A$，都有$h(a) = a$。证明$\mathfrak{A} \preccurlyeq \mathfrak{B}$。说明@ex:lsk-q-in-r和@exr:lsk-q-substructures如何使用这一结论。
:::

::: exercise exr:lsk-elementary-union {level=3}
设$\mathfrak{A}_0 \preccurlyeq \mathfrak{A}_1 \preccurlyeq \mathfrak{A}_2 \preccurlyeq \dots$是$\mathcal{L}$-结构的链，又设$\mathfrak{A}$是$A = \bigcup_k A_k$上的结构，且它在$A_k$上与每个$\mathfrak{A}_k$一致。证明对每个$k$，$\mathfrak{A}_k \preccurlyeq \mathfrak{A}$成立。通过对$\varphi$归纳证明：对$A_k$中的$\vec{a}$，$\mathfrak{A}_k \models \varphi[\vec{a}]$当且仅当$\mathfrak{A} \models \varphi[\vec{a}]$。
:::

::: exercise exr:lsk-finite-below {level=3}
设$\mathcal{L} = \{ < \}$。证明不存在一组句子，其模型恰好是每个元素下方只有有限多个元素的线性序。与@prop:lsk-well-order-not-axiomatizable比较：这两个类中哪一个包含另一个？
:::

::: exercise exr:lsk-connected {level=3}
设$\mathcal{L} = \{ E \}$，其中含一个二元关系符号。图是满足以下句子的模型：$E$是对称的且非自反的；当任意两个顶点都可由一条沿$E$的有限路径连接时，称它是连通的。证明不存在$\mathcal{L}$的句子集，其模型恰好是连通图。加入常量$c$和$d$，并对每个$n$加入句子$\delta_n$，它表示从$c$到$d$不存在长度为$n$的路径。对有限子集，使用顶点很多的路径来构造。
:::

::: exercise exr:lsk-los {level=4 source=los1955}
阅读文献@los1955中关于超积的定理陈述。用@def:lsk-ultraproduct中的记号写出它，并把它与@thm:lsk-los的假设作比较。然后证明超幂情形下该定理的如下形式：对每个公式$\varphi(x_1, \dots, x_n)$和$a_1, \dots, a_n \in B^I$，集合$\| \varphi[a_1, \dots, a_n] \|$属于$U$当且仅当$\mathfrak{B}^I / U \models \varphi[[a_1], \dots, [a_n]]$。用归纳法给出证明，只使用连接词$\neg$和$\wedge$以及量词$\exists$。
:::

::: exercise exr:lsk-skolem {level=4 source=skolem1934}
在@skolem1934中，从一个$\mathbb{N}$上的函数构造出一个结构，它满足算术真句子，且不与$\mathfrak{N}$同构，而且不使用超滤子。证明替换超滤子的那一步。设$S_0, S_1, S_2, \dots$是$\mathbb{N}$的一列子集。构造一个无限集合$J \subseteq \mathbb{N}$，使得对每个$k$，$J \cap S_k$是有限的，或$J \setminus S_k$是有限的。提示：选取无限集合$J_0 \supseteq J_1 \supseteq \dots$，使得$J_{k + 1} \subseteq S_k$或$J_{k + 1} \cap S_k = \emptyset$，再从每个集合中各取一个元素。然后解释：对于可数多个集合$\| \varphi[f_1, \dots, f_n] \|$，当$f_i$是某个可数函数集合中的元素时，这样的$J$为什么能在@thm:lsk-los中充当$U$。
:::

::: exercise exr:lsk-lowenheim {level=4 source=lowenheim1915}
阅读[@lowenheim1915]主定理的陈述，它用关系演算写成。用本章的语言证明它的下述情形。设$\mathcal{L}$只含关系符号，并设$\sigma = \forall x \, \exists y \, \varphi(x, y)$与$\varphi$都是无量词的。设$\mathfrak{B}$是$\sigma$、$b_0 \in B$的模型，$g \colon B \to B$是一个函数，使得对每个$b$都有$\mathfrak{B} \models \varphi[b, g(b)]$。证明$\{ b_0, g(b_0), g(g(b_0)), \dots \}$上的子结构是$\sigma$的一个可数模型。形如$\forall x \, \forall y \, \exists z \, \varphi$的句子，哪些可以用同样的方法处理？
:::
