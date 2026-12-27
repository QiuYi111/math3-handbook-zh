---
title: 引理
---

路径矩阵的行列式是一个带符号的和，其中每一项对应一组路径。本节将该和中的每一项视为一组路径，然后消去那些两条路径相交的情况。剩下的是一组不相交的路径。这便是**Lindström-Gessel-Viennot 引理**。

## 路径族

::: definition def:lgv-path-family (路径族)
设$G$是一个有限无环有向图，源点为$a_1, \dots, a_k$，汇点为$b_1, \dots, b_k$。一个**路径族**是一对$(\sigma, \mathbf{P})$，由$[k]$的一个排列$\sigma$和一组路径$\mathbf{P} = (P_1, \dots, P_k)$组成，其中$P_i$是从$a_i$到$b_{\sigma(i)}$的一条路径。它的符号是$\operatorname{sgn} \sigma$，权重是$w(\mathbf{P}) = w(P_1) w(P_2) \cdots w(P_k)$。
:::

::: lean def:lgv-path-family
:::

::: definition def:lgv-nonintersecting (不相交路径族)
如果路径族中任意两条路径都没有公共顶点，就称它是**不相交的**。两条路径若有公共顶点，就说它们在该点相交。
:::

::: lean def:lgv-nonintersecting
:::

相交的路径可能交叉，也可能只是相碰；公共顶点也可能是一条路径的端点。在@fig:lgv-opening中，三条路径互不相交，因此构成一个不相交路径族，其$\sigma$为恒等排列。

由@thm:det-formula，
$$ \det M = \sum_{\sigma} \operatorname{sgn} \sigma \prod_{i=1}^{k} m(a_i, b_{\sigma(i)}) = \sum_{\sigma} \operatorname{sgn} \sigma \prod_{i=1}^{k} \sum_{P_i \colon a_i \to b_{\sigma(i)}} w(P_i) . $$
展开和的乘积：每一项为每个$i$从$a_i$到$b_{\sigma(i)}$选取一条路径$P_i$。所以
$$ \det M = \sum_{(\sigma, \mathbf{P})} \operatorname{sgn} \sigma \; w(\mathbf{P}) , $$ {#eq:lgv-det-families}
即所有路径族之和。用第一章的语言，$\det M$是路径族集合的带符号和，符号为$\operatorname{sgn} \sigma$，权重为$w(\mathbf{P})$。

## 尾部交换

::: theorem thm:lgv-lemma (林德斯特罗姆-盖塞尔-维诺特引理) {lean="none: the sign-reversing tail-swap involution on path families is long"}
设$G$是一个有限无环有向图，边上的权在可交换环中，源点为$a_1, \dots, a_k$，汇点为$b_1, \dots, b_k$，路径矩阵为$M$。则
$$ \det M = \sum_{(\sigma, \mathbf{P}) \text{ nonintersecting}} \operatorname{sgn} \sigma \; w(\mathbf{P}) , $$ {#eq:lgv-lemma}
非相交路径族的和。
:::

::: proof
由@eq:lgv-det-families，$\det M$是所有路径族的带符号和。我们定义一个路径族上的对合$\iota$，它保持不相交的路径族不变，保持权重，并反转其余路径族的符号。于是由@thm:invol-signed-sum得到@eq:lgv-lemma。

设$(\sigma, \mathbf{P})$是一个有两条路径相交的路径族。设$i$是最小的索引，使$P_i$与另一条路径相交。设$v$是$P_i$上位于另一条路径上的第一个顶点，设$j$是最小的索引$j \ne i$，使$v$位于$P_j$上。记$P_i = H_i T_i$和$P_j = H_j T_j$，其中头$H$延伸到$v$，尾$T$从$v$开始。做[尾部交换]{.idx}得到新路径
$$ P'_i = H_i T_j , \qquad P'_j = H_j T_i , $$
而其余路径不变。现在$P'_i$从$a_i$到$b_{\sigma(j)}$，$P'_j$从$a_j$到$b_{\sigma(i)}$。因此新路径族对应排列$\sigma' = \sigma \circ (i \; j)$，由@lem:sign-exchange可知它的符号相反。新旧路径所用的边相同，所以权重不变。

还需证明：再做一次尾部交换，会变回$(\sigma, \mathbf{P})$。为此只需说明新路径族有相同的$i$、$v$和$j$。$P'_i$和$P'_j$合起来覆盖的顶点，正是$P_i$和$P_j$覆盖的顶点。因此，满足$l < i$的路径$P_l$在新路径族中也不与其他路径相交，并且$P'_i$仍在$v$与$P'_j$相交。所以$i$不变。从起点到$v$之前，$P'_i$经过的顶点就是$H_i$的顶点。这些顶点不在除$P_i$以外的旧路径上，也不在$T_i$上，因为路径不重复经过顶点。所以这些顶点既不在$P'_j$上，也不在其他路径上，因此$v$不变。经过$v$的路径是$P'_i$、$P'_j$，以及其他不变的路径，所以$j$不变。
:::

@fig:lgv-tail-swap展示了一次交换。两条路径相交两次，但只按$P_1$上的第一次相遇点来判定；交换后，它仍然是第一次相遇点。

::: figure fig:lgv-tail-swap {fig=d2-lgv-tail-swap width=1.0}
尾部交换。左图：实线的$P_1$从$A_1$到$B_1$，虚线的$P_2$从$A_2$到$B_2$，它们首先在$v$处相交。右图：在$v$处交换后，每条路径都沿着另一条路径继续，所以新路径的终点是$B_2$和$B_1$。在$v$处再交换一次，就恢复为原来的路径。
:::

::: pitfall
三个路径的选取规则必须在交换后保持不变。比如一条规则“取$i < j$最小的一对相交路径，在它们第一个公共顶点处交换”，在三路径时可能失效。交换后，$P'_i$带着$P_j$的尾部，这个尾部可能与某条路径$P_l$相交，且交点满足$l < j$，而$P_i$之前并未与它相交。这样下次交换就选（$(i, l)$）这对，无法撤销第一次交换。设计这种映射时，要检查每次选择的规则在新路径族中是否给出同样的结果（@exr:lgv-swap-involution）。
:::

在@fig:lgv-path-matrix的例子中，引理告诉我们，行列式的六项化简为不相交路径族的和。其中有四个族，它们的$\sigma$都是恒等排列。如果$a_2$经过$v_1$，那么$a_1$必须直接到$b_1$，而$a_3$可走两条路中的任意一条，这给出两个权重为 2 的族。如果$a_2$经过$v_2$，那么$a_3$必须直接到$b_3$，而$a_1$可走两条路中的任意一条，这给出两个权重为 1 的族。总和为$2 + 2 + 1 + 1 = 6 = \det M$。测试`TestLemmaOnGrids`在 300 个小网格上随机取源点、汇点和权重，对照函数`SignedFamilies`逐一列出不相交路径族，检验引理是否成立。

该引理对源点与汇点的位置没有条件限制，求和项可能带有正负号。下一节将找出仅当恒等排列存活时的情形。此时行列式是一个计数，不带符号。

::: check chk:lgv-lemma
1. 写出@fig:lgv-path-matrix的矩阵的$\det M$的六个项。哪些排列给出非零项？
2. 在@fig:lgv-tail-swap的左图中，两条路径在$v = (2, 2)$和$(3, 3)$处相交。改为在$(3, 3)$处交换尾部，然后对得到的新路径对再做证明中的交换。能得到原来那一对路径吗？
:::
