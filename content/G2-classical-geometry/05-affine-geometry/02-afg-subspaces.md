---
title: 仿射子空间
---

一条直线是一个点加上一个方向。在本节中，$\mathcal{A}$是$V$上的仿射空间，而$V$的子空间是指A1意义下的子空间。

::: definition def:afg-affine-subspace (仿射子空间)
$\mathcal{A}$的一个**仿射子空间**是一个集合
$$ S = P + W = \{ P + w : w \in W \} , $$
其中$P$是一个点，$W$是$V$的一个子空间。空间$W$是$S$的方向，且$\dim S = \dim W$。维度为$0$、$1$或$2$的仿射子空间是一个点、一条直线或一个平面。若$\dim \mathcal{A} = n$，维度为$n - 1$的仿射子空间是一个[超平面]{.idx}。
:::

::: lean def:afg-affine-subspace
:::

方向$W$是差值$Q - R$与$Q, R \in S$的集合。方程$Mx = b$的解构成$F^n$的一个仿射子空间，若有解的话，其方向为$\{ x : Mx = 0 \}$。

::: proposition prop:afg-subspace-combinations (子空间与组合)
一个非空点集$S$是仿射子空间，当且仅当它包含其任意有限点列的每一个仿射组合。
:::

::: proof
设$S = P + W$和$X_i = P + w_i$。若$\sum_i \lambda_i = 1$，则$\sum_i \lambda_i X_i = P + \sum_i \lambda_i w_i$位于$S$。反之，设$S$为其点的仿射组合，固定$P \in S$，并设$W = \{ Q - P : Q \in S \}$。对于$Q, R \in S$和$t \in F$，
$$ (Q - P) + (R - P) = (Q + R - P) - P , \qquad t (Q - P) = \bigl( t Q + (1 - t) P \bigr) - P . $$
点$Q + R - P$和$tQ + (1 - t)P$是点$S$的仿射组合，因此这两个向量位于$W$中。于是$W$是一个子空间，且$S = P + W$。
:::

::: lean prop:afg-subspace-combinations
:::

一个仿射子空间的交集要么是空集，要么是一个仿射子空间。

## 平行子空间

::: definition def:afg-parallel (平行子空间)
**平行仿射子空间**是两个仿射子空间，其方向$W$和$U$满足$W \subseteq U$或$U \subseteq W$。
:::

::: lean def:afg-parallel
:::

两条直线平行当且仅当它们具有相同的方向，如$\ell$和$m$在@fig:afg-parallel中所示。方向为$W \subseteq U$的平行子空间要么不相交，要么嵌套：若$X$同时属于两者，则$X + W \subseteq X + U$。对每个点$Q$，恰好存在一个方向为$W$的仿射子空间$Q + W$经过该点。因此，对每个域$F$，$F^2$在@def:hax-affine-plane的意义下是一个仿射平面。

::: figure fig:afg-parallel {fig=g2-afg-parallel width=0.6}
两个平行平面。两个平面内的直线$\ell$和$m$互相平行，直线$\ell$和$n$是异面直线。
:::

## 仿射包络与仿射独立

::: definition def:afg-span (仿射包络)
**仿射包络** $\operatorname{aff} X$ 是一个非空点集 $X$ 所有包含 $X$ 的仿射子空间的交集。
:::

::: lean def:afg-span
:::

由@prop:afg-subspace-combinations可知，$\operatorname{aff} X$是$X$中有限点列的仿射组合构成的集合。若$X = \{ P_0, \dots, P_k \}$，则$\operatorname{aff} X = P_0 + \operatorname{span}(P_1 - P_0, \dots, P_k - P_0)$成立，且其包含A1的张成。

::: definition def:afg-affine-independent (仿射独立与仿射基)
若向量$P_1 - P_0, \dots, P_k - P_0$是线性无关的，则称点$P_0, \dots, P_k$是**仿射独立**的。$\mathcal{A}$的一个**仿射基**是一组仿射独立的点，其仿射包络为$\mathcal{A}$。
:::

::: lean def:afg-affine-independent
:::

若$\sum_i \lambda_i = 0$，则$\sum_i \lambda_i P_i = \sum_{i \ge 1} \lambda_i (P_i - P_0)$。因此，点组恰好是仿射独立当且仅当$\sum_i \lambda_i P_i = 0$与$\sum_i \lambda_i = 0$迫使所有$\lambda_i = 0$，且$P_0$的选择无关。一个维数为$n$的空间的仿射基包含$n + 1$个点，如@thm:afg-barycentric-unique所示。

## 两个子空间的和

两个仿射子空间的$S \vee T$是$\operatorname{aff}(S \cup T)$。我们用A1中两个子空间的和$W + U$，其中$\dim(W + U) = \dim W + \dim U - \dim(W \cap U)$。

::: theorem thm:afg-join-dimension (连接的维数)
设$S = P + W$和$T = Q + U$为仿射子空间。则
$$ \dim (S \vee T) = \begin{cases} \dim(W + U) & \text{if } S \cap T \ne \emptyset , \\ \dim(W + U) + 1 & \text{if } S \cap T = \emptyset . \end{cases} $$
:::

::: proof
首先，$S$和$T$恰好在$Q - P \in W + U$处相交。如果$X$同时位于两者之中，则$Q - P = (X - P) - (X - Q)$在$W + U$中。如果$Q - P = w - u$与$w \in W$且$u \in U$，则$P + w = Q + u$同时位于两者之中。

设 $D = W + U + F (Q - P)$。我们证明 $S \vee T = P + D$。集合 $P + D$ 是一个仿射子空间。它包含 $S = P + W$，且它包含 $T$，因为 $Q + u = P + (Q - P) + u$。反之，任何一个包含 $S$ 和 $T$ 的仿射子空间的形式为 $P + D'$。它的方向 $D'$ 包含 $W$，即向量 $Q - P$，以及对每个 $u \in U$ 都包含 $(Q + u) - P$，因此它包含 $U$，且 $D'$ 包含 $D$。

所以$\dim(S \vee T) = \dim D$，当$Q - P \in W + U$时为$\dim (W + U)$，否则为$\dim(W + U) + 1$。
:::

::: lean thm:afg-join-dimension
:::

::: corollary cor:afg-lines-planes (直线与平面) {lean="none: this library has not stated it yet"}
1. 平面上的两条直线要么相等，要么平行，要么相交于一点。
2. 在维数为$3$的仿射空间中，两个平面要么相等，要么平行，要么相交于一条直线。
3. 在维数为$3$的仿射空间中，两条既不相交也不平行的直线张成整个空间。
:::

::: proof
(1) 设直线$\ell$和$m$的方向分别为$W$和$U$且不相交。则$\dim(W + U) + 1 \le 2$，所以$W + U$的维数是$1$，且$W = U$。(2) 对不相交的平面作同样的计数，得到$W = U$。若它们相交且不同，则$\dim(W \cap U) = 2 + 2 - 3 = 1$。(3) 这里$\dim(W + U) = 2$，所以连接空间的维数为$3$。
:::

第(3)部分中的直线是[歪斜直线]{.idx}，如$\ell$和$n$在@fig:afg-parallel中所示。

::: check chk:afg-subspaces
1. 求$x + y + z = 1$在$\mathbb{R}^3$中的解集的方向和维数。
2. $\mathbb{R}^3$中的点$(1, 0, 0)$、$(0, 1, 0)$、$(0, 0, 1)$和$(1, 1, -1)$是否仿射独立？
3. 在$\mathbb{R}^3$中，直线$\ell$经过$(0, 0, 0)$、方向为$(1, 0, 0)$，直线$m$经过$(0, 1, 1)$、方向为$(0, 1, 0)$。它们相交吗？$\ell \vee m$的维数是多少？
:::
