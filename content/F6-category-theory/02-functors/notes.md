---
title: 补充阅读
---

## 历史

埃伦伯格与麦克莱恩1945年的论文名为《自然等价的一般理论》[@eilenbergmaclane1945]。该文讨论的是自然变换，范畴与函子作为表述这一概念所需的工具而出现。他们的第一个例子是@thm:fnt-double-dual和@exr:fnt-character-dual：有限维空间与其双对偶空间，有限阿贝尔群与其特征群的特征群。这些对象以无需选择的方式相互同构，而一个空间与其对偶空间的同构则必须在选定基之后才能实现。他们还定义了从一个范畴到另一个范畴的函子的范畴，其中自然变换作为其态射出现。

1945年，反变函子是分别从共变函子定义的。该论文已引入对偶范畴，并指出反变函子是作用在对偶范畴上的共变函子，如@def:fnt-contravariant所示。@thm:fnt-bifunctor中的同态函子以及两个变量的函子也出现在第一篇论文中。代数拓扑中的张量积和同态群是埃利恩伯格与麦克莱恩所需的例子。自然变换与函子复合的规则，以及@thm:fnt-interchange中的交换律，随后几年成为标准工具。麦克莱恩的著作[@maclane1998]是这一内容的经典叙述。

## 它去了哪里

第三章探讨何时一个函子能使两个范畴在自然同构的意义下等价。函子$\mathrm{Mat}_K \to \mathsf{Vect}_K$是@prop:fnt-mat-vect的第一个例子：它是满射且忠实的，但不是范畴的同构，而第三章证明它是等价函子。第四章研究@def:fnt-hom-functors的同态函子，并证明Yoneda引理，该引理描述了从同态函子出发的自然变换。预层函子范畴$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$是该章的研究背景。第五章将极限定义为从一个小范畴出发的函子的自然锥，图示如@ex:fnt-diagrams所示。第六章定义了伴随函子，例如@sec:fnt-functors中的自由函子和遗忘函子。第十三章再次回到范畴、函子和自然变换构成的2-范畴。

包`functors`检查有限范畴间函子的法则，计算自然变换，并判断一个函子是否为满射或忠实的。后几章将其用于可表函子、有限范畴的极限与伴随。

在 Mathlib [@mathlib2026] 中，函子是 `CategoryTheory.Functor`，记作 `C ⥤ D`，具有 `F.obj` 和 `F.map`，以及满足 `Functor.map_id` 和 `Functor.map_comp` 的法则。自然变换是 `CategoryTheory.NatTrans`，是函子范畴 `CategoryTheory.Functor.category` 中的态射 `F ⟶ G`，满足法则 `NatTrans.naturality`。自然同构是函子范畴中的同构 `F ≅ G`，且 `NatIso.ofComponents` 通过分量构造它，如 @thm:fnt-componentwise-iso 所示。水平复合是 `NatTrans.hcomp`，交换法则为 `NatTrans.exchange`。忠实函子和满函子是类别 `Functor.Faithful` 和 `Functor.Full`，而 `Functor.FullyFaithful` 是提供同构集上逆映射的结构。具体范畴是 `CategoryTheory.ConcreteCategory`，遗忘函子是 `CategoryTheory.forget`，@ex:fnt-hom-bifunctor 的同态双函子是 `Functor.hom`，小范畴的范畴是 `CategoryTheory.Cat`。单体的范畴 $\mathsf{B}M$ 是 `CategoryTheory.SingleObj`，群作用的范畴是 `Action`。空间到其二重对偶的自然映射是 `Module.Dual.eval`，而在有限维情况下它是同构 `Module.evalEquiv`。

## 其他书籍

[@maclane1998, 第一章和第二章] 定义了函子和自然变换，介绍了范畴的范畴以及函子范畴，并提供了代数和拓扑中的许多例子。[@riehl2016, 第一章] 内容相同，但提供了更多例子，并详细阐述了双重对偶及其他自然性的例子。[@leinster2014, 第一章] 是三者中最温和的，包含大量关于函子和自然性的简短练习题。
