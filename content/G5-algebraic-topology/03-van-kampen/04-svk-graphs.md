---
title: 图与花束
---

第1章证明了：连通的有限图同伦等价于一个圆周楔（@prop:htpy-graph-wedge）。有了@prop:svk-wedge，我们现在知道这个楔的群。本节引入边数任意的图，并直接从极大树算出图的群，其自由基可以从图中读出。

## 图与树

::: definition def:svk-graph (图) {lean="none: this library has no graphs as spaces yet"}
**拓扑图**$X$由一个顶点集$X^0$、一个边集$E$以及每条边$e$的起点和终点组成，起点和终点都在$X^0$中，且可以相等。作为空间，$X$是$X^0$与每条边各一份$I_e$（即$I$）的不交并的商空间。在商空间中，$0 \in I_e$与$e$的起点粘合，$1 \in I_e$与其终点粘合。闭边$e$就是$I_e$的像。
:::

根据商拓扑的定义，一个集合$W \subseteq X$是开集，当且仅当它在每个$I_e$中的原像都是开集，而$W \cap X^0$在离散空间$X^0$中是开集，这没有额外条件。闭集的情况也相同。一个*子图*是由顶点和闭合边组成的并集，且包含其每条边的端点。根据上述判别法，每一个子图都是闭集。有限图是指第一章中的有限图。一个图是连通的，当且仅当它是路径连通的。原因在于，每个点都位于一条路径上到达某个顶点，而从一个顶点出发可到达的顶点所构成的集合是一个既是开集又是闭集的子图。

一棵树是满足如下条件的连通图：不存在经过不同边的正长度闭合路径，如第一章所述。有限树是收缩的（@lem:htpy-tree）。具有无穷多条边的树也是收缩的。@lem:htpy-tree的归纳法不再终止，而@exr:svk-tree-contractible给出了所有树的另一种证明@hatcher2002，第1.A节。

::: definition def:svk-maximal-tree (最大树) {lean="none: Mathlib has spanning trees only for simple graphs"}
一个图的**极大树**$X$是包含该图所有顶点的树状子图$X$。
:::

一棵树$T$在$X$中，且包含所有顶点，是$X$的所有子图中最大的树。$X$中的某条边在$T$之外，其两个端点都在$T$中，因此将它加入$T$会形成一条经过不同边的闭合路径。其逆命题是下一个引理，该引理也证明了最大树的存在。

::: lemma lem:svk-maximal-tree (最大树存在。) {lean="none: Mathlib has spanning trees only for simple graphs"}
每一个连通图$X$都有一个最大树。
:::

::: proof
将$X$中是树的子图按包含关系排序。单个顶点就是其中之一。一卷树的并仍是树。它是连通的，因为其任意两点都位于链中的某一棵树中。它不含圈，因为经过不同边的闭合路径只使用有限条边，而这些边都落在链中的某一棵树里。由佐恩引理(@thm:cho-zorn)，存在按包含关系极大的树$T$。假设$X$的某个顶点不在$T$中。由于$X$连通，存在一条边$e$，其一端在$T$中，另一端$v$在$T$外。否则，包含$T$的顶点及其间边的子图，与包含其余顶点及其间边的子图，将是两个不相交的非空闭子图，并集为$X$。于是$T \cup e$是比$T$更大的树，这是不可能的。
:::

对于有限图，第一章通过每次添加一条边来构造极大树，无需佐恩引理。有$V$个顶点的有限树有$V - 1$条边。@fig:svk-maximal-tree展示了一个有$5$个顶点的图中的极大树。

::: figure fig:svk-maximal-tree {fig=g5-svk-maximal-tree width=0.75}
一个具有$5$个顶点和$7$条边的图。四条粗线边构成一个最大树$T$。三条细线边$e_1$、$e_2$和$e_3$位于$T$之外。每条边给出一个环$\gamma_{e_i}$，该环在$T$中从$x_0$出发，沿$e_i$到达$e_i$的起点，再沿$T$返回。该图的群由这三个环自由生成。
:::

## 图的群

设$X$为连通图，$T$为极大树，$x_0$为一个顶点。对每条不在$T$中的边$e$，令$\gamma_e$为$x_0$处的如下回路。它在$T$中走到$e$的起点，然后沿$e$，再在$T$中从$e$的终点返回$x_0$。$T$中的路径在固定端点同伦意义下唯一。事实上，$T$可缩（@exr:svk-tree-contractible），故其群平凡（@thm:fgrp-homotopy-invariance）。对于$T$中端点相同的两条路径$p$和$p'$，回路$p \cdot \bar{p}'$零伦，故$p \simeq p'$。因此类$[\gamma_e]$只依赖于$e$。

::: theorem thm:svk-graph-free (图的群是自由群。) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
设$X$是一个连通图，其最大树为$T$。则$\pi_1(X, x_0)$是基为$[\gamma_e]$的自由群，其中$e$是$X$中不在$T$内的边。
:::

::: proof
我们利用$T$可缩，@exr:svk-tree-contractible对无限树证明了这一点。若每条边都在$T$中，则$X = T$可缩，其群是无生成元的自由群。否则，设$Y$为包含所有顶点的子图。令$N(Y)$为$Y$与其余边中距端点小于$\frac13$的点的并，距离在$I_e$中度量。它在每个$I_e$中的原像都是开集，因此$N(Y)$是开集。将这些边的短端部分缩到端点上，是$N(Y)$到$Y$的形变收缩。它来自不相交并的一个同伦，该同伦与粘合相容。$N(Y)$的原像是开集且饱和的，因此商映射限制为到$N(Y)$上的商映射，如@ex:htpy-punctured-torus，于是@cor:htpy-quotient-homotopy适用。

对每条不在$T$中的边$e$，令$A_e = N(T \cup e) = N(T) \cup e$。这些集合是开集并覆盖$X$，每个都包含$x_0$，且当$e \neq f$时，每个二重与三重交集都是$N(T)$。集合$N(T)$可收缩到$T$，因此路径连通且单连通。集合$A_e$可收缩到$T \cup e$。对单条边$e$证明的@lem:htpy-graph-hep表明（$(T \cup e, T)$）具有同伦扩张性质。由@thm:htpy-collapse，商映射$T \cup e \to (T \cup e)/T$是同伦等价。商空间是将边$e$的两端粘合，即一个圆（@prop:spq-circle），它把$\gamma_e$映到绕一圈的回路。因此$\pi_1(A_e) \cong \mathbb{Z}$由$[\gamma_e]$生成（@thm:fgrp-circle，@thm:fgrp-homotopy-invariance）。由@thm:svk-van-kampen，且$N$平凡，$\pi_1(X)$是这些$\mathbb{Z}$的自由积，即$[\gamma_e]$上以（@ex:svk-free-group）为基的自由群。
:::

这就是 A3 在讲义中承诺的证明：图的basic group是自由群。

::: corollary cor:svk-graph-rank (图的秩) {lean="none: the proof needs the group of a graph, which this library has not stated yet"}
一个有$V$个顶点、$E$条边的连通有限图，其群为$F_{E - V + 1}$。两个连通有限图具有相同同伦型，当且仅当它们的$E - V$相同。
:::

::: proof
极大树有$V - 1$条边，所以有$E - V + 1$条边不在其中，于是@thm:svk-graph-free适用。如果两个图的$E - V$相同，则二者都同伦于$E - V + 1$个圆的楔和（@prop:htpy-graph-wedge）。如果它们同伦型相同，则其群同构（@thm:fgrp-homotopy-invariance），而自由群的秩由该群决定（@prop:pres-rank）。
:::

@fig:svk-maximal-tree的图有$7 - 5 + 1 = 3$个自由生成元。有$4$个顶点的完全图有$E = 6$和$V = 4$，因此其群为$F_3$。theta 图有$E = 3$和$V = 2$，其群为$F_2$，与@ex:svk-figure-eight一致。

::: definition def:svk-bouquet (圆周束) {lean="none: Mathlib has no bouquet of circles"}
以集合$J$为指标的**圆周束（bouquet of circles）**是楔和$\bigvee_{j \in J} S^1$。作为图，它有每个$j \in J$各一个顶点和一条边，边的两端都在这个顶点上。
:::

这个束的群是$F(J)$，由@thm:svk-graph-free取单顶点树得到，或由@prop:svk-wedge得到。@prop:htpy-graph-wedge的证明也适用于无限连通图$X$：对所有边同时使用@lem:htpy-graph-hep，并用@exr:svk-tree-contractible，则$X$同伦于在$T$之外的边上的束$X / T$。

## 自由群的凯莱图

$F_2$关于生成元$a$和$b$的凯莱图$\Gamma$（@def:cos-cayley-graph）是按@def:svk-graph意义下的图。其顶点是$F_2$的元素。对每个$w$，有一条标为$a$的边从$w$到$w a$，以及一条标为$b$的边从$w$到$w b$。A3 证明了$\Gamma$是一棵树：从$1$出发且不折返的行走读出约化词，而不同的约化词表示不同的元素。@fig:svk-cayley-tree画出了距$1$不超过$4$的顶点。长为$n \ge 1$的约化词有$4 \cdot 3^{n - 1}$个，因为第一个字母有$4$种选择，之后每个字母有$3$种。所以半径$4$的球有$1 + 4 + 12 + 36 + 108 = 161$个顶点。

::: figure fig:svk-cayley-tree {fig=g5-svk-cayley-tree width=0.75}
$F_2$到深度$4$的凯莱图。顶点$1$在中心。水平边带字母$a$，竖直边带字母$b$，每步边缩小一半，使树不相交。每个$\Gamma$的顶点有四个邻居。
:::

把$\Gamma$的每个顶点映到$S^1 \vee S^1$的点$x_0$，每条标为$a$的边绕回路$a$一周，每条标为$b$的边绕回路$b$一周。由上面的开集判别法，这个映射$p \colon \Gamma \to S^1 \vee S^1$连续。在$S^1 \vee S^1$中，沿各回路按某个词的次序行走的路径，提升为$\Gamma$中从$1$出发、读同一个词的行走。该提升是回路，当且仅当该词约化为$1$，即该路径零伦。第四章将说清楚这一点：$p$是八字形的万有覆盖，其覆盖图给出了尼尔森-施赖尔定理（@thm:pres-nielsen-schreier）的一个证明。

::: check chk:svk-graphs
1. 求三棱柱棱的图的$E - V + 1$，它有$6$个顶点和$9$条边。
2. 在@fig:svk-maximal-tree中，将树换成另一棵极大树。自由生成元的个数会改变吗？
3. 在$F_2$的凯莱图中，有多少个顶点恰好距$1$为$3$？由行走$a$、$b$、$b^{-1}$、$a$到达的顶点分别由哪个约化词表示？
:::
