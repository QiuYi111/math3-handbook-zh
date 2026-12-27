---
title: 闭无界集
---

在$\omega$上，余有限集是自然的“大集”。在$\omega_1$上，有更多自然的候选。由@prop:wo-sup和@prop:cho-countable-union可知，$\omega_1$的每个可数子集都有界，所以补集为可数的集合构成一个滤子，并且包含每个尾部。不过，$\omega_1$的序给出一个更精细的概念。这是本章其余部分的主题。在本节及接下来的三节中，$\kappa$是正则不可数基数（@def:cof-regular），你可以把它想成$\kappa = \omega_1$。由@thm:cof-successor-regular可知，每个后继基数都是正则的，所以$\omega_1$和$\omega_2$都是例子。

::: definition def:club-club (闭无界集)
设$C \subseteq \kappa$。如果对每个满足$\sup(C \cap \alpha) = \alpha$的极限序数$\alpha < \kappa$都有$\alpha \in C$，就称集合$C$在$\kappa$中是*闭*的。如果对每个$\beta < \kappa$都存在$\gamma \in C$使得$\gamma \ge \beta$，就称它在$\kappa$中是*无界*的。$\kappa$中的**俱乐部集**是$\kappa$的闭无界子集。
:::

::: lean def:club-club
:::

一个集合$C$是闭集当且仅当$\sup X \in C$对每个非空$X \subseteq C$，若$\sup X < \kappa$成立。如果$X$有最大元素，则$\sup X$就是该元素。如果没有，则$\alpha = \sup X$是一个极限序数且$\sup (C \cap \alpha) = \alpha$。因此，$C$中每个递增点列的极限在$C$中，只要它低于$\kappa$。@fig:club-club展示了一个$\omega_1$中的俱乐部。

::: figure fig:club-club {fig=f3-club-club width=0.9}
$\omega_1$中的一个闭无界集，画在一条一直上升到$\omega_1$的直线上。闭无界集中任取一个用颜色标出的递增点列，它的上确界也在闭无界集中，用一个实心环标出。后继序数用空心点表示，它们构成一个无界但非闭的集合。
:::

*$\omega_1$中的例子。* 集合$\omega_1$是闭无界集，每个尾部$\{\alpha : \beta < \alpha < \omega_1\}$也是闭无界集。可数极限序数构成闭无界集：极限序数的上确界仍是极限序数，并且$\beta + \omega$是位于$\beta$之上的极限序数。后继序数构成一个无界但非闭的集合：$\omega$是它下方所有后继序数的上确界。可数集不是闭无界集，因为它有界。集合$\omega + 1 = \{0, 1, \dots, \omega\}$是闭集，但有界。

下一个定理是主要工具。它需要$\operatorname{cf} \kappa > \omega$，这就是我们选择$\kappa$为正则且不可数的原因。

::: theorem thm:club-club-filter (俱乐部滤波器)
设$\kappa$是一个正则不可数基数。

1. 在$\kappa$中少于$\kappa$个俱乐部的交集仍是一个俱乐部。
2. 包含某个闭无界集的集合$A \subseteq \kappa$构成$\kappa$上的一个滤子，称为*闭无界滤子*。少于$\kappa$个成员的交集仍在其中，并且它不含有界集。
:::

::: proof
*第1部分。* 设$\lambda < \kappa$，对每个$\xi < \lambda$，设$C_\xi$为一个闭无界集，其交集为$C$。设$\alpha < \kappa$为极限序数，且满足$\sup(C \cap \alpha) = \alpha$。对每个$\xi$，有$C_\xi \cap \alpha \supseteq C \cap \alpha$，所以$\sup (C_\xi \cap \alpha) = \alpha$且$\alpha \in C_\xi$。所以$C$是闭集。

下面证明有界性。设$\beta < \kappa$。我们在$\kappa$以下构造$\beta_0 < \beta_1 < \dots$。设$\beta_0 = \beta$。给定$\beta_n$，对每个$\xi < \lambda$，令$\gamma_{n, \xi}$为$C_\xi$中在$\beta_n$以上的最小元，并令$\beta_{n+1} = \sup_{\xi < \lambda} (\gamma_{n, \xi} + 1)$。这是小于$\kappa$的$\lambda < \kappa$个序数的上确界，所以$\beta_{n+1} < \kappa$，因为$\kappa$是正则的。设$\alpha = \sup_n \beta_n$。则$\alpha < \kappa$，因为$\operatorname{cf} \kappa > \omega$，且$\alpha$是极限序数。对每个$\xi$，$C_\xi$中的点$\gamma_{n, \xi}$满足$\beta_n < \gamma_{n, \xi} < \beta_{n+1} < \alpha$。所以$\sup (C_\xi \cap \alpha) = \alpha$，且$\alpha \in C_\xi$。因此$\alpha \in C$且$\alpha > \beta$。

*第2部分。* 集合$\kappa$是闭无界集。空集不含闭无界集，因为闭无界集是无界的，所以非空。包含闭无界集的集合，它的超集也包含这个闭无界集。如果对$\xi < \lambda < \kappa$有$A_\xi \supseteq C_\xi$，那么由第1部分，$\bigcap_\xi A_\xi$包含闭无界集$\bigcap_\xi C_\xi$。有界集不含任何无界集，所以也不含闭无界集。
:::

::: lean thm:club-club-filter
:::

对$\kappa = \omega_1$，闭无界滤子对可数交封闭，且不含任何可数集。9.7节说明它不是超滤子。正规函数能给出许多闭无界集。第4章在所有序数上定义了它们（@def:tfr-normal）。这里，函数$f : \kappa \to \kappa$是*正规的*，如果它严格递增，并且对每个极限序数$\alpha < \kappa$有$f(\alpha) = \sup_{\beta < \alpha} f(\beta)$。如第4章所述，对每个$\beta$有$f(\beta) \ge \beta$（@lem:wo-increasing）。

::: proposition prop:club-fixed-points (正规函数给出的闭无界集)
设$\kappa$是正则不可数基数，$f : \kappa \to \kappa$是正规函数。则$f$的值域和$f$的不动点集合$\{\alpha < \kappa : f(\alpha) = \alpha\}$都是$\kappa$中的闭无界集。
:::

::: proof
*值域。* 它是无界的，因为$f(\beta) \ge \beta$。设$\alpha < \kappa$是极限序数，且$\sup(\operatorname{ran} f \cap \alpha) = \alpha$。集合$\{\beta : f(\beta) < \alpha\}$是$\kappa$的初始段，所以它是一个序数$\delta$，且$0 < \delta \le \alpha$。若$\delta = \gamma + 1$，则$f(\gamma)$是$\operatorname{ran} f \cap \alpha$的最大元，上确界为$f(\gamma) < \alpha$。所以$\delta$是极限序数，且$f(\delta) = \sup_{\beta < \delta} f(\beta) = \sup(\operatorname{ran} f \cap \alpha) = \alpha$。

*不动点。* 设$\alpha < \kappa$是极限序数，且$\sup(D \cap \alpha) = \alpha$，其中$D$是不动点集。则$f(\alpha) = \sup_{\beta < \alpha} f(\beta) = \sup_{\beta \in D \cap \alpha} f(\beta) = \sup (D \cap \alpha) = \alpha$，因为$f$递增，且$D \cap \alpha$在$\alpha$中无界。所以$D$是闭集。下面证明有界性。设$\beta < \kappa$，并设$\beta_0 = \beta + 1$和$\beta_{n+1} = f(\beta_n)$。这个序列不下降，且$\alpha = \sup_n \beta_n < \kappa$，因为$\operatorname{cf} \kappa > \omega$。如果序列从某个$n$起恒定，那么$\alpha = \beta_n$是不动点。如果不是，那么$\alpha$是极限序数，且$f(\alpha) = \sup_n f(\beta_n) = \sup_n \beta_{n+1} = \alpha$。两种情形下都有$\alpha > \beta$。
:::

::: lean prop:club-fixed-points
:::

后半部分在$\kappa$中是@thm:tfr-fixed-point。例如，由@prop:oar-exp-laws，$\alpha \mapsto \omega^\alpha$是正规函数，并且把$\omega_1$映到$\omega_1$。因此，位于$\omega_1$下方的 epsilon 数在$\omega_1$中构成一个闭无界集。映射$\alpha \mapsto \omega \cdot \alpha$也是正规的，它的值域是$0$以及可数极限序数。

::: check chk:club-clubs
1. 下列哪些集合是$\omega_1$中的闭无界集？(a) $\{\omega \cdot \alpha : \alpha < \omega_1\}$。(b) $\{\alpha + 1 : \alpha < \omega_1\}$。(c) $\{\alpha : \omega^2 < \alpha < \omega_1\}$。(d) 可数的$\alpha$，使得$\alpha$是极限极限序数的极限。
2. 为什么$\omega_1$的可数子集是有界的？
3. @thm:club-club-filter的证明在哪里用到$\kappa$是正则的，又在哪里用到$\operatorname{cf} \kappa > \omega$？
:::
