---
title: 计算ζ函数
---

本节说明如何用已证明的误差和少量工作计算$\zeta$，并找出前十个零点。

## 选取N和K

::: algorithm alg:anzf-euler-maclaurin (带误差界的ζ函数)
**输入：** 复数$s \neq 1$和整数$N \ge 1$、$K \ge 0$，满足$\sigma > -2K - 1$。

1. 对$n = 1, \dots, N - 1$累加$n^{-s}$。
2. 将$\frac{N^{1 - s}}{s - 1}$与$\frac12 N^{-s}$相加。
3. 设 $c_1 = \frac{s}{2} N^{-s - 1}$。对于 $k = 1, \dots, K$，加上 $B_{2k} c_k$，并设 $c_{k + 1} = \frac{(s + 2k - 1)(s + 2k)}{(2k + 1)(2k + 2) N^2} \, c_k$。
4. 设 $E = \frac{|s + 2K + 1|}{\sigma + 2K + 1} \, |B_{2K + 2} \, c_{K + 1}|$。

**输出：** 用 @thm:anzf-zeta-em 得到的和及其误差的界 $E$。
:::

在该程序中，`Power(n, s)`是$n^{-s}$。

```go file=examples/T3/zeta/zeta.go region=em
x := float64(N)
for n := 1; n < N; n++ {
    value += Power(float64(n), s)
}
p := Power(x, s)
value += p*complex(x, 0)/(s-1) + p/2
c := p * s / complex(2*x, 0) // the term of index k without its Bernoulli number, here for k = 1
for k := 1; k <= K; k++ {
    value += complex(Bernoulli(2*k), 0) * c
    a := s + complex(float64(2*k-1), 0)
    c *= a * (a + 1) / complex(x*x*float64((2*k+1)*(2*k+2)), 0)
}
m := float64(2*K + 1)
next := math.Abs(Bernoulli(2*K+2)) * cmplx.Abs(c)
bound = next * cmplx.Abs(s+complex(m, 0)) / (real(s) + m)
return value, bound
```

计算量约为$N + K$步。表中给出最小的$N$，使$\frac12 + 100i$处的误差界不超过$10^{-10}$。

| $K$ | $1$ | $2$ | $3$ | $5$ | $10$ | $15$ | $20$ | $30$ |
|---|---|---|---|---|---|---|---|---|
| 最小$N$ | $14831$ | $1125$ | $347$ | $115$ | $45$ | $33$ | $28$ | $24$ |

经过若干项后，$T_k$带来的增益就小了，因为$N$不能低于约$\frac{|t|}{2\pi} = 16$。好的经验是取$K$，使它介于$10$和$20$之间，并把$N$取得略大于$\frac{|t|}{2}$。这$N$项每项还带有舍入误差，在普通算术中约为$10^{-16}$，而上面的误差界没有计入它。当$\sigma < 0$时，各项很大，此时用@eq:anzf-factor并取值为$1 - s$更好。

## 前十个零点

函数$Z$是实数且连续的，且$|Z(t)| = |\zeta(\frac12 + it)|$。因此，$Z$的每一次符号变化都是$\zeta$在临界线（@fig:anzf-hardy-z）上的零点。

::: figure fig:anzf-hardy-z {fig=t3-anzf-hardy-z width=0.95}
$0 \le t \le 50$上的Hardy函数$Z(t)$，其中$Z(0) = \zeta(\frac12) = -1.46$。十个点是它的零点，每个零点处函数都变号。
:::

::: algorithm alg:anzf-sign-changes (临界线上的零点)
**输入：**数$0 \le a < b$和步长$h > 0$。

1. 在$a, a + h, a + 2h, \dots, b$处计算$Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$。由@alg:anzf-euler-maclaurin求$\zeta$，由@thm:anzf-stirling求$\vartheta$。
2. 在每一小步中，如果$Z$变号，就把区间对半分。保留变号的那一半，直到区间足够短。

**输出：**在每个符号发生变化的区间中给出一个零点。同一区间内的两个零点会被漏掉。
:::

取$h = 0.05$，在$[0, 50]$上运行算法，找到十个零点：
$$ \begin{array}{ccccc} 14.134725 & 21.022040 & 25.010858 & 30.424876 & 32.935062 \\ 37.586178 & 40.918719 & 43.327073 & 48.005151 & 49.773832 \end{array} $$
这些数字的证明很短。每个数字左右两侧相距$5 \cdot 10^{-7}$的两个点上，$Z$的值符号相反。取$N = 40$和$K = 10$时，误差的界小于这些值，程序会验证这一点。所以每个数字到小数点后六位都是正确的。由@prop:anzf-no-low-zero，$14$以下没有其他零点。这十个是$50$以内的全部零点，这需要计数，将在第7.3节给出。

## 黎曼-西格尔公式

对每个值，欧拉-麦克劳林公式大约需要$|t|$步，在$t = 10^{12}$处这太多了。有一个公式大约只需$\sqrt{t}$步。设$t > 0$、$m = \lfloor \sqrt{t/2\pi} \rfloor$、$p = \sqrt{t/2\pi} - m$。则
$$ Z(t) = 2 \sum_{n \le m} \frac{\cos(\vartheta(t) - t \log n)}{\sqrt n} + (-1)^{m - 1} \Big( \frac{t}{2\pi} \Big)^{-1/4} \, \frac{\cos\big( 2\pi (p^2 - p - \frac1{16}) \big)}{\cos 2\pi p} + O(t^{-3/4}) . $$ {#eq:anzf-riemann-siegel}
我们不加证明地陈述它 [@titchmarsh1986, 第4章], [@edwards1974, 第7章]。西格尔在黎曼的论文中发现了它，并于1932年发表 [@siegel1932]。表格比较了和、带修正项的和与真实值。

| $t$ | 项数 | 和 | 加上修正 | $Z(t)$ |
|---|---|---|---|---|
| $100$ | $3$ | $2.23945$ | $2.68941$ | $2.69270$ |
| $3000$ | $21$ | $3.42545$ | $3.55975$ | $3.55969$ |

在$t = 100$处，三个余弦项给出的$Z$误差在$0.004$以内，而第一种方法要达到同样的误差约需$20$项。在$t = 10^{12}$处，该和式有$398942$项。零点的大型计算使用这个公式。误差$O(t^{-3/4})$若不含其常数，则证明不了任何一位数字，所以高度小时第一种方法更好。

::: check chk:anzf-computing
1. 你想要$\zeta(\frac12 + 2000i)$精确到十位数字。你会先试哪些$N$和$K$？
2. 该程序在区间内未发现$Z$的符号变化。这是否证明$\zeta$在该区间内没有零点？
3. @eq:anzf-riemann-siegel的和在$t = 1000$处有多少项？
:::
