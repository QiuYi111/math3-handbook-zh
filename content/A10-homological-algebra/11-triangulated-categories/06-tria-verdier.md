---
title: Verdier 的商
---

## 子范畴

::: definition def:tria-thick (三角子范畴和厚子范畴)
三角范畴$\mathcal{T}$的一个*三角子范畴*$\mathcal{N}$是一个满子范畴，它包含$0$，并在同构以及移位$[1]$和$[-1]$下封闭。如果它包含一个区分三角形的头两个对象，那么它也包含第三个对象。如果它只要包含$X \oplus Y$就也包含$X$和$Y$，那么它称为**厚子范畴**。
:::

::: lean def:tria-thick
:::

由 TR2，它包含任意两个对象时，就包含一个区分三角形的全部三个对象。对阿贝尔范畴$\mathcal{A}$，无环复形构成$\mathsf{K}(\mathcal{A})$的一个厚子范畴。更一般地，@exr:tria-kernel对每个同调函子都成立。

我们希望使$\mathcal{N}$中的对象变为零。于是，由@prop:tria-five，第三个对象属于$\mathcal{N}$的态射必须变为同构。令$S_{\mathcal{N}}$为形如$s\colon X \to Y$、具有区分三角形$X \xrightarrow{s} Y \to N \to X[1]$（其中$N \in \mathcal{N}$）的态射类。对无环复形，$S_{\mathcal{N}}$就是拟同构类（@cor:lexh-cone-qis）。

::: theorem thm:tria-verdier-quotient (Verdier 商) {lean="none: this library has not stated the quotient category and its universal property yet"}
设$\mathcal{N}$是$\mathcal{T}$的一个三角子范畴。

1. $S_{\mathcal{N}}$具有分式演算。
2. 设$\mathcal{T}/\mathcal{N} = \mathcal{T}[S_{\mathcal{N}}^{-1}]$，并把$\mathcal{T}/\mathcal{N}$中的三角形称为区分的，如果它同构于某个$\mathcal{T}$中的区分三角形在$Q$下的像。那么$\mathcal{T}/\mathcal{N}$是三角范畴，$Q$是三角函子。
3. 我们对$N \in \mathcal{N}$有$Q(N) = 0$。凡在$\mathcal{T}$上满足：对所有$N \in \mathcal{N}$都有$F(N) = 0$的三角函子$F$，都恰好分解为$\bar{F}Q$，其中$\bar{F}$是唯一的函子，且$\bar{F}$是三角函子。
:::

范畴$\mathcal{T}/\mathcal{N}$称为 **Verdier 商**（@fig:tria-quotient）。

::: figure fig:tria-quotient {fig=a10-tria-quotient width=0.9}
一个三角范畴及其对$\mathcal{N}$的商。$\mathcal{N}$中的对象变为$0$。第三个对象属于$\mathcal{N}$的态射$s$变为同构，因此$X$和$X'$同构。
:::

::: proof
*第 1 部分。* F1： $1_X$的第三个对象是$0$。若$u$和$v$在$S_{\mathcal{N}}$中，则在 TR4 中，$u$和$v$的第三个对象在$\mathcal{N}$中。因此$vu$的第三个对象也在其中，并且$vu \in S_{\mathcal{N}}$。

F2：设$f\colon X \to Y$，并设$Y' \xrightarrow{s} Y \xrightarrow{e} N \to Y'[1]$是区分的，其中$N \in \mathcal{N}$。由 TR1 和 TR2，存在区分三角形$X' \xrightarrow{t} X \xrightarrow{ef} N \to X'[1]$。所以$t \in S_{\mathcal{N}}$。由 TR2 和 TR3，态射$f$和$1_N$延拓为这些三角形之间的态射。它的第一项$f'\colon X' \to Y'$满足$sf' = ft$。

F3：设$s\colon Y \to Y'$属于$S_{\mathcal{N}}$，且$h = f - g$满足$sh = 0$。在区分三角形$N \xrightarrow{n} Y \xrightarrow{s} Y' \to N[1]$中（其中$N \in \mathcal{N}$），由@prop:tria-long-exact，对某个$e\colon X \to N$有$h = ne$。取一个区分三角形$X' \xrightarrow{t} X \xrightarrow{e} N \to X'[1]$。则$t \in S_{\mathcal{N}}$和$ht = net = 0$。

*第 2 部分。* 移位把$S_{\mathcal{N}}$映到自身，所以它可以延拓到$\mathcal{T}/\mathcal{N}$，而由@thm:tria-fractions，它是可加的。

TR1 和 TR2：态射$Q(f)Q(s)^{-1}$同构于$Q(f)$，且$f$在$\mathcal{T}$中有区分三角形。TR1 的其余部分和 TR2 成立，因为它们在$\mathcal{T}$中成立。

*长正合序列。* 我们证明，对$\mathcal{T}$中区分三角形$(u, v, w)$的像，$\operatorname{Hom}_{\mathcal{T}/\mathcal{N}}(W, -)$在$Y$处正合。设$Q(b)Q(s)^{-1}\colon W \to Y$与$Q(v)$的合成是$0$。则$Q(vb) = 0$，所以对某个$t \in S_{\mathcal{N}}$有$vbt = 0$，且对某个$a$有$bt = ua$。所以$Q(b)Q(s)^{-1} = Q(u)\,Q(a)Q(st)^{-1}$。由于 TR2 成立，@eq:tria-hom-out在$\mathcal{T}/\mathcal{N}$中正合。所以@prop:tria-five的第 1 部分在那里成立，证明相同。

TR3：设$(u, v, w)$和$(u', v', w')$是$\mathcal{T}$中的区分三角形，设$\alpha\colon X \to X'$和$\beta\colon Y \to Y'$是$\mathcal{T}/\mathcal{N}$中的态射，满足$\beta Q(u) = Q(u')\alpha$。写$\beta = Q(b)Q(t)^{-1}$，其中$t\colon Y_1 \to Y$。对$u$和$t$应用 F2，再对公分母与$\alpha$应用 F2，得到$s\colon X_1 \to X$属于$S_{\mathcal{N}}$，以及$a\colon X_1 \to X'$和$u_1\colon X_1 \to Y_1$满足
$$ \alpha = Q(a)Q(s)^{-1}, \qquad tu_1 = us . $$
于是$Q(bu_1) = \beta Q(us) = Q(u')\alpha Q(s) = Q(u'a)$。由@thm:tria-fractions的第 2 部分，可以把$X_1$换成$S_{\mathcal{N}}$中某个态射的源，使$bu_1 = u'a$在$\mathcal{T}$中成立。取$\mathcal{T}$的区分三角形$X_1 \xrightarrow{u_1} Y_1 \to Z_1 \to X_1[1]$。由$\mathcal{T}$中的 TR3，两对态射$(s, t)$和$(a, b)$延拓为三角形之间的态射，其第三项分别为$c\colon Z_1 \to Z$和$c'\colon Z_1 \to Z'$。由于$Q(s)$和$Q(t)$是同构，$Q(c)$也是同构。态射$Q(c')Q(c)^{-1}$就是所需的第三项。

TR4：设$\alpha\colon X \to Y$和$\beta\colon Y \to Z$是$\mathcal{T}/\mathcal{N}$的态射。将$\beta = Q(v)Q(t)^{-1}$写成$t\colon Y_1 \to Y$的形式，将$Q(t)^{-1}\alpha = Q(u)Q(s)^{-1}$写成$s\colon X_1 \to X$和$u\colon X_1 \to Y_1$的形式。因此，对$\alpha$、$\beta$与对$Q(u)$、$Q(v)$是同构的。由TR3及@prop:tria-five的第一部分可知，这三个给定的三角形同构于$u$、$v$和$vu$所对应三角形的像。$\mathcal{T}$的一个八面体的像给出$f$和$g$。

*第3部分。* 态射$N \to 0$在$S_{\mathcal{N}}$中，所以$Q(N) = 0$。若$s \in S_{\mathcal{N}}$，则$F(s)$由@prop:tria-five可知是同构。所以$\bar{F}$由@thm:tria-fractions可知存在且唯一。它是三角化的，因为$\mathcal{T}/\mathcal{N}$的每个特殊三角形都来自$\mathcal{T}$。
:::

## 什么变成零

::: proposition prop:tria-verdier-kernel (商的核) {lean="none: the proof is long and is left to a later pass"}
设$\mathcal{N}$是$\mathcal{T}$的三角子范畴。则$Q(X) = 0$当且仅当$X$是$\mathcal{N}$中某个对象的直和项。若$\mathcal{N}$是厚子范畴，则$Q(X) = 0$当且仅当$X \in \mathcal{N}$。
:::

::: proof
若$X \oplus Y \in \mathcal{N}$，则$Q(X) \oplus Q(Y) = 0$，所以$Q(X) = 0$。反之，设$Q(1_X) = 0$。由@thm:tria-fractions知，$S_{\mathcal{N}}$中存在某个$t\colon X' \to X$满足$0$。三角形$0\colon X' \to X$的第三个对象是$X \oplus X'[1]$（@exr:tria-sum）。所以$X \oplus X'[1] \in \mathcal{N}$。
:::

::: example ex:tria-rational (有限上同调变为零)
设$\mathcal{T}$为@ex:tria-k0的范畴，设$\mathcal{N}$由具有有限上同调群的复形构成。它是厚子范畴。$\mathbb{Z} = \operatorname{Hom}(\mathbb{Z}, \mathbb{Z})$中的每个$n \neq 0$都在$S_{\mathcal{N}}$中，因为锥$P_n$的上同调是$\mathbb{Z}/n$。我们断言$\operatorname{Hom}_{\mathcal{T}/\mathcal{N}}(\mathbb{Z}, \mathbb{Z}) = \mathbb{Q}$。

设$\mathbb{Z} \xleftarrow{s} A \xrightarrow{f} \mathbb{Z}$为一个屋顶。则$H^0(s)$有有限余核，所以$H^0(A) = \operatorname{Hom}(\mathbb{Z}, A)$中某个类映到整数$n \neq 0$。我们沿这个$\mathbb{Z} \to A$限制屋顶，得到整数构成的屋顶$(n, m)$。两个这样的屋顶$(n, m)$和$(n', m')$等价当且仅当$m/n = m'/n'$。
:::

::: example ex:tria-roof (不是态射的屋顶)
设$\mathcal{N}$为$\mathsf{K}(\mathsf{Ab})$中的无环复形。复形$P$的@ex:tria-opening有准同构$s\colon P \to \mathbb{Z}/2$和态射$\pi\colon P \to \mathbb{Z}[1]$。所以存在屋顶
$$ \mathbb{Z}/2 \xleftarrow{\ s\ } P \xrightarrow{\ \pi\ } \mathbb{Z}[1] . $$ {#eq:tria-roof-z2}
它不是任何$f$的$Q(f)$。$\mathsf{K}(\mathsf{Ab})$中唯一的$\mathbb{Z}/2 \to \mathbb{Z}[1]$是$0$，因为这两个复形没有共同的次数。若屋顶是$0$，则$Q(\pi) = 0$，且对准同构$t\colon A \to P$有$\pi t = 0$。由于$P$是有界投射群复形，@cor:resl-complex-projective给出$r\colon P \to A$，且$tr = 1$。于是$\pi = \pi t r = 0$，但由@ex:tria-opening知$\pi \neq 0$。
:::

屋顶@eq:tria-roof-z2是新的，它是另一种形式的扩张$0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$。第12章研究$\mathsf{K}(\mathcal{A})$模去无环复形，这就是导出范畴。

::: check chk:tria-verdier
1. $\mathcal{T}/\mathcal{N}$对于$\mathcal{N} = 0$和对于$\mathcal{N} = \mathcal{T}$是什么？
2. 设 $N \in \mathcal{N}$。为何 $Q(X) \cong Q(X \oplus N)$？
3. 在@ex:tria-rational中，$\mathbb{Z}$和$P_6$在$\mathcal{T}/\mathcal{N}$中的像是什么？
:::
