---
title: 对角交集与平稳集
---

由@thm:club-club-filter知，少于$\kappa$个闭无界集的交集仍是闭无界集。对$\kappa$个闭无界集，这不成立：对$\alpha < \kappa$中的$\{\xi : \xi > \alpha\}$是闭无界集，但它们的交集为空。对角形式的交集可以补救。全节中$\kappa$都是正则不可数基数。

::: definition def:club-diagonal-intersection (对角交集)
设对每个$\alpha < \kappa$都有$X_\alpha \subseteq \kappa$。该序列的**对角交集**是
$$
\mathop{\Delta}_{\alpha < \kappa} X_\alpha = \{\xi < \kappa : \xi \in X_\alpha \text{ for each } \alpha < \xi\}.
$$ {#eq:club-diagonal}
:::

::: lean def:club-diagonal-intersection
:::

点$\xi$属于对角交集，当且仅当它属于序列中指标小于$\xi$的每个集合。它不必属于$X_\alpha$，即使$\alpha \ge \xi$。对尾部有$\xi > \alpha$，对每个$\alpha < \xi$都成立，所以这些尾部的对角交集是整个$\kappa$。@fig:club-diagonal用表格表示了这个定义。

::: figure fig:club-diagonal {fig=f3-club-diagonal width=0.75}
表格中，每行对应一个集合$X_\alpha$，每列对应一个$\xi$。圆点表示$\xi \in X_\alpha$。只计入阴影三角形内对角线以上$\alpha < \xi$的格子。如果某列$\xi$在该三角形内的每个格子都有圆点，那么这一列就在对角交集中，并用颜色标出。
:::

::: proposition prop:club-diagonal (俱乐部的对角线交集)
如果对每个$\alpha < \kappa$，$C_\alpha$都是$\kappa$中的闭无界集，那么$\Delta_{\alpha < \kappa} C_\alpha$是$\kappa$中的闭无界集。
:::

::: proof
令$D_\alpha = \bigcap_{\beta \le \alpha} C_\beta$。它是少于$\kappa$个闭无界集的交集，所以由@thm:club-club-filter知它是闭无界集。序列$(D_\alpha)$递减，且对每个$\alpha < \xi$，$\xi \in D_\alpha$当且仅当对每个$\beta < \xi$有$\xi \in C_\beta$。因此两个序列有相同的对角交集$C$，我们可以假设$(C_\alpha)$递减。

*闭。* 设$\xi < \kappa$是极限，且$\sup (C \cap \xi) = \xi$，设$\alpha < \xi$。对每个满足$\alpha < \nu < \xi$的$\nu \in C$，由$C$的定义都有它在$C_\alpha$中。所以$\sup (C_\alpha \cap \xi) = \xi$，且因为$C_\alpha$是闭的，有$\xi \in C_\alpha$。这对每个$\alpha < \xi$都成立，所以$\xi \in C$。

*无界。* 设$\beta < \kappa$。设$\beta_0 = \beta$，并设$\beta_{n+1}$是$C_{\beta_n}$中大于$\beta_n$的最小元素。设$\xi = \sup_n \beta_n$。因为$\operatorname{cf} \kappa > \omega$，所以$\xi < \kappa$，并且$\xi$是极限。设$\alpha < \xi$，取$n$满足$\alpha < \beta_n$。对每个$m \ge n$，由递减性得$\beta_{m+1} \in C_{\beta_m} \subseteq C_\alpha$。所以$\sup (C_\alpha \cap \xi) = \xi$且$\xi \in C_\alpha$。因此$\xi \in C$且$\xi > \beta$。
:::

::: lean prop:club-diagonal
:::

一个闭无界集与任何其他闭无界集都相交。具有这一性质的集合是本章余下部分的主题。

::: definition def:club-stationary (平稳集)
一个集合$S \subseteq \kappa$在$\kappa$中是**平稳的**，如果$S \cap C \ne \emptyset$对$\kappa$中的每一个俱乐部$C$都成立。
:::

::: lean def:club-stationary
:::

每个闭无界集都是平稳的，因为两个闭无界集相交于某个闭无界集。更一般地，闭无界滤子中的每个集合都是平稳的。一个集合不是平稳的，当且仅当它的补集包含某个闭无界集。所以非平稳集合构成与闭无界滤子对偶的理想，即*非平稳理想*。如果$S$是平稳的，$C$是闭无界集，那么$S \cap C$是平稳的：对每个闭无界集$D$，都有$S \cap C \cap D = S \cap (C \cap D) \ne \emptyset$。如果平稳集是少于$\kappa$个集合$S_i$的并，那么其中某个$S_i$是平稳的。否则，对每个$i$取一个与$S_i$不相交的闭无界集$C_i$。闭无界集$\bigcap_i C_i$与$S$不相交，矛盾。

平稳集不一定是闭无界集，也不一定包含闭无界集。在$\omega_2$中，共尾数为$\omega$的序数就是一个例子。

::: proposition prop:club-cof-omega-stationary (一个不是闭集的平稳集)
集合$S = \{\alpha < \omega_2 : \operatorname{cf} \alpha = \omega\}$在$\omega_2$中是平稳的，但它不是闭无界集。
:::

::: proof
*平稳。* 设$C$是$\omega_2$中的闭无界集。因为$C$无界，我们可以选取$c_0 < c_1 < \dots$⊆$C$，其中每个$c_{n+1}$都是$C$中大于$c_n$的最小元素。令$\alpha = \sup_n c_n$。因为$\omega_2$是正则的，所以$\alpha < \omega_2$；因为$C$是闭的，所以$\alpha \in C$。集合$\{c_n : n \in \omega\}$在$\alpha$中无界，且序型为$\omega$，所以$\operatorname{cf} \alpha = \omega$且$\alpha \in S$。

*不闭。* 对每个$\xi < \omega_1$，序数$\omega \cdot (\xi + 1) = \omega \cdot \xi + \omega$的共尾数为$\omega$，所以它属于$S$。这些序数在$\omega_1$中无界，所以$\sup (S \cap \omega_1) = \omega_1$。但$\operatorname{cf} \omega_1 = \omega_1$，所以$\omega_1 \notin S$，因此$S$不闭。
:::

相同的证明，将长度为$\omega_1$的递增序列替换为$c_0 < c_1 < \dots$，表明紧致序数的余数为$\omega_1$的集合在$\omega_2$中构成一个站定集（@exr:club-stationary-unbounded）。该集合与$S$不相交。因此，既非$S$也非其补集包含一个闭包集，于是$\omega_2$上的闭包滤子不是超滤子。

::: check chk:club-stationary
1. 求$\Delta_{\alpha < \omega_1} X_\alpha$，其中$X_\alpha = \{\xi : \xi > \alpha + 1\}$。
2. 后继序数集在$\omega_1$中是平稳的吗？
3. 设$S \subseteq \omega_1$为平稳的。证明对每个可数集合$A$，$S \setminus A$均为平稳的。
:::
