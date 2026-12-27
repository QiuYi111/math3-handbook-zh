---
title: 结构树
---

我们现在从嵌套的割线构造一棵树。每条割线都变成一条边。困难的地方是找出顶点。

设$\mathcal{E}$是图$X$的一组非空割，且具有以下三个性质。

1. 如果$C \in \mathcal{E}$，那么$C^* \in \mathcal{E}$。
2. $\mathcal{E}$中任意两个割都是嵌套的。
3. 对$C, D \in \mathcal{E}$，满足$C \subseteq E \subseteq D$的$E \in \mathcal{E}$只有有限多个。

由$X$的窄割构成的集合总具有第三个性质。取一条从$C$的一个顶点到$D^*$的一个顶点的路径。如果$C \subseteq E \subseteq D$，那么这条路径包含一条属于$\partial E$的边。由@lem:gend-finitely-many可知，这样的$E$只有有限多个。

我们把$C$看作指向$C$那一侧的箭头，把$C^*$看作同一条边上方向相反的箭头。两个箭头$C$和$D$什么时候指向同一个顶点？这时它们互相指向对方，因此$C^* \subseteq D$，并且它们之间没有边（@fig:gend-tree）。

::: figure fig:gend-tree {fig=g17-gend-tree width=0.95}
从割到一棵树。左图：三个嵌套的割$C, D, E$，它们的箭头指向同一个区域。集合$C^*$、$D^*$和$E^*$两两不相交，并且没有别的割能把其中两个集合分开。右图：这三个割是三条边，共用一个顶点。
:::

::: definition def:gend-structure-tree (结构树)
对$C, D \in \mathcal{E}$，当$C = D$或当$C^* \subsetneq D$且不存在满足$C^* \subsetneq E \subsetneq D$的$E \in \mathcal{E}$时，规定$C \approx D$。由下面的命题，这是一个等价关系。设$[C]$是$C$的等价类。**结构树**$T(\mathcal{E})$以这些类为顶点。它给每一对$\{ C, C^* \}$连一条边，这条边连接$[C^*]$和$[C]$。
:::

::: proposition prop:gend-structure-tree (结构树是一棵树)
关系$\approx$是$\mathcal{E}$上的等价关系，并且$T(\mathcal{E})$是一棵树。
:::

::: proof
*对称性。* 如果$C^* \subsetneq D$，那么$D^* \subsetneq C$，而$C^* \subsetneq E \subsetneq D$与$D^* \subsetneq E^* \subsetneq C$相同。所以由$C \approx D$推出$D \approx C$。

*传递性。* 设$C \approx D \approx E$是三条不同的割线。于是$C^* \subsetneq D$和$E^* \subsetneq D$。我们先证明$C^* \subsetneq E$。$C$和$E$的角形区域中有一个是空的。

- 如果$C \cap E = \emptyset$，那么$C \subseteq E^* \subseteq D$。结合$C^* \subseteq D$便得$D = V$，这不可能。
- 如果$C^* \cap E = \emptyset$，那么$C^* \subseteq E^* \subsetneq D$。$C^*$与$D$之间没有别的割，因此$E^* = C^*$和$E = C$，这不可能。情形$C \cap E^* = \emptyset$也同样。
- 所以$C^* \cap E^* = \emptyset$，也就是说$C^* \subseteq E$。如果$C^* = E$，那么$C = E^* \subseteq D$，于是又有$D = V$。

现在假设$F \in \mathcal{E}$满足$C^* \subsetneq F \subsetneq E$。$F$和$D$的角形区域中有一个是空的。

- 如果$F \subseteq D$，那么由$C^* \subsetneq F \subseteq D$得$F = D$。于是$D \subseteq E$，又$E^* \subseteq D \subseteq E$，这不可能。如果$D \subseteq F$，则同样又得$E^* \subseteq D \subseteq F \subseteq E$。
- 集合$F$和$D$都包含$C^* \neq \emptyset$，所以它们不相交。
- 如果$F^* \subseteq D$，那么$E^* \subsetneq F^* \subseteq D$。$E^*$与$D$之间没有别的割，因此$F^* = D$。但是$C^*$既在$F$中又在$D$中，矛盾。

所以$C \approx E$。

*无自环。* 如果$C^* \approx C$，那么$C^* = C$或$C \subsetneq C$。这两种情形都不成立。所以每条边的两个端点不同。

*连通性。* 每个顶点都是一条边的端点，所以任意两条边都能连起来。由于这些割是嵌套的，我们可以为两条边选好名称$C, D$，使得$C \subseteq D$。由性质3，$\mathcal{E}$中存在一条不能再细化的链$C = E_0 \subsetneq E_1 \subsetneq \cdots \subsetneq E_n = D$，因此对每个$i$，都有$E_i^* \approx E_{i+1}$。这样，$E_i$的边与$E_{i+1}$的边就有公共端点$[E_i^*] = [E_{i+1}]$。

*无闭合路径。* 设一条路径依次经过边$C_1, C_2, \dots, C_n$，每条边都取路径的方向作为箭头，并且不立即折回，因此$C_{i+1} \neq C_i^*$。箭头$C_i$的终点是$C_{i+1}$的起点，所以$C_i \approx C_{i+1}^*$和$C_i \neq C_{i+1}^*$。由定义$C_i^* \subsetneq C_{i+1}^*$，也就是$C_{i+1} \subsetneq C_i$。因此$C_1 \supsetneq C_2 \supsetneq \cdots \supsetneq C_n$。如果这条路径是回路，我们可以再绕一圈，得到$C_1 \supsetneq C_1$。
:::

设$g$是$X$的自同构，且$g\mathcal{E} = \mathcal{E}$。它对$T(\mathcal{E})$的作用由$g[C] = [gC]$给出。如果它交换一条边的两个端点，就说它*反演*这条边。如果群中没有元素反演一条边，就说该群*无反演*地作用。

::: theorem thm:gend-structure-tree (拥有多个端点的群作用于树上)
设$G$是一个多端点的有限生成群。那么$G$在一棵树上无反演地作用，使所有边构成一个轨道，每条边的稳定子是有限群，并且没有顶点被$G$固定。
:::

::: proof
设$X$为$G$关于一个有限生成集的简单凯莱图，并选取由@prop:gend-cuts-ends和@thm:gend-nested给出的割$A \in \mathcal{M}$。设
$$ \mathcal{E} = \{ gA : g \in G \} \cup \{ gA^* : g \in G \} . $$
这是$\mathcal{M}$的一个子集。所以它的割是窄的，并且是嵌套的，于是$\mathcal{E}$具有这三个性质。这个群作用在树$T = T(\mathcal{E})$上，所有边构成一个轨道。

*稳定子。* 如果$g$把边$\{ A, A^* \}$映到它自身，那么$g \, \partial A = \partial A$，并且$g$置换$\partial A$的各边端点的有限集合。由于$G$在$X$的顶点上自由作用，一个点$x$和它的像$gx$就确定了$g$。所以这个稳定子是有限的。其他稳定子都是它的共轭。

*每条边的两侧都含有更小的割。* 我们断言，对每个$C \in \mathcal{E}$，存在$D \in \mathcal{E}$使$D \subsetneq C$。只需对$A$和$A^*$证明这一点，因为每个$C$都是其中之一的平移。选取一个有限的连通集$K$，它包含$1$以及$\partial A$的所有边的端点。集合$A$是无限的，所以由@lem:gend-translates，存在$g \in G$使$gK \subseteq A$。于是$\partial(gA)$的所有边都是$A$中顶点之间的边。集合$A^*$是连通的，且不包含这些边，所以它包含在$gA$或$gA^*$中。因此两个割$gA^*, gA$中有一个位于$A$内。我们称它为$D$。它的边界边不离开$A$，所以$D \neq A$。对于$A^*$，我们使用$h$，使$hK \subseteq A^*$。

*$T$没有固定顶点。* 假设$G$固定$T$中的顶点$v$。有某条边以$v$为端点。所有边构成一个轨道，而$v$被固定，所以每条边都以$v$为端点。选取$C \in \mathcal{E}$使$[C^*] = v$，选取$D \in \mathcal{E}$使$D \subsetneq C$。由性质3，可以选取$D$，使$\mathcal{E}$中没有割严格位于$D$和$C$之间。于是$D^* \approx C$，因此$[D^*] = [C] \neq v$。$D$的边也以$v$为端点，所以$[D] = v$。$C$的边与$D$的边连接树$T$中同样的两个顶点，所以它们是同一条边，于是$D = C$或$D = C^*$。这与$D \subsetneq C$矛盾。

*反演。* 如果元素$g$反演$hA$的边，那么$g(hA) = hA^*$，并且$h^{-1}gh$把$A$映到$A^*$。如果不存在把$A$映到$A^*$的元素，那么$G$在$T$上无反演地作用，就完成了证明。

假设有元素把$A$映到$A^*$。那么$\mathcal{E} = \{ gA : g \in G \}$。设$T'$是在$T$的每条边中点加一个新顶点得到的树。$T'$的边是$T$的边的一半。以$[C]$为终点的那一半属于割$C$，所以$T'$的边对应于$\mathcal{E}$中的割，并且它们构成一个轨道。保持一半的元素也保持整条边，所以稳定子是有限的。没有元素交换旧顶点和新顶点，所以没有反演。正如我们看到的，旧顶点不被$G$固定。如果$G$固定了一个新顶点，它就会保持$T$的一条边。但是一条边的稳定子是有限的，而$G$是无限的。
:::

最后一个结论很重要，因为每个群都可以作用在一个星形上并固定其中心。第六章从作用方式说明，$G$是如何沿一条边的有限稳定子、由各顶点的稳定子粘合而成的。这是斯托林斯定理。@fig:gend-nested给出了一个例子。

::: figure fig:gend-nested {fig=g17-gend-nested width=0.95}
这个群$\mathbb{Z}/2 * \mathbb{Z}/3$。左图：它的凯莱图，以及穿过$c$边的窄割。右图：树$T'$。每个三角形给出一个度数为$3$的顶点，每条$c$边给出一个新的度数为$2$的顶点。
:::

::: example ex:gend-trees (三个结构树)
**$\mathbb{Z}/2 * \mathbb{Z}/3$。** 窄割是$c$边的两侧，它们构成一个轨道。设$C$指向一个三角形。那么$C \approx D$，当且仅当$D$指向同一个三角形。所以$T$的顶点就是三角形，每个的度数为$3$。元素$c$交换一条边的两个端点$1$和$c$，从而交换两侧。我们需要$T'$，它的度数为$2$和$3$（@fig:gend-nested）。它的顶点的稳定子分别是$\langle c \rangle$和$\langle u \rangle$的共轭，而边的稳定子都是平凡的。

**梯子。** 对$\mathbb{Z} \times \mathbb{Z}/2$，割$\{ x \geq n \}$及其补集构成一条直线。这个群通过平移作用，每条边和每个顶点的稳定子都是因子$\mathbb{Z}/2$。

**自由群。** 所有窄切口的$F_2$共同构成$T_4$，但边存在两个轨道。该定理的构造选取一个轨道，例如在$a$-边上的切口。一条箭头$C$从$g$指向$ga$，指向从$ga$出发沿$b$-边可到达的所有顶点的连通集。因此，$T$的顶点是$g\langle b \rangle$这些线段，每条线段被收缩为一个点。在每一点上，一条$a$-边开始，另一条结束，所以$T$在该点具有无限度数。顶点$\langle b \rangle$的稳定子是子群$\langle b \rangle$，边的稳定子均为平凡群。
:::

所以这棵树不必是局部有限的，而它的凯莱图是局部有限的。

::: check chk:gend-tree
1. 设$\mathcal{E}$由$\mathbb{Z}$的割$\{ x \geq n \}$及其补集组成。哪些割属于$\{ x \geq 0 \}$所在的类？
2. 群$D_\infty$的生成元为$c, c'$，阶为$2$。其凯莱图是一条直线。若$A$是$c$-边的一侧，则树$T'$的度数是哪些？
3. 为什么有限群对树的作用永远不会像@thm:gend-structure-tree那样？
:::
