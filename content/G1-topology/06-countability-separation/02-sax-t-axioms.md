---
title: 分离公理
---

第5章用两点分离定义了豪斯多夫空间（@def:tcpt-hausdorff）。本节增加了较弱和较强的形式。较早的名称$T_0$到$T_4$源自德语单词 Trennung，意为分离。

::: definition def:sax-t0 ($T_0$空间)
一个空间$X$是**$T_0$空间**，当且仅当对于$X$中的任意两个不同点，存在一个开集包含其中一个而不包含另一个。
:::

::: lean def:sax-t0
:::

::: definition def:sax-t1 ($T_1$空间)
一个空间$X$是**$T_1$空间**，当且仅当对于$X$中的任意两个不同点$x$和$y$，存在某个开集满足$x$而不满足$y$。
:::

::: lean def:sax-t1
:::

在$T_0$空间中，开集能区分两个点，但我们不能选择它包含哪个点。在$T_1$空间中则可以。豪斯多夫空间是$T_1$空间。接下来这种公理形式是我们最常用的。

::: proposition prop:sax-t1-closed (闭点)
对空间$X$，下列陈述等价。

1. 空间$X$是$T_1$空间。
2. 每个集合$\{ x \}$都是闭集。
3. $X$的每个有限子集都是闭集。
:::

::: lean prop:sax-t1-closed
:::

证明见@exr:sax-t1-closed-proof。更强的公理把一点与一个闭集分开，或把两个闭集分开。

::: definition def:sax-regular (正则空间)
一个$T_1$空间$X$称为**正则空间**，当且仅当对每一个闭集$F$和每一个点$x \notin F$，都存在不相交的开集$U \supseteq F$和$V \ni x$。
:::

::: lean def:sax-regular
:::

::: definition def:sax-normal (正规空间)
若$T_1$空间$X$中任意两个不相交的闭集$F$和$G$都有不相交的开集$U \supseteq F$和$V \supseteq G$分别包含它们，则称它为**正规空间**。
:::

::: lean def:sax-normal
:::

由@prop:sax-t1-closed，$T_1$空间的点都是闭集。因此每个正规空间都是正则空间，每个正则空间都是豪斯多夫空间。有些书把正则空间称为$T_3$空间，把正规空间称为$T_4$空间。另一些书（包括 Mathlib）在正则和正规的定义中去掉条件$T_1$，于是$T_3$和$T_4$分别表示加上$T_1$条件的正则空间和正规空间。若没有$T_1$，平凡空间就是正规的，所以在两个定义中都保留了$T_1$。@fig:sax-ladder展示了本章各公理之间的蕴含关系。

::: figure fig:sax-ladder {fig=g1-sax-ladder width=0.95}
公理之间的蕴含关系。左：分离公理，从正规向下到$T_0$。右：第二可数性位于另外三个可数性质之上，紧致性位于林德勒夫性之上。虚线箭头在所示条件下成立：紧致豪斯多夫空间和正则林德勒夫空间都是正规的。
:::

第一章中的这些空间位于梯子的台阶上：

- 两个点的平凡空间不是$T_0$空间；
- Sierpiński 空间 $\{ 0, 1 \}$ 的开集是 $\varnothing$、$\{ 1 \}$ 和 $\{ 0, 1 \}$。它是 $T_0$ 空间，不是 $T_1$ 空间，因为每个包含 $0$ 的开集也包含 $1$。
- 一个带有余有限拓扑的无穷集是$T_1$空间，因为它的有限子集是闭集，但不是豪斯多夫空间；
- 具有两个原点的直线@prop:spq-two-origins是一个$T_1$空间，并非豪斯多夫空间。

::: example ex:sax-k-line (不正则的豪斯多夫空间)
设 $K = \{ 1/n : n \ge 1 \}$。给 $\mathbb{R}$ 赋予以开区间和集合 $(a, b) \setminus K$ 为基的拓扑。该拓扑比通常拓扑更细，所以该空间是 Hausdorff 空间。集合 $K$ 是闭集，因为 $\mathbb{R} \setminus K$ 是 $(-1, 2) \setminus K$ 与两条开射线的并。设 $U \supseteq K$ 和 $V \ni 0$ 是开集。那么 $V$ 包含一个基本集 $(-\varepsilon, \varepsilon) \setminus K$，并且当 $1/n < \varepsilon$ 时，集合 $U$ 包含 $(0, \varepsilon)$ 内的一个区间 $(1/n - \delta, 1/n + \delta)$。这个区间含有 $K$ 之外的点，这些点属于 $U \cap V$。因此该空间不是正则的。
:::

正则性具有闭包形式，我们经常使用它。它指出，每个点的邻域都包含一个闭邻域。@fig:sax-regular展示了这一点。

::: proposition prop:sax-regular-nbhd (闭邻域)
设$X$为一个$T_1$空间。

1. 空间 $X$ 是正则的，当且仅当对每个点 $x$ 和每个包含它的开集 $U \ni x$，都存在开集 $V$，使得 $x \in V \subseteq \overline{V} \subseteq U$。
2. 空间 $X$ 是正规的，当且仅当对每个闭集 $F$ 和每个包含它的开集 $U \supseteq F$，都存在开集 $V$，使得 $F \subseteq V \subseteq \overline{V} \subseteq U$。
:::

::: proof
我们证明第 1 部分；第 2 部分的证明相同，只需把 $x$ 换成 $F$。设 $X$ 是正则的，并设 $x \in U$，其中 $U$ 是开集。集合 $X \setminus U$ 是闭集，且不含 $x$，所以存在不相交的开集 $W \supseteq X \setminus U$ 和 $V \ni x$。于是 $V \subseteq X \setminus W$，它是闭集，所以 $\overline{V} \subseteq X \setminus W \subseteq U$。反过来，设 $F$ 是闭集，且 $x \notin F$。对该条件取 $U = X \setminus F$。那么 $V$ 和 $X \setminus \overline{V}$ 是不相交的开集，满足 $x \in V$ 和 $F \subseteq X \setminus \overline{V}$。
:::

::: lean prop:sax-regular-nbhd
:::

::: figure fig:sax-regular {fig=g1-sax-regular width=0.8}
左图：点 $x$ 和闭集 $F$ 分别位于不相交的开集 $V$ 和 $W$ 中。右图：同一空间，其中 $U = X \setminus F$。$V$ 的闭包不含 $W$，所以它包含于 $U$。
:::

## 有限空间

在有限集上，本节的公理很容易检验。回顾第 1 章：有限空间的每个点 $x$ 都有一个最小的开集 $U_x$。由 @prop:sax-t1-closed，有限 $T_1$ 空间是离散的，因为它的所有子集都是有限的。所以，在 $n$ 个点上，一种拓扑是 $T_1$ 空间，并且同样这种拓扑是正则的、正规的。去掉 $T_1$ 后，@def:sax-regular 和 @def:sax-normal 的条件更有意思。每个包含 $x$ 的开集都包含 $U_x$；每个包含集合 $C$ 的开集都包含并集 $H(C)$，其中 $U_y$ 满足 $y \in C$。所以，点 $x$ 和闭集 $C$ 位于不相交的开集中，当且仅当 $U_x$ 与 $H(C)$ 不相交。

::: algorithm alg:sax-classify (检验点与闭集之间的分离性)
1. 给定一个有限空间，用它的集合 $U_x$ 表示
2. 对每个闭集$C$，即每个补集为开集的集合
3. | 计算 $H(C)$，即满足 $y \in C$ 的集合 $U_y$ 的并
4. | 对每个 $x \notin C$：如果 $U_x$ 与 $H(C)$ 相交，返回 false
5. 返回 true
:::

@sec:tsp-bases 的 Go 包把集合存成位，所以 $H(C)$ 是按位或。循环是：

```go file=examples/G1/finitetop/finitetop.go region=classify
for c := uint32(0); c <= s.Full(); c++ {
    if !s.IsOpen(s.Complement(c)) {
        continue
    }
    h := s.Hull(c)
    for x := 0; x < s.N; x++ {
        if c>>x&1 == 0 && s.U[x]&h != 0 {
            return false
        }
    }
}
```

两个闭集的检验方法相同：对不相交的闭集 $C$ 和 $D$，要求 $H(C) \cap H(D) = \varnothing$。@fig:sax-finite 给出了程序对 $n \le 5$ 找到的计数。在 $n$ 个点上的 $T_0$ 拓扑，就是 $n$ 个点上的偏序；当 $x \in U_y$ 时，有 $x \le y$。它们的个数是 $1, 3, 19, 219, 4231$。能把点与闭集分开的拓扑个数是 $1, 2, 5, 15, 52$。这些数就是 $n$ 个点集合的划分数，@exr:sax-classify-compute 要求你说明原因。

::: figure fig:sax-finite {fig=g1-sax-finite width=0.95}
$n$ 个点上的拓扑个数，范围为 $n = 1$ 到 $5$，用对数尺度表示。对每个 $n$，条形图统计所有拓扑、能把不相交闭集分开的拓扑、$T_0$ 拓扑、能把点与闭集分开的拓扑，以及 $T_1$ 拓扑。最后一个计数总是 $1$。
:::

::: check chk:sax-t-axioms
1. 本节的分离公理中，哪些在$\mathbb{R}$的余有限拓扑下成立，哪些在$\mathbb{R}$的余可数拓扑下成立？
2. 设 $X = \{ a, b, c \}$，其开集为 $\varnothing$、$\{ a \}$、$\{ b, c \}$ 和 $X$。点与闭集能否置于不相交的开集中？$X$是否正则？
3. 证明在豪斯多夫空间中，每个集合$\{ x \}$是集合$x$的闭邻域的交集。
:::
