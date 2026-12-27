---
title: 计算
---

## 网格上的变换

程序在有限多个点上知道 $f$ 的值。最简单的做法是用 $-i \operatorname{sgn}$ 乘以离散傅里叶变换。

::: algorithm alg:hht-fft (通过离散傅里叶变换实现希尔伯特变换)
输入：一个周期 $L$，一个偶数 $n$，以及 $0 \le j < n$ 的值 $f_j = f(-\frac L2 + j \frac Ln)$。

1. 计算这些值的离散傅里叶变换 $c_k$。
2. 放入 $c_0 = c_{n/2} = 0$。将 $c_k$ 乘以 $-i$ 得 $0 < k < \frac n2$，乘以 $i$ 得 $\frac n2 < k < n$。
3. 反变换给出$Hf(-\frac L2 + j \frac Ln)$的近似值。
:::

```go file=examples/N13/hilbert/hilbert.go region=fft
FFT(c, false)
c[0], c[n/2] = 0, 0
for k := 1; k < n/2; k++ {
    c[k] *= -1i
    c[n-k] *= 1i
}
FFT(c, true)
```

该程序计算样本的周期共轭函数。它在周期 $L$ 上的核是 $\frac1L \cot \frac{\pi y}{L}$，代替了 $\frac{1}{\pi y}$（@exr:hht-cotangent）。这里有两个误差。点距 $\frac Ln$ 带来的误差，对光滑的 $f$ 会很快减小。周期带来的误差，网格再细也消不掉。由于 $\cot z = \frac1z - \frac z3 + \cdots$，
$$ \frac1L \cot \frac{\pi y}{L} - \frac{1}{\pi y} \approx - \frac{\pi y}{3 L^2} , \qquad \text{error} \approx - \frac{\pi}{3 L^2} \int (x - y) f(y) \, dy $$ {#eq:hht-period-error}
如果 $f$ 集中在 $0$ 附近，且 $|x|$ 远小于 $L$，那么在 $\pm \frac L2$ 附近，周期函数必须从尾部 $\frac{1}{\pi x} \int f$ 过渡到它的负值。因此那里的误差约为 $\frac{2}{\pi L} \int f$。误差只以 $\frac1L$ 的速度减小，因为 $Hf$ 只以 $\frac1x$ 的速度衰减。

::: example ex:hht-fft (一个函数的误差)
对于$f(x) = \frac{1}{1 + x^2}$我们与$\frac{x}{1 + x^2}$进行比较。所有行中点之间的距离是$\frac{L}{n} = 0.0244$。

| $L$ | $n$ | $\lvert x \rvert \le 10$的最大误差 | $\frac{\pi^2}{3 L^2} \cdot 10$ | 网格上的最大误差 | $\frac2L$ |
|---|---|---|---|---|---|
| $100$ | $4096$ | $0.00327$ | $0.00329$ | $0.020$ | $0.020$ |
| $200$ | $8192$ | $0.00082$ | $0.00082$ | $0.010$ | $0.010$ |
| $400$ | $16384$ | $0.00020$ | $0.00021$ | $0.005$ | $0.005$ |

这些估计值可以解释两列误差。
:::

## 等值线

@thm:hht-stein-weiss 的证明说明了集合 $\{ |H 1_E| > \alpha \}$ 在哪里，这里 $E$ 是有限个区间的并集。函数 $H 1_E = \frac1\pi \log |R|$ 在相邻两端点之间是单调的，因为 $R$ 在那里单调且没有零点。在每个 $a_i$ 处它趋近于 $-\infty$，在每个 $b_i$ 处趋近于 $\infty$。因此每个端点附近都有集合的一个区间，二分法可以找到它的端点。

::: algorithm alg:hht-level-set (区间并集的水平集)
输入：$a_1 < b_1 < a_2 < \dots < b_n$ 和 $\alpha > 0$。令 $D = |E| \coth \frac{\pi \alpha}{2}$。

1. 设端点依次为 $p_1 < \dots < p_{2n}$，并令 $p_0 = a_1 - D$，$p_{2n+1} = b_n + D$。
2. 对每个 $j$，若 $p_j$ 是某个 $a_i$，令 $\lambda = -\alpha$；若 $p_j$ 是某个 $b_i$，令 $\lambda = \alpha$。
3. 用二分法求 $H 1_E = \lambda$ 在 $(p_{j-1}, p_j)$ 和 $(p_j, p_{j+1})$ 中的根。它们就是 $p_j$ 周围区间的两个端点。
:::

```go file=examples/N13/hilbert/hilbert.go region=levelset
pts := []float64{}
for _, i := range e {
    pts = append(pts, i.A, i.B)
}
far := e.Length() / math.Tanh(math.Pi*alpha/2)
set := make(Union, len(pts))
for j, p := range pts {
    level := alpha // at a right end point
    if j%2 == 0 {
        level = -alpha // at a left end point
    }
    left, right := pts[0]-far, pts[len(pts)-1]+far
    if j > 0 {
        left = pts[j-1]
    }
    if j < len(pts)-1 {
        right = pts[j+1]
    }
    set[j] = Interval{e.root(p, left, level), e.root(p, right, level)}
}
```

外面的端点界是对的：对 $x \ge b_n + D$，每个差 $x - b_i$ 至少是 $D$。由不等式 $1 + t \le e^t$ 得 $R(x) \le \exp \big( \sum \frac{b_i - a_i}{x - b_i} \big) \le \exp \big( \tanh \frac{\pi \alpha}{2} \big) \le e^{\pi \alpha / 2} < e^{\pi \alpha}$。左边由镜像对称得到同样结果。

::: example ex:hht-level-set (三个区间)
对 $E = [0, 0.25] \cup [0.5, 0.75] \cup [2, 2.5]$（测度为 $1$）和 $\alpha = \frac12$，程序找到的区间为
$$ (-0.1387, 0.0734), \ (0.2306, 0.2709), \ (0.4636, 0.5322), \ (0.7028, 0.8167), \ (1.9126, 2.0666), \ (2.3945, 2.6749) . $$
它们的总长度是 $0.86907$，和一个区间时一样。对二十个由至多七个区间组成的随机并集，以及 $\alpha = 0.1, 0.5, 1, 2$，测度与 @eq:hht-stein-weiss 一致，误差不超过 $10^{-9}$。在 $E$ 内部和外部的部分都与 @ex:hht-law 一致。
:::

::: check chk:hht-computing
1. 函数$f$的积分是$0$，且集中在$0$附近。周期边缘处的误差如何变化？
2. 在 @alg:hht-level-set 中，当区间长度等于舍入误差时，二分法停止。对于大的 $\alpha$，$E$ 的哪些端点是危险的？
:::
