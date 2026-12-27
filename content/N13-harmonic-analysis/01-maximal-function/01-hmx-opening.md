---
title: 最大的平均值
---

对于$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$，N6的最大函数是
$$ Mf(x) = \sup_{r > 0} \frac{1}{|B_r(x)|} \int_{B_r(x)} |f(y)| \, dy . $$ {#eq:hmx-centred}
这些球的球心在$x$处。如果球本身可以任意包含$x$，我们就得到非中心极大函数
$$ \widetilde{M}f(x) = \sup_{B \ni x} \frac{1}{|B|} \int_{B} |f(y)| \, dy , $$ {#eq:hmx-uncentred}
其中 $B$ 遍历包含 $x$ 的开球。第二个上确界是对更多的球取的，所以 $Mf \le \widetilde{M}f$。另一方面，一个半径为 $r$、包含 $x$ 的球 $B$ 位于 $B_{2r}(x)$ 中，其测度为 $2^n |B|$。所以
$$ Mf(x) \le \widetilde{M}f(x) \le 2^n Mf(x) . $$ {#eq:hmx-two-means}

## 这个块

设 $n = 1$ 和 $f = 1_{[0, 1]}$。设 $x > 1$。区间 $(x - r, x + r)$ 与 $r > x - 1$ 的块相交。对于 $x - 1 < r \le x$，均值为 $\frac12 - \frac{x - 1}{2r}$，且随 $r$ 增大。对于 $r \ge x$，其值为 $\frac{1}{2r}$，且随时间减小。因此 $r = x$ 是最佳半径，且为 $Mf(x) = \frac{1}{2x}$。对于 $0 < x < 1$，一个短区间位于该块内，故为 $Mf(x) = 1$。由对称性得 $Mf(x) = Mf(1 - x)$。

设 $\alpha < \frac12$。对于 $x > 1$，我们有 $Mf(x) > \alpha$ 当且仅当 $x < \frac{1}{2\alpha}$。在对称部分中，集合 $\{Mf > \alpha\}$ 是从 $1 - \frac{1}{2\alpha}$ 到 $\frac{1}{2\alpha}$ 的区间，长度为 $\frac1\alpha - 1$。

对于非中心函数和$x > 1$，一个包含$x$的区间，其部分长度$s \le 1$位于块内，比$x - 1 + s$更长。商$\frac{s}{x - 1 + s}$随$s$增大而增长，因此上确界为$\frac1x$。区间$(0, x + \varepsilon)$趋近于它。所以$\widetilde{M}f(x) = \frac1x$对$x > 1$成立，且$|\{\widetilde{M}f > \alpha\}| = \frac2\alpha - 1$对$0 < \alpha < 1$成立。在$\alpha = \frac14$时，两个长度分别为$3$和$7$，如@fig:hmx-opening所示。

## 方块展示的内容

$L^1$ 中方块范数为 $1$。因此，弱型不等式 $|\{Mf > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$ 对中心化的区间需要 $C \ge 1$，对所有区间需要 $C \ge 2$。我们证明$2$对所有区间都足够。对于中心化的区间，最佳常数也是已知的，并且是个奇怪的数：@exr:hmx-melas。

这里 $Mf$ 在此直线上的积分是无穷大。由 @prop:ldiff-maximal-not-integrable 可知，每个非零的 $f \ne 0$ 都是如此。所以 $M$ 不能把 $L^1$ 中任何非零的 $f \ne 0$ 映到 $L^1$ 中。

三个问题引出本章内容。

1. *哪个含义？* 立方体、二进制立方体、矩形或递减核能代替球吗？
2. *哪个测度？* N6 和 @eq:hmx-two-means 的证明用到了 $|B_{2r}| = 2^n |B_r|$，而一般测度没有这个性质。
3. *在 $p = 1$ 处还剩什么？* 弱估计仍然成立，但 $Mf$ 在球上对哪些 $f$ 可积？

::: check chk:hmx-opening
1. 对 $f = 1_{[0, 1]}$ 求在 $x = 5$ 处的 $Mf(x)$ 和 $\widetilde{M}f(x)$。
2. 设 $f = 1_{[0, 1]}$。对于哪些 $x$，有 $Mf(x) = f(x)$？
3. 设 $g(x) = f(rx)$，其中 $r > 0$。用 $Mf$ 表示 $Mg$。对 $f$ 的弱估计对 $g$ 说明了什么？
:::
