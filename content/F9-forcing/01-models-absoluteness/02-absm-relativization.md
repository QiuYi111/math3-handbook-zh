---
title: 一个类中的真实性
---

一个句子在类$M$中为真，是指当每个量词仅针对$M$中的元素时，该句子为真。本节将这种理解形式化为对公式的操作。然后它说明，若某个公理在某一类中为真，则可由此得到一致性证明。

## 一个类的量词

所有公式都是集合论的公式（@def:zfc-formula）：除了逻辑符号外，只用$\in$和$=$。一个类$M$由公式$\mu(x)$给出，公式中或许带有一些固定不变的集合作为参数；$x \in M$表示$\mu(x)$（@def:zfc-class）。我们用$\mathbf{V}$表示所有集合构成的类，用$\mathbf{Ord}$表示所有序数构成的类。

::: definition def:absm-relativization (相对化)
设$M$为一个类，设$\varphi$为一个公式。公式$\varphi$相对于类$M$的**相对化**$\varphi^M$，是通过对$\varphi$作递归来定义的。

1. $(x \in y)^M$是$x \in y$，且$(x = y)^M$是$x = y$。
2. $(\neg \varphi)^M$是$\neg \varphi^M$，而$(\varphi \wedge \psi)^M$是$\varphi^M \wedge \psi^M$。其他的连接词遵循相同的规则。
3. $(\exists x\, \varphi)^M$是$\exists x\, (x \in M \wedge \varphi^M)$，且$(\forall x\, \varphi)^M$是$\forall x\, (x \in M \to \varphi^M)$。

对于$a_1, \dots, a_n \in M$，我们说$\varphi(a_1, \dots, a_n)$在$M$中为*真*，或在$M$中*成立*，如果$\varphi^M(a_1, \dots, a_n)$为真。
:::

在$\varphi$中被约束的变量，必须不同于$M$中公式$\mu$里的变量。如果相同，我们就先给它们改名。我们用$\exists x \in M$和$\forall x \in M$表示第3部分中的两个量词。@fig:absm-relativization展示了在公式的树状表示上所做的操作。

::: figure fig:absm-relativization {fig=f9-absm-relativization width=0.95}
左：公式$\forall x\, \exists y\, (x \in y)$的树状表示。右：它相对于$M$的相对化。每个量词都多出一个带颜色的新节点，把它的变量限制在$M$内。叶节点上的原子公式保持原样。
:::

缩写必须先展开，才能对它作相对化。例如，$x \subseteq y$表示$\forall z\, (z \in x \to z \in y)$。所以$(x \subseteq y)^M$说的是：$x$中*属于$M$*的每个元素都是$y$的元素。从$M$内部看像是子集的集合，可能并不是子集。集合的相等也会出现同样的情况。

::: example ex:absm-look-equal (两个看似相等的集合)
设$M = \{0, 1, \{0, 2\}\}$，其中$0 = \emptyset$，$1 = \{0\}$，$2 = \{0, 1\}$。集合$M$有三个元素。我们来算出它们的每一个当中，哪些元素在$M$中。

- $0$没有元素。
- $1$含有元素$0$，该元素属于$M$。
- $\{0, 2\}$包含元素$0$和$2$。只有$0$在$M$中。

所以两个集合$1$和$\{0, 2\}$不同，但它们在$M$中的元素相同。外延公理在$M$中不成立。此外，$(\{0, 2\} \subseteq 1)^M$为真，而$\{0, 2\} \subseteq 1$为假。原因在于$M$不是传递的：$2 \in \{0, 2\} \in M$，但$2 \notin M$。如果我们加入$2$，就得到传递集合$\{0, 1, 2, \{0, 2\}\}$。在它里面，四个元素从内部看也彼此不同，外延公理成立。
:::

## “模型”的两种含义

我们说$M$是某组公理的一个*模型*，如果这些公理在$M$中都为真。对于无限列表（如ZFC公理），这一点需要小心处理，因为“真”这个词被用了两次。

*对于一个类$M$。* “$M$是ZFC的一个模型”这一说法，不是集合论中的一句话。它是一个模式：对ZFC的每个公理$\sigma$，我们都有句子$\sigma^M$，并且我们声称对每一个都给出了证明。一般说来，没有一个公式能把这些句子汇集成一句话。对于$M = \mathbf{V}$，这就是塔斯基关于真值的定理，只是用集合论代替了算术（@thm:inc-tarski）。

*对于一个集合$M$。* 现在$(M, \in)$是@def:fol-structure意义上的一个结构，并且是$\mathbf{V}$的一个元素。公式可以用遗传有限集来编码。于是满足关系（@def:fol-satisfaction）通过关于编码的一次递归来定义，而“$(M, \in) \models \varphi$”是一个含两个变量$M$和$\varphi$的公式。所以“$(M, \in)$是ZFC的一个模型”是集合论中的一句话，它同时谈到所有公理。

::: lemma lem:absm-two-readings (两种读法一致)
设$\varphi(x_1, \dots, x_n)$为一个公式，设$\ulcorner \varphi \urcorner$为其编码。ZF证明：对每个非空集合$M$以及所有$a_1, \dots, a_n \in M$，
$$ \varphi^M(a_1, \dots, a_n) \iff (M, \in) \models \ulcorner \varphi \urcorner [a_1, \dots, a_n] . $$
:::

::: proof
我们对$\varphi$的长度作归纳。对原子公式，两边都表示$a_i \in a_j$或$a_i = a_j$。处理联结词的步骤，用到满足关系中关于联结词的规定。对于$\varphi = \exists x\, \psi$，左边说存在某个$a \in M$，使$\psi^M(a, a_1, \dots, a_n)$成立。右边说存在某个$a \in M$，使$(M, \in) \models \ulcorner \psi \urcorner [a, a_1, \dots, a_n]$成立。由关于$\psi$的归纳假设，这两者一致。
:::

这个引理本身也是一个模式，每一个$\varphi$对应一个定理。因此，对于一个集合$M$和一个给定的公式，“在$M$中为真”具有一个含义。对于所有公理合起来的情况，这两个含义不同，这一点将在第1.7节中再次出现。

## 由类得出一致性

一个理论是一组语句，如果无法从中推导出矛盾，则称该理论是一致的（@def:fnd-consistent-theory）。我们希望证明理论$S$是一致的。我们将它与一个我们已信任的理论$T$进行比较。

::: theorem thm:absm-relative-consistency (相对一致性)
设$S$和$T$是集合论语言中的理论，设$N$是由无参数公式$\nu(x)$给出的类。假设$T$证明了$\exists x\, (x \in N)$，且对$S$的每一个公理$\sigma$，$T$都证明了$\sigma^N$。若$S$不一致，则$T$也不一致。
:::

这不是关于集合的定理。它的证明是一条规则，把有限证明变成另一个有限证明。只要有算术就足以完成。第一次读这个证明比较难。你可以先接受这个结论，到第2章之前再回来细看。

::: proof
我们像F2第6章那样使用自然演绎法。该语言没有函数符号，所以每个项都是变量。对一个有限的变量集$W$，令$\nu(W)$为假设$\nu(w)$中满足$w \in W$的那些假设组成的集合，令$\Gamma^N$为$\Gamma$中公式的相对化所组成的集合。

*主张.* 若能从$\Gamma$导出$\varphi$，则存在一个有限变量集$W$，以及从$\Gamma^N \cup \nu(W)$导出$\varphi^N$的推导。

我们对推导进行归纳，并考察其最后一条规则。如果$\varphi \in \Gamma$，则无需处理。相对化不会影响联结词和原子公式。因此，联结词和等式的规则在相对化之后仍保持有效。我们将前提集合$W$的并集取出来。剩下四个规则。

- 由$\forall x\, \varphi$推导出$\varphi[y/x]$。我们有$\forall x\, (\nu(x) \to \varphi^N)$的一个推导过程。它得出$\nu(y) \to \varphi^N[y/x]$，然后当我们将$y$加到$W$上时得到$\varphi^N[y/x]$。
- 由$\varphi$推出$\forall x\, \varphi$，其中$x$在$\Gamma$中不是自由变量。我们从$\Gamma^N \cup \nu(W)$导出$\varphi^N$。撤销$\nu(x)$，由$\Gamma^N \cup \nu(W \setminus \{x\})$得到$\nu(x) \to \varphi^N$。变量$x$在这些假设中不是自由变量，因此可以推出$\forall x\, (\nu(x) \to \varphi^N)$。
- 由$\varphi[y/x]$推导出$\exists x\, \varphi$。我们将$y$加到$W$上，并推导出$\exists x\, (\nu(x) \wedge \varphi^N)$。
- 由$\exists x\, \varphi$以及从$\varphi$和$\Gamma$推出$\psi$的推导，可推出$\psi$，其中$x$不在$\psi$和$\Gamma$中自由出现。$\psi^N$的推导用到$\varphi^N$、$\nu(W)$和$\Gamma^N$。$\varphi^N$和（若$x \in W$则）$\nu(x)$都可由唯一假设$\nu(x) \wedge \varphi^N$推出。因此同一规则适用于$\exists x\, (\nu(x) \wedge \varphi^N)$，而$x$留下$W$。

这证明了该命题。现在设$S$不一致。某个矛盾的推导只用到$S$的有限多个公理$\sigma_1, \dots, \sigma_k$。该命题给出从$\sigma_1^N, \dots, \sigma_k^N$和$\nu(w_1), \dots, \nu(w_m)$推出同一矛盾$\bot$的推导。公式$\sigma_i^N$都是句子，因此$w_1$只在$\nu(w_1)$中自由出现。由$\exists x\, \nu(x)$、按上面最后一条规则，可不带假设$\nu(w_1)$得到$\bot$。我们对$w_2, \dots, w_m$重复此过程。因此$\bot$可由$\sigma_1^N, \dots, \sigma_k^N$和$\exists x\, \nu(x)$推出。这些都是$T$的定理，所以$T$不一致。
:::

该定理大多用于反方向：如果$T$一致，则$S$一致。这也可以由模型存在定理（@thm:henk-model-existence）得出：在$T$的一个模型中，满足$\nu$的元素构成$S$的一个模型。上述证明给出了更多内容：它从$S$中的矛盾推导出$T$中的矛盾。

::: example ex:absm-infinity-independent (无穷公理无法被证明)
设$T$为 ZFC，设$S$为把无穷公理换成其否定的 ZFC。令$N = V_\omega$。ZFC 证明$V_\omega$不是空集，并且对$S$的每个公理$\sigma$都证明$\sigma^{V_\omega}$（@thm:zfc-hf-model）。所以，若 ZFC 一致，则$S$一致。因此，除非 ZFC 不一致，否则 ZFC 的其他公理证明不了无穷公理。
:::

在第二章中，$N$是可构造宇宙$\mathbf{L}$。这个类具有以下性质。

::: definition def:absm-inner-model (内模型)
一个**内模型**是满足$N$的可传递类$\mathbf{Ord} \subseteq N$，使得$N$中每个ZF公理都成立。
:::

“ZF 的每一个公理在 $N$中都成立”是一个模式。最小的内模型是 $\mathbf{L}$，如第 2.5 节所证明的，最大的内模型是 $\mathbf{V}$。内模型不能用于否定连续统假设。如果 $\mathbf{V} = \mathbf{L}$，则 $\mathbf{V}$是唯一的内模型，且连续统假设在其成立。为了否定连续统假设，我们将扩展一个可数集。

::: check chk:absm-relativization
1. 写出公式$\varphi$的$\varphi^M$：$\exists y\, \forall z\, (z \in y \leftrightarrow z \subseteq x)$。先写出符号$\subseteq$。
2. 「在集合$M = \{1, \{1\}\}$中，存在一个空集」是否成立？
3. @thm:absm-relative-consistency的哪一个假设对类$N = \emptyset$不成立？哪一个相对化公理对这个$N$成立？
:::
