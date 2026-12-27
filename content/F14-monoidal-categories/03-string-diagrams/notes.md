---
title: 补充阅读
---

## 历史

1980 年，Kelly 和 Laplaza 描述了在范畴上自由生成的紧致闭范畴[@kellylaplaza1980]。其态射可画成带标签的弧和环。1991 年，Joyal 和 Street 证明了图对于单子范畴是正确的，涉及平面中的曲线和变形[@joyalstreet1991]。他们称这类图为“渐进的”。2022 年，Delpeuch 和 Vicary 把这种移动当作重写规则来研究[@delpeuchvicary2022]。他们还证明了 Joyal–Street 定理的一个更强形式：在变形过程中，图不必始终保持渐进。

## 后续内容

第 4 章用这种方式画出 Hopf 代数的规则。第 5 章中一条弦可以穿过另一条弦。第 6 章弯曲对象的弦，而@prop:strd-adjunction中的折线方程成为对偶对象的定义。

## Mathlib（玛斯利布）

Mathlib[@mathlib2026]用运算符`X ◁ f`和`f ▷ Y`表示层，它们把一条弦放到$f$的左边或右边。两个方框的交换移动是引理`whisker_exchange`。文件`Tactic/Widget/StringDiagram.lean`在证明旁显示目标的图。我们没有在 Mathlib 中找到范畴$\mathcal{D}(\Sigma)$或 Joyal–Street 定理。

## 其他书籍

兰兰的调查[@selinger2010]列出了许多单子范畴的图像语言。他恩和维卡里[@heunenvicary2019]以及科伊克和基西nger[@coeckekissinger2017]通过图像来教授量子理论，他们从下往上阅读这些图像。
