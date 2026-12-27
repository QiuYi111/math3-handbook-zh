---
title: 计算指数和
---

由一百万项组成的和，其中只有多少位数字是正确的？$e(n^2\alpha)$

## 两个错误

一个`float64`有 53 个二进制位。当$n = 10^6$时，数$n^2\alpha$约为$10^{12}$，因此整数部分占用 40 位，只剩下 13 位用于相位。所以我们先模 1 约化，再进行舍入。我们把$\alpha$模 1 存储为整数$A$，其中$\frac{A}{2^{64}} \le \alpha < \frac{A + 1}{2^{64}}$。无符号 64 位整数的乘积模$2^{64}$计算，这就是模 1 约化。因此$n^2 A$的唯一误差是$A$的误差乘以$n^2$。它至多为$n^2 \cdot 2^{-64}$，当$n \le 10^6$时小于$6 \cdot 10^{-8}$。对于素数$p \le 10^6$，$p\alpha$的误差小于$6 \cdot 10^{-14}$。

第二个错误来自加法运算。每次加法都可能在部分和的最后一位丢失半个单位。程序会保留这个丢失的部分，并在最后加上去。

```go file=examples/T3/exponential/sums.go region=sum
func twoSum(a, b, lost float64) (sum, newLost float64) {
    sum = a + b
    if math.Abs(a) >= math.Abs(b) {
        return sum, lost + ((a - sum) + b)
    }
    return sum, lost + ((b - sum) + a)
}
```

::: algorithm alg:anex-prime-sum (对素数的求和)
**输入：** 一个整数$N \ge 2$和$A = \lfloor 2^{64} \{\alpha\} \rfloor$。

1. 在不超过$N$的所有整数上分块运行筛法。
2. 对每个素数$p$，计算$B = pA$模$2^{64}$，并取$y = B \, 2^{-64}$，或者当$y \ge \frac12$时取$y - 1$。
3. 将$\log p \cdot (\cos 2\pi y + i \sin 2\pi y)$加到和中，并保留丢失的部分。

**输出：** $\log p \; e(p\alpha)$对$p \le N$的和。
:::

```go file=examples/T3/exponential/sums.go region=prime-sum
// PrimeSum returns the sum of log p * e(p a) over the primes p <= N.
func PrimeSum(N int, a Angle) complex128 {
    var s Sum
    arith.Blocks(N, 1<<16, func(b *arith.Block) {
        for i := range b.Mu {
            if n := b.Lo + i; b.Omega[i] == 1 && b.Mu[i] == -1 { // n is a prime
                s.Add(complex(b.Lambda[i], 0) * (Angle(n) * a).E())
            }
        }
    })
    return s.Value()
}
```

函数`arith.Blocks`出自第一章。

## 良好的分数

定理需要一个接近$\alpha$的分数$\frac aq$，其中$q$处于合适范围。对$2^{64}$和$A$用欧几里得算法，可得到$\frac{A}{2^{64}}$的渐近分数。当$q < 2^{21}$时，它们满足$|\alpha - \frac aq| \le \frac{1}{q^2}$。$\sqrt2$的分母为$1, 2, 5, 12, 29, 70, 169, 408, 985, \dots$。如果列表中有很大的间隔，那么就存在没有良好$q$的$N$。

## 范奥恩恒等式中的长度

这里给出四个@alg:anex-vaughan-split分别在$\alpha = \frac{\sqrt5 - 1}{2}$和$N = 10^6$时的大小。它们的和为 2855.5。

| $U = V$ | 第一 | 第二 | 第三 | 第四 |
| --- | --- | --- | --- | --- |
| 30 | 3.6 | 89.3 | 552.8 | 3302.3 |
| 100 | 13.2 | 554.2 | 1991.5 | 1120.9 |
| 251 | 36.8 | 771.9 | 1447.7 | 1616.5 |
| 1000 | 63.3 | 3778.9 | 4120.4 | 0.0 |

这里$251 = \lfloor N^{2/5} \rfloor$是@thm:anex-vinogradov证明中的选择。对于$U = V = 1000$，II 型和为空，因为$mk > UV = N$。于是两个 I 型和都更长，且每个都大于总和。

::: check chk:anex-computing
1. 当$n = 10^8$时，$n^2 A$的误差有多大？这种方法是否仍然足够好？
2. 为什么可以在不知道素数上的和的情况下测试程序@alg:anex-vaughan-split？
:::
