---
title: 嵌套闭集
---

在N1中，一列闭有界区间，若每个都包含在前一个之中，则它们有公共点（@prop:reals-nested-intervals）。该公共点作为上确界求得，这需要利用直线上的序关系。在度量空间中没有序关系，但如果一列闭集的直径趋于$0$且这些集合彼此嵌套，那么在完备空间中它们仍有公共点。

::: theorem thm:cmpl-cantor-intersection (康托尔交集定理)
设$X$为完备度量空间，$F_1 \supseteq F_2 \supseteq F_3 \supseteq \cdots$为$X$中的非空闭集，且满足$\operatorname{diam} F_n \to 0$。则交集$\bigcap_{n} F_n$恰好包含一个点。
:::

::: proof
对每个$n$选取一个点$x_n \in F_n$。对于$m \ge n$，$x_m$和$x_n$都在$F_n$中，因为$F_m \subseteq F_n$。所以$d(x_m, x_n) \le \operatorname{diam} F_n$。给定$\varepsilon > 0$，选取$N$满足$\operatorname{diam} F_N < \varepsilon$。对于$m, n \ge N$，得到$d(x_m, x_n) \le \operatorname{diam} F_{\min(m, n)} \le \operatorname{diam} F_N < \varepsilon$。所以$(x_n)$是一个柯西序列，且它有极限$x$，因为$X$是完备的。

修正 $n$。项 $x_m$ 与 $m \ge n$ 位于 $F_n$ 中，并收敛于 $x$。由于 $F_n$ 是闭集，故 $x \in F_n$ 由 @thm:mtop-closed-sequential 得出。这对每个 $n$ 都成立，因此 $x$ 位于交集中。若 $y$ 是交集中的另一点，则对每个 $n$ 有 $d(x, y) \le \operatorname{diam} F_n$，所以 $d(x, y) = 0$ 且 $y = x$。
:::

::: lean thm:cmpl-cantor-intersection
:::

@fig:cmpl-nested-balls中的这列闭球是一个典型例子。每个闭球都包含在前一个球内，半径是前一个的一半，而它们的球心构成柯西序列，收敛于公共点。

::: figure fig:cmpl-nested-balls {fig=n3-cmpl-nested-balls width=0.5}
平面中的闭球$B_1 \supseteq B_2 \supseteq B_3 \supseteq \cdots$，每个球的半径都是前一个的一半。由康托尔交集定理，它们恰好有一个公共点$x$。
:::

对于长度$b_n - a_n \to 0$的嵌套闭有界区间序列$[a_n, b_n]$，该定理给出的是@prop:reals-nested-intervals中具有一个公共点的情形。N1中的命题不需要关于长度的条件就成立。这一更强的结论来自闭有界区间的紧性，第4章将证明每个度量空间中紧集的一个版本。

## 这些条件都是必要的

定理的三个条件都是必需的：完备性、闭集以及直径趋于$0$。

::: example ex:cmpl-nested-empty (没有公共点的嵌套闭集)
1. 在$\mathbb{R}$中，集合$F_n = [n, \infty)$是非空的、闭的，且彼此嵌套。它们的交集是空集，因为对每个$n > x$，实数$x$都不属于$F_n$（@fig:cmpl-nested-empty）。这里$\operatorname{diam} F_n = \infty$。
2. 在$\mathbb{N}$上取离散度量，使得该空间是完备的，且每个集合都是闭集。集合$F_n = \{ n, n + 1, n + 2, \dots \}$非空且嵌套，其交集为空。每个集合的直径为$1$，因此直径不趋于$0$。
3. 在不完备空间$\mathbb{Q}$中，集合$F_n = \{ q \in \mathbb{Q} : |q - \sqrt 2| \le \tfrac1n \}$在$\mathbb{Q}$中是闭集，非空，由$\mathbb{Q}$的稠密性保证，彼此嵌套，直径至多为$\tfrac2n$。其交集为空，因为唯一的候选点$\sqrt 2$不是有理数。
4. 在$\mathbb{R}$中，区间$(0, \tfrac1n)$是嵌套的，其长度趋于$0$，但这些区间不是闭区间，它们的交集是空集。
:::

::: figure fig:cmpl-nested-empty {fig=n3-cmpl-nested-empty width=0.7}
直线上的闭集$F_n = [n, \infty)$，画在直线上方，呈射线状。每个闭集都包含在前一个之内。点$x$不在从它右侧开始的那些射线中，所以没有点属于所有这些集合。
:::

该定理也有逆命题。如果每个直径趋于$0$的非空闭集嵌套序列都有公共点，那么该空间是完备的（@exr:cmpl-nested-converse）。因此，康托尔交集定理是完备性的另一种表述，它用集合代替序列来刻画完备性。第9章证明贝尔定理时用的正是这种形式：在完备空间中，可数个稠密开集的交集是稠密的。

## 一个应用：避开给定序列的点

下面是该定理的一个应用，写法仿照第9章。设$X$是完备度量空间，其中没有点是$X$的孤立点。我们证明：任何序列$(a_n)$都不能列出$X$的所有点。设$B_0$是任意一个半径为正的闭球。给定满足$r > 0$的闭球$B_{n-1} = \overline{B}(c, r)$，因为$c$不是孤立点，开球$B(c, r)$含有不同于$c$的点。所以它至少含有两个点，其中一点$c'$与$a_n$不同。选取半径$r'$，使得$0 < r' \le r/2$、$r' < d(c', a_n)$和$r' < r - d(c, c')$成立。那么闭球$B_n = \overline{B}(c', r')$包含于$B_{n-1}$且不包含$a_n$。这些球$B_n$是嵌套的闭球，半径趋于$0$，所以它们有公共点。该点不同于每个$a_n$，因为它属于$B_n$。

利用$X = \mathbb{R}$，这就给出了$\mathbb{R}$不可数的一个新证明（@thm:reals-uncountable）。它还表明，$\mathbb{R}$中没有孤立点的非空闭子集，例如@exr:mtop-cantor-set的康托尔集，都是不可数的。

::: check chk:cmpl-nested
1. 找出在通常度量下、非空闭集 $F_1 \supseteq F_2 \supseteq \cdots$ 的 $(0, 1)$，其直径趋于 $0$，且交集为空。
2. 在$\ell^\infty$中，设$F_n$是所有满足$x$的序列构成的集合，其中对每个$k$有$|x_k| \le 1$，且当$k \le n$时$x_k = 1$。各$F_n$是闭集吗？它们彼此嵌套吗？它们的交集是什么？各自的直径是多少？
3. 为何定理的证明需要集合$F_n$是嵌套的？
:::
