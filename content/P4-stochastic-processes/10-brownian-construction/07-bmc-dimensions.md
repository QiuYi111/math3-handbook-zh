---
title: 多个维度与路径空间
---

在 $\mathbb{R}^d$ 的每条坐标轴上放一个实值布朗运动。结果与坐标轴无关。

::: definition def:bmc-brownian-rd ($\mathbb{R}^d$中的布朗运动)
取值于 $\mathbb{R}^d$ 的过程 $B = (B^1, \ldots, B^d)$ 若是 **d 维布朗运动**，当且仅当其坐标 $B^1, \ldots, B^d$ 是相互独立的布朗运动。对于 $x \in \mathbb{R}^d$，过程 $x + B$ 是从 $x$ 出发的该运动。
:::

::: lean def:bmc-brownian-rd
:::

它存在：取 $d$ 个概率空间的乘积，每个概率空间上都带有布朗运动，取其坐标。对于 $s < t$，增量 $B_t - B_s$ 的密度为 $(2 \pi (t - s))^{-d/2} e^{-\lvert x \rvert^2 / (2 (t - s))}$。该密度只依赖于长度 $\lvert x \rvert$，而且这种对称性对整个路径都成立。

::: proposition prop:bmc-rotation (旋转) {lean="none: the proof needs joint Gaussianity of independent Gaussian processes, which Mathlib does not have"}
设 $B$ 是一个 $d$ 维布朗运动，$Q$ 是一个 $d \times d$ 阶正交矩阵。则 $(Q B_t)_{t \ge 0}$ 是一个 $d$ 维布朗运动。特别地，对每个单位向量 $u$，$\langle u, B_t \rangle$ 都是实值布朗运动。
:::

::: proof
设 $W_t = Q B_t$。几乎每条路径 $W$ 都是连续的。对于有限多次 $t_1, \ldots, t_m$，变量 $B^i_{t_k}$ 构成一个高斯向量，因为它们来自 $d$ 个独立的高斯向量。因此，变量 $W^i_{t_k}$，它们是这些变量的线性组合，也构成一个高斯向量（@prop:lind-gaussian-linear）。它们的协方差为
$$ \operatorname{Cov}(W^i_s, W^j_t) = \sum_{k, l} Q_{ik} Q_{jl} \operatorname{Cov}(B^k_s, B^l_t) = \sum_k Q_{ik} Q_{jk} \min(s, t) = \begin{cases} \min(s, t) & i = j , \\ 0 & i \ne j , \end{cases} $$
因为$Q Q^{\mathsf T}$是恒等式。对于$i = j$，这表明每个$W^i$都是布朗运动。关于独立性，固定$i \ge 2$。由@prop:lind-uncorrelated-independent可知，$W^i$在有限多个时间点的取值与$W^1, \ldots, W^{i-1}$在有限多个时间点的取值相互独立。这类事件构成生成两个σ-代数的π-系统，因此由@thm:indep-pi-system知$W^i$与$(W^1, \ldots, W^{i-1})$相互独立。这一点对$i = 2, \ldots, d$也成立，所以所有坐标相互独立。

对于单位向量 $u$，取一个正交矩阵 $Q$，使其第一行为 $u$。
:::

@fig:bmc-planar展示了一条平面内的路径及其旋转后的路径。

::: figure fig:bmc-planar {fig=p4-bmc-planar width=1.0 panels=2}
用 $[0, 1]$ 条步长为 $2^{12}$ 的模拟平面布朗路径，numpy 种子为 $8$。(a) 这条路径，起点为 $0$，并标出终点。(b) 同一条路径绕 $0$ 旋转 $60$ 度。由 @prop:bmc-rotation，两幅图都来自同一个分布。
:::

::: example ex:bmc-direction (方向是均匀的)
设 $d = 2$ 且 $t > 0$。$B_t$ 的分布经每次旋转都不变。所以 $B_t$ 的角度在圆上均匀分布，并与 $\lvert B_t \rvert$ 独立。由密度中的极坐标，长度满足 $\mathbb{P}(\lvert B_t \rvert > r) = e^{-r^2/(2t)}$。
:::

## 路径空间

设$C = C[0, \infty)$为连续函数$w \colon [0, \infty) \to \mathbb{R}$的集合，配备度量
$$ \rho(v, w) = \sum_{n=1}^\infty 2^{-n} \min\Big(1, \max_{0 \le t \le n} \lvert v(t) - w(t) \rvert\Big) . $$ {#eq:bmc-path-metric}
则 $\rho(w_k, w) \to 0$ 当且仅当对每个 $n$，$w_k \to w$ 在 $[0, n]$ 上一致成立，即在每个紧集上一致成立。设 $\mathcal{C}$ 是 $C$ 上由坐标 $w \mapsto w(t)$（$t \ge 0$）生成的 σ-代数，与 P3 中一样。

::: proposition prop:bmc-borel-cylinder (路径空间的博雷尔集) {lean="none: the Polish metric on the continuous paths on the half line and the equality of the Borel and the cylinder sigma-algebras are long and are not in Lean yet"}
度量空间 $(C, \rho)$ 是完备且可分的，所以 $C$ 是波兰空间。它的博雷尔 σ-代数是 $\mathcal{C}$。
:::

::: proof
*完备性。* 设 $(w_k)$ 是 $\rho$ 的柯西列。则对每个 $n$，它都是 $[0, n]$ 上的一致柯西列，因而在该区间上一致收敛到一个连续函数（@cor:cmpl-continuous-functions）。不同 $n$ 上的极限彼此相容，并定义一个 $w \in C$，满足 $\rho(w_k, w) \to 0$。

*可分性。* 对每个 $n$，空间 $C[0, n]$ 有一个可数稠密集（@cor:sw-separable）。把它的每个函数 $g$ 在 $[n, \infty)$ 上延拓为常值函数 $g(n)$，并令 $A_n \subseteq C$ 为这些函数的集合。各 $A_n$ 的并 $A$ 是可数的。取 $w \in C$ 和 $\varepsilon > 0$。选取 $n$，使 $2^{-n} < \varepsilon/2$；再选取 $g \in A_n$，使它在 $[0, n]$ 上满足 $\lvert g - w \rvert < \varepsilon/2$。则 $\rho(g, w) < \varepsilon/2 + \sum_{j > n} 2^{-j} < \varepsilon$。所以 $A$ 是稠密的。

*博雷尔集。* 对 $\rho$ 而言，每个坐标 $w \mapsto w(t)$ 都是连续的，因而是博雷尔可测的，所以 $\mathcal{C}$ 包含于博雷尔 σ-代数中。反之，固定 $v \in C$。由于函数是连续的，
$$ \max_{0 \le t \le n} \lvert v(t) - w(t) \rvert = \sup \{ \lvert v(q) - w(q) \rvert : q \in [0, n] \text{ rational} \} $$
是可数个 $\mathcal{C}$ 可测的、关于 $w$ 的函数的上确界。所以 $w \mapsto \rho(v, w)$ 是 $\mathcal{C}$ 可测的，每个开球都属于 $\mathcal{C}$。设 $G$ 是开集。在可分空间中，它是其中球心属于 $A$、半径为有理数的开球的并。这是可数并，所以 $G \in \mathcal{C}$。
:::

P3 中未给出最后一部分的证明。现在魏纳测度 $\mathbb{W}$（@def:brown-wiener-measure）是定义在波兰空间上的一个概率律，而P3第5章关于弱收敛的理论适用于它。本书的最后一部分将其用于随机游走的极限情形。

与第1.6节比较。在$\mathbb{R}^{[0, \infty)}$中，集合$C$不可测，且很少有路径的函数是随机变量。而在$C$本身中，$\mathcal{C}$包含所有开集，因此路径的每一个连续函数都是随机变量。例子是$\max_{0 \le t \le 1} w(t)$和$\int_0^1 w(t)^2 \, dt$。一个路径都连续的过程$X$等同于$C$中的一个随机元素：映射$\omega \mapsto X(\omega)$对$\mathcal{C}$是可测的，当且仅当每个$X_t$都是随机变量。

同样的证明对空间$C([0, \infty), \mathbb{R}^d)$成立，其中$\lvert \cdot \rvert$是欧几里得范数。

::: check chk:bmc-dimensions
1. 设$B$为平面上的布朗运动。求$(B^1_t + B^2_t)/\sqrt2$的分布律，以及$B^1_t + 2 B^2_t$的分布律。
2. 计算 $\rho(v, w)$ 对于 $v = 0$ 和 $w(t) = t$，以及对于 $v = 0$ 和 $w = \frac12$。
3. $\{w \in C : w(t) \ge 0 \text{ for all } t \in [0, 1]\}$在$\mathcal{C}$中吗？用坐标说明理由，并用度量说明理由。
:::
