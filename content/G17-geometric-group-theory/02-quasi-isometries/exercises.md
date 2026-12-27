---
title: 练习
---

::: exercise exr:qiso-sine {level=1}
证明$f(x) = 2x + \sin x$是$\mathbb{R}$的准等距映射。给出满足$C = 0$的常数，以及满足$L = 2$的常数。
:::

::: exercise exr:qiso-square {level=1}
证明$f(x) = x^2$不是$\mathbb{R}$在$\mathbb{R}$中的准等距嵌入。
:::

::: exercise exr:qiso-bounded {level=1}
证明：度量空间是某个点的准等距像，当且仅当它有界。
:::

::: exercise exr:qiso-translations {level=1}
对于哪些$v \in \mathbb{R}^2$，$n \cdot x = x + nv$在平面上对$\mathbb{Z}$的作用是几何的？
:::

::: exercise exr:qiso-composite {level=2}
设$f_1 \colon X \to Y$和$f_2 \colon Y \to Z$是拟等距嵌入，常数分别为$(L_1, C_1)$和$(L_2, C_2)$。证明$f_2 \circ f_1$是拟等距嵌入，其常数就是@eq:qiso-composite的常数。证明若$f_1$和$f_2$是拟等距，则它是拟等距，其常数为$(L_1L_2, L_2C_1 + 2C_2)$。
:::

::: exercise exr:qiso-half-line {level=2}
证明不存在从$\mathbb{R}$到$[0, \infty)$的准等距嵌入。不假设该映射是连续的。
:::

::: exercise exr:qiso-dihedral {level=2}
设$D_\infty$是生成映射$x \mapsto -x$和$x \mapsto 1 - x$的$\mathbb{R}$的等距变换群。用两种方法证明它与$\mathbb{Z}$准等距。
:::

::: exercise exr:qiso-polygon {level=2}
对$n \geq 5$，在$\mathbb{H}^2$中作一个内角和为$2\pi$的正$n$边形。证明其边长$s$和外接圆半径$R$满足$\cosh \frac{s}{2} = \cot \frac{\pi}{n}$和$\cosh R = \cot^2 \frac{\pi}{n}$。对亏格为$3$的曲面计算这两个量。当$n$很大时，$s$会怎样？
:::

::: exercise exr:qiso-heisenberg {level=3}
证明海森堡群$H(\mathbb{Z})$不存在到$\mathbb{Z}^3$的准等距嵌入。比较球内的点数。
:::

::: exercise exr:qiso-tree-plane {level=3}
证明不存在$\mathbb{H}^2$到树$T_3$的准等距嵌入。考察一大圆上两个相对点之间两条弧的像。
:::

::: exercise exr:qiso-tree-cone {level=3}
设$k \geq 3$。弧是某条单射路径的像。证明$\operatorname{Cone}_\omega(T_k)$中任意两点都恰好是某一条弧的两个端点。证明：去掉（$\operatorname{Cone}_\omega(T_k)$）中的任意一点后，所得空间至少有三个路径连通分支。
:::

::: exercise exr:qiso-volume {level=4 source=milnor1968}
设$M$为一个紧致连通的黎曼流形。其万有覆盖$X$带有从$M$提升来的黎曼度量，设$V(s)$为以$x_0 \in X$为中心、半径为$s$的球的体积。设$b(s)$为$\pi_1(M)$中词长不超过$s$的元素个数。证明存在一个常数$A$，使得
$$ b(s) \leq A \, V(As + A) \quad \text{and} \quad V(s) \leq A \, b(As + A) \qquad \text{for all } s \geq 0 . $$
你可以使用每个球在$X$中的体积是有限的这一事实。
:::

::: exercise exr:qiso-orbit-constants {level=2 compute=true}
设$g = 2$。为$n = 5$列出@alg:qiso-octagon，并保留前$5000$个元素。计算@alg:qiso-constants中$(|\gamma|, d(0, \gamma 0))$和$C = 0, 1, 2, 3$的最佳$L$。@eq:qiso-embedding的哪一侧起决定作用？整个群中可能的$L$是什么？
:::

::: exercise exr:qiso-lean-composite {level=2 lean=true}
在Lean中证明@exr:qiso-composite的上界估计：若对所有$x, x'$都有$d(f_1(x), f_1(x')) \leq L_1 d(x, x') + C_1$，并且对$f_2$也有同样的估计，则复合映射以$L_1L_2$和$L_2C_1 + C_2$为常数满足该估计。
:::

## 谈谈它

1. 向一个只熟悉欧几里得平面的朋友解释：为什么$\mathbb{Z}^2$和$\mathbb{R}^2$形状相同，而每个顶点有三条边的树却形状不同。不要用公式。
2. 小项目：用$5$个正方形组成的图形作模板，为指数为$5$的子群的每个元素画一份模板，铺满$\mathbb{Z}^2$。从$\mathbb{Z}^2$到该子群的哪个映射把每个正方形送到对应的副本？求出它的常数，并比较不同的图形。
