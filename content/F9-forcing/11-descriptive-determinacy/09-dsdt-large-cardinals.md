---
title: 由大基数得到确定性
---

在 ZF 中，开游戏是确定的。如果 ZFC 一致，那么对于解析游戏，ZFC 还不够。这里可测基数能帮上忙。本节只用到第十章第10.1至10.3节的内容，并在 ZFC 中进行。

## 辅助游戏

设$A \subseteq \mathcal{N}$是解析的。由@lem:dsdt-tree-form和@lem:dsdt-kb可知，存在一棵树$T$，其

$$ x \notin A \iff T_x \text{ is well-founded} \iff {<_{\mathrm{KB}}} \text{ is a well-order of } T_x . $$ {#eq:dsdt-ad-tree}

在$G(A)$中，玩家二希望最后的陈述成立。这不是一个闭条件：在任何有限时刻，我们都看不出它是否仍然成立。因此我们向玩家二多要一点东西。他还必须写出*证明*良序的序数。

设$\kappa$是一个可测基数。设$t_0, t_1, \dots$是不重复列出$\omega^{<\omega}$的串，且满足$\operatorname{len}(t_i) \le i$。在*辅助游戏*$G^*$中，着法是

$$ \begin{array}{lccccc} \text{I:} & x_0 & & x_2 & & \cdots \\ \text{II:} & & (x_1, \xi_0) & & (x_3, \xi_1) & \cdots \end{array} $$ {#eq:dsdt-auxiliary}

其中$x_i \in \omega$，且$\xi_i < \kappa$。序数$\xi_i$属于节点$t_i$。当玩家二下$\xi_i$时，至少已知道$x$的$i$项，因此双方都知道是否$t_i \in T_x$。玩家二的规则是：

- 如果 $t_i \notin T_x$，那么 $\xi_i = 0$；
- 如果$t_i, t_j \in T_x$，则$\xi_i < \xi_j$当且仅当$t_i <_{\mathrm{KB}} t_j$。

若玩家二违反规则，则玩家一获胜。若玩家二从不违反规则，则玩家二获胜。

违反规则在有限步之后就能看出。所以$G^*$对玩家一是开游戏。着法取自自然数以及$\omega \times \kappa$中数对所组成的良序集。由@thm:dsdt-gale-stewart可知，$G^*$是确定的。

## 解析集的确定性

::: theorem thm:dsdt-analytic-determinacy (马丁)
如果存在可测基数，那么每个解析集$A \subseteq \mathcal{N}$的$G(A)$都是确定的。
:::

::: proof
这是本节最难的证明。初次阅读时可以跳过。我们证明：赢得$G^*$的玩家也赢得$G(A)$。

*情况1：玩家二用策略$\rho$赢$G^*$。* 那么玩家二按如下方式下$G(A)$：他在脑中用$\rho$下$G^*$，只把数值$x_1, x_3, \dots$说出来。序数一直留在他脑中。最终没有规则被违反。所以$t_i \mapsto \xi_i$是从$T_x$到$\kappa$的映射，且保持序$<_{\mathrm{KB}}$。因此$<_{\mathrm{KB}}$是$T_x$的良序，并且$x \notin A$。所以玩家二赢$G(A)$。

*情况2：玩家一用策略$\tau$赢$G^*$。* 在$G(A)$中，玩家一有个难题。她的策略$\tau$想看到序数，但在$G(A)$中玩家二并不写出任何序数。因此她必须替他想出序数。她需要保证$\tau$的回答不依赖于她*想了哪些*序数。

设 $q = (x_0, \dots, x_{2k - 1})$ 是 I 先手时 $G(A)$ 的一个位置。则 II 在 $G^*$ 中为节点 $t_0, \dots, t_{k - 1}$ 播放了 $k$ 个序数。位置 $q$ 决定其中哪些节点属于该树。设 $d_q$ 为这些节点的个数。设 $u$ 为包含 $d_q$ 个序数 $\xi$ 的集合，满足 $0 < \xi < \kappa$。II 以规则所要求的顺序，恰好有一种方式将 $u$ 的元素分配给这些节点。他将 $0$ 分配给其他节点。设 $p_q(u)$ 为 $G^*$ 在这些序数和 $q$ 数值下的位置。让

$$ F_q(u) = \tau(p_q(u)) \in \omega . $$ {#eq:dsdt-coloring}

所以$F_q$是对有$d_q$个元素的集合的着色。对于其他所有有有限个元素的$u \subseteq \kappa$，令$F_q(u) = 0$。我们把所有$F_q$合在一起：令$F(u)$是函数$q \mapsto F_q(u)$。只有可数多个$q$，所以$F$至多有$2^{\aleph_0}$种颜色。可测基数是不可达的（@thm:msbl-inaccessible），所以$2^{\aleph_0} < \kappa$。由@thm:msbl-normal和@thm:msbl-rowbottom可知，存在大小为$\kappa$的集合$H \subseteq \kappa$，使得$F(u)$只依赖于$u$的元素个数。我们可以假设$0 \notin H$。

现在兰兰用策略$\tau'$进行$G(A)$，该策略对所有具有$d_q$个元素的$u \subseteq H$，其$\tau'(q)$取$F_q(u)$的公共值。

*这个策略能赢。* 设$x$是按$\tau'$下出的一局，并假设$x \notin A$。由@eq:dsdt-ad-tree可知，序$<_{\mathrm{KB}}$是$T_x$的良序，并且$T_x$可数。集合$H$不可数，所以它的序型至少是$\omega_1$。因此存在保序映射$e : T_x \to H$。当$t_i \in T_x$时令$\xi_i = e(t_i)$，否则令$\xi_i = 0$。考虑$G^*$的这局棋：数字取$x$，序数取这些序数。玩家二不违反任何规则。在其中有玩家一遵循$\tau$：在$q = x \restriction 2k$之后的位置，序数是某个集合$u \subseteq H$的$p_q(u)$，从而$\tau$给出$F_q(u) = \tau'(q) = x_{2k}$。于是玩家一按自己的获胜策略下棋，却输了。矛盾。
:::

看大型基数的使用。玩家二只能在知道$x$的全部未来之后才选择他的序数，因为可数良序可以具有低于$\omega_1$的任何类型。玩家一必须在此之前作出回应。同质集$H$使答案与这些序数无关。

::: corollary cor:dsdt-coanalytic-perfect (余解析集)
如果存在可测基数，那么每个余解析实数集都有完美集性质。
:::

::: proof
设$B$为共析集。我们证明$G(B)$是可确定的。然后@cor:dsdt-regularity-from-games得出结论。设$A$为所有满足$(x_1, x_2, x_3, \dots) \notin B$的$x$的集合。它是析集，因此$G(A)$是可确定的。在$G(A)$中，先手I的第一步无意义。此后，II扮演$G(B)$中第一个玩家的角色，他获胜当且仅当从$x_1$开始的序列属于$B$。因此，II在$G(A)$中的获胜策略就是I在$G(B)$中的获胜策略。I在$G(A)$中的获胜策略$\tau$，在其第一步之后，就是II在$G(B)$中的获胜策略。
:::

若$\mathbf{V} = \mathbf{L}$，则此推论不成立（@prop:dsdt-l-thin-set）。所以，并非所有解析博弈在$\mathbf{L}$中都是可确定的。若ZFC一致，则ZFC不能证明解析确定性。

## 映射

我们不加证明地陈述这些进一步的结果。@fig:dsdt-map汇总了这些结果。

- *博雷尔博弈。* ZFC 可证，对每个博雷尔集 $A$，$G(A)$ 都是可确定的 [@martin1975]。不需要大基数。但证明用到了$\omega$的幂集的幂集，如此一直推到所有可数层次。Friedman 证明这一点无法避免：Zermelo 集合论没有替换公理，若它一致，就不能证明这一结论 [@friedman1971]。
- *解析博弈。* 可测基数绰绰有余。其精确强度是已知的：所有不含参数的$\Sigma^1_1$博弈都是可确定的，当且仅当$0^\#$存在。一个方向来自 Martin，另一个方向来自 Harrington [@harrington1978]。
- *射影博弈。* 设$n \ge 1$。若存在$n$个 Woodin 基数，且它们之上有一个可测基数，则所有$\boldsymbol{\Pi}^1_{n + 1}$博弈都是可确定的 [@martinsteel1989]。因此，若存在无穷多个 Woodin 基数，则所有射影博弈都是可确定的。
- *$\mathbf{L}(\mathbb{R})$中的博弈。* 如果存在无穷多个 Woodin 基数，且它们之上有一个可测基数，那么$\mathsf{AD}$在$\mathbf{L}(\mathbb{R})$中成立。这是 Woodin 的一个定理 [@kanamori2003，第 6 章；@moschovakis2009，第 6H 节]。超紧基数能满足该假设，而早先的一个定理由此得出：$\mathbf{L}(\mathbb{R})$中的所有实数集都是可测的 [@shelahwoodin1990]。

::: figure fig:dsdt-map {fig=f9-dsdt-map width=0.98}
可定义集的正则性在哪里被证明、又在哪里被否定。一行是一类实数集，一列是一个性质。“ZFC”表示 ZFC 对整个类证明了它。“MC”表示$\mathbf{V} = \mathbf{L}$否定了它，而可测基数能证明它。“WC”表示$\mathbf{V} = \mathbf{L}$否定了它，而 Woodin 基数能证明它。
:::

在 ZFC 中，余解析集是可测的。但若 ZFC 一致，则每个不可数余解析集都有完美子集并不是 ZFC 的定理。对$\boldsymbol{\Sigma}^1_2$集，可测基数能保证所有三个正则性质，这是 Solovay 的一个定理 [@moschovakis2009，第 6G 节]。但若 ZFC 加可测基数一致，它并不证明所有$\boldsymbol{\Sigma}^1_2$博弈都是可确定的。

在$\mathbf{V} = \mathbf{L}$之下，良好的性质一到 ZFC 所允许的极限就停止了，而大基数把这条边界向上推。在第 10.8 节我们看到，这些基数不能决定 CH。CH 谈论的是*所有*实数集，而对所有实数集，选择公理使某些集合没有任何正则性。

::: check chk:dsdt-large-cardinals
1. 对$\kappa = \omega_1$，证明的哪一步失效？
2. 在情形 1 中，我们没有用到$\kappa$是可测的。对哪些序数$\kappa$，该情形的论证是正确的？
3. @fig:dsdt-map中哪些条目说明博雷尔集具有完美集性质？本章哪个定理证明了它？
4. 设$M$是 ZFC 的可数传递模型，$A$是闭集，其树属于$M$。用实数上的量词写出“I 在$G(A)$中有获胜策略”。$M$和$M[G]$对此是否一致？
:::
