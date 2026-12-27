---
title: 练习
---

::: exercise exr:spcc-triangle {level=1}
当$\Gamma$是三角形时，以及当$\Gamma$由三个没有边的顶点组成时，描述$A_\Gamma$和$S_\Gamma$。两种情况都计算$\chi(S_\Gamma)$。
:::

::: exercise exr:spcc-euler {level=1}
设$\Gamma$是五顶点的圈。计算$S_\Gamma$的欧拉示性数，以及满足$\mathbb{Z}^m \leq A_\Gamma$的最大的$m$。
:::

::: exercise exr:spcc-reduce {level=1}
设$\Gamma$是路径$a, b, c, d$。求$b\,a\,c\,a^{-1}b^{-1}c^{-1}$、$c\,a\,b\,d\,a^{-1}c^{-1}$、$d\,a\,c\,b\,c^{-1}a^{-1}d^{-1}$各自的约化词。其中哪个与单字母词共轭？
:::

::: exercise exr:spcc-corner {level=1}
分别求立方体$[0, 1]^3$本身、它的表面，以及过一个顶点的三个面的并集在该顶点处的链环。哪些链环是旗复形？
:::

::: exercise exr:spcc-abelian {level=2}
证明：$A_\Gamma$是阿贝尔群，当且仅当$\Gamma$中任意两个顶点都相连。
:::

::: exercise exr:spcc-abelianization {level=2}
证明$A_\Gamma$的阿贝尔化是$\mathbb{Z}^{|V|}$。因此，同构的群$A_\Gamma$和$A_{\Gamma'}$对应的图顶点数相同。再证明每个非平凡的$A_\Gamma$都有满同态到$\mathbb{Z}$。
:::

::: exercise exr:spcc-centre {level=2}
证明$A_\Gamma$的中心由与所有其他顶点都相连的顶点生成。设$g$是中心元素，$u$是顶点，比较词$u^kw$和$w\,u^k$，其中$w$是$g$的约化词，且$k$很大。
:::

::: exercise exr:spcc-tree {level=2}
证明：在有限树中，每个超平面都是一个点。设$X$是单连通立方复形，其中每个超平面都是一个点。证明$X$是一棵树。
:::

::: exercise exr:spcc-powers {level=3}
设$u$和$v$是$\Gamma$中两个不相连的顶点，并设$m, n \geq 1$。证明$u^m$和$v^n$生成秩为$2$的自由群$H$，且$H$在$A_\Gamma$中可分离。对哪些$m, n$，$H$在$\langle u, v \rangle$中有有限指数？
:::

::: exercise exr:spcc-free-product {level=3}
证明：$A_\Gamma$是两个非平凡群的自由积，当且仅当$\Gamma$不连通。设$\Gamma$连通且含一条边，考察 Cayley 图中与边$uv$对应的超平面$g\langle u, v \rangle$，并数端点。
:::

::: exercise exr:spcc-retract {level=3}
设$G$是剩余有限的，设$H \leq G$，并设$\rho \colon G \to H$是满足$\rho(h) = h$的同态，对所有$h \in H$成立。证明$H$是可分的。由此推出：对每个满子图$\Delta$，$A_\Delta$在$A_\Gamma$中都是可分的。
:::

::: exercise exr:spcc-coxeter {level=4 source=davisjanuszkiewicz2000}
直角Coxeter群由阶为$2$的生成元以及某些生成元对之间交换的关系给出。证明$A_\Gamma$同构于某个直角Coxeter群的有限指数子群。利用$A_\Gamma$中翻转一个顶点的自同构。
:::

::: exercise exr:spcc-least-index {level=2 compute=true}
设$H = \langle a^2, b \rangle \leq F_2$。对每个长度不超过$5$且不在$H$中的约化词$w$，找出满足$w \notin K$的最小子群$K \geq H$的指数。每个指数出现多少次？
:::

::: exercise exr:spcc-lean-extend {level=2 lean=true}
在Lean中证明：从有限类型的一个子集到该类型的单射可延拓为一个排列。这是@thm:spcc-completion在一个字母情形下的特例。
:::

## 谈谈它

1. 朋友们站成一排，当且仅当两人互相认识时，他们可以交换位置。这与正规形有什么关系？
2. 一张城市地图只画出了部分街道。怎样添加街道，才能使每个交叉口看起来都相同？为什么这样做有助于说明两条路径终止于不同的地方？
