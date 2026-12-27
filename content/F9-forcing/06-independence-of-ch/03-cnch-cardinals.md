---
title: 没有基数会丢失
---

设$G$在$\operatorname{Fn}(\omega \times \omega, 2)$上关于$M$是通用的，有$g_0, g_1, \dots$行。对每个$n$，令$f(n)$为第$1$列在第$n$行中的元素。位于$M$中的人无法得知函数$f: \omega \to \omega$。但此人能说些什么关于$f(3)$呢？若条件$p = \{((3, 0), 0), ((3, 1), 0), ((3, 4), 1)\}$在$G$中，则$f(3)$是$2$、$3$或$4$。这些是位于$p$下方的条件所允许的值。因此，$M$对$f(3)$具有一个*可能值集合*，且对每个$n$都有一个这样的集合。所有集合的列表在$M$中，尽管$f$不在其中。

## 可能的取值很少

现在设$f$是$M[G]$中任意一个从$M$到其自身的函数。若该偏序集在$M$中满足ccc性质，则每个可能取值的集合都是可数的。这正是下一个引理的内容，而@fig:cnch-approximation说明了这一点。

::: figure fig:cnch-approximation {fig=f9-cnch-approximation width=0.9}
一个新函数$f$及其在$M$中的近似值。在每个点$a$上，存在可数集合$F(a)$，包含所有可能的取值。函数$F$属于$M$。函数$f$的图像从每个集合中取一个元素，而只有$M[G]$知道是哪一个。
:::

::: lemma lem:cnch-approximation (可数近似)
设$\mathbb{P} \in M$在$M$中具有ccc性质，且$G$关于$\mathbb{P}$在$M$上为通用。设$A, B \in M$，且$f \in M[G]$是从$A$到$B$的函数。则存在一个定义域为$A$的函数$F \in M$，使得对每个$a \in A$，都有

1. $f(a) \in F(a) \subseteq B$，以及
2. $F(a)$在$M$中是可数的。
:::

::: proof
设$\dot{f} \in M^{\mathbb{P}}$是一个名称，且满足$\dot{f}_G = f$。由@thm:fnam-truth可知，存在一个$p \in G$，它迫使“$\dot{f}$是从$\check{A}$到$\check{B}$的函数”。对于$a \in A$，设
$$ F(a) = \{b \in B : \text{some } q \le p \text{ forces } \dot{f}(\check{a}) = \check{b}\} . $$ {#eq:cnch-possible}
由@thm:fnam-definability可知，这是$M$中的一个定义。因此$F \in M$。

*正确值就在那里。* 设$b = f(a)$。某个$r \in G$迫使$\dot{f}(\check{a}) = \check{b}$。设$q \in G$是$p$和$r$的公共扩展。则$q \le p$，且$q$迫使$\dot{f}(\check{a}) = \check{b}$。因此$b \in F(a)$。

*值很少。* 我们在$M$中论证。固定$a \in A$，对每个$b \in F(a)$选择一个条件$q_b \le p$，它迫使$\dot{f}(\check{a}) = \check{b}$。设$b \ne b'$。$q_b$和$q_{b'}$若有公共扩展，就会迫使函数$\dot{f}$在$\check{a}$处取两个不同的值。所以$q_b \perp q_{b'}$。因此，各个$q_b$两两不同，$\{q_b : b \in F(a)\}$是一个反链。由ccc，它可数。所以$F(a)$可数。
:::

滤波器$G$仅出现在$p$的选择中。之后一切都在$M$中发生。

::: example ex:cnch-approximation (有与没有ccc)
对于本节开头的函数$f$，空条件迫使$\dot{f}$是一个函数，并且对每个$n$，它留下$F(n) = \omega$。正如引理所说，这是一个可数集。

现在设$g$是由$\operatorname{Fn}(\omega, \omega_1^M)$给出的从$\omega$到$\omega_1^M$的满射。每个条件$p$都是有限的，因此对几乎所有的$n$，$g(n)$都是开放的。对于这些$n$，可能取值的集合就是整个$\omega_1^M$。如果存在如引理所述的$F$，那么$\omega_1^M$就是各集合$F(n)$的并集。在$M$中，这是可数个可数集的并集，不可能。所以这个偏序集不满足引理。由@prop:cnch-ccc的第2部分，它不满足ccc性质。
:::

## 基数与共尾数保持不变

假设$M[G]$有一个从$\omega$到$\omega_1^M$的满射。根据引理，$\omega_1^M$将是可数多个集合$F(n)$的并集，每个集合$M$中都是可数的，且这些集合组成的族属于$M$。这是不可能的，因为$M$知道可数多个可数集的并集仍是可数的。该定理的证明就是这一论证对所有正则基数的推广。

::: theorem thm:cnch-ccc-cardinals (具有ccc性质的偏序集保持基数)
设$\mathbb{P} \in M$在$M$中具有ccc性质，且$G$是$\mathbb{P}$上的$M$-通用滤子。

1. 对每个极限序数$\lambda \in M$，$\lambda$的共尾数在$M$和$M[G]$中是相同的。
2. $M$和$M[G]$有相同的基数，且对每个序数$\alpha \in M$，$\omega_\alpha^{M[G]} = \omega_\alpha^M$都成立。
:::

::: proof
*第一步：$M$的一个不可数正则基数$\kappa$，在$M[G]$中仍是正则的。* 设$\delta < \kappa$，并设$f \in M[G]$是从$\delta$到$\kappa$的函数。我们证明$f$在$\kappa$中有界。取$F \in M$如@lem:cnch-approximation所述，其中$A = \delta$、$B = \kappa$。我们在$M$中论证。对每个$a < \delta$，集合$F(a)$是$\kappa$的可数子集。由于$\operatorname{cf} \kappa = \kappa > \omega$，由@lem:cof-bounded可知该集合有界。设$h(a) < \kappa$为不小于其所有元素的最小序数。集合$\{h(a) : a < \delta\}$的元素少于$\kappa$个，所以它也有界，设其上界为$\beta < \kappa$。现在$f(a) \in F(a)$给出：对每个$a < \delta$，都有$f(a) < \beta$。

所以在$M[G]$中，从序数$\delta < \kappa$到$\kappa$的函数都不是共尾的。因此在$M[G]$中$\operatorname{cf} \kappa = \kappa$。共尾数是一个基数（@prop:cof-cof-cof），所以$\kappa$是$M[G]$中的正则基数。

*第二步：第一部分。* 设$\lambda \in M$是极限序数，且设$\kappa = \operatorname{cf} \lambda$，其中$M$。在$M$中存在严格递增的共尾函数$h: \kappa \to \lambda$。在$M[G]$中，它仍是这样的函数。我们在$M[G]$中比较$\lambda$和$\kappa$关于@lem:cof-any-map的共尾数。若$c: \delta \to \kappa$在$\kappa$中共尾，则$h \circ c$在$\lambda$中共尾。若$c: \delta \to \lambda$在$\lambda$中共尾，则将$a$映为满足$h(\xi) \ge c(a)$的最小$\xi$的映射在$\kappa$中共尾。所以两种共尾数在$M[G]$中相等。在$M$中，$\kappa$是$\omega$或一个不可数正则基数。两种情况下都有$M[G]$中的$\operatorname{cf} \kappa = \kappa$，其中对$\omega$，因为它在每个传递模型中是$\omega$，其余情形由第一步得证。

*步骤3：第二部分。* 如果 $\kappa$ 不是 $M$ 中的基数，那么 $M$ 中的某个映射可以显示这一点，且该映射属于 $M[G]$。因此，$M[G]$ 中的每个基数都是 $M$ 中的基数。对于逆命题，设 $\kappa$ 是 $M$ 中的基数。如果 $\kappa \le \omega$ 成立，则它在每个传递模型中都是基数。如果 $\kappa$ 是 $M$ 中的不可数后继基数，则它在 $M$（@thm:cof-successor-regular）中是正则的。由步骤1可知，它在 $M[G]$ 中是基数。如果 $\kappa$ 是 $M$ 中的不可数极限基数，则它是 $M$ 中所有低于它的后继基数的上确界。这些后继基数属于 $M[G]$，而基数的上确界仍然是基数。

所以$M$和$M[G]$的无限基数是相同的序数，顺序也相同。无限基数$\omega_\alpha$的编号$\alpha$是它在这个序列中的位置。因此$\omega_\alpha^{M[G]} = \omega_\alpha^M$。
:::

对于在$M$中具有ccc性质的偏序集，我们可以不写模型，直接写$\omega_1$、$\omega_2$和$\aleph_\alpha$。

::: example ex:cnch-preserved (什么保持不变，什么会改变)
设$M[G]$来自$\operatorname{Fn}(\omega_2^M \times \omega, 2)$。序数$\omega_1^M$和$\omega_2^M$是它的前两个不可数基数，$\omega_\omega^M$在两个模型中的共尾数都是$\omega$。但*幂集的大小*可以改变。$M$中有一个从$\mathcal{P}(\omega) \cap M$到某个基数的双射，$M[G]$中仍有这个双射。只是，$\mathcal{P}(\omega) \cap M$不再是$\omega$的全部子集组成的集合。
:::

::: pitfall
该定理只有一个方向。在$M$中不具有ccc性质的偏序集仍可能保持所有基数。第6.6节中我们会遇到一个不具有ccc性质、却保持$\omega_1$的偏序集，后续章节中还会看到基数保持的其他原因。
:::

::: check chk:cnch-cardinals
1. 对于本节开头的函数$f$，设$p = \{((2, 0), 0), ((2, 1), 1), ((5, 3), 1)\}$。求出@eq:cnch-possible对这个$p$给出的集合$F(2)$和$F(5)$。
2. 在@lem:cnch-approximation的证明中，哪里在$M$里用到了选择公理？
3. 假设在$M$中，每个反链$\mathbb{P}$至多包含$\aleph_1$个元素。哪些大小的$F(a)$是可能的？步骤1的定理对$\kappa = \omega_1^M$是否仍然成立？对$\kappa = \omega_2^M$是否也成立？
4. 设$\mathbb{P}$在$M$中具有ccc性质。$M[G]$中能否有一个由$M$的序数组成的可数集$X$，它不包含于$M$中任何一个在$M$中可数的集合？
:::
