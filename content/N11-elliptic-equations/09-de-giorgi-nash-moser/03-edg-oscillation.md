---
title: 振幅减小
---

## 一步的代价

@thm:edg-bounded 控制 $u$ 的大小，并不控制它的变化。有界函数可以跳跃。禁止跳跃的是能量：属于 $W^{1,2}$ 的函数要从一个水平到另一个水平，中间必须有梯度；而梯度落在小集合上，代价很高（@fig:edg-isoperimetric）。

::: lemma lem:edg-isoperimetric (一步的代价)
设 $u \in W^{1,2}(B_r)$ 和 $k < l$。设 $P = \{ u \le k \}$、$Q = \{ u \ge l \}$ 和 $M = \{ k < u < l \}$ 是 $B_r$ 的三部分。那么
$$ (l - k) \, |P| \, |Q| \le C \, r^{n+1} \int_M |\nabla u| \, dx \le C \, r^{n+1} \, |M|^{1/2} \Big( \int_M |\nabla u|^2 \, dx \Big)^{1/2} , $$ {#eq:edg-isoperimetric}
其中$C$仅依赖于$n$。
:::

::: figure fig:edg-isoperimetric {fig=n11-edg-isoperimetric width=0.9}
(a) 圆盘中 @lem:edg-isoperimetric 的三个集合。(b) 沿虚线切开的 $u$ 的截面。函数在阴影集合 $M$ 上从 $k$ 升到 $l$。如果 $M$ 很窄，斜率就很陡。
:::

::: proof
设 $v = \min \big( (u - k)_+ , \, l - k \big)$。则 $v = 0$ 在 $P$ 上，$v = l - k$ 在 $Q$ 上，且 $\nabla v$ 在 $M$ 上是 $\nabla u$，在其余处是 $0$（@lem:esb-truncation）。设 $m$ 是 $v$ 在 $B_r$ 上的平均值。由 @thm:esm-poincare-wirtinger 与 $p = 1$，按 $B_r$ 缩放，
$$ m \, |P| + (l - k - m) \, |Q| \le \int_{B_r} |v - m| \, dx \le C r \int_M |\nabla u| \, dx . $$
左边至少为$(l - k) \min(|P|, |Q|) \ge (l - k) \, |P| \, |Q| / |B_r|$。第二个不等式是柯西-施瓦茨不等式。
:::

所以如果$u$有能量界，且$P$和$Q$都有确定的大小，那么$M$也有确定的大小。这是德吉奥吉的第二个想法，他就是这么运用的。

::: lemma lem:edg-oscillation (最大值下方的一个空隙)
设 $\theta \in (0, 1)$。存在 $\eta \in (0, \frac12)$，它只依赖于 $n$、$q$、$a_0$、$a_1$ 和 $\theta$，并有如下性质。设 $w$ 在 $B_R$ 中满足带有数 $N \le \eta$ 的水平不等式 @eq:edg-levels，设 $w \le 1$ 在 $B_R$ 中，且
$$ |\{ w \le 0 \} \cap B_{R/2}| \ge \theta \, |B_{R/2}| . $$
则在 $B_{R/4}$ 中 $w \le 1 - \eta$。
:::

::: proof
*计划*。我们透过一块玻璃观察 $w$，这块玻璃把 $1$ 下方的区域放大 $2$，如此反复。每一步中，零点集的大小保持不变。如果大值集合的大小也保持不变，那么两步之间的区域在每一步都有确定的体积，而且这些区域互不相交。因此，经过有限步后，大值集合变得很小。于是 @thm:edg-bounded 说明，在更小的球内没有这样的值。

设 $R = 1$。对于 $j \ge 0$，设
$$ w_j = 2^j (w - 1) + 1 , \qquad \text{so that} \quad w_0 = w , \quad w_{j+1} = 2 w_j - 1 , \quad w_j \le 1 . $$
则 $w_j = 2^j (w - (1 - 2^{-j}))$ 满足带有数 $2^j N$ 的水平不等式。设
$$ P_j = \{ w_j \le 0 \} , \quad M_j = \{ 0 < w_j < \tfrac12 \} , \quad Q_j = \{ w_j \ge \tfrac12 \} = \{ w_{j+1} \ge 0 \} $$
是 $B_{1/2}$ 的部分。我们有 $P_j \supset P_0$，所以 $|P_j| \ge \theta |B_{1/2}|$。集合 $M_j$ 是 $\{ 1 - 2^{-j} < w < 1 - 2^{-j-1} \}$。因此集合 $M_j$ 互不相交。

设 $J \ge 1$ 且 $2^J N \le 1$。对于 $j < J$，使用 @eq:edg-levels，取 $k = 0$ 和一个固定的截断函数，该函数在 $B_{1/2}$ 上为 $1$。因为 $0 \le (w_j)_+ \le 1$，这给出 $\int_{B_{1/2}} |\nabla (w_j)_+|^2 \, dx \le C$。现在，对 $(w_j)_+$ 在水平 $0$ 和 $\frac12$ 处应用 @lem:edg-isoperimetric，可得
$$ \tfrac12 \, \theta \, |B_{1/2}| \, |Q_j| \le C |M_j|^{1/2} , \qquad \text{so} \quad |Q_j|^2 \le C_1 |M_j| . $$ {#eq:edg-thin-zone}
设 $\mu > 0$。若 $|Q_j| > \mu$对所有 $j < J$成立，则 $J \mu^2 \le C_1 \sum_j |M_j| \le C_1 |B_{1/2}|$。因此对于 $J > C_1 |B_{1/2}| / \mu^2$，存在一个 $j < J$满足 $|Q_j| \le \mu$。

对于这个$j$，我们有$0 \le (w_{j+1})_+ \le 1$，且$(w_{j+1})_+ = 0$在$B_{1/2} \setminus Q_j$中。以@thm:edg-bounded的常数$C_2 \ge 1$，在球$B_{1/2}$中，
$$ \sup_{B_{1/4}} w_{j+1} \le C_2 \Big( \Big( \frac{\mu}{|B_{1/2}|} \Big)^{1/2} + 2^{j+1} N \Big) . $$
先选$\mu = |B_{1/2}| / (4 C_2)^2$，再选$J$，然后选$\eta = 2^{-J} / (4 C_2)$。对于$N \le \eta$，右边至多为$\frac14 + \frac14$。所以$w_{j+1} \le \frac12$在$B_{1/4}$中，这意味着$w \le 1 - 2^{-j-2} \le 1 - 2^{-J-1} \le 1 - \eta$。
:::

步数 $J$ 很大。所以 $\eta$ 很小，但它不依赖于任何我们不知道的量。

## 霍尔德连续性

::: lemma lem:edg-decay (从一步到所有尺度)
设 $\omega \colon (0, \rho] \to [0, \infty)$ 递增，并设 $0 < \eta < 1$、$\sigma > 0$ 和 $K \ge 0$，其中
$$ \omega(r/4) \le (1 - \eta) \, \omega(r) + K (r/\rho)^\sigma \qquad \text{for } 0 < r \le \rho . $$ {#eq:edg-decay-step}
设 $0 < \gamma \le \min(\sigma, 1)$ 与 $4^\gamma (1 - \eta) \le 1 - \frac\eta2$。则 $\omega(r) \le C (r/\rho)^\gamma ( \omega(\rho) + K )$ 对于 $0 < r \le \rho$ 成立，其中 $C$ 仅依赖于 $\eta$。
:::

::: proof
设 $z_j = 4^{j\gamma} \omega(4^{-j} \rho)$。则 $z_{j+1} \le (1 - \frac\eta2) z_j + 4K$，因为 $4^{j\gamma} 4^{-j\sigma} \le 1$ 和 $4^\gamma \le 4$。由归纳法得 $z_j \le \omega(\rho) + \frac{8K}{\eta}$。若 $4^{-j-1} \rho < r \le 4^{-j} \rho$，则 $\omega(r) \le 4^{-j\gamma} z_j \le 4 \, (r/\rho)^\gamma z_j$。
:::

::: theorem thm:edg-holder (De Giorgi-Nash-Moser 定理)
设 $U \subset \mathbb{R}^n$ 为开的有界集，$q > n$，$f \in L^{q/2}(U)$ 且 $F \in L^q(U; \mathbb{R}^n)$。存在 $\gamma \in (0, 1)$ 和 $C$，它们只依赖于 $n$、$q$、$a_0$ 和 $a_1$，并有如下性质。设 $u \in H^1(U)$ 是 $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$ 在 $U$ 中的弱解。在零测集上作改变后，$u$ 是连续的，且对每个球 $B_R = B_R(x_0) \subset U$ 和每个 $m \in \mathbb{R}$
$$ |u(x) - u(y)| \le C \Big( \frac{|x - y|}{R} \Big)^\gamma \big( m_2(u - m, B_R) + N_R \big) \qquad \text{for } x, y \in B_{R/2} . $$ {#eq:edg-holder}
若$f = 0$和$F = 0$，则$\gamma$和$C$仅依赖于$n$、$a_0$和$a_1$。
:::

这是**德吉奥吉-纳什-莫泽定理**。

::: proof
设 $x \in B_{R/2}(x_0)$ 且 $\rho = \frac R4$。本证明中所有球 $B_r$ 的中心都是 $x$。我们有 $B_{2\rho} \subset B_R(x_0)$，所以对 $u - m$ 应用 @thm:edg-bounded 可得
$$ \sup_{B_\rho} |u - m| \le C E , \qquad E = m_2(u - m, B_R(x_0)) + N_R . $$
设 $\omega(r) = \sup_{B_r} u - \inf_{B_r} u$ 是 $u$ 在 $B_r$ 中的*振幅*，其中 $r \le \rho$。球 $B_r$ 中数据的个数至多为 $(r/\rho)^\delta N_R$。

*一步*。设 $\omega(r) > 0$，并设 $c$ 是 $\sup_{B_r} u$ 与 $\inf_{B_r} u$ 之间的中间值。函数 $w = \frac{2}{\omega(r)} (u - c)$ 在 $B_r$ 中满足 $|w| \le 1$。集合 $\{ w \le 0 \}$ 与 $\{ -w \le 0 \}$ 中至少有一个占 $B_{r/2}$ 的至少一半。我们可以假设是第一个，因为 $-u$ 满足同一形式的方程。设 $\eta$ 是 @lem:edg-oscillation 对于 $\theta = \frac12$ 的数。函数 $w$ 满足带有数 $\frac{2}{\omega(r)} (r/\rho)^\delta N_R$ 的水平不等式。如果这个数至多为 $\eta$，那么在 $B_{r/4}$ 中 $w \le 1 - \eta$，因而 $\omega(r/4) \le (1 - \frac\eta2) \, \omega(r)$。否则 $\omega(r) < \frac2\eta (r/\rho)^\delta N_R$。两种情形下都有
$$ \omega(r/4) \le \Big( 1 - \frac\eta2 \Big) \, \omega(r) + \frac2\eta \Big( \frac r\rho \Big)^\delta N_R . $$ {#eq:edg-one-step}

*所有步骤*。由 @lem:edg-decay，存在只依赖于 $\eta$ 和 $\delta$ 的 $\gamma$，使得 $\omega(r) \le C (r/\rho)^\gamma (\omega(\rho) + N_R) \le C (r/R)^\gamma E$。设 $x, y \in B_{R/2}(x_0)$ 是 $u$ 的勒贝格点。若 $|x - y| < \frac\rho2$，则 $B_{2|x-y|}(x)$ 同时是二者的邻域，且 $|u(x) - u(y)| \le \omega(2|x - y|)$。这就是 @eq:edg-holder。若 $|x - y| \ge \frac\rho2$，则用 $|u(x) - u(y)| \le 2CE$。所以 $u$ 在 $B_{R/2}(x_0)$ 的勒贝格点（几乎所有的点）上一致连续，并可延拓为具有同一不等式的连续函数。没有右端项时，取 $q = 2n$。
:::

步骤 @eq:edg-one-step 说明，从一个球到下一个球，振幅会减少一个固定的比例。这就是**振幅衰减**（@fig:edg-oscillation）。它只涉及一个尺度，并且在每个尺度上都成立，数 $\eta$ 相同，因为缩放时 $a_0$ 和 $a_1$ 不变。对于连续的 $A$，算子会越来越像常系数算子。这里在小球中什么也不会改善。因此我们得到指数，但得不到导数。

::: figure fig:edg-oscillation {fig=n11-edg-oscillation width=0.75}
$u = r^{1/2} \cos \theta$ 在半径为 $4^{-j}$ 的球中的最大值和最小值，其中 $j = 0, \dots, 4$。方框表示每个球中的值带。从一个方框到下一个方框，宽度按因子 $\frac12$ 减小，这意味着 $4^{-1/2}$。
:::

$\gamma$ 是什么？证明给出的数远小于 $\sqrt{a_0 / a_1}$。在多数应用这并不要紧：任何 $\gamma > 0$ 都是起点，再接一个论证就能改进它。@sec:edg-hilbert 是最好的例子。

::: check chk:edg-oscillation
1. 在 @lem:edg-isoperimetric 中，设 $n = 1$，$r = 1$，并让 $u$ 在中段一个长度为 $\varepsilon$ 的区间上从 $k$ 升到 $l$。不用 $C$，计算第一个不等式的两边。
2. 在球的左半部分为$0$、右半部分为$1$的函数是有界的，并满足$w \le 1$。哪一个@lem:edg-oscillation的假设不成立？
3. 假设 $\omega(r/4) \le \frac12 \omega(r)$ 对所有 $r \le 1$ 成立。哪一个指数随之成立？
4. 证明@thm:edg-holder时，为何必须使用$u$是解，而不仅仅是一个次解？
:::
