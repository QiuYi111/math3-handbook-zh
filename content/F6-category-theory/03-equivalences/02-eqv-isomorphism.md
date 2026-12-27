---
title: 范畴的同构
---

最严格的"相同"概念先出现。它就是第一章的同构概念，用在$\mathsf{Cat}$中。

## 定义

::: definition def:eqv-isomorphism (范畴的同构)
函子$F \colon \mathcal{C} \to \mathcal{D}$是**范畴同构**，如果存在函子$G \colon \mathcal{D} \to \mathcal{C}$使得$G \circ F = 1_{\mathcal{C}}$且$F \circ G = 1_{\mathcal{D}}$。此时$\mathcal{C}$和$\mathcal{D}$同构，记作$\mathcal{C} \cong \mathcal{D}$。
:::

::: lean def:eqv-isomorphism
:::

这个定义对大型范畴也成立，例如$\mathsf{Ab}$，尽管$\mathsf{Cat}$只对小型范畴成立。这些等式是函子的等式：$G(F(X)) = X$对每个对象成立，$G(F(f)) = f$对每个态射成立。

::: proposition prop:eqv-iso-bijective (同构是双射)
函子$F \colon \mathcal{C} \to \mathcal{D}$恰好是范畴的同构，当且仅当它在对象上是双射且完全忠实。
:::

::: proof
如果$G$是逆函子，则$G$是$F$在对象上的逆映射，且$f \mapsto F(f)$在每个同态集上有逆映射$g \mapsto G(g)$。反之，设$F$在对象上是双射且完全忠实。设$G$为对象上的逆映射。对$\mathcal{D}$中的$g \colon Y \to Y'$，令$G(g)$为唯一满足$F(f) = g$的态射$f \colon G(Y) \to G(Y')$。则$F(G(g' \circ g)) = g' \circ g = F(G(g') \circ G(g))$，且$F$忠实，所以$G(g' \circ g) = G(g') \circ G(g)$。同理$G(1_Y) = 1_{G(Y)}$。因此$G$是函子，且由构造可知两个复合都是恒等函子。
:::

::: lean prop:eqv-iso-bijective
:::

## 例

::: proposition prop:eqv-ab-zmod (阿贝尔群是Z-模)
范畴$\mathsf{Ab}$与范畴$\mathsf{Mod}_{\mathbb{Z}}$同构。
:::

::: proof
一个阿贝尔群$A$是一个$\mathbb{Z}$-模，且标量乘法唯一：$n a = a + \dots + a$，其中$n$个项对应$n > 0$、$0 a = 0$和$(-n) a = -(n a)$。事实上，模的公理迫使$1 a = a$和$(m + n) a = m a + n a$成立，而对$n$归纳，就知道它们确定了所有$n a$。反过来，这种乘法满足公理；例如$n(a + b) = n a + n b$成立，因为$A$可交换。因此，把$A$映到这个模的规则是从阿贝尔群到$\mathbb{Z}$-模的双射，其逆是遗忘函子。群同态$f$满足$f(n a) = n f(a)$，这可由对$n$归纳得到，所以它是$\mathbb{Z}$-线性的。$\mathbb{Z}$-线性映射是群同态。因此同态集相等，@prop:eqv-iso-bijective适用。
:::

::: lean prop:eqv-ab-zmod
:::

::: example ex:eqv-isomorphisms (范畴的更多同构)
1. *作用。* 对群$G$，函子范畴$[\mathsf{B}G, \mathsf{Set}]$同构于$G$-集与等变映射构成的范畴。函子是一个作用（@prop:fnt-actions），自然变换是等变映射（@ex:fnt-functor-categories）。两个对应都是双射，且保持复合。
2. *偏序。* 设$P$和$Q$是偏序集。它们的范畴之间的函子就是单调映射。该函子是范畴的同构，当且仅当它是序同构，即满足$x \le y \iff f(x) \le f(y)$的双射$f$。条件$\iff$表示完全忠实：只有当$x \to y$存在时，$f(x) \to f(y)$才存在。
3. *对偶范畴。* 对每个范畴，$(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$：把箭头反转两次，得到的对象、态射、源、目标和复合都不变。这里的同构是恒等函子。
4. *离散空间。* $\mathsf{Top}$中由所有离散空间构成的满子范畴同构于$\mathsf{Set}$。每个集合恰好有一个离散拓扑，且离散空间之间的每个映射都连续。
:::

## 同构不能做什么

范畴的同构是对象上的双射。因此它计数对象，也计数每个同构对象类中的对象。两个不同构的对象$X \ne X'$映到两个不同构的对象$F(X) \ne F(X')$。

::: proposition prop:eqv-mat-not-iso (矩阵与空间不同构) {lean="none: this library has only the first two steps of the proof, not the claim that the two categories are not isomorphic"}
范畴$\mathrm{Mat}_K$与范畴$\mathsf{FinVect}_K$不同构。
:::

::: proof
在$\mathrm{Mat}_K$中，两个同构的对象相等，因为可逆矩阵是方阵。在$\mathsf{FinVect}_K$中，空间$K$和$\{(x, x) : x \in K\} \subseteq K^2$不同构却同构。若存在范畴的同构$F \colon \mathsf{FinVect}_K \to \mathrm{Mat}_K$，它会把它们映到$\mathrm{Mat}_K$中两个不同的对象，而由@prop:fnt-preserves-iso这两个对象同构。这不可能。
:::

同样的论证表明，$\mathsf{FinSet}$不同构于它在集合$\{0, \dots, n - 1\}$上的满子范畴。两种情况的差别都在于副本：一个范畴保留一个对象的许多同构副本，另一个只保留一个。下一节给出一种忽略这种差别的“相同”概念。

::: check chk:eqv-isomorphism
1. 一个范畴的恒等函子是范畴的同构吗？两个范畴同构的复合仍是范畴的同构吗？
2. 设$P$为偏序集$\{0, 1\}$加上$0 < 1$，$Q$为偏序集$\{0, 1\}$加上$1 < 0$。它们的范畴同构吗？
3. 为什么$\mathsf{Ab}$作为$\mathsf{Grp}$的子范畴不是范畴的同构，尽管它是完全忠实的？
:::
