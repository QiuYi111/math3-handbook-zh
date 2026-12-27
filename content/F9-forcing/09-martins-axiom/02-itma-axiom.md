---
title: 马丁公理
---

Rasiowa-Sikorski 引理是关于每一个偏序集和可数多个稠密集的。如果我们要求更多的稠密集，就必须付出代价：对偏序集加上一个条件。两个小例子说明了这一点。

- 设$\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)$。对每个$\alpha < \omega_1$，令$D_\alpha$为取值为$\alpha$的条件组成的集合。对每个$n \in \omega$，令$E_n$为在$n$处有定义的条件组成的集合。一个与所有这些$\aleph_1$个稠密集都相交的滤子给出一个从$\omega$到$\omega_1$的满射函数。这样的函数不存在。
- 设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$，一个可数的偏序集。一个与$\mathbb{P}$中所有稠密集相交的滤子会给出一个函数$g: \omega \to 2$，该函数不同于每一个函数$f: \omega \to 2$，因而也不同于$g$。这样的滤子不存在。

在第一个例子中，偏序集有一个不可数的反链。在第二个例子中，稠密集太多。公理避免了这两种情况。

## 该陈述

在第9.2至9.4节中，没有模型$M$，也没有关于模型的泛型滤子。我们在 ZFC 中工作，需要时才加入假设。

::: definition def:itma-ma (马丁公理)
设 $\kappa$ 为一个无限基数。$\mathrm{MA}(\kappa)$ 是指：

设$\mathbb{P}$是一个满足可数链条件的力迫偏序集，设$\mathcal{D}$是$\mathbb{P}$的至多$\kappa$个稠密子集的集合。则存在$\mathbb{P}$上的滤子$G$，使得对每个$D \in \mathcal{D}$都有$G \cap D \ne \emptyset$。

**马丁公理**，$\mathrm{MA}$，是断言对每个无限基数$\kappa < 2^{\aleph_0}$，$\mathrm{MA}(\kappa)$成立。
:::

回想一下，这样的滤子称为$\mathcal{D}$-泛型的（@def:fpos-generic）。在分析中，人们要寻找属于许多稠密开集的点。这两个问题相互关联，第4章对可数多个集合的情形作了比较。

::: proposition prop:itma-bounds (公理的适用范围)
1. $\mathrm{MA}(\aleph_0)$成立，即使在没有ccc的偏序集中也是如此。
2. 若$\kappa < \lambda$为无限基数，则$\mathrm{MA}(\lambda)$蕴含$\mathrm{MA}(\kappa)$。
3. $\mathrm{MA}(2^{\aleph_0})$是假的。所以$\mathrm{MA}(\kappa)$蕴含$\kappa < 2^{\aleph_0}$。
4. CH 蕴含 $\mathrm{MA}$。
:::

::: proof
*第1部分* 是@lem:fpos-rasiowa-sikorski。

*第2部分.* 至多$\kappa$个稠密集组成的集合至多有$\lambda$个元素。

*第3部分.* 设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$。它是可数的，所以其中每个反链都是可数的。对每个$n \in \omega$，令$E_n = \{p : n \in \operatorname{dom}(p)\}$。对每个$f: \omega \to 2$，令
$$ D_f = \{p : p(n) \ne f(n) \text{ for some } n \in \operatorname{dom}(p)\} . $$
这些集合是稠密的：一个有限函数可以在一个未定义的位置上扩展，取任意想要的值。这样的集合有$\aleph_0 + 2^{\aleph_0} = 2^{\aleph_0}$个。假设滤子$G$与它们都相交。$G$中任意两个元素都有公共扩张，所以$g = \bigcup G$是一个函数。它在整个$\omega$上有定义，因为$G$与每个$E_n$相交。由于$G$与$D_f$相交，我们有$g \ne f$。这对每个$f: \omega \to 2$都成立，对$f = g$也成立。这是矛盾。若$\kappa \ge 2^{\aleph_0}$，则由第2部分知$\mathrm{MA}(\kappa)$为假。

*第4部分.* 若$2^{\aleph_0} = \aleph_1$，则$\aleph_0$是小于$2^{\aleph_0}$的唯一无穷基数。所以 MA 就是第1部分。
:::

所以 MA 本身很弱：它在$\mathbf{L}$中成立。说得出新东西的公理是"MA 且非 CH"。它蕴含$\mathrm{MA}(\aleph_1)$，下面大多数推论只用$\mathrm{MA}(\aleph_1)$。反过来，$\mathrm{MA}(\aleph_1)$由第3部分推出$2^{\aleph_0} > \aleph_1$。

::: example ex:itma-atoms (什么也不会发生的偏序集)
设$\mathbb{P}$有一个*原子*：一个条件$a$，它的所有扩张两两相容。则$G = \{p : p \text{ is compatible with } a\}$与每个稠密集相交，因为每个稠密集都包含$a$的一个扩张。它是滤子。设$p, q \in G$，并设$p' \le p, a$和$q' \le q, a$。则$p'$和$q'$相容，一个公共扩张$r$位于$p$和$q$之下，并且属于$G$。对这类偏序集，MA 无需公理就成立。所以这条公理只对无原子的偏序集说出新东西。
:::

## 小偏序集已足够

带 ccc 的偏序集可以任意大。但只有$\kappa$个稠密集要紧，而一个稠密集只要求每个条件有一个扩张。所以偏序集中大小为$\kappa$的一部分已包含我们所需的一切。这在第9.7节中很重要：偏序集太多，无法全部处理，但小于$2^{\aleph_0}$的偏序集不算太多。

::: lemma lem:itma-small (小偏序集已足够)
设$\kappa$为一个无限基数。假设对于所有具有ccc性质且满足$|\mathbb{P}| \le \kappa$的偏序集$\mathbb{P}$，命题@def:itma-ma成立，则$\mathrm{MA}(\kappa)$成立。
:::

::: proof
设$\mathbb{P}$满足 ccc，设$\mathcal{D}$是$\mathbb{P}$的至多$\kappa$个稠密子集的集合。对每个$D \in \mathcal{D}$，选取函数$e_D: \mathbb{P} \to D$，使$e_D(p) \le p$。再选一个函数$c: \mathbb{P} \times \mathbb{P} \to \mathbb{P}$，使得若$p$与$q$相容，则$c(p, q)$是它们的公共扩张；否则$c(p, q) = \mathbb{1}$。

*第1步：一个小闭部分。* 设$Q_0 = \{\mathbb{1}\}$。给定$Q_n$，令$Q_{n + 1}$由$Q_n$、所有$e_D(p)$以及所有$c(p, q)$组成，其中$D \in \mathcal{D}$且$p, q \in Q_n$。由归纳法$|Q_n| \le \kappa$，因为$\kappa \cdot \kappa = \kappa$。设$\mathbb{Q} = \bigcup_n Q_n$，取$\mathbb{P}$的序，则$|\mathbb{Q}| \le \kappa$，且$\mathbb{Q}$对$c$及所有$e_D$封闭。

*第2步：$\mathbb{Q}$满足 ccc。* 设$p, q \in \mathbb{Q}$在$\mathbb{P}$中相容。则$c(p, q) \in \mathbb{Q}$是公共扩张，所以它们在$\mathbb{Q}$中相容。因此$\mathbb{Q}$中的反链也是$\mathbb{P}$中的反链，它是可数的。

*第3步：滤子。* 对每个$D \in \mathcal{D}$，集合$D \cap \mathbb{Q}$在$\mathbb{Q}$中稠密，因为对每个$p \in \mathbb{Q}$有$e_D(p) \in D \cap \mathbb{Q}$。由假设，存在$\mathbb{Q}$上的滤子$H$，它与每个$D \cap \mathbb{Q}$相交。令
$$ G = \{p \in \mathbb{P} : q \le p \text{ for some } q \in H\} . $$
它是向上封闭的。若$p, p' \in G$，且$q \le p$、$q' \le p'$在$H$中，则$H$包含$q$和$q'$的公共扩张，它位于$p$和$p'$之下。所以$G$是$\mathbb{P}$上的滤子，且$H \subseteq G$对每个$D \in \mathcal{D}$给出$G \cap D \ne \emptyset$。
:::

第二步需要函数$c$。没有它，$\mathbb{Q}$的两个条件可能在$\mathbb{Q}$之外都有公共扩展。那么$\mathbb{Q}$可能会有一个大的反链，而这个反链在$\mathbb{P}$中不是反链。

::: remark rem:itma-form (如何使用公理)
使用MA的每一个证明都具有相同的形式。

1. 我们想要一个对象：一个开集，一个自然数集合，一棵树的一个分支。
2. 一个条件可以给出对象的一个有限或较小的部分，它也可能包含对其余部分的承诺。
3. 我们证明这个偏序集具有ccc性质。具体过程如下。
4. 对于物体的每一个需求，我们找到一个稠密集。需求少于$2^{\aleph_0}$个。
5. 滤波器给出物体。
:::

第三步也有一个模式。如果有限部分来自可数集，且具有相同有限部分的两个条件是相容的，那么这个偏序集具有ccc性质。因为对于不可数多个条件，其中两个必然具有相同的有限部分。此时承诺可以任意大。接下来两节中的两个偏序集都属于这种情况。

::: pitfall
MA 并不是关于某个模型上泛滤子的陈述。滤子$G$是我们在其中工作的宇宙中的一个集合。它满足给定的$\kappa$个稠密集，且由@prop:itma-bounds的第3部分可知，如果$\mathbb{P} = \operatorname{Fn}(\omega, 2)$成立，则它无法满足所有稠密集。
:::

::: check chk:itma-axiom
1. 兰兰证明$\neg \mathrm{MA}(2^{\aleph_0})$时，为何要用到$G$是滤子这一条件？
2. 假设 $\mathrm{MA}(\aleph_5)$。你能对 $2^{\aleph_0}$说些什么？
3. 在@lem:itma-small的证明中，设$\mathbb{P}$是可数的。你能对$\mathbb{Q}$说些什么？
4. 一个偏序集由$\mathbb{1}$和其下方不可比较的不可数多个条件组成。是否存在一个滤子与所有稠密集相交？
:::
