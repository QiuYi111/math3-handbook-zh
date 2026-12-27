---
title: 练习
---

::: exercise exr:mtop-open-closed-practice {level=1}
判断每个集合在给定空间中是开集、闭集、两者皆是，还是既非开集也非闭集。

1. $(0, 1]$、$\mathbb{Z}$、$\{1/n : n \ge 1\}$和$\mathbb{R} \setminus \mathbb{Q}$在$\mathbb{R}$中。
2. $\{ (x, y) : xy > 1 \}$、$\{ (x, y) : x^2 + y^2 \le 1, \ x \ne 0 \}$和$\mathbb{Q} \times \mathbb{Q}$在$\mathbb{R}^2$中。
3. $\{ x : x_1 > 0 \}$和$\{ x : x_k > 0 \text{ for each } k \}$在$\ell^\infty$中。
:::

::: exercise exr:mtop-linf-limits {level=1}
判断每个数列是否在$\ell^\infty$中收敛，若收敛，则求出其极限。

1. $x_n = (\tfrac1n, \tfrac1n, \tfrac1n, \dots)$.
2. $x_n = (1, \tfrac12, \tfrac13, \dots, \tfrac1n, 0, 0, \dots)$.
3. $x_n = e^{(1)} + e^{(2)} + \dots + e^{(n)} = (1, \dots, 1, 0, 0, \dots)$的前$n$项为1。
4. 对$\ell^1$中第2部分的序列，作同样的判断。
:::

::: exercise exr:mtop-closure-practice {level=1}
求每个集合的内部、闭包和边界。

1. $\mathbb{Q} \cap [0, 1]$在$\mathbb{R}$中。
2. $\{ (x, y) : y < x^2 \}$在$\mathbb{R}^2$中。
3. $\{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$在$\mathbb{R}$中。
4. 离散空间中的集合$A$。
:::

::: exercise exr:mtop-boundary-closed {level=2}
设 $A \subseteq X$。

1. 证明 $\partial A = \overline{A} \cap \overline{X \setminus A}$，并推得 $\partial A$是闭集且 $\partial A = \partial (X \setminus A)$。
2. 证明$\partial A = \emptyset$当且仅当$A$既是开集又是闭集。
3. 证明$\operatorname{int} A$、$\partial A$和$\operatorname{int} (X \setminus A)$两两互不相交，且并集为$X$。
4. 求$\mathbb{R}$的一个集合$A$，使$\partial(\partial A) \ne \partial A$成立。
:::

::: exercise exr:mtop-derived-closed {level=2}
对于$A \subseteq X$，设$A'$为$A$的极限点集合，即康托导集。

1. 证明一个有限集没有极限点，并由此推得它是一个闭集。
2. 证明$A'$是闭集。若$x$是$A'$的极限点，则每个以$x$为中心的球包含$A$中的无穷多个点。
3. 证明$\overline{A} = A \cup A'$和$(A \cup B)' = A' \cup B'$。
:::

::: exercise exr:mtop-normed-ball-closure {level=2}
1. 在$\mathbb{R}^n$中配度量$d_2$，在$\ell^\infty$中，以及在$C[a, b]$中配度量$d_\infty$，证明$B(x, r)$的闭包是$\overline{B}(x, r)$，$\overline{B}(x, r)$的内部是$B(x, r)$。
2. 在$\mathbb{Q}$中配2进距离，证明$B(0, 1) = \overline{B}(0, \tfrac12)$，从而球$B(0, 1)$是闭集。证明$1 \in \overline{B}(0, 1)$，并推得$B(0, 1)$的闭包不是$\overline{B}(0, 1)$。
3. 证明：在每个超度量空间中，每个开球都是闭集。
:::

::: exercise exr:mtop-integers-open {level=2}
1. 证明每个$\mathbb{Z}$的子集在$\mathbb{Z}$中都是开集和闭集，并且$\mathbb{Z}$中的一个序列收敛当且仅当从某个下标开始它是常数序列。
2. 在正整数上定义$d(m, n) = |\tfrac1m - \tfrac1n|$。证明$d$是与离散度量等价的度量，并且对任意常数b>0，不等式$\delta \le b\, d$都不成立，其中$\delta$是离散度量。
3. 设 $Y = [0, 1) \cup \{2\}$，其距离为 $\mathbb{R}$。证明 $\{2\}$ 和 $[0, 1)$ 在 $Y$ 中均为开集且为闭集。
:::

::: exercise exr:mtop-arctan-metric {level=2}
对实数$x$和$y$，定义$d(x, y) = |\arctan x - \arctan y|$。

1. 证明 $d$ 是定义在 $\mathbb{R}$ 上的度量，且与通常度量等价。
2. 证明当$d$成立时，$\mathbb{R}$有界，且$d$与通常度量不相容。
3. 证明：对于$d$，序列$x_n = n$的项彼此靠近，即当$m, n \to \infty$时$d(x_m, x_n) \to 0$；但它在$\mathbb{R}$中没有极限。
:::

::: exercise exr:mtop-closed-lean {level=2 lean=true}
在 Mathlib 中，`IsClosed s` 表示度量空间的集合 `s` 是闭集，`Filter.Tendsto x Filter.atTop (nhds a)` 表示序列 `x` 收敛于 `a`。在 Lean 中证明 `Metric.closedBall a r` 是闭集；并证明：如果对每个 `n` 都有 `x n ∈ s`，`x` 收敛于 `a`，且 `s` 是闭集，那么 `a ∈ s`。
:::

::: lean exr:mtop-closed-lean
:::

::: exercise exr:mtop-binary-compute {level=2 compute=true}
1. 对于$n \le 12$，列出$2^n$个$\{0, 1\}^n$的词，并验证任意两个不同的词之间的距离为$d_\infty$。
2. 给定由长度为$n$的词组成的列表$w_1, \dots, w_n$，设$v$是这样的词：它的第$k$个字母与$w_k$的第$k$个字母不同。用大量随机列表验证$d_\infty(v, w_k) = 1$对每个$k$成立。
3. 解释第2部分如何说明：$\ell^\infty$中的任何点列都不会与每个球$B(s, \tfrac12)$（其中$s \in \{0, 1\}^{\mathbb{N}}$）都相交。
:::

::: exercise exr:mtop-countable-base {level=3}
设$X$为一个度量空间。

1. 设$D$是$X$的可数稠密子集。证明$X$的每个开集都是形如$B(a, 1/m)$的球之并，其中$a \in D$且$m \ge 1$，因此$X$有满足这一性质的可数开集族，即可数基。
2. 反过来，证明具有可数基的度量空间是可分的。
3. 由此推得：可分度量空间的每个子空间都是可分的。
4. 找出$\mathbb{R}^2$的一个稠密子集，它不含子空间$\{ (x, 0) : x \in \mathbb{R} \}$中的任何点，并解释第3部分为何需要证明。
:::

::: exercise exr:mtop-open-sets-of-r {level=3}
设$U$是$\mathbb{R}$的一个开集。

1. 对于$x \in U$，设$I_x$为所有包含$x$且位于$U$内的开区间之并。证明$I_x$是一个开区间，可能无界，并且两个这样的区间要么相等，要么不相交。
2. 证明每个区间$I_x$都包含一个有理数，并由此推得$U$是可数个互不相交的开区间的并集。
3. 对$\mathbb{R}^2$的开集，用开圆代替区间，结论是否同样成立？
:::

::: exercise exr:mtop-sequences-c0 {level=3}
设$c_0$为收敛于0的实数序列的集合。

1. 证明$c_0$是$\ell^\infty$的一个闭集。
2. 证明$c_0$可分。
3. 设$X$是无限集。证明配有一致度量的有界函数空间$B(X)$不可分。
:::

::: exercise exr:mtop-cantor-set {level=3}
设$C_0 = [0, 1]$。从$C_n$的每个区间中去掉中间三分之一的第2步，得到$C_{n+1}$。康托集是$C = \bigcap_n C_n$。

1. 证明$C$是闭集且内部为空。
2. 证明$C$没有孤立点。
3. 证明$C$是形如$\sum_{k \ge 1} a_k 3^{-k}$的数的集合，其中每个$a_k \in \{0, 2\}$，并推得$C$不可数。
:::

::: exercise exr:mtop-derived-sets {level=3}
设$A'$为$A$的导集，如@exr:mtop-derived-closed所示，设$A^{(2)} = (A')'$，依此类推。

1. 对于$A = \{ \tfrac1m + \tfrac1n : m, n \ge 1 \}$，求$A'$、$A^{(2)}$和$A^{(3)}$。
2. 对每个$k \ge 1$，求$\mathbb{R}$的一个集合$A$，使$A^{(k)} = \{0\}$。
3. 求$\mathbb{R}$的一个集合$A$，对每个$k$满足$A^{(k)} \ne \emptyset$，且$\bigcap_k A^{(k)} = \emptyset$。
:::

::: exercise exr:mtop-cantor-bendixson {level=4 source=cantor1884}
集合$P$称为完美集，如果它是闭集且没有孤立点。点$x$称为$A \subseteq \mathbb{R}$的凝聚点，如果以$x$为心的每个球都含$A$中不可数多个点。设$F$是$\mathbb{R}$的闭集，$P$是$F$的凝聚点集。

1. 证明$F \setminus P$是可数的。它中的每一个点都位于一个端点为有理数的区间内，且该区间与$F$的交集是一个可数集。
2. 证明$P \subseteq F$，并证明$P$是完美的。
3. 推导出 $\mathbb{R}$ 中每个闭集都是一个完美集与一个可数集的并。
:::

::: exercise exr:mtop-perfect-uncountable {level=4 source=kechris1995}
设$P$是$\mathbb{R}$的一个非空完备集，如@exr:mtop-cantor-bendixson所述。

1. 给每一个由 0 和 1 组成的有限词$s$，分配一个闭区间$I_s$，其长度至多为$2^{-|s|}$，且该区间的内部与$P$相交，其中$I_{s0}$和$I_{s1}$互不相交，并都位于$I_s$之内。证明这一点可以实现。
2. 对于$\sigma \in \{0, 1\}^{\mathbb{N}}$，证明区间$I_{\sigma_1 \dots \sigma_n}$交于$P$中的一点$f(\sigma)$，并且$f$是单射。
3. 由此推得每个非空完美集都是不可数的，且$\mathbb{R}$的每个不可数闭集都包含一个与$\{0, 1\}^{\mathbb{N}}$一一对应的集合。
:::
