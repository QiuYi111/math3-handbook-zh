---
title: 高度定理
---

每增加一个方程，维数至多再降低 1。**克鲁尔高度定理**精确地刻画了这一点。

::: theorem thm:kpit-height (克鲁尔高度定理)
设 $A$ 为诺特环，$I = (x_1, \dots, x_n)$，$\mathfrak{p}$ 是 $I$ 上的极小素理想。则 $\operatorname{ht}(\mathfrak{p}) \le n$。特别地，当 $I \neq A$ 时，$\operatorname{ht}(I) \le n$。
:::

::: proof
对 $n$ 作归纳法。当 $n = 0$ 时，素理想 $\mathfrak{p}$ 是极小的，高度为 $0$，且 $n = 1$ 是 @thm:kpit-principal。设 $n \ge 2$。如同该证明中那样，我们可以把 $A$ 换成 $A_{\mathfrak{p}}$，并假设 $A$ 是局部环，极大理想为 $\mathfrak{p}$。这时 $\mathfrak{p}$ 是唯一包含 $I$ 的素理想。

一个位于$\mathfrak{p}$正下方的素数。设$\mathfrak{q} \subsetneq \mathfrak{p}$是一个没有严格介于它们之间的素数。我们证明$\operatorname{ht}(\mathfrak{q}) \le n - 1$。这已足够。设$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s = \mathfrak{p}$是一个满足$s \ge 1$的链。具有$\mathfrak{p}_{s - 1} \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$的素数$\mathfrak{q}$构成一个非空集合，由于$A$是诺特环，该集合有最大元。这个最大元与$\mathfrak{p}$之间没有严格介于它们之间的素数，且它的高度至少为$s - 1$。因此$s - 1 \le n - 1$。

*更换生成元。* 由于 $\mathfrak{p}$ 是 $I$ 上的极小素理想，某个生成元不在 $\mathfrak{q}$ 中，记为 $x_n$。包含 $\mathfrak{q} + (x_n)$ 的唯一素理想是 $\mathfrak{p}$，所以 $\operatorname{rad}(\mathfrak{q} + (x_n)) = \mathfrak{p}$。由 @prop:nart-radical-power，存在 $r \ge 1$ 使得 $\mathfrak{p}^r \subseteq \mathfrak{q} + (x_n)$。因此对 $i < n$，
$$ x_i^r = y_i + a_i x_n , \qquad y_i \in \mathfrak{q} , \ a_i \in A . $$ {#eq:kpit-change}
令 $J = (y_1, \dots, y_{n - 1}) \subseteq \mathfrak{q}$。包含 $J$ 和 $x_n$ 的素理想包含每个 $x_i^r$，因而包含 $I$，所以等于 $\mathfrak{p}$。

*归纳。* 因此在 $A/J$ 中，素理想 $\mathfrak{p}/J$ 是关于 $x_n$ 的类所生成主理想的极小素理想。由 @thm:kpit-principal，它的高度至多为 $1$。它严格包含 $\mathfrak{q}/J$，所以 $\mathfrak{q}/J$ 的高度为 $0$，即 $\mathfrak{q}$ 是 $J$ 上的极小素理想。由于 $J$ 有 $n - 1$ 个生成元，由归纳假设得 $\operatorname{ht}(\mathfrak{q}) \le n - 1$。
:::

::: lean thm:kpit-height
:::

@eq:kpit-change的技巧以$x_1, \dots, x_{n - 1}$换为$y_i$的$\mathfrak{q}$的元素，而$\mathfrak{p}$是$(y_1, \dots, y_{n - 1}, x_n)$上唯一的素元。例如，设$A = k[x, y]_{(x, y)}$，$\mathfrak{p} = (x, y)$和$\mathfrak{q} = (y^2 - x^3)$，其中$\mathfrak{p}$下方的一个素元，生成元为$x_1 = y$和$x_2 = x$。则$x \notin \mathfrak{q}$，且$y^2 = (y^2 - x^3) + x^2 \cdot x$是@eq:kpit-change与$r = 2$的组合。因此$y_1 = y^2 - x^3$，且$\mathfrak{q}$是该单个元素上的极小元。故$\operatorname{ht}(\mathfrak{q}) \le 1$和$\operatorname{ht}(\mathfrak{p}) \le 2$。

@fig:kpit-cutting 展示了其几何意义。在代数闭域上，每个方程将使一个分支的维数至多降低 1。

::: figure fig:kpit-cutting {fig=a7-kpit-cutting width=0.9}
用方程切割立体。在 (a) 中，$\mathbb{R}^3$ 中有一个维数为 $3$ 的立体方块。在 (b) 中，方程 $z = x^2 + y^2$ 把它切成一个曲面；在 (c) 中，第二个方程 $z = 1$ 又把该曲面切成一个圆。由 @thm:kpit-height，关于 $n$ 个元素的每个极小素理想的高度至多为 $n$。
:::

## 局部环的维数有限

设 $(A, \mathfrak{m}, k)$ 为诺特局部环。每条素理想链都可延伸到以 $\mathfrak{m}$ 结束，所以 $\dim A = \operatorname{ht}(\mathfrak{m})$。由 A6，@prop:jrad-minimal-generators，$\mathfrak{m}$ 的最少生成元个数为 $\dim_k \mathfrak{m}/\mathfrak{m}^2$。

::: corollary cor:kpit-local-finite (局部环的维数有限)
1. 诺特局部环 $(A, \mathfrak{m}, k)$ 有
$$ \dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2 < \infty . $$ {#eq:kpit-embedding-bound}
2. 诺特环的每个素理想 $\mathfrak{p}$ 都有有限高度，至多为 $\mathfrak{p}$ 的生成元个数。
:::

::: lean cor:kpit-local-finite
:::

证明见 @exr:kpit-local-finite。这兑现了第 1 章的一个承诺。诺特环本身的维数仍可能是无限的，正如下面那个例子所示（@sec:kpit-examples）。对在 $(x, y)$ 处局部化的 $k[x, y]$，@eq:kpit-embedding-bound 的两边都等于 $2$。对于尖点 $A = k[x, y]_{(x, y)}/(y^2 - x^3)$，左边是 $1$，右边是 $2$，因为 $y^2 - x^3 \in \mathfrak{m}^2$。第 11 章研究其中两边相等的局部环，即正则局部环。

::: check chk:kpit-height
1. 设 $\mathfrak{p}$ 是 $k[x_1, \dots, x_5]$ 中包含 $(f, g)$ 的极小素理想。问 $\mathfrak{p}$ 的高度可以是多少？
2. 证明中，为什么某个生成元 $x_i$ 不在 $\mathfrak{q}$ 中？
:::
