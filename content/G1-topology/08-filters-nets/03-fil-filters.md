---
title: 滤子
---

一个网带有一个索引集，它与所在空间无关。滤子只保留与极限有关的内容，即该网最终落入的集合构成的族。在本节中，$X$是拓扑空间，我们用花体字母表示滤子，如$\mathcal{F}$和$\mathcal{G}$。

回顾 F3（@def:club-filter）：集合$X$上的滤子是由$X$的子集组成的族$\mathcal{F}$，具有四条性质：$X \in \mathcal{F}$；$\emptyset \notin \mathcal{F}$；包含一个成员的任何集合仍是成员；两个成员的公共部分是成员。把$A \in \mathcal{F}$读作“$A$是大的”。滤子通常太大，无法逐一列出，可以用较小的族来生成它们。

::: definition def:fil-filter-base (滤基)
$X$上的**滤基**是一族非空的$X$的子集$\mathcal{B}$，使得$\mathcal{B}$中任意两个成员的交集都包含$\mathcal{B}$的一个成员。由$\mathcal{B}$*生成*的滤子是由所有满足$A \subseteq X$且包含$\mathcal{B}$的某个成员的集合构成的族。
:::

::: lean def:fil-filter-base
:::

这样生成的集合族是一个滤子。它包含 $X$。由于 $\mathcal{B}$ 中的集合都非空，它不包含 $\emptyset$。一个集合如果包含 $B$，它的任意超集也包含 $B$。若 $A \supseteq B$，$A' \supseteq B'$，且 $B, B' \in \mathcal{B}$，则 $A \cap A'$ 包含 $B \cap B'$，后者又包含 $\mathcal{B}$ 的某个成员。下面是几个滤子基的例子。

- 对序列$(x_n)$，取尾集$T_n = \{ x_m : m \ge n \}$，因为$T_n \cap T_m \supseteq T_{\max(n, m)}$；
- 在$\mathbb{R}$上，取开区间$(x - \varepsilon, x + \varepsilon)$，其中$\varepsilon > 0$；
- 在$\mathbb{R}$上，取射线$(a, \infty)$；这些射线生成由含有射线的集合组成的滤子。

## 邻域滤子

::: definition def:fil-neighbourhood-filter (邻域滤波器)
点$x$的**邻域滤子**是$x$的邻域构成的族$\mathcal{N}(x)$。
:::

::: lean def:fil-neighbourhood-filter
:::

由@def:tsp-neighbourhood中族$\mathcal{N}(x)$的性质 1 到 3 可知它是滤子：每个邻域都包含$x$，所以没有成员是空的。$x$周围的开集构成一个滤基，生成这个滤子。$x$处的邻域基也一样，如度量空间中的球$B(x, 1/n)$。@fig:fil-neighbourhood-filter画出了其中几个成员。

::: figure fig:fil-neighbourhood-filter {fig=g1-fil-neighbourhood-filter width=0.9}
平面中点$x$的邻域滤子的成员。(a) 关于$x$的三个圆盘，构成滤基。(b) 关于$x$的正方形。(c) 一个带切口的圆盘，切口未到达$x$。(d) (b) 与 (c) 中集合的交集。(b) 至 (d) 中的每个集合都包含关于$x$的虚线圆盘，因此是滤子的成员，但不是圆盘。
:::

::: definition def:fil-filter-limit (滤子的极限)
当$\mathcal{N}(x) \subseteq \mathcal{F}$时，称$X$上的滤子$\mathcal{F}$**收敛**到$x$，记作$\mathcal{F} \to x$。当$x$的每个邻域都与$\mathcal{F}$的每个成员相交，即对每个$A \in \mathcal{F}$都有$x \in \overline{A}$时，称点$x$为$\mathcal{F}$的*聚点*。
:::

::: lean def:fil-filter-limit
:::

当$x$的每个邻域都是大集时，滤子收敛到$x$。当其滤子收敛时，即当$x$的每个邻域都包含$\mathcal{B}$的一个成员时，滤子基$\mathcal{B}$收敛到$x$。序列收敛到$x$，恰在其尾段收敛到$x$时：两者都表示，每个邻域都包含从某个指标起的所有项。由定义可得三个事实。

- $\mathcal{N}(x) \to x$，且它是收敛于$x$的最小滤子。
- 若$\mathcal{F} \to x$且$\mathcal{F} \subseteq \mathcal{G}$，则$\mathcal{G} \to x$。较大的滤子称为*更细*。
- 若$\mathcal{F} \to x$，则$x$是$\mathcal{F}$的聚点，因为邻域$N$和成员$A$都在$\mathcal{F}$中，所以$N \cap A \in \mathcal{F}$非空。

::: lemma lem:fil-cluster-finer (聚点与更细的滤子)
一个点$x$是滤子$\mathcal{F}$的聚点，当且仅当存在一个滤子$\mathcal{G} \supseteq \mathcal{F}$收敛到$x$。
:::

::: proof
设$x$为聚点。集合$N \cap A$满足$N \in \mathcal{N}(x)$和$A \in \mathcal{F}$，且非空，而$(N \cap A) \cap (N' \cap A') = (N \cap N') \cap (A \cap A')$又具有相同形式。因此它们构成一个滤子基。其滤子$\mathcal{G}$包含每一个$A = X \cap A$和每一个$N = N \cap X$，所以包含$\mathcal{G} \supseteq \mathcal{F}$和$\mathcal{G} \to x$。反之，若$\mathcal{G} \supseteq \mathcal{F}$收敛于$x$，则$x$是$\mathcal{G}$的聚点，因而也是较小族$\mathcal{F}$的聚点。
:::

::: lean lem:fil-cluster-finer
:::

这是滤子语言中的@thm:fil-cluster-subnet，子网对应更细的滤子。证明更简短，因为不需要引入新的索引集。

一张映射将一个滤子向前传递。设$f \colon X \to Y$，设$\mathcal{F}$是$X$上的一个滤子。图像滤子是
$$ f(\mathcal{F}) = \{ B \subseteq Y : f^{-1}(B) \in \mathcal{F} \} . $$ {#eq:fil-image-filter}
这是一个滤子：$f^{-1}(Y) = X$，$f^{-1}(\emptyset) = \emptyset$，且前像保持包含关系和交集。集合$f(A)$与$A \in \mathcal{F}$构成$f(\mathcal{F})$的一个基，因为$f^{-1}(B) \in \mathcal{F}$推出$f(f^{-1}(B)) \subseteq B$，且$A \subseteq f^{-1}(f(A))$。对于一个序列$x \colon \mathbb{N} \to X$，弗雷歇滤子$\mathbb{N}$（@def:club-frechet）的像就是尾部构成的滤子。

## 闭包、连续性与极限

上一节的三个定理都有滤子形式，其证明无需选择。

::: theorem thm:fil-closure-filters (用滤子刻画闭包、连续性与极限)
1. 一点 $x$ 位于 $\overline{A}$ 当且仅当存在一个包含 $A$ 的滤子收敛于 $x$。
2. 一个映射$f \colon X \to Y$在$x$处连续当且仅当$f(\mathcal{N}(x)) \to f(x)$，并且对每个滤子$\mathcal{F} \to x$都有$f(\mathcal{F}) \to f(x)$。
3. 空间$X$是豪斯多夫空间，当且仅当$X$上的每个滤子至多有一个极限。
:::

::: proof
1. 设 $x \in \overline{A}$。则 $x$ 的每个邻域都与 $A$ 相交，因此 $x$ 是滤子 $\{ B : B \supseteq A \}$ 的聚点，而 @lem:fil-cluster-finer 构造出一个包含 $A$ 且收敛于 $x$ 的滤子 $\mathcal{G}$。反之，若 $A \in \mathcal{F}$ 且 $\mathcal{F} \to x$，则 $x$ 的每个邻域 $N$ 都属于 $\mathcal{F}$，所以 $N \cap A \ne \emptyset$。

2. 映射$f$在$x$处连续，当且仅当对每个$V \in \mathcal{N}(f(x))$，存在$x$的邻域$U$，使得$U \subseteq f^{-1}(V)$，即$f^{-1}(V) \in \mathcal{N}(x)$。也就是说，$\mathcal{N}(f(x)) \subseteq f(\mathcal{N}(x))$。若$\mathcal{F} \supseteq \mathcal{N}(x)$，则$f(\mathcal{F}) \supseteq f(\mathcal{N}(x)) \supseteq \mathcal{N}(f(x))$。

3. 设$X$为豪斯多夫空间，且$\mathcal{F}$收敛于$x$和$y \ne x$。对每个$U \ni x$和每个$V \ni y$，它们都是$\mathcal{F}$中的不相交开集，且$U \cap V = \emptyset$，这是不可能的。反之，若不存在不相交的开集将$x \ne y$分开，则集合$N \cap M$（其中$N \in \mathcal{N}(x)$且$M \in \mathcal{N}(y)$）非空，并构成滤子基。该滤子包含$\mathcal{N}(x)$和$\mathcal{N}(y)$，因此收敛于这两个点。
:::

::: lean thm:fil-closure-filters
:::

## Mathlib 中的滤子

Mathlib 用滤子表述每个极限 [@mathlib2026]。类型`X`上的滤子是`Filter X`的一个项。Mathlib 省略了条件$\emptyset \notin \mathcal{F}$，所以所有子集组成的族也是滤子，而类`Filter.NeBot`要求滤子不含$\emptyset$。Mathlib 按反向包含给滤子排序：$\mathcal{F} \le \mathcal{G}$表示$\mathcal{G} \subseteq \mathcal{F}$，所以更细的滤子是更小的滤子。邻域滤子是`nhds x`，记作`𝓝 x`，而$\mathcal{F} \to x$就是`F ≤ 𝓝 x`。像滤子是`Filter.map f F`。

于是一个定义涵盖了所有极限。`Filter.Tendsto f F G`表示`Filter.map f F ≤ G`：$f$作用于$\mathcal{G}$中的每一成员的原像属于$\mathcal{F}$。序列$u$收敛于$x$当且仅当`Tendsto u atTop (𝓝 x)`，其中`Filter.atTop`在`ℕ`上是尾部的滤子。相同的结构在任意有向集上使用`atTop`，可得网的极限。函数$f$在$x$处连续当且仅当`Tendsto f (𝓝 x) (𝓝 (f x))`，即`ContinuousAt f x`且为@thm:fil-closure-filters的第2部分。$f(t)$关于$t \to a$以$t \ne a$为条件的极限，使用滤子`nhdsWithin a {a}ᶜ`，该滤子由包含$N \setminus \{ a \}$的集合构成，这些集合是$N$邻域的集合，邻域中心为$a$。借助滤子，一个关于`Tendsto`的引理适用于序列、点处的函数、无穷处的函数以及有限集合上的求和。

::: check chk:fil-filters
1. 区间$[x, x + \varepsilon)$（其中$\varepsilon > 0$）构成的族是$\mathbb{R}$上的滤子基吗？它在索根弗里直线中生成哪个邻域滤子？
2. 设$\mathcal{F}$是$\mathbb{R}$的子集族中包含射线$(a, \infty)$的滤子。它在$\mathbb{R}$中收敛吗？它有聚点吗？
3. 设 $f(x) = x^2$ 在 $\mathbb{R}$ 上。求 $f(\mathcal{N}(0))$ 的一个滤子基。
:::
