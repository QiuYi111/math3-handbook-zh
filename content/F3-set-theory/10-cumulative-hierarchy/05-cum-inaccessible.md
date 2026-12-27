---
title: 不可达基数
---

阶段$V_{\omega + \omega}$不满足替换公理，因为一个大小为$\aleph_0$的集合的像集超出了这个阶段。如果阶段$V_\kappa$中的集合都很小，而$\kappa$不能用少于$\kappa$步达到，就称阶段对替换封闭。具有这些性质的基数叫不可达基数。

::: definition def:cum-inaccessible (不可达基数（定义）)
基数$\kappa$如果不可数、正则（@def:cof-regular）并且是强极限（@def:cof-strong-limit），即对每个基数$\mu < \kappa$都有$2^\mu < \kappa$，就称它为**不可达基数**。
:::

::: lean def:cum-inaccessible
:::

基数$\aleph_0$是正则的，也是强极限，但它是可数基数；定义还要求可数以上的条件。在广义连续统假设下，对每个无限基数$\mu$都有$2^\mu = \mu^+$，因此每个极限基数都是强极限。没有这个假设时，一个不可数、正则且是极限基数、但未必是强极限的基数称为*弱不可达基数*。

低于不可达序数的阶段都很小。设$\kappa$为不可达的。我们通过$\alpha$上的归纳法证明：对每个$\alpha < \kappa$，有$|V_\alpha| < \kappa$。对于$\alpha = 0$，该阶段是空集。若$|V_\alpha| = \mu < \kappa$，则$|V_{\alpha + 1}| = 2^\mu < \kappa$，因为$\kappa$是强极限。若$\alpha < \kappa$是极限，则$V_\alpha$是$|\alpha| < \kappa$个集合的并集，每个集合的大小小于$\kappa$。这些大小的上确界小于$\kappa$（@lem:cof-bounded），因此由@thm:crd-union-bound可知，该并集的大小小于$\kappa$。每个$x \in V_\kappa$都包含在某个$V_\alpha$中，且$\alpha < \kappa$成立，所以$x \subseteq V_\alpha$且$|x| < \kappa$。最后，$V_\kappa$是$\kappa$个大小小于$\kappa$的集合的并集，且包含$\kappa$，所以$|V_\kappa| = \kappa$。

::: theorem thm:cum-inaccessible-model (泽姆洛模型)
如果$\kappa$是不可达基数，那么$V_\kappa$是ZFC的一个模型。
:::

::: proof
由于$\kappa$是大于$\omega$的极限序数，@prop:cum-zermelo-model给出了除替换公理之外的所有公理。设$x \in V_\kappa$，并设$F$是从$x$到$V_\kappa$、由某个公式在$V_\kappa$中定义的函数。$F$的像集由$V$中的替换公理可知是集合，我们证明它属于$V_\kappa$。对每个$y \in x$，令$\alpha_y = \operatorname{rank}(F(y)) < \kappa$。如上所示，$|x| < \kappa$成立。少于$\kappa$个小于$\kappa$的序数组成的集合有小于$\kappa$的上界，因为$\kappa$是正则的（@lem:cof-bounded）。所以存在$\beta < \kappa$，使得对每个$y \in x$都有$\alpha_y < \beta$。于是$F$的像集是$V_\beta$的子集，并且属于$V_{\beta + 1} \subseteq V_\kappa$。
:::

@fig:cum-inaccessible展示了这张图。在$\kappa$下方，宇宙是一个整体的小小复制品：一个作为集合的ZFC模型。这有所代价。

::: figure fig:cum-inaccessible {fig=f3-cum-inaccessible width=0.75}
宇宙在不可达基数$\kappa$处被截断。彩色的部分$V_\kappa$是ZFC的一个模型。每个阶段$V_\alpha$在$\alpha < \kappa$时元素个数少于$\kappa$，因此$V_\kappa$中没有元素能达到第$\kappa$层。
:::

*如果 ZFC 一致，那么 ZFC 不能证明不可达基数存在。*假设 ZFC 证明了某个不可达基数$\kappa$存在。那么由@thm:cum-inaccessible-model，ZFC 证明了集合$V_\kappa$是 ZFC 的一个模型。有模型的理论是一致的，而 ZFC 也证明这一事实。所以 ZFC 证明了自身的一致性。由哥德尔第二不完备性定理（@thm:inc-second），ZFC 就不一致了。因此，一致的 ZFC 不能证明不可达基数存在。

“不存在不可达基数”这一命题也与 ZFC 一致，只要 ZFC 本身一致。如果某个 ZFC 模型没有不可达基数，那就完成了。否则，设$\kappa$为它最小的不可达基数。那么$V_\kappa$包含其所有成员的子集，因此它正确地计算小于$\kappa$的幂集和共尾数。所以$V_\kappa$是 ZFC 的一个模型，其中没有不可达基数。“不可达基数存在”是*大基数公理*中的第一条，F9 在 ZFC 的模型中还会再次遇到它。

::: check chk:cum-inaccessible
1. 为什么$\aleph_\omega$不是不可达的？为什么$\aleph_1$不是不可达的？
2. 如果$\kappa$不可达，$\mathbb{R}$是$V_\kappa$的成员吗？$V_{\omega + \omega}$呢？
3. @thm:cum-inaccessible-model的证明在哪里用到了$\kappa$是正则的？在哪里用到了$\kappa$是强极限？
:::
