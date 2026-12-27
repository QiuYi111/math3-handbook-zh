---
title: 可数传递模型
---

力迫从一个集合$M$出发，它可数、传递，并且满足我们需要的公理。本节构造这样的集合。从现在起，我们重新在ZFC中工作。

## 哪个公理很难？

在可数的传递集合中，让配对公理和无穷公理成立很容易。从$M_0 = \omega \cup \{\omega\}$开始，令$M_{n+1}$为$M_n$并上$M_n$中各元素构成的全部配对$\{a, b\}$。那么$M = \bigcup_n M_n$就是这样的集合。

同样的方法对幂集公理似乎行不通。如果加入$\mathcal{P}(\omega)$并保持传递性，那么$M$会得到$\omega$的所有子集，成为不可数集。但第1.3节的检验并不要求$\mathcal{P}(\omega)$。它只要求有一个集合$p \in M$，它包含$\omega$的子集中*位于$M$中的那些*。我们可以把大多数子集排除在外。

## 定理

::: definition def:absm-ctm (可数传递模型)
设$\Lambda$为集合论的一组语句。一个$\Lambda$的**可数传递模型**是可数且传递的集合$M$，使得$\Lambda$中的每一条语句在$M$中成立。
:::

::: theorem thm:absm-ctm (有限个语句的可数传递模型)
设$\varphi_1, \dots, \varphi_n$是ZFC所证明的语句。则ZFC可证：存在一个可数的传递集$M$，其中$\varphi_1, \dots, \varphi_n$成立。
:::

这又是一个模式，每个有限列表对应一条ZFC定理。@fig:absm-ctm展示证明的三个步骤。

::: figure fig:absm-ctm {fig=f9-absm-ctm width=0.95}
三个步骤。左：一个阶段$V_\beta$，列表在其中成立。中：$V_\beta$的可数初等子模型$N$。它有空洞，因此不传递。右：坍缩填补了空洞，得到可数传递集$M$。虚线显示$N$中的三个点移到何处。
:::

::: proof
如果列表中没有外延公理，就把它加进去。

*反射。* 由@thm:cum-reflection可知，存在一个序数$\beta$，使得$V_\beta$反射每个$\varphi_i$。语句$\varphi_i$为真，因为ZFC能证明它们。所以它们在$V_\beta$中也成立。

*可数子模型。* 根据洛文海姆-斯科伦向下定理（@thm:lsk-downward），存在可数集合$N$，满足$(N, \in) \preccurlyeq (V_\beta, \in)$。因此，语句$\varphi_i$在$N$中成立。

*坍缩。* 根据基础公理，关系$\in$在$N$上是良基的。由于外延公理在$N$中成立，它在$N$上是外延的。根据莫斯托夫斯基定理（@thm:tfr-mostowski），存在传递集$M$以及从$(N, \in)$到$(M, \in)$的同构$\pi$。同构保持所有语句的真值（@thm:fol-isomorphism-invariance）。因此，$\varphi_i$在$M$中为真。$M$可数，因为$N$可数。
:::

在最后两步中，真是指在一个集合中的满足；在第一步中，真是指相对化。@lem:absm-two-readings把两者联系起来。

::: lemma lem:absm-collapse (坍缩固定了什么)
设$N$为一个集合，使得在$(N, \in)$中扩展性成立，设$\pi: N \to M$为其坍缩。

1. 对每个$x \in N$，都有$\pi(x) = \{\pi(y) : y \in x \cap N\}$。
2. 若$T \subseteq N$是传递的，则对每个$x \in T$都有$\pi(x) = x$。
:::

::: proof
第一部分是@thm:tfr-mostowski对关系$\in$的递归。第二部分我们使用$\in$-归纳法。设$x \in T$，且对所有$y \in x$都有$\pi(y) = y$。由于$T$传递，$x \subseteq T \subseteq N$，所以$x \cap N = x$。由第一部分，$\pi(x) = \{\pi(y) : y \in x\} = x$。
:::

例如，设 $N = \{0, 2, \{2\}\}$。这里 $1$缺失，所以 $\pi(0) = 0$、$\pi(2) = \{\pi(0)\} = 1$ 和 $\pi(\{2\}) = \{1\}$。

::: corollary cor:absm-ctm-parameters (具有给定元素的模型)
设$\varphi_1, \dots, \varphi_n$为ZFC能证明的语句，设$\psi_1(\bar{x}), \dots, \psi_k(\bar{x})$为公式。ZFC证明：对每个可数传递集$T$，存在可数传递集$M$，满足$T \subseteq M$和$T \in M$，其中$\varphi_i$成立，并且对所有$\bar{a} \in T$和所有$j$，都有$\psi_j^M(\bar{a}) \iff \psi_j(\bar{a})$。
:::

::: proof
在上述证明中，取$\beta$大于$T$的秩，使得$V_\beta$也反射$\psi_j$。集合$T' = T \cup \{T\}$可数且传递，并且$T' \subseteq V_\beta$。按@thm:lsk-downward所允许的，选取$N$使$T' \subseteq N$。由@lem:absm-collapse知，$\pi$在$T'$上是恒等映射。所以$T' \subseteq M$。对$\bar{a} \in T$我们有
$$ \psi_j(\bar{a}) \iff \psi_j^{V_\beta}(\bar{a}) \iff \psi_j^N(\bar{a}) \iff \psi_j^M(\pi(\bar{a})) , $$
和 $\pi(\bar{a}) = \bar{a}$。
:::

所以，一个可数传递模型可以包含任意给定的实数，或任意给定的可数序数。但它不能同时包含全部这样的实数和序数。

## 内部与外部

::: example ex:absm-two-views (可数模型中的实直线)
设$M$是某个列表的可数传递模型，该列表包含外延、配对、并、幂集、无穷公理，以及我们下面用到的有限多个分离公理。我们比较$M$关于$\mathcal{P}(\omega)$的说法与我们在$\mathbf{V}$中知道的内容。

*幂集。* 根据@prop:absm-axiom-tests的第5部分，集合$P = \mathcal{P}(\omega) \cap M$属于$M$，而$M$说明$P$是$\omega$的幂集。在$\mathbf{V}$中，集合$P$可数，因为$M$可数。它也是无穷的，因为它包含每个$\{n\}$。所以$\mathbf{V}$中存在双射$g : \omega \to P$。

*$M$之外的一个实数。* 设
$$ d = \{n \in \omega : n \notin g(n)\} . $$
于是对每个$n$都有$d \ne g(n)$，因为$n$恰好属于这两个集合中的一个。所以$d$不在$P$中。但$d \subseteq \omega$，因此$d \notin M$。

*这个双射在$M$之外。* 如果$g$在$M$中，那么由$M$中的分离公理，$d$就会在$M$中，因为“$n \notin g(n)$”是带参数$g$的$\Delta_0$公式。所以$g \notin M$。对从$\omega$到$P$的任意函数$h \in M$作同样的论证，会得到一个集合$d_h \in P$，它不是$h$的任何取值。所以$M$说$P$不可数是对的。它的意思是，$M$中没有函数把$\omega$映满$P$。
:::

@fig:absm-two-views展示了两个视角。

::: figure fig:absm-two-views {fig=f9-absm-two-views width=0.95}
同一个集合$P = \mathcal{P}(\omega) \cap M$，从内部看和从外部看。左：$M$中的人看到，$M$中每个列表$h$都漏掉了$P$的一个元素。右：在$\mathbf{V}$中，虚线箭头表示的双射$g$覆盖整个$P$。双射$g$和对角线集合$d$都在$M$的框架之外。
:::

这种现象称为斯科伦悖论。这里没有矛盾：“不可数”是一个$\Pi_1$性质，检验它时只需在模型中向下考察。在第四章中，我们更谨慎地选取新的集合$d$，因为任意选取的集合可能破坏公理：它可能编码一个从$\omega$映满$M$的序数的双射。

## 一个模型的序数

::: proposition prop:absm-height (一个模型的高度)
设$M$是可数传递集，ZF公理在其中成立，或者其中成立的公理的某个有限列表足以完成证明。设$\alpha = M \cap \mathbf{Ord}$。

1. $\alpha$是一个可数的极限序数，大于$\omega$。它是不属于$M$的最小序数。
2. $M \subseteq V_\alpha$，并且对每个$\beta < \alpha$都有$V_\beta^M = V_\beta \cap M$。
3. $M$中被$M$称为不可数的最小序数是一个可数序数$\omega_1^M$，具有$\omega < \omega_1^M < \alpha$。
:::

::: proof
*第一部分* “$x$是一个序数”是绝对成立的，因此$\alpha$是属于$M$的所有序数的集合。它具有传递性，因为$M$具有传递性，而一个由序数组成的传递集本身就是一个序数。它可数，因为$M$是可数的。若$\beta \in M$，则由$M$中的配对与并集可得$\beta \cup \{\beta\} \in M$。所以$\alpha$是一个极限序数。由@prop:absm-axiom-tests的第7部分可知$\omega \in M$。由于$\alpha \notin \alpha$，$\alpha$不在$M$中，且所有更小的序数都在其中。

*第二部分。* 由@prop:absm-recursive-notions，秩是绝对的。所以对$x \in M$有$\operatorname{rank}(x) \in M$，由此得到$\operatorname{rank}(x) < \alpha$和$x \in V_\alpha$。$V_\beta$是所有满足$\operatorname{rank}(x) < \beta$的$x$组成的集合。在$M$中，这给出$\{x \in M : \operatorname{rank}(x) < \beta\} = V_\beta \cap M$。

*第三部分.* 赫尔特戈斯定理（@thm:crd-hartogs）在$M$中成立，如果该列表包含其证明的公理。因此，$M$有一个它称为不可数的序数。$M$中的所有序数都低于$\alpha$，所以它们是可数的。$\omega_1^M > \omega$，因为$M$包含了$\omega$上的恒等映射。
:::

@fig:absm-ctm显示$\alpha$为$M$的高度。$M$中的真正基数仅为$0, 1, 2, \dots$和$\omega$。$M$中的其他基数，如$\omega_1^M$和$\omega_2^M$，都是可数序数，而$M$将它们当作基数来使用。

## 为什么不能一次要求所有公理？

存在一个满足ZFC所有公理的模型，这是由第1.2节可知的单条语句。如果ZFC一致，它就证明不了这条语句。

::: proposition prop:absm-no-model (不存在ZFC模型的证明)
若ZFC一致，则ZFC无法证明存在一个集合$M$及其关系$E$，使得$(M, E)$是ZFC的一个模型。
:::

::: proof
如果一个理论有一个模型，那么它是一致的，且ZFC可以证明这一事实。因此，ZFC中模型存在的证明就给出了$\mathrm{Con}(\text{ZFC})$在ZFC中的证明。根据哥德尔第二定理（@thm:inc-second），ZFC则是不一致的。该定理适用于表述在算术语言中的理论。它通过ZFC所证明的关于$\omega$的算术句子来适用于ZFC，如@cor:cum-not-finite所示。
:::

一个传递模型要求的不仅是相容性。如果ZFC相容，那么根据@thm:henk-model-existence，它有一个模型$(M, E)$，但$E$不一定是良基础的。有了不可达基数，就存在一个可数的传递ZFC模型（@exr:absm-inaccessible-ctm）。

## “设$M$是ZFC的一个可数传递模型”是什么意思

讲力迫法的书在证明中总是以“设$M$是ZFC的一个可数传递模型”开头，从第4章起我们也这样做。这是一种简短的说法，意思是：

> 我们固定ZFC的一个有限公理列表$\Lambda$。它包含$M$中论证用到的公理，并且足够长。设$M$是$\Lambda$的一个可数传递模型。这样的$M$由@thm:absm-ctm保证存在。

每个论证都是一个有限文本，所以它只在$M$中用有限多条公理。我们不把该列表写出来。

这足以证明$\neg$CH 与 ZFC 一致。计划如下，5.8 节将执行这一计划。假设 ZFC 加上$\neg$CH 是不一致的。矛盾的证明只用到 ZFC 的有限多条公理$\sigma_1, \dots, \sigma_k$和$\neg$CH。对于这些$\sigma_i$，力迫法理论给出一个有限列表$\Lambda$以及在 ZFC 中的一个证明。该证明表明：每个$\Lambda$的可数传递模型$M$都有一个扩张$M[G]$，在其中$\sigma_1, \dots, \sigma_k$和$\neg$CH 成立。由@thm:absm-ctm，ZFC 可以证明存在这样的$M$。因此，ZFC 可以证明存在一个集合，其中$\sigma_1, \dots, \sigma_k, \neg$CH 全都成立。但任何集合都不是导致矛盾的语句的模型。所以 ZFC 是不一致的。

没有哪一步假定存在ZFC的传递模型。

::: check chk:absm-ctm
1. 在证明@thm:absm-ctm的三个步骤中，哪一步需要“外延公理”在列表中？
2. 设 $N = \{0, \{0\}, \omega\}$。求坍缩 $\pi(\omega)$。$N$ 是否是某个 $V_\beta$ 的初等子模型？
3. $M$是一个很长的公理列表的可数传递模型。$M$是否包含每个自然数的有限集？是否包含每个程序能列出的自然数集？
4. 一个学生说：“ZFC能证明其每一个公理，且对于任意有限个公理的列表，ZFC都能证明存在一个模型。由紧致性，ZFC能证明自身有模型。” 错误出在哪里？
:::
