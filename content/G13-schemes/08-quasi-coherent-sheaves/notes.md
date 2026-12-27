---
title: 补充阅读
---

## 历史

一致性源于多复变函数。奥卡[@oka1950]和嘉当[@cartan1950]研究了全纯函数的理想与模，以及从局部关系到每一点附近关系的过渡。嘉当说，奥卡在1948年写论文时并不知道他1944年的论文。嘉当曾阅读过奥卡的手稿，并给出了其定理的更简单证明，以及第二个定理。我们不证明他们的定理。塞尔将相干层引入具有扎里斯基拓扑的代数簇[@serre1955]。在仿射簇上，它们是坐标环上的有限生成模（第49题，定理1）。他在第55题中的定理1是@thm:qcoh-serre的起源，第60题涉及分次模。格罗滕迪克将任意空间上的模层（带有环层）作为阿贝尔范畴使用[@grothendieck1957]。对于任一环的谱，@thm:qcoh-affine是《元素》[@grothendieck1960]中的第1.4.1定理。该书第9.4节讨论了准相干层的推广。定理@exr:qcoh-line-bundles-sum的一个初等证明归功于哈泽温格尔和马丁[@hazewinkelmartin1982]。

## 它去了哪里

第九章研究秩为$1$的局部自由层及其给出的映射到射影空间。第十章将微分化为一个准相干层，第十一章探讨一个层是否在基上是平坦的。A10涉及层的上同调，它衡量全局截面所损失的部分。

在 Mathlib [@mathlib2026] 中，模所对应的层是 `AlgebraicGeometry.tilde`， `tilde.adjunction` 是它与整体截面的伴随。类 `SheafOfModules.IsQuasicoherent` 是 @def:qcoh-quasi-coherent，而 `isQuasicoherent_iff_isIso_fromTildeΓ` 是 @thm:qcoh-affine 的一部分。 @thm:qcoh-closed 的理想在 `AlgebraicGeometry.Scheme.IdealSheafData` 中，每个仿射开集对应一个理想。我们没有在那里找到 @thm:qcoh-constant-rank 或 @thm:qcoh-serre。

## 其他参考书

Hartshorne 在第二章第5节给出了主要结果，许多局部性质作为习题出现[@hartshorne1977]。Görtz 和 Wedhorn 在第七章讨论拟凝聚层，在第十一章讨论相对谱，在第十三章讨论射影概形[@gortzwedhorn2010]。Vakil 用仿射开集上的模来定义拟凝聚层，并给出了许多例子[@vakil2025]。Stacks 项目给出了带环空间上的一般性陈述[@stacksproject2026]。
