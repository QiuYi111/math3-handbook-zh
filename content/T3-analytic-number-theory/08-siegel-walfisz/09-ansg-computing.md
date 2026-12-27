---
title: 计算
---

## 由类数求所有 L 值

类数公式将值$L(1, \chi_D)$转化为三元组的个数，一次计算即可得到所有判别式不超过某个上界的三元组。

::: algorithm alg:ansg-class-number (类数与在 1 处的值)
**输入：** 一个有界的 $X \ge 3$。

1. 设$h(n) = 0$等于$0 \le n \le X$。
2. 对所有满足 $a \ge 1$ 和 $n = 4ac - b^2 \le X$ 的整数 $0 \le b \le a \le c$：
   | 若$0 < b < a < c$，把$2$加到$h(n)$上，分别对满足$b$以及$-b$的形式各加一次。
   | 否则，把$1$加到$h(n)$上。
3. 对于每个基本判别式 $D = -n$，计算 $L(1, \chi_D) = \frac{2 \pi h(n)}{w \sqrt n}$，当 $w = 6$ 时为 $D = -3$，当 $w = 4$ 时为 $D = -4$，否则为 $w = 2$。

**输出：** 所有基本判别式对应的 $h(D)$ 和 $L(1, \chi_D)$，以及 $-X \le D < 0$。
:::

```go file=examples/T3/siegel/classnumber.go region=classnumbers
h := make([]int32, X+1)
for a := 1; 3*a*a <= X; a++ {
    for b := 0; b <= a; b++ {
        for c := a; 4*a*c-b*b <= X; c++ {
            if 0 < b && b < a && a < c {
                h[4*a*c-b*b] += 2 // the forms with b and with -b
            } else {
                h[4*a*c-b*b]++
            }
        }
    }
}
return h
```

循环大约需要 $X^{3/2}$ 步。当 $X = 10^6$ 时，共有 $303\,968$ 个基本判别式。在文件夹 `examples` 中运行命令 `go test -v ./T3/siegel -args -long`，可处理完整的列表。这大约需要 $10$ 秒的处理器时间。常规测试只算到 $X = 10^5$。

在$-163$之后，第一个更小的值是$L(1, \chi_{-85507}) = 0.2364$，对应$h = 22$。到$10^6$为止的最小值是$L(1, \chi_{-991027}) = 0.1988$，对应$h = 63$。@fig:ansg-l-one展示了小的$|D|$。

::: figure fig:ansg-l-one {fig=t3-ansg-l-one width=0.95}
基本判别式的值$L(1, \chi_D)$，其中$|D| \le 1000$：负判别式$D < 0$在左，正判别式$D > 0$在右。圆圈标出每侧的最小值，分别位于$D = -163$和$D = 437$。
:::

在$-991027$处的值仍大于$\frac{1}{2 \log \log |D|}$。西格尔定理只说明，当$|D|$很大时，值可以小得多，例如达到$e^{-\sqrt{\log |D|}}$。图@exr:ansg-compute考察了这一规模。类数$1, 2, 3, 4, 5$最后一次出现在列表中的位置依次是$D = -163$、$-427$、$-907$、$-1555$和$-2683$。

## 计数表示

::: algorithm alg:ansg-representations (质数加无平方因子数)
**输入：** 一个整数 $n \ge 3$。

1. 把所有$m \le n$标为无平方因子数。对每个满足$d^2 \le n$的$d \ge 2$，取消所有$d^2$的倍数的标记。
2. 设$R = 0$。对每个素数$p < n$，若$n - p$还有标记，就把$1$加到$R$上。

**输出：** $R(n)$，即把$n$写成一个质数加一个无平方因子数的方法数。
:::

```go file=examples/T3/siegel/representations.go region=representations
free, count := PowerFree(n, k), 0
progressions.EachPrime(n-1, func(p int) {
    if free[n-p] {
        count++
    }
})
return count
```

这里$k = 2$。取$k = 3$时，程序计算不含立方因子的数，如@exr:ansg-cubefree。

## 定理范围内的误差

对于$A = 2$及给定的$x$，我们考虑所有$q \le \log^2 x$以及所有与$q$互素的类，寻找$\big| \psi(x; q, a) - \frac{x}{\varphi(q)} \big|$的最大值。

| $x$ | 最大的$q$ | 最大误差 | 所在的$q$和$a$ | $\sqrt x$ | $x e^{-\sqrt{\log x}}$ |
|---|---|---|---|---|---|
| $10^3$ | $47$ | $20.2$ | $34$, $33$ | $31.6$ | $72.2$ |
| $10^4$ | $84$ | $63.0$ | $16$, $5$ | $100$ | $480.8$ |
| $10^5$ | $132$ | $186.8$ | $53$, $29$ | $316.2$ | $3360.5$ |
| $10^6$ | $190$ | $726.9$ | $34$, $13$ | $1000$ | $24308.7$ |

最大误差始终低于 $\sqrt x$。最后一列的形状与定理中的界相同，只是用 $1$ 代替了很小的常数 $\kappa$。所以定理比我们看到的情况弱得多。它的价值在于对范围内所有 $x$ 和所有 $q$ 都成立，不需要任何假设。

::: check chk:ansg-computing
1. 按照@alg:ansg-class-number计算$X = 8$。哪些三元组$(a, b, c)$会出现？它们对应哪些类数？
2. 为何程序的第一个循环在$3a^2 \le X$处停止？
3. $-991027$的类数是$63$。如果$L(1, \chi_D)$等于$1$，它的类数大约是多少？
:::
