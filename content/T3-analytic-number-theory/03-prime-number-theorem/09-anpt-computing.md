---
title: 计算 π(x)
---

要找出$\pi(10^{10})$，可以筛去所有不超过$10^{10}$的数。但我们只想要素数的个数，而不想要它们的列表。勒让德发现了一个公式，可以不列出素数就进行计数。

## 勒让德公式

设$p_1 = 2$，$p_2 = 3$，以此类推。设$\phi(v, a)$为从 1 到$v$的整数中，不能被素数$p_1, \dots, p_a$中任何一个整除的个数。从前$a - 1$个素数留下的数开始。去掉其中是$p_a$的这些数。它们都是$p_a m$的形式，其中$m \le \frac{v}{p_a}$又是前$a - 1$个素数都不能整除的数。所以
$$ \phi(v, a) = \phi(v, a - 1) - \phi\Big( \Big\lfloor \frac{v}{p_a} \Big\rfloor, a - 1 \Big) , \qquad \phi(v, 0) = v . $$ {#eq:anpt-legendre}
若$a = \pi(\sqrt x)$，则不超过$x$剩下的数是 1 以及大于$\sqrt x$的质数。因此$\pi(x) = \phi(x, a) + a - 1$。@fig:anpt-legendre展示了$x = 100$的计算过程：带符号的和为$\phi(100, 4) = 22$，且$\pi(100) = 22 + 4 - 1 = 25$。

::: figure fig:anpt-legendre {fig=t3-anpt-legendre width=1}
$\phi(100, 4)$的勒让德递推。实线分支保留该数。虚线分支将其除以该层级的素数并取整，同时改变符号。底部的数连同它们的符号，其和为 22。
:::

这棵树最多有$2^a$个叶子，对于$x = 10^6$有$a = 168$。但看看其中的数。每个数都是$\big\lfloor \frac xk \big\rfloor$的形式，对某个$k$而言，因为$\big\lfloor \frac{\lfloor x/k \rfloor}{p} \big\rfloor = \big\lfloor \frac{x}{kp} \big\rfloor$。这种形式的数最多有$2 \sqrt x$个不同值：最多有$\sqrt x$个满足$k \le \sqrt x$，其余的都小于$\sqrt x$。因此我们逐层遍历这棵树，并为每个这样的数保留一个表项。

设$S(v)$为满足$2 \le n \le v$的$n$中，是质数或不被已用素数整除的数的个数。开始时$S(v) = v - 1$。质数$p$会移除那些$pm$，其中$m \ge p$没有更小的质因数。这样的数有$S(\lfloor \frac vp \rfloor) - S(p - 1)$个，若$v < p^2$则为零。

::: algorithm alg:anpt-prime-count (不超过 x 的质数个数)
**输入：** 一个整数 $x \ge 1$。

1. 设$V$为所有$\lfloor \frac xk \rfloor$（对$1 \le k \le x$）构成的集合，并对$v \in V$令$S(v) = v - 1$
2. 对$p = 2, 3, \dots$，当$p^2 \le x$时
   | 若 $S(p) = S(p - 1)$，则 $p$不是质数，转至下一个 $p$
   | 对所有$v \in V$，其中$v \ge p^2$，从大到小
   | 令$S(v) = S(v) - \big( S(\lfloor \frac vp \rfloor) - S(p - 1) \big)$

**输出：**$S(x) = \pi(x)$。
:::

顺序从大到小很重要：右边的$S(\lfloor \frac vp \rfloor)$项必须是旧的。

```go file=examples/T3/pnt/count.go region=count
// PrimeCount returns the number of primes up to x >= 1, and the number of
// subtractions that it needed. It uses about 2 sqrt(x) numbers of memory.
func PrimeCount(x int) (count, steps int) {
    r := isqrt(x)
    small := make([]int, r+1) // small[v] is the count for v
    large := make([]int, r+1) // large[k] is the count for x/k
    for i := 1; i <= r; i++ {
        small[i], large[i] = i-1, x/i-1
    }
    for p := 2; p <= r; p++ {
        if small[p] == small[p-1] {
            continue // p is not a prime
        }
        before := small[p-1] // the number of primes below p
        for k := 1; k <= r && x/k >= p*p; k++ {
            if k*p <= r {
                large[k] -= large[k*p] - before
            } else {
                large[k] -= small[x/(k*p)] - before
            }
            steps++
        }
        for v := r; v >= p*p; v-- {
            small[v] -= small[v/p] - before
            steps++
        }
    }
    return large[1], steps
}
```

有多少次减法？集合$V$最多有$2 \sqrt x$个元素，因此素数$p \le x^{1/4}$一起最多提供$2 x^{3/4}$步。对于$p > x^{1/4}$，数值$\lfloor \frac xk \rfloor \ge p^2$有$k \le \frac{x}{p^2}$，所以最多有$\frac{x}{p^2}$步。$\frac{1}{n^2}$在$n > y$上的和最多为$\frac{1}{\lfloor y \rfloor} \le \frac2y$，因此这些素数也最多提供$2x^{3/4}$步。总数为$O(x^{3/4})$。

## 对数积分的级数表示

令$t = e^v$，积分$\operatorname{li}(x)$变为$\int_{\log 2}^{\log x} \frac{e^v}{v}\, dv$。$e^v$的级数在有界区间上一致收敛，因此可以逐项积分：
$$ \operatorname{li}(x) = \log \log x - \log \log 2 + \sum_{k = 1}^\infty \frac{\log^k x - \log^k 2}{k \cdot k!} . $$ {#eq:anpt-li-series}
与@eq:anpt-li-expansion不同，这个级数对每个$x \ge 2$都收敛，且所有项都是$\ge 0$，因此没有数字相互抵消。

::: algorithm alg:anpt-li (对数积分)
**输入：** 实数$x \ge 2$和项数$K$，例如$K = \lceil 3 \log x \rceil + 50$。

1. 令$u = \log x$，$a = \log 2$，$r = 1$，$q = 1$，$s = \log \frac ua$
2. 对$k = 1, \dots, K$循环
   | 将$r$乘以$\frac uk$，并将$q$乘以$\frac ak$，使得$r = \frac{u^k}{k!}$和$q = \frac{a^k}{k!}$
   | 将$\frac{r - q}{k}$加到$s$上

**输出：**$s$，即$\operatorname{li}(x)$的一个值。
:::

$k = K$之后的项很小，因为此时$\frac uk \le \frac13$。对于$x = 10^6$，程序给出$78\,626.504$。

## 竞赛

| $x$ | $\pi(x)$ | $\operatorname{li}(x) - \pi(x)$ | 步骤 | $x^{3/4}$ |
| --- | --- | --- | --- | --- |
| $10^6$ | 78 498 | 128.5 | 24 652 | 31 623 |
| $10^8$ | 5 761 455 | 753.3 | 614 552 | 1 000 000 |
| $10^9$ | 50 847 534 | 1 699.9 | 3 092 168 | 5 623 413 |
| $10^{10}$ | 455 052 511 | 3 102.5 | 15 697 618 | 31 622 777 |
| $10^{12}$ | 37 607 912 018 | 38 261.8 | 413 540 485 | 1 000 000 000 |

对于$x = 10^{12}$，$\operatorname{li}(x)$的前六位数字是$\pi(x)$的正确值。表格中的差值始终为正。借助我们的$\operatorname{li}$，程序得出：对所有$8 \le x \le 10^6$的$x$，$\pi(x) < \operatorname{li}(x)$都成立。

$\pi(x) < \operatorname{li}(x)$对所有$x \ge 8$都成立吗？1914 年，利特伍德证明了差值$\pi(x) - \operatorname{li}(x)$会无穷多次变号[@littlewood1914]。所以，一张一直到$10^{12}$都看似清晰的表格会给人错误的印象。第七章把误差与$\zeta(s)$的零点联系起来，并回到利特伍德的定理。

::: check chk:anpt-computing
1. 用@eq:anpt-legendre计算$\pi(30)$。
2. 在$x = 100$的算法中，$V$里有哪些数字？对于$p = 7$，哪些项会发生变化？
3. 为什么检验$S(p) = S(p - 1)$可以判断$p$是否为质数？
:::
