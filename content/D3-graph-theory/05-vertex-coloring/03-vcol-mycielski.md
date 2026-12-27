---
title: 不含三角形的图的高色数
---

团数下界$\chi(G) \ge \omega(G)$对许多图是精确的，因此自然会问：$\chi(G)$是否总接近$\omega(G)$。奇圈$C_5, C_7, \dots$已经表明，当$\omega = 2$时可以有$\chi = 3$。本节说明：形如$\chi(G) \le f(\omega(G))$的上界不存在：存在没有三角形、色数却任意大的图。圈的长度为这类图提供了方便的尺度。

::: definition def:vcol-girth (围长)
一个有圈的图$G$的**围长**$g(G)$是$G$最短圈的长度。森林的围长为$\infty$。
:::

::: lean def:vcol-girth
:::

所以，一个图没有三角形，当且仅当它的围长至少是4。彼得森图的围长是5，立方体$Q_3$和$K_{3,3}$的围长是4，而$K_n$在$n \ge 3$时围长为3。程序`Girth`位于`examples/D3/coloring`中，它从每个顶点$s$出发做广度优先搜索。一条非树边$vw$会形成一个长度至多为$\operatorname{dist}(s, v) + \operatorname{dist}(s, w) + 1$的圈；在所有$s$和$vw$上取这些值的最小值，就是围长。

## 米切尔斯基构造

J. 米切尔斯基在1955年发现了一种构造，它把色数提高1，同时保持图不含三角形[@mycielski1955]。D1把它作为@exr:col-mycielski给出。现在我们证明它的性质。

::: definition def:vcol-mycielskian (米切尔斯基图)
设$G$是一个顶点为$v_1, \dots, v_n$的图。**米切尔斯基图**$M(G)$的顶点是$v_1, \dots, v_n$、新顶点$u_1, \dots, u_n$以及一个额外的顶点$w$。它的边包括$G$的边、对$G$的每条边$v_i v_j$对应的一条边$u_i v_j$，以及所有$i$的边$u_i w$。
:::

::: lean def:vcol-mycielskian
:::

顶点$u_i$是$v_i$的副本：它在$v_1, \dots, v_n$中的邻点与$v_i$相同。各副本两两不相邻，而枢纽点$w$与它们全都相邻。因此$M(G)$有$2n + 1$个顶点和$3m + n$条边。@fig:vcol-mycielski把$M(C_5)$分三层画出。

::: figure fig:vcol-mycielski {fig=d3-vcol-mycielski width=0.6}
米切尔斯基图$M(C_5)$。底层是圈$C_5$，中层是副本$u_i$，每个副本与$v_i$的两个邻点相连，顶层顶点$w$与所有副本相连。颜色就是@thm:vcol-mycielski证明前半部分中给出的颜色：每个$u_i$取$v_i$的颜色，$w$取一种新颜色。
:::

::: theorem thm:vcol-mycielski (米切尔斯基定理) {lean="none: Mathlib has no Mycielski graph; the proof for the chromatic number is long"}
设$G$是一个至少包含一条边的图。则$\chi(M(G)) = \chi(G) + 1$和$\omega(M(G)) = \omega(G)$。特别地，若$G$不含三角形，则$M(G)$也不含三角形。
:::

::: proof
设$k = \chi(G)$，并设$c$是$G$的一个正常着色，使用颜色$1, \dots, k$。给$v_i$和$u_i$颜色$c(v_i)$，给$w$颜色$k + 1$。边$u_i v_j$来自边$v_i v_j$，所以$c(v_i) \ne c(v_j)$。各副本两两不相邻，而$w$有自己的颜色。因此这是一个用$k + 1$种颜色的正常着色，并且$\chi(M(G)) \le k + 1$。

假设$M(G)$有一个用$k$种颜色的正常着色$c'$。重命名颜色，使得$c'(w) = k$。没有副本$u_i$具有颜色$k$，因为所有副本都与$w$相邻。定义$G$的一个着色$c''$：若$c'(v_i) = k$，令$c''(v_i) = c'(u_i)$；否则令$c''(v_i) = c'(v_i)$。那么$c''$只使用颜色$1, \dots, k - 1$。我们证明$c''$是正常的。设$v_i v_j$是$G$的一条边。如果它的两个端点在$c'$下的颜色都不是$k$，那么$c''$在两个端点处都与$c'$一致。两个端点不可能都是颜色$k$，因为$c'$是正常的。如果$c'(v_i) = k$且$c'(v_j) \ne k$，那么$c''(v_i) = c'(u_i)$和$c''(v_j) = c'(v_j)$，而它们不同，因为$u_i v_j$是$M(G)$的一条边。所以$G$有一个用$k - 1$种颜色的正常着色，这与$k = \chi(G)$矛盾。因此$\chi(M(G)) = k + 1$。

对于团，图$M(G)$包含$G$，所以$\omega(M(G)) \ge \omega(G)$。设$K$是$M(G)$的一个团。若$w \in K$，则$K$的其他顶点都是副本，两两不相邻，所以$\lvert K \rvert \le 2 \le \omega(G)$。若$w \notin K$，则$K$中至多包含一个副本$u_i$。若包含一个，则$v_i \notin K$，因为$u_i v_i$不是边，且$K$的其他顶点都是$v_i$的邻居。将$u_i$替换为$v_i$。结果得到$G$的一个大小相同的团。在所有情况下$\lvert K \rvert \le \omega(G)$。
:::

::: corollary cor:vcol-triangle-free (不含三角形的图与多种颜色) {lean="none: rests on Mycielski's theorem"}
对每个$k \ge 2$，都存在一个不含三角形的图，其色数为$k$。
:::

::: proof
从$K_2$开始，它满足$\chi = 2$且不含三角形，然后反复应用$M$。由@thm:vcol-mycielski知，经过$k - 2$步可得到一个不含三角形的图，满足$\chi = k$。
:::

第一步得到$M(K_2) = C_5$。第二步得到$M(C_5)$，即@fig:vcol-opening所示的**Grötzsch 图**，它有 11 个顶点和 20 条边。它是最小的不含三角形的图，满足$\chi = 4$；这一点我们不证明。一般情况下，该构造给出$3 \cdot 2^{k-2} - 1$个顶点，此时$\chi = k$。`examples/D3/coloring`中的检验会在随机小图和 Grötzsch 图上检查@thm:vcol-mycielski。

从$M(C_5)$开始，Mycielski 图的围长都是 4。在$M(C_5)$中，顶点$v_1, v_2, v_3, u_2$构成一个长度为 4 的圈，因为$u_2$与$v_1$和$v_3$相邻，且以后的每个图都包含前一个图。该构造避免了三角形，但没有避免 4-圈。A. A. Zykov 早在六年前就找到了另一种构造[@zykov1949]。

::: theorem thm:vcol-zykov (Zykov 构造) {lean="none: the proof for the chromatic number of the construction is long"}
设$H_1, \dots, H_k$为互不相交的不含三角形的图，满足$\chi(H_i) = i$。对每种顶点选择$x_1 \in H_1, \dots, x_k \in H_k$，添加一个新顶点，使它和$x_1, \dots, x_k$相邻。所得图不含三角形，其色数为$k + 1$。
:::

证明见@exr:vcol-zykov。两种构造都会产生长度为 4 的短圈。为了一次性去掉所有短圈，下一节使用随机方法，而不是构造。

::: check chk:vcol-mycielski
1. 画出$M(K_2)$，并验证它是$C_5$。
2. $M(K_1)$是什么？为什么@thm:vcol-mycielski要假设$G$有边？
3. $M(M(C_5))$有多少个顶点和边？
:::
