---
title: 可定义子集
---

设$A$为集合$\{0, \{1\}\}$。公式$y \in x$对所有$x, y \in A$都为假，因此$0$和$\{1\}$在$(A, \in)$中看起来相同。一个公式$\varphi(x)$要么同时选取它们，要么都不选取。但如果该公式也涉及元素$0$，则$x = 0$选取$\{0\}$，其否定则选取$\{\{1\}\}$。于是我们得到两个无参数的子集，以及四个带一个参数的子集。F2称这样的子集为可定义的（@def:dfn-definable）。我们现在把它们归入一个集合。

设$A$为一个集合，$\varphi$为一个公式的编码，$a$是一个在$A$中取值的赋值，它在$\varphi$的所有自由变量上都有定义，可能只在$x_0$处没有定义。我们用$a[0 \mapsto b]$表示赋值$a$，其$x_0$处的值改为$b$。设
$$ D(A, \varphi, a) = \{b \in A : (A, \in) \models \varphi[a[0 \mapsto b]]\} . $$ {#eq:cstr-d}

::: definition def:cstr-def (可定义的幂集)
设$A$为一个集合。集合$A$的**可定义幂集**是
$$ \operatorname{Def}(A) = \{D(A, \varphi, a) : \varphi \text{ is the code of a formula, and } a \text{ is an assignment as above}\} . $$
它的元素是$A$中在$(A, \in)$上可由$A$中的参数定义的子集。
:::

这是ZF中的一个定义，而不是一个公理模式。其中的公式是编码，即$V_\omega$中的集合；而$(A, \in)$中的真值是一种集合之间的关系，如同第1.5节所述。公式的变量在$A$中取值，从不遍及所有集合。@fig:cstr-def-step展示了一步过程。

::: figure fig:cstr-def-step {fig=f9-cstr-def-step width=0.95}
从$A$到$\operatorname{Def}(A)$的一步，取$A = V_3$。带参数$y = 2$的公式$x \in y$选取$A$中的两个元素。它们构成的子集是$\operatorname{Def}(A)$中的一个元素。
:::

对于$A = \emptyset$，只有一个子集，且$x_0 = x_0$定义了它。所以$\operatorname{Def}(\emptyset) = \{\emptyset\}$。下一个命题包含我们经常使用的事实。

::: proposition prop:cstr-def-basic (基本性质)
设$A$为一个集合。

1. $\operatorname{Def}(A) \subseteq \mathcal{P}(A)$，且$A \in \operatorname{Def}(A)$。
2. 如果$X, Y \in \operatorname{Def}(A)$，那么$X \cup Y$、$X \cap Y$和$A \setminus X$都在$\operatorname{Def}(A)$中。
3. $A$的每个有限子集都在$\operatorname{Def}(A)$中。
4. 如果$A$是传递的，则$A \subseteq \operatorname{Def}(A)$，且$\operatorname{Def}(A)$是传递的。
:::

::: proof
第一部分从@eq:cstr-d可知，公式$x_0 = x_0$用于$A$。在第二部分中，我们首先重命名自由变量，使得两个公式仅共享$x_0$。然后，公式$\varphi \vee \psi$、$\varphi \wedge \psi$和$\neg \varphi$分别定义三个集合。在第三部分中，带有参数$a_1, \dots, a_n$的公式$x_0 = x_1 \vee \dots \vee x_0 = x_n$定义了$\{a_1, \dots, a_n\}$，而公式$x_0 \ne x_0$定义了$\emptyset$。

第4部分中，$a \in A$。由于$A$是传递的，因此$a = \{b \in A : b \in a\}$，且参数为$a$的公式$x_0 \in x_1$定义了这个集合。所以$a \in \operatorname{Def}(A)$。若现在$X \in \operatorname{Def}(A)$，则$X \subseteq A \subseteq \operatorname{Def}(A)$。因此$\operatorname{Def}(A)$是传递的。
:::

$\operatorname{Def}(A)$中无限多个集合的并集不一定在$\operatorname{Def}(A)$中。$V_\omega$的每个子集都是有限集的并，而第2.1节发现，其中大多数都是不可定义的。

## 有限集

::: proposition prop:cstr-def-finite (有限集)
设$A$为一个有限集合。

1. $\operatorname{Def}(A) = \mathcal{P}(A)$.
2. 如果$A$也是传递的，那么$A$的每个子集在$(A, \in)$上无参数可定义。
:::

::: proof
第一部分是第三部分@prop:cstr-def-basic。对于第二部分，设$A$非空。由$\in$-递归可知，对每个$a \in A$，存在一个不含参数的公式$\delta_a(v)$，它在$A$中仅对$a$成立。该公式说明$v$的元素是那些具有$\delta_b$的某些$b \in a$的集合。由于$A$是传递的，这样的$v$与$a$具有相同的元素，因此$v = a$。第1.9节使用了相同的公式。对于$X \subseteq A$，将所有满足$a \in X$的公式$\delta_a(x_0)$的析取定义为$X$。对于$X = \emptyset$，取$x_0 \ne x_0$。
:::

本节开头的集合$\{0, \{1\}\}$表明，第2部分需要集合是传递的。在传递集中，两个不同的元素在$A$中具有不同的元素，而公式$\delta_a$正是利用了这一点。在$\{0, \{1\}\}$中，集合$\{1\}$的元素$1$缺失了。

::: example ex:cstr-delta ($V_3$中的公式$\delta_a$)
我们得到$\delta_0(v)$：$\forall u\ u \notin v$。接下来，$\delta_1(v)$是$\forall u\ (u \in v \leftrightarrow \delta_0(u))$，所以$v$只包含空集，别的什么都没有。同样地，$\delta_{\{1\}}(v)$是$\forall u\ (u \in v \leftrightarrow \delta_1(u))$，而$\delta_2(v)$是$\forall u\ (u \in v \leftrightarrow \delta_0(u) \vee \delta_1(u))$。将所有部分展开后，$\delta_2$有四个量词。第2.1节中$2$的公式有两个量词。这个方法在每种情况下都能给出一个公式，但未必是最短的。
:::

## 该运算为绝对运算。

在第2.5节中，我们比较两个宇宙中的构造。为此，我们需要它们在每一步上保持一致。幂集不具备这一性质：一个可数的传递模型$M$仅包含$\omega$的可数多个子集。可定义的幂集则具备这一性质。

::: proposition prop:cstr-def-absolute (可定义幂集是绝对的)
设$M$是一个传递类，其中ZF公理体系去掉幂集公理后成立。若$A \in M$，则$\operatorname{Def}(A) \in M$，且$\operatorname{Def}^M(A) = \operatorname{Def}(A)$。
:::

::: proof
设$A \in M$，并设$S$为所有由代码和赋值组成的对$(\varphi, a)$的集合，其中代码和赋值如@def:cstr-def所述。我们使用@prop:absm-recursive-notions的第4部分。代码的集合和赋值的集合都属于$M$，并且它们在$M$中和在$\mathbf{V}$中是相同的。关系$(A, \in) \models \varphi[a]$也是如此。代码的自由变量通过对同类代码的递归给出。所以$S \in M$，并且$M$正确地解读了$S$的定义。

对于$(\varphi, a) \in S$，集合$D(A, \varphi, a)$由$M$中的分离公理可知属于$M$。公式@eq:cstr-d在$M$中和$\mathbf{V}$中对每个$b \in A$具有相同的真值。因此$M$计算出相同的集合$D(A, \varphi, a)$。由$M$中的替换公理，应用于集合$S$，得到集合
$$ \{D(A, \varphi, a) : (\varphi, a) \in S\} $$
它属于$M$。它就是$\operatorname{Def}(A)$，也是$M$所称的$\operatorname{Def}(A)$。
:::

对于$M = \mathbf{V}$，证明说明$\operatorname{Def}(A)$是一个集合，且我们无需使用幂集公理来构造它。该证明仅使用了有限多个公理，如同@rem:absm-finite-list所示。

::: remark rem:cstr-true-omega (哪些公式？)
一个不是良基础的集合论模型可能具有错误的自然数（第1.7节）。那么它也会有符号数错误（即自然数错误）的“公式”，且它的$\operatorname{Def}(A)$中可能包含没有真公式能定义的集合。如命题所述的传递$M$包含真实的$\omega$和真实的$V_\omega$。所以它的编码就是我们可以写出的公式的编码。
:::

::: pitfall
在$\operatorname{Def}(A)$中，“可定义”是指在集合$A$上可定义。第2.1节中的集合$D$由关于$V_\omega$的集合论公式描述，但它不在$\operatorname{Def}(V_\omega)$中。参数也无济于事。@prop:cstr-def-finite的证明中用于$\delta_a$的递归在$V_\omega$中也成立。每个$a \in V_\omega$是唯一满足$\delta_a$的集合，因此可以用$\delta_a$代替参数$a$。读到“可定义”时，要问：在哪个结构上可定义，用了哪些参数。
:::

::: check chk:cstr-definable
1. 求 $\operatorname{Def}(\{\emptyset\})$ 和 $\operatorname{Def}(\operatorname{Def}(\{\emptyset\}))$。
2. 写出针对集合$\{0, 1, \{1\}\}$的$\delta_{\{1\}}$，并将所有部分展开。它有多少个量词？
3. 设$A$为无穷集。$A$的每个子集是否都在$\operatorname{Def}(A)$中？先考虑补集有限的子集。
4. @prop:cstr-def-absolute的证明在何处使用了$M$中的替换？
:::
