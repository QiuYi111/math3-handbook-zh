---
title: 补充阅读
---

## 历史

Lovász 和 Szegedy 引入了图元作为密度收敛的图的极限，并证明每个图元都是这样的极限[@lovaszszegedy2006]。空间的紧致性及其与正则性引理的联系是他们下一篇论文的主题[@lovaszszegedy2007]。Borgs、Chayes、Lovász、Sós 和 Vesztergombi 发展了割距离，并证明密度收敛与在割距离下收敛等价，且给出了显式界[@borgs2008]。割范数本身来自 Frieze 和 Kannan 关于矩阵的工作[@friezekannan1999]。拟随机图是这类理论的第一个例子：它们的极限是常数[@chunggrahamwilson1989]。

Sidorenko 用积分语言研究了他关于二部图的不等式[@sidorenko1993]。后来的结果见@sec:glim-status。@thm:glim-cfs的第一个证明是另一种方法，涉及在有限图中的随机选择[@conlonfoxsudakov2010]。用对数的证明是利用熵或 Jensen 不等式的若干证明之一。

## 延伸方向

D18 卷《随机图》从小的子图讲到哈密顿圈。边数少的图，例如有 $n^{3/2}$ 条边的图，在这里的极限都是 0。它们需要别的极限。

## 其他书籍

Lovász 写了该领域的标准著作[@lovasz2012]。其第 7 至 11 章包含图元、割距离、抽样与收敛，并有更一般的陈述和显式常数。Zhao 给出了简要的介绍，并对 Sidorenko 猜想有更多讨论[@zhao2023，第 4 章和第 5 章]。Conlon 和 Fox 的移除引理综述比较了移除引理的证明[@conlonfox2013]。

Mathlib 包含@sec:glim-compactness所需的鞅收敛性：`MeasureTheory.Submartingale.ae_tendsto_limitProcess` 给出了在 $L^1$ 中有界的下鞅的几乎处处极限[@mathlib2026]。就我们所知，Mathlib 中没有图元、割范数和紧致性定理。
