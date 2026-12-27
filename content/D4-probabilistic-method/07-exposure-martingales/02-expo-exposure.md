---
title: 边与顶点暴露
---

一个关于$G(n, p)$的函数，是关于$N = \binom{n}{2}$个独立指标的函数，每个顶点对对应一个指标。我们按固定顺序揭示这些指标，并跟踪函数的条件均值。这就得到一个鞅，它从均值开始，最终取到函数值。

## 暴露鞅

以下总按如下顺序排列$[n]$的点对：
$$ \{1, 2\}, \ \{1, 3\}, \ \{2, 3\}, \ \{1, 4\}, \ \{2, 4\}, \ \{3, 4\}, \ \{1, 5\}, \ \dots , $$
先按较大的顶点，再按较小的顶点。把它们记为$e_1, \dots, e_N$。前$\binom{i}{2}$个点对是$[i]$内部的点对。对于顶点集为$[n]$的图$G$，令$I_j(G)$当$e_j$是$G$的边时为1，否则为0。

::: definition def:expo-exposure (暴露鞅 {lean="none: 图 `G(n, p` 的暴露滤子)` need the coordinates of `binomialRandom`, not in Mathlib"}
设$f$是以$[n]$为顶点集的图上的实值函数，并令$G = G(n, p)$。

1. 对$0 \le i \le N$，令$\mathcal{F}_i = \sigma(I_1(G), \dots, I_i(G))$，且$X_i = \mathbb{E}[f(G) \mid \mathcal{F}_i]$。序列$X_0, \dots, X_N$是$f$的**边暴露鞅**。
2. 对$1 \le i \le n$，令$\mathcal{F}'_i = \mathcal{F}_{\binom{i}{2}}$，即$[i]$内部的点对的$\sigma$-代数，并令$Y_i = \mathbb{E}[f(G) \mid \mathcal{F}'_i]$。序列$Y_1, \dots, Y_n$是$f$的**顶点暴露鞅**。
:::

两者都是$f$的**暴露鞅**。空间是有限的，所以条件期望就是平均（P1，@def:conditional-expectation）。对$a \in \{0, 1\}^i$，令$g_i(a)$为在固定$I_j(G) = a_j$的条件下，$f$在$G(n, p)$上的平均，其中$j \le i$：
$$ g_i(a) = \sum_{b \in \{0, 1\}^{N - i}} f(G_{a b}) \, p^{|b|} (1 - p)^{N - i - |b|} , $$ {#eq:expo-average}
其中$G_{ab}$是带有指示量$a_1, \dots, a_i, b_1, \dots, b_{N - i}$的图，$|b|$是$b$中1的个数。则$X_i = g_i(I_1(G), \dots, I_i(G))$，且$Y_i = X_{\binom{i}{2}}$。

::: proposition prop:expo-doob-exposure (暴露鞅是多布鞅。) {lean="none: rests on def:expo-exposure"}
设$f$和$G$如@def:expo-exposure所述。

1. $(X_i)$是关于滤子$(\mathcal{F}_i)$的鞅，且$X_0 = \mathbb{E}[f(G)]$，$X_N = f(G)$。
2. $(Y_i)$是关于$(\mathcal{F}'_i)$的鞅，且$Y_1 = \mathbb{E}[f(G)]$，$Y_n = f(G)$。
3. 若每当$H$和$H'$恰好在一对顶点上不同时都有$|f(H) - f(H')| \le 1$，则对$1 \le i \le N$有$|X_i - X_{i-1}| \le 1$。若每当$H$和$H'$仅在包含同一个顶点的各对上不同时都有$|f(H) - f(H')| \le 1$，则对$2 \le i \le n$有$|Y_i - Y_{i-1}| \le 1$。
:::

::: proof
1. $\sigma$-代数$\mathcal{F}_i$递增，因此构成一个滤子（P3，@def:mart-filtration）。$X_i$是有界变量$f(G)$在给定$\mathcal{F}_i$下的条件期望，所以$(X_i)$是P3第4部分的Doob鞅，@prop:mart-examples。$\sigma$-代数$\mathcal{F}_0$是平凡代数，所以$X_0 = \mathbb{E}[f(G)]$。所有配对的指示变量决定$G$，所以$X_N = f(G)$。

2. $(\mathcal{F}'_i)$是$(\mathcal{F}_i)$的子序列，因此同样的论证适用。$[1]$内部没有配对，所以$\mathcal{F}'_1$是平凡代数。

3. 由@eq:expo-average及指示变量的独立性，得$g_{i-1}(a) = (1 - p) \, g_i(a, 0) + p \, g_i(a, 1)$。每个图$G_{a0b}$与$G_{a1b}$仅在配对$e_i$上不同，因此$|g_i(a, 1) - g_i(a, 0)| \le 1$。故$X_i - X_{i-1}$等于$p (g_i(a, 0) - g_i(a, 1))$或$(1 - p)(g_i(a, 1) - g_i(a, 0))$，其绝对值至多为1。对于顶点暴露，设$k = \binom{i - 1}{2}$和$r = i - 1$，表示配对$\{j, i\}$中满足$j < i$的数量。同样地，$g_k(a)$是值$g_{k + r}(a, c)$在$c \in \{0, 1\}^r$上的加权平均。两个这样的值相差至多1，因为各图仅在顶点$i$处的配对上不同。所以$Y_i = g_{k + r}(a, c)$距离它们的平均值$Y_{i-1}$不超过1。
:::

::: example ex:expo-clique-four (四个顶点的团数)
设$\omega(G)$为$G$的团数，即最大团的大小，并设$G = G(4, 1/2)$。在$[4]$上的64个图中，有1个满足$\omega = 1$，40个满足$\omega = 2$，22个满足$\omega = 3$，1个满足$\omega = 4$。因此$X_0 = \mathbb{E}[\omega(G)] = 151/64 \approx 2.36$。若$\{1, 2\}$是一条边，则还剩32个图，且$X_1 = 81/32$。增加或删除一条边使$\omega$至多改变1，因此每一步的变化幅度至多为1。@fig:expo-exposure展示了所有条件均值的树。
:::

::: figure fig:expo-exposure {fig=d4-expo-exposure width=1}
$G(4, 1/2)$的团数的边暴露鞅。每个条件期望是其两个子节点的平均值。标出的路径对应边为$\{1, 2\}, \{1, 3\}, \{1, 4\}, \{3, 4\}$的图（种子7）：$151/64, 81/32, 11/4, 19/8, 11/4, 5/2, 3$。
:::

@eq:expo-average给出的平均值给出了一种处理小图的算法。

::: algorithm alg:expo-exposure-path (暴露鞅的路径)
1. 对于每一个$x \in \{0, 1\}^N$，令$a[x] = f(G_x)$，其中$G_x$在$e_j$处有边当且仅当$x_j = 1$
2. 设$X_N = a[x^*]$，其中$x^*$保存给定图的指示变量。
3. 对于$k = N, N - 1, \dots, 1$：对每个$a[x]$（其$x$由前$k - 1$个指示变量索引），用$(1 - p) \, a[x, 0] + p \, a[x, 1]$替换它，并令$X_{k-1}$为$x^*$在其前$k - 1$个指示变量处的取值。
4. 返回 $X_0, \dots, X_N$
:::

该程序需要$2^N$个值，因此在$n = 7$处停止，结果为$N = 21$。

```go file=examples/D4/martingale/martingale.go region=exposure
// ExposurePath gives the edge exposure martingale X_0, ..., X_m of f for G(n, p) along the graph g, where n = g.N,
// m = C(n, 2) and the edges come in the order of Edges: X_i is the mean of f over G(n, p) given that the first i
// edges agree with g. The vertex exposure martingale at vertex i is X_{C(i, 2)}. It needs n <= MaxExposure and 0 <= p <= 1.
func ExposurePath(g Graph, p float64, f func(Graph) float64) ([]float64, error) {
    if g.N < 0 || g.N > MaxExposure {
        return nil, ErrSize
    }
    if !(p >= 0 && p <= 1) {
        return nil, ErrProb
    }
    edges := Edges(g.N)
    m := len(edges)
    // a[x] is f of the graph in which edge j is present when bit j of x is set.
    a := make([]float64, 1<<uint(m))
    h, _ := NewGraph(g.N)
    for x := range a {
        for v := range h.Adj {
            h.Adj[v] = 0
        }
        for j, e := range edges {
            if x>>uint(j)&1 == 1 {
                h.Toggle(e[0], e[1])
            }
        }
        a[x] = f(h)
    }
    // own holds the edges of g as a bit set in the same order.
    own := 0
    for j, e := range edges {
        if g.HasEdge(e[0], e[1]) {
            own |= 1 << uint(j)
        }
    }
    path := make([]float64, m+1)
    path[m] = a[own]
    for k := m - 1; k >= 0; k-- {
        // Average out edge k: then a[x] for x < 2^k is the mean given the edges 0, ..., k-1 of x.
        half := 1 << uint(k)
        for x := 0; x < half; x++ {
            a[x] = (1-p)*a[x] + p*a[x+half]
        }
        path[k] = a[own&(half-1)]
    }
    return path, nil
}
```

测试`TestExposurePath`对$G(4, 1/2)$上的团数运行该程序。它检查路径从均值开始，以$\omega$结束，且每一步变化至多1。它还检查@fig:expo-exposure的精确路径。

## 图的Lipschitz函数

@prop:expo-doob-exposure的第三部分提示了这两个条件的名称。

::: definition def:expo-lipschitz (边与顶点的Lipschitz函数)
设$f$为定义在顶点集为$[n]$的图上的实值函数。

1. 如果对所有仅在一对上不同的图$H$和$H'$都有$|f(H) - f(H')| \le 1$，则称$f$为**边Lipschitz函数**。
2. 如果存在$v \in [n]$，使得对所有在不含顶点$v$的每一对上取值都相同的图$H$和$H'$都有$|f(H) - f(H')| \le 1$，则称$f$为**顶点Lipschitz函数**。
:::

::: lean def:expo-lipschitz
:::

顶点Lipschitz函数是边Lipschitz的，因为一对顶点至少包含一个顶点。当$n \ge 3$时，边数是边Lipschitz的，但不是顶点Lipschitz的。色数是顶点Lipschitz的：如果$H$和$H'$在去掉顶点$v$后相同，给$H' - v$用$H - v$着色，给$v$一种新颜色，则$\chi(H') \le \chi(H - v) + 1 \le \chi(H) + 1$。同样的论证适用于团数和独立数。对于以两个图不同的顶点对个数或顶点个数为距离，它们是常数为1的Lipschitz映射（N3，@def:mcont-lipschitz）。

## 有界差不等式

下一个定理是本章的主要工具。

::: theorem thm:expo-bounded-differences (有界差分不等式) {lean="none: McDiarmid's inequality is not in Mathlib; the martingale proof is long"}
设$\xi_1, \dots, \xi_N$为独立随机变量，其中$\xi_k$在有限集$\Omega_k$中取值。设$f \colon \Omega_1 \times \cdots \times \Omega_N \to \mathbb{R}$，且$c_1, \dots, c_N \ge 0$满足：每当$x$和$x'$仅在坐标$k$上不同时，都有$|f(x) - f(x')| \le c_k$成立。设$C = \sum_{k=1}^N c_k^2 > 0$和$Z = f(\xi_1, \dots, \xi_N)$。则对每个$t > 0$，
$$ \mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-2t^2/C} \qquad \text{and} \qquad \mathbb{P}(Z - \mathbb{E}Z \le -t) \le e^{-2t^2/C} . $$ {#eq:expo-bounded-differences}
:::

::: proof
对$0 \le k \le N$和$x_j \in \Omega_j$，设$g_k(x_1, \dots, x_k) = \mathbb{E}[f(x_1, \dots, x_k, \xi_{k+1}, \dots, \xi_N)]$，这是一个有限和。设$M_k = g_k(\xi_1, \dots, \xi_k)$。则$M_0 = \mathbb{E}Z$和$M_N = Z$成立，且$(M_k)$是$Z$关于$\sigma(\xi_1, \dots, \xi_k)$的Doob鞅。

固定$k \ge 1$和$y = (x_1, \dots, x_{k-1})$。由于$\xi_k$与其他变量独立，$g_{k-1}(y) = \mathbb{E}[g_k(y, \xi_k)]$。令$h(\omega) = g_k(y, \omega) - g_{k-1}(y)$，其中$\omega \in \Omega_k$。则$\mathbb{E}[h(\xi_k)] = 0$。对于$\omega, \omega' \in \Omega_k$，差$g_k(y, \omega) - g_k(y, \omega')$是$f$在仅坐标$k$不同的点处的差的平均，因此$|h(\omega) - h(\omega')| \le c_k$。所以$h(\xi_k)$落在区间$[a, a + c_k]$中，其中$a = \min h$，由Hoeffding引理（P1，@lem:lln-hoeffding-lemma）可得
$$ \mathbb{E}\big[ e^{s h(\xi_k)} \big] \le e^{s^2 c_k^2/8} \qquad \text{for } s \in \mathbb{R} . $$
给定$(\xi_1, \dots, \xi_{k-1}) = y$，这一步$M_k - M_{k-1}$等于$h(\xi_k)$，且$\xi_k$的分布不变。对$y$求和，
$$ \mathbb{E}\big[ e^{s (M_k - M_0)} \big] = \sum_y \mathbb{P}\big( (\xi_1, \dots, \xi_{k-1}) = y \big) \, e^{s (g_{k-1}(y) - M_0)} \, \mathbb{E}\big[ e^{s h(\xi_k)} \big] \le e^{s^2 c_k^2/8} \, \mathbb{E}\big[ e^{s (M_{k-1} - M_0)} \big] . $$
对$k$归纳，得$\mathbb{E}[e^{s(Z - \mathbb{E}Z)}] \le e^{s^2 C/8}$。对于$s > 0$，马尔可夫不等式（P1，@thm:markov-inequality）给出$\mathbb{P}(Z - \mathbb{E}Z \ge t) \le e^{-st + s^2 C/8}$。取$s = 4t/C$得$e^{-2t^2/C}$。对于下尾，将其应用于$-f$，它满足同样的常数。
:::

对取值有限的独立随机变量之和，若$\xi_k \in [a_k, b_k]$，则该定理给出Hoeffding不等式（P1，@thm:hoeffding），其中$c_k = b_k - a_k$。P3第2部分（@prop:mart-azuma）给出指数$-t^2/(2C)$，小四倍，因为它用$|D_k| \le c_k$而非区间长度$c_k$来界每一步。P3的@exr:mart-mcdiarmid概述了同样的改进。该定理对任意可测空间中的变量也成立[@mcdiarmid1989]。

对于$G(n, p)$的函数，坐标有两种自然的选择。

::: corollary cor:expo-graph-lipschitz (随机图的Lipschitz函数) {lean="none: rests on thm:expo-bounded-differences"}
设$G = G(n, p)$，其中$n \ge 2$；设$N = \binom{n}{2}$，并设$\lambda > 0$。

1. 如果$f$是边Lipschitz的，则$\mathbb{P}\big( f(G) - \mathbb{E}f(G) \ge \lambda \sqrt{N} \big) \le e^{-2\lambda^2}$。
2. 如果$f$是顶点Lipschitz的，则$\mathbb{P}\big( f(G) - \mathbb{E}f(G) \ge \lambda \sqrt{n - 1} \big) \le e^{-2\lambda^2}$。

对于$\mathbb{P}(f(G) - \mathbb{E}f(G) \le -\lambda \sqrt{N})$和$\mathbb{P}(f(G) - \mathbb{E}f(G) \le -\lambda \sqrt{n - 1})$，同样的界也成立。
:::

::: proof
1. 取$N$个指示变量$I_j(G)$作为随机变量，其中$\Omega_j = \{0, 1\}$，$c_j = 1$。则$C = N$，取@thm:expo-bounded-differences中的$t = \lambda \sqrt{N}$可得该界。
2. 对$k = 2, \dots, n$，设$\xi_k$为配对$\{j, k\}$的指示向量（其中$j < k$），取值于$\Omega_k = \{0, 1\}^{k - 1}$。这$n - 1$个向量相互独立，因为它们使用的配对集合互不相交，且它们共同决定$G$。改变$\xi_k$只会改变顶点$k$处的配对，因此$c_k = 1$，$C = n - 1$，由$t = \lambda \sqrt{n - 1}$可得该界。
:::

两个证明中的鞅分别是$f$的边暴露鞅和顶点暴露鞅。顶点形式以$\sqrt{n}$大小的窗口代替$n$，但需要更强的条件。

::: example ex:expo-triangles (三角形的个数)
设$T$为$G(30, 1/2)$的三角形个数。则$\mathbb{E}T = \binom{30}{3}/8 = 507.5$，且每一对顶点包含在28个三角形中，因此改变一对使$T$至多变化28。所以$T/28$是边Lipschitz的，对@cor:expo-graph-lipschitz的第1部分取双尾得
$$ \mathbb{P}(|T - 507.5| \ge 28 s) \le 2 e^{-2 s^2/435} \qquad \text{for } s > 0 . $$
该界限仅在$s > 12.2$中低于1，仅在$s > 28.3$中低于0.05。$T$的方差为$5582.5$，因此其标准差约为$74.7$，或以28为单位表示为$2.67$。@fig:expo-bounded将该界限与样本进行比较。
:::

::: figure fig:expo-bounded {fig=d4-expo-bounded width=1}
$G(30, 1/2)$的三角形个数$T$：2000个样本（种子8）中满足$|T - 507.5| \ge 28 s$的比例，与@ex:expo-triangles的界$\min(1, 2e^{-2s^2/435})$的对比。当$s = 2$时，观测比例是0.4585；当$s = 4$时，是0.1285。
:::

这个界有正确的高斯形状，但尺度不对，因为定理按最差的一对来估算。

::: check chk:expo-exposure
1. 求当$\{1, 2\}$不是边时，@ex:expo-clique-four中的$X_1$。
2. 图中孤立顶点的个数是边利普希茨的吗？是顶点利普希茨的吗？
3. 对抛掷一枚公平硬币100次时的正面数，@thm:expo-bounded-differences给出什么结果？对$t = 15$呢？
:::
