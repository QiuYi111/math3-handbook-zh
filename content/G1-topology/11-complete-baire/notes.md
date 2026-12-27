---
title: 补充阅读
---

## 历史

贝尔在1899年的博士论文中证明了$\mathbb{R}^n$中的范畴定理，并用它表明：连续函数的逐点极限在稠密集的点处连续[@baire1899]。1924年，保罗·亚历山大罗夫证明了：完备可分度量空间的$G_\delta$子集同胚于一个完备度量空间[@alexandroff1924cr]。费利克斯·豪斯多夫同年用@thm:cplt-open-subset中所用的那类度量，在不需要可分性的情况下证明了同一结果[@hausdorff1924]。

安德烈·魏伊在1937年的一本小册子中定义了均匀空间[@weil1937]。在此之前，柯西序列、一致连续性和完备性只有在有度量时才有意义。“波兰空间”这个名称是为了纪念20世纪20年代和30年代的波兰拓扑学家，其中包括瓦克劳·谢尔宾斯基和卡齐米日·库拉托夫斯基。莱赫·马利格兰达与马尔戈热塔·特雷佩塔认为，这一名称由布尔巴基学派的罗杰·戈德芒于1949年提出，首次见于印刷品是在1958年布尔巴基的《一般拓扑》（*Topologie générale*）中[@maligranda2024]。

## 它去了哪里

描述集合论研究波兰空间中的博雷尔子集和解析子集，其首个工具是@thm:cplt-polish-image：关于所有波兰空间的问题，常常可归结为关于$\mathcal{N}$及其树的问题[@kechris1995]。概率论研究波兰空间上的测度，在那里条件分布表现良好。在泛函分析中，贝尔定理给出巴拿赫空间的开映射定理和闭图像定理，而巴拿赫空间是完备度量空间。拓扑群的均匀结构给出了它的完备化；$p$进数正是通过一种不同于通常的均匀结构来完备化$\mathbb{Q}$。第12章使用紧集上的一致收敛，也就是函数空间上由均匀结构给出的收敛。

## 其他书籍

Munkres在第7章和第8章讨论了完备度量空间和Baire定理 [@munkres2000]。Engelking在第4.3节讨论了完全可度量化的空间，在第8章讨论了一致空间 [@engelking1989]。Kechris的描述集合论著作以Polish空间开篇，即空间 $\mathcal{N}$，以及第3节的定理 [@kechris1995]。在Mathlib中，一致结构是类 `UniformSpace`，其邻域滤子是 `uniformity`，Cauchy滤子是 `Cauchy`，完备性是 `CompleteSpace`。因此，Mathlib中的完备度量空间对其一致结构是完备的。Polish空间是 `PolishSpace`，Baire空间是 `BaireSpace`，第4节的定理是 `BaireSpace.of_t2Space_locallyCompactSpace`，而 @thm:cplt-polish-image是 `PolishSpace.exists_nat_nat_continuous_surjective` [@mathlib2026]。
