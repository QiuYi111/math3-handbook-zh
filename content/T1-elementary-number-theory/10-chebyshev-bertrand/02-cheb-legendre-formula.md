---
title: 勒让德公式
---

本章中的界来自$n!$及二项式系数的质因数分解。我们需要给质数的指数起个名字。

::: definition def:cheb-valuation (p 进赋值)
设$p$是素数，$n$是非零整数。**$p$进赋值**$v_p(n)$是满足$p^k \mid n$的最大整数$k \geq 0$。
:::

所以$v_2(24) = 3$且$v_3(24) = 1$；当$p \nmid n$时$v_p(n) = 0$。由算术基本定理（@thm:fundamental-theorem-arithmetic），有$n = \pm \prod_p p^{v_p(n)}$和$v_p(mn) = v_p(m) + v_p(n)$。另外，$m \mid n$当且仅当对每个质数$p$都有$v_p(m) \leq v_p(n)$。

## 一个质数在阶乘中的指数

$30!$中含有多少个因数2？不超过30的数中有15个是2的倍数，每个贡献一个因数2。其中，有7个是4的倍数，再贡献一个因数2；3个是8的倍数，贡献第三个；1个是16的倍数，贡献第四个。所以$v_2(30!) = 15 + 7 + 3 + 1 = 26$。@fig:cheb-legendre-formula展示了这个计数过程。

::: figure fig:cheb-legendre-formula {fig=t1-cheb-legendre-formula width=0.85}
每个数$m \leq 30$都带有一摞$v_2(m)$个方块。各行分别有$15$、$7$、$3$和$1$个方块，分别是$2$、$4$、$8$和$16$的倍数的个数，所以$v_2(30!) = 26$。
:::

对于质数$p$和整数$n \geq 0$，设$s_p(n)$为$n$在$p$进制下的各位数字之和（@prop:base-representation-unique）。例如$30 = 11110_2$，所以$s_2(30) = 4$。

::: theorem thm:cheb-legendre-formula (勒让德公式)
设$p$为质数且$n \geq 1$。则
$$
v_p(n!) = \sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \frac{n - s_p(n)}{p - 1} .
$$
:::

::: proof
数出满足$1 \leq m \leq n$、$k \geq 1$和$p^k \mid m$的配对$(m, k)$的个数。对于固定的$m$，共有$v_p(m)$个，因此这样的配对总数为$\sum_{m \leq n} v_p(m) = v_p(n!)$。对于固定的$k$，共有$\lfloor n/p^k \rfloor$个，每个对应一个不超过$n$的$p^k$的倍数。这证明了第一个等式。这个和是有限的，因为当$p^k > n$时各项为零。

为了证明第二个等式，写出$n = \sum_{i=0}^{r} a_i p^i$的各位数字$0 \leq a_i < p$。那么$\lfloor n/p^k \rfloor = \sum_{i \geq k} a_i p^{i - k}$，因为第$k$位以下的各位数字之和小于$p^k$。对$k \geq 1$求和，得
$$
\sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \sum_{i=1}^{r} a_i (p^{i-1} + \cdots + p + 1) = \sum_{i=0}^{r} a_i \frac{p^i - 1}{p - 1} = \frac{n - s_p(n)}{p - 1} .
$$
:::

这个定理是**勒让德公式**，出自他《论》（Essai）的第二版[@legendre1808]。验证：$(30 - 4)/(2 - 1) = 26$。一个数末尾零的个数等于$v_2$和$v_5$中较小的一个。由于$v_5(100!) = 20 + 4 = 24$，数$100!$末尾有24个零。第二种形式给出界$v_p(n!) < n/(p - 1)$。下面的 Go 函数计算第二种形式：

```go file=examples/T1/primes/primes.go region=legendre
// FactorialExponent returns v_p(n!), the exponent of the prime p in n!, by
// Legendre's formula in the form (n - s_p(n)) / (p - 1), where s_p(n) is the
// sum of the digits of n in base p.
func FactorialExponent(n, p int) int {
    s := 0
    for m := n; m > 0; m /= p {
        s += m % p
    }
    return (n - s) / (p - 1)
}
```

## 库默尔定理

二项式系数中$p$的指数可通过相减得到。由于$\binom{m + n}{m} = (m + n)!/(m!\, n!)$，Legendre公式给出
$$
v_p \binom{m + n}{m} = \frac{s_p(m) + s_p(n) - s_p(m + n)}{p - 1} .
$$
按$p$进制用竖式将$m$和$n$相加。若某一位上的数字之和至少为$p$，就写下该和减去$p$的结果，再向高一位进1。所以每次进位使数字总和减少$p - 1$。这就证明了下面这条结论。

::: proposition prop:cheb-kummer (库默尔定理)
设$p$为质数，$m, n \geq 0$。那么$v_p \binom{m + n}{m}$等于把$m$和$n$在$p$进制下相加时的进位次数。
:::

这是**库默尔定理**，出自他1852年关于互反律的论文[@kummer1852]。例如$\binom{30}{10}$：在二进制中，$10 = 01010_2$与$20 = 10100_2$相加时没有进位，因此$\binom{30}{10}$是奇数。另一方面，$10 + 10 = 20$在三进制中是$101_3 + 101_3 = 202_3$，相加时没有进位，所以$3 \nmid \binom{20}{10}$。

当$k$和$n - k$在二进制下相加没有进位时，二项式系数$\binom{n}{k}$是奇数。这发生在$k$的每一位二进制数字1都处在$n$也取1的那一位上时。@fig:cheb-kummer展示了结果：模2的帕斯卡三角形是一个由三角形组成的三角形。

::: figure fig:cheb-kummer {fig=t1-cheb-kummer width=0.7}
帕斯卡三角形的第$n = 0, \dots, 31$行，其中奇数项已填色。根据库默尔定理，$\binom{n}{k}$是奇数，当且仅当$k$的二进制数字1都是$n$的二进制数字。
:::

::: check chk:cheb-legendre-formula
1. 用勒让德公式的两种形式分别计算$v_3(100!)$。
2. $1000!$以多少个零结尾？
3. 使用库默尔定理求出$v_2\binom{32}{16}$和$v_3\binom{18}{9}$。
:::
