---
title: 泛自由性(生成自由性)与开映射
---

## 基的几乎处处都是好的

一个族在特殊点上可能表现不好。下一个定理说，如果基是整的，那么这些不好的点位于一个真闭子集中。

::: theorem thm:flm-generic-freeness (泛自由性(generic freeness)) {lean="none: Mathlib has no generic freeness"}
设$A$为诺特整环，$B$是$A$上的有限型代数，$M$是$B$上的有限生成模。则存在非零元$a \in A$，使得$M_a$是$A_a$上的自由模。
:::

这个性质称为**泛自由性**。基可以是无限的，也可以是空的：当$M_a = 0$时，该模是秩为$0$的自由模。对于$A = k[t]$和$M = B = k[t, y]/(ty)$，取$a = t$。则$M_t = k[t, 1/t]$是秩为$1$的自由模。

::: proof
若$M_a$在$A_a$上是自由的，则对每个非零的$b$，$M_{ab}$在$A_{ab}$上都是自由的。我们可以利用这一点，有限次地转移到更小的开集。

*归约到整环情形。* 环$B$是诺特环。由@prop:pdec-ass-finite，$M$有一条有限的子模链，其商模为$B/\mathfrak{q}_i$，其中$\mathfrak{q}_i$取遍素理想。设$a$为对模$B/\mathfrak{q}_i$起作用的那些元素的乘积。自由模对自由模的扩张会分裂，而直和仍是自由的。所以$M_a$是自由模。于是我们可以假设$M = B$，且$B$是整环。

*归纳法。* 若$A \to B$不是单射，则存在非零的$a$，它在$B$中为零$0$，并且$B_a = 0$。设$A \subseteq B$，设$K$为$A$的分式域，并设$e$为$B$的分式域在$K$上的超越度。我们对$e$使用归纳法，并假设定理对所有满足以下条件的诺特整环$A'$和在其上有限型的整环$B' \supseteq A'$（其基为$A'$，且次数更小）都成立。

由@lem:mph-generic-structure可知，我们可以将$A$替换为某个$A_a$，并将$B$替换为$B_a$，使得$B$是多项式环$P = A[t_1, \dots, t_n] \subseteq B$上的有限代数。则$n = e$。选取元素$b_1, \dots, b_r \in B$，使其构成$B$的分式域相对于$P$分式域的基。这是可能的，因为$B$中的每一个元素都可以表示为$P \setminus 0$中某元素的商。该映射
$$ P^r \to B, \qquad (p_i) \mapsto \sum p_ib_i $$
是单射的。设$Q$为其余核。它是有限生成的$P$-模，且其每个元素都被$P$中的一个非零元素所消去。因此，$Q$的一个链的商$P/\mathfrak{p}_j$具有$\mathfrak{p}_j \neq 0$。

考虑一个$\mathfrak{p}_j$。若$\mathfrak{p}_j \cap A \neq 0$，则对某个非零的$a \in A$有$(P/\mathfrak{p}_j)_a = 0$。若$\mathfrak{p}_j \cap A = 0$，则$t_1, \dots, t_e$在$P/\mathfrak{p}_j$中的像满足一个关于$K$的非零多项式。因此$P/\mathfrak{p}_j$在$K$上的超越度小于$e$，归纳假设适用。当$e = 0$时，有$P = A$，且只出现第一种情形。所以存在非零的$a$，使得所有$(P/\mathfrak{p}_j)_a$在$A_a$上都是自由的，从而$Q_a$是自由的。序列$0 \to P_a^r \to B_a \to Q_a \to 0$分裂，且$P_a^r$在$A_a$上是自由的。因此$B_a$是自由的。
:::

::: corollary cor:flm-generic-flat (一般平坦性) {lean="none: the proof needs generic freeness, which Mathlib does not have"}
设$S$是整的诺特概形，$X \to S$是有限型态射。则存在非空开集$V \subseteq S$，使得$X_V \to V$是平坦的。
:::

::: proof
我们可以取$S = \operatorname{Spec} A$。用有限多个仿射开集$\operatorname{Spec} B_i$覆盖$X$，并令$a$为满足以下条件的元素$a_i \neq 0$的乘积：使$(B_i)_{a_i}$在$A_{a_i}$上自由。那么$V = D(a)$可行。
:::

基需要是约化的。对于$S = \operatorname{Spec} k[\varepsilon]$，当$\varepsilon^2 = 0$且$X = \operatorname{Spec} k$时，唯一的非空开集是$S$，并且$k$在$k[\varepsilon]$上不是平坦的：把包含映射$(\varepsilon) \to k[\varepsilon]$与$k$作张量积，得到零映射$k \to k$。

## 平坦态射是开的

::: theorem thm:flm-open (平坦态射是开的)
设$S$是局部诺特概形，$f : X \to S$是局部有限型的平坦态射。则对每个开集$U \subseteq X$，$f(U)$是$S$中的开集。
:::

::: proof
集合$U$是若干仿射开集的并，这些仿射开集被映入$S$的仿射开集，且$f(U)$是这些像的并。$f$在开集上的限制是平坦的。因此我们可以假设$X = U = \operatorname{Spec} B$且$S = \operatorname{Spec} A$，其中$A$是诺特的，$B$在$A$上有限型。

由Chevalley定理（@thm:mph-chevalley），$f(X)$是构造集。所以它的补集$Z = S \setminus f(X)$也是构造集。我们断言$Z$在特化下稳定。设$\mathfrak{p}_0 \in Z$且$\mathfrak{p}_1 \supseteq \mathfrak{p}_0$。如果$\mathfrak{p}_1$是$B$的素理想$\mathfrak{q}_1$的像，那么由向下性质（@thm:flt-going-down），某个$\mathfrak{q}_0 \subseteq \mathfrak{q}_1$将位于$\mathfrak{p}_0$之上。这与$\mathfrak{p}_0 \in Z$矛盾。所以$\mathfrak{p}_1 \in Z$。诺特概形上在特化下稳定的构造集是闭集（@exr:mph-specialization）。因此$f(X)$是开的。
:::

::: lean thm:flm-open
:::

Noether假设用了两次：一次在Chevalley定理中，一次在最后一步。对任意基，只要$f$是平坦且局部有限表示的即可 [@grothendieck1965，定理2.4.6]。我们不证明这一点。

::: example ex:flm-open (开放与不开放)
1. 设$k = \mathbb{R}$，再设$f$为$(x, y) \mapsto xy$。这里你也能在实点上看到这一定理。以原点为中心、半径为$r$的开圆盘，其像是开集$\{ t : \lvert t \rvert < r^2/2 \}$（@fig:flm-open）。
2. 爆破的图卡$(x, u) \mapsto (x, xu)$不是平坦的。$\mathbb{A}^2_k$的像是原点以及不在直线$x = 0$上的点。它包含原点，但不包含原点的任何开邻域。
3. 映射$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$是平坦的，其像$\{(0)\}$不是开集。它不是有限型的。
:::

实图可能误导人。$x \mapsto x^2$是直线在$\mathbb{R}$上的态射，它平坦且是开的，但实点的像是半直线$t \ge 0$。满足$t < 0$的点是剩余域为$\mathbb{C}$的点的像。

::: figure fig:flm-open {fig=g13-flm-open width=0.95}
左：映射 $(x, y) \mapsto xy$将一个开圆盘映射为一个开区间。右：映射 $(x, u) \mapsto (x, xu)$将开方形 $\lvert x \rvert, \lvert u \rvert < 1$映射为两个开三角形及其公共顶点。该像不是开集。
:::

::: check chk:flm-generic
1. 按@thm:flm-generic-freeness，求$\mathbb{Z}$-模$\mathbb{Z}[x]/(6x^2 - 6x)$的一个$a \neq 0$。它的秩是多少？
2. 设$M = \mathbb{Q}$，基环为$A = \mathbb{Z}$。是否存在$a \neq 0$，使得$M_a$是自由的？该定理缺少哪个假设？
3. 证明：若一个平坦态射局部有限型且是闭的，并且$S$连通、局部诺特，且$X \neq \varnothing$，则该态射是满射。
4. $\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) \to \operatorname{Spec}\mathbb{Z}$是否是开集？
:::
