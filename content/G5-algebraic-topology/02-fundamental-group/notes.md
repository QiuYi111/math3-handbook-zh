---
title: 补充阅读
---

## 历史

庞加莱在1895年《Analysis situs》第12节中定义了基本群[@poincare1895]。他从多值函数出发，例如$\log z$和$\sqrt{z}$，这些函数的值在点绕闭曲线一周时会改变；@exr:fgrp-poincare体现了他的这一思想。他用基本群来区分贝蒂数相同但不同的流形。在1904年的第五补遗[@poincare1904]中，他构造了一个三维流形，它的同调与球面相同，但基本群不是平凡的。随后他提出：闭的三维流形若有平凡的基本群，是否必为球面？这就是庞加莱猜想。

布劳威尔1911年关于流形映射的论文[@brouwer1911]定义了同维流形之间映射的度，并证明它在同伦下不变。他借此证明了各维球上的不动点定理；@thm:fgrp-brouwer是二维的情形。博苏克在1933年证明：奇映射$S^n \to \mathbb{R}^n$有零点，并证明@exr:fgrp-borsuk-antipodes的闭覆盖定理[@borsuk1933]。在该论文中，他把这个问题归功于乌拉姆，因此@thm:fgrp-borsuk-ulam-two带两人的名字。胡列维奇在1935年定义了所有维度的同伦群[@hurewicz1935]；基本群是其中的第一个。马西的书[@massey1991]是一门入门课程，先讲曲面、基本群和覆盖空间，再讲同调，正是本卷的顺序。

## 它去了哪里

第三章用 Seifert–van Kampen 定理计算由较简单空间粘合而成的空间的基本群。它证明八字形的两条环路$a$和$b$不可交换，并计算图、曲面和三叶结补集的基本群。第四章把@sec:fgrp-circle中圆周上的直线发展成覆盖空间理论，并证明当$n \ge 2$时，$\pi_1(\mathbb{R}P^n) \cong \mathbb{Z}/2$成立。第七章用同调代替$\pi_1$，在所有维度上证明@sec:fgrp-applications中的定理。

本章解决前几卷中未加证明的命题。G1 第7章指出$S^1$不是$D^2$的收缩；G1 第4章和 N3 第6章指出$\mathbb{R}^2$与$\mathbb{R}^3$不同胚（@cor:fgrp-no-retraction，@cor:fgrp-plane-not-space）。G1 第4章和 N3 第6章给出了本章开头的路径和路径连通空间，N3 第4章给出了@prop:fgrp-homotopy-lifting的证明所用的勒贝格数。在G1 第12章中，@prop:fsp-homotopy-paths把同伦看作映射空间中的路径，因此环路的路径同伦是环路空间中的路径。N2 第12章用线积分定义曲线的绕数，第2.7节证明它就是度数。

在 Mathlib [@mathlib2026] 中，两端固定的道路同伦是`Path.Homotopy`，而道路同伦的道路是`Path.Homotopic`（@def:fgrp-path-homotopy）。基本群是`FundamentalGroup`，基本广群是`FundamentalGroupoid`（@def:fgrp-fundamental-group）。@thm:fgrp-basepoint的基点变换是`FundamentalGroup.fundamentalGroupMulEquivOfPath`。诱导同态是`FundamentalGroup.map`（@def:fgrp-induced）。@thm:fgrp-homotopy-invariance的两部分`FundamentalGroupoidFunctor.homotopicMapsNatIso`和`FundamentalGroupoidFunctor.equivOfHomotopyEquiv`是对基本广群陈述的。@prop:fgrp-product是`FundamentalGroupoidFunctor.prodIso`。单连通空间是`SimplyConnectedSpace`，而`simply_connected_iff_loops_nullhomotopic`是@def:fgrp-simply-connected关于圈的形式。圆周是`AddCircle p`，即直线模$p$。圈的次数是`AddCircle.windingNumber`（@def:fgrp-loop-degree），而@thm:fgrp-circle是`AddCircle.windingNumberIso`，@exr:fgrp-lean-circle用它。我们没有在 Mathlib 中找到@thm:fgrp-brouwer、@thm:fgrp-borsuk-ulam-two或@prop:fgrp-sphere；它们是新的。

## 其他书籍

哈彻[@hatcher2002，第1.1节]涵盖了第2.2节到第2.6节的大部分内容，用提升法给出了$\pi_1(S^1) \cong \mathbb{Z}$的同样证明，并介绍了球面$S^2$上的博苏克-乌拉姆定理。芒克勒斯[@munkres2000，第9章]更详细地讲了同样的内容，包括代数基本定理和球面上的定理。马西[@massey1991，第2章]定义了基本群并计算了$\pi_1(S^1)$，第5章一般地讨论覆盖空间。富尔顿[@fulton1995]的顺序相反。他从平面上的路径积分和绕数出发，与 N2 相同。他用绕数证明了代数基本定理、不动点定理和对径点定理。覆盖空间和基本群直到后面的部分才出现。第2.7节是这两种顺序之间的桥梁。
