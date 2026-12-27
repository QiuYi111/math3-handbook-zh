---
title: 按阶计数
---

对一个素数模数$p$，每个阶有多少个单位？答案来自高斯的一个计数恒等式以及拉格朗日关于多项式根的界限。

::: theorem thm:ord-sum-phi (所有因数对应的φ值之和)
对于每一个 $n \geq 1$，
$$
\sum_{d \mid n} \varphi(d) = n,
$$
其中求和遍历 $n$ 的正因数 $d$。
:::

::: proof
将$n$个分数$\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$都约成最简分数$\frac{j}{d}$。其分母$d$整除$n$，且$1 \leq j \leq d$，其中$\gcd(j, d) = 1$。反过来，每个这样的对$(d, j)$恰好来自一个分数，即$\frac{k}{n}$，其中$k = jn/d$。所以，对$n$的每个约数$d$，数出与$d$互素的$j$个数$\varphi(d)$，就又把$n$个分数数了一遍。
:::

@fig:ord-sum-phi展示了$n = 12$的证明：$1 + 1 + 2 + 2 + 2 + 4 = 12$。

::: figure fig:ord-sum-phi {fig=t1-ord-sum-phi width=0.95}
十二个最简分数$\frac{k}{12}$，按分母$d$排列。分母为$d$的那一列有$\varphi(d)$个分数$\frac{j}{d}$，满足$\gcd(j, d) = 1$；六列共$1 + 1 + 2 + 2 + 2 + 4 = 12$个分数。
:::

我们现在计算模一个质数的给定阶的单位个数。

::: proposition prop:ord-count-of-order-d (模 \(p\) 的各阶单位)
设$p$是质数，$d$是$p - 1$的因数。那么模$p$恰好有$\varphi(d)$个单位具有阶$d$。
:::

::: proof
设$N(d)$是阶为$d$的单位个数。由@prop:ord-divides，每个单位的阶都整除$p - 1$，所以
$$
\sum_{d \mid p - 1} N(d) = p - 1.
$$
对每个$d$证明$N(d) \leq \varphi(d)$。若$N(d) = 0$，这显然成立。否则设$a$的阶为$d$。$d$个单位$1, a, \dots, a^{d-1}$互不相同，每个都是$x^d - 1$的根，因为$(a^i)^d = (a^d)^i \equiv 1$。由@thm:zn-lagrange，$x^d - 1$模$p$至多有$d$个根，所以这些就是它的全部根。阶为$d$的单位是根，所以它是$a^k$，其中$0 \leq k < d$。由@prop:ord-order-of-power，$a^k$的阶恰好是$d$当且仅当$\gcd(k, d) = 1$。所以在这种情况下$N(d) = \varphi(d)$。

现在对每个$d$都有$N(d) \leq \varphi(d)$，由@thm:ord-sum-phi，对$p - 1$的所有因数求和的两个和都等于$p - 1$。所以对每个$d$都有$N(d) = \varphi(d)$。
:::

模 13 下，12 的约数是 1、2、3、4、6 和 12。在 @fig:ord-orders-table 中，13 的这一行有一个阶为 1 的单位，一个阶为 2 的单位（即 12）。有两个阶为 3 的单位（3 和 9），有两个阶为 4 的单位（5 和 8），有两个阶为 6 的单位（4 和 10），以及四个阶为 12 的单位（2、6、7 和 11）。这些计数分别是 $\varphi(1), \varphi(2), \varphi(3), \varphi(4), \varphi(6)$ 和 $\varphi(12)$。

::: pitfall pit:ord-composite-count (计数需要质数)
证明用到了拉格朗日界，而这个界只在模质数时成立。模 8 时该界失效：$x^2 \equiv 1$有四个根 1、3、5、7。所以有三个单位的阶是 2，而不是$\varphi(2) = 1$，也没有单位的阶是$4 = \varphi(8)$。模合数$n$时，阶为$d$的单位个数取决于$n$的因数分解，@sec:ord-which-n对此作了计算。
:::

::: check chk:ord-counting
1. 检查 @thm:ord-sum-phi 是否符合 $n = 20$。
2. 模 31 的单位群中，有多少个元素的阶是 5？阶是 6 呢？阶是 7 呢？
3. 列出模 15 的阶为 2 的单位，并把它们的个数与$\varphi(2)$比较。
:::
