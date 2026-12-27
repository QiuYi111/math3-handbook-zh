---
title: 计算
---

对于抛硬币所得之和，我们可以算出精确的尾部并作比较。程序库`examples/P8/tails`里有精确的尾部、本章的界以及有限分布的范数。

## 对数尺度下的尾部

出现600次正面的概率是$\binom{1000}{600}\,2^{-1000}$。二项式系数约为$10^{290}$，接近最大的浮点数，到2000次抛掷时还会溢出。所以程序取每一项的对数来计算。相加时，先把最大的一项提出来：
$$ \log\sum_j e^{l_j} = L + \log\sum_j e^{l_j - L} , \qquad L = \max_j l_j . $$ {#eq:sgv-logsumexp}
则这个和的每一项都不超过1，且有一项等于1。

::: algorithm alg:sgv-binomial-tail (二项分布尾部的对数)
```go file=examples/P8/tails/tails.go region=logtail
// logSumExp returns log(sum of exp(l_j)) without overflow or underflow.
func logSumExp(l []float64) float64 {
    top := math.Inf(-1)
    for _, v := range l {
        top = math.Max(top, v)
    }
    if math.IsInf(top, -1) {
        return top
    }
    s := 0.0
    for _, v := range l {
        s += math.Exp(v - top)
    }
    return top + math.Log(s)
}

// logBinomial returns log P(S = k) for S with the law Bin(n, p), 0 < p < 1.
func logBinomial(n, k int, p float64) float64 {
    a, _ := math.Lgamma(float64(n + 1))
    b, _ := math.Lgamma(float64(k + 1))
    c, _ := math.Lgamma(float64(n - k + 1))
    return a - b - c + float64(k)*math.Log(p) + float64(n-k)*math.Log1p(-p)
}

// LogBinomialTail returns log P(S >= k) for S with the law Bin(n, p).
func LogBinomialTail(n, k int, p float64) float64 {
    if k <= 0 {
        return 0
    }
    var l []float64
    for j := k; j <= n; j++ {
        l = append(l, logBinomial(n, j, p))
    }
    return logSumExp(l)
}
```
:::

测试把600次正面的结果与精确整数之和作比较。泊松尾部用的是同一个函数；自由度数为偶数时，卡方分布的尾部是有限项的泊松和。

| 分布与事件 | 精确值 | Bennett | Bernstein | Hoeffding |
| --- | --- | --- | --- | --- |
| 1,000次公平抛硬币，至少600次正面 | $1.4 \cdot 10^{-10}$ | $6.9 \cdot 10^{-9}$ | $7.2 \cdot 10^{-9}$ | $2.1 \cdot 10^{-9}$ |
| 600个骰子，至少出现140个6点 | $1.7 \cdot 10^{-5}$ | $2.0 \cdot 10^{-4}$ | $2.1 \cdot 10^{-4}$ | $4.8 \cdot 10^{-3}$ |
| 均值为100的泊松分布，至少为150 | $1.9 \cdot 10^{-6}$ | $2.0 \cdot 10^{-5}$ | $2.2 \cdot 10^{-5}$ | none |

霍夫丁不等式对硬币是最佳的，对骰子是最差的。

## 用二分法求范数

对于有限点上的分布，$F(s) = \mathbb{E}\exp(X^2/s^2)$是有限和，且随$s$递减。若$m$是$|X|$的最大值，则$F(2m) \le e^{1/4} < 2$，程序从区间$(0, 2m]$开始。

::: algorithm alg:sgv-psi2 (用二分法求有限分布的范数)
```go file=examples/P8/tails/tails.go region=psi2
// Psi2 returns the psi_2 norm of the law with the probability p[i] at x[i].
// It keeps lo below the norm and hi at or above it, and halves the interval.
func Psi2(x, p []float64) float64 {
    return orlicz(x, p, func(u float64) float64 { return u * u })
}

// Psi1 returns the psi_1 norm of the same law.
func Psi1(x, p []float64) float64 {
    return orlicz(x, p, func(u float64) float64 { return u })
}

// orlicz returns the least s with E exp(e(|X|/s)) <= 2.
func orlicz(x, p []float64, e func(float64) float64) float64 {
    m := 0.0
    for i := range x {
        if p[i] > 0 {
            m = math.Max(m, math.Abs(x[i]))
        }
    }
    if m == 0 {
        return 0
    }
    lo, hi := 0.0, 2*m // exp(e(1/2)) <= exp(1/2) < 2, so hi is large enough
    for range 60 {
        s := (lo + hi) / 2
        mean := 0.0
        for i := range x {
            if p[i] > 0 {
                mean += p[i] * math.Exp(e(math.Abs(x[i])/s))
            }
        }
        if mean <= 2 {
            hi = s
        } else {
            lo = s
        }
    }
    return hi
}
```
:::

当$s$很小时，指数会溢出到无穷大。这并无害处：无穷大大于 2。对于三点的分布，结果与@eq:sgv-three-points一致。有密度的分布可以替换为大量点上的分布：用 2000 个点可得到在$[-1, 1]$ 上均匀分布的范数$0.7727$。

::: check chk:sgv-computing
1. 为什么程序不用浮点数计算$1 - \mathbb{P}(H \le 599)$？
2. 求取值为$-1, 0, 1$、每个值的概率为$\frac{1}{3}$的变量的范数$\lVert \cdot \rVert_{\psi_2}$。
:::
