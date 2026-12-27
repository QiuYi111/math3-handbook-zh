---
title: 有限交集性质与乘积
---

空间$K$的开覆盖是一族开集，其并集是$K$。它们的补集是闭集，交集为空。所以，关于开集和并集的紧性陈述，可以改写成关于闭集和交集的陈述。这一改写给出了第3章预告的嵌套区间的紧性形式。

::: definition def:cpt-fip (有限交集性质)
若集合族$(F_i)_{i \in I}$的每个有限子族交集都非空，即对所有$i_1, \dots, i_n \in I$都有$F_{i_1} \cap \dots \cap F_{i_n} \ne \emptyset$，就称它具有**有限交集性质**。
:::

::: lean def:cpt-fip
:::

$[n, \infty)$ 的闭集与 $\mathbb{R}$ 的闭集，结合 $n \ge 1$，具有有限交集性质，因为它们的有限交集就是具有最大 $n$ 的那个。它们的交集为空。在 $(0, 1]$ 中，闭集 $(0, 1/n]$ 的行为也相同。这两个空间都不满足紧性，下一条命题说明了原因。

::: proposition prop:cpt-fip (用闭集表示的紧致性)
度量空间$K$是紧集，当且仅当：$K$中每个具有有限交集性质的闭集族，交集都非空。
:::

::: proof
设$K$是紧集，$(F_i)$是$K$的一族闭集，且具有有限交集性质。假设$\bigcap_i F_i$为空。集合$U_i = K \setminus F_i$是开集，它们的并是$K \setminus \bigcap_i F_i = K$。有限子覆盖$U_{i_1}, \dots, U_{i_n}$给出$F_{i_1} \cap \dots \cap F_{i_n} = K \setminus (U_{i_1} \cup \dots \cup U_{i_n}) = \emptyset$。这与有限交集性质矛盾。

反之，设 $(U_i)$ 是 $K$ 的一个开覆盖，且没有有限子覆盖。集合 $F_i = K \setminus U_i$ 是闭集。有限交 $F_{i_1} \cap \dots \cap F_{i_n}$ 是 $U_{i_1} \cup \dots \cup U_{i_n}$ 的补集，而它并非整个 $K$，因此非空。但 $\bigcap_i F_i = K \setminus \bigcup_i U_i$ 是空集。所以条件不成立。
:::

::: lean prop:cpt-fip
:::

一个非空集合的嵌套序列具有有限交集性质，因为它们的有限个交集是其中最小的一个。这给出了嵌套区间的紧致形式。

::: corollary cor:cpt-nested-compact (嵌套紧集)
设$K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$是度量空间$X$中的非空紧集。则$\bigcap_n K_n$是非空且紧的。
:::

::: proof
每个$K_n$由@prop:cpt-closed-bounded可知是$X$中的闭集，所以它是紧空间$K_1$中的闭集。这些集合嵌套且非空，因此具有有限交集性质。对空间$K_1$应用@prop:cpt-fip，可知它们的交集非空。该交集是闭集，且包含在$K_1$内，所以由@prop:cpt-closed-subset可知它是紧集。
:::

::: lean cor:cpt-nested-compact
:::

与康托尔交集定理（@thm:cmpl-cantor-intersection）比较。该定理需要空间完备，且直径趋于$0$，并且恰好有一个公共点。这里，集合的紧性代替了这两个条件，交集可以很大，如@fig:cpt-fip所示。对于闭有界区间$K_n = [a_n, b_n]$，该推论完整地给出了N1（@prop:reals-nested-intervals）中的嵌套区间性质，对区间长度没有限制。

::: figure fig:cpt-fip {fig=n3-cpt-fip width=1}
平面中的嵌套紧集$K_1 \supseteq K_2 \supseteq K_3 \supseteq \cdots$，每个都是闭椭圆盘，随着$n$增大，颜色加深。它们的直径不趋于$0$。交集用彩色画出，是一个完整的椭圆盘，而不是一个点。
:::

## 两个空间的乘积

设$X$和$Y$为度量空间，且给$X \times Y$赋予@def:ms-product-metric的三种乘积度量之一$d_1$$d_2$或$d_\infty$。由@eq:ms-product-comparison可知，这三个度量具有相同的收敛序列。对于$d_\infty$，序列$(x_n, y_n)$收敛于$(x, y)$当且仅当$x_n \to x$在$X$中且$y_n \to y$在$Y$中，因为$d_\infty$是两个距离中的较大者。

::: proposition prop:cpt-product-two (两个紧致空间的乘积)
如果$X$和$Y$是紧致度量空间，则对三种乘积度量，$X \times Y$都是紧致的。
:::

::: proof
我们证明$X \times Y$是序列紧致的，并使用@thm:cpt-sequential-equivalence。设$(x_n, y_n)$是$X \times Y$中的一个序列。由于$X$是序列紧致的，存在一个子列$(x_{n_k})$在$X$中收敛。由于$Y$是序列紧致的，序列$(y_{n_k})$存在一个子列$(y_{n_{k_j}})$在$Y$中收敛。序列$(x_{n_{k_j}})$是收敛序列的子列，因此它仍然收敛。所以$(x_{n_{k_j}}, y_{n_{k_j}})$在$X \times Y$中收敛。
:::

::: lean prop:cpt-product-two
:::

由归纳法可知，有限多个紧空间的积是紧的。这给出了立方体$[-R, R]^m$为紧的第三个证明，因为这些立方体是$\mathbb{R}^m$个$m$个紧区间的积。

## 可数积

对于无穷多个因子，乘积度量$d_1$、$d_2$和$d_\infty$可能取无穷值。如果权重下降得足够快，其加权和就能避免这一点。

::: theorem thm:cpt-countable-product (可数个紧空间的乘积)
对每个$n \ge 1$，设$(X_n, d_n)$是一个度量空间，设$X$是由序列$x = (x_1, x_2, \dots)$组成的集合，其中对每个$n$都有$x_n \in X_n$。定义
$$ d(x, y) = \sum_{n=1}^{\infty} 2^{-n} \min\big(d_n(x_n, y_n), 1\big) . $$ {#eq:cpt-product-metric}

1. 函数$d$是$X$上的一个度量。当且仅当对每个$n$都有$x^{(k)}_n \to x_n$在$X_n$中成立时，$X$中的序列$(x^{(k)})$关于度量$d$收敛于$x$。
2. 如果每个$X_n$是紧致的，那么$X$是紧致的。
:::

::: proof
*第一部分.* 该级数的各项至多为$2^{-n}$，因此级数收敛，且$d(x, y) \le 1$。由@exr:ms-truncated-metric，每个函数$\min(d_n, 1)$都是$X_n$上的一个度量。所以该级数的各项是对称的，并且满足三角不等式，它们的和也一样。和等于$0$仅当每一项都等于$0$，也就是当$x = y$时。

若$d(x^{(k)}, x) \to 0$，则$\min(d_n(x^{(k)}_n, x_n), 1) \le 2^n d(x^{(k)}, x) \to 0$，因此对每个$n$都有$x^{(k)}_n \to x_n$。反之，假设每一项都收敛，并设$\varepsilon > 0$。选取$N$使$2^{-N} < \varepsilon/2$，从而$n > N$的各项之和小于$\varepsilon/2$。对每个$n \le N$，存在一个$k_n$，使得当$k \ge k_n$时$d_n(x^{(k)}_n, x_n) < \varepsilon/2$。对$k \ge \max(k_1, \dots, k_N)$，前$N$项之和小于$\tfrac{\varepsilon}{2} \sum_{n \le N} 2^{-n} < \varepsilon/2$。所以$d(x^{(k)}, x) < \varepsilon$。

*第二部分.* 设$(x^{(k)})$是$X$中的一个序列。我们找一个子列，使它每个坐标都收敛。由于$X_1$是序列紧的，存在一个无限指标集$N_1$，使得第一坐标$x^{(k)}_1$沿它收敛。由于$X_2$是序列紧的，存在一个无限集$N_2 \subseteq N_1$，使得第二坐标也沿它收敛。如此继续，我们得到无限集$N_1 \supseteq N_2 \supseteq \cdots$，其中坐标$1, \dots, n$沿$N_n$收敛。

现在取对角线。选取$k_1 \in N_1$，再选取$k_{j+1} \in N_{j+1}$使$k_{j+1} > k_j$。对固定的$n$，满足$j \ge n$的指标$k_j$都在$N_n$中，并且递增。因此，序列$(x^{(k_j)}_n)_{j \ge n}$是第$n$个坐标沿$N_n$的收敛序列的子列，所以它收敛。由第1部分，$(x^{(k_j)})$在$X$中收敛。所以$X$是序列紧的，再由@thm:cpt-sequential-equivalence知它是紧的。
:::

第2部分的证明是康托尔对角线论证的一种新用法。在F1中，它构造出一串数字，与列表（@thm:cantor-diagonal）中的每一串都不同。这里，它构造出一个子列，同时适用于所有坐标。@prop:cpt-rm-sequential的有限维证明每处理一个坐标就换一个新的子列，经过$m$步后停止。而对角线方法在一个序列中完成了无限多步。

::: example ex:cpt-products (紧空间的乘积)
1. 由0和1组成的无限序列的集合$\{0, 1\}^{\mathbb{N}}$，在度量$d(\sigma, \tau) = \sum_n 2^{-n} |\sigma_n - \tau_n|$下是紧的。每个因子$\{0, 1\}$都是有限的，因此是紧的。两个序列若前$n$项相同，则它们的距离至多为$2^{-n}$。@sec:cpt-cantor-set在$[0, 1]$中找到了这个空间的一个副本。
2. 所有项都在$[0, 1]$中的序列组成的集合$[0, 1]^{\mathbb{N}}$，关于度量@eq:cpt-product-metric是紧的。它不在$\ell^2$中，其中的单位向量$e^{(n)}$收敛到$0$，因为每个坐标都收敛。
3. 希尔伯特立方体是区间$[0, 1/n]$的乘积。在它上面，度量@eq:cpt-product-metric和$\ell^2$中的度量$d_2$有相同的收敛序列（@exr:cpt-hilbert-diagonal）。这给出了@prop:cpt-hilbert-cube的第二个证明。
:::

G1中的吉洪诺夫定理指出，只要对乘积上的开集采用合适的定义，任意多个紧空间的乘积都是紧的。当因子不可数多时，不存在度量，证明需要借助选择公理来代替对角线论证。

::: check chk:cpt-products
1. 证明闭集$F_n = \{ x \in \ell^2 : d_2(x, 0) \le 1, \ x_1 = \dots = x_n = 0 \}$是嵌套且非空的。它们的交集是什么？
2. 在$\ell^2$中，令$G_n = \{ e^{(k)} : k \ge n \}$。证明集合$G_n$是闭的、有界的、嵌套的且非空的，且它们的交集为空。为何这不违背@cor:cpt-nested-compact？
3. 在$\{0, 1\}^{\mathbb{N}}$中，序列$0, 0, 0, \dots$和序列$1, 1, 1, \dots$之间的距离是多少？$\sigma$与只在第$n$位与$\sigma$不同的序列之间呢？
:::
