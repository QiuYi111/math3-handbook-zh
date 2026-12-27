---
title: 补充阅读
---

## 历史

黎曼1854年的讲座于1868年发表，赋予了“流形”一词在几何学中的含义[@riemann1868]。他逐步从低维流形构建出一个$n$重扩展流形，并将一个位置化为$n$个数。他没有拓扑概念，也没有对坐标变换的条件（@exr:smf-riemann）。庞加莱1895年的《分析定位》以两种方式描述欧几里得空间中的流形：通过方程与不等式，以及由参数给出的片段，这些片段在重叠处相互拼合[@poincare1895]。第二种方式接近于坐标图册，但这些片段存在于周围的空间中。

在坐标图能够承载维数之前，必须先解决两个问题。布劳威尔于1911年证明，当$m \ne n$[@brouwer1911b]时，$\mathbb{R}^n$的一个开集与$\mathbb{R}^m$的一个开集不互为同胚，因此流形的维数是良定义的。魏尔1913年关于黎曼面的著作首次以邻域一一映射到圆盘、且不包含周围空间的方式定义了流形[@weyl1913]。惠特尼1936年的论文为每一类$C^r$和每一维数给出了本章的定义，并引入了分离条件$(\gamma)$。他证明，每种这样的流形都是欧几里得空间中的子流形[@whitney1936]（@exr:smf-whitney）。格拉斯曼流形在他的脚注中作为例子出现。

## 后续内容

第二章定义了流形之间的光滑映射以及点处的切空间。第三章将流形视为光滑映射的水平集，并由此得到$S^n$和正交群$O(n)$。第四章证明了紧致流形的怀特尼嵌入定理以及萨德定理。第九章通过过渡映射的雅可比行列式的符号，判断本章中哪些流形是定向的，并证明了带边界的流形上的斯托克斯定理。第十二章使$SO(3)$成为一个李群。

## 其他参考书

@lee2013的第1章是本章最接近的来源，包含光滑流形坐标图引理、格拉斯曼流形以及带边界的流形。@tu2011的第2章进展较慢，其中包含大量坐标图中的计算，且将实射影空间作为商空间来处理。

Mathlib 分两层构造流形[@mathlib2026]。一个`ChartedSpace H M`是一个空间$M$，带有由一个模型空间$H$上的坐标图组成的图册`atlas H M`，而`chartAt H p`是$p$处选定的坐标图，并满足`mem_chart_source`和`chart_mem_atlas`。一个`ModelWithCorners`将$H$嵌入一个向量空间，而`IsManifold I n M`通过群胚`contDiffGroupoid`说明过渡映射属于$C^n$类。最大图册是`StructureGroupoid.maximalAtlas`，而`ChartedSpaceCore.toChartedSpace`起到坐标图引理的作用。球面具有实例`EuclideanSpace.instIsManifoldSphere`，带有球极投影坐标图`stereographic'`。乘积具有`prodChartedSpace`和`IsManifold.prod`。边界使用`EuclideanHalfSpace`、`modelWithCornersEuclideanHalfSpace`、`ModelWithCorners.boundary`和`ModelWithCorners.IsInteriorPoint`。Mathlib 从一开始就允许角点，因此@sec:smf-boundary中那个易错例子的正方形在那里是一个带角点的流形。射影空间是`Projectivization`，格拉斯曼流形是`Module.Grassmannian`，二者都是子空间的类型。
