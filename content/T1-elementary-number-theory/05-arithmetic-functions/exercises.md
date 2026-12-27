---
title: 练习
---

::: exercise exr:arf-compute {level=1}
对$n = 210$、$1024$和$2025$，计算$\tau(n)$、$\sigma(n)$、$\varphi(n)$和$\mu(n)$。
:::

::: exercise exr:arf-sigma-odd {level=1}
证明$\sigma(n)$为奇数当且仅当$n$是平方数或两倍的平方数。观察$\sigma(p^a)$在$p$为奇数时和$p = 2$时的情况。
:::

::: exercise exr:arf-convolution-12 {level=2}
按定义计算$(\mu * \tau)(12)$和$(\varphi * \sigma)(12)$。然后用@ex:arf-convolution-examples解释第一个值，并用n=4和n=3时的值检验第二个。
:::

::: exercise exr:arf-amicable {level=2}
泰比特·伊本·库拉在九世纪提出了这个规则。设$k \geq 2$，且设$p = 3 \cdot 2^{k-1} - 1$、$q = 3 \cdot 2^k - 1$和$r = 9 \cdot 2^{2k-1} - 1$均为质数。证明$2^k p q$和$2^k r$构成一对亲和数。求出$k = 2$和$k = 4$对应的数对，并说明该规则在$k = 3$时失效。
:::

::: exercise exr:arf-inverse-completely {level=2}
设$f$为乘法函数。证明$f$是完全乘法函数当且仅当$f^{-1} = \mu f$，即逐点乘积。推得$\lambda$的逆为$\mu^2$。
:::

::: exercise exr:arf-liouville-sum {level=2}
证明当$n$是完全平方数时，$\sum_{d \mid n} \lambda(d)$等于1；否则等于0。
:::

::: exercise exr:arf-tau-bound {level=2}
证明对每个$n \geq 1$都有$\tau(n) < 2\sqrt{n}$。再对每个质数$p$，利用$(a + 1)/p^{a/3}$的界证明$\tau(n) \leq 4 n^{1/3}$。由此推出$\tau(n) > \sqrt{n}$只对有限多个$n$成立。计算机搜索表明，其中最大的一个是 1260。
:::

::: exercise exr:arf-even-perfect-digits {level=3}
设$n$是一个偶完全数。

1. 证明$n$的末位数字是 6 或 8。
2. 证明对$n \neq 6$有$n \equiv 1 \pmod 9$。利用$p$是奇数以及$2^6 \equiv 1 \pmod 9$。
:::

::: exercise exr:arf-mu-floor {level=3}
证明对每个实数$x \geq 1$都有$\sum_{n \leq x} \mu(n) \lfloor x/n \rfloor = 1$。按乘积统计满足$nm \leq x$的数对$(n, m)$。由此推出$\big| \sum_{n \leq x} \mu(n)/n \big| \leq 1$。
:::

::: exercise exr:arf-irreducible {level=3}
设$N_p(n)$为模$p$下次数为$n$的首一不可约多项式的个数，如@sec:arf-mobius所示。

1. 计算$n \leq 6$时的$N_2(n)$以及$N_3(2)$。列出模 3 下次数为 2 的不可约多项式。
2. 证明$n N_p(n) > p^n - 2 p^{n/2}$，并推出：对模$p$，每个次数都有不可约多项式。
3. 证明$n N_p(n)/p^n$趋于 1，因此模$n$的次数为$n$的首一多项式中，大约有 1 个是不可约的。
:::

::: exercise exr:arf-odd-perfect {level=3}
设$n$为一个奇完全数。

1. 证明对每个质数幂都有$\sigma(p^a)/p^a < p/(p - 1)$，并且$\sigma(n)/n < \prod_{p \mid n} p/(p - 1)$。
2. 推导出$n$至少有三个不同的质因数。
3. 设$n$恰好有三个不同质因数$p < q < r$。证明$p = 3$、$q = 5$，且$r$是 7、11 或 13。
:::

::: exercise exr:arf-lambert {level=4 source=mobius1832}
本题沿用莫比乌斯关于级数反演的论文。处理形式幂级数，或处理$(0, 1)$中的实数$x$以及绝对收敛的和。设$f(x) = \sum_{n \geq 1} a_n x^n$，并设
$$
F(x) = \sum_{m \geq 1} f(x^m) .
$$

1. 证明$F(x) = \sum_{N \geq 1} b_N x^N$，其中$b = a * \mathbf{1}$。
2. 证明 $f(x) = \sum_{m \geq 1} \mu(m) \, F(x^m)$。
3. 证明 $\sum_{m \geq 1} x^m/(1 - x^m) = \sum_N \tau(N) x^N$ 和 $\sum_{m \geq 1} \varphi(m) x^m/(1 - x^m) = x/(1 - x)^2$。
4. 证明 $\sum_{m \geq 1} \mu(m) x^m/(1 - x^m) = x$。
:::

::: exercise exr:arf-dirichlet-divisor {level=4 source=hardy2008}
利用N1中的事实：$H(m) = \log m + \gamma + \delta(m)$与$|\delta(m)| \leq 1/m$对整数$m \geq 1$成立。

1. 取@prop:arf-hyperbola和$s = \lfloor \sqrt{x} \rfloor$，证明$D(x) = 2x H(s) - s^2 + E_1$，其中$|E_1| \leq 2s$。
2. 把$s = \sqrt{x} - t$写成$0 \leq t < 1$。利用$|\log(1 - u) + u| \leq u^2$（对$0 \leq u \leq 1/2$）证明$x \geq 4$时$2x \log s = x \log x - 2t\sqrt{x} + E_2$，其中$|E_2| \leq 2t^2$。
3. 推出$x \geq 4$时$|D(x) - x \log x - (2\gamma - 1)x| \leq C\sqrt{x}$，其中$C$为明确的常数。
:::

::: exercise exr:arf-abundant-compute {level=2 compute=true}
编写一个程序，用$\sigma$的筛法（见@alg:arf-sieve）列出小于$10^5$的富数。验证共有 24794 个，其中最小的奇富数是 945，奇数富数有 210 个。然后对$k = 2, \dots, 5$打印小于$10^k$的富数所占的比例。
:::
