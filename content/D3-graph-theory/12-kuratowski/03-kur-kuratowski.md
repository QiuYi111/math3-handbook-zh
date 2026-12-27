---
title: 库拉托夫斯基定理
---

我们现在证明定理D1所述形式的定理，即@thm:col-kuratowski。证明由C. Thomassen给出[@thomassen1981]。它把定理归约为3-连通图的情形，利用Thomassen的引理（@thm:kcon-contractible-edge）收缩一条边，通过归纳绘出较小的图，再把这条边展开回来。

::: theorem thm:kur-kuratowski (库拉托夫斯基定理) {lean="none: Kuratowski's theorem is not in Mathlib, and it needs plane drawings"}
一个图是平面图，当且仅当它不含库拉托夫斯基子图。
:::

由@cor:col-k5-k33及@def:kur-subdivision后的说明可知，平面图不含库拉托夫斯基子图。本节其余部分证明其逆命题。假设逆命题不成立，令$G$为边数最少的非平面图，且不含库拉托夫斯基子图。我们分两步推出矛盾。

## 化为3连通图

::: lemma lem:kur-three-connected-reduction (最小反例是3连通的) {lean="none: a step in the proof of Kuratowski's theorem, which needs plane drawings"}
图$G$是3-连通的。
:::

::: proof
可以从$G$中删去孤立顶点。顶点数不超过4的图都是平面图，所以$G$至少有5个顶点。$G$的子图都不含库拉托夫斯基子图，因此$G$的边数更少的子图都是平面图。

先假设$G$不是2-连通的。那么$G = G_1 \cup G_2$，其中$G_1$和$G_2$都有边，并且它们至多有一个公共顶点$x$。每个$G_i$的边数都比$G$少，所以都是平面图。由@thm:kur-plane-facts中的事实3，可把$G_2$画成$x$位于外面。把这个图缩小，放入$G_1$中$x$处的一个面内，并让$x$的两个副本重合于同一点。如果没有公共顶点，任取$G_1$的一个面即可。这样就得到$G$的一个画法，矛盾。

再假设$G$是2-连通的，并且有分离集$\{x, y\}$。那么$G = G_1 \cup G_2$，其中$G_1$和$G_2$只共享$x$和$y$，且各自有一个在$\{x, y\}$之外的顶点。令$H_i = G_i + xy$，如果边$xy$不存在就加上它。$G_2$中不在$\{x, y\}$内的顶点度数至少为2，所以$G_2$至少有两条边，并且$H_1$的边数比$G$少。对$H_2$也同样成立。

如果$H_1$有Kuratowski子图$K$，那么$K$一定用到了边$xy$，因为$G_1$没有这条边。由2-连通性，图$G_2$有一条从$x$到$y$且经过$\{x, y\}$之外某个顶点的路。用这条路替换$xy$，就得到$G$的一个Kuratowski子图。所以$H_1$没有Kuratowski子图；同样，$H_2$也没有Kuratowski子图。由$G$的选取，两者都是平面图。把$H_2$画成$xy$位于外部面的情形，再把这个画法放到$H_1$中边$xy$处的面里，使两份$xy$重合。如果$G$不包含$xy$，就把它删去。这给出了$G$的一个画法，矛盾。
:::

## 归纳步骤

由@lem:kur-three-connected-reduction，$G$是3-连通的，而且$G \ne K_4$，因为$K_4$是平面图。由@thm:kcon-contractible-edge，$G$有一条边$e = xy$，使得$G/e$是3-连通的。图$G/e$的边数比$G$少，且由@lem:kur-contraction它不含库拉托夫斯基子图。所以$G/e$是平面图。下一个引理则说明$G$是平面图，由此得出证明@thm:kur-kuratowski所需的矛盾。

::: lemma lem:kur-extend-embedding (把边展开) {lean="none: needs plane drawings and their faces"}
设$G$是不含库拉托夫斯基子图的3-连通图，设$e = xy$是一条边，使得$G/e$是3-连通的平面图。那么$G$是平面图。
:::

::: proof
画出$G/e$，令$z$为$e$变成的顶点。图$G/e - z$是2-连通的，所以由@prop:kur-face-cycles，$G/e - z$中含点$z$的那个面由圈$C$围成。$z$的所有邻点都在$C$上，因为从$z$到这些邻点的弧都在该面内。令$X$为$x$在$G$中除$y$以外的邻点组成的集合，$Y$为$y$在$x$中除$C$以外的邻点组成的集合。两者都在$|X|, |Y| \ge 2$上，且$G$的最小度至少为3。

按$X$在$C$上的先后顺序，把它们记为$x_1, \dots, x_k$。对每个$i$，令$P_i$为$C$中从$x_i$到$x_{i+1}$且不含$X$的其他顶点的路径，并取$x_{k+1} = x_1$。分三种情况。

**情况1：$Y$位于某条路径$P_i$上。** 删去从$z$到$Y \setminus X$中各顶点的弧，把此时的$z$改记为$x$。在剩下的画法中，从$x$到$x_i$和$x_{i+1}$的弧与路径$P_i$围成一个面$F$。把$y$放在$F$中靠近$x$处，用一条短线段把它连到$x$。对每个$u \in Y$，沿从$z$到$u$的原弧画出边$yu$，使其靠近原弧并位于$F$内。@fig:kur-thomassen展示了这一画法。于是得到$G$的画法。

**情况2：$X$和$Y$有三个公共顶点$u_1, u_2, u_3$。** 圈$C$是这三对顶点之间三条路径的并。这些路径，连同从$x$和$y$连到$u_1, u_2, u_3$的边以及边$xy$，构成$K_5$的一个细分，其分支顶点为$x, y, u_1, u_2, u_3$。

**情况3：存在$y_1, y_2 \in Y$和$x_i, x_j \in X$这四个不同顶点，它们在$C$上依次为$y_1, x_i, y_2, x_j$。** 取$C$中连接它们的四条路径，以及边$x x_i$、$x x_j$、$y y_1$、$y y_2$和$xy$。它们构成$K_{3,3}$的一个细分，两部分分别是$\{x, y_1, y_2\}$和$\{y, x_i, x_j\}$。

情形2和情形3不可能发生，因为$G$没有Kuratowski子图。@fig:kur-thomassen-cases展示了这两个子图。接下来需要证明三种情形中必有一种成立。假设情形1不成立。如果$Y$有一个顶点$y_1 \notin X$，它位于某条路径$P_i$内部，且不是该路径的端点。由于情形1不成立，存在某个$y_2 \in Y$不在$P_i$上，因此$y_1, x_{i+1}, y_2, x_i$属于情形3。若$Y \subseteq X$和$|Y| \ge 3$，则构成情形2。若$Y = \{x_a, x_b\} \subseteq X$，则这两个顶点在$X$中不连续，因为情形1不成立。因此，$C$的两条路径之间各自包含一个$X$的顶点，以这两个顶点为端点，构成情形3。
:::

::: figure fig:kur-thomassen {fig=d3-kur-thomassen width=1.0}
@lem:kur-extend-embedding的情况1。(a)$G/e$的画法：顶点$z$位于圈$C$内，$x$的邻点$x_1, \dots, x_4$（圆点）和$y$的邻点（方块）都在从$x_1$到$x_2$的路径$P_1$上。(b)$G$的画法：$x$占据$z$原来的位置，$y$位于通往$x_1$和$x_2$的弧之间，并保留通往$P_1$的弧。
:::

::: figure fig:kur-thomassen-cases {fig=d3-kur-thomassen-cases width=1.0}
@lem:kur-extend-embedding的另外两种情况（加粗显示）。(a)$x$和$y$在$C$上的三个公共邻点$u_1, u_2, u_3$给出$K_5$的一个细分。(b)$y_1, x_i, y_2, x_j$在$C$上按交替次序排列时，给出$K_{3,3}$的一个细分。
:::

这完成了@thm:kur-kuratowski的证明。该证明本质上是一个算法：它将边收缩至$K_4$，在回溯过程中要么扩展图形，要么发现一个库拉托夫斯基子图。

## 瓦格纳定理

K. Wagner 于 1937 年以图子式的形式陈述了该定理 [@wagner1937]。

::: theorem thm:kur-wagner (瓦格纳定理) {lean="none: rests on Kuratowski's theorem and graph minors"}
一个图是平面图，当且仅当它既没有$K_5$也没有$K_{3,3}$作为图子式。
:::

::: proof
由@thm:kur-k5-k33-minor可知，$G$有$K_5$或$K_{3,3}$作为图子式，当且仅当它有一个库拉托夫斯基子图。由@thm:kur-kuratowski可知，这当且仅当$G$不是平面图。
:::

瓦格纳的形式适用于对图子式封闭的平面图族（@thm:kur-minor-closed）：这个图族由两个不在其中的图来刻画，并且包含所有不含有这两个图中的任何一个作为图子式的图。注释部分说明了这一思想能延伸多远。

彼得森图不是平面图：它有@fig:kur-minor中的$K_5$图子式，以及@fig:kur-subdivision中的$K_{3,3}$细分。

::: check chk:kur-kuratowski
1. 证明@lem:kur-three-connected-reduction时，哪一步需要边$xy$位于$H_2$的画法的外面？
2. 当$Y = \{x_i, x_{i+1}\}$对$X$的相邻顶点成立时，@lem:kur-extend-embedding的哪种情况成立？
3. 证明@lem:kur-extend-embedding时，哪里用到了$G/e$是3-连通的，而不仅仅是平面的？
:::
