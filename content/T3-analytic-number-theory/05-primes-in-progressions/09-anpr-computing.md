---
title: 按类计算质数
---

## 计数

第一章的筛法逐块进行，因此内存需求很小。我们只需为每个类设置一个计数器。

::: algorithm alg:anpr-class-count (按类划分的质数)
**输入：**整数$x \ge 1$和$q \ge 1$，以及分组长度$H$。

1. 找出不超过$\sqrt x$的所有质数，并为$0 \le a < q$设定$C(a) = 0$。
2. 每个长度为$H$的块$[u, v]$，从1到$x$
   | 计算 $\tau(n)$ 对 $u \le n \le v$ 用 @alg:ands-segmented-sieve
   | 对块中的每个 $n$，与 $\tau(n) = 2$ 一起，将 $C(n \bmod q)$ 加 1

**输出：** $C(a) = \pi(x; q, a)$ 用于 $0 \le a < q$。
:::

```go file=examples/T3/progressions/count.go region=count
// EachPrime calls f for the primes up to x in increasing order.
func EachPrime(x int, f func(p int)) {
    arith.Blocks(x, 1<<16, func(b *arith.Block) {
        for i, tau := range b.Tau {
            if tau == 2 { // a prime has two divisors
                f(b.Lo + i)
            }
        }
    })
}

// ClassCount returns the counts π(x; q, a) for a = 0, ..., q-1.
func ClassCount(x, q int) []int {
    count := make([]int, q)
    EachPrime(x, func(p int) { count[p%q]++ })
    return count
}
```

步骤数为$O(x \log\log x)$，对筛法而言，与$q$无关，内存为$O(\sqrt x + H + q)$。一个良好的检验方法是所有$C(a)$的总和减去$\gcd(a, q) = 1$。它必须等于$\pi(x)$减去能整除$q$的素数个数$p \le x$。值$\pi(x)$来自@alg:anpt-prime-count。

## 领导者

@sec:anpr-races 的比赛考察每次素数后的计数。一个简单的程序会存储所有计数。只需保留最新的领先者即可。文件 `race.go` 中的函数 `RunRace` 实现了这一点。

::: algorithm alg:anpr-race (领导人的所有变动)
**输入：**整数$x$，模数$q$，以及一个模$q$的剩余类列表。

1. 为列表中的每一类设定$C(a) = 0$，且不设最后一位班长
2. 对于每个按升序排列的素数$p \le x$，如果其类$a$在列表中
   | 加 1 到 $C(a)$，并找出最大的计数
   | 若至少有两个班级拥有最高频数，则注明并列，进入下一个质数
   | 若一个类$b$具有它，则将$b$在素数上的个数加1
   | 如果$b$不是最后的领导者，写下$(p, b)$，并让$b$成为最后的领导者

**输出：**数对$(p, b)$的列表、每个首项对应的素数个数，以及同为最大值的并列个数。
:::

对于$q = 4$和$x = 10^6$，列表有49个条目。它以$(3, 3)$、$(26\,861, 1)$、$(26\,879, 3)$、$(616\,841, 1)$和$(617\,039, 3)$开始。

## 常数

对不超过$x = 10^5$的素数求和，得到$B(q, a)$，其误差约为$3 \cdot 10^{-4}$。至于梅滕斯常数在@prop:ands-mertens-series中的值，L函数在整数处的取值要好得多。

设$\chi \ne \chi_0$，且设$s > 1$。字符$\chi^k$在$p$处的值为$\chi(p)^k$。由@eq:anpr-log-l
$$ \sum_{k = 1}^\infty \frac{\mu(k)}{k} \log L(ks, \chi^k) = \sum_p \sum_{n = 1}^\infty \frac{\chi(p)^n}{n\, p^{ns}} \sum_{k \mid n} \mu(k) = \sum_p \frac{\chi(p)}{p^s} . $$ {#eq:anpr-moebius-log}
顺序无关，因为双重级数绝对收敛，如同@prop:ands-mertens-series的证明所示。现在考虑$s \to 1$。对于$k \ge 2$，有$|\log L(ks, \chi^k)| \le \sum_{n \ge 2} n^{-k} \le 3 \cdot 2^{-k}$，因此包含$k \ge 2$的项群一致收敛。包含$k = 1$的项由@prop:anpr-reduction的证明可知有极限，记为$\log L(1, \chi)$。级数$\sum \frac{\chi(p)}{p}$收敛（@exr:anpr-chi-sum），因此由@thm:ands-convergence可知右边趋于其值。这给出了
$$ \sum_p \frac{\chi(p)}{p} = \sum_{k = 1}^\infty \frac{\mu(k)}{k} \log L(k, \chi^k) . $$ {#eq:anpr-prime-sum}

为使各项变小，取出素数$p \le y$。它们的项$\frac{\chi(p)}{p}$逐项相加，并且$L(k, \chi^k)$除以其欧拉因子。其余部分的对数约为$y^{1 - k}$。程序使用$y = 100$和$k \le 20$。它在虚部位于$(-\pi, \pi]$时取对数。对于$k \ge 2$，这是正确的，因为级数小于1。对于$k = 1$，可能相差$2\pi i$的整数倍；测试时会与对素数的直接求和作比较。

现在对特征求和。由正交性，对$\gcd(a, q) = 1$
$$ B(q, a) = \frac{1}{\varphi(q)} \Big( B - \sum_{p \mid q} \frac1p + \sum_{\chi \ne \chi_0} \overline{\chi(a)} \sum_p \frac{\chi(p)}{p} \Big) . $$ {#eq:anpr-b-formula}
这里$B = 0.2614972128\ldots$是梅滕斯常数。

| $q$ | $a$ | $B(q, a)$ | $q$ | $a$ | $B(q, a)$ |
| --- | --- | --- | --- | --- | --- |
| 3 | 1 | $-0.35689048$ | 5 | 3 | $0.13865040$ |
| 3 | 2 | $0.28505436$ | 5 | 4 | $-0.26441522$ |
| 4 | 1 | $-0.28674206$ | 8 | 1 | $-0.28641774$ |
| 4 | 3 | $0.04823927$ | 8 | 3 | $0.16232335$ |
| 5 | 1 | $-0.20883445$ | 8 | 5 | $-0.00032432$ |
| 5 | 2 | $0.39609648$ | 8 | 7 | $-0.11408408$ |

模5的2类从$\frac12$开始，并具有表中最大的常数。作为检验，$B(8, 1) + B(8, 5) = B(4, 1)$。

## 在1处的所有值

为求所有模$q$特征的$L(1, \chi)$，使用@alg:anch-l-value在$s = 1$处。它对数值$\frac aq$的和与$\chi$无关，所以只需计算一次。对$q = 5$，这得到$0.864806 \pm 0.204153 i$和$0.430409$。

::: check chk:anpr-computing
1. 为什么@alg:anpr-class-count在$q = 4$的类2中找到质数2，而它却不参与竞争？
2. 查表确认所有$B(5, a)$的和为$B - \frac15$。
3. 写出@eq:anpr-prime-sum中在$\chi_{-4}$下不为0的前三项。哪些L-函数出现？
:::
