---
title: 有多少个末端？
---

有限群没有终点，$\mathbb{Z}^2$有一个，$\mathbb{Z}$有两个，$F_2$有无穷多个。这个列表是完整的。原因是群可以将有限集移动到其凯莱图的任意位置。

::: lemma lem:gend-translates (远距离平移)
设$X$是无限群$G$关于有限生成集的凯莱图。设$A \subseteq G$是一个集合，使得仅有有限条边连接$A$与其补集。设$K$是有限连通顶点集，且满足$1 \in K$。则$gK \subseteq A$对所有但有限多个$g \in A$成立。
:::

::: proof
设 $g \in A$与$gK \not\subseteq A$。集合$gK$是连通的，且包含$g \in A$以及一个位于$A$外的点。因此，它包含$x$这一条从$A$出发的有限多条边中的一个端点。于是$g = xk^{-1}$与$k \in K$。这样的乘积只有有限多个。
:::

::: theorem thm:gend-number (端点的数量)
一个 finitely generated group 有 $0$、$1$、$2$ 或无穷多个端点。如果它有无穷多个端点，则其端点空间与康托尔集同胚。
:::

::: proof
设$G$至少有三个端点，且$X$是$G$的卡耶图。我们首先证明没有任何端点是孤立的。也就是说，每一个包含端点$\varepsilon$的集合$U(K_0, C_0)$都包含另一个端点。

*两个端点靠近$\varepsilon$。*$X \setminus B(n)$的无穷连通分支数不随$n$增大而减少，并且当$n$足够大时，至少有$3$个。因此可以取$n$，使得$K = B(n)$包含$K_0$，并且$X \setminus K$至少有三个无穷连通分支。令$C = \varepsilon(K)$。则$C \subseteq C_0$。由@lem:gend-translates可知存在$g \in C$，使得$gK \subseteq C$（@fig:gend-three）。集合$K$是连通的，并且与$gK$不相交，因此它位于$X \setminus gK$的一个连通分支中。令$D_1$和$D_2$为$X \setminus gK$的另外两个无穷连通分支。它们存在，因为$X \setminus gK$是$X \setminus K$在$g$下的像。集合$D_i \cup gK$是连通的，因为$D_i$包含$gK$的一个邻点。它与$K$不相交，并且包含$gK \subseteq C$。所以$D_i \subseteq C$。由@prop:gend-topology可知存在一个端点$\eta_i$，使得$\eta_i(gK) = D_i$。连通分支$\eta_i(K \cup gK)$位于$D_i \subseteq C$和$\eta_i(K)$中，所以$\eta_i(K) = C$。因此$\eta_1$和$\eta_2$是$U(K, C) \subseteq U(K_0, C_0)$中的两个端点。

一个有限度量空间仅有孤立点。所以$\operatorname{Ends}(G)$是无限的。

*康托集。*满足$C$是$X \setminus B(n)$的一个无限分支的集合$U(B(n), C)$有可数多个。我们把它列成$U_1, U_2, \dots$。其中每一个既开又闭，而对于两个不同的端，其中一个恰好包含这两个端中的一个。对于由字母$0$和$1$组成的每个有限词$w$，我们构造一个既开又闭的端集$E_w \neq \emptyset$。令$E_\emptyset = \operatorname{Ends}(G)$。假设对长度为$n - 1$的词$w$已给定$E_w$。如果$E_w \cap U_n$和$E_w \setminus U_n$都非空，就记它们为$E_{w0}$和$E_{w1}$。如果其中之一为空，就按同样方式改用另一个$U_j$。这样的元件存在，因为开集$E_w$包含两个不同的端。

设$\sigma = \sigma_1\sigma_2\dots$是由数字$0$和$1$组成的无限序列。集合$E_{\sigma_1 \dots \sigma_n}$递减，且是闭的、非空的。由紧性，它们有一个公共的端。这样的端只有一个，因为对每个$n$，集合$E_{\sigma_1 \dots \sigma_n}$要么包含于$U_n$，要么与它不相交。对每个$n$，长度为$n$且满足$w$的集合$E_w$构成$\operatorname{Ends}(G)$的一个划分。于是我们得到从$\operatorname{Ends}(G)$到这些序列的双射。位于同一$E_w$中的两个端，它们的序列在$w$的长度之内一致。于是由@eq:cpt-cantor-map，我们得到从紧空间$\operatorname{Ends}(G)$到康托集的连续双射，并且它是同胚（@thm:tcpt-homeomorphism）。
:::

具有从一个点出发的三条射线的图有三个端点。由定理可知，它与任何群都不拟等距。梳状图@exr:gend-comb有无穷多个端点，但其中大多数是孤立的。所以它也与任何群都不拟等距。

在乘积中，绕过球的路径每次只沿一个因子走。

::: proposition prop:gend-product (乘积)
设$G$和$H$是无限生成群。则$G \times H$只有一个端点。
:::

::: proof
设$S$和$T$分别是$G$和$H$的有限生成集。则$S \times \{ 1 \}$和$\{ 1 \} \times T$一起生成$G \times H$。有限集$K$对某个$n$包含在$Q = B_G(n) \times B_H(n)$中。取$g_1 \in G$和$h_1 \in H$，其长度大于$n$。我们把$Q$外的每个点$(g, h)$用一条避开$Q$的路径连接到$(g_1, h_1)$。

若$|g| > n$，则通过$H$的生成元把第二个坐标从$h$变为$h_1$。第一个坐标一直保持为$g$，所以路径避开$Q$。接着第二个坐标是$h_1$，满足$|h_1| > n$，再把第一个坐标从$g$变为$g_1$。若$|h| > n$，则先改变第一个坐标。因此$Q$的外部是连通的。去掉$K$后的图中，每个无穷连通分支都含有$Q$外的点。所以只有一个。
:::

在灯泡群中，远处的灯扮演着大坐标的角色。

::: example ex:gend-lamplighter (灯泡群有一个端点)
$L_2$的元素是一对$(A, p)$，包括亮着的灯的有限集合$A$和人的位置$p$（@def:wmet-lamplighter）。生成元$a$改变$p$处的灯，$t^{\pm1}$是向$p \pm 1$走一步。令$K_n$为满足$A \subseteq [-n, n]$和$|p| \leq n$的对的集合。它是有限的，并且每个有限集都包含在某个$K_n$中。令$q = n + 1$。我们把$K_n$外的每个$(A, p)$连接到$(\{ q \}, q)$，并且始终保持在$K_n$外。

先假设有一盏灯$m \in A$亮着，其中$|m| > n$。只要它还亮着，每个状态都在$K_n$之外。因此人走到$q$，如果那里的灯是暗的，就把它点亮。现在$q$处的灯亮着，它保护这条路径。人关掉所有其他灯，然后回到$q$。若$A \subseteq [-n, n]$，则$|p| > n$。所以$p$处的灯是暗的，人先把它点亮。因此$L_2$只有一个端点。
:::

海森堡群$H(\mathbb{Z})$也只有一个端点。它有一个无限循环的正规子群$\langle z \rangle$，其指数为无限，且@exr:gend-normal适用。关于$BS(1, 2)$，见@exr:gend-bs。两个有限生成群的自由积，如果两个因子都非平凡且不都是阶为$2$的群，则有无穷多个端点（@exr:gend-free-product）。

::: check chk:gend-number
1. $F_2 \times \mathbb{Z}$有多少个端点？$F_2 \times \mathbb{Z}/2$有多少个端点？
2. @thm:gend-number的证明在何处用到至少三个无穷连通分支，而不是两个？
3. 在$L_2$中从$(\emptyset, 5)$走到$(\{ 3 \}, 3)$，并且始终保持在$K_2$之外。需要走多少步？
4. 图$T_3$和图$T_4$的端点空间是什么？它们同胚吗？
:::
