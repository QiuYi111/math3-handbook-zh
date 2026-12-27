---
title: 运用离散原理进行计算
---

## 矩阵中的符号

在计算机上，算子变成一个矩阵。每一行将某一点的值与其相邻点的值进行比较。所以最大值原理取决于行中的符号。

设$I$为内部网格点的有限集，$J$为边界点的有限集。对网格函数$W \colon I \cup J \to \mathbb{R}$，令$(L_h W)_i = \sum_{j \in I \cup J} m_{ij} W_j$，其中$i \in I$。从$i \in I$到$J$的*链*是序列$i = i_0, i_1, \dots, i_r$，满足$i_0, \dots, i_{r-1} \in I$，且每一步中$i_r \in J$和$m_{i_s i_{s+1}} \ne 0$。

::: proposition prop:emx-discrete (离散最大原理)
假设$m_{ij} \le 0$对$j \ne i$成立，$\sum_j m_{ij} \ge 0$对每个$i \in I$成立，且从每个$i \in I$到$J$都有一条链。

1. 若在$I$上$L_h W \le 0$，则$\max_{I} W \le \max_J W_+$。
2. 对所有$f \colon I \to \mathbb{R}$和$g \colon J \to \mathbb{R}$，存在唯一的$W$，使得$L_h W = f$在$I$上且$W = g$在$J$上。若$f \ge 0$和$g \ge 0$，则$W \ge 0$。
:::

::: proof
*第一部分.* 设$M$为$W$在$I \cup J$上的最大值。若$M \le 0$，或$W = M$在$J$的某点成立，则已证毕。否则对某个$i \in I$有$W_i = M > 0$。由$\sigma_i = \sum_j m_{ij} \ge 0$可知
$$ 0 \ge (L_h W)_i = \sigma_i M + \sum_{j \ne i} |m_{ij}| \, (M - W_j) \ge 0 . $$ {#eq:emx-discrete-contact}
所以每一项都是$0$，且对每个满足$m_{ij} \ne 0$的$j$，都有$W_j = M$。所以从$i$出发的一条链上的所有点都有$W = M$，链的最后一个点也有，它在$J$中。

*第二部分.* 如果$f = 0$且$g = 0$，那么对$W$和$-W$应用第一部分，得到$W = 0$。因此，关于$I$上各值的方阵线性方程组，对任意数据都恰有一个解。如果$f \ge 0$且$g \ge 0$，就对$-W$应用第一部分。
:::

与@prop:plp-five-point中一样，网格上的比较函数在每一点给出阶为$h^2$的误差界。

## 强漂移

对于满足$c \ge 0$的$-u'' + bu' + cu$，对$u'$取中心差分$\frac{1}{2h} ( W_{i+1} - W_{i-1} )$。对角线两旁的系数是
$$ m_{i, i-1} = -\frac{1}{h^2} \Big( 1 + \frac{b h}{2} \Big) , \qquad m_{i, i+1} = -\frac{1}{h^2} \Big( 1 - \frac{b h}{2} \Big) . $$ {#eq:emx-scheme}
两者都至多为$0$，当且仅当$|b| h \le 2$时成立。若$|b| h < 2$，两者都是负数，因此从每一点出发都有一条链。如果步长较大，其中一个为正，此时@prop:emx-discrete不适用。单侧差分可以弥补这一点。当$b > 0$时取$\frac1h ( W_i - W_{i-1} )$，当$b < 0$时取$\frac1h ( W_{i+1} - W_i )$。这就是*迎风*差分：它看向漂移来的那一侧。此时系数为$-\frac{1}{h^2} (1 + b_+ h)$和$-\frac{1}{h^2} (1 + b_- h)$，对每个$h$符号都正确。代价是误差的阶为$h$，而不是$h^2$。

::: algorithm alg:emx-scheme (带有正确符号的方案)
输入：区间个数$n$，函数$b$和$c$，以及一个选择。输出：在$(0, 1)$上、步长$h = \frac1n$时$-u'' + bu' + cu$的矩阵的三条对角线。当$|b| h \le 2$时，$u'$的差分取中心差分；在其他位置，如果需要，则取迎风差分。
:::

```go file=examples/N11/maximum/maximum.go region=scheme
// Tri is a tridiagonal matrix. Row i holds the coefficients of W[i-1], W[i]
// and W[i+1] for the grid points i = 1, ..., n-1. W[0] and W[n] are boundary
// values.
type Tri struct{ Lo, Di, Up []float64 }

// Scheme discretizes -u_xx + b u' + c u on (0, 1) with the step h = 1/n. The
// difference for u' is centered where |b|h <= 2 or upwind is false. Elsewhere
// it is one-sided, against the drift.
func Scheme(n int, b, c func(x float64) float64, upwind bool) Tri {
    h := 1 / float64(n)
    m := Tri{make([]float64, n), make([]float64, n), make([]float64, n)}
    for i := 1; i < n; i++ {
        x := float64(i) * h
        p := b(x) * h
        lo, up := 1+p/2, 1-p/2
        if upwind && math.Abs(p) > 2 {
            lo, up = 1+math.Max(p, 0), 1+math.Max(-p, 0)
        }
        m.Lo[i], m.Up[i] = -lo/(h*h), -up/(h*h)
        m.Di[i] = (lo+up)/(h*h) + c(x)
    }
    return m
}
```

::: example ex:emx-drift (步长起决定作用)
设$-u'' + 40 u' = 0$在$(0, 1)$上，满足$u(0) = 0$和$u(1) = 1$。解$u = \frac{e^{40x} - 1}{e^{40} - 1}$除了右端宽度为$\frac{1}{40}$的一层之外，接近$0$。对中心差分且$b h \ne 2$时，网格函数是$W_i = \frac{r^i - 1}{r^n - 1}$，其中$r = \frac{1 + bh/2}{1 - bh/2}$。当$h = \frac1{10}$时，有$bh = 4$和$r = -3$。数值从$0$的一侧跳到另一侧：$W_8 = 0.1111$和$W_9 = -0.3334$（@fig:emx-discrete），这违反了最大值原理。当$h = \frac{1}{40}$时，有$bh = 1$和$r = 3$。此时$W$递增，靠近端点处为$0.3333$，而那里$u = e^{-1} = 0.3679$。步长$h = \frac1{10}$的迎风差分给出$W_i = \frac{5^i - 1}{5^{10} - 1}$，其中$W_9 = 0.2000$和$u = 0.0183$。它是递增的，但这一层太宽。
:::

::: figure fig:emx-discrete {fig=n11-emx-discrete width=0.95}
$-u'' + 40u' = 0$的解，结合$u(0) = 0$与$u(1) = 1$，是一条平滑的灰色曲线，以及中心差分网格函数的点连成线段，对应$x \ge 0.4$。（a）$h = \frac1{10}$，因此$|b| h = 4 > 2$：符号在点之间交替变化。（b）$h = \frac1{40}$，因此$|b| h = 1 < 2$：数值逐渐增大。
:::

## 网格上的迭代

为了给迭代比较大小，@thm:emx-iteration的证明只用了$-\Delta + K$的极值比较。所以同样的证明在网格上也成立。设$\underline W \le \bar W$是网格函数，对$L_h W = f(W)$分别满足下解和上解的不等式，其中$L_h$是$-u''$的差分格式。那么从$\underline W$出发的迭代递增，从$\bar W$出发的迭代递减，二者都收敛到差分方程的解。

::: algorithm alg:emx-monotone (单调迭代)
输入：函数$f$，一个数$K$，使$f(s) + Ks$在最小值到最大值之间是递增的；一个起始值$u_0$，它是下解或上解；以及迭代步数。输出：$-u_{k+1}'' + K u_{k+1} = f(u_k) + K u_k$的迭代值，边界值为$0$。
:::

```go file=examples/N11/maximum/maximum.go region=monotone
// Monotone returns the iterates of -u_xx + K u = f(u_old) + K u_old on the grid
// i/n in (0, 1) with the boundary values 0. It starts from u and does the
// given number of steps.
func Monotone(f func(s float64) float64, K float64, u []float64, steps int) [][]float64 {
    n := len(u) - 1
    zero := func(float64) float64 { return 0 }
    m := Scheme(n, zero, func(float64) float64 { return K }, true)
    out := [][]float64{u}
    for range steps {
        g := make([]float64, n)
        for i := 1; i < n; i++ {
            g[i] = f(u[i]) + K*u[i]
        }
        u = m.Solve(g, 0, 0)
        out = append(out, u)
    }
    return out
}
```

::: example ex:emx-grid (200个区间的鱼)
对于$-u'' = 20 u (1 - u)$、$K = 20$和$h = \frac{1}{200}$，程序在中间给出这些值。

| $k$ | 0 | 1 | 2 | 4 | 8 |
| --- | --- | --- | --- | --- | --- |
| 来自 $0.1 \sin \pi x$ | 0.1000 | 0.1279 | 0.1618 | 0.2464 | 0.4369 |
| 来自 $1$ | 1.0000 | 0.7886 | 0.7096 | 0.6367 | 0.5975 |

极限在每一列的两个值之间。所以迭代$k$步后，我们知道了一个包含差分方程解的区间。由上面的分析，每迭代一步，误差约变为原来的$0.67$倍，要使误差变为$10^{-6}$，需要$31$步。可以取更大的$K$，但每一步的缩小幅度会变小：当$K = 80$时，步数为$107$。
:::

对于$-u'' - \mu u$在$(0, 1)$上的情形，$-u''$的格式的最小特征值是$\frac{4}{h^2} \sin^2 \frac{\pi h}{2}$，对应的特征向量是$\sin (\pi i h)$。恰好当$\mu$小于这个数时，该格式把正数据变成正的网格函数。当$h = \frac{1}{200}$时，这个数是$9.8694$；而在@ex:emx-threshold中，它曾是$\pi^2 = 9.8696$。

::: check chk:emx-computing
1. 以$h = \frac14$为具有三行五列的矩阵，写出$-u''$在$(0, 1)$上的格式。检验@prop:emx-discrete的假设。
2. 设$b = 100$。中心差分格式要正确表示右端项的符号，需要多少个区间？此时解在层附近是否准确？
3. 在平面上，五点格式在对角线上的值为$\frac{4}{h^2}$，每个相邻点的值为$-\frac{1}{h^2}$。为构成正方形，$J$中的哪些点可以去掉？
:::
