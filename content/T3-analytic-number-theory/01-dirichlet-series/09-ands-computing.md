---
title: 计算平均数
---

本章的表格需要所有$n$直到$10^6$的$\mu$、$\Lambda$和$\tau$。埃拉托斯特尼筛法取一个质数$p$，逐一访问它的倍数。为整个范围建表需要大小为$x$的内存，所以我们把范围分成块，每次处理一块。

## 区块中的筛子

取从100到106的块。不超过$\sqrt{106}$的质数是2、3、5和7。把每个数反复除以这些质数，并记录指数。剩下的数是1或一个质数，因为两个大于$\sqrt{106}$的质数的乘积大于106。

| $n$ | 100 | 101 | 102 | 103 | 104 | 105 | 106 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 剩余项 | 1 | 101 | 17 | 103 | 13 | 1 | 53 |
| $\tau(n)$ | 9 | 2 | 8 | 2 | 8 | 8 | 4 |
| $\mu(n)$ | 0 | $-1$ | $-1$ | $-1$ | 0 | $-1$ | 1 |

::: algorithm alg:ands-segmented-sieve (区块内数论函数的筛法)
**输入：**一个区块$[u, v]$，以及直到$\sqrt v$的所有素数。

1. 设定$\operatorname{rest}(n) = n$、$\mu(n) = 1$、$\tau(n) = 1$为$u \le n \le v$
2. 对每个质数$p \le \sqrt v$，以及块中$p$的每个倍数$n$
   | 把$\operatorname{rest}(n)$反复除以$p$，除以$e$次
   | 把$\tau(n)$乘以$e + 1$；若$e = 1$，把$\mu(n)$乘以$-1$，若$e \ge 2$，则乘以0
3. 对每个满足$q = \operatorname{rest}(n) > 1$的$n$，以同样方式用因子$q^1$

**输出：**$\mu$和$\tau$在该区块上的值。程序也统计$n$的素数。如果有一个素数$p$，那么$\Lambda(n) = \log p$，否则$\Lambda(n) = 0$。
:::

```go file=examples/T3/arith/sieve.go region=block
// SieveBlock returns the block of lo..hi, for 1 <= lo <= hi. The list primes
// must contain every prime up to the square root of hi, in increasing order.
func SieveBlock(lo, hi int, primes []int) *Block {
    b := newBlock(lo, hi)
    rest := make([]int, hi-lo+1) // the part of n that is not factored yet
    for i := range rest {
        rest[i] = lo + i
    }
    for _, p := range primes {
        if p*p > hi {
            break
        }
        for n := (lo + p - 1) / p * p; n <= hi; n += p {
            i, e := n-lo, 0
            for rest[i]%p == 0 {
                rest[i], e = rest[i]/p, e+1
            }
            b.multiply(i, p, e)
        }
    }
    for i, q := range rest {
        if q > 1 { // one prime factor above the square root of hi
            b.multiply(i, q, 1)
        }
    }
    return b
}
```

对于长度为$L$的块，第2步最多访问$\sum_{p \le \sqrt v} (\frac Lp + 1)$次。由@thm:ands-mertens，这个次数等于$L \log \log v + O(L + \sqrt v)$。取$L$约为$\sqrt x$时，所有块的工作量为$O(x \log \log x)$，内存为$O(\sqrt x)$。

用这个程序，我们得到$M(10^6) = 212$，其中$M(x) = \sum_{n \le x} \mu(n)$。如果$\mu(n)$的符号是随机的，像掷硬币一样，我们会期望其和的大小为$\sqrt{607\,926} = 780$。$M(x)$总体上能有多小，是黎曼假设（第12章）的一种形式。

## 梅滕斯常数

公式@eq:ands-mertens-constant是精确的，但它的级数收敛很慢。只取到$10^6$的质数，误差约为$3.4 \cdot 10^{-8}$。利用$\zeta$在整数处的值，我们可以得到好得多的结果。

::: proposition prop:ands-mertens-series (一个用于 B 的快速级数)
$$ B = \gamma + \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta(k) . $$ {#eq:ands-mertens-series}
更一般地设 $y \ge 1$ 和 $\zeta_y(k) = \zeta(k) \prod_{p \le y} (1 - p^{-k})$。则
$$ B = \gamma + \sum_{p \le y} \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) + \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta_y(k) . $$ {#eq:ands-mertens-series-y}
:::

::: proof
第一个公式是第二个公式中$y = 1$的情形。当$k \ge 2$时，令$S(k) = \sum_{p > y} p^{-k}$。$\zeta_y(k)$的欧拉乘积只含质数$p > y$，所以$\log \zeta_y(k) = \sum_{m \ge 1} \frac{S(mk)}{m}$，如同@eq:ands-log-zeta中那样。于是
$$ \sum_{k = 2}^\infty \frac{\mu(k)}{k} \log \zeta_y(k) = \sum_{k = 2}^\infty \sum_{m = 1}^\infty \frac{\mu(k)}{mk}\, S(mk) = \sum_{n = 2}^\infty \frac{S(n)}{n} \sum_{k \mid n,\ k \ge 2} \mu(k) = -\sum_{n = 2}^\infty \frac{S(n)}{n} . $$
最后一步成立是因为$\mu(k)$对$n \ge 2$的所有因数求和为0，而因数$k = 1$贡献值为1。我们可以交换求和顺序，因为双重求和绝对收敛：$S(n) \le \zeta(n) - 1 \le 3 \cdot 2^{-n}$，且$n$至多有$n$个因数。另一方面
$$ \sum_{p > y} \Big( \log \Big( 1 - \frac1p \Big) + \frac1p \Big) = -\sum_{p > y} \sum_{n \ge 2} \frac{1}{n p^n} = -\sum_{n = 2}^\infty \frac{S(n)}{n} , $$
这个双重求和中的每一项符号相同。因此，这两个求和相等，且@eq:ands-mertens-constant得出该结论。
:::

这里 $\zeta(n) - 1 \le 2^{-n} + \int_2^\infty t^{-n}\, dt = 2^{-n} \big( 1 + \frac{2}{n - 1} \big)$。取前 $y = 1$ 项至 $k = 7$ 项得 $0.5772 - 0.2489 - 0.0613 - 0.0073 + 0.0029 - 0.0012 = 0.2614$。误差约为 $5 \cdot 10^{-5}$。各项衰减如 $2^{-k}$。去掉质数 2、3、5 和 7 后，其衰减如 $11^{-k}$。

::: algorithm alg:ands-mertens-constant (梅滕斯常数)
**输入：**素数的界$y$，和的最后下标$K$与长度$n$。

1. 给$\gamma$赋值：设$b = \sum_{m \le n} \frac1m - \log(n + \frac12)$
2. 对于每个质数$p \le y$，将$\log(1 - \frac1p) + \frac1p$加到$b$上
3. 对满足$\mu(k) \ne 0$的$k = 2, \dots, K$
   | 计算 $z = \big( \sum_{m \le n} m^{-k} + \int_{n + 1/2}^\infty t^{-k}\, dt \big) \prod_{p \le y} (1 - p^{-k})$
   | 将$\frac{\mu(k)}{k} \log z$加到$b$上

**输出：** $b$，一个$B$的值。
:::

在第1步中，函数$\frac1t$是凸函数，所以$\frac1m < \int_{m - 1/2}^{m + 1/2} \frac{dt}{t}$，且积分值高于$\gamma$。两者之差至多为$\frac{1}{24 n^2}$。取$n = 10^5$、$y = 10$和$K = 10$时，程序的误差为$4.5 \cdot 10^{-12}$，而且几乎全部误差都来自第1步。所以$B = 0.2614972128\ldots$

::: check chk:ands-computing
1. 用手进行块筛法处理$n = 120, 121, 122$。你需要哪些质数？
2. 为何程序要除以$\operatorname{rest}(n)$，而不是仅仅指出$p$整除$n$？
3. 若$\gamma$是精确的，要使误差小于$10^{-12}$，在@eq:ands-mertens-series-y中取$y = 1000$时需要多少个$k$项？
:::
