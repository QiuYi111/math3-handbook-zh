---
title: 补充阅读
---

## 历史

庞加莱1895年的《分析位置》[@poincare1895]开创了代数拓扑，其中有第2章的贝蒂数和基本群——基本群来自闭曲线的变形。布劳威尔1911年关于流形上的映射的论文[@brouwer1911]系统地使用了连续映射族。他定义了映射的度，证明了度在这样的映射族中不变，并用这种方法证明了球的不动点定理。

胡列维茨在1935年定义了所有维数的同伦群[@hurewicz1935]。哈彻的书[@hatcher2002, 第0章]给出了本章所用的@thm:htpy-collapse和@prop:htpy-hep-retract的表述形式。

斯通在1966年证明了有限$T_0$空间是偏序，并证明了去掉现在称为“击点”的点可以决定同伦类型[@stong1966]。他的论文证明了@thm:htpy-stong。同年，麦科德证明了每个有限单纯复形都有有限模型，即它的面空间，并有一个从复形到它的弱同伦等价[@mccord1966]。因此，有限空间尽管有限，却承载着所有有限多面体的同调。巴马克的书[@barmak2011]论述了这两个结果以及后来的理论；后来的理论还研究：通过一种更弱的去掉点的方式，何时有限空间同伦等价于一个更小的空间。

## 后续内容

第2章建立基本群，即同伦类型的第一个不变量，并证明圆周不可收缩。这解决了本章两个未决的问题：$S^1$不是$D^2$的收缩核；圆周字母不可收缩。第3章回到图：@prop:htpy-graph-wedge成为计算基本群的问题；第8字形（figure eight）不具有圆周的同伦类型。第5章建立 CW 复形，并证明 CW 对具有同伦扩张性质。第7.5节计算四点圆的同调，而@exr:htpy-mccord的麦科德定理把@sec:htpy-finite中的有限空间与第6章的单纯复形联系起来。

在 Mathlib [@mathlib2026]中，映射的同伦是`ContinuousMap.Homotopy`，同伦的映射是`ContinuousMap.Homotopic`。相对于一个集合的同伦是`ContinuousMap.HomotopyRel`，而`ContinuousMap.HomotopicRel.equivalence`是@thm:htpy-equivalence-relation的相对形式。同伦等价是`ContinuousMap.HomotopyEquiv`。零伦映射是`ContinuousMap.Nullhomotopic`，可缩空间是`ContractibleSpace`，其中`contractible_iff_id_nullhomotopic`是@exr:htpy-contractible-id。@prop:htpy-convex的直线同伦是`ContinuousMap.Homotopy.affine`，`Convex.contractibleSpace`和`StarConvex.contractibleSpace`说明凸集和星形集是可缩的。Mathlib 中没有空间的变形收缩或映射柱。有限空间是`AlexandrovDiscrete`，其序关系在`Specialization`中，但击点和核心不在 Mathlib 中。

## 其他书籍

哈彻[@hatcher2002, 第0章]涵盖与第1.2节至第1.6节相同的范围，从一开始就使用胞腔复形，并给出了@prop:htpy-hep-retract和@prop:htpy-retract-converse的完整证明。蒙克雷斯[@munkres2000, 第9章]定义了同伦和直线同伦，然后转到基本群。巴马克[@barmak2011, 第1章]是进一步了解有限空间、击点和核心的读物。
