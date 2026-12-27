---
title: 维纳级数
---

先固定终点。对于 $[0, 1]$ 上的布朗运动 $B$，变量 $\xi_0 = B_1$ 是正态的，且 $B_t - t B_1$ 的起点和终点均为 $0$。这样的路径是两端固定的弦，我们将其按正弦 $\sin(k \pi t)$ 展开。现在反过来：从独立的系数出发，证明其和是布朗运动。

::: theorem thm:bmc-wiener-series (维纳级数) {lean="none: uniform convergence of the random series needs a chaining bound, which is not in Lean yet"}
设 $\xi_0, \xi_1, \xi_2, \ldots$ 是独立的 $N(0, 1)$ 变量。几乎必然地，级数
$$ B_t = \xi_0 t + \sqrt2 \sum_{k=1}^{\infty} \xi_k \, \frac{\sin(k \pi t)}{k \pi} $$ {#eq:bmc-wiener-series}
在 $t \in [0, 1]$ 上一致收敛。它的和（在收敛失败的所有 $t$ 处令 $B_t = 0$）是 $[0, 1]$ 上的布朗运动，且每条路径都连续。
:::

和 @eq:bmc-wiener-series 称为**维纳级数**。它的系数大小为 $1/k$，且 $\sum 1/k = \infty$。所以 M 判别法不适用，证明必须用到各项是随机的、会相互抵消。

::: lemma lem:bmc-sine-complete (正弦函数能“看见”每个连续函数) {lean="none: the proof needs that the sine system is complete, by odd extension from the Fourier basis on AddCircle, which is not in Lean yet"}
设$f$在$[0, 1]$上连续，且$f(0) = f(1) = 0$。若$\int_0^1 f(t) \sin(k \pi t) \, dt = 0$对所有$k \ge 1$成立，则$f = 0$。
:::

::: proof
把 $f$ 先延拓为 $[-1, 1]$ 上的奇函数，再以周期 $2$ 延拓到 $\mathbb{R}$。所得函数连续，因为 $f(0) = f(1) = 0$。由假设，它在 $[-1, 1]$ 上与每个 $\sin(k \pi t)$ 正交；又因为它是奇函数，所以也与常数和每个 $\cos(k \pi t)$ 正交。因此对每个周期为 $2$ 的三角多项式 $p$，有 $\int_{-1}^1 f p \, dt = 0$。由 @cor:sw-trigonometric 取 $\theta = \pi t$，存在这样的实函数 $p_n$，使 $p_n \to f$ 一致成立。故 $\int_{-1}^1 f^2 \, dt = \lim_n \int_{-1}^1 f p_n \, dt = 0$，从而 $f = 0$。
:::

::: lemma lem:bmc-sine-covariance (协方差的正弦级数)
对于$s, t \in [0, 1]$，
$$ st + 2 \sum_{k=1}^\infty \frac{\sin(k \pi s) \sin(k \pi t)}{k^2 \pi^2} = \min(s, t) . $$ {#eq:bmc-sine-covariance}
:::

::: proof
固定 $s$，令 $g(t) = \min(s, t) - st$。它连续，且 $g(0) = g(1) = 0$；在 $[0, s]$ 上斜率为 $1 - s$，在 $[s, 1]$ 上斜率为 $-s$。对两段分别分部积分。来自 $g$ 在 $s$ 处的项相消，并且
$$ \int_0^1 g(t) \sin(k \pi t) \, dt = \frac{1}{k \pi} \int_0^1 g'(t) \cos(k \pi t) \, dt = \frac{(1 - s) \sin(k \pi s) + s \sin(k \pi s)}{k^2 \pi^2} = \frac{\sin(k \pi s)}{k^2 \pi^2} . $$
级数 $h(t) = 2 \sum_k \sin(k \pi s) \sin(k \pi t) / (k \pi)^2$ 由 M 判别法一致收敛，所以 $h$ 连续，且 $h(0) = h(1) = 0$。可以逐项积分。由于 $\int_0^1 \sin(j \pi t) \sin(k \pi t) \, dt$ 在 $j = k$ 时为 $\frac12$，其他情况为 $0$，所以 $h$ 与 $g$ 对正弦函数的积分相同。由 @lem:bmc-sine-complete 得 $g = h$。
:::

::: lean lem:bmc-sine-covariance
:::

::: proof (@thm:bmc-wiener-series的证明)
*第1步：分块。* 对满足 $2^n \le m < 2^{n+1}$ 的 $m$，令
$$ P_{n,m}(t) = \sqrt2 \sum_{k = 2^n}^{m} \xi_k \, \frac{\sin(k \pi t)}{k \pi} , \qquad \lVert P_{n,m} \rVert = \sup_{0 \le t \le 1} \lvert P_{n,m}(t) \rvert . $$
级数 @eq:bmc-wiener-series 的每个部分和都是若干整块 $P_{n, 2^{n+1} - 1}$ 与一个 $P_{n,m}$ 之和。所以只需证明几乎必然地
$$ \sum_{n=0}^\infty \; \max_{2^n \le m < 2^{n+1}} \lVert P_{n,m} \rVert < \infty . $$ {#eq:bmc-blocks}
则部分和构成一个一致的柯西序列，其极限是连续的。

*第2步：网格上的最大值。* 令 $G_n = \{j 4^{-n} : 0 \le j \le 4^n\}$。变量 $P_{n,m}(t)$ 服从正态分布，均值为 $0$，方差为
$$ 2 \sum_{k=2^n}^m \frac{\sin^2(k \pi t)}{k^2 \pi^2} \le 2 \cdot 2^n \cdot \frac{1}{4^n \pi^2} \le \frac{2^{-n}}{4} . $$
所以 $P_{n,m}(t) = \sigma Z$，其中 $Z$ 是标准正态分布，且 $\sigma \le 2^{-n/2}/2$。对于 $x \ge 1$，高斯尾界（@prop:brown-gaussian-tail）给出 $\mathbb{P}(\lvert Z \rvert \ge x) \le e^{-x^2/2}$。取水平 $2^{-n/4}$，有 $x \ge 2 \cdot 2^{n/4}$，故 $\mathbb{P}(\lvert P_{n,m}(t) \rvert \ge 2^{-n/4}) \le e^{-2 \cdot 2^{n/2}}$。共有 $2^n$ 个 $m$ 的取值和 $4^n + 1$ 个网格点，所以
$$ \mathbb{P}\Big( \max_m \max_{t \in G_n} \lvert P_{n,m}(t) \rvert \ge 2^{-n/4} \Big) \le 2^n (4^n + 1) \, e^{-2 \cdot 2^{n/2}} . $$ {#eq:bmc-block-tail}
这些数的和有限。由第一博雷尔–康特利引理（@thm:borel-cantelli-first），几乎必然地，当 $n$ 充分大时，式 @eq:bmc-block-tail 中的最大值小于 $2^{-n/4}$。

*步骤3：网格点之间。* $P_{n,m}$ 的导数是 $\sqrt2 \sum_k \xi_k \cos(k \pi t)$。因此，对所有 $m$ 和 $t$，有 $\lvert P_{n,m}' \rvert \le R_n = \sqrt2 \sum_{k = 2^n}^{2^{n+1} - 1} \lvert \xi_k \rvert$。每个 $t$ 都含有一个网格点，与之相距不超过 $4^{-n}$，因此
$$ \max_m \lVert P_{n,m} \rVert \le \max_m \max_{t \in G_n} \lvert P_{n,m}(t) \rvert + 4^{-n} R_n . $$
由于 $\mathbb{E} \lvert \xi_k \rvert \le 1$，$\mathbb{E}[4^{-n} R_n] \le \sqrt2 \cdot 2^{-n}$。所以 $\sum_n 4^{-n} R_n$具有有限的期望，并且几乎必然有限。结合步骤2，这证明了 @eq:bmc-blocks。

*第4步：分布律。* 级数的部分和 $S_n$ 一致收敛的集合是一个事件，因为连续函数在 $t$ 上的上确界等于它在有理数 $t$ 上的上确界。因此 $B_t$ 是随机变量。令 $t_1, \ldots, t_l \in [0, 1]$ 且 $a_1, \ldots, a_l \in \mathbb{R}$。变量 $\sum_i a_i S_n(t_i)$ 服从正态分布或为常数，均值为 $0$，并且根据 @lem:bmc-sine-covariance，其方差趋于 $v = \sum_{i,j} a_i a_j \min(t_i, t_j)$。所以它在 $u$ 处的特征函数趋于 $e^{-v u^2/2}$。该变量本身几乎必然收敛到 $\sum_i a_i B_{t_i}$，因此它具有分布律 $N(0, v)$。根据 @prop:lind-gaussian-linear，向量 $(B_{t_1}, \ldots, B_{t_l})$ 是高斯向量，并且其协方差为 $\min(t_i, t_j)$。
:::

这个证明没有用到任何关于布朗运动存在性的定理。因此，这是在 $[0, 1]$ 上的第三种构造。把相互独立的副本依次相接，就得到了 $[0, \infty)$ 上的运动，与 P3 中一样。

第二步是块的极大不等式。一个块的方差为 $2^{-n}$ 的量级，而高斯尾部足够小，可以同时支付所有网格点和所有部分和的代价。@fig:bmc-wiener-series 显示了三个部分和。

::: figure fig:bmc-wiener-series {fig=p4-bmc-wiener-series width=1.0 panels=3}
用单个模拟序列 $\xi_0, \xi_1, \ldots$ 作 Wiener 级数的部分和，numpy 种子为 $6$，正弦项分别取到 (a) $k = 4$、(b) $k = 16$ 和 (c) $k = 256$。图 (a) 和 (b) 中的灰色路径是 (c) 中各项之和。前面的项决定了大致的形状，后面的项则补充细节。
:::

::: algorithm alg:bmc-wiener (用快速正弦变换计算部分和) {lean="none: this library has not stated the discrete Fourier transform of the algorithm yet"}
在时刻 $j/m$ 处的部分和是一个长度为 $2m$ 的离散傅里叶变换的虚部，因为 $\sin(k \pi j / m) = \operatorname{Im} e^{2 \pi i j k / (2m)}$。对于带有 $k \ge 2m$ 的项，使用 $k - 2m$，因为这两个正弦函数在这些时刻的取值都相同。所以，在 $m$ 个时刻上有 $n$ 个项时，约需 $n + m \log m$ 次运算，而不是 $n m$ 次。包中的函数 `fourier` 就是通常的递归变换。

```go file=examples/P4/brownian/brownian.go region=wiener
// WienerPath returns the partial sum of Wiener's series with the coefficients
// xi[0], ..., xi[n] at the times t = j/m, where n = len(xi)-1 and m is a power
// of 2. At these times the sines of k and k + 2m agree, so one Fourier
// transform of length 2m gives all the sums.
func WienerPath(xi []float64, m int) []float64 {
    a := make([]complex128, 2*m)
    for k := 1; k < len(xi); k++ {
        a[k%(2*m)] += complex(math.Sqrt2*xi[k]/(float64(k)*math.Pi), 0)
    }
    a = fourier(a)
    b := make([]float64, m+1)
    for j := range b {
        b[j] = xi[0]*float64(j)/float64(m) + imag(a[j])
    }
    return b
}
```
:::

::: example ex:bmc-half-variance (尚未求出的方差)
部分和含$n$个正弦项，在时间$t$时的方差为$t^2 + 2 \sum_{k \le n} \sin^2(k \pi t)/(k \pi)^2$。在$t = \frac12$处仅存在奇数$k$项，方差为$\frac14 + 2 \sum_{k \le n, \, k \text{ odd}} \frac{1}{k^2 \pi^2}$。极限是$\operatorname{Var} B_{1/2} = \frac12$。对于$n = 1$、$4$、$16$和$256$，其值分别为$0.4526$、$0.4752$、$0.4937$和$0.4996$。当$n$较大时，缺失部分约为$1 / (n \pi^2)$。在超过$10^5$条路径中，每条路径含$16$个正弦项，从种子$3$出发，程序得到$0.4961$。
:::

系数可以从路径中读出。若给定 $B$，则 $\xi_0 = B_1$ 且 $\xi_k = \sqrt2 \, k \pi \int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$，而 @exr:bmc-coefficients 表明这些量是相互独立的 $N(0, 1)$ 变量。因此，几乎必然地，每个 $[0, 1]$ 上的布朗运动都是它自身的维纳级数之和。本卷第9章求得布朗桥的协方差 $\min(s, t) - st$ 的特征函数为正弦函数。

@fig:bmc-three-constructions比较了三种构造方法。在每种构造中，有限阶段都是具有有限个正态变量的随机曲线。

::: figure fig:bmc-three-constructions {fig=p4-bmc-three-constructions width=1.0 panels=3}
三种构造，各在粗、细两个阶段，numpy 种子分别为 $11$、$12$ 和 $13$。(a) Lévy 中点构造，水平为 $3$ 和 $12$。(b) 路径在水平 $3$ 和 $12$ 的二进时刻处的取值，第 10.4 节将其推广到所有时刻。(c) Wiener 级数，分别取 $8$ 和 $4096$ 个正弦项。
:::

该程序对每种构造各测试 $10^5$ 条路径，均从种子 $1$ 出发。时间 $\frac1{16}$ 上步长的均方值除以 $\frac1{16}$ 后，网格游走为 $0.9998$，Lévy 中点为 $1.0002$，取 $1023$ 个正弦项的级数为 $0.9963$。最后一个值略低，因为 $k = 1023$ 之后的正弦项被省略了。

::: check chk:bmc-wiener-series
1. 为何M检验不能证明@thm:bmc-wiener-series中的均匀收敛？
2. 写出在 $t = 1$ 处取 $n$ 个正弦项的部分和的方差。哪一项给出了这个方差？
3. 把 $s = t = \frac12$ 代入 @eq:bmc-sine-covariance。你得到关于奇数的哪个和式？
:::
