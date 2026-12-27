---
title: 练习
---

::: exercise exr:gend-comb {level=1}
*梳子图*的顶点是$(m, j)$，其中$m, j \geq 0$是整数。边连接$(m, 0)$与$(m + 1, 0)$，以及$(m, j)$与$(m, j + 1)$。求梳子图的所有端。其中哪些是端空间的孤立点？
:::

::: exercise exr:gend-prism {level=1}
用有限个顶点的集合来说明，$\mathbb{Z} \times \mathbb{Z}/5$有两个端点。
:::

::: exercise exr:gend-free-parts {level=1}
设$X$是$F_r$关于含$r \geq 2$个元素的基的卡利图。在移除所有长度不超过$n$的顶点后，$X$有多少个连通分量？对于$F_2$，证明该数量为$4 \cdot 3^n$。若仅移除长度小于$n$的顶点，对于$n \geq 1$，结果是多少？
:::

::: exercise exr:gend-ladder {level=1}
设$A$是梯子的割，梯子是@ex:gend-narrow中$\mathbb{Z} \times \mathbb{Z}/2$的图。证明：若有一根横档在$\partial A$中，则$A$不是窄割。求出所有窄割。
:::

::: exercise exr:gend-finite-normal {level=2}
设$N$是有限生成群$G$的有限正规子群。证明$\operatorname{Ends}(G)$与$\operatorname{Ends}(G/N)$同胚，并且$N$的每个元素都固定$G$的每个端。
:::

::: exercise exr:gend-no-group {level=2}
找出一个有两个端的局部有限图，使得没有群作用在它上面时只有有限多个顶点轨道。
:::

::: exercise exr:gend-torsion {level=2}
证明：一个无穷有限生成群，若每个元素都是有限阶的，则它没有两个端。现在设$G$有两个端。证明：有限阶元素构成子群，当且仅当$G$固定两个端。
:::

::: exercise exr:gend-hyperbolic-plane {level=2}
证明$\mathbb{H}^2$有一个端点。
:::

::: exercise exr:gend-bs {level=3}
证明$BS(1, 2)$有一个端。利用@sec:wmet-gallery中的数对$(k, d)$，以及满足$|k| \leq n$、$|d| \leq n$和$2^nd \in \mathbb{Z}$的数对组成的有限集$Q_n$。
:::

::: exercise exr:gend-free-product {level=3}
设$G_1$和$G_2$为非平凡且不都是阶为$2$的有限生成群。证明$G_1 * G_2$有无穷多个端点。
:::

::: exercise exr:gend-normal {level=3}
设$G$是有限生成群，$N$是它的无穷有限生成正规子群，且指数无穷。证明$G$有一个端。
:::

::: exercise exr:gend-dunwoody {level=4 source=dunwoody1982}
设$X$是连通图，其顶点的度数可以是无穷的。假设存在顶点集$A$，使得$\partial A$有限，并且$A$和$A^*$都含有一条射线。证明存在这样的集合$A$，对$X$的每个自同构$g$，它都与$gA$嵌套。由此推出，数对$\{ gA, gA^* \}$是一棵树的边，$X$的自同构作用在这棵树上。
:::

::: exercise exr:gend-extra-generator {level=2 compute=true}
取$\mathbb{Z}/2 * \mathbb{Z}/3$，生成元为$c$、$u$和$cu$。计算球$B(9)$中每条边在$1$处的窄割。然后求出$k$以及无限图的所有窄割，并给出证明。
:::

::: exercise exr:gend-lean-corners {level=2 lean=true}
在 Lean 中，对有限图的两个顶点集证明@lem:gend-corners中的不等式。
:::

## 谈谈它

1. 不用公式解释：为什么一个群不能恰有三个端，而一个图可以。
2. 一张道路地图上，有些地方很少有道路与一条线交叉。这样的线具有窄割的哪些性质？在有限地图中，哪些性质可能失效？
