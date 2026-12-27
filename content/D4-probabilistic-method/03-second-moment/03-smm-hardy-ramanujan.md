---
title: 质因数的个数
---

二阶矩方法也适用于数论。从$[N] = \{1, \dots, N\}$中均匀选取一个整数$n$。对于不同的素数$p$，事件$p \mid n$近似独立。

## 两个质因数

本节中，$\omega(n)$表示能整除$n$的不同素数的个数，$\Omega(n)$表示$n$的素因数个数（计重数）。若$n = p_1^{a_1} \cdots p_r^{a_r}$是$n$的素因数分解，则$\omega(n) = r$和$\Omega(n) = a_1 + \dots + a_r$。例如，$720 = 2^4 \cdot 3^2 \cdot 5$满足$\omega(720) = 3$和$\Omega(720) = 7$，且$\omega(1) = \Omega(1) = 0$。在本章其他部分，$\omega(G)$是图$G$的团数。

@fig:smm-prime-factors展示了$N = 10^6$时的计数。它们聚集在$\ln \ln N \approx 2.63$附近。

::: figure fig:smm-prime-factors {fig=d4-smm-prime-factors width=1}
当$k = 0, \dots, 12$时，满足$\Omega(n) = k$（柱状）和满足$\omega(n) = k$（点）的整数$n \le 10^6$所占的比例。虚线标出$\ln \ln 10^6 = 2.63$。$\Omega(n)$的均值为$3.627$，$\omega(n)$的均值为$2.854$。
:::

我们需要数论中的一个估计。F. Mertens 在 1874 年证明了 [@mertens1874]：当$x \ge 2$时，
$$ \sum_{p \le x} \frac{1}{p} = \ln \ln x + M + O\Bigl(\frac{1}{\ln x}\Bigr) , $$ {#eq:smm-mertens}
其中求和遍历素数$p \le x$，$M \approx 0.2615$是一个常数 [@hardy2008]。我们不证明它，只使用其较弱形式$\sum_{p \le x} 1/p = \ln \ln x + O(1)$（当$x \ge 3$时）。

## Turán 的证明

::: theorem thm:smm-hardy-ramanujan (Hardy 和 Ramanujan）{lean="none: 需要梅滕斯估计，即对所有满足 p ≤ N 的素数 p，1/p 之和为 ln ln N + O(1), which is not in Mathlib"}
设$g(N) \to \infty$随$N \to \infty$成立，并设$n$在$[N]$中均匀分布。则
$$ \mathbb{P}\Bigl( \lvert \omega(n) - \ln \ln N \rvert > g(N) \sqrt{\ln \ln N} \Bigr) \to 0 , $$
把$\omega(n)$换成$\Omega(n)$后，同样的结论也成立。
:::

::: proof
设$L = \ln \ln N$，$K = N^{1/10}$。对素数$p$，令$X_p$为事件$p \mid n$的指示变量，令$X = \sum_{p \le K} X_p$统计$n$中不超过$K$的素因数的个数。

首先比较$X$与$\omega(n)$。$X$只统计了$n$的一部分不同素因数，因此$X \le \omega(n)$。10个大于$K$的素数之积大于$K^{10} = N \ge n$。所以$n$中大于$K$的不同素因数至多有 9 个，且$\omega(n) - 9 \le X \le \omega(n)$。

接下来看均值。$[N]$中恰好有$\lfloor N/p \rfloor$个整数是$p$的倍数，因此$1/p - 1/N \le \mathbb{E} X_p = \lfloor N/p \rfloor / N \le 1/p$。不超过$K$的素数至多有$K$个，且$K/N \le 1$。由@eq:smm-mertens，并取$\ln \ln K = L - \ln 10$，得到$\mathbb{E} X = \sum_{p \le K} 1/p + O(1) = L + O(1)$。

然后是方差。每个$\operatorname{Var} X_p \le \mathbb{E} X_p \le 1/p$。对于互异的质数$p$和$q$，两者都整除$n$当且仅当$pq \mid n$，因此$\mathbb{E}[X_p X_q] = \lfloor N/(pq) \rfloor / N \le 1/(pq)$。结合均值的下界，
$$ \operatorname{Cov}(X_p, X_q) \le \frac{1}{pq} - \Bigl(\frac{1}{p} - \frac{1}{N}\Bigr)\Bigl(\frac{1}{q} - \frac{1}{N}\Bigr) \le \frac{1}{N} \Bigl(\frac{1}{p} + \frac{1}{q}\Bigr) \le \frac{2}{N} . $$
至多有$K^2$个有序对$(p, q)$，因此协方差之和至多为$2K^2/N = 2N^{-4/5}$。由@thm:variance-of-sum得$\operatorname{Var} X \le \sum_{p \le K} 1/p + 2 N^{-4/5} = L + O(1)$。

选取一个常数$C$，使得对所有充分大的$N$有$\lvert \mathbb{E} X - L \rvert \le C$。若$\lvert \omega(n) - L \rvert > g \sqrt{L}$，其中$g = g(N)$，则
$$ \lvert X - \mathbb{E} X \rvert \ge \lvert \omega(n) - L \rvert - 9 - C > g \sqrt{L} - 9 - C \ge \tfrac12 g \sqrt{L} $$
对所有充分大的$N$，切比雪夫不等式给出此事件的概率至多为$4 \operatorname{Var} X / (g^2 L) \le 4 (L + O(1)) / (g^2 L) \to 0$。

对于$\Omega(n)$，注意$\Omega(n) - \omega(n) = \sum_p \sum_{a \ge 2} \mathbf{1}[p^a \mid n]$，且$\mathbb{P}(p^a \mid n) \le p^{-a}$。因此$\mathbb{E}[\Omega(n) - \omega(n)] \le \sum_p \sum_{a \ge 2} p^{-a} = \sum_p 1/(p (p - 1)) \le \sum_{m \ge 2} 1/(m (m - 1)) = 1$。由马尔可夫不等式（@thm:markov-inequality）得$\mathbb{P}(\Omega(n) - \omega(n) > \frac12 g \sqrt{L}) \le 2/(g \sqrt{L}) \to 0$。再结合$\omega(n)$的结论（把$g/2$换成$g$），就证明了对$\Omega(n)$的结论。
:::

哈代与拉马努金于1917年证明了这个定理[@hardyramanujan1917]，图兰于1934年给出了上述证明[@turan1934]。

## 正态定律

$\omega(n)$的分布呈正态分布的形状，均值和方差为$\ln \ln N$。

::: proposition prop:smm-erdos-kac (Erdős 和 Kac 的结果) {lean="none: a central limit theorem for `ω(n)`, far beyond Mathlib"}
设$n$在$[N]$上均匀分布。对每个实数$x$，
$$ \mathbb{P}\Bigl( \frac{\omega(n) - \ln \ln N}{\sqrt{\ln \ln N}} \le x \Bigr) \to \Phi(x) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{x} e^{-t^2/2} \, dt \quad \text{as } N \to \infty . $$
对$\Omega(n)$也同样成立。
:::

P. Erdős 和 M. Kac 于1940年证明了这一点[@erdoskac1940]，这里不作证明。事件$p \mid n$表现得像概率为$1/p$的独立事件，这类指标之和满足中心极限定理。

## 计数用的筛法

该图来自一种筛法，它同时统计所有$n \le N$的质因数。

::: algorithm alg:smm-prime-factors (用筛法求质因数)
1. 设$\Omega(m) = \omega(m) = 0$对所有$m = 0, \dots, N$成立
2. 对于 $p = 2, \dots, N$：如果 $\omega(p) = 0$，则 $p$ 是质数；对于每个 $p$ 的倍数 $m \le N$，将 $\omega(m)$ 加 1；对于每个 $m \le N$ 的每个幂 $p^a \le N$ 的倍数，将 $\Omega(m)$ 加 1。
3. 返回表格 $\Omega$ 和 $\omega$
:::

当循环到达一个数$p \ge 2$时，若$\omega(p) = 0$，则它没有小于$p$的质因数，所以它是质数。数$m$对每个满足$p^a \mid m$的$a$从$p^a$处各得1，因此总共得到$\Omega(m)$。

```go file=examples/D4/secondmoment/secondmoment.go region=prime-factors
for p := 2; p <= N; p++ {
    if small[p] != 0 {
        continue
    }
    for m := p; m <= N; m += p {
        small[m]++
    }
    for q := p; q <= N; q *= p {
        for m := q; m <= N; m += q {
            big[m]++
        }
        if q > N/p {
            break
        }
    }
}
```

函数`PrimeFactors`返回这两个表。计算工作量约为$N \sum_{p \le N} 1/p \approx N \ln \ln N$步。测试检查$\Omega(720) = 7$和$\omega(720) = 3$，并检查$\Omega(n)$在$n \le 10^6$上的均值与$\ln \ln 10^6 + 1.03$相差不超过0.1。常数$1.03$为$M + \sum_p 1/(p(p - 1)) \approx 1.035$。

::: check chk:smm-hardy-ramanujan
1. 分别对$n = 360$和$n = 1024$计算$\omega(n)$和$\Omega(n)$。
2. 在证明@thm:smm-hardy-ramanujan时，为什么是对不超过$N^{1/10}$的质数求和，而不是对不超过$N$的质数求和？
3. 为什么$X_p$与$X_q$的协方差不为零，而事件$p \mid n$与$q \mid n$看起来却相互独立？
:::
