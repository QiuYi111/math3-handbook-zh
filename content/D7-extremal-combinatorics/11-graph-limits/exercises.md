---
title: 练习
---

::: exercise exr:glim-two-blocks {level=1}
设$W$为一个分段常数函数，它有两个长度为$\frac{1}{2}$的区间，取值分别为$w_{11} = 1$、$w_{12} = w_{21} = \frac{1}{2}$和$w_{22} = 0$。求$t(K_2, W)$和$t(K_3, W)$。
:::

::: exercise exr:glim-constant {level=1}
设 $0 \le p \le 1$。求 $t(H, W)$，其中 $W = p$ 为常数，对任意图 $H$ 成立。对于哪些 $H$，该数值对所有 $p$ 均相同？
:::

::: exercise exr:glim-path-c5 {level=1}
设$P$是含两条边的路径。从$P$到圈$C_5$的映射中，有多少个把边映到边？其中有多少个是单射？求$t(P, C_5)$。
:::

::: exercise exr:glim-complete-bipartite {level=1}
当一边的所有顶点都排在另一边之前时，画出$K_{n,n}$对应的图函数。哪个有两个顶点的图有相同的图函数？求$K_2$、$C_4$和$K_3$的密度。
:::

::: exercise exr:glim-cut-l1 {level=2}
1. 证明：对每个有界对称函数$U$，有$\lVert U \rVert_\square \le \lVert U \rVert_1$，且当且仅当$U \ge 0$时取等号。
2. 设$n = 2^k$。矩阵$u$的行和列以长度$k$的0-1向量为名，且$u_{ij} = (-1)^{i \cdot j}$，其中$i \cdot j = i_1 j_1 + \dots + i_k j_k$。设$U$是有$n$个等长块的分段常数函数，取值如上。证明$\lVert U \rVert_1 = 1$和$\lVert U \rVert_\square \le \frac{1}{\sqrt{n}}$。
:::

::: exercise exr:glim-cut-functions {level=2}
1. 设$f$和$g$是定义在$[0, 1]$上的博雷尔函数，取值于$[-1, 1]$。证明对每一个有界对称函数$U$，都有$\big\lvert \int f(x) \, U(x, y) \, g(y) \, dx \, dy \big\rvert \le 4 \lVert U \rVert_\square$。
2. 求$U \ne 0$、$f$和$g$，使等号成立。
:::

::: exercise exr:glim-distance-zero {level=2}
1. 设$U = 1$在$[0, \frac{1}{2}]^2$上且在$[\frac{1}{2}, 1]^2$上，其余地方为$U = 0$。设$W(x, y) = 1$当$x$和$y$的第二位二进制数字相等时成立，否则为$W(x, y) = 0$。证明$\delta_\square(U, W) = 0$，并求出$\lVert U - W \rVert_1$。
2. 设$U(x, y) = xy$，$W(x, y) = \{2x\}\{2y\}$，其中$\{z\}$是$z$的小数部分。证明$\delta_\square(U, W) = 0$，但对每个重排$\varphi$都有$\lVert U - W^\varphi \rVert_\square > 0$。（把$[0, 1]$分成$2n$个等长区间，再重排它们。）
:::

::: exercise exr:glim-stars {level=2}
设$K_{1,r}$为具有$r \ge 1$条边的星形图。

1. 证明 $t(K_{1,r}, W) = \int_0^1 d_W(x)^r \, dx$。
2. 对于$r \ge 2$，证明$t(K_{1,r}, W) = t(K_2, W)^r$当且仅当$d_W$几乎处处为常数。
3. 求图核$W(x, y) = 1$在$x + y \ge 1$上的$t(K_{1,r}, W)$，其余部分为0。
:::

::: exercise exr:glim-c4-equality {level=2}
设$W$是一个图函数，当$p = t(K_2, W)$时$t(C_4, W) = p^4$。证明几乎处处有$W = p$。（利用@eq:glim-four-cycle两步中的等号，计算$U = W - p$对应的$t(C_4, U)$。然后证明$t(C_4, U) = 0$推出$U = 0$。）
:::

::: exercise exr:glim-triangle-fails {level=2}
设$W$为有两个等长块的分段常数函数，块长为$\frac{1}{2}$，两个对角块上取值为$a$，另两个块上取值为$b$，并令$p = \frac{a+b}{2}$。证明$t(K_3, W) = p^3 + \left( \frac{a - b}{2} \right)^3$。对哪些满足$0 < p < 1$的$p$，存在这样的图函数，其边密度为$p$，且三角形密度小于常数$p$？
:::

::: exercise exr:glim-bipartite {level=2}
证明具有Sidorenko性质的图是二部图。同时证明：对每个满足$e(H) \ge 1$的图$H$和每个形如$W(x, y) = \mathbf{1}_S(x) \mathbf{1}_S(y)$的图函数$W$，都有@eq:glim-sidorenko。
:::

::: exercise exr:glim-c6 {level=2}
设$G$是一个有$n$个顶点的图，其邻接矩阵的特征值为$\lambda_1 \ge \dots \ge \lambda_n$（@thm:spectral-real）。

1. 证明 $t(C_6, G) = \frac{1}{n^6} \sum_i \lambda_i^6$ 和 $t(C_4, G) = \frac{1}{n^4} \sum_i \lambda_i^4$。
2. 证明$\lambda_1 \ge n \, t(K_2, G)$，并得出$C_6$具有Sidorenko性质。
3. 证明：对每个图函数$W$，都有$t(C_6, W)^2 \le t(C_4, W)^3$。
:::

::: exercise exr:glim-weak {level=3}
按以下步骤证明@lem:glim-weak。对把$[0, 1]$划分为博雷尔集族（Borel sets）的有限划分$\mathcal{P}$，令$q(\mathcal{P}) = \int W_{\mathcal{P}}^2$。

1. 设$\mathcal{P}'$细化$\mathcal{P}$。证明$q(\mathcal{P}') = q(\mathcal{P}) + \int (W_{\mathcal{P}'} - W_{\mathcal{P}})^2$。
2. 假设对某两个集合$S$和$T$有$\lvert \int_{S \times T} (W - W_{\mathcal{P}}) \rvert > \varepsilon$。用$S$和$T$分别切割$\mathcal{P}$的每一部分。证明$q$的增长大于$\varepsilon^2$。
3. 完成证明。既然@thm:glim-compactness用到了这个引理，为什么不会出现循环论证？
:::

::: exercise exr:glim-not-l1-compact {level=3}
找出图函数$W_1, W_2, \dots$，使得对任何子序列$(W_{n_j})$，都不存在图函数$U$和重排$\varphi_j$满足$\lVert W_{n_j}^{\varphi_j} - U \rVert_1 \to 0$。（利用@exr:glim-cut-l1和只取0、1值的图函数。）
:::

::: exercise exr:glim-disjoint-copies {level=3}
1. 设$kH$是$k \ge 1$个$H$的不交并。证明$kH$具有Sidorenko性质当且仅当$H$具有该性质。
2. 设$H$是一个图，满足$e(H) \ge 1$，并假设存在$c > 0$，使对所有至少有一个顶点的图$G$都有$t(H, G) \ge c \, t(K_2, G)^{e(H)}$。证明$H$具有Sidorenko性质。（对图$G$和$G'$，令$G \times G'$的顶点集为$V(G) \times V(G')$，其中当$uv$和$u'v'$都是边时，$(u, u')$与$(v, v')$相邻。求$t(H, G \times G')$。）
:::

::: exercise exr:glim-growing {level=3}
设 $s > 0$。顶点 $1, 2, 3, \dots$一个接一个地出现，顶点 $j$以概率 $\left( \frac{i}{j} \right)^s$连接到每一个更早出现的顶点 $i < j$，所有选择相互独立。设 $G_n$为前 $n$个顶点构成的图，当 $x, y > 0$时设 $W(x, y) = \left( \frac{\min(x, y)}{\max(x, y)} \right)^s$，其余情况为 0。

1. 证明几乎必然有 $\lVert W_{G_n} - W \rVert_\square \to 0$。（将 $W_{G_n}$ 与 @thm:glim-sampling 的证明中（a）部分的概率阶梯函数进行比较。）
2. 求$t(K_2, G_n)$的极限。对于哪些$s$，其值为$\frac{1}{2}$？当$s \to 0$和$s \to \infty$时，会发生什么？
:::

::: exercise exr:glim-cube {level=4 source=hatami2010}
3-立方体$Q_3$的顶点为$000, 001, \dots, 111$，若两个顶点仅在一个数字上不同，则它们相邻。Hatami 证明了所有超立方体都具有 Sidorenko 性质[@hatami2010]。证明$Q_3$的情形。设$W$是一个满足$p = t(K_2, W) > 0$的图元。设图$R$的顶点为$a, b, c, a', b', c'$，有7条边$ab, bc, a'b', b'c', aa', bb', cc'$：两个共用一条边的正方形。

1. 交换前两个数字的映射是$Q_3$的一个对称性。它固定四个顶点$000, 001, 110, 111$。固定这些点，并证明$t(Q_3, W) = \int_{[0,1]^4} W(x_1, x_2) W(x_3, x_4) \, k(x_1, x_2, x_3, x_4)^2 \, dx$，其中$k$是关于两个变量的积分。
2. 由柯西-施瓦茨不等式推出 $t(Q_3, W) \ge \dfrac{t(R, W)^2}{p^2}$。
3. 同理证明$t(R, W) \ge \dfrac{t(C_4, W)^2}{p}$，并完成证明。
4. 为什么@thm:glim-cfs不适用于$Q_3$？
:::

::: exercise exr:glim-ten-graphs {level=2 compute=true}
使用`examples/D7/limits`中的`Sample`、`Product`和`Density`。从$W(x, y) = xy$中抽取包含100个点的样本$G$，对含 1、2、3 条边的路径分别计算$t(H, G)$，即$K_{1,3}$、$K_3$、$C_4$、$C_5$、$C_6$、$K_4$和$K_{2,3}$。与@eq:glim-product-density比较。大量样本的平均值是否等于极限？
:::

::: exercise exr:glim-lean-walks {level=2 lean=true}
有限图中的*一条边的游走*是一对相邻的有序顶点对，*两条边的游走*是一个三元组$(u, v, w)$，其中$uv$和$vw$都是边。用 Lean 和 Mathlib 证明：对于有$n$个顶点的图，一条边游走数的平方不超过两条边游走数的$n$倍。这如何由@exr:glim-stars推出？
:::

## 谈一谈

- 向朋友解释：为什么一张只由黑白圆点组成的照片看起来是灰色的？这和随机图的极限有什么关系？
- 割距离忽略点的名称。在本章中，若用$\lVert U - W \rVert_\square$代替$\delta_\square(U, W)$，哪些定理会不成立？
- *教一教。* 给每位学生一个 0 到 1 之间的随机数。编号为$x$和$y$的两位学生，若第三个随机数小于$xy$，则互相握手。统计握手和三角形的个数，并与所有学生对数的$\frac{1}{4}$以及所有学生三元组数的$\frac{1}{27}$比较。
- 项目：取一个真实的网络。按顶点的度数排序，在 10 行的网格上画出该网络矩阵的平均值。写下一个接近这幅图像的图元，从中抽样，并比较小图的密度。
