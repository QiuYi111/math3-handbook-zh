---
title: 尖点特征与有限域
---

## 尖点特征与有限域 {#sec:mck-a5-link link=A5}

本节把本章与A5联系起来，本书其余部分不依赖本节。

A5第5章证明：对每个$q$，存在含有$q^2$个元素的域$E$，它包含$F$。它还证明：$E^{\times}$是阶为$q^2 - 1$的循环群，Frobenius 映射$x \mapsto x^q$生成$E$在$F$上的自同构。第6.6节在$G$中遇到了这个域：椭圆矩阵是$E^{\times} \setminus F^{\times}$中的元素，作用在$E \cong F^2$上。两个这样的元素在$G$中共轭，当且仅当它们相等，或可通过$x \mapsto x^q$互换。椭圆环面$E^{\times} \subseteq G$在尖点特征中起的作用，就像$T$在主级数中起的作用。

尖点特征由循环群$E^{\times}$的特征$\varphi$索引，其中$\varphi^q \ne \varphi$，$\varphi^q(x) = \varphi(x^q)$，并取到$\varphi \sim \varphi^q$。共有$q^2 - 1$个特征$\varphi$，其中$q - 1$个满足$\varphi^q = \varphi$，即通过范数$x \mapsto x^{q+1}$映到$F^{\times}$的那些特征。因此共有$(q^2 - q)/2$对，这正是@thm:mck-gl2-degrees中得到的尖点特征数。由$\mathrm{St}$（主级数特征）和$\operatorname{Ind}_{E^{\times}}^G\varphi$可构造出$\varphi$的特征，它在椭圆元素$\zeta$处的值为$-(\varphi(\zeta) + \varphi(\zeta^q))$[@fultonharris1991，第5.2节]。因此，特征值在$F$中的分裂类承载主级数；特征值在$E$中而不在$F$中的椭圆类承载尖点特征。
