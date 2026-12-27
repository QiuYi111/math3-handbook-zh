---
title: 如何使用名称
---

设 $\mathbb{P} = \operatorname{Fn}(\omega, 2)$。我们想要一个名称，当 $0 \in c$ 成立时其值为 $5$，当 $0 \notin c$ 成立时其值为 $7$。条件 $q_0 = \{(0, 1)\}$ 和 $q_1 = \{(0, 0)\}$ 构成一个极大反链，因此其中恰好一个属于 $G$。取所有以 $q_0$ 替代 $\mathbb{1}$ 的 $\check{5}$ 的条目，以及所有以 $q_1$ 替代 $\check{7}$ 的条目。这样得到一个名称，它满足我们的要求。本节由此提出两种工具：粘合名称，以及正规形式的名称。

## 混合

::: lemma lem:fnam-mixing (混合)
设$A \in M$是$\mathbb{P}$中的反链，设$(\nu_q)_{q \in A}$是$M$中的一族名称，其中每个名称都属于$M^{\mathbb{P}}$。则存在名称$\pi \in M^{\mathbb{P}}$，使得对每个$q \in A$都有$q \Vdash \pi = \nu_q$。
:::

::: proof
设
$$ \pi = \{(\sigma, r) : \text{there are } q \in A \text{ and } s \text{ with } r \le q,\ r \le s \text{ and } (\sigma, s) \in \nu_q\} . $$
这个名称属于$M$。设$q \in A$，并设$G$关于$q \in G$是泛型的。我们证明$\pi_G = (\nu_q)_G$。

设$x \in \pi_G$，所以$x = \sigma_G$，其中$(\sigma, r) \in \pi$且$r \in G$。取如定义中的$q' \in A$和$s$。因为$r \le q'$，所以也有$q' \in G$。同一滤子中$A$的两个成员相等，所以$q' = q$。由$r \le s$得到$s \in G$。因此$\sigma_G \in (\nu_q)_G$。反之，设$(\sigma, s) \in \nu_q$，且$s \in G$。该滤子包含$q$和$s$的公共扩张$r$。于是$(\sigma, r) \in \pi$，并且$\sigma_G \in \pi_G$。
:::

@fig:fnam-mixing展示了这一图景。$A$的成员下方的偏序集部分互不相交，所以在每一部分中，我们可以选择另一个名称。

::: figure fig:fnam-mixing {fig=f9-fnam-mixing width=0.82}
在反链$\{q_0, q_1, q_2\}$上混合。在$q_i$以下，名称$\pi$表现得像$\nu_{q_i}$。泛型滤子至多包含一个$q_i$，此时$\pi$的值就是$\nu_{q_i}$的值。
:::

## 最大原理

若$p \Vdash \exists x\, \varphi(x)$，那么在满足$p \in G$的每个扩张$M[G]$中都有一个见证。不同的滤子可能需要不同的见证，而@cor:fnam-rules中的规则只对稠密的一组条件给出名称。借助混合，我们可以得到一个对所有这些条件都适用的名称。这就是**力迫的最大原理**。

::: lemma lem:fnam-maximum (最大原理)
设$p \in \mathbb{P}$，设$\varphi(x, \bar{y})$为一个公式，设$\bar{\tau}$是$M^{\mathbb{P}}$中的名称。若$p \Vdash \exists x\, \varphi(x, \bar{\tau})$，则存在一个名称$\pi \in M^{\mathbb{P}}$，使得$p \Vdash \varphi(\pi, \bar{\tau})$成立。
:::

::: proof
我们在$M$中工作。由@thm:fnam-definability可知，该集合
$$ E = \{q \le p : q \Vdash \varphi(\nu, \bar{\tau}) \text{ for some name } \nu\} $$
在$M$中。由@cor:fnam-rules知，它在$p$之下是稠密的。由Zorn引理（@thm:cho-zorn）在$M$中，存在一个在$E$中包含的、相对于所有抗链而言最大的抗链$A \subseteq E$。对每个$q \in A$，选取一个名字$\nu_q$，满足$q \Vdash \varphi(\nu_q, \bar{\tau})$。这样的名字可能构成一个真类。因此，我们首先通过替换方式，取一个包含每个$q \in A$对应名字的集合，然后在$M$中使用选择公理。令$\pi$为@lem:fnam-mixing在$A$和$(\nu_q)_{q \in A}$处的名字。

设$G$是泛型的，且$p \in G$。我们断言$G \cap A \ne \emptyset$。集合$A$在$p$之下是前稠密的：若$q \le p$，则存在$e \le q$∈$E$。由极大性，$e$与$A$中的某个元素相容，或者它本身是$A$中的元素。所以$q$与$A$中的某个元素相容。因此，没有$q \in G$与$A$的所有元素都不相容：若存在，则$q$与$p$在$G$中的公共扩张也会与它们都不相容。由@prop:fpos-dense-below的第 2 部分，滤子$G$与$A$相交。取$q \in G \cap A$。则$\pi_G = (\nu_q)_G$，且$\varphi((\nu_q)_G, \bar{\tau}_G)$在$M[G]$中为真。所以$\varphi(\pi_G, \bar{\tau}_G)$在$M[G]$中为真。
:::

证明在$M$中两次使用了选择公理。这并非偶然：@exr:fnam-maximum-choice从该原理中重新获得了选择公理的一种形式。

## 一个条件决定一个值

设$\tau$是名称，$A \in M$满足$p \Vdash \tau \in \check{A}$。在满足$p \in G$的每个扩张中，值$\tau_G$都是$A$的元素。所以它是一个旧集合，但具体是哪一个取决于$G$。

::: lemma lem:fnam-decide (决定一个值)
设$A \in M$，设$\tau \in M^{\mathbb{P}}$，设$p \Vdash \tau \in \check{A}$。

1. 集合$\{q \le p : q \Vdash \tau = \check{x} \text{ for some } x \in A\}$在$M$中，并且在$p$之下是稠密的。
2. 如果$q \Vdash \tau = \check{x}$和$r \Vdash \tau = \check{y}$与$x \ne y$，那么$q \perp r$。
:::

::: proof
*第一部分.* 由@thm:fnam-definability可知，该集合属于$M$。设$s \le p$，并设$G$关于$s \in G$是泛型的。则$\tau_G \in A$。设$x = \tau_G$。由@thm:fnam-truth可知，存在$t \in G$力迫$\tau = \check{x}$。$s$和$t$的公共扩张$q$属于该集合。

*第二部分.* 一个常见的扩展会迫使$\check{x} = \check{y}$，但在每一个扩展中这都是错误的。
:::

所以$M$中的人可以列出$\tau$在$p$下方的所有*可能值*：它们是满足以下条件的$x \in A$：存在$q \le p$力迫$\tau = \check{x}$。不同的可能值对应不相容的条件。如果$\mathbb{P}$的所有反链都很小，那么可能值也很少。这个注记是第6.3节的起点。

::: example ex:fnam-decide (新集合的最小元)
在$\operatorname{Fn}(\omega, 2)$中，设$\dot{m}$为一个名称，其名称为$\mathbb{1} \Vdash$“$\dot{m}$是$\dot{c}$的最小元素”。它由最大原理存在，因为$\mathbb{1}$蕴含$\dot{c} \ne \emptyset$。条件$p = \{(0, 0), (2, 1)\}$未决定$\dot{m}$。它留下两个可能的值：$p \cup \{(1, 1)\}$蕴含$\dot{m} = \check{1}$，而$p \cup \{(1, 0)\}$蕴含$\dot{m} = \check{2}$。没有$p$时，每个$n \in \omega$都可能是该值。
:::

## 好名字

不同的名称可能有相同的值，而且$M^{\mathbb{P}}$是$M$的真类。所以我们不能通过数所有名称来数$\omega$在$M[G]$中的子集。我们需要一个足够小、但仍能给出每个子集的名称集合。

::: definition def:fnam-nice-name (好名字)
设$A \in M$。集合$A$的一个**好名称**是一个如下形式的名称$\nu \in M^{\mathbb{P}}$：
$$ \nu = \bigcup_{x \in A} \{\check{x}\} \times C_x , $$ {#eq:fnam-nice-name}
其中每个$C_x$是$\mathbb{P}$的一个反链。允许空反链。
:::

一个好名称对$A$的每个元素都有一个反链，如@fig:fnam-nice-name所示。元素$x$属于$\nu_G$当且仅当$G$与$C_x$相交。$\dot{c}$是@ex:fnam-cohen-name的好名称，其中$C_n = \{\{(n, 1)\}\}$。

::: figure fig:fnam-nice-name {fig=f9-fnam-nice-name width=0.9}
$\omega$的子集的好名称：对每个数$n$有一个反链$C_n$。彩色路径是有限序列偏序集中的一个泛型滤子。它与$C_0$和$C_2$相交，所以$0$和$2$在这个值中，而$1$不在。
:::

::: proposition prop:fnam-nice-names (好名字就够了)
设$A \in M$和$\tau \in M^{\mathbb{P}}$。存在$A$的一个子集的好名称$\nu \in M^{\mathbb{P}}$，使得对$\mathbb{P}$上关于$M$的每个泛型滤子$G$，都有$\nu_G = \tau_G \cap A$。特别地，$M[G]$中$A$的每个子集都是某个好名称的值。
:::

::: proof
在$M$中，对每个$x \in A$选取一个在包含于$E_x = \{p \in \mathbb{P} : p \Vdash \check{x} \in \tau\}$的反链中极大的反链$C_x$。由@thm:fnam-definability可知，集合$E_x$组成$M$中的一族，所以$M$中的选择公理已经够用。设$\nu$为具有这些反链的好名称。

设$G$是泛型的。若$x \in \nu_G$，则$G$与$C_x \subseteq E_x$相交，所以$x \in \tau_G$。并且$x \in A$。现在设$x \in \tau_G \cap A$。由@thm:fnam-truth可知存在$p \in G \cap E_x$。假设$G$不与$C_x$相交。由@prop:fpos-dense-below的第2部分可知，存在$q \in G$，它与$C_x$的所有成员都不相容。设$r \in G$是$p$和$q$的公共扩张。则$r \in E_x$，且$r$与$C_x$的所有成员都不相容。所以$C_x \cup \{r\}$是$E_x$中更大的反链。这是矛盾。因此$G$与$C_x$相交，并且$x \in \nu_G$。

若$B \in M[G]$且$B \subseteq A$，则取名称$\tau$，使得$\tau_G = B$。
:::

注意顺序：好名称取决于$\tau$，而不取决于$G$。

::: example ex:fnam-count (添加一个新实数，会增加多少个实数？)
设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$。该偏序集在$M$中是可数的。因此它在$M$中至多有$(2^{\aleph_0})^M$个反链，且至多有
$$ \bigl( (2^{\aleph_0})^{\aleph_0} \bigr)^M = (2^{\aleph_0})^M $$
兰兰为$\omega$的子集取美好的名称。从美好名称到其值的映射见于$M[G]$，且由命题可知该映射是满射$\mathcal{P}(\omega) \cap M[G]$。因此，$M[G]$中$\omega$的子集数量至多等于序数$(2^{\aleph_0})^M$的元素个数。特别地，若CH在$M$中成立，则它在$M[G]$中也成立：从$\omega_1^M$到$\mathcal{P}(\omega)$的满射表明，在$M[G]$中的连续统大小至多为$\aleph_1$。
:::

用$\operatorname{Fn}(\omega, 2)$进行强迫并不破坏CH。第六章给出了许多实数。

::: check chk:fnam-working
1. 写出本节所描述的名称：$\operatorname{Fn}(\omega, 2)$取名称本身，用$1$和$2$代替$5$和$7$。
2. 在@lem:fnam-mixing的证明中，若$G$不与$A$相交，则名称$\pi$的值是什么？
3. 对于$\mathbb{P} = \{\mathbb{1}, a, b\}$，列出所有反链。$\{0\}$的子集有多少个友好名称？
4. $\{(\check{0}, \{(0, 1)\}), (\check{0}, \{(1, 1)\})\}$是$\operatorname{Fn}(\omega, 2)$的友好名称吗？找出一个具有相同值的友好名称。
:::
