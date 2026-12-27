---
title: 正截面曲率
---

在@thm:svar-bonnet-myers中，两端必须为$0$，而这有代价。在闭测地线上，平行场的代价为零。

## 辛格定理

::: lemma lem:svar-synge (闭测地线)
设$M$具有正的截面曲率，设$\gamma \colon [0, L] \to M$是单位速度的闭测地线，$\gamma'(L) = \gamma'(0)$。设$E$是沿$\gamma$的平行单位场，满足$E \perp \gamma'$和$E(L) = E(0)$。则对于小的$s \ne 0$，闭路$c_s(t) = \exp(sE(t))$比$\gamma$短。它们与$\gamma$自由同伦。
:::

::: proof
映射$f(s, t) = \exp(sE(t))$是闭路的同伦。曲线$s \mapsto f(s, t)$是测地线，因此$Z = 0$。由于$E' = 0$，长度$L(c_s)$在$s = 0$处的一阶导数为$0$。由@eq:svar-length
$$ \frac{d^2}{ds^2} L(c_s) \Big|_{s=0} = I(E, E) = -\int_0^L K(E, \gamma') \, dt < 0 . $$ {#eq:svar-synge}
所以当$s \ne 0$很小时，$L(c_s) < L$成立。
:::

@fig:svar-synge给出了球状曲面上的这类闭路。

::: figure fig:svar-synge {fig=g8-svar-synge width=1.0}
(a) 半轴为$1$、$1$、$0.6$的球状曲面的赤道，以及在$s = \pm 0.2$和$\pm 0.4$时的闭路$\exp(sE)$，其中$E$指向北。 (b) 这些闭路的长度。它为$s = 0$时是$6.283$，为$s = 0.2$时是$5.957$，为$s = 0.4$时是$5.153$。虚线抛物线的二阶导数为$-2\pi K = -17.45$，其中$K = \frac{1}{0.36}$在赤道上。
:::

::: theorem thm:svar-synge (辛格)
设$M$为维度是$n$的紧致连通黎曼流形，其截面曲率为正。

1. 如果$n$是偶数且$M$可定向，则$M$是单连通的。
2. 如果$n$是奇数，则$M$是可定向的。
:::

这是**Synge的定理**。

::: proof
*思路：若该命题不成立，则存在一类闭路，其中有一条最短闭路。$n$的奇偶性给出一个闭合的平行场，因此这条闭路不是最短的。*

*平行移动与定向。* 沿闭路$c$，平行移动是$T_{c(0)}M$上的正交映射。我们说$c$反转定向，是指它的行列式为$-1$。沿$c$平行移动的定向是$c$到定向二重覆盖（@prop:stk-double-cover）的提升，而$c$恰好当这个提升不闭合时反转定向。由同伦提升，这只依赖于$c$的自由同伦类。若没有闭路反转定向，则从同一点出发的平行移动给出$M$的一个定向。

*闭路类。* 假设该定理不成立。在情况1中，存在一条不与常值闭路自由同伦的闭路。在情况2中，存在一条反转定向的闭路，因此它也不与常值闭路自由同伦。设$\mathcal{C}$为它的类。由@thm:hori-closed-geodesic可知，$\mathcal{C}$中包含一条最短闭路$\gamma$，它是闭测地线。我们令它以单位速度行进。

*不动向量。* 设$P$为绕$\gamma$平行移动得到的映射。它保持$\gamma'(0)$不动。设$Q$为它在$\gamma'(0)^\perp$上的限制，其维数为$n - 1$。在情况1中$\det P = 1$，在情况2中$\det P = -1$。因此在两种情况下
$$ \det Q = \det P = (-1)^n . $$ {#eq:svar-parity}
假设$1$不是正交映射$Q$的特征值。则其特征值为$-1$，以及成对的$e^{\pm i\theta}$，其乘积为$1$。因此特征值的个数$-1$具有$n - 1$的奇偶性，且与$\det Q = (-1)^{n-1}$相反，违背了@eq:svar-parity。故存在一个单位向量$e \perp \gamma'(0)$，满足$Qe = e$。平行场$E$具有$E(0) = e$，形成闭合曲线。由@lem:svar-synge可知，在$\mathcal{C}$中存在一个更短的环路。这导致矛盾。
:::

::: corollary cor:svar-even (偶数维)
设$M$紧致连通且截面曲率为正，$n$为偶数。则$\pi_1(M)$是平凡的，或只有两个元素。
:::

::: proof
如果$M$可定向，则由@thm:svar-synge可知它是单连通的。如果不可定向，它的定向覆盖$\tilde{M} \to M$连通、紧致且可定向，并且在@prop:rmet-covering-metric的度量下有$K > 0$。由@thm:svar-synge可知$\tilde{M}$是单连通的。这个覆盖有两片，因此$\pi_1(M)$有两个元素（@thm:covr-deck-group）。
:::

::: example ex:svar-projective-product (射影空间及其乘积)
当$n$为偶数时，空间$\mathbb{R}P^n$的基本群有两个元素，并且不可定向。当$n$为奇数时，它可定向（@prop:stk-projective），正如第2部分所要求的。第1部分需要偶数维：$\mathbb{R}P^3$有$K = 1$，可定向，但不是单连通的。

流形$\mathbb{R}P^2 \times \mathbb{R}P^2$的基本群有四个元素（@cor:covr-rpn，@prop:fgrp-product）。因此由@cor:svar-even，它没有截面曲率为正的度量，尽管乘积度量有$\operatorname{Ric} > 0$。在$S^2 \times S^2$上，辛格定理不适用。霍普夫曾问：这个流形是否有截面曲率为正的度量？这个问题目前仍未解决[@ziller2014]。
:::

## 弗兰克尔定理

两个大圆在$S^2$上总是相交。这有一个一般的推广形式。

::: theorem thm:svar-frankel (弗兰克尔)
设$M$为维度是$n$的完备连通黎曼流形，其截面曲率为正。设$A, B \subseteq M$是紧致、嵌入、全测地的子流形，非空，且$\dim A + \dim B \ge n$。则$A \cap B \ne \emptyset$。
:::

这是**弗兰克尔定理**。

::: proof
假设$A \cap B = \emptyset$。紧集$A$和$B$之间的距离为$\ell > 0$，存在$p \in A$和$q \in B$满足$d(p, q) = \ell$。由@thm:hori-hopf-rinow可知，存在一条从$p$到$q$的单位速度最短测地线$\gamma \colon [0, \ell] \to M$。从$A$到$B$的曲线都没有更短的，因此$\gamma$垂直于$A$和$B$（@cor:rgeo-perpendicular）。

设 $P \colon T_pM \to T_qM$ 是沿 $\gamma$ 的平行移动。$P(T_pA)$ 和 $T_qB$ 都位于 $\gamma'(\ell)^\perp$ 中，其维数为 $n - 1$。它们的维数之和至少为 $n$。因此它们有一个公共单位向量。这意味着存在一个沿 $\gamma$ 的平行单位场 $E \perp \gamma'$，具有 $E(0) \in T_pA$ 和 $E(\ell) \in T_qB$。

设$c_s(t) = \exp(sE(t))$。由于$A$和$B$是全测地的，对小的$s$有$c_s(0) \in A$和$c_s(\ell) \in B$。曲线$s \mapsto c_s(t)$是测地线，所以$Z = 0$。由于$E \perp \gamma'$，一阶变分$0$。由@eq:svar-length可知二阶变分为$-\int_0^\ell K(E, \gamma') \, dt < 0$。因此对小的$s \ne 0$，$c_s$比$\ell$短，矛盾。
:::

::: example ex:svar-frankel (射影子空间)
在$\mathbb{C}P^n$中，子空间$\mathbb{C}P^a$和$\mathbb{C}P^b$是等距变换不动点集的连通分支，因此它们是全测地的（@prop:rgeo-fixed-set）。当$a + b \ge n$时它们相交，线性代数也说明了这一点。在$S^2 \times S^2$中，取乘积度量$S^2 \times \{x\}$，当$x \ne y$时$S^2 \times \{y\}$不相交，并且它们的维数之和为$4$。那里的$K$有零点。所以，带有$K > 0$的$S^2 \times S^2$上的度量中，这两个球面不可能同时全测地。
:::

::: check chk:svar-synge
1. 对平坦环面的闭测地线，@lem:svar-synge的证明在哪里失效？
2. 对于$S^n$的大圆和$\mathbb{R}P^n$的最短闭测地线，映射$Q$分别是什么？
3. 一个维度为$4$、满足$K > 0$的紧致$M$，能包含两个不相交的全测地曲面吗？
:::
