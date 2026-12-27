---
title: 补充阅读
---

## 历史

Freudenthal于1931年定义了拓扑空间的端点，并研究了拓扑群的端点[@freudenthal1931]。Hopf在1943年的论文中讨论了作用在空间上的离散群[@hopf1943]。Stallings证明了具有多个端点的群的结构定理，先是针对无扭群[@stallings1968]，后来推广到所有有限生成群[@stallings1971]。

Dunwoody通过嵌套割找到了证明，并将其推广到非凯莱图的图上[@dunwoody1982]。定理@thm:gend-nested的简短证明基于最少交叉数，出自Krön[@kron2010]。它源于他与Dunwoody关于去掉顶点的割的工作。我们在第5.5节和第5.6节中沿用了他的论文，他把引理@lem:gend-finitely-many的简短证明归功于Thomassen和Woess。Krön构造树时使用顶点块，我们使用割类。Wall在1971年曾猜想所有有限生成群都是可接近的[@wall1971]。Dunwoody证明了有限表示群满足这一猜想[@dunwoody1985]，并在一般情形下找到了反例[@dunwoody1993]。

## 它通向哪里

第六章从@thm:gend-structure-tree的树中读出$G$的结构，并证明Stallings定理。第四章有双曲群的边界，它比端点空间更精细。D3讲有限图中的割，D12讲流，G27研究康托尔集。

## 其他书籍

Bridson与Haefliger在[@bridsonhaefliger1999, 第I.8章]中讨论了端点，Löh在[@loh2017, 第8章]中讨论了端点，Druţu与Kapovich在[@drutukapovich2018, 第9章和第20章]中讨论了端点。

Mathlib中有图的端点，记为`SimpleGraph.end`[@mathlib2026]，而`SimpleGraph.nonempty_ends_of_infinite`是@prop:gend-topology的一部分。我们在那里没有找到嵌套割和结构树。
