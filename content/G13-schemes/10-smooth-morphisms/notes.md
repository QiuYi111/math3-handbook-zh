---
title: 补充阅读
---

## 历史

Kähler在1953年的一篇长文中定义了代数的微分模[@kahler1953]。据Illusie说，直到Grothendieck广泛使用它之前，这一概念并未引起广泛关注[@illusie2025]。

Zariski在1947年的论文中讨论了抽象代数簇的简单点概念[@zariski1947]。SGA 1研讨会以他的名字命名域上的雅可比准则，并陈述了任意基上的准则（Exposé II，Remark 4.14）[@grothendieck1971]。该研讨会于1960年和1961年举行。它把平展态射定义为平坦且无分支的。它对光滑态射的定义见@thm:smo-etale-local的第2部分，而Exposé III中的定理3.1是提升准则。在研讨会最初的笔记中，光滑态射被称为“简单”。后来放弃了这个词，因为它容易引起混淆，比如与单群混淆。

《Éléments》把提升性质作为定义（17.3.1）[@grothendieck1967]。书中第17.5.2条推论给出了用平坦态射和几何正则纤维表述的形式。数论中的定理@exr:smo-minkowski归功于Minkowski[@minkowski1891]。

## 它去了哪里

第11章证明光滑态射是平坦的。@sec:smo-etale中的平展态射是平展上同调的开集（G19）。$\Omega_{X/S}$的幂以及它们之间的映射$d$给出方案的de Rham上同调。典范层的上同调是Serre对偶的主题。

在Mathlib [@mathlib2026]中，模$\Omega_{B/A}$是`KaehlerDifferential`，而`KaehlerDifferential.exact_mapBaseChange_map`和`KaehlerDifferential.exact_kerCotangentToTensor_mapBaseChange`是@thm:smo-sequences的序列。`Algebra.IsStandardSmooth`是标准形式。概形态射由`AlgebraicGeometry.Smooth`、`AlgebraicGeometry.SmoothOfRelativeDimension`和`AlgebraicGeometry.Etale`表示。我们在那里没有找到概形态射的层$\Omega_{X/S}$、欧拉序列或伴随公式。

## 其他书籍

Hartshorne在第二章第8节讨论微分，在第三章第10节讨论光滑态射，其中光滑包含平坦[@hartshorne1977]。Görtz和Wedhorn像我们一样，在第六章用雅可比矩阵定义光滑态射[@gortzwedhorn2010]。Matsumura的第九章讨论导子[@matsumura1986]。Vakil有一章讲微分，含许多例子[@vakil2025]。Stacks Project有最一般的陈述[@stacksproject2026]。
