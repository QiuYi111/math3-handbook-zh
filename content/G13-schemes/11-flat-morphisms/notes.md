---
title: 补充阅读
---

## 历史

平坦模出现在塞雷1956年关于代数几何与解析几何的论文中@serre1956。附录用张量积和正合列来定义平坦模。论文还研究了“平坦对”$(A, B)$，其中$B$和$B/A$在$A$上平坦。主要例子是：复代数簇的局部环与全纯函数芽环构成这样的对。

《代数几何原本》建立了平坦态射的几何理论@grothendieck1965。其中定理2.4.6是@thm:flm-open，推论6.1.2是维数公式，定理6.9.1是一般平坦性。命题2.8.1是平坦闭包定理，针对维数为$1$的正规基上的拟凝聚模。

复形@sec:flm-descent得名于阿米茨尔1959年关于单代数和域的上同调群的论文[@amitsur1959]。SGA 1研讨会的第八讲标题为“忠实平坦下降”[@grothendieck1971]。其定理1.1是对拟凝聚层以及所有忠实平坦拟紧态射成立的@thm:flm-descent。该研讨会把伽罗瓦扩张的下降称为“魏尔的伽罗瓦下降”（见推论7.6之前）。

## 延伸阅读

本章对模的内容延续了A6第5章以及A7的第9章和第12章。

在$T$上平坦的$\mathbb{P}^n$的闭子方案族是希尔伯特概形的$T$-点。由@thm:flm-hilbert可知，该概形是不交并，每一部分对应一个希尔伯特多项式（第12章）。在平坦射影族中，纤维的欧拉示性数是常数，这给出了@thm:flm-hilbert的第二个证明，使用上同调。当概形是仿射的，或具有相容的丰沛线丛时，下降理论也适用于概形。射影空间的形式是塞维里-布劳尔簇，它们由一个伽罗瓦上同调群分类。二次曲线$Q$是第一个例子。

在Mathlib [@mathlib2026]中，平坦态射是`AlgebraicGeometry.Flat`，局部环的条件是`AlgebraicGeometry.Flat.iff_flat_stalkMap`，模的相应概念是`Module.FaithfullyFlat`。定理`PrimeSpectrum.isOpenMap_comap_of_hasGoingDown_of_finitePresentation`给出@thm:flm-open，而`AlgebraicGeometry.Smooth.of_smooth_fiberToSpecResidueField`是@thm:flm-smooth的一半。另一半是一个实例。下降数据有一个一般概念，即`CategoryTheory.Pseudofunctor.DescentData`。我们在那里没有找到一般自由性、平坦极限、超出前两个映射的阿米茨尔复形，或向量空间的伽罗瓦下降。

## 其他书籍

哈茨霍恩在第III章第9节讨论平坦态射，包括平坦极限和希尔伯特多项式定理@hartshorne1977。艾森巴德与哈里斯在其第II章给出了许多平坦极限的图示和例子@eisenbudharris2000。代数部分请读艾森巴德《交换代数》第6章和第14章@eisenbud1995。格茨与韦德霍恩在第14章讨论平坦态射与下降@gortzwedhorn2010。瓦基尔有一章讲平坦性，配有很好的习题@vakil2025。
