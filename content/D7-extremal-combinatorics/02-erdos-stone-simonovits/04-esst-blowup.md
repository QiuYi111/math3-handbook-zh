---
title: 吹胀是免费的
---

在展开中，每个顶点被替换成$t$个自身的副本。D3 使用了五边形的展开（@prop:tur-blowup）。以下是超图的定义。

::: definition def:esst-blowup (吹胀)
设$\mathcal{H}$是一个$k$-均匀超图，其顶点为$1, \dots, h$，并设$t \ge 1$。其[吹胀]{.idx}超图$\mathcal{H}(t)$的顶点集为$V_1 \cup \dots \cup V_h$，其中各$V_i$是大小为$t$的、两两不相交的集合。对$\mathcal{H}$的每条边$\{i_1, \dots, i_k\}$，它包含所有形如$\{x_1, \dots, x_k\}$的$t^k$条边，其中对每个$j$都有$x_j \in V_{i_j}$；它没有别的边。
:::

所以$\mathcal{H}(t)$有$ht$个顶点和$t^k e(\mathcal{H})$条边，并且它包含$\mathcal{H} = \mathcal{H}(1)$。$K_{r+1}$的吹胀就是前面的图$K_{r+1}(t)$。一个有$k$个顶点、一条边的超图，其吹胀是$K^{(k)}(t)$。$\mathcal{H}(t)$的任何一条边都不会在同一条边中有两个顶点属于同一类。

@cor:esst-partite-zero说明，一条边的吹胀和这条边本身一样，Turán密度都是0。下一个定理对每个超图都说明了同样的事。

::: theorem thm:esst-blowup (吹胀有相同的Turán密度)
设$k \ge 2$，设$\mathcal{H}$是一个$k$-均匀超图，且至少有一条边，并设$t \ge 1$。则$\pi(\mathcal{H}(t)) = \pi(\mathcal{H})$。
:::

证明思路：边数超过$\mathcal{H}$的Turán密度时，有许多$\mathcal{H}$的副本。它们的顶点集构成一个稠密的超图，它的边各有$h$个顶点。这个超图包含$K^{(h)}(t)$。在$K^{(h)}(t)$的每条边上都有一个$\mathcal{H}$的副本，但这些副本使用顶点的顺序可能不同。对顶点随机着色，可以让所有顺序在一开始就同样可能。

::: proof
每个不含$\mathcal{H}$的超图都不含$\mathcal{H}(t)$，因为$\mathcal{H}(t)$包含$\mathcal{H}$的副本。所以$\pi(\mathcal{H}) \le \pi(\mathcal{H}(t))$。

为证另一个不等式，设$\varepsilon > 0$，设$\mathcal{G}$是一个$k$-均匀超图，其顶点集$V$有$n$个顶点，边数至少为$(\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$。我们证明：当$n$相对于$\mathcal{H}$、$t$和$\varepsilon$足够大时，$\mathcal{G}$包含$\mathcal{H}(t)$。设$h = v(\mathcal{H}) \ge k \ge 2$，其顶点为$1, \dots, h$。由@thm:esst-supersaturation，存在一个$\delta > 0$，它只依赖于$\mathcal{H}$和$\varepsilon$，使得当$n$足够大时，$\mathcal{G}$至少有$\delta n^h$个$\mathcal{H}$的副本。对每个副本，固定一个从$\mathcal{H}$到它的同构。这是一个单射$f \colon \{1, \dots, h\} \to V$，它把边映为边。

*着色。* 把$V$的每个顶点独立地随机染成$\{1, \dots, h\}$中的一种颜色。若一个副本的顶点$f(i)$对每个$i$，颜色都是$i$，就称这个副本是*好的*。一个副本是好的概率为$h^{-h}$。由期望的线性，某种着色至少有$\delta h^{-h} n^h$个好副本。固定这种着色。好副本可由其顶点集$X$确定：顶点$f(i)$是$X$中唯一颜色为$i$的顶点。所以不同的好副本有不同的顶点集。

*一个稠密的超图。* 设$\mathcal{X}$是顶点集为$V$的$h$-均匀超图，它的边是各好副本的顶点集。它至少有$\delta h^{-h} n^h$条边。在@cor:esst-partite-zero中把$h$换成$k$可知，当$n$足够大时，它包含$K^{(h)}(t)$。设各顶点类为$W_1, \dots, W_h$。

*每一类有一种颜色。* 设 $x, y \in W_1$，并为 $i \ge 2$ 选择 $w_i \in W_i$。$\{x, w_2, \dots, w_h\}$ 和 $\{y, w_2, \dots, w_h\}$ 都是 $\mathcal{X}$ 的边，所以每条边都具有全部 $h$ 种颜色。因此，$x$ 和 $y$ 都具有 $w_2, \dots, w_h$ 所没有的那一种颜色。同样的论证适用于每一类。每条边在每一类中都有一个顶点，所以不同类的颜色不同。给各类编号，使 $W_i$ 具有颜色 $i$。

*爆破点。* 设 $\{i_1, \dots, i_k\}$ 是 $\mathcal{H}$ 的一条边，并对每个 $j$ 设 $x_j \in W_{i_j}$。在其余每一类中各选一个顶点。这 $h$ 个顶点构成 $\mathcal{X}$ 的一条边，因此它们是某个好副本的顶点集，并满足 $f(i_j) = x_j$。所以 $\{x_1, \dots, x_k\}$ 是 $\mathcal{G}$ 的一条边。这对所有选择都成立，因此 $\mathcal{G}$ 包含 $\mathcal{H}(t)$。

所以对所有足够大的 $n$，都有 $\operatorname{ex}(n, \mathcal{H}(t)) < (\pi(\mathcal{H}) + \varepsilon) \binom{n}{k}$，并且 $\pi(\mathcal{H}(t)) \le \pi(\mathcal{H}) + \varepsilon$。由于 $\varepsilon > 0$ 是任意正数，故 $\pi(\mathcal{H}(t)) \le \pi(\mathcal{H})$。
:::

@fig:esst-blowup 展示了三角形情形的最后一步。稠密的三角形集合包含 $K^{(3)}(2)$，其 8 个三元组覆盖 $K_3(2)$ 的所有边。

::: figure fig:esst-blowup {fig=d7-esst-blowup width=1}
由三角形超图得到的 $K_3(2)$ 的一个副本。(a) 三个类，颜色分别为 1、2、3，以及一个好三角形。(b) 如果每个类各取一个顶点所得的全部 8 个三元组都是图的三角形，那么不同类之间的全部 12 个二元组都是边。这 8 个三角形合在一起构成正八面体。
:::

::: pitfall pit:esst-blowup-exact (“自由”是指在一阶逻辑意义下自由。)
两个密度相等，但极值数不同。我们有 $\operatorname{ex}(6, K_3) = 9$ 和 $\operatorname{ex}(6, K_3(2)) = 13$。定理说明差是 $o(n^2)$。@sec:esst-second-term 表明，对于正八面体，这个差至少是一个常数乘以 $n^{3/2}$。
:::

## Erdős 与 Stone 的定理

D3 陈述了下面的定理，但未给出证明（@thm:tur-erdos-stone）。现在它可以由 Turán 定理推出。

::: theorem thm:esst-erdos-stone (Erdős 与 Stone)
设 $r \ge 1$、$t \ge 1$ 和 $\varepsilon > 0$。存在一个 $n_0$，它依赖于 $r$、$t$ 和 $\varepsilon$，使得每个有 $n \ge n_0$ 个顶点且至少有 $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ 条边的图都包含 $K_{r+1}(t)$。换句话说，$\pi(K_{r+1}(t)) = 1 - \frac{1}{r}$。
:::

::: proof
由 @thm:tur-turan 和 @prop:tur-edge-count，有 $\operatorname{ex}(n, K_{r+1}) = t_r(n) \le (1 - \frac{1}{r}) \frac{n^2}{2}$，当 $r$ 整除 $n$ 时取等号。我们用 $\binom{n}{2}$ 作除数，并让 $n$ 取遍 $r$ 的倍数。由此得到 $\pi(K_{r+1}) = 1 - \frac{1}{r}$。图 $K_{r+1}(t)$ 是 $K_{r+1}$ 的 blow-up，所以由 @thm:esst-blowup 得到 $\pi(K_{r+1}(t)) = 1 - \frac{1}{r}$。因此，当 $n$ 足够大时
$$ \operatorname{ex}(n, K_{r+1}(t)) \le \left( 1 - \frac{1}{r} + \frac{\varepsilon}{2} \right) \binom{n}{2} < \left( 1 - \frac{1}{r} + \varepsilon \right) \frac{n^2}{2} . $$
一个边数不少于右端的图包含 $K_{r+1}(t)$。
:::

这就是**Erdős–Stone 定理**。证明没有使用正则性引理：它计数副本，并应用 $K^{(r+1)}(t)$ 的界。第 5 章用正则性引理给出第二个证明。

该定理确定了每个图的第一个项。设 $H$ 至少有一条边，且 $\chi(H) = r + 1$。Turán 图 $T_r(n)$ 的色数至多为 $r$，所以它不包含 $H$。另一方面，$H$ 包含在 $K_{r+1}(v(H))$ 中，它的颜色类都在各个部分内。所以
$$ \pi(H) = 1 - \frac{1}{\chi(H) - 1} . $$ {#eq:esst-chromatic}
这就是 @thm:tur-erdos-simonovits，D3 以同样的方式由 Erdős–Stone 定理推出它。现在它的证明完整了。它通常称为 Erdős–Stone–Simonovits 定理。

::: example ex:esst-densities (三个图)
1. 5-圈（五边形）的色数是 3，所以 $\pi(C_5) = \frac{1}{2}$。在五边形上加一个新顶点，并把新顶点与五个顶点都相连，所得图的色数是 4，Turán 密度为 $\frac{2}{3}$。
2. 正八面体的图论密度为$\frac{1}{2}$。同样地，$K_3(100)$的图也有此密度，该图有300个顶点和30 000条边。
3. 二十面体有 12 个顶点和 30 条边。它有一个顶点，其邻点构成一个 5-圈，所以 3 种颜色不够。4 种颜色足够：顶端顶点用颜色 4，上层 5-圈依次用颜色 1、2、1、2、3，下层 5-圈依次用颜色 3、4、3、4、2，最底端顶点用颜色 1。这里下层第 $i$ 个顶点与上层第 $i$ 个和第 $i + 1$ 个顶点相邻，下标按模 5 计算。所以该图的色数是 4，Turán 密度为 $\frac{2}{3}$。
:::

对于 $k \ge 3$ 的超图，没有类似 @eq:esst-chromatic 的公式。blow-up 定理仍然比较 Turán 密度：如果 $\mathcal{H}'$ 的 blow-up 包含 $\mathcal{H}$，那么 $\pi(\mathcal{H}) \le \pi(\mathcal{H}')$。但还不知道有类似于 Turán 定理的结论，能给出可以起步的密度。@sec:esst-tetrahedron 说明了还有多少问题未解决。

::: check chk:esst-blowup
1. 如果 $\mathcal{H}$ 是以 $123$ 和 $124$ 为边、顶点在 4 个顶点上的三元超图，那么 $\mathcal{H}(3)$ 有多少个顶点和多少条边？
2. @thm:esst-blowup 的证明中，哪里用到了所有 $h$ 个类具有不同颜色？
3. 求有立方体的全部边、再加一条面对角线所得的边所构成的图 $H$ 的 $\pi(H)$。
:::
