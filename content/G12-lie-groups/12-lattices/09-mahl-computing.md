---
title: 用平面格进行计算
---

本节把本章的两个结果变成程序：基的约化和随机格的选取。当$n = 2$时，约化很容易进行。它看起来像欧几里得算法，只是用向量代替了数。

::: algorithm alg:mahl-reduce (拉格朗日约化)
**输入：**平面中一个格的基$v, w$。**输出：**一个满足$|v| \le |w|$和$|\langle v, w \rangle| \le \frac12|v|^2$的基$v, w$。

1. 若$|w| < |v|$，交换$v$和$w$。
2. 设$m$为最接近$\langle v, w \rangle/|v|^2$的整数，并设$u = w - mv$。
3. 若$|u| \ge |w|$，停止。否则，用$u$替换$w$，然后转到第1步。
:::

算法会停止，因为每轮新的迭代都使数$|v|^2 + |w|^2$变小，而格中长度有界的向量只有有限个。结束时$m = 0$是第2步中的一个可选值，因此输出符合要求。根据@eq:mahl-form-bound中的计算，第一个向量是最短向量。

::: example ex:mahl-reduce (两个约化)
设$v = (7, 1)$和$w = (5, 1)$，所以余体积为$2$。交换它们并做一次减法：基为$(5, 1)$和$(2, 0)$。再次交换。现在$\langle v, w \rangle/|v|^2 = \frac{10}{4}$，且$2$和$3$都是最近整数。取$m = 2$后，基为$(2, 0)$和$(1, 1)$。再交换一次，从$(2, 0)$中减去$(1, 1)$，得到
$$ v = (1, 1) , \qquad w = (1, -1) . $$ {#eq:mahl-reduced}
这两个向量正交。因此这是一个余体积为$2$的正方格，其形状为$\tau = i$。
:::

Go中的循环逐行执行算法。当出现相等的情形时它也会停止，此时$|u| = |w|$。

```go file=examples/G12/lattices/reduce.go region=reduce
func Reduce(v, w Vec) (Vec, Vec) {
    for {
        if Dot(w, w) < Dot(v, v) {
            v, w = w, v
        }
        m := math.Round(Dot(v, w) / Dot(v, v))
        if m == 0 {
            return v, w
        }
        u := Vec{w[0] - m*v[0], w[1] - m*v[1]}
        if Dot(u, u) >= Dot(w, w) { // a tie, |<v, w>| = <v, v>/2
            return v, w
        }
        w = u
    }
}
```

现在我们来选取随机格。由第12.3节，其形状在$\mathcal{F}$上的密度为$\frac3\pi \, dx \, dy/y^2$，且方向均匀。我们先选$x$，再选$y$。计算@eq:mahl-area表明$x$的密度为$\frac3\pi(1 - x^2)^{-1/2}$。所以令$x = \sin s$，其中$s$在$[-\frac\pi6, \frac\pi6]$上均匀分布。固定$x$后，$y$大于$c \ge \sqrt{1 - x^2}$的概率为$\sqrt{1 - x^2}/c$。所以$\sqrt{1 - x^2}/y$在$(0, 1]$上均匀分布。

::: algorithm alg:mahl-sample (平面上的随机格)
**输入：**独立的均匀随机数。**输出：**一个随机格的约化基，其在$X_2$上的分布为$\lambda_1$。

1. 选择$[-\frac\pi6, \frac\pi6]$中的$s$和$(0, 1]$中的$u$。令$x = \sin s$和$y = \sqrt{1 - x^2}/u$。
2. 选择$\theta$在$[0, 2\pi)$中，并令$v = y^{-1/2}(\cos\theta, \sin\theta)$。
3. 设$w = (x + iy)v$，为复数的乘积。返回$v, w$。
:::

```go file=examples/G12/lattices/sample.go region=random
func Random(r *rand.Rand) (Vec, Vec) {
    x := math.Sin((r.Float64() - 0.5) * math.Pi / 3)
    y := math.Sqrt(1-x*x) / (1 - r.Float64())
    sin, cos := math.Sincos(2 * math.Pi * r.Float64())
    a := 1 / math.Sqrt(y)
    return Vec{a * cos, a * sin}, Vec{a * (x*cos - y*sin), a * (x*sin + y*cos)}
}
```

该软件包的测试将$100000$个格子的样本与第12.6节的定理进行比较。面积为$5$的圆盘内和面积为$5$的半月形内，原始点的平均数量应接近$30/\pi^2 = 3.0396$。满足$\ell < \frac12$的格子所占的比例应接近$0.2387$。在所有情况下，差异都必须小于四个标准误差。

第三个任务是沿着轨道$g_t$进行。对于每一个$t$，我们缩减基底$g_t(1, 0)$，$g_t(\alpha, 1)$，并取第一个向量的长度。这就是@fig:mahl-dani的形成过程。当$t$较大时，基底$e^t(1, 0)$，$(e^t\alpha, e^{-t})$包含长且几乎平行的向量，此时相减会丢失有效数字。$e^t\alpha$的舍入误差乘以一个约等于$e^t$的系数。因此，在通常的$16$位数字下，当$\alpha$接近$1$时，长度的误差约为$e^{2t} \cdot 10^{-16}$。对于$t \le 10$，这个误差低于$10^{-7}$，但对于$t = 14$，它约为$10^{-4}$。

::: example ex:mahl-orbit-table ($\frac27$的轨道)
对于$\alpha = \frac27$和$t = 0, 1, 2, 3, 4$，程序给出长度$1$、$0.8594$、$0.9473$、$0.3485$和$0.1282$。最后三个数分别是$7e^{-2}$、$7e^{-3}$和$7e^{-4}$。从$t = 2$起，$\Lambda_\alpha$中的向量$(0, 7)$是最短的。
:::

::: check chk:mahl-computing
1. 约化基底$(4, 1)$、$(7, 2)$。
2. 在@alg:mahl-sample中证明结果$\ell(\Lambda) = y^{-1/2}$，并求出它能取到的最大值。
3. 如何得到一个协体积为$5$的随机格子？
:::
