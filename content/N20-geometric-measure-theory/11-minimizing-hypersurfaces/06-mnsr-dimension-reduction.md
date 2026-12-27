---
title: 维数约化
---

低维中的锥体如何说明高维中的奇点？答案来自在某一方向上不变的锥体。在那里我们可以舍去一个变量。

## 带线的产品

::: lemma lem:mnsr-product (乘积) {lean="none: Mathlib has no sets of finite perimeter"}
设$E \subset \mathbb{R}^n$具有局部有限周长，$n \ge 2$。则$E \times \mathbb{R}$在$\mathbb{R}^{n+1}$中是极小值解，当且仅当$E$在$\mathbb{R}^n$中是极小值解。此时$\operatorname{sing}(E \times \mathbb{R}) = \operatorname{sing}(E) \times \mathbb{R}$。
:::

::: proof
我们把$\mathbb{R}^{n+1}$的点写作$(y, t)$。设$B \subset \mathbb{R}^n$是一个开球，$I \subset \mathbb{R}$是一个有界开区间。对于一个勒贝格可测集$F \subset \mathbb{R}^{n+1}$，定义$F_t = \{ y : (y, t) \in F \}$。

*切片。* 我们声称
$$ \int_I P(F_t; B) \, dt \le P(F; B \times I) , \qquad P(E \times \mathbb{R}; B \times I) = |I| \, P(E; B) . $$ {#eq:mnsr-slices}
函数$t \mapsto P(F_t; B)$是可测的，因为它是在可数多个域$X$上积分$\int_{F_t} \operatorname{div} X \, dy$的上确界，这些域在$C^1$范数下稠密于允许的函数中。设$P(F; B \times I) < \infty$，令$u_h$为关于@thm:fper-approximation在$1_F$属于$B \times I$时的函数。对于子列$u_h(\cdot, t) \to 1_{F_t}$在$L^1(B)$中，几乎对所有$t$成立。因此@prop:fper-semicontinuous和@thm:mct-fatou给出
$$ \int_I P(F_t; B) \, dt \le \liminf_{h \to \infty} \int_I \int_B |\nabla_y u_h| \, dy \, dt \le \lim_{h \to \infty} \int_{B \times I} |\nabla u_h| = P(F; B \times I) . $$
对于$F = E \times \mathbb{R}$，这是第二个命题的一半。对于另一半，将$u_h$代入$1_E$中的$B$，并用@prop:fper-semicontinuous代替$(y, t) \mapsto u_h(y)$。

从$E$到$E \times \mathbb{R}$。设$F$是$E \times \mathbb{R}$的竞争对手。由@eq:mnsr-compact-form可取$W = B \times I$。对几乎每一个$t \in I$，切片$F_t$是$E$在$B$中的竞争对手。因此$P(F; B \times I) \ge \int_I P(F_t; B) \, dt \ge |I| \, P(E; B) = P(E \times \mathbb{R}; B \times I)$。

从$E \times \mathbb{R}$到$E$。设$F$是$E$在$B$中的竞争者，具有$P(F; B) < \infty$。对于$T > 0$，设$F_T$是与$F \times \mathbb{R}$在$|t| < T$上一致、与$E \times \mathbb{R}$在$|t| \ge T$上一致的集合。设$X = (X', X_{n+1})$是$C_c^1(B \times (-T-1, T+1); \mathbb{R}^{n+1})$中的一个域，具有$|X| \le 1$。我们先对$X'$在$y$上积分，再对$\partial_t X_{n+1}$在$t$上积分。在帽状区域$t = \pm T$上，只有$E \Delta F$的点不会抵消。所以
$$ P\big( F_T; B \times (-T-1, T+1) \big) \le 2T \, P(F; B) + 2 P(E; B) + 2 |E \Delta F| . $$ {#eq:mnsr-caps}
左边至少为 $(2T + 2) \, P(E; B)$。我们除以 $2T$，并令 $T \to \infty$：$P(E; B) \le P(F; B)$。

*奇点集合。* 我们有 $\partial(E \times \mathbb{R}) = \partial E \times \mathbb{R}$，若 $y$对 $E$是正则的，则 $(y, t)$对 $E \times \mathbb{R}$是正则的。反之，设 $(y, t)$对 $E \times \mathbb{R}$是正则的，且 $C$是 $E$在 $y$处的吹胀锥。则 $C \times \mathbb{R}$是 $E \times \mathbb{R}$在 $(y, t)$处的吹胀锥。由 @cor:mnsr-regular-cone知它是半空间，且在方向 $e_{n+1}$上不变。所以 $C$是半空间，且 $y$是正则的。
:::

::: lemma lem:mnsr-split (在顶点以外发生爆炸) {lean="none: Mathlib has no sets of finite perimeter"}
设$C \subset \mathbb{R}^n$为最小化锥，$p \in \partial C$和$p \ne 0$。设$C^*$为$C$在$p$处的吹胀锥。

1. 若$n = 2$，则$C^*$是一个半平面。所以$p$是一个正规点。
2. 若$n \ge 3$，选取坐标系使得$p$是$e_n$的正倍数。则$C^* = C' \times \mathbb{R}$几乎处处成立，其中$C'$是$\mathbb{R}^{n-1}$中的最小锥。锥$C'$是奇异的当且仅当$p \in \operatorname{sing}(C)$。此外$\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$。
:::

::: proof
设 $C_{p,r_j} \to C^*$ 和 $s \in \mathbb{R}$。由于 $C$ 是一个锥，对 $1 + r_j s > 0$ 和几乎每一个 $z$，我们有
$$ z + sp \in C_{p,r_j} \iff (1 + r_j s) \, p + r_j z \in C \iff p + \frac{r_j z}{1 + r_j s} \in C \iff \frac{z}{1 + r_j s} \in C_{p,r_j} . $$ {#eq:mnsr-translate}
对于$j \to \infty$，左边收敛于$1_{C^*}(z + sp)$在$L^1_{\mathrm{loc}}$中。右边收敛于$1_{C^*}(z)$，因为$C^*$在缩放下不变。所以$1_{C^*}(z + sp) = 1_{C^*}(z)$对每个$s$和几乎每一个$z$成立。由菲比尼定理，几乎每条平行于$p$的直线都存在一个点$z$，使得这对几乎每一个$s$成立。因此$1_{C^*}$在该直线上几乎处处为常数。所以$C^* = C' \times \mathbb{R}$几乎处处成立，且$C'$是$\mathbb{R}^{n-1}$中的一个锥。

若$n = 2$，则$C'$几乎处处是集合$\emptyset$、$\mathbb{R}$、$(0, \infty)$和$(-\infty, 0)$之一。前两个不可能，因为$0 \in \partial C^*$。所以$C^*$是半平面，且$p$由@cor:mnsr-regular-cone可知是正则的。

若 $n \ge 3$，则 $C'$ 是极小化子且$\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$由@lem:mnsr-product给出。点 $p$ 是奇点当且仅当 $C^*$ 不是半空间。这当且仅当 $C'$ 不是半空间，即 $C'$ 是奇点。
:::

@fig:mnsr-reduction中的锥是该机构的示意图。在$\mathbb{R}^3$中，极小化锥没有奇异射线，如第11.7节所示。

::: figure fig:mnsr-reduction {fig=n20-mnsr-reduction width=0.95}
(a) 一条带有奇异射线的锥。(b) 在射线上的点 $p$ 处爆破。在极限中，锥变成与一条过 $p$ 的直线的乘积。垂直于这条直线的截面是低一维的奇异锥。
:::

## 奇点集合的大小

::: lemma lem:mnsr-content (内容不超过极限) {lean="none: Mathlib has no sets of finite perimeter"}
设 $E_j \to E$ 在 $L^1_{\mathrm{loc}}(U)$ 中，如 @thm:mnsr-compactness 所述；设 $K \subset U$ 是紧集且 $s > 0$。则
$$ \limsup_{j \to \infty} \mathcal{H}^s_\infty\big( \operatorname{sing}(E_j) \cap K \big) \le \mathcal{H}^s_\infty\big( \operatorname{sing}(E) \cap K \big) . $$
若 $E$ 是 $U$ 中的极小化子且满足 $\mathcal{H}^s(\operatorname{sing}(E)) > 0$，则 $\operatorname{sing}(E)$ 的 $\mathcal{H}^s$-几乎每一点都有爆破锥 $C$，满足 $\mathcal{H}^s(\operatorname{sing}(C)) > 0$。
:::

::: proof
设 $\varepsilon > 0$。用可数个集合覆盖 $\operatorname{sing}(E) \cap K$，使得 @eq:hcov-hausdorff 中的和至多比内容大 $\varepsilon$。由于 $s > 0$，我们可以让每个集合稍大一些，使其成为开集，且和至多增加 $\varepsilon$。令 $O$ 为它们的并。则对所有充分大的 $j$，有 $\operatorname{sing}(E_j) \cap K \subset O$。否则，对无穷多个 $j$，存在点 $x_j \in \operatorname{sing}(E_j) \cap K \setminus O$，且有一个极限点 $x \in K \setminus O$。由 @lem:mnsr-singular-limits，有 $x \in \operatorname{sing}(E) \cap K \subset O$，矛盾。这证明了第一个结论。

由 @prop:hcov-content-density，几乎每一个 $x \in \operatorname{sing}(E)$ 都有半径 $r_j \to 0$，满足
$$ \mathcal{H}^s_\infty\big( \operatorname{sing}(E) \cap \overline{B}(x, r_j) \big) \ge 2^{-s-1} \omega_s r_j^s . $$ {#eq:mnsr-content-point}
$E_{x,r_j}$ 的一个子列收敛于爆破锥 $C$。集合 $\operatorname{sing}(E_{x,r_j}) \cap \overline{B}(0, 1)$ 的内容至少为 $2^{-s-1} \omega_s$。由第一个结论，$\operatorname{sing}(C) \cap \overline{B}(0, 1)$ 也有这一内容，且 $\mathcal{H}^s \ge \mathcal{H}^s_\infty$。
:::

测度 $\mathcal{H}^s$ 不具有第一个性质：折线中长度为 $1$ 的线段可以趋于一段更短的线段。内容只受覆盖影响，而极限的一个开覆盖覆盖所有较晚的集合。

::: theorem thm:mnsr-dimension-reduction (维数约简) {lean="none: Mathlib has no sets of finite perimeter"}
设 $N \ge 2$ 是一个数，使得 $\mathbb{R}^k$ 中对 $2 \le k < N$ 没有奇异极小化锥。设 $E$ 是开集 $U \subset \mathbb{R}^n$ 中的极小化子，其中 $n \ge 2$。

1. 如果 $n < N$，那么 $\operatorname{sing}(E) = \emptyset$。
2. 若$n = N$，则$\operatorname{sing}(E)$在$U$中无极限点。
3. 若 $n > N$，则对所有 $s > n - N$ 有 $\mathcal{H}^s(\operatorname{sing}(E)) = 0$。因此 $\operatorname{sing}(E)$ 的豪斯多夫维数至多为 $n - N$。
:::

这种方法称为**费德勒维数约简**。

::: proof
*第一部分.* 点 $x \in \operatorname{sing}(E)$ 处的爆破锥是 $\mathbb{R}^n$ 中的极小化锥，并且由 @lem:mnsr-singular-limits 它是奇异的。但这样的锥不存在。

*第二部分.* 设 $x_j \in \operatorname{sing}(E)$，且 $x_j \ne x$、$x_j \to x \in U$。则 $x \in \operatorname{sing}(E)$。令 $r_j = |x_j - x|$。对某个子列，$E_{x,r_j}$ 收敛于 $\mathbb{R}^N$ 中的极小化锥 $C$，且单位球面上的点 $\frac{x_j - x}{r_j}$ 收敛于一点 $p$。由 @lem:mnsr-singular-limits，$p \in \operatorname{sing}(C)$ 且 $p \ne 0$。当 $N = 2$ 时，这与 @lem:mnsr-split 的第一部分矛盾。当 $N \ge 3$ 时，该引理的第二部分给出 $\mathbb{R}^{N-1}$ 中的一个奇异极小化锥，产生矛盾。

*第三部分.* 先设 $k \ge 3$ 和 $\sigma > 1$，并设 $C$ 是 $\mathbb{R}^k$ 中的极小化锥，满足 $\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$。我们断言：$\mathbb{R}^{k-1}$ 中存在极小化锥 $C'$，满足 $\mathcal{H}^{\sigma - 1}(\operatorname{sing}(C')) > 0$。点 $0$ 是 $\mathcal{H}^\sigma$-零测集。所以由 @lem:mnsr-content，$\operatorname{sing}(C)$ 中存在一点 $p \ne 0$，其爆破锥为 $C^*$，且满足 $\mathcal{H}^\sigma(\operatorname{sing}(C^*)) > 0$。由 @lem:mnsr-split，有 $\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$。假设 $\mathcal{H}^{\sigma-1}(\operatorname{sing}(C')) = 0$。则 $\operatorname{sing}(C')$ 可被集合 $A_i$ 覆盖，其直径至多为 $d_i$，其中 $0 < d_i \le 1$ 且 $\sum_i d_i^{\sigma-1} < \varepsilon$。对每个 $i$，至多有 $2 / d_i$ 个集合 $A_i \times J$ 覆盖 $A_i \times [0, 1]$，其区间 $J$ 的长度为 $d_i$，且这些集合的直径至多为 $\sqrt2 \, d_i$。现在
$$ \sum_i \frac{2}{d_i} \big( \sqrt2 \, d_i \big)^\sigma = 2^{1 + \sigma/2} \sum_i d_i^{\sigma-1} < 2^{1 + \sigma/2} \, \varepsilon . $$ {#eq:mnsr-product-cover}
所以 $\operatorname{sing}(C') \times [0, 1]$ 是 $\mathcal{H}^\sigma$-零测集，$\operatorname{sing}(C') \times \mathbb{R}$ 也是。这是矛盾。

现在假设对某个 $s > n - N$，有 $\mathcal{H}^s(\operatorname{sing}(E)) > 0$。由 @lem:mnsr-content，$\mathbb{R}^n$ 中存在极小化锥，其奇异集关于 $\mathcal{H}^s$ 具有正测度。我们把这个断言应用 $n - N$ 次，其中 $k = n, n - 1, \dots, N + 1$。这些步骤中的指数 $\sigma$ 至少为 $s - (n - N) + 1 > 1$。最后，我们得到 $\mathbb{R}^N$ 中的极小化锥 $C$，当 $\sigma = s - (n - N) > 0$ 时满足 $\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$。所以 $\operatorname{sing}(C)$ 包含一点 $p \ne 0$，从而包含所有点 $\frac1j p$。它们有极限点 $0$，这与第二部分矛盾。
:::

*这个界是最好的吗？* 假设 $\mathbb{R}^N$ 有奇异极小化锥 $C$。由第二部分，它的奇异集是 $\{ 0 \}$。则由 @lem:mnsr-product，$C \times \mathbb{R}^m$ 是 $\mathbb{R}^{N+m}$ 中的极小化子，其奇异集是 $m$-维平面 $\{ 0 \} \times \mathbb{R}^m$。所以第三部分就 $N$ 而言是最好的。该证明只用了四个事实：紧性、单调商、平坦爆破点处的正则性，以及 @eq:mnsr-translate 中的分裂。它对具有这些事实的其他变分问题同样适用。

::: check chk:mnsr-dimension-reduction
1. 为什么 @thm:mnsr-dimension-reduction 的第二部分不是 $n - N = 0$ 时第三部分的情形？
2. 第三部分的证明中，哪里用到 $s - (n - N)$ 为正，而不只是非负？
3. 假设有人在 $\mathbb{R}^k$ 中找到奇异极小化锥。这对 $N$ 说明了什么？
:::
