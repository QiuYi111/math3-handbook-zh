---
title: 计算平均值与指数
---

计算$A_N f(x)$的程序有三个误差：轨道算错了，求和做了舍入，以及$N$是有限的。第一章用精确轨道处理第一个误差（@alg:mps-exact-orbit）。@sec:bkh-speed表明第三个误差没有一般上界。第二个误差很容易消除。

若和$s$远大于下一项$v$，则$s + v$每次都会丢掉$v$的低位，而且常常丢掉同样的位。补偿求和@alg:erg-average把丢掉的位保存在第二个数$c$中，最后再加回去。

```go file=examples/N16/averages/averages.go region=average
// Average returns the mean of f over the first n points of the orbit of x
// under step. The number c collects the rounding errors of the sum s.
func Average[T any](step func(T) T, f func(T) float64, x T, n int) float64 {
    s, c := 0.0, 0.0
    for i := 0; i < n; i++ {
        v := f(x)
        t := s + v
        if math.Abs(s) >= math.Abs(v) {
            c += (s - t) + v
        } else {
            c += (v - t) + s
        }
        s, x = t, step(x)
    }
    return (s + c) / float64(n)
}
```

在每一点取$f(x) = 0.1$，并取$N = 10^8$。普通求和得到的平均值误差为$-1.9 \cdot 10^{-10}$，补偿求和则得到数值$0.1$，最后一位没有误差。

## 最大 Lyapunov 指数

由@cor:bkh-furstenberg-kesten，遍历乘积的最大指数是$\frac1n \log \lVert M^{(n)}(x) \rVert$对几乎每个$x$的极限。我们不能先把矩阵乘完最后再取对数。对于种子$1$下的@ex:bkh-fibonacci类矩阵，乘积的某一项在第$5432$步就会超过最大浮点数。补救办法是在每一步除以范数，并累加这些除数的对数。

::: algorithm alg:bkh-top-exponent (最大 Lyapunov 指数)
输入：大小为$d \times d$的矩阵$M_1, \dots, M_N$，以及一个矩阵范数。

1. 设$W$为单位矩阵，$s = 0$。
2. 对$n = 1, \dots, N$，用$M_n W$替换$W$，并令$r = \lVert W \rVert$。若$r = 0$，输出$-\infty$并停止。否则，用$s + \log r$替换$s$，并令$W$为$\frac1r W$。
3. 输出 $\frac sN$。
:::

在精确运算中，输出为$\frac1N \log \lVert M_N \cdots M_1 \rVert$。第$n$步后，有$M_n \cdots M_1 = r_1 \cdots r_n W$且$\lVert W \rVert = 1$。所以$\log \lVert M_n \cdots M_1 \rVert = \log r_1 + \dots + \log r_n$。每一步只做一次矩阵乘法；若范数取元素绝对值的最大值，则$W$的元素始终落在$[-1, 1]$内。

```go file=examples/N16/averages/averages.go region=top-exponent
// TopExponent returns (1/n) log |M_n ... M_1| for the matrices that next
// gives one after the other.
func TopExponent(next func() Matrix, n int) float64 {
    w, sum := Matrix{1, 0, 0, 1}, 0.0
    for i := 0; i < n; i++ {
        w = Mul(next(), w)
        r := Norm(w)
        if r == 0 {
            return math.Inf(-1)
        }
        sum += math.Log(r)
        for j := range w {
            w[j] /= r
        }
    }
    return sum / float64(n)
}
```

表格给出了三个种子下随机斐波那契矩阵的输出。用来比较的数是$\lambda = 0.12397\ldots$。

| $N$ | 种子 $1$ | 种子 $2$ | 种子 $3$ |
| --- | --- | --- | --- |
| $10^2$ | $0.14205$ | $0.14498$ | $0.11279$ |
| $10^4$ | $0.12920$ | $0.12064$ | $0.12893$ |
| $10^6$ | $0.12447$ | $0.12402$ | $0.12387$ |

若我们不知道$\lambda$，这样的数有多好？把一段长序列分成若干块，把各块的结果看作独立的测量。这里将$10^5$步一块分成$100$块，种子$1$得到均值$0.12372$，种子$2$得到均值$0.12399$。标准误差分别为$0.000105$和$0.000108$。第一个均值比$\lambda$低$2.5$个标准误差。按正态分布，这样大或更大的偏差大约每$80$次试验出现一次。第二个均值只比$\lambda$高$0.1$个标准误差。所以一次运行定不下第四位数字。

::: pitfall pit:bkh-vector (用向量代替矩阵)
许多程序乘一个向量$v$并计算$\frac1N \log \lVert M^{(N)} v \rVert$。它至多为$\frac1N \log \lVert M^{(N)} \rVert + \frac1N \log \lVert v \rVert$，并且可以一直更小。对行分别为$(2, 0)$、$(0, \frac12)$和$v = (0, 1)$的常数矩阵，结果是$- \log 2$，但$\lambda = \log 2$。在这里，随机起始向量出现这种情况的概率为$0$。
:::

::: check chk:bkh-computing
1. 函数$f$取值$\pm 1$。在其值直接相加时，当$N \le 10^{15}$时会因舍入产生误差吗？
2. 如果所有矩阵都是正交矩阵，且范数取算子范数，@alg:bkh-top-exponent会怎样？
3. 为什么范数的选取不改变输出的极限？
:::
