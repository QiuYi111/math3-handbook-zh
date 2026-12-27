---
title: 欧拉 φ 函数
---

哪些分数$m/12$（$1 \le m \le 12$）已经是最简形式？是满足$\gcd(m, 12) = 1$的那些：分子为 1、5、7、11。这样的$m$的个数是数论中的一个基本函数，容斥原理给出了它的公式。

## 这个函数

F1 第 9 章定义了欧拉 φ 函数（@def:euler-phi）：对整数$n \ge 1$，$\varphi(n)$是满足$1 \le m \le n$且$\gcd(m, n) = 1$的整数$m$的个数。它也叫欧拉函数。所以$\varphi(n)$计算的是$[n]$中与$n$互素的数的个数。有$\varphi(1) = 1$，而对质数$p$，有$\varphi(p) = p - 1$。前几个值如下。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |

F1 第 9 章用中国剩余定理计算$\varphi$：当$\gcd(m, n) = 1$时，$\varphi(mn) = \varphi(m) \varphi(n)$（@prop:pc-phi-multiplicative）。容斥原理可直接由$n$的质因数给出公式。

## 乘积公式

我们需要一个事实：如果 $d \ge 2$，则某个素数整除 $d$。确实，$d$的最小因数 $q \ge 2$是素数，因为$q$之间介于2与$q - 1$之间的因数将是$d$的一个更小的因数。

::: theorem thm:totient-formula (乘积公式)
设 $n \ge 1$，设 $p_1, \dots, p_r$为整除 $n$的各不同素数。则
$$ \varphi(n) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$ {#eq:ie-totient}
:::

::: proof
设 $U = [n]$，设 $A_i$为 $[n]$中 $p_i$的倍数构成的集合。首先，$m \in [n]$与 $n$互素当且仅当它不属于任何一个 $A_i$。若 $p_i \mid m$，则 $p_i$是 $m$与 $n$的一个大于1的公因数，因此 $\gcd(m, n) \ne 1$。若 $\gcd(m, n) = d \ge 2$，则某个素数 $p$整除 $d$，所以 $p$整除 $n$，且是其中一个 $p_i$，并整除 $m$。

接下来，对于$J \subseteq [r]$，设$d_J = \prod_{i \in J} p_i$，其中$d_\varnothing = 1$。能被每个$p_i$（满足$i \in J$）整除的整数，能被$d_J$整除，因为对@cor:div-coprime-product反复应用即可，且不同的素数互素。因此$A_J$是$[n]$中$d_J$的倍数的集合。由于$d_J$整除$n$，这样的倍数恰好有$n / d_J$个。由@thm:inclusion-exclusion得，
$$ \varphi(n) = \sum_{J \subseteq [r]} (-1)^{\lvert J \rvert} \frac{n}{d_J} = n \sum_{J \subseteq [r]} \prod_{i \in J} \left( -\frac{1}{p_i} \right) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$
最后一步展开乘积：展开式中的每一项，从每个因子$1 - 1/p_i$中选取1或$-1/p_i$，集合$J$记录了选取$-1/p_i$的那些因子。
:::

::: lean thm:totient-formula
:::

对于$n = 30 = 2 \cdot 3 \cdot 5$，公式给出$\varphi(30) = 30 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 8$。@fig:ie-totient-sieve用筛法展示了同样的计数：划去每个质因数的倍数，再数剩下多少。

::: figure fig:ie-totient-sieve {fig=d1-totient-sieve width=0.85}
1到30的数中，划去2、3和5的倍数，每个质数用各自的一笔划去。剩下的八个数被涂色，它们是与30互素的数，因此$\varphi(30) = 8$。一个数若被划了两笔或三笔，就说明它被划去了不止一次；这就是为什么数被划去的数要用容斥原理。
:::

::: example ex:ie-totient-values (素数幂及其他情形)
若$n = p^a$，其中$p$为素数且$a \ge 1$，则唯一的质因数是$p$，且$\varphi(p^a) = p^a (1 - 1/p) = p^a - p^{a-1}$，正如F1第9章直接计数所得。因此$\varphi(8) = 4$和$\varphi(81) = 54$。对于$n = 100 = 2^2 \cdot 5^2$，$\varphi(100) = 100 \cdot \frac12 \cdot \frac45 = 40$。
:::

该公式只依赖于质因数集合和$n$，不依赖于指数。它给出了@prop:pc-phi-multiplicative的第二个证明：当$\gcd(m, n) = 1$时，$mn$的质因数就是$m$的质因数与$n$的质因数之并，两者没有公共质因数。@exr:ie-totient-product要求给出细节。

## 筛法

F1第9章（@alg:sieve）中的埃拉托斯特尼筛法列出不超过$n$的所有素数：保留每个尚未被划去的数，并划去它较大的倍数。同样的思路可以一次算出所有$m \le n$的$\varphi(m)$，而不必对每个$m$做因式分解。从$\varphi(m) = m$开始，对每个整除$m$的素数$p$，乘以$1 - 1/p$一次。

::: algorithm alg:totient-sieve (欧拉函数筛法)
输入：一个整数 $n \ge 1$。输出：对$1 \le m \le n$的$\varphi(m)$。

1. 对每个$m \le n$，设$t(m) = m$。
2. 对$p = 2, 3, \dots, n$：如果$t(p) = p$，那么对每个满足$m \le n$的$p$的倍数$m$，把$t(m)$替换为$t(m) - t(m)/p$。
3. 返回 $t$。
:::

::: lean alg:totient-sieve
:::

为什么这是正确的？在轮到$p$之前，$t(m) = m \prod (1 - 1/q)$是对所有整除$m$的素数$q < p$求积，因此$t(p) = p$当且仅当小于$p$的任何素数都不整除$p$，即当且仅当$p$是素数。当素数$p$整除$m$时，数$t(m)$仍能被$p$整除：它等于$(m / \prod q) \prod (q - 1)$，且$p$整除$m / \prod q$。所以$t(m) - t(m)/p = t(m) (1 - 1/p)$是整数，每一步都保持精确。最后，$m$的每个质因数都恰好用了一次，且$t(m) = \varphi(m)$被@eq:ie-totient整除。

```go file=examples/D1/sieve/sieve.go region=totient
phi := make([]int, n+1)
for m := range phi {
    phi[m] = m
}
for p := 2; p <= n; p++ {
    if phi[p] != p {
        continue // p is not prime: a prime below p has already changed phi[p]
    }
    for m := p; m <= n; m += p {
        phi[m] -= phi[m] / p // multiply phi[m] by (1 - 1/p), exactly
    }
}
return phi
```

测试在每个$n \le 2000$下，把筛法算出的结果与满足$\gcd(m, n) = 1$的$m$的个数相核对。示例程序打印出$n \le 12$的值，如上表所示：

```text
[1 1 2 2 4 2 6 4 6 4 10 4]
```

::: check chk:ie-totient
1. 计算 $\varphi(36)$、$\varphi(49)$ 和 $\varphi(210)$。
2. 证明：当$n \ge 3$不是素数时，$\varphi(n) \le n - 2$。
3. 有多少个分数 $m/60$（其中 $1 \le m \le 60$）是既约分数？
:::
