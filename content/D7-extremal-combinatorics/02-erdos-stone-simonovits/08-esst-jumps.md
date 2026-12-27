---
title: 跳跃
---

图的图兰密度是@eq:esst-chromatic给出的数$0, \frac{1}{2}, \frac{2}{3}, \frac{3}{4}, \dots$之一。没有任何图的图兰密度落在$0$到$\frac{1}{2}$之间的开区间内。超图是否也存在这样的空隙？

::: corollary cor:esst-jump (第一个空隙)
设$k \ge 2$，设$\mathcal{H}$是一个至少有一条边的$k$-一致超图。则要么$\pi(\mathcal{H}) = 0$，要么$\pi(\mathcal{H}) \ge \frac{k!}{k^k}$。第一种情形成立，当且仅当$\mathcal{H}$是$k$部的。
:::

::: proof
如果$\mathcal{H}$是$k$部的，则由@cor:esst-partite-zero有$\pi(\mathcal{H}) = 0$。如果不是，则没有完全k部超图包含$\mathcal{H}$，因为包含在一个$k$部超图中的超图都是$k$部的。超图$K^{(k)}(a)$有$n = ka$个顶点和$a^k$条边，所以
$$ \pi(\mathcal{H}) \ge \lim_{a \to \infty} \frac{a^k}{\binom{ka}{k}} = \frac{k!}{k^k} . $$
:::

对于$k = 2$，这是$\frac{1}{2}$。对于$k = 3$，它是$\frac{6}{27} = \frac{2}{9} \approx 0.222$；对于$k = 4$，它是$\frac{24}{256} = \frac{3}{32}$。界$\frac{2}{9}$可以达到：以$123$、$124$、$345$为边的3-一致超图，由弗兰克尔和菲雷迪的定理[@franklfuredi1983]可知其图兰密度为$\frac{2}{9}$，我们陈述该定理而不加证明。

## 稀疏超图的密集部分

这个空隙有更强的形式。具有小的正密度的超图，其中包含比整体稠密得多的大块部分。埃尔德什问，哪些密度具有这种性质。

::: definition def:esst-jump (跳跃)
设$k \ge 2$，$0 \le \alpha < 1$。如果存在一个具有如下性质的$c > 0$，则数$\alpha$是$k$的**跳跃**：对每个$\varepsilon > 0$和每个整数$m \ge k$，都存在一个$n_0$。如果$n \ge n_0$个顶点上的$k$-一致超图密度至少为$\alpha + \varepsilon$，那么它有一个由$m$个顶点组成的集合，其上的密度至少为$\alpha + c$。
:::

关键在于$c$不依赖于$\varepsilon$，也不依赖于$m$。高于$\alpha$的密度可以任意小，而某个固定大小的子集，其密度总能高出固定的量。

::: proposition prop:esst-jump-zero (低于$k!/k^k$的数都是跳跃)
设$k \ge 2$。任何满足$0 \le \alpha < \frac{k!}{k^k}$的$\alpha$都是$k$的跳跃，取$c = \frac{k!}{k^k} - \alpha$。
:::

::: proof
设$\varepsilon > 0$和$m \ge k$。密度至少为$\alpha + \varepsilon$的超图$\mathcal{G}$至少有$\varepsilon \binom{n}{k}$条边，当$n$足够大时，这至少是$\varepsilon n^k/(2 \, k!)$。由@cor:esst-partite-zero可知，当$n$相对于$k$、$m$和$\varepsilon$足够大时，$\mathcal{G}$包含$K^{(k)}(m)$。

设$b(m)$为$m$个顶点上的$k$部超图的边数最大值。一个$k$部超图去掉一个顶点后仍是$k$部的。所以@prop:esst-density-exists的证明表明，$b(m)/\binom{m}{k}$不随$m$增大而增大。当$m = ka$时，由各类大小的几何平均与算术平均之间的不等式，它等于$a^k/\binom{ka}{k}$，因此极限为$\frac{k!}{k^k}$。所以对每个$m$，$b(m) \ge \frac{k!}{k^k} \binom{m}{k}$成立。一个$m$个顶点上有$b(m)$条边的完全$k$部超图，其各类大小至多为$m$，所以$K^{(k)}(m)$包含它。它的$m$个顶点在$\mathcal{G}$中张成一个子超图，密度至少为$\frac{k!}{k^k} = \alpha + c$。
:::

跳跃也能为图兰密度给出空隙，对一族超图也是如此。

::: proposition prop:esst-jump-gap (跳跃给出空隙)
设$\alpha$是$k$的跳跃，常数为$c$。那么不存在非空的$\mathcal{F}$，其中每个超图都是$k$-一致的且至少有一条边，满足$\alpha < \pi(\mathcal{F}) < \alpha + c$。
:::

::: proof
假设 $\pi(\mathcal{F}) = \alpha + \varepsilon$ 且 $0 < \varepsilon < c$。设 $m \ge k$，并设 $\mathcal{G}$ 是一个在 $n$ 个顶点上、有 $\operatorname{ex}(n, \mathcal{F})$ 条边的 $\mathcal{F}$-自由超图。由 @prop:esst-density-exists 知其密度至少为 $\pi(\mathcal{F}) = \alpha + \varepsilon$。当 $n$ 足够大时，它有一个密度至少为 $\alpha + c$ 的 $m$ 个顶点的集合。该集合上 $\mathcal{G}$ 的部分是 $\mathcal{F}$-自由的，因此 $\operatorname{ex}(m, \mathcal{F})/\binom{m}{k} \ge \alpha + c$。这对每一个 $m \ge k$ 都成立，故 $\pi(\mathcal{F}) \ge \alpha + c$，矛盾。
:::

## 哪些数是跳跃数？

对于图而言，$[0, 1)$中的每一个数都是跳跃数。这源于 Erdős 和 Stone 的定理，见@exr:esst-graph-jumps。Erdős 推测，对每一个$k \ge 3$也都是这样。但这不成立。我们不加证明地陈述三个结果。

- Frankl 和 Rödl 证明了，当$k \ge 3$成立时，对每个整数$l > 2k$，数$1 - \frac{1}{l^{k-1}}$都不是$k$的跳跃数[@franklrodl1984]。当$k = 3$和$l = 7$时，这就是$\frac{48}{49}$。
- Baber 和 Talbot 证明了：当$k = 3$时，$[0.2299, 0.2316)$中的每一个数都是跳跃数，$[0.2871, \frac{8}{27})$中的每一个数也都是跳跃数@babertalbot2011。这些都是高于$\frac{2}{9}$的跳跃数。数$0.2871$是他们对 $K_4^{(3)}$ 去掉一条边后的超图的 Turán 密度的上界，由@exr:esst-minus-edge可知该密度至少为$\frac{2}{7} \approx 0.2857$。
- Füredi、Pikhurko 和 Simonovits 证明了，边为 $abc$、$ade$、$bde$、$cde$ 的超图的 Turán 密度为$\frac{4}{9}$[@furedipikhurko2003]。

目前还不清楚$\frac{2}{9}$是否为$k = 3$的跳跃数。如果是，那么在$\frac{2}{9}$的正上方还有第二个空隙。@prop:esst-jump-zero并没有涉及$\frac{2}{9}$本身。

Liu 和 Mubayi 的一篇预印本声称$\frac{4}{9}$不是$k = 3$的跳跃数（arXiv 2605.13567，2026年5月13日）[@liumubayi2026]。作者猜想它是最小的非跳跃数。该预印本未经同行评审，我们也没有在任何地方用到它。

@fig:esst-densities把已知的值标在两条线上。对于$k = 2$，图示已经完整。对于$k = 3$，我们标出了四个已知的值和一个已知为空的区间。

::: figure fig:esst-densities {fig=d7-esst-densities width=1}
单个超图在$[0, 1]$中的 Turán 密度。上图，$k = 2$：值$1 - \frac{1}{r}$，全部取自$r = 12$以下的数。下图，$k = 3$：已证明的四个值$0$、$\frac{2}{9}$、$\frac{4}{9}$和$\frac{3}{4}$，以及从$\frac{5}{9}$到$0.5617$、包含$\pi(K_4^{(3)})$的区间。阴影部分是第一个空隙，即从$0$到$\frac{1}{2}$以及从$0$到$\frac{2}{9}$。
:::

::: pitfall pit:esst-gap-open (空隙在$2/9$处结束，接下来是什么还不清楚。)
当$k = 3$时的已证空隙是从$0$到$\frac{2}{9}$的开区间。数$\frac{2}{9}$是一个 Turán 密度。
:::

::: check chk:esst-jumps
1. 当$k = 5$时，第一个空隙是什么？
2. 一个由 4-一致超图组成的族能否有 Turán 密度$0.09$？已证明的结果对$0.1$说明了什么？
3. 在@def:esst-jump中，如果$c$可以依赖于$m$，会出什么问题？
:::
