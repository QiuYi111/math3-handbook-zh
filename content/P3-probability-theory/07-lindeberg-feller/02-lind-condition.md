---
title: 林德伯格条件
---

正态极限不可能来自单独一项。如果某一行中有一项始终占方差的固定部分，该项的分布仍会留在和中，如同重数组。林德伯格条件要求更多：所有项的极端值合起来只占趋于零的方差份额。

::: definition def:lind-lindeberg (林德伯格条件)
设$(X_{n,k})$为零均值三角阵。对$\varepsilon > 0$，林德伯格和为
$$ L_n(\varepsilon) = \sum_{k=1}^{k_n} \mathbb{E}\big[ X_{n,k}^2 \, \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\} \big] . $$
若对每个$\varepsilon > 0$，都有$L_n(\varepsilon) \to 0$当$n \to \infty$时成立，则称该数组满足**林德伯格条件**。
:::

对数组@eq:lind-sequence-array，$\lvert X_{n,k} \rvert > \varepsilon$ 等价于$\lvert Y_k - \mu_k \rvert > \varepsilon s_n$，而$L_n(\varepsilon)$ 是 P1 中各项@eq:clt-lindeberg 之和。由于$\sum_k \sigma_{n,k}^2 = 1$，和$L_n(\varepsilon)$ 是来自超过$\varepsilon$ 的值的方差部分。它落在$[0, 1]$ 内，且随$\varepsilon$ 增大而减小。

::: algorithm alg:lind-lindeberg (离散分布下的林德伯格和)
已知$Y_1, \ldots, Y_n$的分布（各有有限个取值），计算均值$\mu_k$和总方差$s_n^2$。然后对满足$\lvert y - \mu_k \rvert > \varepsilon s_n$的取值求$\mathbb{P}(Y_k = y)(y - \mu_k)^2$之和，再除以$s_n^2$。

```go file=examples/P3/clt/clt.go region=lindeberg
means := make([]float64, len(laws))
s2 := 0.0
for i, law := range laws {
    for j, x := range law.Values {
        means[i] += law.Probs[j] * x
    }
    for j, x := range law.Values {
        d := x - means[i]
        s2 += law.Probs[j] * d * d
    }
}
cut, tail := eps*math.Sqrt(s2), 0.0
for i, law := range laws {
    for j, x := range law.Values {
        if d := x - means[i]; math.Abs(d) > cut {
            tail += law.Probs[j] * d * d
        }
    }
}
return tail / s2
```
:::

Go 程序把@alg:lind-lindeberg用于四个数组。取$a_k = 1/k$的符号是第五种情形，其中$s_n^2 = \sum_{k \le n} 1/k^2$始终不超过$\pi^2/6$。

| $n$ | 周期，$\varepsilon = 0.5$ | 周期，$\varepsilon = 0.2$ | $a_k = k$，$\varepsilon = 0.1$ | $a_k = 1/k$，$\varepsilon = 0.1$ | 稀有值，$\varepsilon = 0.1$ |
| --- | --- | --- | --- | --- | --- |
| $10$ | $0.6540$ | $0.9229$ | $0.9974$ | $0.9856$ | $1.0000$ |
| $100$ | $0.4659$ | $0.9133$ | $0.8028$ | $0.9247$ | $0.9900$ |
| $1000$ | $0$ | $0.9458$ | $0$ | $0.9196$ | $0.9970$ |
| $10\,000$ | $0$ | $0.9303$ | $0$ | $0.9191$ | $0.9990$ |

这些列的表现有三种。

- 周期：每个中心化项$I_k - 1/k$落在$[-1, 1]$内。只要$\varepsilon s_n \ge 1$，就没有值计入，于是$L_n(\varepsilon) = 0$。对$\varepsilon = 0.5$，只需$s_n \ge 2$；它对$n = 1000$成立，此时$s_n = 2.42$。对$\varepsilon = 0.2$，需要$s_n \ge 5$，所以$H_n - \sum 1/k^2 \ge 25$，而$n$约为$2 \cdot 10^{11}$。条件成立，但见效很慢，因为$s_n$约按$\sqrt{\log n}$增长。
- 取$a_k = k$的符号：项$k$为$\pm k / s_n$，且$s_n^2 = n(n + 1)(2n + 1)/6$。只要$n / s_n \le \varepsilon$，就没有项超过$\varepsilon$。对$\varepsilon = 0.1$，$n \ge 299$成立。
- 取$a_k = 1/k$的符号以及稀有值：条件不成立。对符号，$L_n(0.1)$趋于$\sum_{k \le 7} k^{-2} / (\pi^2/6) = 0.9191$，因为前几项占了大部分方差。对稀有值，$L_n(0.1)$趋于$1$：每个方差是$1$，但它落在取$\pm k$、概率为$1/k^2$的值上，这些值远大于$\varepsilon \sqrt{n}$。

@fig:lind-condition绘制$L_n(\varepsilon)$关于$\varepsilon$的函数图。

::: figure fig:lind-condition {fig=p3-lind-condition width=1.0 panels=2}
林德伯格和$L_n(\varepsilon)$，对$0 < \varepsilon \le 1$。(a) $n = 10^2$、$10^4$和$10^6$的循环数组：$L_n$降到$0$的台阶约在$\varepsilon = 1/s_n$处，并缓慢左移。(b) $n = 10^2$和$10^4$的稀有值，此时$L_n(\varepsilon) = 1 - \lfloor \varepsilon \sqrt{n} \rfloor / n$接近$1$。
:::

另外两个条件更容易验证，并且蕴含林德伯格条件。

::: definition def:lind-lyapunov (李雅普诺夫条件)
一个三角阵满足**李雅普诺夫条件**当且仅当对某个 $\delta > 0$，
$$ \sum_{k=1}^{k_n} \mathbb{E} \lvert X_{n,k} \rvert^{2 + \delta} \to 0 . $$
:::

::: proposition prop:lind-lyapunov-implies (条件的后果)
设$(X_{n,k})$为三角阵。

1. 李雅普诺夫条件蕴含林德伯格条件。
2. 林德伯格条件蕴含费勒条件$\max_k \sigma_{n,k}^2 \to 0$。
3. 若$Y_1, Y_2, \ldots$同分布且具有有限的正方差，则数组@eq:lind-sequence-array满足林德伯格条件。
4. 若$\lvert X_{n,k} \rvert \le c_n$对所有$k$成立，且$c_n \to 0$，则该数组满足林德伯格条件。
:::

::: proof
1. 在事件$\lvert X_{n,k} \rvert > \varepsilon$上，有$X_{n,k}^2 \le \lvert X_{n,k} \rvert^{2+\delta} / \varepsilon^\delta$。因此$L_n(\varepsilon) \le \varepsilon^{-\delta} \sum_k \mathbb{E} \lvert X_{n,k} \rvert^{2 + \delta} \to 0$。

2. 对于每一个$k$和每一个$\varepsilon > 0$，将$\sigma_{n,k}^2$按事件$\lvert X_{n,k} \rvert \le \varepsilon$及其补事件进行分割：
$$ \sigma_{n,k}^2 \le \varepsilon^2 + \mathbb{E}\big[ X_{n,k}^2 \, \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\} \big] \le \varepsilon^2 + L_n(\varepsilon) . $$
所以对每个$\varepsilon > 0$，$\limsup_n \max_k \sigma_{n,k}^2 \le \varepsilon^2$。

3. 设$\mu$和$v > 0$分别为均值和方差。则$s_n^2 = nv$，且
$$ L_n(\varepsilon) = \frac{n}{nv} \mathbb{E}\big[ (Y_1 - \mu)^2 \, \mathbf{1}\{\lvert Y_1 - \mu \rvert > \varepsilon \sqrt{nv}\} \big] . $$
内部的变量逐点趋于$0$，且被可积的$(Y_1 - \mu)^2$所界。由控制收敛定理，$L_n(\varepsilon) \to 0$。

4. 一旦$c_n \le \varepsilon$成立，$L_n(\varepsilon)$中的每一项都是$0$。
:::

第四部分讨论周期和记录，其中$c_n = 1/s_n$。第二部分说明重数组为何失效：它的最大方差为$\frac34$。最常用的是取$\delta = 1$的李雅普诺夫条件：它要求$\sum_k \mathbb{E} \lvert X_{n,k} \rvert^3 \to 0$，同一个和也出现在@sec:lind-berry-esseen的 Berry-Esseen 界中。

::: example ex:lind-lyapunov-signs (加权符号的李雅普诺夫条件)
对取$a_k = k$的符号，$\mathbb{E}\lvert X_{n,k} \rvert^3 = k^3 / s_n^3$。取$\sum_{k \le n} k^3 = n^2 (n + 1)^2 / 4$和$s_n^2 \ge n^3/3$，
$$ \sum_{k=1}^{n} \mathbb{E} \lvert X_{n,k} \rvert^3 \le \frac{n^2 (n + 1)^2 / 4}{(n^3/3)^{3/2}} = \frac{3^{3/2}}{4} \cdot \frac{(n + 1)^2}{n^{5/2}} \to 0 . $$
对于$n = 100$，和为$0.1296$，上界是$0.1325$。
:::

::: check chk:lind-condition
1. 对仅含一项的行，其中$X_{n,1} = Z$是标准正态变量，计算$L_n(\varepsilon)$。该数组满足林德伯格条件吗？$S_n$收敛到正态分布吗？
2. 对循环，证明当$s_n \ge 2$时$L_n(0.5) = 0$，并用一个简短程序找出满足条件的最小$n$。
3. 证明循环数组在$\delta = 2$时满足李雅普诺夫条件。
:::
