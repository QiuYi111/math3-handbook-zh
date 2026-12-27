---
title: 特征值的扰动理论
---

@fig:ept-opening展示了在角上加入一个大小为$10^{-16}$的元素后，一个阶数为16的若尔当块的特征值。特征值0已分裂为16个位于半径为0.1的圆周上的特征值。

::: figure fig:ept-opening {fig=c3-ept-opening width=0.9}
乔丹块$J$阶数为16（黑色），其特征值为0；而$J + E$的16个特征值，其中$E$在角落$(16, 1)$（重音）处仅有一个元素$10^{-16}$。这些特征值位于圆$\lvert z \rvert = 0.1$（虚线）上；计算所得值的模为0至12位数字。
:::

一个计算出的特征值是附近矩阵的确切特征值，因此其准确性属于扰动理论的问题。$A + E$的特征值最多可以偏离$A$的特征值多远？

对于正规矩阵，答案最多为$\lVert E \rVert_2$。对于其他矩阵，这取决于矩阵与正规矩阵之间的距离，我们通过特征值的条件数、偏离正规性的程度以及伪谱来衡量这一距离。厄米矩阵对特征值和不变子空间有明确的界限。

程序位于`examples/C3/pspec/`。

## 目标

学完本章后，你可以：

- 计算一个简单特征值及其左右特征向量，并求其条件数；
- 用 Bauer-Fike 定理和 Henrici 的非正规性偏差来界定 $A + E$的特征值。
- 用韦伊、霍夫曼-维拉恩特及卡托-泰姆佩尔的方法对扰动的厄米矩阵的特征值进行界估；
- 求两个子空间之间的标准角，并用正弦θ定理对不变子空间的旋转进行界值；
- 以三种等价方式定义伪谱，并在网格上计算它们；
- 计算特征值域，并从中以及从伪谱中读取$\lVert A^k \rVert$和$\lVert e^{tA} \rVert$的暂态增长。

## 先决条件

从A2部分你需要了解特征值与特征向量、Schur形式（@thm:spec-schur）、正规矩阵和埃尔米特矩阵、Gershgorin定理（@thm:man-gershgorin）、Bauer-Fike定理（@prop:man-bauer-fike），以及Courant-Fischer和Weyl定理（@thm:man-courant-fischer，@cor:man-weyl）。从C1部分你需要掌握特征值的条件数（@def:evc-eigenvalue-condition，@prop:evc-condition-first-order）以及扰动的若尔当块（@prop:evc-jordan-perturbation）。从A1章节和第五章你需要了解奇异值和谱范数。
