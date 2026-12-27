---
title: Stallings定理
---

第五章用卡利图的窄割构造了一棵树。现在有了结构定理，我们可以从这棵树读出群的结构。

设群$G$在群$C$上*分裂*，有两种情形。或者$G = A *_C B$，其中$C \neq A$且$C \neq B$；或者$G$是HNN扩张$A *_\varphi$，其中$\varphi \colon C \to D$。这些条件是必要的，因为$G = G *_C C$对每个子群$C$都成立。

::: theorem thm:bsth-stallings (兰兰关于群的端点的定理) {lean="none: Mathlib has the ends of a graph and no theorem of this kind; the statement is new"}
有限生成群有多个端点，当且仅当它在一个有限群上分裂。
:::

::: proof
*从端点到分裂。* 由@thm:gend-structure-tree，$G$无反转地作用在一棵树$T$上，它有一个边轨道、有限边稳定子，且没有顶点被$G$固定。所以商图只有一条边$e$，并且是连通的。如果它是一个环，那么$G$是点群的HNN扩张，由一个同构给出（@thm:bsth-structure）。否则$G = A *_C B$，其中$A$和$B$是$T$中某条边两端的稳定子，$C$是该边的有限稳定子。如果$C = A$，那么$G = B$固定一个顶点，这是不对的。同理$C \neq B$。

*从分裂到端点。* 设$G$在有限群$C$上分裂，并设$T$为该分裂的树。设$o$为从顶点$A$出发且属于平凡陪集的边。去掉$o$后，树分成两部分：$T_-$包含顶点$A$，以及$T_+$。设$M$为所有满足$gA$是$T_+$的顶点的$g \in G$所构成的集合。我们证明$M$是关于有限生成集$S$的 Cayley 图的一个割。

设$g \in M$和$gs \notin M$，或反过来，其中$s \in S$。那么$o$在路径$[gA, gsA] = g[A, sA]$上，所以$g^{-1}o$在$[A, sA]$上。这样的边只有有限条，对每条边，可能的$g$构成一个有限稳定子的陪集。所以$\partial M$有限。

对于融合积，取$a \in A \setminus C$和$b \in B \setminus C$。从顶点$A$到$(ba)^nA$的路径（$n \geq 1$）以$o$开头，到$(ab)^nA$的路径以$aC \neq o$开头。所以所有$(ba)^n$都在$M$中，所有$(ab)^n$都在$M^*$中。对于HNN扩张，从$A$到$t^nA$的路径在$n \geq 1$时以$o$开头，在$n \leq -1$时则以另一条边开头。由正规形式，这些元素都不同。所以$M$和$M^*$是无限的。由@prop:gend-cuts-ends，$G$有多个端点。
:::

这就是**关于端点的Stallings定理**。包括两个端点：$\mathbb{Z}$是平凡群的HNN扩张，以及$D_\infty = \mathbb{Z}/2 * \mathbb{Z}/2$。有无限多个端点时，点群可以再次分裂。

::: remark rem:bsth-accessible (可及群)
只要某个点群有多个端点，就重复在有限群上分裂。如果这个过程停止，就得到一个有限群图，边群有限，点群至多有一个端点。恰好是@def:gend-accessible中的可及群具有这种形式[@thomassenwoess1993]。由@thm:gend-dunwoody，所有有限表现群都可及，但并非所有有限生成群都可及。
:::

## 具有有限指数自由子群的群

::: lemma lem:bsth-pieces (这些片段是有限生成的) {lean="none: no Mathlib theorem of this kind"}
设$G$有限生成，设$G = A *_C B$或$G = A *_\varphi$，其中$C$是有限群。那么$A$有限生成，$B$也有限生成。
:::

::: proof
把$G$的有限个生成元写成$A$和$B$中元素的乘积，或$A$和$t^{\pm 1}$中元素的乘积。设$A_0 \leq A$由$A$中的因子和$C$生成，在第二种情形还由$\varphi(C)$生成。同样定义$B_0$。设$a \in A$，把$a$写成$A_0$和$B_0$中因子的乘积，或写成@eq:bsth-word中那样的词，其中满足$g_k \in A_0$。我们取这种乘积中因子最少的，或稳定字母最少的。它是约化的，因为$C \leq A_0 \cap B_0$且$C, \varphi(C) \leq A_0$。由@cor:bsth-amalgam-reduced或@thm:bsth-britton，它只含一个$A_0$中的元素。所以$A = A_0$，同理$B = B_0$。
:::

::: theorem thm:bsth-virtually-free-torsion (无挠的虚自由群) {lean="none: no Mathlib theorem of this kind; the statement is new"}
一个有限生成的无挠群，若包含一个有限指数的自由子群，则该群是自由群。
:::

::: proof
有限指数的自由子群包含一个有限指数的正规子群（@lem:wmet-finitely-many），这个正规子群是有限秩自由群（@thm:wmet-finite-index）。对有限生成的几乎自由群$G$，令$r(G)$为有限指数自由正规子群的最小秩。我们对$r(G)$归纳。设$F$是秩为$r = r(G)$的这样的子群。

*$r = 0$。* $G$有限且无挠，所以$G = 1$。

*$r = 1$.* 由@thm:gend-two可知，$G$有一个有限正规子群$N$，使得$G/N$是$\mathbb{Z}$或$\mathbb{Z}/2 * \mathbb{Z}/2$。$G$是无挠的，因此$N = 1$且$G \cong \mathbb{Z}$。

*$r \geq 2$。* $F$有无限多个端点，$G$也是（@thm:gend-invariant）。由@thm:bsth-stallings，$G$在一个有限群上分裂，而这个群是平凡的。所以$G = G_1 * G_2$，其中$G_1, G_2 \neq 1$；或$G = G_1 * \mathbb{Z}$。第二种情形下$G_1 \neq 1$，因为$r(\mathbb{Z}) = 1$，我们取$G_2 = \mathbb{Z}$。由@lem:bsth-pieces，两个群都是有限生成的，并且都是无限的，因为它们无挠。群$F \cap G_i$是$G_i$的有限指数正规子群，所以它自由且不平凡。由@thm:bsth-kurosh，$F$是自由积，其中$F \cap G_1$和$F \cap G_2$是其中两个因子。各因子的秩相加为$r$，所以$r(G_i) \leq \operatorname{rank}(F \cap G_i) < r$。由归纳，$G_1$和$G_2$自由，$G$也自由。
:::

Swan在没有群有限生成这一条件的情况下证明了同样的结论[@swan1969]。允许有挠时，我们得到有限群的图。

::: proposition prop:bsth-virtually-free (有限群的有限图) {lean="none: Mathlib has no graphs of groups"}
设$(\mathcal{G}, Y)$是有限图，其顶点群都有限。则$\pi_1(\mathcal{G})$是虚自由群。
:::

::: proof
设$X$是有限集，其大小是各$|G_v|$的公倍数。我们让每个$G_v$自由作用于$X$，即$X$是若干个$G_v$的不交并。对于一条边$e$，群$G_e$以两种方式作用于$X$：通过$\alpha_e$和通过$\omega_e$。这两种作用都是自由的，且轨道数相同。因此存在$X$上的一个置换$\theta_e$，使$\theta_e \, \omega_e(c) \, \theta_e^{-1} = \alpha_e(c)$对所有$c \in G_e$成立。我们希望$\theta_e = 1$对$Y_0$的所有边都成立。为此，我们从一个顶点出发遍历$Y_0$，并在每个新顶点处把作用换成共轭作用。

现在，$t_e \mapsto \theta_e$与各$G_v$的作用给出一个同态，从$\pi_1(\mathcal{G}, Y_0)$到$X$的置换所成的有限群。它在每个$G_v$上是单射。所以它的核与$G_v$的所有共轭的交只有$1$。由@cor:bsth-subgroups知，核是自由的，且指数有限。
:::

反之，每个有限生成的虚自由群都是有限图的有限群的基群。我们不证明 Karrass、Pietrowski 和 Solitar [@karrass1973] 的这一定理。

::: check chk:bsth-stallings
1. $SL(2, \mathbb{Z})$在哪一个有限群上分裂？它有多少个端点？
2. 证明：$\mathbb{Z}^2$不在任何有限群上分裂。它在哪个群上分裂？
3. 兰兰证明@thm:bsth-virtually-free-torsion时，哪一步对$SL(2, \mathbb{Z})$失效了？
:::
