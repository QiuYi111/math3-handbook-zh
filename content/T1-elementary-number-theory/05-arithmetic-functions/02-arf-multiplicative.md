---
title: 乘法函数
---

F1 证明了：当$\gcd(m, n) = 1$时，$\varphi(mn) = \varphi(m) \varphi(n)$（@prop:pc-phi-multiplicative）。许多数论函数都遵循这条规则，这也是它们容易计算的原因。

::: definition def:arf-multiplicative (乘性函数)
数论函数$f$称为乘性的，如果$f(1) = 1$且
$$
f(mn) = f(m) f(n) \quad \text{whenever } \gcd(m, n) = 1 .
$$
若对所有$m$和$n$，都有$f(1) = 1$和$f(mn) = f(m) f(n)$，则称为完全乘性函数。
:::

这样的$f$是一个**乘性函数**，或在第二种情况下称为**完全乘性函数**。条件$f(1) = 1$仅排除了零函数：如果$f(mn) = f(m) f(n)$对互素的$m, n$和$f(n) \neq 0$成立，且对某个$n$成立，则$f(n) = f(n \cdot 1) = f(n) f(1)$迫使$f(1) = 1$。

设$f$是乘性的，且$n = p_1^{a_1} \cdots p_r^{a_r}$，其中$p_i$是不同的素数。素数幂$p_i^{a_i}$两两互素，所以
$$
f(n) = f(p_1^{a_1}) f(p_2^{a_2}) \cdots f(p_r^{a_r}) .
$$
一个乘性函数由其在素数幂上的取值决定，且对这些取值的任意选择都能确定一个函数。一个完全乘性函数由其在素数上的取值决定，因为一旦确定了素数上的取值，就有 $f(p^a) = f(p)^a$。

到目前为止的例子分类如下。

- 完全乘性：$\mathbf{1}$、$\mathrm{id}$，幂函数$n^k$，以及$\varepsilon$和$\lambda$。对于$\lambda$，这成立是因为对所有$m$和$n$都有$\Omega(mn) = \Omega(m) + \Omega(n)$。
- 乘法但不完全成立：$\varphi$和$\mu$，以及函数$\tau$和$\sigma_k$（见下文@prop:arf-tau-sigma-formulas）。对于$\mu$，互素的无平方因子数的乘积$mn$是无平方因子的，且具有$\omega(mn) = \omega(m) + \omega(n)$；若$m$或$n$不是无平方因子的，则$mn$也不是无平方因子的。
- 非乘性的：$\omega$、$\Omega$和$\Lambda$，它们在1处均为零。

::: pitfall pit:arf-coprime-needed (此规则要求因子互素)
对于乘性函数，当$m$和$n$有公共素因数时，$f(mn) = f(m) f(n)$可能不成立。例如$\tau(4) = 3$，而$\tau(2) \tau(2) = 4$；又有$\varphi(4) = 2 \neq \varphi(2)^2$。相乘之前，总要先把$n$拆成素数幂的乘积。
:::

## 对约数求和

下一个定理说明如何由已知的乘性函数构造新的乘性函数。它基于一个关于因数的事实。

::: lemma lem:arf-divisor-split (积的因数)
设$\gcd(m, n) = 1$。$mn$的每个正约数$d$都可唯一地写成$d = d_1 d_2$，其中$d_1 \mid m$且$d_2 \mid n$。此外$\gcd(d_1, d_2) = 1$。
:::

::: proof
$m$的素因数和$n$的素因数不同。由@prop:pc-divisors可知，$mn$的约数$d$是这些素数的幂的乘积，指数不超过它们在$mn$中的指数。令$d_1$收集$m$的素数的幂，令$d_2$收集$n$的素数的幂。则$d_1 \mid m$、$d_2 \mid n$、$d = d_1 d_2$。任一形如$d = d_1 d_2$的分解都必须这样拆分素数，所以它是唯一的。两个因子没有公共素因数。
:::

::: theorem thm:arf-multiplicative-sum (对约数求和保持乘性)
如果$f$是乘性的，那么函数
$$
F(n) = \sum_{d \mid n} f(d) .
$$
:::

::: proof
首先，$F(1) = f(1) = 1$。设$\gcd(m, n) = 1$。由@lem:arf-divisor-split可知，当$d$遍历$mn$的约数时，数对$(d_1, d_2)$遍历$m$的约数和$n$的约数组成的所有数对，每对各一次。由于$d_1$和$d_2$互素，$f(d) = f(d_1) f(d_2)$。所以
$$
F(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) = \Big( \sum_{d_1 \mid m} f(d_1) \Big) \Big( \sum_{d_2 \mid n} f(d_2) \Big) = F(m) F(n) .
$$
:::

取$f = \mathbf{1}$，定理表明$\tau$是乘性的；取$f(n) = n^k$，定理同样表明$\sigma_k$是乘性的。在素数幂处的值容易求出：$p^a$的约数是$1, p, \dots, p^a$。

::: proposition prop:arf-tau-sigma-formulas (τ 和 σ 的公式)
设 $n = p_1^{a_1} \cdots p_r^{a_r}$，其中 $p_i$为互异的质数。则
$$
\tau(n) = \prod_{i=1}^{r} (a_i + 1), \qquad \sigma(n) = \prod_{i=1}^{r} \frac{p_i^{a_i + 1} - 1}{p_i - 1}, \qquad \sigma_k(n) = \prod_{i=1}^{r} \frac{p_i^{k(a_i + 1)} - 1}{p_i^k - 1} \quad (k \geq 1).
$$
:::

::: proof
由@thm:arf-multiplicative-sum可知，每个函数都是乘性的，所以只需考虑$n = p^a$。它的约数是$p^j$，其中$0 \leq j \leq a$。共有$a + 1$个，它们的$k$次幂之和是等比数列之和$1 + p^k + \dots + p^{ka} = (p^{k(a+1)} - 1)/(p^k - 1)$。
:::

@fig:arf-divisor-lattice说明了为何可以因式分解求和。$72 = 2^3 \cdot 3^2$的因数构成一个网格，每行对应一个3的幂。每一行都是3的某次幂乘以第$1, 2, 4, 8$行，因此各行相加得到$15$、$45$和$135$，以及$\sigma(72) = 15 \cdot (1 + 3 + 9) = 195$。

::: figure fig:arf-divisor-lattice {fig=t1-arf-divisor-lattice width=0.7}
12 的约数为 $72 = 2^3 \cdot 3^2$。约数 $2^i 3^j$位于第 $i$ 列、第 $j$ 行；向右走乘以 2，向上走乘以 3。各行之和为 $15$、$3 \cdot 15$ 和 $9 \cdot 15$，因此得 $\sigma(72) = 15 \cdot 13 = 195$ 和 $\tau(72) = 4 \cdot 3 = 12$。
:::

同样的论证还给出了 F1 的$\varphi$公式，甚至更多。把@thm:arf-multiplicative-sum用于$\varphi$本身：函数$n \mapsto \sum_{d \mid n} \varphi(d)$是乘性的，而在$p^a$处它的值为$1 + (p - 1) + (p^2 - p) + \dots + (p^a - p^{a-1}) = p^a$。这是@thm:ord-sum-phi的第二个证明。

## 制作一张表格

上述规则给出一种不分解因数、列出不超过$N$的$\varphi$、$\mu$、$\tau$和$\sigma$的方法。线性筛求出每个$m \leq N$的最小质因数$\ell(m)$。每个合数$m$都恰好写出一次，写成$m = ip$，其中$p = \ell(m)$。当$p$不整除$i$时，因数$i$和$p$互质，函数值相乘。当$p$整除$i$时，只有$p$的幂次增大，筛法为每个$m$保留这个幂。

::: algorithm alg:arf-sieve (一个用于数论函数的线性筛法)
1. 给定 $N$；对所有$2 \leq m \leq N$设定 $\ell(m) = 0$，素数列表为空，并把 1 处的值设为 1
2. 对于$i = 2, 3, \dots, N$
3. | 若$\ell(i) = 0$，则$i$为质数：放入$\ell(i) = i$，将$i$加入列表，并设置$i$的值
4. | 对列表中每个素数 $p$，取 $p \leq \ell(i)$ 和 $ip \leq N$
5. | | 放 $\ell(ip) = p$
6. | | 若$p = \ell(i)$，则用$i$处的值计算$ip$处的值，并把$p$的指数提高 1
7. | | 否则把$i$处的每个值都乘以$p$处的值
:::

第6步中，把$i = p^a r$写成$p \nmid r$的形式。于是$\varphi(ip) = p \varphi(i)$、$\mu(ip) = 0$、$\tau(ip) = \tau(i) (a + 2)/(a + 1)$和$\sigma(ip) = p \sigma(i) + \sigma(r)$。最后一条规则成立是因为$\sigma(p^{a+1}) = p \sigma(p^a) + 1$。每个$m \leq N$都恰好到达一次，因此筛法大约需要$N$步。程序包`arith`实现了该算法；其测试将表格结果与不超过2000的直接计数进行比较。

```go file=examples/T1/arith/sieve.go region=sieve
    for i := 2; i <= n; i++ {
        if t.LP[i] == 0 { // i is prime
            t.LP[i], primes = i, append(primes, i)
            t.Phi[i], t.Mu[i], t.Tau[i], t.Sigma[i] = int64(i-1), -1, 2, int64(i+1)
            exp[i], pw[i] = 1, int64(i)
        }
        for _, p := range primes {
            m := i * p
            if p > t.LP[i] || m > n {
                break
            }
            t.LP[m] = p
            if p == t.LP[i] { // p already divides i
                exp[m], pw[m] = exp[i]+1, pw[i]*int64(p)
                t.Phi[m] = t.Phi[i] * int64(p)
                t.Mu[m] = 0
                t.Tau[m] = t.Tau[i] / int64(exp[i]+1) * int64(exp[i]+2)
                t.Sigma[m] = t.Sigma[i]*int64(p) + t.Sigma[i/int(pw[i])]
            } else { // gcd(i, p) = 1: multiply the values
                exp[m], pw[m] = 1, int64(p)
                t.Phi[m] = t.Phi[i] * int64(p-1)
                t.Mu[m] = -t.Mu[i]
                t.Tau[m] = t.Tau[i] * 2
                t.Sigma[m] = t.Sigma[i] * int64(p+1)
            }
        }
    }
```

::: check chk:arf-multiplicative
1. 计算 $\tau(1000)$、$\sigma(1000)$ 和 $\sigma_2(12)$，使用 @prop:arf-tau-sigma-formulas。
2. $f(n) = 2^{\omega(n)}$是否是乘法的？是否是完全乘法的？
3. 证明 $\sum_{d \mid n} \mu(d)^2 = 2^{\omega(n)}$。
:::
