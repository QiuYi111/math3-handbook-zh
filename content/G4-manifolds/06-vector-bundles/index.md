---
title: 向量丛
---

在圆周的每一点上竖立一条实数轴的副本。这些直线填满一个圆柱面，即@fig:vbd-opening的图 (a)。现在让这些直线随着我们绕行而缓慢转动，使得绕行一周后每条直线都上下颠倒。它们填满莫比乌斯带，即图 (b)。在每一点附近，两幅图看上去相同：圆周的一小段弧，弧上每一点上方有一条直线，也就是一条带状区域。区别在于整体。在圆柱面上，高度为$1$的直线绕行一周而不与圆周相交。在莫比乌斯带上，任何绕行一周且与每条直线相交一次的曲线都必须与圆周相交，正如 (b) 中的曲线那样。

::: figure fig:vbd-opening {fig=g4-vbd-opening width=1.0}
(a) 圆柱面$S^1 \times \mathbb{R}$表示为圆周上的一族直线，其中高度为$1$的截面没有零点。(b) 莫比乌斯带，其中直线在我们绕行一周时翻转一次，带有一个与零截面（即中间的圆周）相交的截面。
:::

流形$M$上的向量丛就是这样的族。它在每个点$p$处有一个向量空间$E_p$，这些纤维拼成一个流形$E$，在每个小开集$U$上看起来像乘积$U \times \mathbb{R}^k$。第 2 章的切丛是第一个例子，其中$E_p = T_pM$。余切丛是另一个例子，$\mathbb{R}^3$中曲面的法线族也是。在$\mathbb{R}P^n$上，有一个向量丛，它在一条直线上方的纤维就是这条直线本身。

两个局部乘积通过可逆矩阵（即过渡函数）粘合在一起，这些过渡函数在三重交叠区域上满足一个规则，即余循环条件。反之，每组满足该规则的矩阵族都能粘合成一个丛。当一个丛整体上是乘积$M \times \mathbb{R}^k$时，称它是平凡的。这恰好发生在存在$k$个截面、它们在每一点都构成一组基时。$S^1$、$T^2$和$S^3$的切丛是平凡的，而$S^2$的切丛不是。本章的证明从$TS^2$沿赤道的过渡函数中读出一个数：绕行一周时，矩阵转两圈。

## 目标

学完本章，你能够：

- 用局部平凡化定义光滑向量丛，并辨认$TM$、$T^*M$、莫比乌斯带和典范丛等例子；
- 计算过渡函数，检验余循环条件，并由一个余循环构造丛；
- 借助整体标架判断一个丛是否平凡，并证明$TS^1$、$TT^2$和$TS^3$是平凡的；
- 构造子丛、Whitney 和、对偶丛、张量积、Hom 丛和拉回，并计算它们的过渡函数；
- 描述$\mathbb{R}^n$中子流形的法丛，并证明紧致子流形的管状邻域定理；
- 通过粘合构造$S^2$上的丛，并利用粘合映射的绕数证明$TS^2$不是平凡的；
- 对圆周上的线丛进行分类；
- 检验余循环条件，并用程序计算一个粘合度。

## 预备知识

第 1 章中需要光滑流形和坐标卡引理（@def:smf-smooth-manifold、@thm:smf-chart-lemma）、$S^2$的球极投影坐标卡（@prop:smf-stereographic-transition）、射影空间和格拉斯曼流形（@def:smf-real-projective-space、@def:smf-grassmannian）。第 2 章中需要光滑映射和微分同胚（@def:tgt-smooth-map、@def:tgt-diffeomorphism）、分量变换@eq:tgt-change-components、切丛和余切丛（@def:tgt-tangent-bundle、@def:tgt-cotangent-bundle）以及反函数定理（@thm:tgt-inverse-function）。第 3 章中需要嵌入子流形及其切空间（@def:sie-embedded-submanifold、@prop:sie-tangent-subspace）和正则等值集（@thm:sie-regular-level-set）。第 4 章中需要单位分解（@thm:pou-partition-exists），第 5 章中需要向量场（@def:vff-vector-field）以及与子流形相切的$\mathbb{R}^N$中的向量场（@prop:vff-restriction）。A2 中需要对偶空间和张量积，G1 中需要作为商空间的莫比乌斯带（@fig:spq-mobius），N2 中需要闭合曲线绕一点的绕数。
