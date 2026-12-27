---
title: 稀疏随机图
---

现在令$p = c/n$，其中常数$c > 0$。由@thm:poisson-limit可知，一个顶点的度趋于均值为$c$的泊松分布。本节讨论$c < 1$的情形，以及所有$c$下的短圈。

## 小连通分量与少量圈

顶点集$S$有$k$个顶点。如果它包含$k^{k - 2}$棵树中的一棵，并且没有其他满足$S$的顶点对是边，那么它就是一个树连通分量。因此，对于固定的$k$，顶点数为$k$的树连通分量的平均个数为
$$ \binom{n}{k} k^{k - 2} p^{k - 1} (1 - p)^{k(n - k) + \binom{k}{2} - k + 1} \sim n \, \frac{k^{k - 2} c^{k - 1} e^{-ck}}{k!} , $$ {#eq:gnp-tree-components}
再乘以$k/n$，就得到@fig:gnp-sparse中的点。

::: figure fig:gnp-sparse {fig=d4-gnp-sparse width=1}
$G(1000, 0.5/1000)$的一个样本（种子 2026）。(a) 最大的八个连通分量，都是树。(b) 顶点数不超过$k$的连通分量所占的顶点比例（柱状图）与极限$k^{k - 1} c^{k - 1} e^{-ck} / k!$（点）的对比。
:::

::: theorem thm:gnp-subcritical (亚临界相) {lean="none: exploration of components and branching estimates; the proof is long"}
设$0 < c < 1$，设$p = c/n$，且设$\alpha = c - 1 - \ln c$。则$\alpha > 0$，且对每一个常数$K > 1/\alpha$，以高概率（whp）

1. $G(n, p)$的每一个分量最多包含一个循环，且
2. $G(n, p)$的每一个连通分量都至多有$K \ln n$个顶点。
:::

证明先排除含两个圈的连通分量，再证明至多含一个圈的连通分量都不大。当$c$接近 1 时，第二步需要集合内部都没有边，第一步使这一点成为可能。

θ 图是两个顶点由三条内部不相交的路径相连而成的图。八字图是两个有一个公共顶点的圈。哑铃图是两个不相交的圈，以及一条连接它们的路径，三者合在一起。

::: lemma lem:gnp-two-cycles (同一连通分量中的两个圈) {lean="none: a structural lemma on connected graphs with long case analysis"}
设$F$是连通图，且$e_F \ge v_F + 1$。那么$F$中含有 θ 图、八字图或哑铃图。这些图中，顶点数为$k$的图有$k + 1$条边，它的顶点可以排成$v_1, \dots, v_k$，使得$v_1 v_2, \dots, v_{k - 1} v_k$是边，另外两条边为$v_1 v_a$和$v_k v_b$，其中$a, b$。
:::

::: proof
设$T$是$F$的一棵生成树，漏掉了$f_1, f_2$中的两条边$F$。设$C_i$是由$T + f_i$构成的圈；$f_2$在$C_2$上，但不在$C_1$上。若$C_1$与$C_2$不相交，它们之间的最短路给出一个哑铃图。若两圈恰有一个公共顶点，就得到一个八字图。否则，从$f_2$出发沿$C_2$向两个方向走，直到遇到$C_1$；这段路与$C_1$组成一个 θ 图。

两个圈的圈长分别为$a$和$b$的八字图有$a + b - 1$个顶点和$a + b$条边。哑铃图或 θ 图则是把一条有$l$条边、含$l - 1$个新顶点的路径加到两个圈或一个圈上。所以每种图形都是边数比顶点数多 1。对公共顶点为$x$的八字图，列表中从第一个圈上紧邻$x$的顶点开始，绕第一个圈回到$x$，再绕第二个圈。剩下的边是$v_1 x$和$v_k x$。对哑铃图，从第一个圈上紧邻路径端点$x$的顶点开始，绕到$x$，沿路径走到另一圈，再绕完第二个圈。设 θ 图的两端为$x, y$，路径为$P_1, P_2, P_3$，其中只有$P_3$可能是单条边。先列$P_3$的内部顶点，从$y$出发，然后是$x$、接着$P_1$的内部顶点、$y$以及$P_2$的内部顶点。剩下的边是$v_1 y$和$v_k x$。
:::

::: proof
@thm:gnp-subcritical的证明。在$(0, 1)$上$g(c) = c - 1 - \ln c$满足$g(1) = 0$和$g' < 0$，所以$\alpha > 0$。

第 1 步。由@lem:gnp-two-cycles，含两个圈的连通分量包含一个顶点数为$k$、边数为$k + 1$的图形，它由$k$个顶点的排列及$a, b \in [k]$给出。所以概率至多为
$$ \sum_{k \ge 3} n^k k^2 \Big( \frac{c}{n} \Big)^{k + 1} = \frac{c}{n} \sum_{k \ge 3} k^2 c^k = O\Big( \frac{1}{n} \Big) , $$
因为 $c < 1$。

第 2 步。设$E_k$为顶点数为$k$且至多含一个圈的连通分量的平均个数。顶点数为$k$且恰含一个圈的连通图至多有$k^{k - 2} \binom{k}{2} \le k^k / 2$个；而一个含$j \le k$条边的分量要求所有与它相接的其他顶点对都不成边。因此
$$ E_k \le \binom{n}{k} \Big( k^{k - 2} p^{k - 1} + \frac{k^k p^k}{2} \Big) (1 - p)^{kn - k^2/2 - 3k/2} . $$
现在$\binom{n}{k} \le n^k e^{-k(k - 1)/(2n)} (e/k)^k$，最后一个因子至多为$e^{-ck} e^{c k^2 / (2n) + 3ck/(2n)}$。对$k^2/(2n)$中的项求和，得到$-(1 - c) k^2/(2n) \le 0$；其余各项之和至多为 2。中间因子至多为$k^k c^k n^{-k} (n/c + n)$。合起来，
$$ E_k \le e^2 \Big( \frac{1}{c} + 1 \Big) n \, \big( c e^{1 - c} \big)^k = A \, n \, e^{-\alpha k} , \qquad A = e^2 \Big( \frac{1}{c} + 1 \Big) , $$
因为$c e^{1 - c} = e^{\ln c + 1 - c} = e^{-\alpha}$。对$k \ge K \ln n$求和：
$$ \sum_{k \ge K \ln n} E_k \le \frac{A \, n \, e^{-\alpha K \ln n}}{1 - e^{-\alpha}} = \frac{A}{1 - e^{-\alpha}} \, n^{1 - \alpha K} \to 0 , $$
因为$\alpha K > 1$。结合第 1 步，这就证明了第 2 部分。
:::

常数$1/\alpha$是对的：以高概率，最大连通分量有$(1 + o(1)) \ln n / \alpha$个顶点 [@erdosrenyi1960]。当$n = 1000$时，大小为$\ln \ln n / \alpha$的修正量仍然很大，所以@fig:gnp-sparse中的最大连通分量有 11 个顶点，而不是$\ln n / \alpha = 35.8$。

::: pitfall pit:gnp-not-forest (小连通分量并不全是树)
@thm:gnp-subcritical并未说明$G(n, c/n)$是森林。圈的平均个数趋于$\sum_{k \ge 3} c^k/(2k) > 0$，而图是森林的概率趋于一个小于 1 的极限。
:::

## 短圈

::: proposition prop:gnp-cycles-poisson (短圈的个数服从泊松分布) {lean="none: rests on the method of moments"}
设$c > 0$，$p = c/n$，并设$Y_k$为$G(n, p)$中长度为$k$的圈的个数，其中$k \ge 3$固定。那么$Y_k$依分布收敛于均值为$\lambda_k = c^k / (2k)$的泊松分布。特别地，$\mathbb{P}(G(n, c/n) \text{ has no triangle}) \to e^{-c^3/6}$。
:::

::: proof
固定$r \ge 1$。$Y_k^{\underline{r}}$统计的是由两两不同的现存的$k$-圈组成的$r$元有序组。一个并集为$F$的组出现的概率是$p^{e_F}$。

由两两不相交的圈组成的组都满足$e_F = kr$，这样的组有$n^{\underline{kr}}/(2k)^r$到$(n^{\underline{k}}/(2k))^r$个，所以它们贡献$\lambda_k^r + o(1)$，与@prop:altr-short-cycles相同。

在其余任何组中，有两个圈共用顶点，它们在$F$中的并含有的边数多于顶点数，而其余各部分的边数至少等于顶点数。所以$e_F \ge v_F + 1$。顶点有$n^v$种选法，在给定的顶点上这样的组数是个常数$D_v$，所以这些组至多贡献
$$ \sum_{v \le kr} D_v \, n^v \Big( \frac{c}{n} \Big)^{v + 1} = O\Big( \frac{1}{n} \Big) . $$
所以可以应用@prop:gnp-factorial-moments。
:::

所以“包含一个三角形”有粗阈值$1/n$。同样的证明表明$Y_3, \dots, Y_L$联合收敛到相互独立的泊松变量；而当$c < 1$时，图是森林的概率趋于$\sqrt{1 - c}\, e^{c/2 + c^2/4}$ [@erdosrenyi1960]。

::: check chk:gnp-sparse
1. 计算$c = 1/2$和$c = 0.9$时的$\alpha = c - 1 - \ln c$。由@thm:gnp-subcritical，$G(10^6, c/10^6)$的连通分量最大能有多大？
2. 由@eq:gnp-tree-components求$G(n, c/n)$中顶点数为 2 的树连通分量的极限平均个数，并与孤立边的平均个数$\binom{n}{2} p (1 - p)^{2n - 4}$核对。
3. $G(n, 2/n)$中没有长度为4的环的极限概率是多少？
:::
