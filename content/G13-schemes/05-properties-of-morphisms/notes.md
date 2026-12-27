---
title: 补充阅读
---

## 历史

兰兰在1955至1956年代数几何研讨会上证明了像的定理@chevalley1955， exposé 7中还包含他意义上的方案的正规化，以及一个构造集在特化下稳定时是闭集的说明。扎里斯基关于birational对应关系的论文@zariski1943提出了@thm:mph-zariski这一名称的来源。格罗滕迪克给出了带有有限呈现态射的一般形式：像的定理@grothendieck1964、展开以及主定理@grothendieck1966，第8节。阿克斯通过有限集合找到了@exr:mph-ax的证明@ax1969。

## 它去了哪里

第六章加入了“分离”和“恰当”这两个概念，并回答了在每次基本变化下，闭集的像是否仍为闭集的问题。第八章通过代数层来描述仿射态射。第十一章再次涉及展开问题，以及纤维上某性质成立的点，并研究了平坦态射的纤维维数。本章所涉及的代数内容分别见第五章A7：积分扩张、第六章的域上的正规化，以及第七章的纤维维数。这些结果在G7的第四章和第十二章中有变种形式。

在Mathlib[@mathlib2026]中，这些性质是`AlgebraicGeometry.IsAffineHom`、`QuasiCompact`、`LocallyOfFiniteType`、`LocallyOfFinitePresentation`、`IsFinite`、`IsIntegralHom`和`LocallyQuasiFinite`，都在同一个命名空间里。Chevalley定理是`AlgebraicGeometry.Scheme.Hom.isConstructible_image`，对象是有限呈现的态射。文件`Normalization.lean`有相对正规化`Scheme.Hom.normalization`。对于$\operatorname{Spec} L \to X$，它是@thm:mph-normalization的概形$X'$。主定理在`ZariskisMainTheorem.lean`中用到它：一个分离的拟有限态射$X \to Y$是到$Y$在$X$中的正规化上的开浸入，后面接一个整态射。我们没有找到正规概形对应的类。

## 其他书籍

Hartshorne在第II章第3节讲了本章的大多数性质，其中许多是习题[@hartshorne1977]。Görtz和Wedhorn在第10章讨论有限性条件和Chevalley定理，在第12章讨论仿射、有限和拟有限态射[@gortzwedhorn2010]。Vakil有一章专讲各类态射，配图很多，并且很早就证明了Chevalley定理[@vakil2025]。Stacks Project汇集了这些陈述，省去了你不需要的那些条件[@stacksproject2026]。
