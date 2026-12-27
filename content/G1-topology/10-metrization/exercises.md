---
title: 练习
---

::: exercise exr:metz-which {level=1}
哪些空间是可度量化的？给出一个相容的度量，或说明@prop:metz-necessary中哪个性质不成立。

1. 赋予余有限拓扑的$\mathbb{R}$。
2. 一个具有离散拓扑的不可数集。
3. $\mathbb{R}$ 的子空间 $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$。
4. 序数空间 $[0, \omega_1]$。
5. Cantor 立方体 $\{ 0, 1 \}^{\mathbb{N}}$。
:::

::: exercise exr:metz-intervals {level=1}
这些族中哪些是局部有限的？

1. $\mathbb{R}$ 中的区间 $[n, n + 1]$，其中 $n \in \mathbb{Z}$。
2. $\mathbb{R}$ 中的区间 $(-n, n)$，其中 $n \ge 1$。
3. $\mathbb{R}$ 和 $\mathbb{R} \setminus \{ 0 \}$ 中的点 $1/n$，其中 $n \ge 1$。
:::

::: exercise exr:metz-cantor-metric {level=1}
在 $\{ 0, 1 \}^{\mathbb{N}}$ 上令 $D(x, y) = \sum_{n \ge 0} 2^{-n} |x_n - y_n|$。证明：若 $x$ 和 $y$ 在坐标 $0, \dots, k + 1$ 处相同，则 $D(x, y) \le 2^{-k}$；若 $D(x, y) < 2^{-k}$，则 $x$ 和 $y$ 在坐标 $0, \dots, k$ 处相同。描述两个基本开集之间的球 $B_D(x, 2^{-k})$。
:::

::: exercise exr:metz-compact {level=2}
证明：紧 Hausdorff 空间可度量化，当且仅当它是第二可数的。
:::

::: exercise exr:metz-manifold {level=2}
证明每个拓扑流形（@def:ury-manifold）都可度量化。（先证明它是正则的，利用坐标图中的闭球。）
:::

::: exercise exr:metz-two-origins {level=2}
具有两个原点的直线是把 $\mathbb{R} \times \{ 0, 1 \}$ 中每个 $x \ne 0$ 的 $(x, 0)$ 与 $(x, 1)$ 粘合所得的商空间。证明它第二可数且局部可度量化，但不可度量化。@thm:metz-urysohn 中哪个条件不成立？
:::

::: exercise exr:metz-sup-metric {level=2}
设$(X_n, d_n)$为$n \ge 0$的度量空间。证明
$$ D'(x, y) = \sup_{n \ge 0} \frac{\min(d_n(x_n, y_n), 1)}{n + 1} $$
是$\prod_n X_n$上的一个度量，且与乘积拓扑相容。
:::

::: exercise exr:metz-closed-paracompact {level=2}
证明：仿紧空间的闭子空间是仿紧的。
:::

::: exercise exr:metz-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，陈述并证明本章的三个定理：Urysohn 的度量化定理、度量空间的 Stone 定理以及 Dieudonné 的定理。Mathlib 的 `T3Space`是@def:sax-regular意义下的正则空间。打印证明所使用的公理。
:::

::: lean exr:metz-lean
:::

::: exercise exr:metz-partition {level=3}
证明@thm:metz-partition。设$X$为仿紧豪斯多夫空间，$(U_i)_{i \in I}$为开覆盖。

1. 证明存在一个局部有限的开覆盖 $(V_i)_{i \in I}$，对每个 $i$都有 $\overline{V_i} \subseteq U_i$。（通过构造闭包位于集合 $U_i$内的开集覆盖，并按索引收集这些细化后的集合。）
2. 两次应用步骤1，并使用乌尔逊引理，完成如同@thm:ury-partition所示的证明。
:::

::: exercise exr:metz-sigma-compact {level=3}
设$X$是一个局部紧致的豪斯多夫空间，且是可数个紧集的并。证明存在紧集$K_1 \subseteq K_2 \subseteq \dots$，其并为$X$，且$K_n$包含于$K_{n + 1}$的内部。利用它们，如同@ex:metz-real-line所示，可证$X$是仿紧的。
:::

::: exercise exr:metz-long-line {level=3}
设$\alpha$为一个可数序数，设$L_\alpha$为长线中位于$(\alpha + 1, 0)$之下的点的集合。证明$L_\alpha$在$L$中是开集，并且与$[0, 1)$同胚。（证明$L_\alpha$是一个具有最小元素、无最大元素、可数稠密子集以及最小上界的稠密序，并利用@thm:dfn-cantor将其与$[0, 1)$进行比较。）
:::

::: exercise exr:metz-urysohn-paper {level=4 source=urysohn1925a}
阅读乌尔逊关于度量化问题的论文。找出他嵌入时所用的可数函数族，并与@thm:metz-urysohn中的良好对进行比较。乌尔逊对空间提出了什么假设？在第2节的证明中，哪一步使更弱的假设也能起到同样的作用？
:::

::: exercise exr:metz-rudin-paper {level=4 source=rudin1969}
阅读 M. E. Rudin 的笔记，其中给出了第4节中@thm:metz-stone的证明。从其构造出发，证明对于每个固定的$n$，族$\{ V_{\alpha, n} \}_\alpha$是离散的。由此推得，每一个可度量化的空间都具有一个基，该基是可数个离散族的并，这是@thm:metz-bing的简单一半。
:::

::: exercise exr:metz-bing-paper {level=4 source=bing1951}
Bing 的论文把$T_1$空间称为集体正规的，其含义是：对每个闭集组成的离散族$(F_s)_{s \in S}$，都存在两两不相交的开集$U_s \supseteq F_s$。证明每个可度量化空间都是集体正规的。（对$x \in F_s$，使用从$x$到$F_t$中所有满足$t \ne s$的集合的并的距离。）然后证明集体正规空间是正规的。
:::
