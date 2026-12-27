---
title: 补充阅读
---

## 历史

冯·诺依曼于 1929 年证明，可逆矩阵的闭群是解析流形 [@vonneumann1929]。卡坦 1930 年的综述中给出了任意李群的闭子群的该定理 [@cartan1930]。Chevalley 1946 年的著作把李群作为流形进行整体处理 [@chevalley1946]。

Stiefel 于 1935 年研究了流形上的方向场系统 [@stiefel1935]，标架流形以他的名字命名。Hurewicz 在同一年研究了各维度的同伦群 [@hurewicz1935]。正合序列@thm:gsub-exact-sequence是这些群的一个更长序列的末端。Steenrod 写了第一本关于纤维丛的书 [@steenrod1951]。

Montgomery 和 Samelson 研究了可迁作用于球面的群 [@montgomerysamelson1943]。问题@exr:gsub-sphere-groups正源于此。Higham 通过缩放矩阵，使牛顿迭代法计算极因子变得快速，并研究了其稳定性 [@higham1986]。

## 一个我们不证明的定理

若李群的一个子群能由只要求连续的弧连通，则它是李子群。Yamabe 在一篇两页的注记中证明了这一点 [@yamabe1950]。关于光滑弧的情况见@exr:gsub-arcwise。

## 其他书籍

[@lee2013, Chapters 7, 20 and 21] 讨论了闭子群、商和轨道。[@broeckertomdieck1985, Chapter I] 包含紧群的齐性空间。[@hall2015] 证明了矩阵群的闭子群定理，[@knapp2023] 的内容远超本章。

Mathlib 对开子群有`Subgroup.isOpen_of_mem_nhds`，对拓扑群$G/N$有`QuotientGroup.instIsTopologicalGroup`[@mathlib2026]。
