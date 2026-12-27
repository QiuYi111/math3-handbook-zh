---
title: 图的端点
---

设$X$是局部有限图，$K$是其顶点的一个有限非空集。$X \setminus K$的每个分支都含有$K$中某顶点的邻点，因为$X$是连通的。这样的邻点只有有限个。所以$X \setminus K$只有有限个分支；如果$X$是无限的，则至少有一个分支是无限的。

::: definition def:gend-ends (图的终点)
设$X$是局部有限图。$X$的一个*端点*是一个映射$\varepsilon$，它给每个有限集$K \subseteq V$指定$X \setminus K$的一个无限分支$\varepsilon(K)$，使得当$K \subseteq K'$时$\varepsilon(K') \subseteq \varepsilon(K)$。图的**端点集**$X$构成集合$\operatorname{Ends}(X)$。对有限集$K$和$X \setminus K$的无限分支$C$，令
$$ U(K, C) = \{ \varepsilon \in \operatorname{Ends}(X) : \varepsilon(K) = C \} . $$
一个端点集是*开集*，如果它是若干集合$U(K, C)$的并。
:::

一条射线是一条不含重复顶点的无限路径$x_0, x_1, x_2, \dots$。它离开任何有限集合$K$之后就永远不再返回，因此从某一点起，它始终留在$X \setminus K$的一个连通分支中。所以每条射线对应一个端点。图$T_4$的端点就是由字母$a^{\pm1}, b^{\pm1}$组成的无限约化词。

::: proposition prop:gend-topology (端点空间)
设$X$是一个局部有限的图。

1. 对每个有限集合$K$和$X \setminus K$的每个无限连通分支$C$，都存在一个端点$\varepsilon$，使得$\varepsilon(K) = C$。因此，$\operatorname{Ends}(X)$为空当且仅当$X$是有限的。
2. 这些开集构成一个拓扑，并且$\operatorname{Ends}(X)$是紧的、可度量的、完全不连通的。
:::

::: proof
任取一个顶点$x_0$，令$B_n$为到$x_0$的距离不超过$n$的所有顶点构成的集合，并令$\mathcal{C}_n$为$X \setminus B_n$的无限连通分支构成的集合。集合$B_n$是有限的，因为$X$是局部有限的，所以$\mathcal{C}_n$是有限的。

*把端点看作序列。* 一个端点$\varepsilon$给出序列$C_0 \supseteq C_1 \supseteq \cdots$，其中$C_n = \varepsilon(B_n) \in \mathcal{C}_n$。反过来，给定这样的序列。对有限集合$K$，选取$n$，使得$K \subseteq B_n$，并令$\varepsilon(K)$为$X \setminus K$中包含$C_n$的连通分支。更大的$n$给出同一个连通分支，因为$C_{n+1} \subseteq C_n$。因此$\varepsilon$是良定义的。若$K \subseteq K' \subseteq B_n$，则$\varepsilon(K')$和$\varepsilon(K)$都包含$C_n$，所以$\varepsilon(K') \subseteq \varepsilon(K)$。它是具有这个序列的唯一端点。因此，端点就是满足$C_n \in \mathcal{C}_n$的序列$C_0 \supseteq C_1 \supseteq \cdots$。

*第一部分。* 设$C$是$X \setminus K$的一个无限连通分支，并设$K \subseteq B_n$。无限集合$C \setminus B_n$是$X \setminus B_n$的若干连通分支之并。它们只有有限多个，所以$C$包含某个$C_n \in \mathcal{C}_n$。同样地，$C_n$包含某个$C_{n+1} \in \mathcal{C}_{n+1}$，依此类推。对$k < n$，令$C_k$为$X \setminus B_k$中包含$C_n$的连通分支。这个序列是一个端点$\varepsilon$，且$\varepsilon(K) = C$。若$X$是无限的，取$K = \emptyset$和$C = V$。若$X$是有限的，则$X \setminus \emptyset$没有无限连通分支，因此不存在端点。

*第二部分.* 对于两个不同的端点 $\varepsilon, \eta$，设 $\delta(\varepsilon, \eta) = 2^{-n}$为最小的 $n$，满足 $\varepsilon(B_n) \neq \eta(B_n)$，并设 $\delta(\varepsilon, \varepsilon) = 0$。若 $\varepsilon, \eta$在 $n$处一致，且 $\eta, \zeta$也一致，则 $\varepsilon, \zeta$也一致。因此 $\delta(\varepsilon, \zeta) \leq \max(\delta(\varepsilon, \eta), \delta(\eta, \zeta))$，且 $\delta$是一个度量。它的球是集合 $U(B_n, C)$，满足 $C \in \mathcal{C}_n$，以及整个空间。对于 $K \subseteq B_n$，集合 $U(K, C)$是所有 $U(B_n, C')$与 $C' \in \mathcal{C}_n$及 $C' \subseteq C$的并集。所以开集就是度量 $\delta$的开集。

设$\varepsilon_1, \varepsilon_2, \dots$是端点序列。集合$\mathcal{C}_0$是有限的，所以有无穷多个$\varepsilon_j$在$B_0$处取同一个值$C_0$。其中又有无穷多个在$B_1$处取同一个值$C_1$，依此类推。序列$C_0 \supseteq C_1 \supseteq \cdots$是一个端点，其子序列收敛于它。所以这个空间是紧的。对固定的$n$，开集$U(B_n, C)$（其中$C \in \mathcal{C}_n$）两两不交且覆盖整个空间，所以它们每个也是闭的。两个不同的端点对某个$n$，位于两个不同的这种集合中。所以没有连通集含有两个端点。
:::

局部有限性是必要的。一个有无穷多条边的星形图是无限的，但去掉中心后，它只有有限个连通分支，并且没有端点。

由第一部分，并且一个较大的$B_n$能把给定的$m$个端点分隔开，可知$X$至少有$m$个端点，当且仅当某个有限集合$K$留下至少$m$个无限连通分支。

## 准等距

准等距映射不必把一个连通分支映射到一个连通分支中。但它把一条边的两端移到有界距离之内。所以只需去掉一个稍大一些的集合就够了。

::: theorem thm:gend-invariant (准等距映射保持端点)
设$X$和$Y$是局部有限的图，顶点集分别为$V$和$W$，并设$f \colon V \to W$是准等距映射。那么恰好存在一个映射$f_* \colon \operatorname{Ends}(X) \to \operatorname{Ends}(Y)$具有如下性质：对$X$的每个端点$\varepsilon$和每个有限集合$K \subseteq W$，都存在一个有限集合$K' \subseteq V$，使得
$$ f(\varepsilon(K')) \subseteq f_*(\varepsilon)(K) . $$ {#eq:gend-induced}
映射$f_*$是同胚。
:::

::: proof
设$(L, C)$是$f$的常数，并设$M \geq L + C$。对有限集合$K \subseteq W$，令$K^+$为$W$中到$K$的距离不超过$M$的所有点构成的集合，并令$K' = f^{-1}(K^+)$。集合$K^+$是有限的。$V$中像相同的两个点之间的距离不超过$LC$，所以每个点只有有限个原像，从而$K'$是有限的。

*一个连通分支映到一个连通分支中。* 设$x, y \in V \setminus K'$互为邻点。则$d(f(x), f(y)) \leq L + C \leq M$，且$f(x) \notin K^+$。所以从$f(x)$到$f(y)$的一条最短路径上的每个顶点到$f(x)$的距离都不超过$M$，并且不在$K$中。因此$f(x)$和$f(y)$位于$Y \setminus K$的同一个连通分支中。沿着路径逐步推进可知，$f$把$X \setminus K'$的每个连通分支$D$映到$Y \setminus K$的一个连通分支中。若$D$是无限的，则$f(D)$也是无限的，所以这个连通分支是无限的。

*映射。* 令$f_*(\varepsilon)(K)$为$Y \setminus K$中包含$f(\varepsilon(K'))$的连通分支。由@eq:gend-induced可知没有别的选择：若$K''$是另一个具有该性质的有限集，则集合$\varepsilon(K' \cup K'')$非空，并且既含于$\varepsilon(K')$，又含于$\varepsilon(K'')$。所以两种选择给出同一个连通分支。若$K_1 \subseteq K_2$，取一个对两者都适用的有限集$K''$。那么连通分支$f_*(\varepsilon)(K_1)$和$f_*(\varepsilon)(K_2)$有$f(\varepsilon(K''))$中的公共点，所以后者包含于前者。因此$f_*(\varepsilon)$是一个端点。所有取值$\varepsilon(K')$相同的端点$\varepsilon$，其取值$f_*(\varepsilon)(K)$也相同。所以$U(K, C)$的原像是若干集合$U(K', D)$的并，从而$f_*$是连续的。

*逆映射。* 假设$\tilde f \colon V \to W$是准等距映射，且对所有$x$都有$d(f(x), \tilde f(x)) \leq M$。对$x \notin K'$，从$f(x)$到$\tilde f(x)$的一条最短路径避开$K$。所以两个映射都把$\varepsilon(K')$映到同一个连通分支中，从而$\tilde f_* = f_*$。若$g \colon W \to Z$是到某个局部有限图的顶点集中的另一个准等距映射，则对$f$以及对$g$都有@eq:gend-induced，由此对适当的$K''$得到$g(f(\varepsilon(K''))) \subseteq g_*(f_*(\varepsilon))(K)$。所以$(g \circ f)_* = g_* \circ f_*$。现在设$g \colon W \to V$是$f$的一个准逆映射（@prop:qiso-inverse）。映射$g \circ f$和$f \circ g$与恒等映射的距离有界，所以$g_* \circ f_*$和$f_* \circ g_*$都是恒等映射。
:::

::: definition def:gend-group (群的端点)
设$G$是一个有限生成群。群$G$的**端点**是指：对某个有限生成集$S$，其凯莱图的端点。我们用$\operatorname{Ends}(G)$表示这个空间。
:::

对另一个有限生成集，$G$上的恒等映射是准等距映射（@prop:qiso-first）。所以它给出这两个空间之间的同胚，并且端点的个数只依赖于$G$。由@thm:gend-invariant可知，这个数是准等距不变量（@def:qiso-invariant）。特别地，$G$、它的有限指数子群，以及它模有限正规子群的商群，都有相同个数的端点。

群作用在其端点上。元素$g$把$X \setminus K$的连通分支映到$X \setminus gK$的连通分支，且
$$ (g\varepsilon)(K) = g \, \varepsilon(g^{-1}K) $$ {#eq:gend-action}
定义了一个端点$g\varepsilon$。这就是$f(x) = gx$所对应的映射$f_*$。

## 测地空间

同样的定义也适用于真的（proper）测地空间$P$。$P$的一个端点给每个有界集$K \subseteq P$指定$P \setminus K$的一个无界路径连通分支，对$K \subseteq K'$也加上同样的条件，而集合$U(K, C)$的定义与之前相同。

::: proposition prop:gend-space (测地空间的端点)
设$P$是一个真测地空间，且与局部有限图$X$准等距。则$\operatorname{Ends}(P)$与$\operatorname{Ends}(X)$同胚。若群$G$在$P$上几何作用，则$\operatorname{Ends}(G)$与$\operatorname{Ends}(P)$同胚。
:::

::: proof
我们重复@thm:gend-invariant的证明，并把“有限”换成“有界”。在局部有限图中，顶点构成的有界集就是有限集。集合$f^{-1}(K^+)$是有界的，因为$d(x, y) \leq L \, d(f(x), f(y)) + LC$，并且$f$把无界集映到无界集。若$x$和$y$位于$P \setminus K'$的同一个路径连通分支中，则它们之间的一条路径包含若干点$x = x_0, x_1, \dots, x_k = y$，相邻两点的距离都不超过$1$。在相邻两点的像之间，我们取一条测地线，或图中的一条最短路径。它的长度不超过$L + C$，并且起点在$K^+$之外，所以它避开$K$。证明的其余部分不变。最后一句由@thm:qiso-svarc-milnor推出。
:::

所以$\mathbb{Z}$有两个端点，就像直线$\mathbb{R}$那样。对$n \geq 2$，$\mathbb{R}^n$中一个球的外部是连通的，所以$\mathbb{Z}^n$有一个端点。双曲平面也只有一个端点（@exr:gend-hyperbolic-plane）。所以，亏格为$g \geq 2$的闭曲面的基本群$\pi_1(M_g)$由@thm:qiso-octagon可知也只有一个端点。

::: check chk:gend-graph
1. 在@prop:gend-topology的证明中，哪一步对具有无穷多条边的星形图不成立？
2. 给出一个映射$f$，从直线$\mathbb{Z}$到自身，使其是拟等距的，并且不把两个相邻点映成相邻点。$f_*$是什么？
:::
