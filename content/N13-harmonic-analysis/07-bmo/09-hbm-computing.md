---
title: 计算
---

## 表格的半范数

本节中维数为$1$，$n$是单元个数。程序从$n = 2^m$个相等单元上的平均值得知$[0, 1)$上的函数。因此它看到具有这些值的分段常数函数$f_m$。

::: algorithm alg:hbm-seminorm (表格的二进半范数)
$f_0, \dots, f_{n-1}$的平均值在$f$中，按$n = 2^m$个相等的$[0, 1)$计算。

1. 对于尺寸 $s = 2, 4, \dots, n$，将单元格划分为 $\frac ns$ 个由 $s$ 个邻居组成的块。
2. 一个块的平均值等于其两个半部分平均值之和的一半。这两个半部分的大小已知为 $\frac s2$。
3. 在块上对各$|f_i - \text{mean}|$求和，再除以$s$。结果是这些数中的最大值。
:::

```go file=examples/N13/bmo/bmo.go region=seminorm
best := 0.0
mean := append([]float64(nil), f...)
for size := 2; size <= n; size *= 2 {
    for i := 0; i < n/size; i++ {
        mean[i] = (mean[2*i] + mean[2*i+1]) / 2
        sum := 0.0
        for _, v := range f[i*size : (i+1)*size] {
            sum += math.Abs(v - mean[i])
        }
        best = math.Max(best, sum/float64(size))
    }
}
return best
```

成本是$O(n \log n)$。结果是$f_m$在$\mathcal{D}([0, 1))$上的精确半范数$A_m$（不计舍入误差）。每个$f_m$的值都是$f_{m+1}$的值的平均，而取这样的平均值不会增大块上的平均振荡。所以$A_m \le A_{m+1}$。由于$f_m \to f$在$L^1(0, 1)$中，极限是$f$的数值$A$。对于$f = \log x$和$n = 4096$，程序找到的$\frac2e$的误差低于$10^{-8}$。

任何有限表格都无法表明$f$属于BMO，并且程序只能看到二进区间。对于直线上的$\log |x|$，它遗漏了第7.2节中的值$0.9306$。

@thm:hbm-john-nirenberg的测试使用哈尔函数的随机和。在$12$步中的每一步，区间的两半分别平移$c$和$-c$，其中$c \in [-1, 1]$是随机的。对于$50$个这样的表格，程序计算$A_m$以及满足$|f_m - f_Q| > \alpha$的单元格所占的比例，其中$\alpha = 0.1, 0.2, \dots$最大取到$40 A_m$。所有比例都低于界限@eq:hbm-john-nirenberg。

## 一个乘积的三个部分

对于周期为$1$的函数，我们使用@alg:hlp-pieces中的各个片段。共有$m$个片段$\Delta_0 f, \dots, \Delta_{m-1} f$，再加上平均值$f_Q$，记作$Q = [0, 1)$。平均值代替了所有满足$j < 0$的片段，所以$\Delta_{<j-2} f = f_Q + \sum_{k \le j-3} \Delta_k f$。

::: algorithm alg:hbm-paraproduct (乘积的三个部分)
$b$和$f$在$n = 2^m$个等间距点上的取值。

1. 用@alg:hlp-pieces计算$b$和$f$的平均值与各个片段。
2. 在每个点处遍历$j = 0, \dots, m - 1$，并保留和$\Delta_{<j-2} b$与$\Delta_{<j-2} f$。
3. 将$\Delta_j b \cdot \Delta_{<j-2} f$加到$\Pi_b f$上，将$\Delta_j f \cdot \Delta_{<j-2} b$加到$\Pi_f b$上。
4. 对满足$|j - k| \le 2$的$\Delta_j b \cdot \Delta_k f$求和，加到$R(b, f)$上。再把两个平均值之积也加到$R(b, f)$上。
:::

$b$的每个平均值或片段与$f$的每个平均值或片段的乘积，恰好落在一个部分中。因此，三个部分相加等于$bf$，而该检验在$n = 4096$时的误差至多为$10^{-12}$。

::: example ex:hbm-three-parts (哪一部分较大？)
设$b(x) = -\log |2 \sin \pi x|$，它在$0$附近的行为类似$\log \frac{1}{|x|}$。设$f = (2h)^{-1/2}$在到整数的距离小于$h$的点上，在其他点处$f = 0$，因此$\lVert f \rVert_2 = 1$。对于$n = 2^{14}$个点，$L^2(0, 1)$中的范数为

| $h$ | $\lVert bf \rVert_2$ | $\lVert \Pi_b f \rVert_2$ | $\lVert R(b, f) \rVert_2$ | $\lVert \Pi_f b \rVert_2$ |
|---|---|---|---|---|
| $2^{-2}$ | $1.14$ | $0.75$ | $0.60$ | $0.07$ |
| $2^{-4}$ | $2.18$ | $0.63$ | $1.79$ | $0.36$ |
| $2^{-6}$ | $3.46$ | $0.59$ | $2.42$ | $1.26$ |
| $2^{-8}$ | $4.80$ | $0.56$ | $2.61$ | $2.46$ |

$bf$的范数按$\log \frac1h$的速度增长，因为$f$所在的范围内$b$就是这么大。$\Pi_b f$的范数不增长，$R(b, f)$的范数则趋于平稳。增长出现在$\Pi_f b = \sum_k \Delta_k f \cdot \Delta_{<k-2} b$，这是唯一需要$b$有界的那一部分。
:::

::: check chk:hbm-computing
1. 手算表$0, 0, 0, 1$在@alg:hbm-seminorm中的结果。
2. 设$f(x) = x^{-1/2}$在$(0, 1)$上。当$m \to \infty$时，$A_m$的行为如何？
3. 在@alg:hbm-paraproduct的三个部分中，$b$的平均值出现在哪一部分？
:::
