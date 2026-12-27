---
title: 计算数字与法则
---

依@thm:gkm-lochs，具有$16$位小数的浮点数仅能精确固定约$16$位数字。因此我们使用整数进行计算，并以区间代替一个点。

假设$x$是无理数且$\frac uv < x < \frac wz$。则$\frac zw < \frac1x < \frac vu$。因此$a_1(x)$至少为$\lfloor \frac zw \rfloor$，至多为$\lceil \frac vu \rceil - 1$。如果上下界相同，即为$k$，则该数字确定，且$Gx$介于$\frac zw - k$与$\frac vu - k$之间。

::: algorithm alg:gkm-digits (已确定的数字)
输入：整数$0 \le a < d$。输出：无理数$x$与$\frac ad < x < \frac{a+1}{d}$共有的全部数字。

1. 令$(u, v) = (a, d)$，$(w, z) = (a + 1, d)$。
2. 若$u = 0$，停止。设$k = \lfloor z / w \rfloor$和$l = \lfloor (v - 1) / u \rfloor$。若$k \ne l$，停止。
3. 输出$k$。同时把$(u, v)$替换为$(z - k w, w)$，把$(w, z)$替换为$(v - k u, u)$。转到第 2 步。
:::

```go file=examples/N16/gauss/gauss.go region=digits
// Digits returns the digits that all irrational x with a/d < x < (a+1)/d have
// in common, for 0 <= a < d.
func Digits(a, d *big.Int) []int64 {
    one := big.NewInt(1)
    u, v := new(big.Int).Set(a), new(big.Int).Set(d) // lower end u/v
    w, z := new(big.Int).Add(a, one), new(big.Int).Set(d)
    var out []int64
    for u.Sign() > 0 {
        k := new(big.Int).Div(z, w)
        l := new(big.Int).Sub(v, one)
        if l.Div(l, u); k.Cmp(l) != 0 {
            break
        }
        out = append(out, k.Int64())
        z.Sub(z, new(big.Int).Mul(k, w)) // 1/(w/z) - k = z/w
        v.Sub(v, new(big.Int).Mul(k, u)) // 1/(u/v) - k = v/u
        u, v, w, z = z, w, v, u
    }
    return out
}
```

对于$\pi$，我们取$d = 10^n$以及小数点后的前$n$位数字。

| 小数位数 $n$ | $5$ | $10$ | $20$ | $50$ | $100$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- |
| 确定的数字 | 1 | 6 | 18 | 42 | 96 | 968 |

有$5$位小数时，我们知道$0.14159 < x < 0.14160$，第二位可能是$15$，也可能是$16$。

## 迭代的极限律

设$\Phi_n(t) = m \{ x : G^n x < t \}$。因此$\Phi_0(t) = t$，而$[0, t)$的原像给出
$$ \Phi_{n+1}(t) = \sum_{k \ge 1} \Big( \Phi_n \Big( \frac1k \Big) - \Phi_n \Big( \frac{1}{k + t} \Big) \Big) . $$ {#eq:gkm-law-step}
我们把$\Phi_n$的值存在网格上，并用三次多项式插值。$K$项直接相加。用积分代替对$k > K$的求和。它是$\Phi_n(\frac1s)$在$K + \frac12 < s < K + \frac12 + t$上的积分，约为$t \, \Phi_n \big( \frac{1}{K + 1/2 + t/2} \big)$。

```go file=examples/N16/gauss/gauss.go region=law
// Terms is the number of preimages that Next adds one by one.
const Terms = 200

// Next returns the values of the distribution function of Gx on an even grid
// of [0, 1], where f has the values for x on the same grid.
func Next(f []float64) []float64 {
    g := make([]float64, len(f))
    for i := range g {
        x := float64(i) / float64(len(f)-1)
        g[i] = x * at(f, 1/(Terms+0.5+x/2)) // the preimages k > Terms
        for k := 1.0; k <= Terms; k++ {
            g[i] += at(f, 1/k) - at(f, 1/(k+x))
        }
    }
    return g
}
```

用$201$个网格点，得到@sec:gkm-kuzmin的表格，以及$n = 6, 7, 8$时相应的误差$7.5 \cdot 10^{-5}$、$2.3 \cdot 10^{-5}$和$6.9 \cdot 10^{-6}$。用$401$个点的网格得到相同的数字。$n = 8$的已证上界为$\theta^8 \log 2 = 0.076$。

::: check chk:gkm-computing
1. 将@alg:gkm-digits应用于$a = 25$和$d = 100$。
2. 为何该算法使用$\lfloor (v - 1)/u \rfloor$而非$\lfloor v/u \rfloor$？
3. 由$[0, t)$的原像推出@eq:gkm-law-step。
:::
