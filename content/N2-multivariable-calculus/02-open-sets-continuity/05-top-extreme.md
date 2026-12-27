---
title: 极值与一致连续性
---

N1 中的极值定理（@thm:extreme-value）指出，闭有界区间上的连续函数有最大值和最小值。在$\mathbb{R}^n$中，闭有界区间换成了紧集，证明同样用序列来完成。

::: theorem thm:extreme-value-rn ($\mathbb{R}^n$中的极值定理)
设$K \subseteq \mathbb{R}^n$是非空紧集，$f \colon K \to \mathbb{R}$连续。则存在点$\mathbf{p}, \mathbf{q} \in K$，使得对所有$\mathbf{x} \in K$，都有$f(\mathbf{p}) \le f(\mathbf{x}) \le f(\mathbf{q})$。
:::

::: proof
先证$f$在$K$上有上界。若非如此，则存在点$\mathbf{x}_k \in K$，满足$f(\mathbf{x}_k) > k$。由于$K$是紧集，子列$\mathbf{x}_{k_j}$收敛于某点$\mathbf{x} \in K$。由连续性，$f(\mathbf{x}_{k_j}) \to f(\mathbf{x})$；但$f(\mathbf{x}_{k_j}) > k_j \to \infty$。矛盾。

设$M = \sup_{K} f$。对每个$k$，存在$\mathbf{x}_k \in K$，满足$f(\mathbf{x}_k) > M - 1/k$。某个子列收敛于$\mathbf{q} \in K$，于是$f(\mathbf{q}) = \lim f(\mathbf{x}_{k_j}) \ge M$。所以$f(\mathbf{q}) = M$。对$-f$应用这一结论，就得到$\mathbf{p}$。
:::

::: lean thm:extreme-value-rn
:::

::: example ex:top-extreme-sphere (单位球面上的极值)
设$S = \{\mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} \rVert = 1\}$是单位球面。由@prop:top-preimages知它是闭集，且它有界，所以由@thm:heine-borel知它是紧集。每个连续函数$f \colon S \to \mathbb{R}$在$S$上都有最大值和最小值。闭单位球$\overline{B}(\mathbf{0}, 1)$也是紧集。因此，对于$m \times n$矩阵$A$，函数$\mathbf{x} \mapsto \lVert A\mathbf{x} \rVert$在闭单位球上有最大值。这个值就是第 1 章中的算子范数$\lVert A \rVert$，该定理说明其定义中的上确界可以取到。

第 1 章的@exr:rn-norms-compact也用同样的方法处理球面：范数$\nu$连续，所以它在$S$上有最小值，而且这个最小值大于 0。这就给出了$\mathbb{R}^n$上所有范数都等价（@thm:norms-equivalent）的另一个证明。
:::

@thm:extreme-value-rn中的两个条件都是必需的。@fig:top-compact-not展示了缺少其中一个条件时会出现的问题。

::: figure fig:top-compact-not {fig=n2-compact-not width=0.9}
两个没有最大值的连续函数。(a) 在闭带状区域$\{(x, y) : x \ge 0, \ 0 \le y \le 1\}$上，这个区域无界，函数$x / (1 + x)$在标记点处的取值依次为$1/2, 2/3, 3/4, 4/5$。当点向右很远时，函数值接近 1，但永远达不到 1。(b) 在开单位圆盘上，这个圆盘不是闭集，函数$f(x, y) = x$在边界点$(1, 0)$附近取值接近 1，但该点不在圆盘内。
:::

## 一致连续性

N1 中一致连续的定义（@def:uniformly-continuous）在范数下同样适用。若对每个$\varepsilon > 0$，都存在一个$\delta > 0$，使得对所有满足$\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$的$\mathbf{x}, \mathbf{y} \in D$，都有$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert < \varepsilon$，则称函数$\mathbf{f} \colon D \to \mathbb{R}^m$在$D$上一致连续。与连续性的区别在于：$\delta$只依赖于$\varepsilon$，而不依赖于动点。线性映射是一致连续的，因为$\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert$。

::: theorem thm:uniform-continuity-rn ($\mathbb{R}^n$中的海涅–康托尔定理)
设$\mathbf{f} \colon K \to \mathbb{R}^m$是紧集$K \subseteq \mathbb{R}^n$上的连续函数，则它在$K$上一致连续。
:::

::: proof
假设不是这样。那么存在$\varepsilon > 0$，使得对每个$k$，都存在点$\mathbf{x}_k, \mathbf{y}_k \in K$，满足$\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 1/k$和$\lVert \mathbf{f}(\mathbf{x}_k) - \mathbf{f}(\mathbf{y}_k) \rVert \ge \varepsilon$。子列$\mathbf{x}_{k_j}$收敛于某点$\mathbf{a} \in K$。由于$\lVert \mathbf{y}_{k_j} - \mathbf{a} \rVert \le 1/k_j + \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$，$\mathbf{y}_{k_j} \to \mathbf{a}$也成立。由在$\mathbf{a}$处的连续性，$\mathbf{f}(\mathbf{x}_{k_j})$和$\mathbf{f}(\mathbf{y}_{k_j})$都趋于$\mathbf{f}(\mathbf{a})$，所以它们的距离趋于 0。这与$\ge \varepsilon$矛盾。
:::

::: lean thm:uniform-continuity-rn
:::

这与 N1 中@thm:heine-cantor的证明相同。第 10 章用这个定理证明：闭盒上的连续函数可积。

::: example ex:top-xy-not-uniform (一个连续但不一致连续的函数)
设$f(x, y) = xy$在$\mathbb{R}^2$上。它是多项式，因此连续。取$\mathbf{x}_k = (k, 0)$和$\mathbf{y}_k = (k, 1/k)$。那么$\lVert \mathbf{x}_k - \mathbf{y}_k \rVert = 1/k \to 0$，但对每个$k$，都有$f(\mathbf{y}_k) - f(\mathbf{x}_k) = 1$。所以没有$\delta$能对$\varepsilon = 1$成立，$f$在$\mathbb{R}^2$上不一致连续。由@thm:uniform-continuity-rn，它在每个闭球$\overline{B}(\mathbf{0}, R)$上一致连续。
:::

::: check chk:top-extreme
1. $f(x, y) = x^2 + y^2$在闭正方形$[0, 1]^2$上有最大值吗？在开正方形$(0, 1)^2$上呢？
2. $f(x, y) = \sin(x + y)$在$\mathbb{R}^2$上一致连续吗？利用$|\sin s - \sin t| \le |s - t|$。
:::
