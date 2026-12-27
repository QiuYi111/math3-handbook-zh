---
title: 计算
---

由$2^{nm}$个数字组成的表代表立方体$[0, 2^m)^n$上的函数，该函数在每个单位立方体上为常数，并在$0$外为 0。对单位立方体编号，使每个二进立方体都对应连续的一段编号。在直线上，这就是通常的顺序。在平面上，编号的各位依次来自$x_1$和$x_2$：一个正方形的四个子方块就是它的四个四分之一块，依次排列。因此，一个程序适用于所有$n$，每个立方体有$B = 2^n$个子立方体。用前缀和可在一步内算出一段编号上的平均值。

::: algorithm alg:hcz-decomposition (表的 Calderón-Zygmund 分解)
1. 输入：数字 $a_0, \dots, a_{N-1}$，其中 $N = B^m$，以及 $\alpha > 0$
2. 当$|a_0|, \dots, |a_{N-1}|$的平均值高于$\alpha$时，向表中添加$(B - 1) N$个零，并将$N$替换为$BN$
3. 令$g = a$，从包含全部$N$个数字的立方体开始
4. 对一个立方体：如果$|a_j|$在其中的平均值高于$\alpha$，则它是停止立方体，并对其中每个$j$，令$g_j$为$a$在该立方体上的平均值。否则，如果它有多个数字，就对其每个子立方体执行第 4 步
5. 返回$g$和停止立方体；$b = a - g$
:::

需要第 2 步，是因为停止立方体可能比表的立方体更大。步数至多是最后一个$N$的常数倍。

```go file=examples/N13/singular/singular.go region=decompose
F, S := sums(a)
for F[len(a)] > alpha*float64(len(a)) {
    a = append(a[:len(a):len(a)], make([]float64, (kids-1)*len(a))...)
    F, S = sums(a)
}
g = append(g, a...)
var cut func(lo, size int)
cut = func(lo, size int) {
    hi, n := lo+size, float64(size)
    if F[hi]-F[lo] > alpha*n {
        for j := lo; j < hi; j++ {
            g[j] = (S[hi] - S[lo]) / n
        }
        stop = append(stop, Run{lo, size})
    } else if size > 1 {
        for q := lo; q < hi; q += size / kids {
            cut(q, size/kids)
        }
    }
}
cut(0, len(a))
```

对于二阶导数，我们在环面上研究在$x_1$和$x_2$方向周期为$1$的函数。在环面上，当$k \ne 0$时，$R_j$将系数$\hat f(k)$乘以$-i k_j / |k|$，当$k = 0$时则乘以$0$。若$f = \Delta u$，则$f$的平均值为$0$，并且$\partial_i \partial_j u = -R_i R_j f$成立，如@eq:hcz-second-derivatives所示。

::: algorithm alg:hcz-riesz (环面上的里斯变换)
1. 输入：在$0 \le p, q < N$处的值$f(\frac pN, \frac qN)$，其中$N = 2^m$，以及$j \in \{1, 2\}$
2. 计算离散傅里叶变换$F(k)$，其中$k_1, k_2 \in \{-\frac N2, \dots, \frac N2 - 1\}$
3. 对$k \ne 0$，将$F(k)$替换为$-i \frac{k_j}{|k|} F(k)$；并将$F(0)$替换为$0$
4. 返回逆变换
:::

```go file=examples/N13/singular/singular.go region=riesz
return Multiply(f, n, func(k1, k2 float64) complex128 {
    if k1 == 0 && k2 == 0 {
        return 0
    }
    k := [2]float64{k1, k2}
    return complex(0, -k[j-1]/math.Hypot(k1, k2))
})
```

用快速变换，这需要$O(N^2 \log N)$步。对于频率低于$\frac N2$的三角多项式，它是精确的。对于平均值为$0$的$f$，测试确认$R_1^2 f + R_2^2 f = -f$精确到$12$位有效数字。@exr:hcz-compute用该程序比较$\partial_1 \partial_2 u$和$\Delta u$在$L^p$中的范数。

::: check chk:hcz-computing
1. 将@alg:hcz-decomposition应用于直线上满足$\alpha = \frac32$的表$3, -1, 0, 0$。
2. 对于表$1$，在$N = 1$、$B = 4$和$\alpha = \frac18$下，它找到哪些立方体？
3. 环面上哪个函数是 $f(x) = \cos 2\pi (3 x_1 + 4 x_2)$ 的 $R_1 f$？
:::
