---
title: 不同分布律的项之和
---

随机排列的循环可以写成若干独立项之和，而这些项的分布律各不相同。本节证明这一点，然后建立一般框架：一个三角阵列，每一行由独立的项组成，对应一个$n$。

## 循环与记录

排列$\pi$是对$[n] = \{1, \ldots, n\}$的一个排列，它把$[n]$分解成若干个循环（@def:cycle-decomposition）。令$K_n$为均匀随机排列的循环个数。由@def:stirling-first可知，在$n!$个排列中恰好有$c(n, k)$个排列具有$k$个循环，所以$\mathbb{P}(K_n = k) = c(n, k)/n!$。对于$n = 10$，Go 程序给出
$$ c(10, 1), \ldots, c(10, 10) = 362880, \ 1026576, \ 1172700, \ 723680, \ 269325, \ 63273, \ 9450, \ 870, \ 45, \ 1 , $$
其总和为$3\,628\,800 = 10!$。最可能的循环个数是$3$，其概率为$1172700/10! = 0.3232$。

::: proposition prop:lind-cycles (循环数可以写成指示变量之和。)
设$I_1, \ldots, I_n$相互独立，且满足$\mathbb{P}(I_k = 1) = 1/k = 1 - \mathbb{P}(I_k = 0)$。那么$K_n$的分布律与$I_1 + \cdots + I_n$相同。特别地
$$ \mathbb{E} K_n = H_n = \sum_{k=1}^{n} \frac1k , \qquad \operatorname{Var} K_n = s_n^2 = \sum_{k=1}^{n} \frac1k \Big(1 - \frac1k\Big) = H_n - \sum_{k=1}^{n} \frac{1}{k^2} . $$
:::

::: proof
$K_n$的生成函数是$\sum_k \mathbb{P}(K_n = k) x^k = \frac{1}{n!} \sum_k c(n, k) x^k$。由@prop:ptn-rising-expansion可知，它等于
$$ \frac{x (x + 1) \cdots (x + n - 1)}{n!} = \prod_{k=1}^{n} \frac{x + k - 1}{k} = \prod_{k=1}^{n} \Big( 1 - \frac1k + \frac1k x \Big) . $$
因子$1 - 1/k + x/k$是$I_k$的生成函数。由@thm:pgf-sum-independent可知，乘积是$I_1 + \cdots + I_n$的生成函数。在$\{0, \ldots, n\}$上，生成多项式相同的两个分布律具有相同的概率，因此这两个分布律相同。均值与方差在独立项上相加。
:::

@ex:clt-records中的记录个数与$K_n$同分布，因为第$k$个位置成为记录值的概率是$1/k$，并且与其他位置相互独立。Go 程序还统计了开头部分$20\,000$次洗牌中的记录个数，它们的平均值为$7.5049$，接近$H_{1000} = 7.4855$。

表格给出了由@alg:lind-cycles计算出的精确均值和标准差。

| $n$ | $10$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- | --- |
| $H_n$ | $2.9290$ | $5.1874$ | $7.4855$ | $9.7876$ |
| $s_n$ | $1.1744$ | $1.8848$ | $2.4169$ | $2.8536$ |

二者分别像$\log n$和$\sqrt{\log n}$那样增长，因为$H_n = \log n + 0.5772 + O(1/n)$和$\sum 1/k^2 \to \pi^2/6$。方差无限增大，这使正态极限成为可能，但方差增长得很慢。

::: algorithm alg:lind-cycles (指示变量之和的精确分布律)
给定$n$，从空和的分布律$p = (1)$开始。对$k = 1, \ldots, n$，按上标从大到小，把$p_j$替换为$(1 - q) p_j + q p_{j-1}$并加上$q = 1/k$。返回$p_0, \ldots, p_n$，即$I_1 + \cdots + I_n$的分布律。

```go file=examples/P3/clt/clt.go region=cycles
p := make([]float64, n+1)
p[0] = 1
for k := 1; k <= n; k++ {
    q := 1 / float64(k)
    for j := k; j >= 1; j-- {
        p[j] = (1-q)*p[j] + q*p[j-1]
    }
    p[0] *= 1 - q
}
return p
```
:::

循环执行了$O(n^2)$次操作。

## 三角数组

标准化的循环个数是$(K_n - H_n)/s_n = \sum_k (I_k - 1/k)/s_n$。它的各项通过$s_n$依赖于$n$。因此，正确的框架是：每个$n$对应一行新的项。

::: definition def:lind-array (三角阵列)
一个**三角阵列**是一族随机变量$X_{n,k}$，其中$n \ge 1$且$1 \le k \le k_n$，使得对每个$n$，行$X_{n,1}, \ldots, X_{n,k_n}$中的随机变量都相互独立，并且
$$ \mathbb{E} X_{n,k} = 0 , \qquad \sigma_{n,k}^2 = \mathbb{E} X_{n,k}^2 < \infty , \qquad \sum_{k=1}^{k_n} \sigma_{n,k}^2 = 1 . $$
行和为$S_n = X_{n,1} + \cdots + X_{n,k_n}$，均值为$0$，方差为$1$。
:::

不同行的项不必独立，它们也可以定义在不同的概率空间上，因为只有每个$S_n$的分布律才起作用。通常的情形是：一个相互独立的随机变量序列$Y_1, Y_2, \ldots$，其均值依次为$\mu_k$，方差依次为$v_k$，就给出这样的阵列
$$ X_{n,k} = \frac{Y_k - \mu_k}{s_n} , \qquad s_n^2 = \sum_{k=1}^{n} v_k , \qquad k_n = n . $$ {#eq:lind-sequence-array}
本章的数组如下。

1. 循环数：$Y_k = I_k$，其中$\mu_k = 1/k$，$v_k = (1/k)(1 - 1/k)$。
2. 加权符号：$Y_k = a_k \varepsilon_k$，符号$\varepsilon_k = \pm 1$各以等概率取正负，权重为实数$a_k$，因此 $\mu_k = 0$、 $v_k = a_k^2$。
3. 一个占主导的项：第$n$行有$n$个等概率正负号，各乘以$1/(2\sqrt{n})$，它们的方差合计为$\frac14$；另有一个等概率正负号乘以$\sqrt{3}/2$，其方差为$\frac34$。
4. 稀有大值：$Y_k = \pm k$各以概率$1/(2k^2)$出现，否则为$Y_k = 0$。每个$Y_k$的均值为$0$，方差为$1$，因此$s_n = \sqrt{n}$。

数组3不符合形式@eq:lind-sequence-array：其第$n$行有$n + 1$项，且小项随着$n$的增大而减小。@fig:lind-array比较了这些数组。

::: figure fig:lind-array {fig=p3-lind-array width=1.0 panels=2}
(a) $(K_n - H_n)/s_n$ 的分布函数，对$n = 10$ 与$n = 1000$（步长）画图，并与$\Phi$（虚线）对照。(b) 对周期、取 $a_k = k$ 的符号以及含一个重项的数组，最大占比 $\max_k \sigma_{n,k}^2$ 随$\log_{10} n$ 的变化。只有最后一种不趋于 $0$。
:::

::: example ex:lind-shares (方差的最大占比)
对周期，$v_1 = 0$，因此最大值 $v_k$ 为 $v_2 = \frac14$，最大占比为 $1/(4 s_n^2)$。对$n = 10$和$0.043$，该占比分别为 $0.181$ 和 $n = 1000$，并随 $1/(4 \log n)$ 趋于 $0$。对有 $a_k = k$ 的符号，最大占比为 $n^2 / \sum_k k^2 = 6n/((n + 1)(2n + 1))$，接近 $3/n$。对重数组，每个 $n$ 的最大占比都是 $\frac34$。对稀有值，每个占比都是 $1/n$。
:::

::: check chk:lind-arrays
1. 用@prop:lind-cycles计算$\mathbb{P}(K_3 = k)$在$k = 1, 2, 3$时的值，并通过列出$[3]$的$6$种排列来核对。
2. 把$n = 3$的循环数组写成@eq:lind-sequence-array的形式。哪一项是$0$？
3. 在数组 4 中，证明$\operatorname{Var} Y_k = 1$，并证明$\mathbb{P}(Y_k \ne 0 \text{ for some } k > m) \le 1/m$。
:::
