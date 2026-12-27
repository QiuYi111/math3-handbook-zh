---
title: 方阵的最小奇异值
---

对于$m = n$，@thm:rmn-two-sided的下界为负数且无意义。在本节中，$G$是服从$N(0, 1)$分布的$n \times n$矩阵，其各元素相互独立。$G$可逆吗？$\lVert G^{-1} \rVert = 1/s_n(G)$有多大？

::: theorem thm:rmn-smallest (最小奇异值) {lean="none: not in Mathlib"}
对每一个$n \ge 1$和每一个$\varepsilon > 0$
$$ \mathbb{P}\Big( s_n(G) \le \frac{\varepsilon}{\sqrt n} \Big) \le C \varepsilon . $$ {#eq:rmn-smallest}
常数$C = 4 \sqrt{2/\pi} = 3.19\ldots$已足够。
:::

这里用球面网格太昂贵了。网格必须足够细，才能让用并集上界造成的损失大于单个 $x$ 带来的微小概率增益。证明考察的是逆向量，先看一个固定方向，再看一个随机方向。

::: lemma lem:rmn-inverse (一个方向上的逆) {lean="none: not in Mathlib"}
$G$几乎必然可逆。对于固定的单位向量$x \in \mathbb{R}^n$，变量$1 / \lvert G^{-1} x \rvert$服从$\lvert g_1 \rvert$的分布，其中$g_1$服从$N(0, 1)$的分布。因此对于$r > 0$
$$ \mathbb{P}( \lvert G^{-1} x \rvert \ge r ) = \mathbb{P}\Big( \lvert g_1 \rvert \le \frac1r \Big) \le \sqrt{\frac2\pi} \; \frac1r . $$ {#eq:rmn-inverse}
:::

::: proof
可逆的。如果$G$是奇异的，则其某一行$G_i$位于其余行的张成空间$H$中。将第一行$e_j \notin H$投影到$H$的正交补空间上，并除以长度。得到的单位向量$\nu$与$H$正交，即使其余行线性相关也是如此。它是这些行的可测函数：若$M$是这些行组成的矩阵，投影是$I - M^{\mathsf T} (M M^{\mathsf T} + \delta I)^{-1} M$在$\delta \to 0$下的极限。行$G_i$与$\nu$线性无关，因此$\langle G_i, \nu \rangle$服从分布$N(0, 1)$，且其概率为$0$，概率值为$0$。

*一个方向。* 设 $U$ 是正交矩阵，且满足 $Ux = e_1$。则 $UG$ 的各列是相互独立的标准高斯向量（@prop:lind-gaussian-linear），因此 $UG$ 服从 $G$ 的分布。由于 $G^{-1} x = (UG)^{-1} e_1$，可以取 $x = e_1$。令 $z = G^{-1} e_1$。由 $Gz = e_1$ 得
$$ \langle G_1, z \rangle = 1 , \qquad \langle G_i, z \rangle = 0 \quad \text{for } i \ge 2 . $$
设 $H$ 为行 $G_2, \ldots, G_n$ 张成的空间，它几乎必然的维数为 $n - 1$。设 $\nu$ 为上面的单位向量，它只依赖于这些行。则 $z = \pm \lvert z \rvert \nu$，因此 $1 = \lvert z \rvert \, \lvert \langle G_1, \nu \rangle \rvert$，
$$ \frac{1}{\lvert G^{-1} e_1 \rvert} = \lvert \langle G_1, \nu \rangle \rvert = \operatorname{dist}(G_1, H) . $$ {#eq:rmn-row-distance}
向量 $\nu$ 与 $G_1$ 独立。因此对 $\nu$ 的每个取值，$\langle G_1, \nu \rangle$ 都服从分布 $N(0, 1)$，不加条件时也如此。它的密度至多为 $1/\sqrt{2\pi}$，而区间 $[-\frac1r, \frac1r]$ 的长度为 $\frac2r$。
:::

::: proof (@thm:rmn-smallest的证明)
设 $\theta$ 在 $S^{n-1}$ 上均匀分布，并与 $G$ 独立。先固定一个可逆矩阵 $G$。存在单位向量 $y$ 满足 $\lvert (G^{-1})^{\mathsf T} y \rvert = \lVert G^{-1} \rVert$，记 $(G^{-1})^{\mathsf T} y = \lVert G^{-1} \rVert z$，其中 $z$ 是单位向量。则
$$ \lvert G^{-1} \theta \rvert \ge \lvert \langle G^{-1} \theta, y \rangle \rvert = \lvert \langle \theta, (G^{-1})^{\mathsf T} y \rangle \rvert = \lVert G^{-1} \rVert \, \lvert \langle \theta, z \rangle \rvert . $$
以至少 $\frac12$ / $\theta$ 的概率，$\lvert \langle \theta, z \rangle \rvert \ge \frac{1}{2 \sqrt n}$。对于 $n \ge 3$，$\sqrt n \langle \theta, z \rangle$ 的密度低于 $0.4$（@eq:rvd-density-bound），因此另一种情况的概率至多为 $0.4$。对于 $n = 2$，其概率为 $\frac2\pi \arcsin \frac{1}{2 \sqrt2} < 0.24$，而对于 $n = 1$，概率为 $0$。

现在$G$又变成了随机的。根据上一个估计
$$ \mathbb{P}\Big( \lvert G^{-1} \theta \rvert \ge \frac{1}{2 \varepsilon} \Big) \ge \frac12 \, \mathbb{P}\Big( \lVert G^{-1} \rVert \ge \frac{\sqrt n}{\varepsilon} \Big) = \frac12 \, \mathbb{P}\Big( s_n(G) \le \frac{\varepsilon}{\sqrt n} \Big) . $$
对每个固定的 $\theta$，由 @lem:rmn-inverse 可得左侧至多为 $\sqrt{2/\pi} \cdot 2 \varepsilon$。因此随机的 $\theta$ 也有这个上界。
:::

因子$\sqrt n$来自随机方向，仅看到$\lVert G^{-1} \rVert$的一部分有序结构$1/\sqrt n$。随着@thm:rmn-upper的比率$s_1(G)/s_n(G)$，矩阵$G$的条件数最多为阶$n/\varepsilon$，概率至少为$1 - C\varepsilon - 2e^{-n}$。Edelman发现了极限分布[@edelman1988]，我们不加证明地陈述如下：
$$ \lim_{n \to \infty} \mathbb{P}\big( \sqrt n \, s_n(G) \le \varepsilon \big) = 1 - e^{-\varepsilon - \varepsilon^2/2} . $$ {#eq:rmn-edelman}
对于小的 $\varepsilon$ 这大约是 $\varepsilon$，所以 @eq:rmn-smallest 中的顺序是正确的。@fig:rmn-smallest 将极限与样本进行比较。

::: figure fig:rmn-smallest {fig=p8-rmn-smallest width=0.85}
$\sqrt n \, s_n(G)$ 的分布函数，每组 $2{,}000$ 个样本，分别为 $n = 2$（点线）、$n = 10$（虚线）和 $n = 100$（实线）。粗灰线是极限 @eq:rmn-edelman。左侧的直线是上界 $4 \sqrt{2/\pi} \, \varepsilon$。
:::

对于随机符号，@eq:rmn-row-distance 中的距离可以以较大概率等于 $0$，正如在 @cor:rmn-distance 之后所见。符号矩阵的两行相同或相反的概率为 $2^{1-n}$，因此对固定的 $n$，若上界随 $\varepsilon$ 趋于 $0$，那就是错的。鲁德elson 与 Vershynin 证明了正确的形式。

::: theorem thm:rmn-signs (Rudelson 与 Vershynin) {lean="none: far from Mathlib; the statement is quoted"}
设 $A$ 为 $n \times n$ 矩阵，各元素是某个随机变量的独立副本，该变量的均值为 $0$、方差为 $1$，且 $\psi_2$ 范数至多为 $K$。存在只依赖于 $K$ 的常数 $C > 0$ 和 $c \in (0, 1)$，使得
$$ \mathbb{P}\Big( s_n(A) \le \frac{\varepsilon}{\sqrt n} \Big) \le C \varepsilon + c^n \qquad \text{for all } \varepsilon \ge 0 . $$ {#eq:rmn-signs-bound}
:::

证明 [@rudelsonvershynin2008b] 超出本书范围。它衡量的是：法向量 $\nu$ 要乘以多大的倍数，才能接近一个整坐标向量。对于符号矩阵和 $\varepsilon = 0$，该定理给出矩阵奇异的概率至多为 $c^n$。Konstantin Tikhomirov 证明了该概率等于 $\big( \frac12 + o(1) \big)^n$ [@tikhomirov2020]。这正是两行或两列相同或相反的概率量级。

::: check chk:rmn-square
1. $G$和$s_n(G)$是什么用于$n = 1$？将精确概率与@eq:rmn-smallest进行比较。
2. 为什么$\nu$不能依赖于$G_1$？
3. 该定理未对$\mathbb{E} \lVert G^{-1} \rVert$给出上界。用@lem:rmn-inverse证明此平均值为无穷大。
:::
