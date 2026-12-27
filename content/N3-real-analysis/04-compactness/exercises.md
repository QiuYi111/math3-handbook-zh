---
title: 练习
---

::: exercise exr:cpt-which-compact {level=1}
判断下列集合中哪些在通常度量下是紧集。

1. 在$\mathbb{R}$中：$[0, 1] \cup [2, 3]$，$\mathbb{Q} \cap [0, 1]$，$[0, \infty)$，以及$\{ (-1)^n + 1/n : n \ge 1 \}$。
2. 在$\mathbb{R}^2$中：单位圆、弧$\{ (x, x^2) : |x| \le 1 \}$、开单位圆盘、以$(0, 0)$、$(1, 0)$和$(0, 1)$为顶点的闭三角形，以及集合$\{ (x, y) : xy \ge 1 \}$。
3. 对于第1部分中每一个不紧致的集合，若存在，则找出包含它的最小紧致集合。
:::

::: exercise exr:cpt-finite-subcover {level=1}
1. 证明区间$(-1, \tfrac12)$以及区间$(1/n, 2)$与$n \ge 1$构成$[0, 1]$的一个开覆盖，并找出由两个成员组成的有限子覆盖。
2. 证明区间$(-1, 1 - 1/n)$与$n \ge 1$覆盖$[0, 1)$，且不存在有限子族能覆盖它。
3. 对每个$x \in [0, 1]$，令$r(x) = 0.06 + 0.08x$，如@fig:cpt-opening所示。设$x_0 = 0$，$x_{j+1} = x_j + r(x_j)$。证明对每个$J$，区间$(x_j - r(x_j), x_j + r(x_j))$（$j = 0, 1, \dots$）覆盖$[0, x_J]$。证明$x_j \ge 0.06j$，并找出使$x_J + r(x_J) > 1$成立的最小$J$。
:::

::: exercise exr:cpt-ternary-quarter {level=1}
1. 求$\tfrac14$和$\tfrac34$的三进制数字，并推断这两个数属于康托集。
2. 证明$C_n$各区间端点是$C$中形如$k/3^n$的数。证明$\tfrac14$不是这些区间中任何一个的端点。
:::

::: exercise exr:cpt-union {level=2}
设$X$为一个度量空间。

1. 证明：$X$中有限个紧集的并是紧集，用开覆盖来证明。
2. 证明$X$中任意非空紧集族的交集是紧集。
3. 给出$\mathbb{R}$中可数多个紧集，它们的并不是紧集。
4. 设$K$紧，$F$是$X$中的闭集。证明$K \cap F$紧。
:::

::: exercise exr:cpt-separable {level=2}
1. 证明每个完全有界度量空间都是可分的。
2. 证明$\mathbb{R}$可分，但不是完全有界的。
3. 证明$\ell^\infty$的闭单位球含有不可数多个两两距离为$1$的点。由此推出它不是完全有界的，因而不是紧的。
:::

::: exercise exr:cpt-cantor-uncountable {level=2}
1. 利用$\varphi$给出的@eq:cpt-cantor-map与@thm:cantor-diagonal之间的双射，给出康托集不可数的第二种证明。
2. 证明：各阶段$C_n$中区间端点的全体是可数的。由此推出$C$中大多数点都不是这类端点。
:::

::: exercise exr:cpt-l1-ball {level=2}
设$B$为$\ell^1$的闭单位球。

1. 证明$B$不紧，用单位向量说明。
2. 设$U_0$为所有满足$|x_k| < \tfrac12$对每个$k$都成立的$x \in \ell^1$组成，令$U_n$为满足$|x_n| > \tfrac13$的$x$组成。证明这些集合在$\ell^1$中是开集，并覆盖$B$，且没有有限子族覆盖$B$。
3. 证明由满足$|x_n| \le 2^{-n}$对每个$n$成立的$x \in \ell^1$组成的集合是紧的。
:::

::: exercise exr:cpt-discrete {level=2}
1. 证明：以离散度量定义的度量空间是紧的，当且仅当它是有限集。
2. 设$K$是度量空间中的紧集，其中每个点都是$K$的孤立点。证明$K$是有限集。
3. 证明无限紧致度量空间中有非孤立点。
:::

::: exercise exr:cpt-compact-lean {level=2 lean=true}
在 Mathlib 中，`IsCompact s`表示集合`s`的每个开覆盖都有有限子覆盖，`Bornology.IsBounded s`表示`s`有界。在 Lean 中用`isCompact_Icc`证明`Set.Icc (0 : ℝ) 1`紧。然后用`IsCompact.isClosed`和`IsCompact.isBounded`证明：度量空间中的紧集既闭又有界；再用`Metric.isCompact_of_isClosed_isBounded`证明$\mathbb{R}$中的有界闭集紧。
:::

::: lean exr:cpt-compact-lean
:::

::: exercise exr:cpt-lebesgue-fails {level=2}
1. 证明由区间$(1/n, 2)$组成的$(0, 1]$的覆盖没有勒贝格数。
2. 设$A = \{ n : n \ge 2 \} \cup \{ n + 1/n : n \ge 2 \}$在$\mathbb{R}$中。证明$A$是闭集。把$A$中的每个点用一个开区间覆盖，使该开区间不含$A$的其他点，并证明这个覆盖没有勒贝格数。
3. 设$X$是一个完全有界的度量空间，其中每个开覆盖都有勒贝格数。证明$X$是紧的。
:::

::: exercise exr:cpt-tb-cauchy-subsequence {level=3}
1. 一个度量空间中集合$A$是紧致的，当且仅当其中每一序列$A$都存在一个子序列是柯西序列。
2. 推导出：一个度量空间是完全有界的，当且仅当它的完备化（@def:cmpl-completion）是紧致的。
3. 证明$\mathbb{Q} \cap [0, 1]$是紧致的，并求其完备化。
:::

::: exercise exr:cpt-hilbert-diagonal {level=3}
设$H$为@def:cpt-hilbert-cube的希尔伯特立方体。

1. 证明序列 $(x^{(k)})$ 的 $H$ 收敛于 $x \in H$ 对于 $d_2$ 当且仅当 $x^{(k)}_n \to x_n$ 对每个 $n$ 成立。
2. 由@thm:cpt-countable-product推导出$H$是紧集的另一种证明。
3. 证明第1部分在$\ell^2$的闭单位球上不成立：找出一个其中每一项都收敛但整体不收敛的序列，该序列属于$d_2$。
:::

::: exercise exr:cpt-l2-tails {level=3}
设 $K \subseteq \ell^2$。称 $K$具有均匀小尾部，当且仅当对每个 $\varepsilon > 0$，存在一个 $N$，使得对每个 $x \in K$都有 $\sum_{n > N} x_n^2 < \varepsilon^2$。

1. 若$K$是闭合的、有界的，并且具有均匀小的尾部，则$K$是紧致的。
2. 证明一个紧集$\ell^2$具有均匀小的尾部。使用有限$\varepsilon$-网。
3. 令 $c_n \ge 0$。证明满足每个 $n$ 的 $x \in \ell^2$ 的集合在 $|x_n| \le c_n$ 条件下是紧集，当且仅当 $\sum c_n^2$ 收敛。
:::

::: exercise exr:cpt-box-dimension {level=3}
设$N(s)$为覆盖康托尔集$C$的长度为$s$的区间段的最少个数。

1. 证明$N(s)$随着$s$增大而不会增加。对于$3^{-n-1} \le s \le 3^{-n}$，利用@eq:cpt-cantor-boxes从上下两端界限定$\log N(s) / \log(1/s)$，并证明其当$s \to 0$趋于$\log 2 / \log 3$时的极限。
2. 设$D_0 = [0, 1]$，且让$D_{n+1}$保持$D_n$每个区间的外四分之一，使得$D_1 = [0, \tfrac14] \cup [\tfrac34, 1]$。证明$D = \bigcap_n D_n$是紧致且不可数的，且$D$的部分1的极限是$\tfrac12$。
:::

::: exercise exr:cpt-cantor-sum {level=3}
1. 证明每一个$z \in [0, 1]$都等于某个$(x + y)/2$乘以$x, y \in C$。将$z$化为三进制，并将每一位数字$0$、$1$或$2$拆分为两个数字$0$或$2$的半和。
2. 推导出$C + C = \{ x + y : x, y \in C \}$是区间$[0, 2]$。
3. 证明 $C - C = \{ x - y : x, y \in C \}$ 等于 $[-1, 1]$。利用 $1 - y \in C$ 用于 $y \in C$。
:::

::: exercise exr:cpt-borel-countable {level=4 source=borel1895}
波莱尔覆盖定理指出：若可数多个开区间$J_1, J_2, \dots$覆盖一个闭有界区间$[a, b]$，则其中有限多个即可覆盖它。利用$\mathbb{R}$的完备性并避免使用@thm:cpt-heine-borel来证明它。

1. 假设没有有限子族覆盖 $[a, b]$，令 $K_n = [a, b] \setminus (J_1 \cup \dots \cup J_n)$。证明每个 $K_n$都是非空闭集，并且 $K_1 \supseteq K_2 \supseteq \cdots$。
2. 设$m_n$为$K_n$的最小元。证明$m_n$存在，数列$(m_n)$不递减，且其极限$m$位于每一个$K_n$中。
3. 从包含$m$的区间$J_k$导出矛盾。
4. 每个$\mathbb{R}$的开集都是端点为有理数的开区间的并集。利用博雷尔定理，可推得每个$[a, b]$的开覆盖都有有限子覆盖。
:::

::: exercise exr:cpt-cantor-image {level=4 source=kechris1995}
设$K$为一个非空紧致度量空间。当$x_k \to x$在$C$中成立时，$f(x_k) \to f(x)$在$K$中成立，则映射$f \colon C \to K$是连续的。本题表明，存在从$C$到$K$的连续映射。

1. 设$L$是$K$中的一个非空紧集，且$\varepsilon > 0$。证明$L$是$2^m$个非空闭集的并集，这些闭集的直径至多为$\varepsilon$，对某个$m$而言，其中的集合可以重复。
2. 构造非空闭集 $K_w \subseteq K$，每个对应一个由 0 和 1 组成的有限字串 $w$，满足 $K_\emptyset = K$，满足 $K_w = K_{w0} \cup K_{w1}$，且满足 $\sup_{|w| = n} \operatorname{diam} K_w \to 0$，作为 $n \to \infty$。利用第 1 部分处理字母块。
3. 对于$\sigma \in \{0, 1\}^{\mathbb{N}}$，证明集合$K_{\sigma_1 \dots \sigma_n}$有且仅有一个公共点$g(\sigma)$。证明$g$将$\{0, 1\}^{\mathbb{N}}$映射到$K$，且当$\sigma$与$\tau$在长前缀上一致时，$g(\sigma)$与$g(\tau)$接近。
4. 推导出$f = g \circ \varphi^{-1}$，由$\varphi$从@eq:cpt-cantor-map得出，是從$C$到$K$的连续映射。
:::

::: exercise exr:cpt-box-count {level=2 compute=true}
1. 编写一个程序，列出 $C_m$ 中 $2^m$ 区间左端点的整数形式，以 $3^m$ 为分母。对于 $m = 10$ 和 $n = 0, \dots, 10$，统计包含左端点的 $[j 3^{-n}, (j + 1) 3^{-n})$ 盒子数量，并验证该数量为 $2^n$。
2. 对于$m = 14$，数一数包含左端的边长为$2^{-n}$的方格个数，对于$n = 4, \dots, 20$。将点$(n \log 2, \log N_n)$拟合一条直线，并将其斜率与$\log 2 / \log 3$比较。
3. 对集合$D$中的@exr:cpt-box-dimension重复第2部分的内容，左端点以4进制表示，仅使用数字0和3。
:::
