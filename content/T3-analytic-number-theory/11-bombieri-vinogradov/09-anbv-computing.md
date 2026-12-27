---
title: 计算误差
---

本章的表格需要所有模数 $q \le Q$ 下所有同余类的误差。只需遍历一次素数即可。

## 一次算出所有同余类

::: algorithm alg:anbv-error-table (所有模数的误差)
**输入：** 上限 $x$ 和 $Q$。

1. 对每个 $q \le Q$，设置 $q$ 个计数器，每个对应模 $q$ 的一个同余类，全部置 0。
2. 对每个素数 $p \le x$ 和每个 $q \le Q$，把 $q$ 的余数 $p \bmod q$ 对应的计数器加 1。
3. 对每个 $q \le Q$ 计算份额 $s = \frac{\operatorname{li}(x)}{\varphi(q)}$。对每个与 $q$ 互素的同余类 $a$，令 $e_a$ 为其计数减去 $s$。求出 $\max_a |e_a|$、$\sum_a e_a$ 和 $\sum_a e_a^2$。

**输出：** 每个 $q \le Q$ 对应的三个数。
:::

计算量是 $Q \, \pi(x)$ 次除法，内存中要存 $\frac{Q(Q + 1)}{2}$ 个计数器。当 $Q = 3200$ 时，这约为 500 万。程序在第2步中对调了两个循环。它先存储素数，再逐个处理 $q$，因此只需一个模数的计数器。把素数幂的权重 $\Lambda(n)$ 代替素数上的权重 1，同一个函数就给出 $\psi$ 的误差。

```go file=examples/T3/average/errors.go region=table
// Errors returns the rows of the moduli q = 0, ..., Q. The row 0 is empty.
func Errors(s Sequence, Q int) []Row {
    rows := make([]Row, Q+1)
    for q := 1; q <= Q; q++ {
        sum := make([]float64, q)
        for i, n := range s.N {
            sum[n%uint32(q)] += s.Weight[i]
        }
        share := s.Main / float64(characters.Phi(q))
        for a := 1; a <= q; a++ {
            if characters.GCD(a, q) > 1 {
                continue
            }
            e := sum[a%q] - share
            if math.Abs(e) > rows[q].Largest {
                rows[q].Largest, rows[q].Class = math.Abs(e), a
            }
            rows[q].Total += e
            rows[q].Squares += e * e
        }
    }
    return rows
}
```

量 $\sum_a e_a$ 是对程序的一个检验。由 @sec:anbv-opening 中的检验，当 $q \le x$ 时它等于 $\pi(x) - \operatorname{li}(x) - \omega(q)$。

## 实测水平

@fig:anbv-sum 画出最大误差之和随 $Q$ 的变化。它在何处达到 $\pi(x)$ 的给定份额？设 $Q_s$ 为使该和不超过 $s \, \pi(x)$ 的最大 $Q$。数 $\frac{\log Q_s}{\log x}$ 是对此 $x$ 和 $s$ 的实测水平。

::: figure fig:anbv-sum {fig=t3-anbv-sum width=0.85}
$q \le Q$ 的最大误差之和除以 $\pi(x)$。实线：$x = 10^6$。虚线：$x = 10^5$。点线：$x = 10^4$。水平线为份额 $0.1$。
:::

| $x$ | $Q_s$ 对于 $s = 0.05$ | $\frac{\log Q_s}{\log x}$ | $Q_s$ 对于 $s = 0.1$ | $\frac{\log Q_s}{\log x}$ | $Q_s$ 对于 $s = 0.2$ | $\frac{\log Q_s}{\log x}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $10^4$ | 4 | 0.151 | 10 | 0.250 | 28 | 0.362 |
| $10^5$ | 22 | 0.268 | 54 | 0.346 | 125 | 0.419 |
| $10^6$ | 79 | 0.316 | 198 | 0.383 | 482 | 0.447 |
| $10^7$ | 362 | 0.366 | 883 | 0.421 | 2218 | 0.478 |
| $10^8$ | 1634 | 0.402 | 4190 | 0.453 | 11224 | 0.506 |

实测水平随 $x$ 增长。如果该和在忽略对数因子时大小如 $\sqrt{xQ}$，与随机误差一样，那么 $Q_s$ 约为 $x$ 除以 $\log x$ 的某个幂，实测水平趋于 1。对 $x = 10^8$ 和 $s = 0.2$，它已经超过 $\frac12$。任何表格都不能证明水平，因为水平是关于 $x \to \infty$ 的命题。

最后两行是长时间运行。在文件夹 `examples` 中，命令 `go test -v ./T3/average -run TestLevel -args -level 10000000` 约需一分钟处理器时间。最后一行需要 `go test -v -timeout 3h ./T3/average -run TestLevel -args -level 100000000 -upto 11500`，约需 11 分钟处理器时间。

## 约数个数之和

::: algorithm alg:anbv-titchmarsh-sum ($p - 1$ 的约数个数之和)
**输入：** 上限 $x$。

1. 用筛法除去不超过 $\sqrt x$ 的素数，分块计算所有 $n \le x$ 的 $\tau(n)$。
2. 保持 $\tau(n - 1)$ 而让 $n$ 增大。如果 $\tau(n) = 2$，则 $n$ 是质数，并将 $\tau(n - 1)$ 加入总和。

**输出：** $\sum_{p \le x} \tau(p - 1)$.
:::

```go file=examples/T3/average/shifted.go region=titchmarsh
// ShiftedDivisors returns the sum of τ(p-1) over the primes p <= x.
func ShiftedDivisors(x int) int {
    sum, before := 0, 0 // before is τ(n-1)
    arith.Blocks(x, 1<<16, func(b *arith.Block) {
        for _, tau := range b.Tau {
            if tau == 2 {
                sum += before
            }
            before = tau
        }
    })
    return sum
}
```

这项工作是$O(x \log\log x)$。变量`before`在每个块之间保持它的值。对于$x = 20$，结果是31，如@sec:anbv-titchmarsh所示。

::: check chk:anbv-computing
1. @alg:anbv-error-table对$x = 10^6$和$Q = 1000$做了多少次除法？
2. $p$模$q$的类与$q$互素，除了素数$p \mid q$。程序对这些素数做了什么？
:::
