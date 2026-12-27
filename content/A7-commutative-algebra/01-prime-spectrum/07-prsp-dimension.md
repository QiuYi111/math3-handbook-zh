---
title: 克鲁尔维数
---

一个点位于一条曲线上，而一条曲线位于一个曲面上。在@fig:prsp-opening中，闭点$(2, x)$位于纤维$V(2)$上，而该纤维包含在整体曲面$V(0)$之中。由@thm:prsp-irreducible，这些不可约闭集就是素理想$(2, x) \supsetneq (2) \supsetneq (0)$。计算这类链中的步数，就为每个环给出了一个维数。

::: definition def:prsp-chain (素理想链)
环$A$中长度为$n$的**素理想链**，是指由$A$的素理想组成的序列$\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_n$。
:::

::: lean def:prsp-chain
:::

实际计入长度的是严格包含的次数，而不是素理想的个数。一个素理想构成一条长度为$0$的链。

::: definition def:prsp-krull-dimension (克鲁尔维数)
非零环$A$的**克鲁尔维数**$\dim A$是其$A$中所有素理想链长度的上确界。它可以是数$0, 1, 2, \dots$，也可以是$\infty$。对于零环，我们规定$\dim 0 = -\infty$。
:::

::: lean def:prsp-krull-dimension
:::

::: definition def:prsp-height (素理想的高度)
$A$的素理想$\mathfrak{p}$的**高度**是终止于$\mathfrak{p}$的素理想链$\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$长度的上确界$\operatorname{ht}(\mathfrak{p})$。
:::

::: lean def:prsp-height
:::

零环没有链，空集的上确界是 $-\infty$。$\mathfrak{p}$ 的高度从 $\mathfrak{p}$ 向下看，极小素理想就是高度为 $0$ 的素理想。第二章表明，$\operatorname{ht}(\mathfrak{p})$ 是一个环的维数，这个环只看得到 $\mathfrak{p}$ 内部的素理想，即 $\mathfrak{p}$ 处的局部化。

::: example ex:prsp-dim-small (维数为 0 和 1 的环)
一个域只有一个素理想 $(0)$，所以它的维数是 $0$。环 $k[x]/(x^2)$ 也只有一个素理想，所以它的维数也是 $0$。环 $\mathbb{Z}/12$ 有素理想 $(2)$ 和 $(3)$，两者互不包含，所以 $\dim\mathbb{Z}/12 = 0$。维数为 $0$ 的环，是每个素理想都是极大理想的环。

设 $A$ 是主理想整环，但不是域，例如 $\mathbb{Z}$ 或 $k[x]$。一个非零素理想是 $(p)$，其中 $p$ 不可约，并且它是极大理想（A4，@prop:ufd-pid-irreducible-maximal）。因此，每个链的形式为 $(0) \subsetneq (p)$，或者比它更短。一个非零非单位属于某个极大理想，而这个极大理想不是 $(0)$，所以这样的链存在，并且 $\dim A = 1$。这里 $\operatorname{ht}(0) = 0$，并且 $\operatorname{ht}(p) = 1$。
:::

由 @thm:prsp-irreducible 可知，素理想链 $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$ 与不可约闭集的链 $V(\mathfrak{p}_0) \supsetneq \dots \supsetneq V(\mathfrak{p}_n)$ 是一回事。所以 $\dim A$ 是 $\operatorname{Spec} A$ 中不可约闭子集链长度的上确界。这个定义对任意拓扑空间都有意义。Mathlib 把它表述为 `topologicalKrullDim`，并证明对谱而言它等于 `ringKrullDim`。对于 $\operatorname{Spec}\mathbb{Z}$，最长的链是 $\operatorname{Spec}\mathbb{Z} \supsetneq \{(p)\}$，长度为 $1$，所以 $\operatorname{Spec}\mathbb{Z}$ 是一条曲线。

::: proposition prop:prsp-dim-zx ($\mathbb{Z}[x]$的维度)
$\dim\mathbb{Z}[x] = 2$.
:::

::: proof
链 $(0) \subsetneq (2) \subsetneq (2, x)$ 的长度为 $2$。这里 $(2)$ 是素理想，因为 $\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$ 是整环；$(2, x)$ 是极大理想，因为 $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$。包含是严格的，因为 $x \notin (2)$ 且 $2 \neq 0$。所以 $\dim\mathbb{Z}[x] \ge 2$。

为了证明反向不等式，我们使用 @exr:prsp-dim-zx 所证明的两个事实。第一，一个非零素理想 $P$ 若满足 $P \cap \mathbb{Z} = 0$，则它是 $(f)$，其中 $f$ 是正次数的不可约多项式。第二，每一个严格包含这样得到的 $(f)$ 的素理想，都包含一个素数。设 $P_0 \subsetneq \dots \subsetneq P_n$ 为一条链。理想 $P_i \cap \mathbb{Z}$ 是 $\mathbb{Z}$ 中的素理想，并且随 $i$ 增大而递增，所以前面几个是 $0$，其余的都是理想 $(p)$。由第二个事实，链中至多有两个素理想与 $\mathbb{Z}$ 的交是 $0$，即 $(0)$ 和一个形如 $(f)$ 的素理想。满足 $P_i \cap \mathbb{Z} = (p)$ 的素理想位于 $V(p) \cong \operatorname{Spec}\mathbb{F}_p[x]$ 中，而它的维数是 $1$，所以这样的素理想至多有两个。如果有两个，那么较小的那个是 $(p)$，即纤维的一般点。所以一条长度为 $3$ 的链会是 $(0) \subsetneq (f) \subsetneq (p) \subsetneq P_3$。于是 $p$ 整除 $f$，而这对正次数的不可约 $f$ 是不可能的。所以 $n \le 2$。
:::

::: lean prop:prsp-dim-zx
:::

同样的计数说明了三种点分别是什么。闭点 $(p, f)$ 的高度为 $2$，素理想 $(p)$ 和 $(f)$ 的高度为 $1$，而 $(0)$ 的高度为 $0$。@fig:prsp-chain 把证明中的链画成曲面、曲线和一个点。

::: figure fig:prsp-chain {fig=a7-prsp-chain width=0.9}
$\operatorname{Spec}\mathbb{Z}[x]$ 中的链 $(0) \subsetneq (2) \subsetneq (2, x)$，看作闭集时依次是：整个曲面 $V(0)$，$2$ 上的纤维 $V(2)$，以及闭点 $V(2, x)$。长度为 $2$ 的素理想链就是长度为 $2$ 的不可约闭集链。
:::

::: proposition prop:prsp-height-dim (高度与维度)
对于环$A$中的每一个素理想$\mathfrak{p}$，
$$ \operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A . $$ {#eq:prsp-height-dim}
:::

::: proof
取 $A$ 中的链 $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{p}$，以及 $A/\mathfrak{p}$ 中的链 $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$。由对应定理，$A$ 的素理想 $\mathfrak{p} \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$ 对应于 $\mathfrak{p}'_i/\mathfrak{p}$，即 $\mathfrak{q}_i$。于是 $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$；如果 $\mathfrak{p}'_0$ 等于 $\mathfrak{p}$，就把它去掉，得到长度至少为 $r + s$ 的链。所以 $r + s \le \dim A$。对两条链取上确界，得 @eq:prsp-height-dim。
:::

::: lean prop:prsp-height-dim
:::

这个不等式可以取严格不等号。设 $A = k[x] \times k$。由 @eq:prsp-spec-product 知，$\operatorname{Spec} A$ 是一条直线再加一个点，即素理想 $\mathfrak{p} = k[x] \times 0$。于是 $\dim A = 1$，而 $\operatorname{ht}(\mathfrak{p}) = 0$ 且 $\dim A/\mathfrak{p} = \dim k = 0$。对于有限型域上的整环，第六章表明等号成立。

## 多项式环

在 $k[x_1, \dots, x_n]$ 中，链
$$ (0) \subsetneq (x_1) \subsetneq (x_1, x_2) \subsetneq \dots \subsetneq (x_1, \dots, x_n) $$ {#eq:prsp-poly-chain}
的长度为 $n$。每个理想都是素理想，因为对 $(x_1, \dots, x_i)$ 的商环是 $k[x_{i + 1}, \dots, x_n]$，它是整环。包含是严格的，因为 $x_{i + 1} \notin (x_1, \dots, x_i)$，令 $x_1 = \dots = x_i = 0$ 即可看出。所以 $\dim k[x_1, \dots, x_n] \ge n$。第六章证明了等号成立。含无穷多个变量的环 $k[x_1, x_2, \dots]$ 对每个这样的 $n$ 都包含链 @eq:prsp-poly-chain，所以它的维数是 $\infty$，尽管它是整环。

第七章说明了诺特环的每一个素理想都有有限高度，并给出了 Nagata 的一个无限维诺特环的例子。

::: check chk:prsp-dimension
1. 求 $\dim\mathbb{Z}/n$ 的值（$n \ge 2$），以及 $\dim(\mathbb{Z} \times \mathbb{Z})$。
2. 求$\mathbb{Z}[x]$中链长为$2$且终点在$(3, x^2 + 1)$的链的高度。
3. 在$k[x, y, z]$中找出一条长度为$3$的链，从$(0)$出发，并经过$(xy - z)$。
:::
