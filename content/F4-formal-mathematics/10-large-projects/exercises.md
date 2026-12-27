---
title: 练习
---

本书中的 Lean 练习使用本书锁定的 Mathlib 版本。本书中的 Go 练习使用第 10.2 节的程序`examples/F4/blueprint`。

::: exercise exr:blue-read-frontier {level=1}
第 10.2 节算术基本定理的蓝图（@fig:blue-frontier）中，节点`def:divides`、`thm:well-ordering`和`def:gcd`已证明，其他节点都未证明。哪些节点就绪？哪些节点在等待，分别等什么？
:::

::: exercise exr:blue-draw-short {level=1}
以 F1 的证明为基础，为欧几里得定理“素数有无穷多个”（@thm:infinitely-many-primes）编写一份蓝图。最多用六个节点。画出它的依赖图，并给出一个拓扑序。
:::

::: exercise exr:blue-colours {level=1}
蓝图中的一个节点在 Lean 中有陈述，但没有证明。它使用了两个节点：一个已证明，另一个在 Lean 中有陈述但没有证明。这个节点处于本章所说的哪种状态？按`leanblueprint`的规则，能否开始证明这个节点？
:::

::: exercise exr:blue-history-order {level=1}
按时间先后排列以下各项，并写出各自使用的证明系统：奇数阶定理、朗道的*《基础》*、液态张量实验、四色定理、Flyspeck、PFR 猜想。每一项取它形式化证明完成的那一年。
:::

::: exercise exr:blue-write-chapter {level=2}
用`leanblueprint`的 LaTeX 形式，写出第 9 章蓝图的三个节点：秩-零度定理（@thm:fla-rank-nullity）、@thm:fla-kernel-injective的判据，以及@cor:fla-injective-iff-surjective（关于算子的推论）。在`\lean`中用 Mathlib 名称`LinearMap.finrank_range_add_finrank_ker`、`LinearMap.ker_eq_bot`和`LinearMap.injective_iff_surjective`。每个证明需要哪些`\uses`？
:::

::: exercise exr:blue-orders {level=2}
蓝图有五个节点 $a, b, c, d, e$。节点 $b$使用 $a$，节点 $c$使用 $a$，节点 $d$使用 $b$和 $c$，节点 $e$不使用任何内容。它有多少个拓扑顺序？列出以 $e$开头的那些顺序。
:::

::: exercise exr:blue-workers-bound {level=2}
一个蓝图有 $n$ 个节点，其最长路有 $L$ 个节点。每个节点需要一名工人做一天。证明若只用 $k$ 名工人，则至少需要 $\max(L, \lceil n/k \rceil)$ 天。用 $n = 94$、$L = 17$ 和 $k = 2$、$4$、$8$ 检验这个界，并与第10.4节PFR图的实际天数比较。
:::

::: exercise exr:blue-eight-days {level=3}
证明：两名工人不能在七天内完成第10.2节算术基本定理的蓝图，尽管它的最长路有七个节点。因此，该程序的八天计划是最优的。
:::

::: exercise exr:blue-leanblueprint-ready {level=2}
在第零天，有人在 Lean 中陈述了算术基本定理蓝图的全部 13 个节点，每个节点都以`sorry`作为证明。按`leanblueprint`的规则，哪些证明可以开始？那么两名工人需要多少天？这为什么与@exr:blue-workers-bound不矛盾？
:::

::: exercise exr:blue-frontier-run {level=2 compute=true}
用`go test`运行`examples/F4/blueprint`的测试。然后编写一个测试：一轮接一轮地证明 PFR 图中所有就绪节点，每轮一次，并打印每轮前沿的大小。一共有多少轮？为什么这个数等于最长路的长度？
:::

::: exercise exr:blue-ready-lean {level=3 lean=true}
形式化关于就绪节点的命题@prop:blue-ready-nodes。取节点类型`α`、表示弧的关系`uses : α → α → Prop`和集合`done : Set α`。定义`Ready uses done b`。证明两个就绪节点不会互相使用。然后证明：若`α`有限、`uses`无环，且存在未完成的节点，则存在就绪节点。用`Relation.TransGen`表述“无环”。
:::

::: exercise exr:blue-two-nodes {level=3 lean=true}
在 Lean 中用整数证明第 10.2 节蓝图中的两个节点。先证`lem:div-coprime-divides`：若`IsCoprime a b`且`a ∣ b * c`，则`a ∣ c`。只用`IsCoprime`的定义。再证关于不可约元`p : ℤ`的欧几里得引理，使用第一个引理和`Irreducible.coprime_iff_not_dvd`。
:::

::: exercise exr:blue-kepler {level=4 source=hales2017}
阅读关于 Flyspeck 的论文的引言 [@hales2017]。1998 年证明中哪些部分是计算？该项目如何逐一核查它们，为什么用了两个证明系统？论文对该项目用了多长时间是怎么说的？
:::

::: exercise exr:blue-lte-lessons {level=4 source=commelin2024}
阅读 Commelin 和 Topaz 关于液态张量实验的论文 [@commelin2024]。他们所说的抽象边界是什么？由规范驱动的开发又是什么？在本书第9章中各找出一个这样的例子。
:::
