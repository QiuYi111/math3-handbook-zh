---
title: 补充阅读
---

## 历史

1961年局部上同调讨论班之后，格罗滕迪克希望为所有概形建立对偶理论，但当时还没有相应的同调代数。他的学生维尔德尔在1963年用导出范畴与三角范畴提供了它[@weibel1999]。完整的博士论文很久以后才印出[@verdier1996]。格罗滕迪克为哈茨霍恩1963年和1964年在哈佛办的讨论班写过对偶性笔记。该讨论班讲义[@hartshorne1966]成为理解导出范畴的常用入门材料。在1966年和1967年的代数几何讨论班上，格罗滕迪克用完美复形表达了一般的黎曼—罗赫定理[@weibel1999]。

1978年，Bernstein、Gelfand 和 Gelfand 发现，两个不同的分次模范畴有相同的导出范畴，可见心范畴不由导出范畴决定。这在当时令人惊讶[@weibel1999]。@def:dcat-t-structure中的 t-结构源于 Beilinson、Bernstein 和 Deligne 关于反常层的工作[@beilinsonbernsteindeligne1982]。

长期以来，多数作者使用一侧有界的复形，因为他们的分辨是已知的。1988年，Spaltenstein 用 K-内射复形解决了无界情形，他称这个定义来自 J. Bernstein [@spaltenstein1988]。Bökstedt 和 Neeman 把拓扑学中的映射望远镜搬到任何有可数直和的三角范畴中，这就是我们对@thm:dcat-unbounded的证明[@bokstedtneeman1993]。他们写道，直到自己的文章已经打好，才听说 Spaltenstein 的工作。

## 它去了哪里

第13章把函子延拓到导出范畴。它用@thm:dcat-injectives和@thm:dcat-unbounded定义$\mathbf{R}F$和$\mathbf{L}F$，并问两个环何时有相同的导出范畴。@thm:dcat-perfect中的完美复形是回答这个问题的工具。

计划中的分卷 G14（概形的上同调）使用概形上层模范畴的导出范畴。

Mathlib [@mathlib2026] 对任意阿贝尔范畴，把`DerivedCategory`定义为复形在拟同构处取局部化。它还把$\operatorname{Ext}$定义为平移之间的态射群，因此@thm:dcat-ext与定义很接近。K-内射复形是类`CochainComplex.IsKInjective`，而 t-结构是`CategoryTheory.Triangulated.TStructure`。

## 其他书籍

[@gelfandmanin2003] 以导出范畴为中心，并带证明地讨论 t-结构。[@weibel1994] 涵盖有界情形，并在最后一章讨论模的无界情形。[@kashiwaraschapira2006] 用格罗滕迪克范畴工作，并在其中证明 K-内射分辨的存在。[@verdier1996] 仍是完整阅读构造的好去处。
