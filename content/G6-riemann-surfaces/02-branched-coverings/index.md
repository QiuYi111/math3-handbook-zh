---
title: 分支覆盖与黎曼-赫尔维茨公式
---

在每个点附近，由局部标准型@thm:rsurf-local-normal-form，非恒等的全纯映射在黎曼面上形如$z \mapsto z^k$，其中$k \ge 1$。在$k = 1$处，该映射是局部同胚。在$k \ge 2$处，覆盖一个小去心圆盘的$k$个叶在一个点处汇合（@fig:brc-opening）。在紧致面上，满足$k \ge 2$的点只有有限个，因此除有限多个点外，该映射是覆叠映射。本章把G5中的覆叠空间用于这类映射。主要结果是黎曼–赫尔维茨公式：它通过把一个曲面映射到更简单的曲面上，来计算前者的亏格。

::: figure fig:brc-opening {fig=g6-brc-opening width=0.62}
地图$z \mapsto z^3$靠近$0$。左侧，圆盘$|z| < 1$被分成三个角度为$2 \pi / 3$的扇形；右侧，每个扇形被映射到整个圆盘$|w| < 1$减去一条射线。点$w \ne 0$有三个原像，分别位于每个扇形中，当$w = 0$时，它们汇聚于$0$。围绕$w = 0$的小闭合曲线提升为弧段，这些弧段将每个原像带到下一个原像。
:::

第2.1至2.3节建立映射的次数和单值化。第2.4节证明该公式，并将其应用于超椭圆曲面。第2.5节构造代数函数的曲面，并求出光滑平面曲线的亏格；第2.6节根据给定的单值化构造曲面。第2.7节用一个有限群对曲面取商，第2.8节把本章与F6联系起来。

## 目标

学完本章后，你可以：

- 计算全纯映射的重数和次数；
- 通过手工方式，并使用Go包`monodromy`，用分支点周围的单值化置换来描述一个分支覆盖；
- 证明黎曼–赫尔维茨公式，并用它计算$y^2 = h(x)$的亏格、费马曲线的亏格以及每条光滑平面曲线的亏格；
- 构造代数函数的紧黎曼面，以及$\mathbb{P}^1$的具有给定单值化的分支覆盖；
- 用一个有限自同构群对曲面取商，并证明亏格为$g \ge 2$的曲面至多有$84(g - 1)$个自同构。

## 预备知识

从第一章中，你需要黎曼面（@def:rsurf-riemann-surface）、全纯映射（@def:rsurf-holomorphic-map、@thm:rsurf-local-normal-form）、贯穿全书使用的曲面（@thm:rsurf-projective-curve）以及亏格（@def:rsurf-genus）。从G5中，你需要覆叠空间：提升（@thm:covr-homotopy-lifting、@cor:covr-path-lifting、@cor:covr-simply-connected-lift）、对纤维的作用以及叶的置换（@lem:covr-sheets-constant、@cor:covr-permutations），还有分类（@thm:covr-classification）。从G5中，你还需要CW复形和覆叠的欧拉示性数（@thm:cell-euler-invariance、@prop:cell-covering-euler）；从G4中，你需要光滑曲面的三角剖分（@thm:pou-triangulation）。从N5中，你需要全纯函数的局部形式（@thm:argp-local-form）、函数$\wp$（@def:ell-wp、@prop:ell-distinct-roots）以及解析延拓（@def:gz-continuation-path、@thm:gz-monodromy）。从G1中，你需要轨道空间（@def:spq-orbit-space）。
