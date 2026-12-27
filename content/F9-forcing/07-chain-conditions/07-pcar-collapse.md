---
title: 使基数坍缩
---

到目前为止，基数的丢失只是偶然的。现在我们有意去掉一些基数，并且想知道究竟去掉了哪些。

## 一个基数

::: definition def:pcar-collapse (把λ坍缩到κ)
设$\kappa$是一个正则无穷基数，设$\lambda > \kappa$是一个基数。$\lambda$与$\kappa$的**坍缩偏序集**是$\operatorname{Fn}(\kappa, \lambda, \kappa)$：它的条件是从$\kappa$的一部分到$\lambda$的、元素个数少于$\kappa$的函数。
:::

::: proposition prop:pcar-collapse (坍缩去掉了什么)
设$\kappa < \lambda$是$M$中的无穷基数，其中$\kappa$在$M$中是正则的。设$\rho$是在$M$中算出的基数$\lambda^{<\kappa}$。设$G$在$\operatorname{Fn}(\kappa, \lambda, \kappa)^M$上对$M$是泛型的。那么$M[G]$中的基数恰好就是$M$中满足$\mu \le \kappa$或$\mu > \rho$的那些基数$\mu$。对$M$中的每个基数$\mu < \kappa$，这两个模型中$\mu$的子集相同。
:::

::: proof
这个偏序集是$\kappa$-闭的（由@lem:pcar-fn-closed）。因此@thm:pcar-closed给出了最后一句话，并且说明不超过$\kappa$的基数都保留下来。

我们来数一数$M$中的条件。由于$\kappa$是正则的，每个条件的定义域都是某个$\beta < \kappa$的子集。所以条件至多有$\kappa \cdot (\lambda + 1)^{<\kappa} = \rho$个。由@prop:pcar-small可知该偏序集具有$\rho^+$-cc，再由@thm:pcar-cc可知大于$\rho$的基数都保留下来。

设$\mu < \kappa$是$M$的一个基数，设$s: \mu \to \lambda$是$M$中的一个函数。设$p$是一个条件。它的定义域在$\kappa$中是有界的，界为某个$\gamma$，因此$p \cup \{(\gamma + \xi, s(\xi)) : \xi < \mu\}$是一个条件。所以由泛型性，存在一个$\gamma < \kappa$，使得对所有$\xi < \mu$都有$g(\gamma + \xi) = s(\xi)$，其中$g = \bigcup G$。于是在$M[G]$中，序数$\kappa$可以满射到$M$中从$\mu$到$\lambda$的全体函数所成的集合上。因此序数$(\lambda^\mu)^M$在$M[G]$中的大小至多为$\kappa$。序数$\rho$是当$\mu < \kappa$时的这些序数的上确界，所以它的大小至多为$\kappa \cdot \kappa = \kappa$。因此，满足$\kappa < \alpha \le \rho$的序数$\alpha$都不是$M[G]$的基数。
:::

所以，$\lambda$的坍缩去掉了$\lambda$，去掉了$\kappa$和$\lambda$之间的所有基数，也去掉了不超过$\lambda^{<\kappa}$的基数。如果$M$中成立GCH，那么@prop:cof-gch-powers给出
$$ \lambda^{<\kappa} = \begin{cases} \lambda & \text{if } \operatorname{cf} \lambda \ge \kappa , \\ \lambda^+ & \text{if } \operatorname{cf} \lambda < \kappa . \end{cases} $$ {#eq:pcar-gch-collapse}

::: example ex:pcar-collapse-table (GCH下的三种坍缩)
设$M$中成立GCH。

- $\operatorname{Fn}(\omega_1, \omega_3, \omega_1)$：这里$\operatorname{cf} \omega_3 = \omega_3$，所以$\rho = \omega_3$。基数$\omega_2^M$和$\omega_3^M$消失了，而$\omega_4^M$成为新的$\omega_2$。
- $\operatorname{Fn}(\omega, \omega_\omega)$：这里$\kappa = \omega$，$\rho = \omega_\omega$。所有满足$n \ge 1$的$\omega_n^M$以及$\omega_\omega^M$都变成可数的。新的$\omega_1$是$\omega_{\omega + 1}^M$。
- $\operatorname{Fn}(\omega_1, \omega_\omega, \omega_1)$：这里$\operatorname{cf} \omega_\omega = \omega < \omega_1$，所以$\rho = \omega_{\omega + 1}$。这个坍缩也去掉了$\omega_\omega$的*后继*，新的$\omega_2$是$\omega_{\omega + 2}^M$。原因是，$\omega_\omega$中的每个可数序列都作为$g$的一段出现，而这样的序列有$\aleph_{\omega + 1}$个。
:::

## 小于 θ 的所有基数

我们能否把$\kappa$与基数$\theta$之间的所有基数都坍缩掉，同时保留$\theta$？这样$\theta$就变成了$\kappa^+$。当$\theta = \lambda^+$时，由$\lambda^{<\kappa} = \lambda$，偏序集$\operatorname{Fn}(\kappa, \lambda, \kappa)$可以做到这一点。如果$\theta$是极限基数，那么$\theta$之下就没有最大的基数，此时我们一次性把它们全部坍缩掉。

::: definition def:pcar-levy-collapse (兰兰坍缩)
设$\kappa$是一个正则无穷基数，设$\theta > \kappa$是一个序数。**莱维坍缩**（Lévy collapse）$\operatorname{Col}(\kappa, {<}\theta)$是所有满足下面条件的函数$p$的集合：
$$ \operatorname{dom}(p) \subseteq \theta \times \kappa , \qquad |p| < \kappa , \qquad p(\alpha, \xi) < \alpha \text{ for all } (\alpha, \xi) \in \operatorname{dom}(p) . $$
顺序是 $p \le q \iff p \supseteq q$。
:::

一个条件描述一张表格，每个$\alpha < \theta$对应一行，共有$\kappa$列。第$\alpha$行的条目是小于$\alpha$的序数。因此，泛型函数把第$\alpha$行的各个位置满射到$\alpha$上。

::: theorem thm:pcar-levy-collapse (兰兰)
设$\kappa$是$M$中的正则无穷基数，且设$\theta > \kappa$在$M$中是不可达的。设$\mathbb{P} = \operatorname{Col}(\kappa, {<}\theta)^M$，并设$G$是$\mathbb{P}$上对$M$的泛型。

1. 在$M$中，偏序集$\mathbb{P}$是$\kappa$-闭的，并具有$\theta$-cc。
2. $M[G]$中的基数恰好就是$M$中满足$\mu \le \kappa$或$\mu \ge \theta$的那些基数$\mu$。因此$\theta = \kappa^+$在$M[G]$中成立。
:::

::: proof
*第1部分.* 我们在$M$中工作。由@lem:pcar-fn-closed的证明可知该偏序集是$\kappa$-闭的：递减序列中少于$\kappa$个条件的并仍然是一个条件。

考虑$\theta$-cc。设$(p_i)_{i < \theta}$是一族条件。基数$\theta$是正则的，并且大于$\kappa$。设$\alpha < \theta$，并设$\nu < \theta$是一个无穷基数，满足$|\alpha|, \kappa \le \nu$。那么$|\alpha|^{<\kappa} \le \nu^\nu = 2^\nu < \theta$，因为$\theta$是强极限（@def:cum-inaccessible）。因此@thm:pcar-delta-system给出一个大小为$\theta$的集合$K \subseteq \theta$，使得满足$i \in K$的$p_i$的定义域构成一个根为$R$的Δ-系统。这里$|R| < \kappa < \theta$。所以存在序数$\beta < \theta$，使得对所有的$(\alpha, \xi) \in R$都有$\alpha < \beta$。对每个$i \in K$，函数$p_i \restriction R$的值都小于$\beta$。这样的函数至多有$|\beta|^{|R|} < \theta$个。因此在$K$中存在$i \ne j$，满足$p_i \restriction R = p_j \restriction R$。那么$p_i \cup p_j$是一个条件，并且$p_i$和$p_j$是相容的。

*第二部分.* 由第一部分，@thm:pcar-closed和@thm:pcar-cc可知，$M$到$\kappa$以及从$\theta$开始的基数是$M[G]$的基数。设$\kappa < \alpha < \theta$，且设$g = \bigcup G$。对$\eta < \alpha$，令$D_\eta$为满足条件$p$且对某个$\xi < \kappa$有$p(\alpha, \xi) = \eta$的条件集合。它属于$M$，且是稠密的，因为每个条件在第$\alpha$行中都少于$\kappa$个条目。因此$\xi \mapsto g(\alpha, \xi)$取每个值$\eta < \alpha$。故$|\alpha| \le \kappa$在$M[G]$中成立，而$\alpha$在那里不是基数。
:::

@fig:pcar-levy-collapse展示了基数的变化情况。

::: figure fig:pcar-levy-collapse {fig=f9-pcar-levy-collapse width=0.92}
关于$\kappa = \omega_1$的莱维坍缩。上行显示$M$的基数，下行显示$M[G]$的基数。所有严格介于$\omega_1$与不可达基数$\theta$之间的基数都坍缩到$\omega_1$：它们变为大小为$\aleph_1$的序数。基数$\theta$成为新的$\omega_2$。
:::

证明使用了$\theta$的两个性质：它是正则的，且对每个$\alpha < \theta$都有$|\alpha|^{<\kappa} < \theta$。第二个性质不能省略。如果$\lambda < \theta \le \lambda^{<\kappa}$，则表格的各行会坍缩到$\theta$，如同@prop:pcar-collapse中那样。如果ZFC一致，那么不可达基数的存在性无法在ZFC中证明（@prop:gchl-inaccessible-strength）。

一个新的$\kappa$子集在坍缩的一小部分之后就已经出现。对$\kappa < \alpha < \theta$，令$G_\alpha = G \cap \operatorname{Col}(\kappa, {<}\alpha)$。

::: lemma lem:pcar-levy-parts (κ 的子集出现得很早)
设$\kappa$、$\theta$与$G$如同@thm:pcar-levy-collapse中所述，并设$A \in M[G]$是$\kappa$的子集。则存在一个$\alpha$使$\kappa < \alpha < \theta$且$A \in M[G_\alpha]$。模型$M[G]$是由$\alpha$行及其以后各行的这部分偏序集，从$M[G_\alpha]$进行力迫扩张而得到的。
:::

::: proof
设$\sigma = \bigcup_{\xi < \kappa} \{\check{\xi}\} \times C_\xi$是$A$的一个漂亮名称。在$M$中，每个反链$C_\xi$的大小都小于$\theta$，且$\theta$是正则的。所以所有$C_\xi$的并的大小小于$\theta$，在这些条件中出现的所有行的集合也是如此。这个行集被某个满足$\kappa < \alpha < \theta$的$\alpha$所界定。于是所有$C_\xi$都是$\operatorname{Col}(\kappa, {<}\alpha)^M$的子集，且$A = \{\xi : C_\xi \cap G_\alpha \ne \emptyset\} \in M[G_\alpha]$。如同@eq:pcar-split中那样，该偏序集由$\alpha$之前各行所在的部分与$\alpha$行及其以后各行所在的部分的乘积组成。第二个句子就是@thm:pcar-product。
:::

$\alpha$之前的那部分在$M$中大小小于$\theta$。所以$\theta$在$M[G_\alpha]$中仍然不可达（@prop:pcar-power-bound），并且在那里$2^\kappa < \theta$。因此在$M[G]$中，集合$\mathcal{P}(\kappa)$是$\theta = \kappa^+$个大小至多为$\kappa$的集合的并集，且$2^\kappa = \kappa^+$。第11.8节对这一引理用于$\kappa = \omega$的情形，其中$\omega$的子集就是实数。

## Kurepa树

一棵高度为$\omega_1$、每一层都可数的树有$\aleph_1$个节点。它穿过所有层次的分支能有多少条？

::: definition def:pcar-kurepa (Kurepa树)
**Kurepa树**是高度为$\omega_1$、每一层都可数且至少具有$\aleph_2$条共尾分支的树。
:::

高度为$\omega_1$的满二叉树有许多分支，但它的第$\omega$层有$2^{\aleph_0}$个节点。在$\mathbf{L}$中存在Kurepa树，这是由Solovay在@exr:gchl-kurepa中的定理得到的。莱维坍缩则给出一个不含Kurepa树的模型。

::: theorem thm:pcar-silver (银)
设$\theta$在$M$中不可达，并设$G$是$\operatorname{Col}(\omega_1, {<}\theta)^M$上关于$M$的泛型。那么在$M[G]$中不存在Kurepa树。
:::

证明见[@silver1971a]。其思路使用了本章的工具。设$T \in M[G]$是高度为$\omega_1$、每一层都可数的树。我们可以假定它的节点集是$\omega_1$。由@lem:pcar-levy-parts，对一个编码$T$的序的集合使用该引理，可知这棵树属于某个$M[G_\alpha]$。坍缩的其余部分在$M[G_\alpha]$中是$\sigma$-闭的，因为$M$与$M[G_\alpha]$具有$M$中元素的相同可数序列。一个$\sigma$-闭的偏序集不会给这样的树添加新的共尾分支。（@exr:pcar-suslin-branch在树没有共尾分支时证明了这一点，一般情形类似。）所以在$M[G]$中，$T$的所有共尾分支都在$M[G_\alpha]$中。在那个模型中这样的分支至多有$2^{\aleph_1} < \theta$条。在$M[G]$中这个数至多为$\aleph_1$。

不可达基数是必需的。Solovay证明，如果不存在Kurepa树，那么$\omega_2$在$\mathbf{L}$中不可达（见[@jech2003]）。所以“不存在Kurepa树”与ZFC相容，当且仅当不可达基数的存在性与ZFC相容。

::: check chk:pcar-collapse
1. 设$M$中成立GCH。$\operatorname{Fn}(\omega_2, \omega_{\omega_1}, \omega_2)$消除了哪些基数？
2. 哪一个偏序集使得$\omega_5^M$成为$M[G]$的首个不可数基数？使用任意类型的模型。
3. $\operatorname{Col}(\kappa, {<}\theta)$的第$0$行是什么？第$1$行是什么？
4. 设$\theta$在$M$中不可达，并设$G$在$\operatorname{Col}(\omega, {<}\theta)^M$上为泛型的。$M[G]$的$\omega_1$和$\omega_2$是什么？
:::
