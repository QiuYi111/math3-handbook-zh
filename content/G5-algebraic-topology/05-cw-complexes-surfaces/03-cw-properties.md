---
title: CW复形的性质
---

本节证明本卷其余部分用到的CW复形性质。紧集只与有限多个胞相交。有限复形是紧的且是豪斯多夫的。CW对具有同伦扩张性质，如第1章所承诺的，因此可缩子复形可以收缩为一个点。本节以可缩空间$S^\infty$结束。

## 紧集与有限复形

::: theorem thm:cw-compact-finite (紧集只与有限多个胞相交) {lean="none: this library has not stated it yet"}
设$X$是一个CW复形。

1. $X$的每个紧子集$C$只与有限多个开胞相交。特别地，$C$位于某个骨架$X^n$中。
2. 每个闭胞只与有限多个开胞相交。
3. $X$是紧致的当且仅当它是有限的。
:::

::: proof
对于第1部分，对每个与$C$相交的开胞$e_\alpha$选取一个点$x_\alpha \in C \cap e_\alpha$，并设$P$为这些点的集合。我们证明每个子集$T \subseteq P$在$X$中是闭的。由@def:cw-complex的条件3，只需证明$T \cap X^n$在$X^n$中是闭的，对$n$用归纳法。对于$n = 0$，这成立，因为$X^0$是离散的。设$n \ge 1$，并设$\alpha \in J_n$。集合$T$在$e_\alpha$中至多含有一个点。所以$T \cap X^n$在$D^n_\alpha$中的原像是$\varphi_\alpha^{-1}(T \cap X^{n-1})$，再加上$\operatorname{int} D^n_\alpha$中至多一个点。第一个集合由归纳假设是闭的，因为$\varphi_\alpha$连续。由@lem:cw-attach的第3部分，$T \cap X^n$是闭的。

因此$P$在$X$中是闭的，且$P$的每个子集在$P$中是闭的，所以$P$是离散空间。作为紧空间$C$的闭子集，它是紧的（@thm:tcpt-closed-subset）。紧离散空间是有限的。所以$C$只与有限多个开胞相交，且$C$位于这些胞中维度最大的$X^n$中，其中$n$为最大维度。

对于第2部分，闭胞是紧的，因为它是$D^n$的像。对于第3部分，有限复形是其有限多个闭胞的并，由@lem:cw-topology的第2部分可知。每个闭胞都是紧的，所以它们的并是紧的。反过来，若$X$是紧的，则第1部分取$C = X$表明$X$只有有限多个胞。
:::

第二部分讨论“闭有限”性质。某些将空间划分为开胞的分划不满足这一性质。闭圆盘$D^2$是开圆盘与$S^1$上各点的并集。这不是CW结构，因为闭$2$-胞与无穷多个$0$-胞相交。在CW复形中，每个胞的附着映射只经过有限多个低维胞。

紧空间的胞结构可以很大。环面有含$1$、$2$和$1$个胞的结构，还有更细的结构@fig:cw-skeleta，含$4$、$8$和$4$个胞。但根据第3部分，环面上的每种结构都是有限的。

::: proposition prop:cw-finite-hausdorff (有限复形是豪斯多夫的。) {lean="none: the statement uses a CW complex as a space of its own, which Mathlib does not have"}
有限的CW复形是一个紧致的豪斯多夫空间。
:::

::: proof
紧致性是@thm:cw-compact-finite的第3部分。我们对$n$用归纳法证明$X^n$是豪斯多夫空间。离散空间$X^0$是豪斯多夫空间。设$n \ge 1$，并设$X^{n-1}$是豪斯多夫空间。令$Y$是$X^{n-1}$与有限多个球$D^n_\alpha$的不交并，令$q \colon Y \to X^n$是商映射。空间$Y$是紧豪斯多夫空间，因为$X^{n-1}$是有限复形，由@thm:cw-compact-finite的第3部分知它紧致，由归纳假设知它是豪斯多夫空间。

首先，$q$是闭映射。设$C \subseteq Y$为闭集，令$C_0 = C \cap X^{n-1}$，并令$C_\alpha = C \cap D^n_\alpha$。每个集合$\varphi_\alpha(C_\alpha \cap S^{n-1})$都是紧集，所以在豪斯多夫空间$X^{n-1}$中是闭集（@thm:tcpt-compact-closed）。令$B$为$C_0$与这些有限多个集合的并集，它是$X^{n-1}$的闭子集。集合$q^{-1}(q(C))$与$X^{n-1}$的交集是$B$，与$D^n_\alpha$的交集是$C_\alpha \cup \varphi_\alpha^{-1}(B)$。这两个集合都是闭集，所以$q(C)$是闭集。特别地，$X^n$中每个点都是闭集，因为它是某一点的像。

现在设$u \neq w$是$X^n$中的点。它们的纤维$q^{-1}(u)$和$q^{-1}(w)$是$Y$中两个不相交的闭集。紧豪斯多夫空间是正规的（@thm:sax-compact-normal），因此存在不相交的开集$U \supseteq q^{-1}(u)$和$W \supseteq q^{-1}(w)$。集合$U' = X^n \setminus q(Y \setminus U)$和$W' = X^n \setminus q(Y \setminus W)$是开集，因为$q$是闭映射。它们分别包含$u$和$w$。如果某点$z$同时属于两者，它的纤维就在$U \cap W = \emptyset$中，这对像中的点是不可能的。因此$U'$和$W'$把$u$和$w$分开。
:::

每个CW复形都是豪斯多夫空间，甚至是正规空间。我们不需要这个结论，证明参见Hatcher [@hatcher2002, Proposition A.3]。本章中的所有曲面都是有限复形，所以对它们来说@prop:cw-finite-hausdorff就足够了。

## 同伦扩张性质

第1.6节证明了圆盘及其边界的同伦扩张性质（@thm:htpy-disc-hep），以及图与其包含所有顶点的子图的同伦扩张性质（@lem:htpy-graph-hep）。当时预告对所有CW对也成立。下面的证明逐维构造@lem:htpy-hep-retraction的收缩，每个胞上使用@thm:htpy-disc-hep中的公式。

::: theorem thm:cw-hep (CW对具有同伦扩张性质) {lean="none: the proof needs the homotopy extension property of a disc and its boundary sphere, which this library has not stated yet"}
设$A$是CW复形$X$的子复形。则$X \times \{ 0 \} \cup A \times I$是$X \times I$的收缩核，所以对$(X, A)$具有同伦扩张性质。
:::

::: proof
记$A^n = A \cap X^n$，并令$R_n = X^n \times \{ 0 \} \cup A^n \times I$。我们构造收缩$\rho_n \colon X^n \times I \to R_n$，使$\rho_n$在$X^{n-1} \times I$上与$\rho_{n-1}$一致。

当$n = 0$时，对$x \in A^0$中的点令$\rho_0(x, t) = (x, t)$，对$x \notin A^0$中的点令$\rho_0(x, t) = (x, 0)$。它是连续的，因为$X^0$是离散空间。

设$n \ge 1$，并给定$\rho_{n-1}$。在$X^{n-1} \times I$上令$\rho_n = \rho_{n-1}$。在$A$的一个$n$维胞腔$\alpha$的闭胞腔上，令$\rho_n$为恒等映射。对于不在$A$中的$n$维胞腔$\alpha$，令$r$为@thm:htpy-disc-hep给出的、从$D^n \times I$到$D^n \times \{ 0 \} \cup S^{n-1} \times I$上的收缩。在$D^n \times \{ 0 \} \cup S^{n-1} \times I$上按下列方式定义$\sigma_\alpha$：
$$ \sigma_\alpha(y, 0) = (\Phi_\alpha(y), 0) , \qquad \sigma_\alpha(y, s) = \rho_{n-1}(\varphi_\alpha(y), s) \quad (y \in S^{n-1}) . $$
两个公式在$S^{n-1} \times \{ 0 \}$上一致，因为$\rho_{n-1}$固定$X^{n-1} \times \{ 0 \}$。所以由两个闭集的粘贴引理（@thm:tmap-pasting），$\sigma_\alpha$是连续的。对$x \in \operatorname{int} D^n$令$\rho_n(\Phi_\alpha(x), t) = \sigma_\alpha(r(x, t))$。

$X^n \times I$中每个点恰好属于集合$X^{n-1} \times I$或$e_\alpha \times I$之一，所以$\rho_n$定义良好。对$x \in S^{n-1}$，有$r(x, t) = (x, t)$，所以$\sigma_\alpha r$在$S^{n-1} \times I$上与$\rho_{n-1} (\Phi_\alpha \times \mathrm{id})$一致。因此在$D^n \times I$上$\rho_n (\Phi_\alpha \times \mathrm{id}) = \sigma_\alpha r$，它是连续的。商映射$X^{n-1} \sqcup \bigsqcup_\alpha D^n_\alpha \to X^n$与$I$取积后仍是商映射（@lem:htpy-quotient-product）。所以$\rho_n$是连续的（@thm:spq-quotient-universal）。

$\rho_n$的取值在$R_n$中。在$A$的胞上这一点是清楚的。在不在$A$中的胞上，映射$\sigma_\alpha$的取值在$X^n \times \{ 0 \}$中，也在$\rho_{n-1}$的像中，而这个像是$R_{n-1} \subseteq R_n$。映射$\rho_n$固定$R_n$。点$(\Phi_\alpha(x), 0)$是被固定的，因为$r(x, 0) = (x, 0)$。$A^n \times I$中的点位于某个$A$的胞的闭胞中，这里$\rho_n$是恒等映射；或者位于$A^{n-1} \times I$中，而$\rho_{n-1}$固定它。

现在定义$\rho \colon X \times I \to X \times I$：在$X^n \times I$上令$\rho = \rho_n$。这一定义是良好的，因为这些映射一致。对每个$n$维胞$\alpha$，映射$\rho (\Phi_\alpha \times \mathrm{id}) = \rho_n (\Phi_\alpha \times \mathrm{id})$连续。因此由@lem:cw-topology的第3部分和@lem:htpy-quotient-product知$\rho$连续。它的像是$X \times \{ 0 \} \cup A \times I$，并且它固定这个集合。因为$A$是闭的，@lem:htpy-hep-retraction给出同伦扩张性质。
:::

证明从不复合无穷多个映射。$X \times I$中每个点属于某个$X^n \times I$，在那里$\rho$是有限构造$\rho_n$。对于图及其包含所有顶点的子图，$\rho_0$是恒等映射，$\rho_1$是@lem:htpy-graph-hep的收缩。@exr:cw-hep-deformation要求你把$\rho$变成形变收缩。

## 压缩可缩子复形

::: proposition prop:cw-quotient-contractible (压缩可缩子复形) {lean="none: the proof needs the homotopy extension property of a CW pair, which this library has not stated yet"}
设$A$是CW复形$X$的可缩子复形。则商映射$q \colon X \to X/A$是同伦等价。
:::

::: proof
由@thm:cw-hep，对$(X, A)$具有同伦扩张性质。于是@thm:htpy-collapse适用。
:::

商空间$X/A$仍是CW复形。它的胞是$X$中不在$A$中的胞，再加上一个$0$-胞，即$A$的像。附着映射来自$X$的附着映射，再复合$q$[@hatcher2002, Chapter 0]。对连通图和极大树，结果是@prop:htpy-graph-wedge个圆的一束。

第二个例子使用环面上的结构@fig:cw-skeleta。它的$1$-骨架有$4$个顶点和$8$条边。经过$4$个顶点的三条边构成一条路径，形成树$A$，由@lem:htpy-tree知它可缩。商空间$T^2/A$有$1$个顶点、$5$条边和$4$个正方形，并且与环面同伦等价。交错计数保持为$1 - 5 + 4 = 0$。压缩一棵有$k$条边的树会去掉$k$个顶点和$k$条边，所以这个计数从不变。

## 无限维球面

圆不可缩，因为它的基本群是$\mathbb{Z}$（@thm:fgrp-circle）。任何球面$S^n$都不可缩，这一点需要同调才能证明（$n \ge 2$）。所有球面的并$S^\infty$则不同。

::: proposition prop:cw-s-infinity (无限球是可缩的) {lean="none: Mathlib has no infinite sphere"}
空间$S^\infty$可缩。
:::

::: proof
回忆@sec:cw-complexes：$S^\infty$是由有限多个非零坐标组成的单位向量$x = (x_1, x_2, \ldots)$的集合。设$s(x) = (0, x_1, x_2, \ldots)$是移位，并设$e_1 = (1, 0, 0, \ldots)$。对$t \in I$令
$$ F(x, t) = \frac{(1 - t) x + t s(x)}{|(1 - t) x + t s(x)|} , \qquad G(x, t) = \frac{(1 - t) s(x) + t e_1}{|(1 - t) s(x) + t e_1|} . $$
分母永远不为$0$。设$x_k$是$x$的第一个非零项。$s(x)$的第$k$项是$x_{k-1} = 0$；当$k = 1$时它是$0$。所以$(1 - t) x + t s(x)$的第$k$项在$t < 1$时是$(1 - t) x_k$，它非零；当$t = 1$时向量是$s(x) \neq 0$。在第二个公式中，第一项是$t$，其余是$(1 - t) s(x)$，所以向量非零。

两个映射都连续。由@def:cw-complex的条件3，从球面$S^n$的不交并到$S^\infty$的映射是商映射，它与$I$的积也是商映射，由@lem:htpy-quotient-product知。在$S^n \times I$上，两个公式都是到$S^{n+1}$的连续映射，再复合$S^{n+1}$的包含，而由@lem:cw-topology的第1部分知包含连续。所以$F$是从恒等映射到$s$的同伦，$G$是从$s$到$e_1$处常值映射的同伦。把它们接起来，就把$S^\infty$收缩了。
:::

证明利用了有限球面没有的余地：移位把$S^n$移进更大的球面$S^{n+1}$，远离点$e_1$。空间$\mathbb{R}P^\infty$是$S^\infty$对$x \mapsto -x$的商空间，而@sec:cw-fundamental-group表明它的基本群是$\mathbb{Z}/2$。所以$\mathbb{R}P^\infty$不可缩。

::: check chk:cw-properties
1. 带顶点$\mathbb{Z}$和边$[k, k+1]$的实直线是CW复形。哪些开胞与紧集$[-\frac12, \frac52]$相交？
2. 设$X$是这个有两个顶点、两条边的圆，设$A$是其中一条闭边。$A$是否可缩？$X/A$是哪个空间？@prop:cw-quotient-contractible是同伦等价吗？
3. 在@prop:cw-s-infinity的证明中，计算$F(x, \frac12)$以用于$x = e_1$。
:::
