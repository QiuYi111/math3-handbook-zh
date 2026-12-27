---
title: Lean 中的概形，以及今后的方向
---

## 在 Mathlib 中

库 Mathlib [@mathlib2026] 把概形定义为局部上是一个环的谱的局部环空间，与第3章一致。函子$h_X$是`CategoryTheory.yoneda.obj X`。概形范畴上的*扎里斯基拓扑*由被视作覆盖的一族态射给出，即`AlgebraicGeometry.Scheme.zariskiTopology`。名为`subcanonical_zariskiTopology`的实例是@prop:fop-sheaf，而@thm:fop-representable是`AlgebraicGeometry.Scheme.LocalRepresentability.isRepresentable`。群概形是$S$-概形范畴中的群对象`CategoryTheory.GrpObj`。对仿射概形来说，这就是一个霍普夫代数。格拉斯曼簇的函子以`Module.Grassmannian.functor`的形式存在，其中用商代替了子空间。该文件仍把“概形表示该函子”这一结论列为尚未完成的工作。

数学家们还将许多更新近的对象形式化了。2020年，Buzzard、Commelin 和 Massot 在 Lean 中定义了完美胚空间 [@buzzardcommelinmassot2020]。2020年12月，Scholze 请求对一个关于液态向量空间（liquid vector spaces）的定理给出形式化证明 [@scholze2022]。Commelin 周围的一个小组在2022年完成了这项工作 [@leanliquid2022]。这个*液态张量实验*需要凝聚集，它们现在已作为`Condensed`进入 Mathlib。

## 四条路

从这里你可以走向哪里？@fig:fop-map显示了四个分卷。

::: figure fig:fop-map {fig=g13-fop-map width=0.95}
从本卷出发的四条路。每个方框标明这条路从 G13 的哪一部分出发。
:::

*概形的上同调（G14）。* 对闭子概形$Z \subseteq X$来说，并非$\mathcal{O}_Z(n)$的每个截面都是$X$上某个截面的限制。上同调群衡量缺失了多少。有了它们，本卷只加陈述的定理就能得到证明，例如希尔伯特多项式的常值性。

*平展上同调（G19）。* @def:fop-sheaf中的层条件使用的覆盖由开子集构成。我们可以改取平展映射作为覆盖，或取忠实平坦且拟紧的映射作为覆盖。概形的函子对它们仍是层，主要一步是第11章中的下降。这种更细的拓扑给出能计数有限域上点的上同调群。

*叠与模空间（G23）。* 亏格为$g$的曲线没有精细模空间。叠把$T$映到族的范畴，而不只是一个集合。

*浓缩数学（X6）。* 这里的测试对象不是环，而是射有限集，即有限集的极限，例如$p$-进整数。*凝聚集*是定义在这些对象上的函子，对由有限多个合起来是满射的映射构成的覆盖而言，它是一个层。于是拓扑空间$X$变成函子$T \mapsto \{\text{continuous maps } T \to X\}$。这些概念你都见过：测试对象、覆盖、层和米田引理。

::: check chk:fop-next
1. 本章中哪条陈述说扎里斯基拓扑是“次典范的”，即每个函子$h_X$都是层？
2. 在 Mathlib 中，格拉斯曼簇的一个点是商。对秩为$r$的直和项$W$，$A^n$的哪个商与之对应？这个商的秩是多少？
3. 设$T$是一个有无穷多个点的射有限集。为什么映射$T \to \mathbb{R}$比一族实数包含更多信息？
:::
