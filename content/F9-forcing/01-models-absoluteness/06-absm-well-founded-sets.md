---
title: 良基集合
---

我们现在使用第1.2节的方法，证明基础公理不会导致矛盾，前提是其他公理不产生矛盾。在本节中，我们工作在不包含基础公理的ZF体系中。除非特别说明，否则不使用选择公理。

## 阶段之外的集合

没有基础公理，就可能存在集合$x$满足$x = \{x\}$。它唯一的元素是$x$本身。我们来找它的秩：$\operatorname{rank}(x)$是大于每个元素的秩的最小序数，因此它会大于$\operatorname{rank}(x)$。所以$x$没有秩，也不在任何阶段$V_\alpha$中。公理并不排除这样的$x$存在。引导性的证明见@exr:absm-quine-atom。

阶段$V_\alpha$通过序数上的递归定义（@def:cum-stage）。在F3中，序数被定义为被$\in$良序的传递集。因此，序数理论、序数上的递归以及阶段都不需要基础公理。同样，@prop:cum-stage-transitive和@prop:cum-rank-properties中关于阶段和秩的事实，对于属于某个阶段的集合，也不需要基础公理。

::: definition def:absm-wf (良基集的类)
设$\mathrm{WF}$是所有满足以下条件的集合$x$的类：对某个序数$\alpha$，有$x \in V_\alpha$。$\mathrm{WF}$的元素称为*良基集*。
:::

基础公理说，$\mathrm{WF}$就是全部：F3由它推出$\mathbf{V} = \mathrm{WF}$（@thm:cum-foundation-hierarchy）。

::: lemma lem:absm-wf ($\mathrm{WF}$的元素与子集)
1. $\mathrm{WF}$是传递的，并且包含所有序数。
2. 如果集合$x$是集合$\mathrm{WF}$的子集，则$x \in \mathrm{WF}$。
3. 一个集合$x$属于$\mathrm{WF}$，当且仅当关系$\in$在$\{x\} \cup \operatorname{TC}(x)$上是良基的。
:::

::: proof
*部分1。* 每个$V_\alpha$都是传递的，因此它们的并也是传递的。$\alpha$的秩是$\alpha$，所以$\alpha \in V_{\alpha + 1}$。

*部分2。* 由替换公理，$\{\operatorname{rank}(y) + 1 : y \in x\}$是一个序数集。设$\alpha$是它的上确界。那么对每个$y \in x$，有$\operatorname{rank}(y) < \alpha$。所以$x \subseteq V_\alpha$，且$x \in V_{\alpha + 1}$。

*部分3。* 设$x \in \mathrm{WF}$。由部分1，$\{x\} \cup \operatorname{TC}(x) \subseteq \mathrm{WF}$。它的非空子集$X$中有秩最小的元素$y$。没有元素$z \in X$属于$y$，否则它的秩更小。所以$y$在$X$中是$\in$-极小的。反过来，设$\in$在$\{x\} \cup \operatorname{TC}(x)$上是良基的，令$X$是其中不属于$\mathrm{WF}$的元素组成的集合。如果$X$非空，它有一个$\in$-极小元$y$。$y$的每个元素都属于$\operatorname{TC}(x)$且不属于$X$，因此属于$\mathrm{WF}$。由部分2，$y \in \mathrm{WF}$，这是矛盾。所以$X$为空，且$x \in \mathrm{WF}$。
:::

部分3解释了这个名称。对于集合$x = \{x\}$，关系$\in$在$\{x\}$上不是良基的。如果$a = \{b\}$和$b = \{a\}$，且$a \ne b$，那么$\{a, b\}$没有极小元。

## WF中所有公理都成立

::: theorem thm:absm-wf (模型 $\mathrm{WF}$)
ZF 不包含基础公理时，能证明每个 ZF 公理在 $\mathrm{WF}$中的相对形式。如果我们向该理论中加入选择公理，它也能证明选择公理在 $\mathrm{WF}$中的相对形式。
:::

这是一个模式，依照第1.2节的第一种含义：$\mathrm{WF}$不是集合。

::: proof
$\mathrm{WF}$是一个传递类，因此我们使用@prop:absm-axiom-tests中的检验方法。该命题的第2至第6部分、第8部分，第1部分的扩展性，以及第7部分的第一句话均不依赖于$\mathbf{V}$中的基础公理。这些是我们所使用的部分。在每种情况下，我们需要的集合都是$\mathrm{WF}$的子集，因而根据@lem:absm-wf的第2部分，它是$\mathrm{WF}$的一个元素。

*外延公理*成立，因为$\mathrm{WF}$是传递的。

*基础。* 设$x \in \mathrm{WF}$非空，且$y \in x$有最小秩。如果$z \in y$，那么$\operatorname{rank}(z) < \operatorname{rank}(y)$，所以$z \notin x$。因此$y \cap x = \emptyset$。

分离。集合$A \in \mathrm{WF}$的子集是集合$\mathrm{WF}$的子集。

*配对与并集。* 如果 $a, b, A \in \mathrm{WF}$，则 $\{a, b\}$ 和 $\bigcup A$ 是 $\mathrm{WF}$ 的子集。

*幂集。* 设 $A \in \mathrm{WF}$。每个 $x \subseteq A$ 是 $\mathrm{WF}$ 的子集，因此属于 $\mathrm{WF}$。所以 $\mathcal{P}(A)$ 是 $\mathrm{WF}$ 的子集。

*替换*。设$A \in \mathrm{WF}$，且设$\psi^{\mathrm{WF}}$对每个$x \in A$恰好对应一个$y \in \mathrm{WF}$。由在$\mathbf{V}$中的替换与分离，这些$y$所构成的集合$B$存在。它是$\mathrm{WF}$的一个子集。

无穷。$\omega \in \mathrm{WF}$包含所有序数。$\mathrm{WF}$

*选择公理。* 设$A \in \mathrm{WF}$是一组非空集合，设$f$是$A$的选择函数。它的元素是形如$(X, f(X))$的有序对，其中$X \in \mathrm{WF}$且$f(X) \in \mathrm{WF}$。由配对这一步，重复使用两次，可知它们属于$\mathrm{WF}$。所以$f \subseteq \mathrm{WF}$。
:::

::: corollary cor:absm-foundation-consistent (基础是无害的)
如果ZF在不包含基础公理的情况下是一致的，那么ZF是一致的。如果ZFC在不包含基础公理的情况下是一致的，那么ZFC是一致的。
:::

::: proof
应用@thm:absm-relative-consistency。对于第一个命题，$S$是ZF，$T$是不含基础公理的ZF，而$N$是$\mathrm{WF}$。$T$证明$\mathrm{WF}$非空，因为$\emptyset \in V_1$。由@thm:absm-wf，$T$证明了$S$的每条公理在$\mathrm{WF}$中成立。第二个命题同理，只需在两个理论中都加上选择公理。
:::

在第二章和第三章中，类$\mathbf{L}$取代了$\mathrm{WF}$。从下一节起，我们像F3那样再次假设基础公理，于是$\mathbf{V} = \mathrm{WF}$。

::: check chk:absm-well-founded-sets
1. 设$a = \{b\}$和$b = \{a\}$满足$a \ne b$。下列集合$a$、$\{a, 1\}$、$\emptyset$和$a \cap b$中，哪些属于$\mathrm{WF}$？
2. 兰兰证明@thm:absm-wf时，除了替换步骤本身，还在何处用到了$\mathbf{V}$中的替换？
3. 推论中为何不能用集合$V_\alpha$代替$\mathrm{WF}$？
:::
