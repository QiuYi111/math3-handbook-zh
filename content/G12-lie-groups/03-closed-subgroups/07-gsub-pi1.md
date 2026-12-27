---
title: 紧致经典群的基本群
---

这些球面是$SU(n)$、$Sp(n)$和$SO(n)$的商空间。精确序列将我们关于球面的知识逐个传递到各个群中。

::: lemma lem:gsub-sphere-maps (把二维球面映入球面的映射) {lean="none: the proof needs smooth approximation of continuous maps, which Mathlib does not have"}
设$m \ge 3$。每个连续映射$S^2 \to S^m$都与常值映射同伦。
:::

::: proof
该映射与一个光滑映射$f$同伦（@prop:pou-approximation，G4 中未证明）。由于$2 < m$，像集$f(S^2)$在$S^m$中测度为零，这是萨德定理的简单情形@prop:pou-mini-sard。因此有一点$q \in S^m$不在像集中。空间$S^m \setminus \{q\}$通过球极投影与$\mathbb{R}^m$同胚。在$\mathbb{R}^m$中，每个映射都与常值映射同伦，依据$(x, s) \mapsto (1 - s)f(x)$。
:::

::: theorem thm:gsub-pi1-classical (紧致经典群的基本群) {lean="none: the proof needs the long exact sequence of a fibration, which Mathlib does not have"}
1. $SU(n)$和$Sp(n)$在$n \ge 1$时都是单连通的。
2. $\pi_1(U(n)) \cong \mathbb{Z}$在$n \ge 1$时成立，且$\det \colon U(n) \to U(1)$诱导基本群的同构。
3. $\pi_1(SO(2)) \cong \mathbb{Z}$。在$n \ge 3$时，$\pi_1(SO(n)) \cong \mathbb{Z}/2$，并且一个坐标平面内的整周旋转是一个环，其类不是平凡的。
:::

::: proof
所有这些群都是连通的（@prop:gliea-connected）。

1\. 我们对$n$归纳。$SU(1)$是一个点，$Sp(1) = SU(2)$是球面$S^3$，它单连通（@prop:fgrp-sphere）。设$n \ge 2$。在$SU(n)/SU(n - 1) \cong S^{2n-1}$的序列中，
$$ \pi_1(SU(n - 1)) \to \pi_1(SU(n)) \to \pi_1(S^{2n-1}) , $$
由归纳假设可知第一个群是平凡的。最后一个群是平凡的，因为$2n - 1 \ge 3$。由正合性可知中间群是平凡的。对于$Sp(n)/Sp(n - 1) \cong S^{4n-1}$，论证相同。

2\. 由@exr:gliea-un-quotient可知，满足$D(z) = \operatorname{diag}(z, 1, \dots, 1)$的映射$B \mapsto (B D(\det B)^{-1}, \det B)$是微分同胚$U(n) \to SU(n) \times U(1)$。由@prop:fgrp-product和第 1 部分可知，第二个分量$\det$诱导出到$\pi_1(U(1)) \cong \mathbb{Z}$的同构（@thm:fgrp-circle）。

3\. $SO(2)$是一个圆。对于$SO(3)$，结论是@prop:covr-so3。设$n \ge 4$，且$SO(n)/SO(n - 1) \cong S^{n-1}$，其中$n - 1 \ge 3$。由于$\pi_1(S^{n-1})$是平凡的，所以$i_* \colon \pi_1(SO(n - 1)) \to \pi_1(SO(n))$是满射。由@lem:gsub-sphere-maps和@thm:gsub-exact-sequence可知它是单射。所以对每个$n \ge 4$，$i_*$都是同构。它把$\mathbb{R}^{n-1}$中一个坐标平面内的整周旋转映到$\mathbb{R}^n$中同一平面内的整周旋转。对于$\mathbb{R}^n$中的另一个平面，用$SO(n)$中从$I$出发的一条路径做共轭，到达一个把一个定向平面映到另一个定向平面的矩阵。这是以$I$为基点的环的同伦。
:::

@fig:gsub-chain给出了$SO(n)$的步骤。第一步不同，见@ex:gsub-sequence-so3。

::: figure fig:gsub-chain {fig=g12-gsub-chain width=1.0}
链$SO(3) \subset SO(4) \subset SO(5)$。每个群都作用在一个球面上，而它前面的群是某个点的稳定化子。球面$S^3$和$S^4$是单连通的，且从$S^2$到它们的映射都与常值映射同伦。所以这些包含映射不改变$\pi_1$。第一步$SO(2) \subset SO(3)$有球面$S^2$，在那里$\mathbb{Z}$变成$\mathbb{Z}/2$。
:::

第四章构造了在$SO(n)$上的单连通群作为具有两片的覆叠。

::: check chk:gsub-pi1
1. 在第 3 部分的证明中，对$n = 3$哪一步不成立？
2. 求 $\pi_1(U(2) \times SO(5))$。
3. 证明$V_2(\mathbb{C}^3)$是单连通的。
:::
