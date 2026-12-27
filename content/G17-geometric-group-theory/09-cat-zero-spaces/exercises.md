---
title: 练习
---

::: exercise exr:catz-tripod {level=1}
一个三脚架有三条腿 $1, 2, 3$。计算它的三条中线，并与比较三角形的中线进行比较。
:::

::: exercise exr:catz-circle {level=1}
证明周长为$L$的圆不是 CAT(0) 空间。找出$p, x, y$和一个中点$m$，使得@eq:catz-cn不成立。
:::

::: exercise exr:catz-max-norm {level=1}
证明$\mathbb{R}^2$带有距离$\max(|x_1 - y_1|, |x_2 - y_2|)$不是CAT(0)空间。求$(0, 0)$和$(2, 0)$的所有中点。
:::

::: exercise exr:catz-tree-lengths {level=1}
$a, b$上的自由群作用在其 Cayley 图的树上。求$a$、$ab$和$aba^{-1}$的平移长度和轴。
:::

::: exercise exr:catz-convex-subset {level=2}
证明 CAT(0) 空间的凸子集是 CAT(0) 空间。去掉一个开圆盘的平面，以路径长度为距离时，是 CAT(0) 空间吗？
:::

::: exercise exr:catz-limit {level=2}
设$g$是 CAT(0) 空间$X$的等距变换，且$x \in X$。证明$\frac1n d(x, g^nx) \to \ell(g)$。对于$[x, gx]$的中点$m$，比较$m$和$gm$。
:::

::: exercise exr:catz-convex-distance {level=2}
证明@eq:catz-convex。设$C$是 CAT(0) 空间的凸子集。证明到$C$的距离在每条测地线上是凸函数。
:::

::: exercise exr:catz-genus-two {level=2}
将三个正方形沿词$abAP$、$pBqD$和$cdCQ$粘合。证明结果是一个亏格为$2$、只有一个顶点的曲面。亏格为$g \geq 2$的闭曲面由正方形组成，每个顶点处至少相接五个正方形。它最多能有多少个顶点？
:::

::: exercise exr:catz-two-trees {level=3}
设$F$是秩为$2$的自由群，$T$是它的树。证明$F \times F$在$T \times T$上几何地作用。对于经过$T$的顶点$1$的直线$c, c'$，$c \times c'$是一个平坦平面。$F \times F$的子群$\mathbb{Z}^2$何时在它上面作用，且商空间是紧的？
:::

::: exercise exr:catz-central {level=3}
设$z$是CAT(0)群$G$中的一个无穷阶中心元。找出一个同态$\varphi \colon G \to \mathbb{Z}$，满足$\varphi(z) \neq 0$，以及一个有限指数的子群$N \times \langle z \rangle$。为什么这又排除了海森堡群？
:::

::: exercise exr:catz-braids {level=3}
证明@eq:pres-braid-group的辫群$B_3$是$\langle x, y \mid x^2 = y^3 \rangle$。把一条宽度为$1$的带子粘到两个圆上，带子的一边绕第一个圆两周，另一边绕第二个圆三周。证明$B_3$在树与直线的积空间上几何地作用。
:::

::: exercise exr:catz-solvable {level=4 source=gromollwolf1971}
设$S$是CAT(0)群$G$的可解子群。证明$S$是有限生成的，并且含有一个指数有限的阿贝尔子群。先证明：若一个递增子群链中的每个子群都含有指数有限的阿贝尔子群，则这个子群链会终止。
:::

::: exercise exr:catz-random-centre {level=2 compute=true}
从一个有$5000$个顶点的随机树中随机选取$1000$个顶点，并从$\mathbb{H}^2$中半径为$3$的圆盘中随机选取$1000$个点。计算外接圆半径和最大距离的一半。
:::

::: exercise exr:catz-lean-cn {level=2 lean=true}
在 Lean 中证明：在每个实内积向量空间中，@eq:catz-cn是一个等式。
:::

## 讨论

1. 测量员只知道各点之间的距离。他怎样才能知道，他并不生活在球面上？
2. 两只蚂蚁沿着CAT(0)空间中的平行线行走。关于它们之间的空间，它们能说些什么？
