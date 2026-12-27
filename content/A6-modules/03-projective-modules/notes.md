---
title: 补充阅读
---

## 历史背景

投射模在有名字之前就已经出现在数论中。Steinitz在1911年研究了数域整数环上的有限生成模[@steinitz1911]。他证明：每个无挠的此类模都是理想的直和，并且$I \oplus J \cong R \oplus IJ$，即@thm:proj-steinitz。因此，理想类衡量了这些模离自由模有多远。

自由分解出现得更早。希尔伯特1890年关于代数形式理论的论文[@hilbert1890]证明了基定理和合冲定理。后者指出，多项式环上模的生成元之间的关系本身也有关系，并且对于$n$个变量，这条链至多经过$n$步就停止。

Cartan和Eilenberg在同调代数[@cartaneilenberg1956]中命名了投射模，以提升性质作为定义，并在投射分解上构造了导出函子。Kaplansky在1958年证明了局部环上的投射模是自由模，而且不需要有限生成条件[@kaplansky1958]；@exr:proj-kaplansky是有限生成的情形。

Serre在1955年问：每个有限生成投射模在$k[x_1, \dots, x_n]$上是否都是自由模[@serre1955]。Quillen和Suslin在1976年独立地回答了“是”，并给出了不同的证明[@quillen1976; @suslin1976]。@thm:proj-quillen-suslin陈述了他们的定理。

## 本章内容在后续章节的用处

第6章表明，$\operatorname{Hom}(P, -)$保持正合序列为正合序列，当且仅当$P$是投射模；第7章表明投射模是平坦的：如第5章所述，与它们做张量积保持单射。第12章证明了任意环上的中山引理，这是@exr:proj-kaplansky的工具。A7对每个戴德金环证明了@thm:proj-steinitz，@sec:proj-ideal的理想就在其中；T2把它用于整数环。A10用投射分解定义Ext和Tor函子，证明了@thm:proj-syzygy，并用这种分解的最短长度来度量一个模，即它的投射维数。

在Mathlib [@mathlib2026]中，`Module.Projective R P`是投射模的类。它的定义要求从$P$上的自由模出发的映射有一个截面，这对应于@thm:proj-equivalent中针对单个序列的形式2；`Module.projective_lifting_property`给出了@def:proj-projective的提升性质。`Module.Projective.of_free`是使自由模成为投射模的实例，`Module.Projective.of_split`表明投射模的直和项是投射模，`Module.Projective.iff_split`对应形式3。在主理想整环上，实例`Module.free_of_finite_type_torsion_free'`使有限生成的无挠模成为自由模，其中包含@thm:proj-pid-free。

## 其他参考书

[@lam1999, Chapter 1, Section 2]讨论了投射模，给出许多例子，其中包括戴德金环的理想。[@andersonfuller1992, Chapter 5]给出了@exr:proj-dual-basis中的对偶基引理。[@cartaneilenberg1956, Chapters I and V]在同调代数的框架下介绍了投射模和分解。
