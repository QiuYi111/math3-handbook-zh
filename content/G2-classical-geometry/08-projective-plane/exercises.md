---
title: 练习
---

::: exercise exr:rpp-join-example {level=1}
求$\mathbf{P}^2(\mathbb{R})$中过点$[1 : 2 : 1]$和$[0 : 1 : 3]$的直线。它与无穷远直线$z = 0$在哪里相交？
:::

::: exercise exr:rpp-infinity-example {level=1}
求$\mathbb{R}^2$中直线$y = 2x + 1$的无穷远点。$\mathbb{R}^2$中哪些其他直线也经过该点？
:::

::: exercise exr:rpp-f5-count {level=1}
$\mathbf{P}^2(\mathbb{F}_5)$有多少个点和直线？每条直线有多少个点，其中有多少个点在直线$z = 0$上？
:::

::: exercise exr:rpp-dual-pappus {level=2}
说出@thm:rpp-pappus的对偶。画出$\mathbb{R}^2$中对偶配置的图示。
:::

::: exercise exr:rpp-order-two {level=2}
证明每个阶为$2$的射影平面都与芬诺平面同构。去掉一条直线，并使用@thm:rpp-affine-completion以及第一章中阶为$2$的仿射平面。
:::

::: exercise exr:rpp-affine-minus-line {level=2}
证明@thm:rpp-affine-completion的第2部分。首先说明，移除后两条直线$m, m' \ne \ell$平行当且仅当它们相交于$\ell$。
:::

::: exercise exr:rpp-desargues-special {level=2}
在$\mathbf{P}^2(\mathbb{R})$的图表$z = 1$中，设$O = (0, 0)$、$A = (1, 0)$、$B = (0, 1)$、$C = (1, 1)$，以及$A' = (2, 0)$、$B' = (0, 3)$、$C' = (2, 2)$。验证三角形是否从$O$透视。求出@thm:rpp-desargues中的点$P$、$Q$、$R$，并找出过这三个点的直线。
:::

::: exercise exr:rpp-f7-pappus {level=2 compute=true}
使用包 examples/G2/projective 列出$\mathbf{P}^2(\mathbb{F}_7)$中的$57$条直线及线上的点。选取两条直线，每条直线上取三个点，计算@thm:rpp-pappus中的三个点$C_{ij}$，并检验它们共线。然后统计所有直线对上的配置数量。
:::

::: exercise exr:rpp-desargues-lift {level=3}
由@prop:rpp-desargues-space证明@thm:rpp-desargues。将$\mathbf{P}^2(F)$视为$\mathbf{P}^3(F)$中的平面$w = 0$。选取一个不在该平面上的点$S$，以及直线$SB$上不同于$S$和$B$的点$B''$。证明直线$OB''$与直线$SB'$相交于点$B'''$。对三角形$AB''C$和$A'B'''C'$应用该命题，再从$S$投影回该平面。
:::

::: exercise exr:rpp-moulton-fails {level=3}
在@ex:rpp-moulton-plane的莫尔顿平面中，设$O = (-2, 1)$、$A = (-2, 2)$、$B = (0, 5)$、$C = (1, 3)$以及$A' = (-2, 4)$、$B' = (2, 9)$、$C' = (\frac{5}{2}, 4)$。证明这些三角形在莫尔顿平面中关于点$O$透视。求出$P$、$Q$和$R$，并证明它们不在同一条莫尔顿直线上。
:::

::: exercise exr:rpp-counting-axioms {level=3}
设 $n \ge 2$。一个有限的射影结构有 $n^2 + n + 1$个点，每条直线包含 $n + 1$个点，每个点位于 $n + 1$条直线上，且任意两个不同的点恰在一条直线上。证明：任意两条不同的直线恰有一个交点。
:::

::: exercise exr:rpp-fano-axiom {level=3}
完全四边形有四个顶点和六条边。它的三个对角点是相对两边的交点：$AB \cap CD$、$AC \cap BD$、$AD \cap BC$。对于$\mathbf{P}^2(F)$中以$[1 : 0 : 0]$、$[0 : 1 : 0]$、$[0 : 0 : 1]$、$[1 : 1 : 1]$为顶点的四边形，证明其对角点共线当且仅当$1 + 1 = 0$在$F$中成立。检验@fig:rpp-fano中$F = \mathbb{F}_2$的情形。
:::

::: exercise exr:rpp-desargues-space-converse {level=4 source=field1987}
德萨格首先在空间中研究这个问题。设$ABC$和$A'B'C'$是位于$\mathbf{P}^3(F)$中两个不同平面内的三角形，其中$A \ne A'$、$B \ne B'$、$C \ne C'$。假设$AB$和$A'B'$相交，$AC$和$A'C'$相交，且$BC$和$B'C'$相交。证明直线$AA'$、$BB'$、$CC'$共点。
:::

::: exercise exr:rpp-moulton-affine {level=4 source=moulton1902}
证明莫顿平面是一个仿射平面。证明任意两点恰在一条莫顿线上，且过一条直线外的一点有且仅有一条平行线。将折线在$x$轴上方的斜率定义为其斜率。
:::

::: exercise exr:rpp-bruck-ryser {level=4 source=bruck1949}
列出不是素数幂的数$n \le 30$。其中哪些数被布鲁克和瑞瑟定理排除在射影平面的阶之外？已知阶$10$被排除[@lam1991]，那么哪些数的问题仍未解决？
:::

::: exercise exr:rpp-incidence-matrix {level=4 source=lam1991}
对阶数为$n$的射影平面中的点和线进行编号，从$1$到$N = n^2 + n + 1$。关联矩阵$M$在第$i$行第$j$列的元素为$1$，当点$i$位于直线$j$上；否则为$0$。证明$M M^{T} = nI + J$，其中$J$是全1矩阵。证明$M$在$\mathbb{R}$上可逆。Lam 的研究考察了由$M$的行张成的、在$\mathbb{F}_2$上的码，其中$n = 10$。
:::

## 讨论一下

- 射影平面添加了无法到达的点。无穷远线是关于空间的事实，还是关于空间的图像的事实？基于过原点的直线模型给出的答案是什么？
- 帕普斯定理仅涉及点与直线，却能判断乘法是否可交换。除了这个之外，关于数字的哪些其他事实，可能也能通过点与直线的陈述来发现？
