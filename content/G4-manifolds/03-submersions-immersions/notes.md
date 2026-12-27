---
title: 补充阅读
---

## 历史

惠特尼1936年的论文用坐标图 [@whitney1936] 给出了本章中流形的定义。它定义了光滑映射的秩，引入了浸入和嵌入，并证明每个光滑 $n$ 维流形都能嵌入 $\mathbb{R}^{2n+1}$，并能浸入 $\mathbb{R}^{2n}$。证明方法是将局部标准型（如 @thm:sie-rank-theorem 中所述）与单位分解结合起来。1944年，惠特尼把嵌入的维数降到 $\mathbb{R}^{2n}$ [@whitney1944]，当 $n \ge 2$ 时把浸入的维数降到 $\mathbb{R}^{2n-1}$ [@whitney1944b]。第二篇论文研究了 @exr:sie-whitney 中的伞面，即曲面映入 $\mathbb{R}^3$ 时无法通过微小改变消除的那个唯一奇点。

秩定理本身更早。在十九世纪，它是关于函数相关的定理：如果 $n$ 个函数的雅可比矩阵在某点附近秩为 $r$，那么其中 $n - r$ 个是其余 $r$ 个的函数。定理 @thm:sie-rank-theorem 的证明第3步就是这个陈述。

霍普夫于1931年发现了映射 $S^3 \to S^2$，用以证明不同维数球面之间的映射可以是本质的 [@hopf1931]。这类映射的不变量是两条纤维的链接数，@exr:sie-hopf 计算了霍普夫映射的链接数。霍普夫映射使 $S^3$ 成为 $S^2$ 上的圆周丛，但它不是乘积：$S^3$ 与 $S^2 \times S^1$ 并不微分同胚。

## 后续去向

第4章证明萨德定理：光滑映射的临界值测度为零，因此几乎所有值都是正则值，且 @thm:sie-regular-level-set 适用于几乎每个水平集。接着证明怀特尼嵌入定理的一个简单形式：每个流形都与某个 $\mathbb{R}^N$ 中的嵌入子流形微分同胚。第6章构造向量丛，其投影是局部形式如 @cor:sie-local-forms 的淹没。第12章证明 @sec:sie-level-sets 中的矩阵群是李群，并以 $I$ 处的切空间（对 $O(n)$ 是反对称矩阵）作为李代数。

## 其他书籍

[@lee2013，第四章和第五章] 是本章最接近的参考资料。它以相同方式证明了秩定理，使用切片坐标处理嵌入子流形和浸入子流形，并给出了八字形和稠密直线的相同例子。[@tu2011，第九章和第十一章] 首先证明了正规水平集定理，之后再证明秩定理，且以许多矩阵群作为例子。[@guillemin1974，第一章] 从一开始就以$\mathbb{R}^N$中的流形为研究对象，因此其所有子流形均为嵌入子流形，并在几页内得出了局部浸入和子浸没定理。其下一章关于横截性的内容，是本章之后的良好延伸。

Mathlib 中有`Manifold.IsImmersionAt`和`Manifold.IsImmersion`，以及`Manifold.IsSubmersionAt`和`Manifold.IsSubmersion`，还有`Manifold.IsSmoothEmbedding`［@mathlib2026］。它的浸入是用@cor:sie-local-forms的局部标准形式定义的：借助坐标图，映射是补集的包含映射，而不是通过单射微分来定义。在有限维情形下，两种定义由@thm:sie-rank-theorem保持一致。正交群是`Matrix.orthogonalGroup`和`Matrix.specialOrthogonalGroup`，球面的光滑结构附带了@exr:sie-lean中的引理`contMDiff_coe_sphere`。截至写作时，Mathlib 中没有霍普夫映射。
