---
title: 补充阅读
---

## 历史

总导出函子与泛性质出自Grothendieck和Verdier对导出范畴的最初定义[@verdier1996]。Brenner和Butler于1980年为有限维代数引入了倾斜函子[@brennerbutler1980]。Happel于1987年把这一课题推进到导出范畴[@happel1987]。Rickard于1989年提出的定理[@rickard1989]是导出范畴的Morita定理。Lunts和Orlov于2010年证明了增强的唯一性[@luntsorlov2010]。

## 后续展望

本章结束了本卷。在代数几何中，函子$\mathbf{R}f_\ast$和$\mathbf{L}f^\ast$在概形上满足第13.5节的投影公式和基变换。那一节的对偶定理指出，$\mathbf{R}f_\ast$有右伴随函子。在表示论中，Broué猜想用导出等价（@exr:tdrf-broue）比较两个有限群的块。

Mathlib [@mathlib2026] 将泛性质表述为`CategoryTheory.Functor.IsRightDerivedFunctor`，针对一个函子以及一族变为可逆的态射。这是@exr:tdrf-lean的主题。

## 其他书籍 {#sec:tdrf-other-books}

Weibel [@weibel1994, 第10章] 用同样的泛性质定义了$\mathbf{R}F$，并给出了复合定理和$\mathbf{R}\operatorname{Hom}$。Gelfand与Manin [@gelfandmanin2003, 第III章] 使用适配类，和我们的做法一样。Kashiwara与Schapira [@kashiwaraschapira2006] 详细讨论了无界复形和层。Keller的综述[@keller2006] 是学习 dg 范畴的很好的后续读物。
