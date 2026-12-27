---
title: Nagata-Smirnov 定理
---

乌雷松定理要求有可数基。度量空间有一个基，它可以是不可数的，但在较弱的意义下仍可数：它是可数多个局部有限族的并。

::: definition def:metz-sigma-locally-finite ($\sigma$局部有限族)
一个空间的子集族若是可数多个局部有限族的并，就称它为 **σ-局部有限**。
:::

::: lean def:metz-sigma-locally-finite
:::

可数族 $\{ A_1, A_2, \dots \}$是σ-局部有限的，因为每个单点族 $\{ A_n \}$都是局部有限的。因此，第二可数空间具有一个σ-局部有限的基。

::: proposition prop:metz-metric-basis (度量空间的基)
可度量化空间具有 σ-局部有限的基。
:::

::: proof
固定一个相容度量。对每个 $n \ge 1$，半径为 $1/n$ 的球覆盖 $X$。由 @thm:metz-stone，这个覆盖有局部有限的开精化 $\mathcal{B}_n$。令 $\mathcal{B}$ 为族 $\mathcal{B}_n$ 的并。设 $W$ 是开集且 $x \in W$，选取 $n$，使 $B(x, 2/n) \subseteq W$ 成立。某个 $V \in \mathcal{B}_n$ 包含 $x$，且对某个 $y$ 有 $V \subseteq B(y, 1/n)$。$V$ 中每一点到 $x$ 的距离都小于 $2/n$，所以 $x \in V \subseteq W$。因此 $\mathcal{B}$ 是基。
:::

## 定理

::: theorem thm:metz-nagata-smirnov (Nagata–Smirnov 度量化定理)
一个空间可度量化，当且仅当它是正则的，并且有 σ-局部有限的基。
:::

一个方向是 @prop:metz-metric-basis，正则性由 @prop:metz-necessary 给出。对另一个方向，设 $X$ 是正则的，有基 $\mathcal{B} = \bigcup_n \mathcal{B}_n$，其中每个 $\mathcal{B}_n$ 都局部有限。证明仿照 @thm:metz-urysohn 的证明，分三步。

1. $X$ 的每个开集都是可数个闭集的并，且 $X$ 是正规的。证明与 @thm:sax-lindelof-normal 相同，只是把可数个集合的并换成了局部有限闭集族的并；@lem:metz-closure-union 保证这些并是闭集。
2. 对每个 $B \in \mathcal{B}_n$，都存在连续函数 $f_B \colon X \to [0, 1/n]$，它恰好在 $B$ 上取正值。
3. 令 $J = \mathcal{B}$，按 $F(x) = (f_B(x))_{B \in J}$ 把 $X$ 映入 $[0, 1]^J$。给 $[0, 1]^J$ 赋予度量 $\rho(s, t) = \sup_{B \in J} |s_B - t_B|$。局部有限性和界 $1/n$ 使 $F$ 关于 $\rho$ 连续，而 @lem:metz-embedding 的论证说明它是嵌入。

度量 $\rho$ 给 $[0, 1]^J$ 的拓扑比积拓扑更细。当 $J$ 可数时，积拓扑可度量化，第3步可以用它；但当 $J$ 不可数时，由 @prop:metz-uncountable-product，它不可度量化。Munkres 第40节有详细说明。

## Bing 定理和 Smirnov 定理

如果一个族的每个点都有一个邻域，该邻域至多与该族中一个集合相交，就称这个族是 *离散* 的。Rudin 对 @thm:metz-stone 的证明给出了族 $\{ V_{\alpha, n} \}_\alpha$，其中各集合之间的距离大于 $2^{-n}$。这样的族是离散族，结合 @prop:metz-metric-basis 的证明，就得到 σ-离散基。Bing 在1951年证明了逆命题。

::: theorem thm:metz-bing (Bing 度量化定理)
一个空间可度量化，当且仅当它是正则的，并且有一个基是可数个离散族的并。
:::

离散族是局部有限的，所以 Bing 的条件比 Nagata 和 Smirnov 的条件更强，但这两个定理刻画的是同一类空间。第三个定理用局部度量构造出度量。

::: definition def:metz-locally-metrizable (局部可度量空间)
如果一个空间的每个点都有一个开邻域，作为子空间可度量化，就称这个空间是 *局部可度量化* 的。
:::

::: lean def:metz-locally-metrizable
:::

::: theorem thm:metz-smirnov (斯米尔诺夫度量化定理) {lean="none: this library has only one direction, that a metrizable space has these properties, not the converse"}
仿紧 Hausdorff 空间可度量化，当且仅当它局部可度量化。
:::

::: proof
可度量化空间是局部可度量化的。反过来，设 $X$ 是仿紧 Hausdorff 空间，且局部可度量化。可度量化的开集覆盖 $X$。设 $\mathcal{C}$ 是局部有限的开精化。每个 $C \in \mathcal{C}$ 都包含在某个可度量化的开集中，所以它可度量化，有度量 $d_C$。对 $m \ge 1$，令 $\mathcal{A}_m$ 为 $X$ 被所有球 $B_C(y, 1/m)$ 覆盖而成的覆盖，其中 $C \in \mathcal{C}$，$y \in C$。这些球在 $C$ 中是开集，所以在 $X$ 中也是开集。设 $\mathcal{D}_m$ 是 $\mathcal{A}_m$ 的局部有限的开精化，令 $\mathcal{D}$ 为族 $\mathcal{D}_m$ 的并。则 $\mathcal{D}$ 是 σ-局部有限的。

这是基。设 $W$ 是开集且 $x \in W$。$\mathcal{C}$ 中只有有限多个集合 $C_1, \dots, C_k$ 包含 $x$。对每个 $l$，集合 $W \cap C_l$ 在 $C_l$ 中是开集，所以存在 $\varepsilon_l > 0$ 使 $B_{C_l}(x, \varepsilon_l) \subseteq W$。选取 $m$，使所有 $l$ 都满足 $2/m < \varepsilon_l$。某个 $D \in \mathcal{D}_m$ 包含 $x$，且对某个 $C$ 和 $y$ 有 $D \subseteq B_C(y, 1/m)$。于是 $x \in C$，所以对某个 $l$ 有 $C = C_l$，且 $D \subseteq B_{C_l}(x, 2/m) \subseteq W$。由 @thm:metz-paracompact-normal，空间 $X$ 是正规的，从而是正则的；@thm:metz-nagata-smirnov 说明它可度量化。
:::

@fig:metz-theorems汇集了本章的四个度量化定理。

::: figure fig:metz-theorems {fig=g1-metz-theorems width=0.95}
得到度量的四条途径。Urysohn 需要可数基，Nagata 和 Smirnov 需要 σ-局部有限的基，Bing 需要 σ-离散的基，三者都还需要正则性。Smirnov 的局部定理需要仿紧性和局部度量。后三种条件对每个可度量化空间也都成立。
:::

## 长线

@thm:metz-smirnov 中的仿紧性是必要的。令 $L = [0, \omega_1) \times [0, 1)$ 带有字典序：当 $\alpha < \beta$，或 $\alpha = \beta$ 且 $s < t$ 时，有 $(\alpha, s) < (\beta, t)$。赋予序拓扑后，$L$ 就是长线。对每个可数序数，它是一段首尾相接的 $[0, 1)$ 的副本（@fig:metz-long-line）。

::: figure fig:metz-long-line {fig=g1-metz-long-line width=1.0}
长线：对每个可数序数，依次放一段 $[0, 1)$。每个点都在某个 $(\alpha + 1, 0)$ 之下，而 $(\alpha + 1, 0)$ 以下的点构成一个 $[0, 1)$ 的副本。点 $(\alpha, 0)$ 构成一个闭的 $[0, \omega_1)$ 的副本，它们在 $L$ 中没有上界。
:::

::: proposition prop:metz-long-line (长线)
长线 $L$ 是 Hausdorff 的，且局部可度量化。它不可度量化，所以不是仿紧的。
:::

::: proof
设 $p < q$ 在 $L$ 中成立。如果有某个 $r$ 位于它们之间，那么 $r$ 以下和 $r$ 以上的射线分开 $p$ 和 $q$；如果没有，则 $q$ 以下和 $p$ 以上的射线分开它们。所以 $L$ 是 Hausdorff 的。每个点都在某个 $(\alpha + 1, 0)$ 以下的点构成的开集中，而 @exr:metz-long-line 说明这个开集同胚于 $[0, 1)$。所以 $L$ 是局部可度量化的。

由点 $(\alpha, 0)$ 构成的集合 $S$ 是闭的：它的补集是 $(\alpha, 0)$ 与 $(\alpha + 1, 0)$ 之间那些开区间的并。赋予子空间拓扑后，$S$ 同胚于 $[0, \omega_1)$，同胚映射为 $(\alpha, 0) \mapsto \alpha$。空间 $[0, \omega_1)$ 不可度量化（见第1节），所以 $S$ 不可度量化，$L$ 也不可度量化。由 @thm:metz-smirnov，$L$ 不是仿紧的。
:::

同样的论证表明 $[0, \omega_1)$ 不是仿紧的。对可数的 $\alpha$，每个区间 $[0, \alpha]$ 都是开的、紧的 Hausdorff 空间。它是可数的，也是第一可数的（@exr:sax-well-ordered-1c），所以它的各点的邻域基合起来构成可数基；由 @exr:metz-compact，它可度量化。所以 $[0, \omega_1)$ 局部可度量化，但不可度量化。长线是这样一个标准例子：每个点的附近都像 $\mathbb{R}$ 的一个区间，但空间仍不可度量化。流形定义中的第二可数性（@def:ury-manifold）把它排除在外。

::: check chk:metz-nagata-smirnov
1. $\mathbb{R}$ 的所有单点集构成的族是否离散？它在 $\mathbb{R}$ 中是否是 σ-局部有限的？
2. 给出不可数离散空间的一个 σ-局部有限的基。
3. 哪一条@thm:metz-smirnov中的条件对具有两个原点的直线不成立？
:::
