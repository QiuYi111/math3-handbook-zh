---
title: 初等更新定理
---

$N_t / t$几乎必然收敛，本身并不能推出均值$U(t)/t$的极限。Wald 恒等式可以做到这一点。

::: theorem thm:renw-elementary (初等更新定理) {lean="none: the proof joins the strong law with Wald's identity and the case of infinite mean, a long argument that is not in Lean yet"}
对每个更新过程，当$t \to \infty$时，$\dfrac{U(t)}{t} \to \dfrac1\mu$。这就是**初等更新定理**，它对$\mu = \infty$也成立。
:::

::: proof
*下界。* 设$\mu < \infty$。由于$S_{N_t + 1} > t$，由@eq:renw-wald得$\mu (U(t) + 1) > t$。所以$U(t)/t > 1/\mu - 1/t$，且$\liminf U(t)/t \ge 1/\mu$。当$\mu = \infty$时，这个界没有意义。

*上界。* 跨越$t$的那个间隔可能很长，所以我们把间隔截短。设$c > 0$，并设$X_n^c = \min(X_n, c)$，均值为$\mu_c \in (0, c]$。它们是更新过程$(S_n^c)$的间隔，计数为$N_t^c$，更新函数为$U^c$。间隔越短，更新越多，所以$N_t \le N_t^c$。$t$之后的下一次更新，至多发生在$t$之后$c$处，因为$S^c_{N^c_t} \le t$。由截短后间隔的@eq:renw-wald，得$\mu_c \, (U^c(t) + 1) = \mathbb{E}[S^c_{N^c_t + 1}] \le t + c$。所以对每个$c$，有$U(t) \le U^c(t) \le (t + c)/\mu_c$和$\limsup U(t)/t \le 1/\mu_c$。当$c \to \infty$时，由单调收敛定理得$\mu_c \to \mu$。
:::

在@fig:renw-function中，差值$U(t) - t/\mu$有极限。为了说明这一点，我们需要一个关于$U$的方程。

## 更新方程

来看第一个间隔。如果$X_1 > t$，那么$N_t = 0$。如果$X_1 = x \le t$，那么$N_t$等于$1$加上从$X_1$开始的那个过程到$t - x$为止的计数，而这个过程服从同样的分布。用$X$的分布函数$F$，得到
$$ U(t) = F(t) + \mathbb{E}\big[U(t - X) \, \mathbf{1}_{\{X \le t\}}\big] . $$ {#eq:renw-function-equation}
许多其他的均值也满足这样的方程。对于给定的函数$z : [0, \infty) \to \mathbb{R}$，**更新方程**是
$$ Z(t) = z(t) + \mathbb{E}\big[Z(t - X) \, \mathbf{1}_{\{X \le t\}}\big] \quad (t \ge 0) . $$ {#eq:renw-equation}
未知的是函数$Z$。定义在$[0, \infty)$上的函数，如果在每个区间$[0, t]$上有界，就称为*局部有界*。

::: proposition prop:renw-equation (更新方程) {lean="none: uniqueness for the renewal equation needs the convolution powers of the gap law, which are not in Lean yet"}
设$z$可测且局部有界。那么@eq:renw-equation有唯一一个可测、局部有界的解，它就是
$$ Z(t) = \mathbb{E}\Big[\sum_{n=0}^{N_t} z(t - S_n)\Big] . $$ {#eq:renw-solution}
:::

::: proof
固定$T > 0$，并令$B = \sup_{[0, T]} |z|$。对$t \le T$，@eq:renw-solution中的和共有$N_t + 1$项，每项都不超过$B$。所以$|Z(t)| \le B (1 + U(T))$，因此$Z$是局部有界的。

这是一个解。含有$n = 0$的项是$z(t)$。其余项仅在$X_1 \le t$时出现。给定$X_1 = x \le t$，对$n \ge 1$，$S_n - X_1$构成同分布的更新过程。因此其余项的均值为$Z(t - x)$。对$X_1$的分布积分。

*只有一个。* 设$D$为两个局部有界解之差，它满足$D(t) = \mathbb{E}[D(t - X) \mathbf{1}_{\{X \le t\}}]$。我们依次应用此方法$n$次，每次取一个新的独立间隔，得到$D(t) = \mathbb{E}[D(t - S_n) \mathbf{1}_{\{S_n \le t\}}]$。因此$|D(t)| \le \sup_{[0, t]} |D| \cdot \mathbb{P}(S_n \le t)$，当$n \to \infty$时趋于$0$。所以$D = 0$。
:::

若$X$有密度$f$，则方程变为$Z(t) = z(t) + \int_0^t Z(t - s) f(s) \, ds$。在网格上，$t = mh$处的值只依赖于它之前的值。

::: algorithm alg:renw-equation (在网格上解更新方程)
积分用梯形法则代替。未知数$Z(mh)$出现在$s = 0$这一项中，移到左边。计算量是$n^2$阶的。

```go file=examples/P4/renewal/renewal.go region=equation
// Equation solves Z(t) = z(t) + (integral of Z(t-s) f(s) over 0 < s < t) at the times 0, h, ..., nh, where f is the
// density of the gaps.
func Equation(z, f func(float64) float64, h float64, n int) []float64 {
    Z, d := make([]float64, n+1), make([]float64, n+1)
    for j := range d {
        d[j] = f(float64(j) * h)
    }
    Z[0] = z(0)
    for m := 1; m <= n; m++ {
        sum := Z[0] * d[m] / 2
        for j := 1; j < m; j++ {
            sum += Z[m-j] * d[j]
        }
        Z[m] = (z(float64(m)*h) + h*sum) / (1 - h*d[0]/2)
    }
    return Z
}
```
:::

::: lean alg:renw-equation
:::

对于均值为$1$的指数间隔，解为$U(t) = t$。取步长$h = 0.0025$时，程序在$[0, 10]$上的误差不超过$4 \cdot 10^{-5}$。对于灯，$h = 0.1$、$0.05$和$0.01$对应的误差分别是$0.0124$、$0.0031$和$0.00012$，所以它们像$h^2$那样衰减。

## 计数的波动

$S_n$的中心极限定理通过@eq:renw-inverse可得$N_t$的一个结果。

::: corollary cor:renw-clt-counts (更新计数的中心极限定理) {lean="none: the passage from the central limit theorem for the renewal times to the counts is long and is not in Lean yet"}
设 $0 < \sigma^2 = \operatorname{Var}(X) < \infty$。当 $t \to \infty$时，
$$ \frac{N_t - t/\mu}{\sqrt{\sigma^2 t / \mu^3}} \to N(0, 1) \quad \text{in law.} $$
:::

::: proof
固定 $u \in \mathbb{R}$，令 $n = n(t)$为满足 $n \ge t/\mu + u \sqrt{\sigma^2 t / \mu^3}$的最小整数。对于大的 $t$，它为正数。推论的比值小于 $u$当且仅当 $N_t < n$，即 $S_n > t$，因为 $N_t$是整数。现在 $n = t/\mu + u \sqrt{\sigma^2 t/\mu^3} + O(1)$，所以 $n \sim t/\mu$且
$$ \frac{t - n \mu}{\sigma \sqrt n} = \frac{- u \, \sigma \sqrt{t/\mu} + O(1)}{\sigma \sqrt n} \to -u . $$
根据中心极限定理（@thm:clt），$(S_n - n \mu)/(\sigma \sqrt n)$的分布函数收敛于$N(0, 1)$。它们一致收敛，因为极限$\Phi$是连续的。所以
$$ \mathbb{P}(S_n > t) = \mathbb{P}\Big( \frac{S_n - n \mu}{\sigma \sqrt n} > \frac{t - n \mu}{\sigma \sqrt n} \Big) \to 1 - \Phi(-u) = \Phi(u) . $$
这是对每个$u$的$\mathbb{P}(\text{ratio} < u)$的收敛性。由于$\Phi$是连续的，因此依分布收敛成立。
:::

对于灯，$\sigma^2 = 2$，$\mu = 2$，所以$N_t$的方差接近$t/4$。十年内灯需要$43.6$个新灯泡，标准差为$\sqrt{21.9} \approx 4.7$。储备$52$个灯泡就够用的概率约为$0.97$（@exr:renw-stock）。

::: check chk:renw-elementary
1. 设$Z(t) = \mathbb{P}(N_t \text{ is even})$。求$Z$的形如@eq:renw-equation的方程，间隔为$X_1 + X_2$。对第二次更新取条件。
2. 如果不截断间隔，@thm:renw-elementary中上界证明的哪一步会失效？
3. 间隔在$[0, 1]$上均匀分布。当$t \le 1$时，解@eq:renw-function-equation。提示：求导。
:::
