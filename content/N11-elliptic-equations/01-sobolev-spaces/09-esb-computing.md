---
title: 用能量计算
---

## 在圆盘内的调和函数的能量

设 $B$ 为单位圆盘，设 $g \in L^2(\partial B)$ 的傅里叶级数为
$$ g(\theta) = \frac{a_0}{2} + \sum_{k=1}^\infty (a_k \cos k\theta + b_k \sin k\theta) . $$
它的调和延拓是 $u(r, \theta) = \frac{a_0}{2} + \sum_{k=1}^\infty r^k (a_k \cos k\theta + b_k \sin k\theta)$。我们可以从系数判断 $g$ 是否为迹。

::: proposition prop:esb-disc-energy (圆上的轨迹)
存在满足 $Tv = g$ 的函数 $v \in H^1(B)$，当且仅当
$$ E(g) = \pi \sum_{k=1}^\infty k \, (a_k^2 + b_k^2) < \infty . $$ {#eq:esb-disc-energy}
这时，调和延拓 $u$ 属于 $H^1(B)$，满足 $Tu = g$ 和 $\int_B |\nabla u|^2 \, dx = E(g)$，并且对所有满足 $Tv = g$ 的 $v \in H^1(B)$，都有 $\int_B |\nabla v|^2 \, dx \ge E(g)$。
:::

::: proof
*充分性.* 设 $u_N$ 为满足 $k \le N$ 的那些项之和。这些项在 $L^2(B)$ 中彼此正交，它们的梯度也彼此正交。由 @ex:pne-disc，$u_N - u_M$ 的能量为 $\pi \sum_{M < k \le N} k (a_k^2 + b_k^2)$，而它的平方积分不超过同一个数。所以若 $E(g) < \infty$，$u_N$ 构成 $H^1(B)$ 中的柯西序列。极限为 $u$，能量为 $E(g)$。$u_N$ 的迹是 $g$ 的部分和，所以 $Tu = g$。

*必要性，以及最小值.* 设 $v \in H^1(B)$，满足 $Tv = g$。先设 $v$ 是 $\bar B$ 上的 $C^1$ 类函数。@eq:pne-fourier-bound 的证明用到了正弦的贝塞尔不等式。连同余弦一起，它给出
$$ \int_B |\nabla v|^2 \, dx \ge \pi \sum_{k=1}^M k \, (a_k^2 + b_k^2) $$
对每个 $M$。对一般的 $v$，取 $v_j \to v$ 在 $H^1(B)$ 中收敛，使得每个 $v_j$ 都是 $\bar B$ 上的 $C^1$ 类函数。由 @thm:esb-trace，迹在 $L^2(\partial B)$ 中收敛，所以系数也收敛，不等式对 $v$ 成立。令 $M \to \infty$。
:::

在N8的语言中，这个条件表示为$g \in H^{1/2}(\mathbb{T})$（@def:ltwo-sobolev）。这是N9的狄利克雷原理，适用于特定的函数类：它不需要光滑的边界数据，且明确指出哪些数据是被允许的。

::: example ex:esb-three-data (三个边界函数)
1. *一个角.* 设 $g(\theta) = |\theta|$，其中 $|\theta| \le \pi$。那么对奇数 $k$，有 $a_k = -\frac{4}{\pi k^2}$；而满足 $k \ge 1$ 的其他系数都是 $0$。所以 $E(g) = \frac{16}{\pi} \sum_{k \text{ odd}} k^{-3} = \frac{14 \, \zeta(3)}{\pi} = 5.357$。
2. *一个跳跃.* 设 $g = 1$，其中 $0 < \theta < \pi$；设 $g = -1$，其中 $-\pi < \theta < 0$。那么对奇数 $k$，有 $b_k = \frac{4}{\pi k}$，且 $E(g) = \frac{16}{\pi} \sum_{k \text{ odd}} \frac1k = \infty$。$H^1(B)$ 中没有函数具有这个迹。半边边界热、半边边界冷的圆盘，温度的能量是无穷大。
3. *哈达玛函数.* 对 $g = \sum_n n^{-2} \sin(n! \, \theta)$ 的 @prop:pne-hadamard，有 $E(g) = \pi \sum_n n! \, n^{-4} = \infty$，尽管 $g$ 是连续的。
:::

所以迹若要不连续，只能是很微妙的方式。跳跃太剧烈了，但 $\log \log \frac{e}{|\theta|}$ 在 $\theta = 0$ 附近是允许的，半圆盘上的 @ex:esb-loglog 就说明了这一点。@fig:esb-trace 比较了前两个函数。

::: figure fig:esb-trace {fig=n11-esb-trace width=0.95}
单位圆盘内两个边界函数的调和延拓的等值线。（a）$g = |\theta|$。能量为 $5.357$。（b）在两点处从 $-1$ 跳到 $1$。所有等值线都汇入这两点。在这些点附近，$|\nabla u|$ 像到这些点的距离的倒数一样增长，能量是无穷大。
:::

::: algorithm alg:esb-disc-energy (圆盘中的调和函数的能量)
输入：系数 $a_k, b_k$（$1 \le k \le K$），以及 $r$ 方向和 $\theta$ 方向的步数 $N$、$M$。输出：由 @eq:esb-disc-energy 算出的能量，以及在网格 $r_i = \frac iN$、$\theta_j = \frac{2\pi j}{M}$ 上用 $u$ 的差分算出的能量。对每个网格单元，把 $r$ 方向和 $\theta$ 方向的差商平方相加，再乘以该单元的面积。
:::

```go file=examples/N11/sobolev/sobolev.go region=series
// SeriesEnergy returns pi times the sum of k(a_k^2 + b_k^2). The slices hold
// the coefficients from k = 1 on, and they have the same length.
func SeriesEnergy(a, b []float64) float64 {
    sum := 0.0
    for i := range a {
        sum += float64(i+1) * (a[i]*a[i] + b[i]*b[i])
    }
    return math.Pi * sum
}
```

```go file=examples/N11/sobolev/sobolev.go region=grid
// GridEnergy adds the squares of the quotients of differences of u over the
// cells of a polar grid with n steps in r and m steps in theta.
func GridEnergy(u func(r, theta float64) float64, n, m int) float64 {
    h, k := 1/float64(n), 2*math.Pi/float64(m)
    sum := 0.0
    old := make([]float64, m+1) // the row for the radius r - h
    for j := range old {
        old[j] = u(0, float64(j)*k)
    }
    for i := 1; i <= n; i++ {
        r := float64(i) * h
        weight := 1.0
        if i == n {
            weight = 0.5 // the trapezoidal rule at r = 1
        }
        now := make([]float64, m+1)
        for j := range now {
            now[j] = u(r, float64(j)*k)
        }
        for j := 0; j < m; j++ {
            ur := (now[j] - old[j]) / h
            ut := (now[j+1] - now[j]) / k
            sum += (ur*ur*(r-h/2) + weight*ut*ut/r) * h * k
        }
        old = now
    }
    return sum
}
```

对十组随机的 $a_k, b_k$（$k \le 6$，$N = 400$），$M = 800$ 两种能量在三位有效数字上一致。对 @ex:esb-three-data 中的角点和跳跃，取 $M = 4N$，角点只取到 $k = 199$ 项，网格给出：

| $N$ | 角 | 跳跃 |
| --- | --- | --- |
| $25$ | $5.362$ | $11.43$ |
| $50$ | $5.357$ | $13.20$ |
| $100$ | $5.357$ | $14.96$ |

角点的能量马上就定下来了。跳跃的能量每一行大约增加 $1.77$，而且永远不停止。在从 $-1$ 跳到 $1$ 的地方附近，距离 $\rho$ 处梯度的长度是 $\frac{2}{\pi\rho}$，所以最小距离每减半一次，两个跳跃各增加 $\frac{4}{\pi^2} \cdot \pi \log 2$，总共增加 $\frac{8 \log 2}{\pi} = 1.765$。

## 有限或无限

一个在网格上累加能量的程序总是返回有限数值，即使对于不属于$H^1$的函数也是如此。对于$\mathbb{R}^3$的单位球内的$u = |x|^{-a}$，设$E_\varepsilon$为$B_\varepsilon$外的能量。按@eq:esb-power-energy的计算
$$ E_\varepsilon = 4\pi a^2 \int_\varepsilon^1 r^{-2a} \, dr , \qquad \frac{E_{\varepsilon/4} - E_{\varepsilon/2}}{E_{\varepsilon/2} - E_\varepsilon} = 2^{2a - 1} . $$ {#eq:esb-ratio}
能量有限，当且仅当这个比值小于$1$。此时增量构成收敛的几何级数，其和表示还缺多少能量。

::: algorithm alg:esb-power-energy (一个幂函数在小球外的能量)
输入：$a > 0$，一个半径$\varepsilon < 1$，和一个偶数$N$。输出：对于$n = 3$的$E_\varepsilon$。作代换$r = e^{-s}$，使$E_\varepsilon = 4\pi a^2 \int_0^{\log(1/\varepsilon)} e^{(2a - 1)s} \, ds$，并用辛普森法则取$N$步。
:::

```go file=examples/N11/sobolev/sobolev.go region=power
// PowerEnergy returns the energy of |x|^(-a) in the unit ball of space outside
// the ball of radius eps, by Simpson's rule with n steps in s = log(1/r).
func PowerEnergy(a, eps float64, n int) float64 {
    h := math.Log(1/eps) / float64(n)
    sum := 0.0
    for i := 0; i <= n; i++ {
        weight := 2.0
        if i == 0 || i == n {
            weight = 1
        } else if i%2 == 1 {
            weight = 4
        }
        sum += weight * math.Exp((2*a-1)*float64(i)*h)
    }
    return 4 * math.Pi * a * a * sum * h / 3
}
```

取$\varepsilon = 10^{-3}$时，比值@eq:esb-ratio在$a = 0.4$时为$0.871$，在$a = 0.5$时为$1.000$，在$a = 0.6$时为$1.149$。@exr:esb-compute-powers要求计算这些能量。

::: pitfall pit:esb-grid-energy (算出有限数值，不能算作证明。)
在$\varepsilon = 10^{-3}$处，$a = 0.45$和$a = 0.55$的能量分别为$12.69$和$37.83$。在第一种情况下，能量$25.45$仍缺失一半，在第二种情况下则缺失无限部分。在三个网格上计算能量，并观察比值@eq:esb-ratio。
:::

::: check chk:esb-computing
1. 求在圆盘内具有边界值$\cos^2 \theta$的调和函数的能量。
2. 边界函数$g$具有$a_k = \frac{1}{k}$和$b_k = 0$。它是否是$H^1(B)$中函数的迹？以及在$a_k = \frac{1}{k \log(k + 1)}$中呢？
3. 在三个网格上，函数的能量分别为$3.00$、$3.40$和$3.60$，对应$\varepsilon$、$\frac\varepsilon2$和$\frac\varepsilon4$。估计极限。
:::
