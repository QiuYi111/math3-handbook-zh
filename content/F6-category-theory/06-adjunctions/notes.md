---
title: 补充阅读
---

## 历史

Kan 在1958年引入了伴随函子 [@kan1958]。他的主要例子是阿贝尔群的张量积与 Hom，如@exr:adj-kan所示；他还把极限和余极限描述为对角函子的伴随。自由群、自由模和阿贝尔化更早就有，但各有自己的万有性质。Kan 的定义表明它们有同一种形式。

伽罗瓦连接比伴随更早。Ore 在1944年给它们命名，并研究了它们给出的闭包算子和闭元素[@ore1944]。伽罗瓦理论中子群与中间域的对应是第一个例子，而@exr:adj-polarity中关系的极性是一般形式。Birkhoff 在同一时期用极性构造完备格。

Lawvere 论证说，伴随性是数学基础中的一个基本概念[@lawvere1969]。他把量词$\exists$和$\forall$看作代入的左伴随和右伴随，如@exr:adj-lawvere所示；他还用伴随来描述集合论中的概括。Freyd 在关于阿贝尔范畴的书里证明了伴随函子定理[@freyd1964]。他还证明了有些自然范畴没有到$\mathsf{Set}$的忠实函子[@freyd1970]，所以遗忘函子并不总是存在。Mac Lane 的书让伴随成为这门学科的中心概念，并提出口号“伴随函子无处不在”[@maclane1998]。

## 后续内容

第7章证明伴随函子定理：保持极限并满足大小条件的函子有左伴随。它用这种方法构造自由群和@prop:adj-stone-cech的 Stone-Čech 紧化，不用词，也不用立方体。第8章说明每个伴随给出一个单子$G F$，而@sec:adj-galois的闭包算子就是偏序集上的单子。第10章研究使$- \times Y$有右伴随的范畴，如@prop:adj-exponential所示，并研究单子范畴中模的张量-Hom 伴随。第11章把 Kan 扩张定义为沿函子限制的伴随，第12章把预层的层构造为反射。

包`galois`通过@alg:adj-galois和伽罗瓦连接的闭包算子，计算有限偏序集之间单调映射的下伴随与上伴随。它还检验有限范畴之间伴随的三角恒等式。其测试检查了向下取整函数、有限集合间映射的像、$3$个点上的所有拓扑的库拉托夫斯基闭包，以及短词上的自由幺半群伴随。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，一个伴随 `F ⊣ G` 是结构 `CategoryTheory.Adjunction`，其字段为 `unit` 和 `counit`，以及 @def:adj-unit-counit 的三角恒等式 `left_triangle_components` 和 `right_triangle_components`。@def:adj-adjunction 的同态集之间的双射是 `Adjunction.homEquiv`，而 `Adjunction.homEquiv_unit` 和 `Adjunction.homEquiv_counit` 是 @eq:adj-transpose。@thm:adj-unit-counit 的两种构造是 `Adjunction.mkOfHomEquiv` 和 `Adjunction.mkOfUnitCounit`。@thm:adj-unique 是 `Adjunction.leftAdjointUniq`，@prop:adj-compose 是 `Adjunction.comp`，@thm:adj-preserves-limits 是 `Adjunction.rightAdjoint_preservesLimits` 连同 `Adjunction.leftAdjoint_preservesColimits`。自由群伴随是 `GrpCat.adj`，阿贝尔化是 `abelianizeAdj`，@prop:adj-discrete-indiscrete 是 `TopCat.adj₁` 连同 `TopCat.adj₂`。反射子范畴是包含函子的类 `CategoryTheory.Reflective`，而 `compHausToTop.reflective` 是 @prop:adj-stone-cech，其反射为 `topToCompHaus`。伽罗瓦连接是 `GaloisConnection`，且 `GaloisConnection.adjunction` 使其成为预序集之间的伴随。@prop:adj-exponential 的柯里化映射是 `ContinuousMap.curry`。@thm:adj-adjoint-equivalence 是构造 `Equivalence.toAdjunction`，连同 `Equivalence.adjointifyη`；后者把单位替换为满足三角恒等式的单位。

## 其他书籍

[@maclane1998，第 IV 章] 用同态集、单位与余单位以及普遍箭头三种方式定义伴随，并证明了 @thm:adj-adjoint-equivalence 和 @thm:adj-preserves-limits。[@riehl2016，第 4 章] 包含许多例子，并用 Yoneda 引理证明伴随的唯一性，如 @thm:adj-unique 所示。[@leinster2014，第 2 章] 是入门性的介绍，包含本章的自由函子和伽罗瓦连接。
