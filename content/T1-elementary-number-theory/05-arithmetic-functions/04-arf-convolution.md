---
title: 狄利克雷卷积
---

@sec:arf-multiplicative按除数的求和具有共同的形式：每个除数$d$都与它在$n$中的互补除数$n/d$配对。本节把这种形式写成一个函数的乘积。

::: definition def:arf-convolution (狄利克雷卷积)
两个数论函数$f$和$g$的狄利克雷卷积是另一个数论函数
$$
(f * g)(n) = \sum_{d \mid n} f(d) \, g(n/d) = \sum_{de = n} f(d) \, g(e) ,
$$
其中第二个求和遍历正整数对 $(d, e)$ 且满足 $de = n$。
:::

这个乘积$f * g$是$f$和$g$的**狄利克雷卷积**，也叫狄利克雷乘积。满足$de = n$的数对$(d, e)$是第一象限中双曲线$xy = n$上的格点，如@fig:arf-convolution所示。这样的数对有$\tau(n)$个。

::: figure fig:arf-convolution {fig=t1-arf-convolution width=0.5}
六对数对$(d, e)$都满足$de = 12$，位于双曲线$xy = 12$上。值$(f * g)(12)$就是把$f(d) g(e)$在这些点上求和。
:::

::: example ex:arf-convolution-examples (旧函数作为乘积)
利用$f * \mathbf{1}(n) = \sum_{d \mid n} f(d)$，@sec:arf-functions中的函数变成乘积形式：
$$
\tau = \mathbf{1} * \mathbf{1}, \qquad \sigma = \mathrm{id} * \mathbf{1}, \qquad \sigma_k = \mathrm{id}_k * \mathbf{1}, \qquad \mathrm{id} = \varphi * \mathbf{1} .
$$
这里$\mathrm{id}_k(n) = n^k$，最后一个恒等式是@thm:ord-sum-phi。另外，对每个$f$都有$f * \varepsilon = f$，因为只有数对$(n, 1)$满足$\varepsilon(e) \neq 0$。
:::

::: proposition prop:arf-convolution-rules (乘积的法则)
对于算术函数 $f$、$g$ 和 $h$：

1. $f * g = g * f$;
2. $(f * g) * h = f * (g * h)$;
3. $f * \varepsilon = f$;
4. $f * (g + h) = f * g + f * h$.
:::

::: proof
@def:arf-convolution的第一个和式在数对$(d, e)$的两个因数中是对称的，由此得到第1部分。对于第2部分，两边在$n$处都等于
$$
\sum_{abc = n} f(a) \, g(b) \, h(c) ,
$$
三元正整数组的乘积为$n$之和。左侧按$d = ab$分组；右侧按$e = bc$分组。第3部分在@ex:arf-convolution-examples中，第4部分由每一项中的分配律得出。
:::

因此，关于$+$和$*$的数论函数构成一个以$\varepsilon$为单位元的交换环。接下来的问题是，哪些函数在这个环中有逆元。

::: theorem thm:arf-convolution-group (狄利克雷逆)
算术函数$f$有狄利克雷逆，也就是一个满足$f * g = \varepsilon$的函数$g$；该逆存在当且仅当$f(1) \neq 0$。逆是唯一的，它由$g(1) = 1/f(1)$给出；当$n > 1$时，由下一段给出。
$$
g(n) = -\frac{1}{f(1)} \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) .
$$
:::

::: proof
若$f * g = \varepsilon$，则$f(1) g(1) = \varepsilon(1) = 1$，所以$f(1) \neq 0$。反过来，设$f(1) \neq 0$。方程$(f * g)(n) = \varepsilon(n)$即
$$
f(1) \, g(n) + \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) = \varepsilon(n) .
$$
当$n = 1$时，它给出$g(1) = 1/f(1)$。当$n > 1$时，和式中只有$n/d < n$这样的数处的$g$不为零，因此定理的公式依次定义了$g(n)$在$n = 2, 3, \dots$上的值，而且这是唯一的选择。因此$g$存在且唯一。
:::

记逆元为$f^{-1}$。由@prop:arf-convolution-rules，$f(1) \neq 0$成立的函数在$*$下构成阿贝尔群。$f(1) = 1$成立的函数构成一个子群，积性函数也构成一个子群。

::: proposition prop:arf-convolution-multiplicative (乘法函数的乘积)
如果$f$和$g$是积性函数，那么$f * g$和$f^{-1}$也是积性函数。
:::

::: proof
设$h = f * g$。则$h(1) = 1$。设$\gcd(m, n) = 1$。根据@lem:arf-divisor-split，$mn$的因数$d$恰好各出现一次地写成乘积$d_1 d_2$，其中$d_1 \mid m$且$d_2 \mid n$，于是$mn/d = (m/d_1)(n/d_2)$也是互质因数的乘积。因此
$$
h(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) \, g(m/d_1) \, g(n/d_2) = h(m) \, h(n) .
$$
对于逆函数，设$k$是乘法函数，在每个素数幂处取值为$k(p^a) = f^{-1}(p^a)$。则$f * k$由第一部分可知是乘法函数。在素数幂处，其值仅使用$f$和$k$在相同素数的幂次上的值，其中$k$与$f^{-1}$一致。因此$f * k$在所有素数幂处与$\varepsilon$一致。两者均为乘法函数，故$f * k = \varepsilon$，且由唯一性得$k = f^{-1}$。
:::

这个命题包含@thm:arf-multiplicative-sum，也就是$g = \mathbf{1}$的情形。它还提供了一种快速检验恒等式的方法：两个乘性函数只要在素数幂处的值相同，它们就相等。

## 计算乘积与逆

要在$1, \dots, N$上列出$f * g$的值，遍历所有满足$de \leq N$的$(d, e)$，再把$f(d) g(e)$加到$de$对应的项上。求逆则按@thm:arf-convolution-group的证明：依次算出$g(1), g(2), \dots$，再把每个新算出的值加到需要它的各项和中。

::: algorithm alg:arf-convolution (狄利克雷乘积与狄利克雷逆)
1. 给定$1, \dots, N$上的$f$和$g$；对所有$m$设$h(m) = 0$
2. 对$d = 1, \dots, N$，并对$e = 1, \dots, \lfloor N/d \rfloor$
3. | 将$f(d) \, g(e)$加到$h(de)$上
4. 返回 $h = f * g$
5. 求逆：对所有$m$设$s(m) = 0$，并设$g(1) = 1/f(1)$
6. 对于$e = 1, \dots, N$
7. | 若 $e > 1$，则置 $g(e) = -s(e)/f(1)$
8. | 对$d = 2, \dots, \lfloor N/e \rfloor$，加上$f(d) \, g(e)$到$s(de)$
:::

第7步运行时，$s(e)$已经包含了$\sum f(d) g(e/d)$关于$e$的除数$d > 1$的信息，因为每个满足$e/d < e$的$g(e/d)$都已在此之前算好。满足$de \leq N$的数对$(d, e)$共有$\sum_{d \leq N} \lfloor N/d \rfloor$个，由@sec:arf-averages可知约为$N \log N$。程序包`arith`实现了这两部分，它的测试检查了$\mu * \mathbf{1} = \varepsilon$、$\varphi * \mathbf{1} = \mathrm{id}$和$\mathrm{id} * \mathbf{1} = \sigma$，直到$10^5$。

```go file=examples/T1/arith/conv.go region=conv
    for d := 1; d <= n; d++ {
        for e := 1; d*e <= n; e++ {
            h[d*e] += f[d] * g[e]
        }
    }
```

::: check chk:arf-convolution
1. 计算$(\mathrm{id} * \mathrm{id})(12)$，并证明$\mathrm{id} * \mathrm{id} = \mathrm{id} \cdot \tau$，其中右边是逐点乘积。
2. 求$\mathbf{1}$在$n = 1, \dots, 6$处的狄利克雷逆，使用公式@thm:arf-convolution-group。
3. 证明当仅$f$是乘性的时，$f * g$不必是乘性的。
:::
