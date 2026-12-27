---
title: 正则参数系
标签：sec:rlr-parameters
---

## 某点的坐标

::: definition def:rlr-regular-parameters (正则参数系)
设$(A, \mathfrak{m}, k)$是维数为$d$的正则局部环。$A$的一个**正则参数系**是$d$个元素$x_1, \dots, x_d$，它们生成$\mathfrak{m}$。
:::

::: lean def:rlr-regular-parameters
:::

它是参数系，而定义要求更多。在$k[x, y]_{(x, y)}$中，序列$x, y^2$是参数系，但不是正则参数系。由@prop:rlr-dim-edim知，$\mathfrak{m}$中的$d$个元素构成正则参数系，当且仅当它们的类构成$\mathfrak{m}/\mathfrak{m}^2$的一组基。对离散赋值环，正则参数系是一个元素，即一个一致化元。

::: proposition prop:rlr-quotient (正则商)
设$(A, \mathfrak{m}, k)$是一个维数为$d$的正则局部环。

1. 设$x_1, \dots, x_i \in \mathfrak{m}$。以下三个条件等价。环$A/(x_1, \dots, x_i)$是维数为$d - i$的正则局部环。$x_1, \dots, x_i$在$\mathfrak{m}/\mathfrak{m}^2$中的类线性无关。元素$x_1, \dots, x_i$是$A$的正则参数系的一部分。
2. 设$I \subseteq \mathfrak{m}$是理想，且$A/I$是正则的。则$I$由$A$的一个正则参数系的部分生成。
:::

::: proof
1. 线性无关的类可扩充为$\mathfrak{m}/\mathfrak{m}^2$的一组基，而基的提升元素构成一个正则参数系。因此后两个条件等价。令$B = A/(x_1, \dots, x_i)$，设$w$是这些类张成空间的维数。由@lem:rlr-cut得$\operatorname{edim} B = d - w \ge d - i$。若$B$是维数为$d - i$的正则局部环，则$w = i$，且这些类线性无关。反过来，设$w = i$。由@prop:hsam-parameters-exist得$\dim B \ge d - i = \operatorname{edim} B$。由于$\dim B \le \operatorname{edim} B$，$B$是维数为$d - i$的正则局部环。
2. 设$W$是$I$在$\mathfrak{m}/\mathfrak{m}^2$中的像，并设$i = \dim_k W$。由@lem:rlr-cut得$\dim A/I = \operatorname{edim} A/I = d - i$。选取$x_1, \dots, x_i \in I$，使它们的类构成$W$的一组基。由第1部分，$B = A/(x_1, \dots, x_i)$是维数为$d - i$的正则局部环，再由@thm:rlr-domain知它是整环。设$J = I/(x_1, \dots, x_i)$，它是$B$的理想，且满足$B/J = A/I$。若$J \neq 0$，取$B$中包含$J$的素理想链，其长度为$\dim B/J$。$B$的素理想$0$不包含$J$，所以加上它可使链变长，从而$\dim B > \dim B/J = d - i$，这是不可能的。因此$J = 0$且$I = (x_1, \dots, x_i)$。
:::

::: lean prop:rlr-quotient
:::

::: corollary cor:rlr-hypersurface (除以一个元素)
设$A$是正则局部环，且$f \in \mathfrak{m}$非零。则$A/(f)$是正则局部环，当且仅当$f \notin \mathfrak{m}^2$。
:::

::: proof
$A$是一个区域，因此$\dim A/(f) = \dim A - 1$（@prop:hsam-hypersurface）。由@lem:rlr-cut可知，$\operatorname{edim} A/(f)$对$f \notin \mathfrak{m}^2$是$\dim A - 1$，对$f \in \mathfrak{m}^2$是$\dim A$。
:::

::: lean cor:rlr-hypersurface
:::

以@prop:rlr-polynomial-local为前提，即可解决所有域上的超曲面问题。设$P = k[x_1, \dots, x_n]$，且$f \ne 0$位于$P$的一个极大理想$\mathfrak{n}$中。$P/(f)$在$\mathfrak{n}$处的局部环是正则的，当且仅当$f$不在$\mathfrak{n}^2P_{\mathfrak{n}}$中。

正如@fig:rlr-parameters所提示的，一个正则参数系一次将$A$的维数降低一维。途中经过的每个环$A/(x_1, \dots, x_i)$都是正则局部环，因此是整环。因此这些素理想
$$ 0 \subset (x_1) \subset (x_1, x_2) \subset \dots \subset (x_1, \dots, x_d) = \mathfrak{m} $$ {#eq:rlr-chain}
构成一个长度为$d$的链。在每个商环中，下一个$x_{i+1}$都是非零因子。

::: figure fig:rlr-parameters {fig=a7-rlr-parameters width=0.6}
光滑曲面在某点附近，曲面上有两条曲线$x_1 = 0$和$x_2 = 0$，在该点沿不同方向相交。函数$x_1$和$x_2$构成一个正则参数系。除以其中一个，得到一条曲线的局部环；同时除以两个，则得到该点。
:::

## 完备化

::: proposition prop:rlr-completion (正则性与完备化)
设$(A, \mathfrak{m}, k)$为诺特局部环，其$\mathfrak{m}$-进完备化为$\hat A$。则$A$正则当且仅当$\hat A$正则。此时，$A$的一个正则参数系也是$\hat A$的一个正则参数系。
:::

::: proof
由@thm:acmp-noetherian和@prop:acmp-local可知，$\hat A$是诺特局部环，极大理想为$\hat{\mathfrak{m}} = \mathfrak{m}\hat A$，剩余域为$k$。由@prop:acmp-complete知，$\hat A/\hat{\mathfrak{m}}^2 \cong A/\mathfrak{m}^2$。这两个环的极大理想一一对应，因此$\hat{\mathfrak{m}}/\hat{\mathfrak{m}}^2 \cong \mathfrak{m}/\mathfrak{m}^2$，且$\operatorname{edim} \hat A = \operatorname{edim} A$。另外，$\dim \hat A = \dim A$（@cor:hsam-completion）。这就证明了第一个结论。若$x_1, \dots, x_d$生成$\mathfrak{m}$，则它们也生成$\mathfrak{m}\hat A$。
:::

::: lean prop:rlr-completion
:::

所以正则局部环的完备化仍是整环（@thm:rlr-domain）。这比$A$中的同样说法更强。在@ex:rlr-two-branches中，节点的局部环是整环；但在$\operatorname{char} k \ne 2$时，它的完备化不是整环。从这个意义上说，经过正则点的只有一条分支。

例如，$k[x, y]_{(x, y)}$和$x^2 + y^2 + z^2 = 1$在$\mathbb{Q}$上于$(0, 0, 1)$处的局部环都是$2$维的正则局部环。两者的完备化都是$k[[X, Y]]$，其中$k = \mathbb{Q}$。一般来说，一个$d$维的正则局部环，若含有一个在商映射下同构于其剩余域的域，则其完备化为$k[[X_1, \dots, X_d]]$（@exr:rlr-completion）。

::: check chk:rlr-parameters
1. $(x + y, x - y)$、$(x + y^2, y)$和$(x, xy)$中，哪些是$\mathbb{Q}[x, y]_{(x, y)}$的正则参数系？
2. 对于哪些素数$p$，$\mathbb{Z}[x]_{(p, x)}/(x^2 - p)$是正则的？对于哪些素数，$\mathbb{Z}[x]_{(p, x)}/(x^2 - p^2)$是正则的？
3. 对$\mathbb{Z}[x]_{(p, x)}$，取$x_1 = p$，写出@eq:rlr-chain中的链。
:::
