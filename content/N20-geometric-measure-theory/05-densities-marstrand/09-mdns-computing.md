---
title: 计算密度、载荷和能量
---

## 有理点处的商

设$D$为$q \ge 2$个$b$进制数字组成的集合，$\nu$为$[0, 1]$中各位数字都属于$D$的数的自然测度。球的质量为$F(x + r) - F(x - r)$，其中$F(t) = \nu([0, t])$，这是因为$\nu$没有点质量。若$t \in [0, 1)$的首位数字为$a$，其余部分为$t' = bt - a$，则
$$ F(t) = \frac{\# \{ d \in D : d < a \}}{q} + \begin{cases} \frac1q F(t') & \text{if } a \in D , \\ 0 & \text{if } a \notin D . \end{cases} $$ {#eq:mdns-digit-rule}
对于分母为$N$的有理数$t$，余数的分母相同。因此余数至多有$N$个，其中必有一个重复。

::: algorithm alg:mdns-density (球的精确质量)
输入：$b$、$D$以及有理数$x$和$r > 0$。输出：精确质量$\nu(\overline{B}(x, r))$，以及除以$(2r)^s$后的商，其中$s = \log q/\log b$。
1. 分别对$t = x + r$和$t = x - r$执行第 2 至第 4 步。当$t \le 0$时取$F(t) = 0$，当$t \ge 1$时取$F(t) = 1$。
2. 反复应用@eq:mdns-digit-rule。保留前若干项的和$\Sigma$以及$k$位之后的权重$w = q^{-k}$，并把两者都存入对应的余数。
3. 若某位数字不在$D$中，则返回$\Sigma$。
4. 若余数$t'$再次出现，旧值为$\Sigma_1, w_1$，新值为$\Sigma_2, w_2$，则$\Sigma_1 + w_1 F(t') = \Sigma_2 + w_2 F(t')$成立。由此方程解出$F(t')$，并返回$\Sigma_1 + w_1 F(t')$。
5. 把两个数值相减，再除以$(2r)^s$。
:::

例如，$\frac14$的余数依次为$\frac14, \frac34, \frac14$。方程为$F(\frac14) = \frac14 + \frac14 F(\frac14)$，所以$F(\frac14) = \frac13$。

```go file=examples/N20/densities/densities.go region=distribution
// Distribution returns the mass of [0, t] for the natural measure of the set
// of all numbers in [0, 1] with digits from the given list in the given base.
// The list has at least two digits. The remainders of a rational t repeat, and
// then the mass x beyond the repeated remainder solves a linear equation.
func Distribution(base int64, digits []int64, t *big.Rat) *big.Rat {
    one := big.NewRat(1, 1)
    if t.Sign() <= 0 {
        return new(big.Rat)
    }
    if t.Cmp(one) >= 0 {
        return one
    }
    sum, w := new(big.Rat), one
    seen := map[string][2]*big.Rat{}
    for {
        if p, ok := seen[t.RatString()]; ok {
            x := new(big.Rat).Sub(sum, p[0])
            x.Quo(x, new(big.Rat).Sub(p[1], w))
            return x.Add(p[0], x.Mul(x, p[1]))
        }
        seen[t.RatString()] = [2]*big.Rat{sum, w}
        u := new(big.Rat).Mul(t, big.NewRat(base, 1))
        a := new(big.Int).Quo(u.Num(), u.Denom()).Int64()
        t = u.Sub(u, big.NewRat(a, 1))
        below, hit := int64(0), false
        for _, d := range digits {
            if d < a {
                below++
            }
            hit = hit || d == a
        }
        w = new(big.Rat).Mul(w, big.NewRat(1, int64(len(digits))))
        sum = new(big.Rat).Add(sum, new(big.Rat).Mul(w, big.NewRat(below, 1)))
        if !hit {
            return sum
        }
    }
}
```

这些测试在一个周期内的细网格上找出@sec:mdns-opening和@sec:mdns-density的极值。对于四角集合，函数`Corner`统计以$0$为中心的球内方格的数量，以及圆所穿过的方格的数量。这给出了质量的下界和上界。

## 载荷

同一文件中的函数`Loads`是单位正方形内$s = 1$时的@lem:mdns-greedy的构造，以最短边为单位，用整数表示。对于@fig:mdns-frostman的$21$个正方形，总载荷为$7$个单位，每个单位是$\frac18$，两种顺序分别计算。

## 有限阶段的能量

康托集的第$k$步有$2^k$个左端点。给每个左端点质量$2^{-k}$，设$E_k(t)$为去掉$x = y$这样的点对后阶数为$t$的能量。若保留这些点对，能量为$\infty$。由此得到

| $k$ | $E_k(0.5)$ | $E_k(s)$, $s = 0.6309$ | $E_k(0.7)$ |
| --- | --- | --- | --- |
| $4$ | $2.040$ | $2.650$ | $3.073$ |
| $6$ | $2.702$ | $3.988$ | $5.016$ |
| $8$ | $3.199$ | $5.327$ | $7.277$ |
| $10$ | $3.572$ | $6.665$ | $9.908$ |

同一半中的点对是第$k - 1$步的两份复制，比例为$\frac13$。所以
$$ E_k(t) = \frac{3^t}{2} E_{k-1}(t) + J_k(t) , \qquad \tfrac12 \le J_k(t) \le \tfrac12 \cdot 3^t , $$
其中$J_k$来自不同半中的点对，这些点对的距离在$\frac13$和$1$之间。当$t < s$时，因子$\frac{3^t}{2}$小于$1$，能量保持有界。当$t = s$时，能量线性增长；当$t > s$时，能量像$(3^t/2)^k$一样增长。

::: check chk:mdns-computing
1. $t = \frac{5}{36}$在$3$进制中至多能有几种不同的余数？
2. 当@alg:mdns-density时，计算康托测度的$F(\frac{1}{10})$。
3. 在$E_k(t)$中为什么要去掉$x = y$这样的点对？为什么对$\nu$本身不需要这样做？
:::
