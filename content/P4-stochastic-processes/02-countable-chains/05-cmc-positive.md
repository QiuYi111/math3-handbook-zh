---
title: 正常返与零常返
---

常返状态以概率$1$返回，但返回的平均时间可能是无穷。P1 把平均返回时间$m_x$有限（@def:positive-recurrent）的常返状态称为正常返。另一种情形在这里也有专门的名称，因为在可数集上，连$\mathbb{Z}$上的游走这样简单的链也会出现这种情形。

::: definition def:cmc-null-recurrent (零常返状态)
常返状态$x$称为**零常返状态**，如果$m_x = \mathbb{E}_x[\tau_x^+] = \infty$。
:::

::: lean def:cmc-null-recurrent
:::

由@eq:cmc-visit-fraction，零常返状态会被访问无穷多次，但访问频率趋于$0$。本节的定理把正常返与平稳分布联系起来。

::: theorem thm:cmc-positive-recurrence (平稳分布与正常返) {lean="none: the proof needs recurrence theory and the strong Markov property for chains, which Mathlib does not have"}
设$P$不可约。下列条件等价。

1. 某个状态是正常返的。
2. 每个状态都是正常返的。
3. $P$具有平稳分布。

在这种情况下，平稳律$\pi$是唯一的，且
$$ \pi(x) = \frac{1}{m_x} \quad \text{for each } x \in S . $$ {#eq:cmc-kac}
:::

::: proof
设$x$是正常返的。由@prop:markov-recurrence-class，所有状态都是常返的。由@thm:cmc-invariant-measure，$\mu_x$是不变的；由@eq:cmc-excursion-mass，它的总质量为$m_x < \infty$。因此$\mu_x / m_x$是平稳分布，即 1 蕴含 3。

设$\pi$是平稳分布。先假设链是暂态的。对所有$x$和$y$，首次通过分解（@eq:mkv-first-passage）给出$\sum_n P^n(x, y) \le 1 + \sum_n P^n(y, y)$，由@thm:recurrence-criterion它有限。所以当$n \to \infty$时$P^n(x, y) \to 0$。在$\pi(y) = \sum_x \pi(x) P^n(x, y)$中，每一项至多为$\pi(x)$，且$\sum_x \pi(x) = 1$。由级数的控制收敛，对每个$y$有$\pi(y) = 0$，这不可能。所以链是常返的。固定$x$。由@thm:cmc-invariant-measure，$\pi = \pi(x) \mu_x$，其中$\pi(x) > 0$。对$S$求和，利用@eq:cmc-excursion-mass：$1 = \pi(x) m_x$。所以对每个$x$有$m_x = 1/\pi(x) < \infty$，即 3 蕴含 2。同一恒等式给出@eq:cmc-kac和唯一性。陈述 2 直接蕴含陈述 1。
:::

公式@eq:cmc-kac是**卡茨公式**：状态的平均返回时间等于其平稳概率的倒数。P1 对有限链证明了它（@thm:stationary-exists-unique）。对雨链，它给出$m_{\text{wet}} = 1343/269 \approx 4.993$，与@ex:cmc-rain-excursions中由游程算出的结果一致，并给出$m_{\text{dry}} = 1343/1074 \approx 1.2505$。

由@thm:cmc-positive-recurrence，正常返是类性质，零常返也是。所以不可约链恰好属于三类之一：暂态、零常返或正常返。该定理还给出一个判别法：不可约常返链正常返，当且仅当某个不变测度的总质量有限，因为它的所有不变测度都是同一个测度的倍数（@thm:cmc-invariant-measure）。

## 简单随机游走

对于在$\mathbb{Z}$上的简单随机游走，不变测度$\lambda(x) = 1$的总质量为无穷大，因此该游走是零复发的，如同@ex:markov-walk-null所示。返回时间的尾部显示了它返回的缓慢程度。

::: proposition prop:cmc-srw-null (在 Z 上随机游走的返回时间) {lean="none: this library has not stated the null recurrence and the law of the return time yet"}
对于$\mathbb{Z}$上的简单随机游走，对每个$n \ge 1$，
$$ \mathbb{P}_0(\tau_0^+ > 2n) = \binom{2n}{n} 4^{-n} , \qquad \frac{1}{2 \sqrt{n}} \le \binom{2n}{n} 4^{-n} \le \frac{1}{\sqrt{2n + 1}} . $$ {#eq:cmc-srw-tail}
特别地，$m_0 = \infty$，且$0$是零常返的。
:::

::: proof
设$u_n = P^{2n}(0, 0) = \binom{2n}{n} 4^{-n}$，$g_n = \mathbb{P}_0(\tau_0^+ = 2n)$。返回时间是偶数，首次通过分解（@eq:mkv-first-passage）对$n \ge 1$给出$u_n = \sum_{m=1}^{n} g_m u_{n-m}$。取$U(s) = \sum_{n \ge 0} u_n s^n$和$G(s) = \sum_{n \ge 1} g_n s^n$，其中$0 \le s < 1$，这表示$U = 1 + G U$。牛顿二项级数给出$\binom{2n}{n} 4^{-n} = (-1)^n \binom{-1/2}{n}$，因此$U(s) = (1 - s)^{-1/2}$和$G(s) = 1 - (1 - s)^{1/2}$。令$t_n = \mathbb{P}_0(\tau_0^+ > 2n) = 1 - g_1 - \cdots - g_n$。则
$$ \sum_{n \ge 0} t_n s^n = \frac{1 - G(s)}{1 - s} = (1 - s)^{-1/2} = U(s) , $$
且系数一致：$t_n = u_n$。

为求上下界，写$u_n = \prod_{k=1}^{n} \frac{2k - 1}{2k}$。由于$(2k - 1)(2k + 1) \le (2k)^2$，$u_n^2$的每个因子满足$\big(\frac{2k - 1}{2k}\big)^2 \le \frac{2k - 1}{2k + 1}$，右边各因子的乘积裂项可得$\frac{1}{2n + 1}$。由于$(2k - 1)^2 \ge 2k (2k - 2)$，当$k \ge 2$时每个因子至少为$\frac{2k - 2}{2k} = \frac{k - 1}{k}$，而$k = 1$对应的因子为$\frac14$。所以$u_n^2 \ge \frac14 \cdot \frac1n$。特别地$\mathbb{P}_0(\tau_0^+ = \infty) = \lim_n t_n = \lim_n u_n = 0$，所以$0$是常返的。最后$m_0 = \sum_{k \ge 0} \mathbb{P}_0(\tau_0^+ > k) \ge \sum_{n \ge 1} \frac{1}{2\sqrt{n}} = \infty$。
:::

斯特林公式给出$\binom{2n}{n} 4^{-n} \sim 1/\sqrt{\pi n}$（@fig:cmc-return-tail）。所以走$2n$步后仍远离$0$的概率约为$1/\sqrt{\pi n}$。到时刻$2$，一半的游程已经返回，但大约每$56$次游程中有一次在$2000$步之后仍未返回。

::: figure fig:cmc-return-tail {fig=p4-cmc-return-tail width=1.0}
简单随机游走的返回时间尾部 $\mathbb{P}_0(\tau_0^+ > 2n)$，按对数尺度绘制。直线表示精确值 $\binom{2n}{n} 4^{-n}$，当 $n$ 较大时，它趋近于斜率为 $-\frac12$ 的直线 $1/\sqrt{\pi n}$。圆点表示从 numpy 随机种子 $6$ 出发的 $10^5$ 次游程中，持续时间超过 $2n$ 的比例。
:::

## 生灭链

在$\mathbb{N}$上的生灭链，每步最多移动$1$。它具有
$$ P(k, k + 1) = p_k , \qquad P(k, k - 1) = q_k , \qquad P(k, k) = 1 - p_k - q_k , $$ {#eq:cmc-birth-death}
其中 $q_0 = 0$，且对 $k \ge 0$ 有 $p_k > 0$，对 $k \ge 1$ 有 $q_k > 0$，对所有 $k$ 有 $p_k + q_k \le 1$（@fig:cmc-birth-death）。它是不可约的。反射游走@eq:cmc-reflected-walk是当 $p_k = p$、$q_k = 1 - p$ 时的情形。P3 在连续时间下求得了同一类链的平稳分布（@prop:mkv-birth-death-stationary）。

::: figure fig:cmc-birth-death {fig=p4-cmc-birth-death width=1.0}
一个在$\mathbb{N}$上的生灭链。从$k$出发，以概率$p_k$向上移动，以概率$q_k$向下移动，以概率$r_k = 1 - p_k - q_k$保持不动。
:::

::: proposition prop:cmc-birth-death (生灭链的正返性) {lean="none: this library has not stated the part on positive recurrence yet"}
设 $w_0 = 1$，且对 $k \ge 1$ 有 $w_k = \prod_{j=1}^{k} p_{j-1} / q_j$。则 $w$ 是 @eq:cmc-birth-death 的不变测度。该链是正返的，当且仅当 $\sum_k w_k < \infty$；此时 $\pi(k) = w_k / \sum_j w_j$。
:::

::: proof
根据定义，$w_k p_k = w_{k+1} q_{k+1}$对每个$k \ge 0$成立。在$y \ge 1$处，@eq:cmc-invariant中的和为
$$ w_{y-1} p_{y-1} + w_y (1 - p_y - q_y) + w_{y+1} q_{y+1} = w_y q_y + w_y (1 - p_y - q_y) + w_y p_y = w_y , $$
在$y = 0$处为$w_0 (1 - p_0) + w_1 q_1 = w_0$。所以$w$是不变测度。若$\sum_k w_k < \infty$，则$w / \sum_k w_k$是平稳分布，由@thm:cmc-positive-recurrence可知链是正返的。反之，设链是正返的，平稳分布为$\pi$。它是常返的，所以由@thm:cmc-invariant-measure得$w = c \pi$对某个$c > 0$成立，且$\sum_k w_k = c$。
:::

对于反射游走，有 $w_k = r^k$，其中 $r = p/(1 - p)$。所以它正返当且仅当 $p < \frac12$，此时 $\pi(k) = (1 - r) r^k$，当 $p = 0.4$ 时这等于 $\frac13 (\frac23)^k$。由 @eq:cmc-kac 得 $m_0 = 1/(1 - r) = (1 - p)/(1 - 2p)$，与 @eq:cmc-reflected-m0 由游程得到的结果一致。

当$w_k$的和没有闭式表达时，我们在状态$K$处截断它。若对每个$k \ge K$都有$p_k / q_{k+1} \le r < 1$，则在$w_{k+1} \le r \, w_k$处成立，且尾部$\sum_{k > K} w_k$至多为$T = w_K r / (1 - r)$。令$W = w_0 + \cdots + w_K$，并令$\pi_K$为定义在$\{0, \ldots, K\}$上的概率分布$w_k / W$。则$\pi_K \ge \pi$在$\{0, \ldots, K\}$上成立，总变差距离为$d_{TV}(\pi_K, \pi) = 1 - W / \sum_j w_j \le T / (W + T)$。

::: algorithm alg:cmc-stationary-truncated (截断后的生灭链平稳分布)
```go file=examples/P4/chains/chains.go region=stationary-truncated
// StationaryTruncated returns the stationary law of the birth and death chain on {0, 1, 2, ...} with the up
// probabilities p(k) and the down probabilities q(k), cut at the state K, and a bound on its total variation
// distance from the true law. The caller gives r < 1 with p(k) / q(k+1) <= r for each k >= K. The weights are
// w_0 = 1 and w_k = w_{k-1} p(k-1) / q(k); their tail beyond K is at most T = w_K r / (1 - r), and the distance is
// at most T / (W + T), where W = w_0 + ... + w_K.
func StationaryTruncated(p, q func(k int) float64, K int, r float64) (pi []float64, bound float64) {
    w := make([]float64, K+1)
    w[0] = 1
    W := 1.0
    for k := 1; k <= K; k++ {
        w[k] = w[k-1] * p(k-1) / q(k)
        W += w[k]
    }
    for k := range w {
        w[k] /= W
    }
    T := w[K] * W * r / (1 - r)
    return w, T / (W + T)
}
```
:::

::: lean alg:cmc-stationary-truncated
:::

::: example ex:cmc-birth-death-truncated (收回的链)
设$p_k = 1/(k + 2)$对于$k \ge 0$，且$q_k = \frac12$对于$k \ge 1$。则$w_k = 2^k / (k + 1)!$，且$\sum_k w_k = (e^2 - 1)/2$，所以$\pi(0) = 2/(e^2 - 1) \approx 0.31304$。对于$k \ge 10$，我们有$p_k / q_{k+1} = 2/(k + 2) \le \frac16$。借助$K = 10$和$r = \frac16$，`StationaryTruncated`得出$\pi_K(0) \approx 0.31304$，且距离的上界低于$2 \cdot 10^{-6}$。对于反射行走，当$p = 0.4$和$r = \frac23$时，其上界为$(\frac23)^{K+1}$，即精确距离。
:::

::: check chk:cmc-positive
1. 利用@eq:cmc-kac求反射游走回到$0$的平均返回时间，其中$p = 0.25$。
2. 设 $p_k = p$，且对 $k \ge 1$ 有 $q_k = q$，其中 $p_0 = p$、$p + q \le 1$。在哪些$p$和$q$下，由@eq:cmc-birth-death给出的链是正返的？
3. 由@eq:cmc-srw-tail，给出简单随机游走中$\mathbb{P}_0(\tau_0^+ > 200)$的上界。
:::
