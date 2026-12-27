---
title: 计数与典型结构
---

## 不含H的图的数量

现在我们可以回答@sec:hcon-opening提出的问题了，而且不只是对三角形。无边的图$H$没有意思：只要$n \ge v(H)$，每个$[n]$上的图都包含它。

::: theorem thm:hcon-count (不含$H$的图的数量)
设$H$是至少有一条边的图，并设$F_n(H)$为$[n]$上不含$H$的图的个数。那么
$$ F_n(H) = 2^{\operatorname{ex}(n, H) + o(n^2)} \qquad (n \to \infty) . $$
:::

::: proof
从下方出发。考虑一个不含$H$的图，有$[n]$个顶点和$\operatorname{ex}(n, H)$条边。其所有$2^{\operatorname{ex}(n, H)}$个顶点构成的$[n]$子图都是不含$H$的。因此，对所有$n$都有$F_n(H) \ge 2^{\operatorname{ex}(n, H)}$。

从上界看，若$H$有一个度数不小于2的顶点。设$\varepsilon > 0$。我们用@cor:hcon-few-edges。每个$[n]$上的不含$H$图都是某个容器$f(S)$的子图，该容器至多$(\pi(H) + \varepsilon) \binom n2$条边，且$S$至多有$C n^{2 - 1/m}$条属于$m = m_2(H)$的边。正如@cor:hcon-number的证明，容器至多有$n^{2C n^{2-1/m}}$个。由@prop:esst-density-exists得$\pi(H) \binom n2 \le \operatorname{ex}(n, H)$。所以对所有足够大的$n$，
$$ \log_2 F_n(H) \le 2 C n^{2 - 1/m} \log_2 n + \operatorname{ex}(n, H) + \varepsilon \binom n2 \le \operatorname{ex}(n, H) + \varepsilon n^2 . $$
这里$\varepsilon$是任意正数，这就证明了该命题。

从上界看，若$H$的最大度数为1。则$H$由$s \ge 1$条两两独立的边组成，可能还有一些孤立顶点。设$n \ge v(H)$，并令$G$为$[n]$上的不含$H$图。则$G$中没有$s$条两两独立的边。在$G$中取一个最大的两两独立的边集。它至多有$s - 1$条边，并且$G$的每条边都与其中一条边相邻接。所以存在一个至多有$2s - 2$个顶点的集合$Q$，它与$G$的所有边相交。至多有$n^j$个含$j$个顶点的集合，所以$Q$至多有$(2s-1)\, n^{2s-2}$种选法。对给定的$Q$，至多有$(2s-2) n$个对与$Q$相交。因此
$$ F_n(H) \le (2s-1)\, n^{2s - 2}\, 2^{(2s-2) n} = 2^{o(n^2)} . $$
数$\operatorname{ex}(n, H)$是非负的，所以上界成立。
:::

对三角形，有$\operatorname{ex}(n, K_3) = \lfloor n^2/4 \rfloor$。所以@fig:hcon-counts中的两个序列都趋于$\frac12$。P. Erdős、P. Frankl和V. Rödl在1986年用正则性引理[@erdosfranklrodl1986]证明了@thm:hcon-count。

::: remark rem:hcon-bipartite
设$H$是二部图。则$\operatorname{ex}(n, H) = o(n^2)$，定理只说明$F_n(H) = 2^{o(n^2)}$。误差项可能远大于$\operatorname{ex}(n, H)$。对$H = C_4$，@thm:hcon-c4-free中的界$2^{C n^{3/2}}$要好得多。要从容器得到这样的界，需要一个依赖于容器边数的副本数上界[@morrissaxton2016]。
:::

## 一个典型的无三角形图

一个典型的无三角形图是什么样子？关于 $n = 7$，大约 77% 的这类图是二部图。对于大的 $n$，我们展示出几乎所有的图都具有一个较弱的性质。如果一个图最多只需删除 $t$ 条边就能变成一个二部图，那么称该图是 *$t$-接近二部图*。具有这一性质的图的每个子图也具有这一性质。

::: theorem thm:hcon-typical (几乎所有无三角形图都接近二部图。)
设 $\varepsilon > 0$。在 $[n]$ 上的无三角形图中，接近 $\varepsilon n^2$ 的二部图所占的比例，当 $n \to \infty$ 时趋于 1。
:::

::: proof
设 $\eta = \frac{\varepsilon}{2}$ 和 $\varepsilon' = \frac{\varepsilon}{12}$。我们可以假设 $\eta < \frac14$。我们把 @thm:hcon-containers 中的 $\varepsilon'$ 换成 $\varepsilon$ 后用于 $H = K_3$。这里 $m_2(K_3) = 2$。因此，每个在 $[n]$ 上的无三角形图都包含在至多 $n^{C' n^{3/2}}$ 个容器中，且每个容器中的三角形少于 $\varepsilon' n^3$ 个。

设$W$是一个容器，有$m$条边；设$D$是使它变成二部图所需删除的最少边数。由@lem:tstb-far可知，图$W$至少含有$\frac n6 \big( m + D - \frac{n^2}{4} \big)$个三角形。所以
$$ D < \frac{n^2}{4} - m + 6 \varepsilon' n^2 . $$ {#eq:hcon-near}

*边数多的容器。* 如果 $m \ge \big( \frac14 - \eta \big) n^2$，那么 $D < (\eta + 6 \varepsilon') n^2 = \varepsilon n^2$。因此 $W$ 是 $\varepsilon n^2$-接近二部图，它的所有子图也是如此。

*边数少的容器。* 所有满足 $m < \big( \frac14 - \eta \big) n^2$ 的容器合起来至多包含
$$ n^{C' n^{3/2}} \cdot 2^{(1/4 - \eta) n^2} = 2^{(1/4 - \eta) n^2 + o(n^2)} $$
个图。在 $[n]$ 上至少有 $2^{\lfloor n^2/4 \rfloor}$ 个无三角形图。因此，其中落在边数少的容器里的部分至多为 $2^{-\eta n^2 + o(n^2)}$，且它趋于 0。其余的图都是 $\varepsilon n^2$-接近二部图。
:::

证明用到的是容器中三角形少，而不仅仅是边数少。容器不是无三角形的，所以只用无三角形图的稳定性定理不够。@lem:tstb-far允许有少量三角形。其证明是计数论证，所以 @eq:hcon-near 中的数是显式的。

还有更强的结论：几乎所有无三角形图都是二部图。P. 埃尔德什、D. 克莱特曼和 B. 罗斯柴尔德于 1976 年证明了这一点（见 [@baloghmorris2018]）。在 @sec:hcon-opening 的表中，二部图所占的比例从 1 降到 0.77。根据他们的定理，这个比例最终趋于 1。所以小规模的情形可能会误导。

::: check chk:hcon-counting
1. 设 $H = K_4$。关于 $\log_2 F_n(K_4) / n^2$，当 $n \to \infty$ 时，@thm:hcon-count 说了什么？
2. 一个容器有 $m = 0.24\, n^2$ 条边，至多有 $0.001\, n^3$ 个三角形。按 @eq:hcon-near，它有多接近二部图？
3. 为什么在证明@thm:hcon-typical时，边数少的容器并不重要？
:::
