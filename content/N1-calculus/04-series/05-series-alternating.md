---
title: 交错级数
---

调和级数发散。把每第二项改变符号，看看它的部分和。
$$ 1 - \frac12 + \frac13 - \frac14 + \frac15 - \cdots . $$
它们是$s_1 = 1$，$s_2 = 0.5$，$s_3 = 0.833$，$s_4 = 0.583$，$s_5 = 0.783$，$s_6 = 0.617$。每一步都往反方向走，而且每一步都比前一步短，因为各项$1/n$在减小。所以和在一个逐渐收窄的范围内来回摆动，如@fig:ser-alternating-zigzag所示。奇数和往下走，偶数和往上走，而且每个偶数和都小于每个奇数和。它们越来越接近一个数，这个数就是$\ln 2 \approx 0.6931$（第16章证明了这一点）。

::: figure fig:ser-alternating-zigzag {fig=n1-alternating-zigzag width=1}
$1 - \tfrac12 + \tfrac13 - \cdots$的部分和$s_n$，其中$n \le 16$。奇数和（实心点）下降，偶数和（空心点）上升，和$L = \ln 2$（虚线；第16章）位于任意两个相邻的部分和之间。括号表示$|L - s_6| \le a_7 = \tfrac17$。
:::

形式为$\sum_{n=1}^\infty (-1)^{n+1} a_n = a_1 - a_2 + a_3 - \cdots$且对所有$n$都有$a_n \ge 0$的级数称为**交错级数**。它的各项每一步都改变符号。

::: theorem thm:alternating-series-test (交错级数判别法)
设$(a_n)$是递减数列，且满足$a_n \to 0$。那么交错级数$\sum_{n=1}^\infty (-1)^{n+1} a_n$收敛。它的和$L$位于任意两个相邻部分和之间，并且
$$ |L - s_n| \le a_{n+1} \quad\text{for every } n \ge 1 . $$ {#eq:ser-alternating-bound}
:::

::: proof
看偶数项部分和。因为$s_{2k+2} = s_{2k} + (a_{2k+1} - a_{2k+2})$且$a_{2k+1} \ge a_{2k+2}$，它们递增。奇数项部分和满足$s_{2k+1} = s_{2k-1} - (a_{2k} - a_{2k+1})$，所以递减。又有$s_{2k} = s_{2k-1} - a_{2k} \le s_{2k-1}$。因此对所有$k$，
$$ s_2 \le s_4 \le \dots \le s_{2k} \le s_{2k+1} \le \dots \le s_3 \le s_1 . $$
偶数项部分和递增，且以$s_1$为上界，所以由@thm:monotone-convergence可知它有极限$L_e$。奇数项部分和递减，且以$s_2$为下界，所以它有极限$L_o$。因为$s_{2k+1} - s_{2k} = a_{2k+1} \to 0$，得到$L_o = L_e$；记它为$L$。如果一个数列的偶数项和奇数项都趋于同一极限$L$，那么这个数列就趋于$L$，因为对给定的$\varepsilon$，可以取两个指标中较大的一个$N$。所以该级数收敛于$L$。

偶数项部分和递增到$L$，奇数项部分和递减到$L$，所以对每个$k$都有$s_{2k} \le L \le s_{2k+1}$和$s_{2k+2} \le L \le s_{2k+1}$。因此对每个$n$，$L$都位于$s_n$和$s_{n+1}$之间，并且$|L - s_n| \le |s_{n+1} - s_n| = a_{n+1}$。
:::

::: lean thm:alternating-series-test
:::

界@eq:ser-alternating-bound是这个定理中最实用的部分：前$n$项之后的误差至多等于第一个没加进去的项。另外，$L - s_n$的符号和第一个没加进去的项相同，即$(-1)^{n} a_{n+1}$。

::: example ex:ser-alternating (交错级数及其误差)
1. $1 - \frac12 + \frac13 - \cdots$由判别法收敛。要使误差不超过$10^{-3}$，需要$a_{n+1} = \frac{1}{n + 1} \le 10^{-3}$，所以要取$n = 999$项。
2. $1 - \frac14 + \frac19 - \frac1{16} + \cdots$由判别法收敛；这里连绝对值级数$\sum 1/n^2$也收敛。要使误差不超过$10^{-6}$，需要$\frac{1}{(n+1)^2} \le 10^{-6}$，所以$n = 999$。它的和是$\pi^2/12$。
3. $\sum (-1)^{n+1} \frac{1}{\sqrt n}$收敛，尽管$\sum \frac{1}{\sqrt n}$发散。
4. $1 - \frac{1}{3!} + \frac{1}{5!} - \cdots$收敛得很快：四项的误差就至多为$\frac{1}{9!} < 3 \times 10^{-6}$。在第16章，这个和是$\sin 1 \approx 0.841471$。
:::

## 用终止规则的程序

这个界给出了一条终止规则。不断加上符号交替的项，直到下一项不超过容差；这时部分和与和的误差就小于容差。Go 函数`AlternatingSum`就是这样做的。

```go file=examples/N1/series/series.go region=alternating
sign := 1.0
for n = 1; ; n++ {
    s += sign * a(n)
    sign = -sign
    if bound = a(n + 1); bound <= tol {
        return s, bound, n
    }
}
```

对于交错调和级数，它返回这些值。真实误差约为这个界的一半，因为$L$位于最后一步的中间附近。

| 容差 | $n$ | 部分和$s_n$ | 界$a_{n+1}$ | 真实误差$\lvert \ln 2 - s_n \rvert$ |
|---|---|---|---|---|
| $10^{-1}$ | 9 | 0.745635 | $1.0 \times 10^{-1}$ | $5.2 \times 10^{-2}$ |
| $10^{-2}$ | 99 | 0.698172 | $1.0 \times 10^{-2}$ | $5.0 \times 10^{-3}$ |
| $10^{-3}$ | 999 | 0.693647 | $1.0 \times 10^{-3}$ | $5.0 \times 10^{-4}$ |
| $10^{-4}$ | 9999 | 0.693197 | $1.0 \times 10^{-4}$ | $5.0 \times 10^{-5}$ |

每多一位小数，需要的项数就是原来的十倍。把它和@ex:ser-e-digits中用14项算出$e$十位小数相比：各项像$1/n$那样缩小的级数收敛得慢，像$1/n!$那样缩小的级数收敛得快。

::: example ex:ser-alternating-not-decreasing (交替但不递减的项)
设各项为$1, -1, \tfrac12, -\tfrac14, \tfrac13, -\tfrac19, \tfrac14, -\tfrac1{16}, \dots$，于是正项是$\tfrac1k$，负项是$-\tfrac1{k^2}$。符号交替，各项趋于0，但它们的绝对值不减小。前$2k$项的部分和是
$$ \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - \Bigl(1 + \frac14 + \dots + \frac1{k^2}\Bigr) \ge \Bigl(1 + \frac12 + \dots + \frac1k\Bigr) - 2 , $$
它趋于$\infty$。所以级数发散。判别法要求各项递减。
:::

::: pitfall pit:ser-alternating-check-decrease
在使用@thm:alternating-series-test之前，要检查两个条件：$a_n \to 0$和$a_n \ge a_{n+1}$。由@prop:ser-tail可知，各项从某一项起递减就够了，但这时误差界也只从那一项起成立。界$|L - s_n| \le a_{n+1}$也需要递减性；没有递减性，它可能不成立。
:::

::: check chk:ser-alternating
1. $\sum (-1)^{n+1} \frac{n}{n^2 + 1}$收敛吗？各项递减吗？
2. 要使用$1 - \frac12 + \frac13 - \cdots$使误差至多为$5 \times 10^{-3}$，这个界要求取多少项？这时$s_n$在$\ln 2$的上方还是下方？
3. $\sum (-1)^n \frac{n + 1}{n}$是一个交错级数吗？它收敛吗？
:::
