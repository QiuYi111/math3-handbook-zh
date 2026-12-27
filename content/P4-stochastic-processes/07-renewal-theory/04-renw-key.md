---
title: 布莱克韦尔定理与关键更新定理
---

离起点很远时，窗口$(t, t + h]$平均应包含$h / \mu$次更新。有一个障碍：如果所有寿命都是整数天，那么每天有一小时的窗口可能是空的。

::: definition def:renw-arithmetic (算术分布)
若存在某个$d > 0$，使$\mathbb{P}(X \in \{d, 2d, 3d, \ldots\}) = 1$，则$X > 0$的分布是*算术的*。这样的$d$中最大的称为该分布的*跨度*。否则，该分布是*非算术的*。
:::

::: lean def:renw-arithmetic
:::

最大的$d$存在：若$\mathbb{P}(X = x_0) > 0$，则每个这样的$d$都是数$x_0, \frac{x_0}{2}, \frac{x_0}{3}, \ldots$之一，而不小于任一给定正数的只有有限个。有密度的分布是非算术的。

::: theorem thm:renw-blackwell (布莱克韦尔更新定理) {lean="none: Blackwell's renewal theorem is not in Mathlib and needs a long coupling proof"}
1. 设$X$的分布是算术的，跨度为$d$。则当$n \to \infty$取遍所有整数时，$\mathbb{P}(nd \text{ is a renewal time}) \to \dfrac{d}{\mu}$。
2. 设$X$的分布是非算术的。则对每个$h > 0$，当$t \to \infty$时，$U(t + h) - U(t) \to \dfrac h\mu$。

两部分合起来就是**布莱克韦尔更新定理**。它们对$\mu = \infty$也成立，极限为$0$。
:::

我们证明第1部分（$\mu < \infty$）。@exr:renw-blackwell-infinite处理$\mu = \infty$的情形。第2部分不证。Durrett给出了证明，见[@durrett2019，定理2.6.4]；@exr:renw-blackwell-coupling通过他关于有密度分布的耦合方法的简化版引出证明。

::: proof
*第1部分，$\mu < \infty$。* 以$d$为单位计量时间，使$d = 1$。记$p_k = \mathbb{P}(X = k)$和$u_n = \mathbb{P}(n \text{ is a renewal time})$，其中$u_0 = 1$。设$A_n = n - S_{N_n}$为时刻$n$的年龄。从年龄$i$出发，若物品寿命超过$i + 1$，下一个年龄是$i + 1$；若物品在年龄$i + 1$失效，下一个年龄是$0$。因此$(A_n)$是从$0$出发的马尔可夫链，
$$ P(i, 0) = \frac{p_{i+1}}{\mathbb{P}(X > i)} , \qquad P(i, i + 1) = \frac{\mathbb{P}(X > i + 1)}{\mathbb{P}(X > i)} , $$ {#eq:renw-age-chain}
状态为$i \ge 0$，其中$\mathbb{P}(X > i) > 0$。该链恰好在更新时刻处于$0$，所以$u_n = P^n(0, 0)$。

从$0$出发，链经过一个寿命超过$i$的物品到达每个状态$i$；从每个状态都能回到$0$，因为$X$有限。所以该链不可约。回到$0$的时间服从$X$的分布，所以均值为$\mu < \infty$。因此该链正常返偏，且$\pi(0) = 1/\mu$（@thm:cmc-positive-recurrence）。$0$的周期整除每个满足$p_k > 0$的$k$，因为$P^k(0, 0) \ge p_k$。若周期为$r > 1$，$X$的所有值都是$r$的倍数，跨度就不会是$1$。所以该链非周期，由@thm:cmc-convergence得$u_n = P^n(0, 0) \to \pi(0) = 1/\mu$。
:::

::: example ex:renw-dice (绕着棋盘走一圈)
一枚棋子按掷公平骰子的结果移动。间隔在$\{1, \ldots, 6\}$上均匀分布，跨度为$1$，且$\mu = \frac72$。所以棋子停在远处方格的概率接近$\frac27 \approx 0.2857$。靠近起点时，各方格不同。递推$u_n = \sum_{k=1}^6 \frac16 u_{n-k}$连同$u_0 = 1$以及$n < 0$时的$u_n = 0$给出$u_1 = 0.1667$、$u_6 = 0.3602$和$u_7 = 0.2536$。当$n = 20$时，值为$0.2856$（@fig:renw-blackwell (a)）。
:::

::: figure fig:renw-blackwell {fig=p4-renw-blackwell width=1.0 panels=2}
算术分布与非算术分布的布莱克韦尔定理。（a）骰子棋子在方格$n$停下的概率$u_n$，极限为$\frac27$。（b）窗口长度为$1$内更新次数的均值$U(t + 1) - U(t)$，间隔取形状参数$8$、均值$2$的伽马分布，由@alg:renw-equation计算。极限为$\frac12$。
:::

## 直接黎曼可积函数

在@eq:renw-solution中，距$t$之前$s$处的更新权重为$z(s)$，长度为$ds$的窗口平均包含$ds/\mu$个这样的更新。所以预期$Z(t) \to \frac1\mu \int_0^\infty z(s) \, ds$。要使这个极限成立，$z$在远处不能有太多细尖峰。

::: definition def:renw-dri (直接黎曼可积性)
对于$z : [0, \infty) \to \mathbb{R}$和$\delta > 0$，设$\overline z_k$和$\underline z_k$分别为$z$在$[k \delta, (k + 1) \delta)$上的上确界和下确界。函数$z$是**直接黎曼可积**的，如果$\delta \sum_k \sup_{[k\delta, (k+1)\delta)} |z| < \infty$对每个$\delta > 0$成立，且
$$ \delta \sum_{k=0}^{\infty} (\overline z_k - \underline z_k) \to 0 \quad \text{as } \delta \to 0 . $$ {#eq:renw-dri}
:::

::: lean def:renw-dri
:::

此时上和$\delta \sum_k \overline z_k$与下和$\delta \sum_k \underline z_k$有相同的极限$\int_0^\infty z(s) \, ds$。这类函数的和与数乘也直接黎曼可积。这比积分有限更严格：一个函数在每个整数$n \ge 1$处取$1$于$[n, n + 4^{-n})$，其余处取$0$，它的积分是$\frac13$，但每个上和都是无穷大。

::: lemma lem:renw-dri-monotone (递减函数)
设$z \ge 0$递减，$z(0) < \infty$，$\int_0^\infty z(s) \, ds < \infty$。则$z$直接黎曼可积。
:::

::: proof
这里$\overline z_k = z(k \delta)$，$\underline z_k \ge z((k + 1) \delta)$。由$\delta \, z((k+1) \delta) \le \int_{k \delta}^{(k+1) \delta} z(s) \, ds$，和$\delta \sum_k \overline z_k$不超过$\delta z(0) + \int_0^\infty z(s) \, ds < \infty$。差分逐项相消：$\delta \sum_k (\overline z_k - \underline z_k) \le \delta \sum_k \big( z(k \delta) - z((k+1) \delta) \big) \le \delta z(0) \to 0$。
:::

::: lean lem:renw-dri-monotone
:::

## 关键更新定理

::: theorem thm:renw-key (关键更新定理) {lean="none: the proof rests on Blackwell's renewal theorem, which is not in Lean yet"}
设$Z$是$z$的更新方程的解，由@eq:renw-solution给出。

1. 若$X$的分布非算术，且$z$可测并直接黎曼可积，则
$$ Z(t) \to \frac1\mu \int_0^\infty z(s) \, ds \quad \text{as } t \to \infty . $$ {#eq:renw-key}
2. 若$X$的分布是算术的，跨度为$d$，且$\sum_{k \ge 0} |z(kd)| < \infty$，则当$n \to \infty$时，$Z(nd) \to \frac d\mu \sum_{k \ge 0} z(kd)$。

这是**关键更新定理**。
:::

::: proof
*第2部分。* 更新时刻都是$d$的倍数，所以$Z(nd) = \sum_{k=0}^n z(kd) \, u_{n-k}$，其中$u_m = \mathbb{P}(md \text{ is a renewal time})$，$u_0 = 1$。对每个$k$，由@thm:renw-blackwell得$u_{n-k} \to d/\mu$，且$0 \le u_m \le 1$。由求和的控制收敛，极限如所断。

*第1部分，对阶梯函数。* 固定$\delta > 0$，令$z = \sum_k a_k \mathbf{1}_{[k \delta, (k+1) \delta)}$，其中$\sum_k |a_k| < \infty$。则$z(t - S_n) = a_k$当且仅当$S_n$在$I_k = (t - (k + 1) \delta, t - k \delta]$中。所以$Z(t) = \sum_k a_k \, v_k(t)$，其中$v_k(t)$是满足$S_n \in I_k$的$n \ge 0$的平均个数。当$t > (k+1) \delta$时，时刻$0$不在$I_k$中，所以由@thm:renw-blackwell得$v_k(t) = U(t - k\delta) - U(t - (k+1) \delta) \to \delta/\mu$。由@eq:renw-window，对所有$k$和$t$，$v_k(t) \le 2 + U(\delta)$，其中$1$是为时刻$0$加上的一项。由控制收敛，$Z(t) \to \frac \delta\mu \sum_k a_k$。

*第一部分一般情形。* 对$\delta > 0$，设$\overline z$和$\underline z$是取值分别为$\overline z_k$和$\underline z_k$的阶梯函数。则$\underline z \le z \le \overline z$，而解按@eq:renw-solution的同一顺序排列。由第一种情形，
$$ \frac \delta\mu \sum_k \underline z_k \le \liminf_{t \to \infty} Z(t) \le \limsup_{t \to \infty} Z(t) \le \frac \delta\mu \sum_k \overline z_k . $$
当$\delta \to 0$时，两端都趋于$\frac1\mu \int_0^\infty z(s) \, ds$。
:::

布莱克韦尔定理是$z = \mathbf{1}_{[0, h)}$的情形，所以这两个定理等价。

::: pitfall pit:renw-span (略去跨度)
对于算术型分布@eq:renw-key，当$t$取遍所有实数时不成立。设$X = 1$为常数，且$z = \mathbf{1}_{[0, 1/2)}$。则当$t$的小数部分小于$\frac12$时，$Z(t)$为$1$，否则为$0$。极限不存在。
:::

::: check chk:renw-key
1. 求$\{4, 6\}$上、$\{\frac12, \frac13\}$上和$\{1, \sqrt 2\}$上的分布的跨度，每个分布都有两个相等的权重。
2. 一个棋子按两枚均匀骰子的点数之和移动。它停在远处某格的概率是多少？
3. $z(s) = \min(1, 1/s^2)$是否直接黎曼可积？$z(s) = \min(1, 1/s)$呢？
:::
