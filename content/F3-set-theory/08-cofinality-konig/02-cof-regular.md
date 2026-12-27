---
title: 正则基数与奇异基数
---

由@prop:cof-cof-cof可知，无穷基数$\kappa$的共尾性是一个至多为$\kappa$的无穷基数。共尾性等于自身的基数，就是没有更短的路径能到达其顶端的基数。

::: definition def:cof-regular (正则基数)
一个无穷基数$\kappa$是**正则基数**，如果$\operatorname{cf} \kappa = \kappa$。
:::

::: lean def:cof-regular
:::

::: definition def:cof-singular (奇异基数)
一个无穷基数$\kappa$是**奇异基数**，如果$\operatorname{cf} \kappa < \kappa$。
:::

::: lean def:cof-singular
:::

@ex:cof-small的第3部分说明$\aleph_0$是正则的。由@prop:cof-cof-cof可知，对每个极限$\alpha$，$\operatorname{cf} \alpha$都是正则基数。在正则基数中，每个小的子集都是有界的。

::: lemma lem:cof-bounded (小集合是有界的)
设$\kappa$为一个无限基数。每个满足$|X| < \operatorname{cf} \kappa$的子集$X \subseteq \kappa$在$\kappa$中有界：存在某个$\beta < \kappa$位于$X$的每个元素之上。
:::

::: proof
如果$X$是共尾的，其序型至少为$\operatorname{cf} \kappa$。那么$|X| \ge \operatorname{cf} \kappa$，因为$\operatorname{cf} \kappa$是基数（@prop:cof-cof-cof）。所以$X$不是共尾的，且存在某个$\beta < \kappa$，对每个$\gamma \in X$都有$\gamma < \beta$。
:::

::: lean lem:cof-bounded
:::

从这里开始，我们假设选择公理。

::: theorem thm:cof-successor-regular (后继基数是正则的)
对于每一个无限基数$\kappa$，其后继基数$\kappa^+$是正则的。
:::

::: proof
设$X \subseteq \kappa^+$是共终的，并假设$|X| \le \kappa$。序数$\kappa^+$是极限序数，所以每个$\beta < \kappa^+$都小于某个$\gamma \in X$，且$\kappa^+ = \bigcup_{\gamma \in X} \gamma$。每个$\gamma \in X$都是小于$\kappa^+$的序数，所以$|\gamma| \le \kappa$。并集界限（@thm:crd-union-bound）和@thm:crd-hessenberg给出$\kappa^+ \le |X| \cdot \kappa \le \kappa \cdot \kappa = \kappa$。这不可能。所以$\kappa^+$的每个共终子集的大小都是$\kappa^+$，且$\operatorname{cf} \kappa^+ = \kappa^+$。
:::

::: lean thm:cof-successor-regular
:::

该证明在并集界限中使用了选择公理：它为每个$\gamma \in X$选取一个到$\kappa$的单射。因此，对每个序数$\alpha$，$\aleph_{\alpha + 1}$都是正则的。对于极限指标，阿列夫的共尾度就是该指标的共尾度。

::: proposition prop:cof-aleph-omega (极限阿列夫的共尾度)
对于每个极限序数$\alpha$，$\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$。特别地，$\operatorname{cf} \aleph_\omega = \aleph_0$，且$\aleph_\omega$是奇异的。
:::

::: proof
对于极限序数$\alpha$，初始序数$\omega_\alpha$是所有满足$\xi < \alpha$的$\omega_\xi$的上确界。设$X$是$\alpha$的共终子集，其序型为$\operatorname{cf} \alpha$。映射$\xi \mapsto \omega_\xi$严格递增，所以$\{\omega_\xi : \xi \in X\}$具有相同的序型，并且在$\omega_\alpha$中共终。因此$\operatorname{cf} \omega_\alpha \le \operatorname{cf} \alpha$。

反过来，设$Y$是$\omega_\alpha$的共终子集，其序型为$\operatorname{cf} \omega_\alpha$。对于$y \in Y$，令$h(y)$为满足$y < \omega_\xi$的最小$\xi$，且它小于$\alpha$。令$\xi < \alpha$。存在某个$y \in Y$满足$y \ge \omega_\xi$，于是$h(y) > \xi$。因此$h$在$\alpha$中共终，而@lem:cof-any-map给出$\operatorname{cf} \alpha \le \operatorname{cf} \omega_\alpha$。
:::

::: lean prop:cof-aleph-omega
:::

所以$\aleph_\omega$、$\aleph_{\omega \cdot 2}$和$\aleph_{\omega^2}$都是奇异的，共尾度为$\aleph_0$。基数$\aleph_{\omega_1}$也是奇异的，共尾度为$\aleph_1$。@fig:cof-regular-singular标出了直到$\aleph_{\omega + 1}$的基数。

::: figure fig:cof-regular-singular {fig=f3-cof-regular-singular width=0.85}
基数$\aleph_0, \aleph_1, \aleph_2, \aleph_3, \dots, \aleph_\omega, \aleph_{\omega+1}$及其共尾度。基数$\aleph_0$和后继基数都是正则的。空心点$\aleph_\omega$是奇异的，共尾度为$\aleph_0$。
:::

::: remark rem:cof-weakly-inaccessible (正则极限基数)
设$\alpha$是极限序数，并假设$\aleph_\alpha > \aleph_0$是正则的。那么$\aleph_\alpha = \operatorname{cf} \alpha \le \alpha \le \aleph_\alpha$，所以$\alpha = \aleph_\alpha$。这样的基数称为弱不可达基数。如果ZFC一致，那么ZFC不能证明它存在。我们这里不证明这一点。
:::

::: check chk:cof-regular
1. $\aleph_{17}$是否是正则的？$\aleph_{\omega + 5}$是否是正则的？$\aleph_{\omega^2}$是否是正则的？
2. 求 $\operatorname{cf} \aleph_{\omega_1 + \omega}$。
3. @thm:cof-successor-regular的证明中何处使用了选择公理？
:::
