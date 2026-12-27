---
title: 练习
---

在这些练习中，$M$是ZFC的一个可数传递模型。

::: exercise exr:fpos-fn32-size {level=1}
证明$\operatorname{Fn}(3, 2)$有27个条件。$\operatorname{Fn}(n, k)$有多少个条件？
:::

::: exercise exr:fpos-no-meet {level=1}
画一个含五个元素的强迫偏序集，其中两个相容的条件没有最大公共扩张。
:::

::: exercise exr:fpos-even-size {level=1}
证明在$\operatorname{Fn}(\omega, 2)$中，元素个数为偶数的条件构成一个稠密集。这个集合是开集吗？
:::

::: exercise exr:fpos-minimal-conditions {level=1}
设$\mathbb{P}$为一个有限强迫偏序集，其中$p \le q$和$q \le p$推出$p = q$。如果一个条件只有它自身扩展它，就称它为*极小条件*。证明：每个稠密集都包含所有极小条件，并且极小条件构成一个稠密集。
:::

::: exercise exr:fpos-minimal {level=2}
设$p$是强迫偏序集$\mathbb{P}$的一个条件。

1. 假设只有$p$自身扩展$p$。证明$\{q : p \le q\}$是一个与所有稠密集相交的滤子。
2. 只假设$p$没有两个不相容的扩张。证明$\{q : q \text{ is compatible with } p\}$也同样。
:::

::: exercise exr:fpos-no-full-generic {level=2}
不用模型$M$，证明在$\operatorname{Fn}(\omega, 2)$上没有一个滤子能与所有稠密集相交。
:::

::: exercise exr:fpos-values-on-set {level=2}
设$J \in M$至少有两个元素，设$g: \omega \to J$是$\operatorname{Fn}(\omega, J)$上关于$M$的一个一般滤子的函数。设$A \in M$是$\omega$的一个无限子集。求$\{g(n) : n \in A\}$。若$A \notin M$，你的答案还成立吗？
:::

::: exercise exr:fpos-infinitely-often {level=2}
设$g: \omega \to \omega$是$\operatorname{Fn}(\omega, \omega)$上关于$M$的一个一般滤子的函数。证明$g$无限多次取到每个值。证明对每个$f: \omega \to \omega$∈$M$，存在无穷多个$n$使得$g(n) > f(n)$。
:::

::: exercise exr:fpos-regular-union {level=2}
在$\mathbb{R}$中找出两个正则开集，它们的并集不是正则开集。它们在$\operatorname{RO}(\mathbb{R})$中的上确界是什么？$\mathbb{R}$中哪些稠密开集是正则开集？
:::

::: exercise exr:fpos-separative-quotient {level=2}
设$\mathbb{P}$为强迫偏序集。如果$p$的每个扩张都与$q$相容，就记作$p \preceq q$；如果$p \preceq q$且$q \preceq p$，就记作$p \approx q$。

1. 证明$\preceq$是自反的且是传递的，并且$p \le q$推出$p \preceq q$。
2. 证明具有$\preceq$中序关系的$\approx$类构成一个分离偏序集。它被称为$\mathbb{P}$的*分离商集*。
3. 证明从$p$取其所在类的映射是一个稠密嵌入。
:::

::: exercise exr:fpos-same-completion {level=2}
证明$\operatorname{Fn}(\omega, 2)$和$\operatorname{Fn}(\omega, \omega)$的完备化同构。
:::

::: exercise exr:fpos-tree-branch {level=2}
设$T \in M$是非空的有限自然数序列集合，且包含其所有成员的初段。顺序为@ex:fpos-tree的顺序。假设每个$s \in T$在$T$中有两个不可兼容的延拓。设$G$关于$T$在$M$上是广义的。证明$\bigcup G$是一个无限序列，其所有有限初段都在$T$中，且它不在$M$中。
:::

::: exercise exr:fpos-almost-disjoint {level=3}
证明$\omega$的无限子集按$\subseteq$构成的偏序集有一个大小为$\mathfrak{c}$的反链。可以把$\omega$换成可数集$2^{<\omega}$。
:::

::: exercise exr:fpos-countable-dense-subset {level=3}
设$\mathbb{P}$是有可数稠密子集$D$的分离偏序集。证明$\operatorname{RO}(\mathbb{P})$同构于$\mathcal{P}(S)$、$\operatorname{RO}(\operatorname{Fn}(\omega, 2))$或积$\mathcal{P}(S) \times \operatorname{RO}(\operatorname{Fn}(\omega, 2))$，其中$S$是非空可数集。针对三种情形各举一例。从$\operatorname{RO}(\mathbb{P})$的原子和它们的并开始。
:::

::: exercise exr:fpos-two-colors {level=3}
设$A$和$B$为非空可数稠密线性序且无端点。在两个序中，每个元素均为红色或蓝色，且任意两个元素之间都存在一个红色元素和一个蓝色元素。证明存在一个从$A$到$B$的同构，且保持颜色。
:::

::: exercise exr:fpos-stone {level=4 source=stone1937}
设$B$是完备布尔代数，$X$是它的超滤子集合。对$a \in B$，令$s(a) = \{U \in X : a \in U\}$。我们证明$B$与$\operatorname{RO}(X)$同构。

1. 用@thm:cho-zorn证明每个$a \ne 0$都属于某个超滤子。用@thm:bool-stone证明$s$是一一映射，并且保持$\wedge$、$\vee$和$\neg$。
2. 证明集合$s(a)$构成$X$上的一个拓扑基，且每个集合都是开集也是闭集。在此拓扑下，$X$是$B$的石空间（Stone space）。
3. 证明$s$是偏序集$B^+$到$\operatorname{RO}(X)^+$的一个稠密嵌入。
4. 用@thm:fpos-completion的第3部分完成证明。你在何处使用了$B$是完备的这一事实？
5. 设$S \subseteq B$。证明$s(\bigvee S)$是$\bigcup \{s(a) : a \in S\}$的闭包。
:::

::: exercise exr:fpos-maximal-antichains {level=2 compute=true}
编写一个程序，列出$\operatorname{Fn}(3, 2)$的所有极大反链。验证一共有154条，并按大小分类计数。最大的有多大？
:::

::: exercise exr:fpos-lean {level=2 lean=true}
在 Mathlib 中，`Order.idealOfCofinals`构造了一个与可数多个共尾集相交的理想，其中较大的元素包含更多信息。将它用于取反向序的$\mathbb{P}$，并在 Lean 中证明@lem:fpos-rasiowa-sikorski。
:::

## 讨论一下

- 向朋友解释：为什么一个自然数集合可以满足可数模型的全部要求，却不能同时满足所有要求。
- 一个泛型实数中包含连续一百万个1。这使它变得特殊吗？
- *教学。* 用$\operatorname{Fn}(2, 2)$的九个条件说明什么是反链、稠密集和泛型滤子。
- 项目：为一个自然数集合选定六条要求，并手工找出一个能同时满足这六条要求的简短条件。
