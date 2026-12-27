---
title: 由科尔莫戈罗夫定理得到布朗运动
---

第1章给出了一个具有正确分布的过程，上一节修补了它的路径。只缺一个矩的计算。设$Z \sim N(0, 1)$。分部积分得$\mathbb{E}[Z^{2m}] = (2m - 1) \, \mathbb{E}[Z^{2m - 2}]$，所以
$$ \mathbb{E}[Z^{2m}] = (2m - 1)!! = 1 \cdot 3 \cdot 5 \cdots (2m - 1) . $$ {#eq:bmc-double-factorial}
若$X_t - X_s \sim N(0, \lvert t - s \rvert)$，则增量具有$\lvert t - s \rvert^{1/2} Z$的分布，且
$$ \mathbb{E} \lvert X_t - X_s \rvert^{2m} = (2m - 1)!! \, \lvert t - s \rvert^m . $$ {#eq:bmc-increment-moments}

::: theorem thm:bmc-existence (布朗运动的存在性) {lean="none: a continuous Brownian motion needs the Kolmogorov-Chentsov theorem, and Mathlib has IsBrownianReal but no construction"}
存在一个概率空间，其上有一个布朗运动$(B_t)_{t \ge 0}$，使得$B_0 = 0$，且每条路径都连续。
:::

::: proof
函数$\min(s, t)$在$[0, \infty)$上半正定（@eq:brown-min-psd）。所以由@cor:kext-existence，存在一个均值为$0$、协方差为$\min(s, t)$的高斯过程$X$。它的增量满足$\operatorname{Var}(X_t - X_s) = t + s - 2 \min(s, t) = \lvert t - s \rvert$。由@eq:bmc-increment-moments取$m = 2$，得
$$ \mathbb{E} \lvert X_t - X_s \rvert^4 = 3 \lvert t - s \rvert^2 . $$ {#eq:bmc-fourth}
这正是@eq:bmc-moment中$\alpha = 4$、$\beta = 1$、$C_T = 3$的情形。所以由@thm:bmc-kolmogorov-chentsov得到修正$\tilde X$，它的每条路径都连续。它与$X$有相同的有限维分布，所以它是布朗运动。特别地，$\tilde X_0 = 0$几乎必然成立。令$B_t = \tilde X_t - \tilde X_0$。这个过程与$\tilde X$不可区分，从$0$出发，且所有路径都连续。
:::

二阶矩并不够：$\mathbb{E} \lvert X_t - X_s \rvert^2 = \lvert t - s \rvert$的指数是$1$，就像泊松过程一样。这两个过程在速率$1$下增量的方差相同。四阶矩能把它们区分开，因为一次大小为$1$的罕见跳跃会把它的所有阶矩都保持在$\lvert t - s \rvert$的量级。

取$\alpha = 4$和$\beta = 1$时，路径具有小于$\frac14$的霍尔德阶。更高的矩可以得到更好的结果。

::: corollary cor:bmc-holder (低于 1/2 的霍尔德阶数) {lean="none: the proof rests on the Kolmogorov-Chentsov theorem, which is not in Lean yet"}
设$B$为布朗运动。几乎必然地，对每个$\gamma \in (0, \frac12)$和每个$T > 0$，$B$的路径在$[0, T]$上关于$\gamma$阶霍尔德连续。
:::

::: proof
设 $m \ge 2$。由 @eq:bmc-increment-moments 得，在 $\alpha = 2m$ 和 $\beta = m - 1$ 下 @eq:bmc-moment 成立。所以 $B$ 有一个修正 $\tilde B^{(m)}$，它的路径在每个 $[0, T]$ 上关于任何低于 $\frac{m - 1}{2m} = \frac12 - \frac1{2m}$ 的阶都霍尔德连续。几乎每条 $B$ 的路径都是连续的。所以由 @prop:bmc-indistinguishable 得，$B$ 与 $\tilde B^{(m)}$ 不可区分，并且存在一个概率为 $1$ 的事件 $\Omega_m$，在这个事件上两条路径相等。在 $\bigcap_{m \ge 2} \Omega_m$ 上，$B$ 的路径在每个 $[0, T]$ 上关于任何低于 $\frac12$ 的阶都霍尔德连续，因为 $\frac12 - \frac{1}{2m} \to \frac12$。
:::

一个程序无法检查细网格上的所有点对 $s, t$，但它可以检查所有二进制网格的步长。由 @eq:bmc-chain，数
$$ K_n(\gamma) = \max_{j \le n} 2^{j \gamma} M_j $$ {#eq:bmc-dyadic-quotient}
控制着路径在 $D_n$ 上的霍尔德商，最多相差一个只依赖于 $\gamma$ 的因子。而 $K_n(\gamma)$ 本身就是若干霍尔德商的最大值。@fig:bmc-holder 展示了一条路径的情况。

::: figure fig:bmc-holder {fig=p4-bmc-holder width=1.0}
包含 $2^{20}$ 步、来自 numpy 种子 $2$ 的一条模拟路径的二进制霍尔德商 $K_n(\gamma)$，对应阶数 $\gamma = 0.4$、$0.5$ 和 $0.6$。对于 $\gamma = 0.4$，它从 $n = 3$ 起保持值 $2.38$。从 $n = 4$ 到 $n = 20$，在 $\gamma = 0.5$ 时由 $2.93$ 增长到 $5.59$，在 $\gamma = 0.6$ 时由 $3.61$ 增长到 $22.38$。
:::

## 两种构造

这是布朗运动的第二种构造方法。第一种是莱维构造。莱维构造是显式函数之和，系数是相互独立的正态变量，程序可以照它来做：每一层都填入上一层的中点。

::: algorithm alg:bmc-levy (莱维的中点) {lean="none: this library has only the covariances of one step, not the joint law"}
已知长度为 $h$ 的区间两端处的值，中点值是两端值的平均，再加上一个独立的 $N(0, h/4)$ 变量。经过 $n$ 层后，路径在时刻 $k 2^{-n}$ 的值就已确定，并且联合分布是精确的。

```go file=examples/P4/brownian/brownian.go region=levy
// LevyPath returns a Brownian path at the times k/2^n. Level j fills the
// midpoints of the intervals of length h = 2^(1-j): the mean of the two ends
// plus a normal variable with the variance h/4.
func LevyPath(rng *rand.Rand, n int) []float64 {
    size := 1 << n
    b := make([]float64, size+1)
    b[size] = rng.NormFloat64()
    for gap := size; gap > 1; gap /= 2 {
        sd := math.Sqrt(float64(gap)/float64(size)) / 2
        for k := 0; k < size; k += gap {
            b[k+gap/2] = (b[k]+b[k+gap])/2 + sd*rng.NormFloat64()
        }
    }
    return b
}
```
:::

本节的构造不提供这样的具体做法。作为交换，它只需要分布和一个矩的界，因此适用于第10.8节中的每一个过程。这两个过程在连续函数空间上的分布相同，因为该空间上的分布由其有限维分布唯一确定。这个分布就是维纳测度（@def:brown-wiener-measure）。

::: check chk:bmc-existence
1. 求 $\mathbb{E} \lvert B_t - B_s \rvert^6$，以及由此得到的霍尔德阶数。
2. 要用科莫戈罗夫-切恩索夫定理得到阶数 $0.45$，需要哪个矩？
3. 为什么证明 @cor:bmc-holder 时不能直接取 $m = \infty$？
:::
