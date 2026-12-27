---
title: 几何作为群
---

本卷每一章都固定了一个点集和该点集上的一个变换群。各项定理都只讨论这些变换保持不变的性质：第2章讨论长度，第5章讨论直线上的比值，第9章讨论交叉比。克莱因将这一习惯提炼为一个定义。

::: definition def:erl-klein-geometry (克莱因几何)
一个**Klein 几何**是一个对$(X, G)$，由集合$X$和在其上作用（@def:act-action）的群$G$构成，且该作用在$X$上是传递的（@def:act-fixed-points）。$X$的元素称为点，图形是$X$的子集。当$F' = g \cdot F$时，两个图形$F$和$F'$全等，其中$g$是$G$中的某个元素。
:::

::: lean def:erl-klein-geometry
:::

由于$G$是一个群，全等是一种等价关系：单位元给出$F = 1 \cdot F$，逆元使$F' = g \cdot F$反转，乘积将两个全等关系连接起来。这些类是$G$在图形集合上的轨道。我们要求$G$能将每个点移动到每个点，使得没有任何点是特殊的。

::: definition def:erl-invariant (不变量)
设$(X, G)$是一个克莱因几何，$\mathcal{F}$是一个由图形或点列组成的集合，使得对每个$\mathcal{F}$中的$F$和$G$中的$g$，都有$g \cdot F$属于$\mathcal{F}$。$\mathcal{F}$上的一个**不变量**是一个从$\mathcal{F}$到某个集合的映射$f$，使得对所有$g$和$F$，都有$f(g \cdot F) = f(F)$。如果$f(F) = f(F')$能推出$F$与$F'$全等，则称它为一个**完全不变量**。如果一个图形性质所定义的、映入$\{\text{true}, \text{false}\}$的映射是一个不变量，则称该性质为不变量。
:::

::: lean def:erl-invariant
:::

一个完全不变量可以对图形进行分类：它在每个轨道上保持不变，但在不同的轨道上取不同的值。

::: example ex:erl-triangles (四种几何中的三角形)
设$\mathcal{F}$为平面内不共线的三点三元组$(A, B, C)$的集合。

1. 对于$\mathrm{E}(2)$，三条边长构成一个完全不变量，依据@cor:ipl-triangles。
2. 对于@def:ipl-similarity中的相似变换，三个角构成完全不变量：当角度相等时，比例为$|A'B'| / |AB|$的相似变换把$ABC$映为边长分别与$A'B'C'$对应的三角形。
3. 对于仿射群$\mathrm{AGL}_2(\mathbb{R})$，任意两个三角形都全等，依据是@thm:afg-maps-basis。在$\mathcal{F}$上的不变量只有常值映射。
4. 对于作用于$\mathbb{RP}^2$的$\mathrm{PGL}_3(\mathbb{R})$，任意两个无三点共线的四点组都全等，依据是@thm:pmap-frame。
:::

群越大，不变量越少。下表汇总了本卷中的几何。每个群都传递地作用在它的集合上：对球面，这一点由@thm:sph-isometries给出；对$\mathbf{H}^2$，则由@lem:hyb-transitive给出。

| 几何 | 点 $X$ | 群 $G$ | 某些不变量 |
| --- | --- | --- | --- |
| 欧几里得 | $\mathbb{R}^2$ | $\mathrm{E}(2)$ | 距离、角度、面积 |
| 相似 | $\mathbb{R}^2$ | $\mathrm{Sim}(2)$ | 角度、两个距离之比 |
| 仿射 | $\mathbb{R}^2$ | $\mathrm{AGL}_2(\mathbb{R})$ | 平行关系、直线上的比、两个面积之比 |
| 射影 | $\mathbb{RP}^2$ | $\mathrm{PGL}_3(\mathbb{R})$ | 关联关系、交叉比 |
| 球面 | $S^2$ | $\mathrm{O}(3)$ | 球面距离、角度、面积 |
| 椭圆 | $\mathbb{RP}^2$ | $\mathrm{O}(3) / \{\pm I\}$ | 椭圆距离、角度 |
| 双曲 | $\mathbf{H}^2$ | $\mathrm{O}^+(2,1)$ | 双曲距离、角度、面积 |

这里$\mathrm{Sim}(2)$是平面的相似变换群。不变量也可以用来区分不同的几何。在三个度量平面中，三角形的内角和都是不变量，因为等距变换保持角度。在$\mathrm{E}^2$中，每个三角形的内角和都是$\pi$；在$S^2$上，内角和大干$\pi$（@thm:sph-girard）；在$\mathbf{H}^2$中，内角和小干$\pi$（@thm:hyb-angle-sum）。@fig:erl-three-geometries展示了这三种情况。

::: figure fig:erl-three-geometries {fig=g2-erl-three-geometries width=1.0}
三个边长分别相等，为$1$、$1$和$1.2$的三角形。左图：在单位球面上，内角和为$3.70 > \pi$。中图：在平面上，内角和为$\pi$。右图：在$\mathbf{H}^2$中，按@sec:erl-cayley-klein的克莱因模型画出，内角和为$2.72 < \pi$。
:::

克莱因于1872年提出这一纲领，作为他申请埃尔朗根大学教职的材料@klein1872，它因此被称为**埃尔朗根纲领**。用本章的话说，他的问题可表述为：给定一个集合和作用于它的群，研究该群保持不变的图形性质。他还提出，通过比较两个几何的群来比较这两种几何。接下来两节遵循这一思路：@sec:erl-hierarchy比较相互包含的群，@sec:erl-homogeneous从群出发重新构建集合$X$。

::: check chk:erl-program
1. 线段的长度是相似几何中的不变量吗？线段的中点是否被仿射变换所保持？
2. 在仿射几何中，圆和椭圆是否全等？在欧几里得几何中呢？
3. 举出一个不变量，用它说明：没有任何$S^2$的等距变换能把内角为$\pi/2$、$\pi/2$、$\pi/2$的三角形映到内角更小的三角形。
:::
