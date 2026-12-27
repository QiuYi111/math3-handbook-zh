---
title: 计算解
---

## 显式方案

对于两端冷却的杆，没有简单的积分公式，所以我们在网格上计算。问题是
$$ u_t = u_{xx} \ \text{ on } (0, 1) \times (0, T] , \qquad u(0, t) = u(1, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-rod}
令$h = \frac1N$，其中$N \ge 2$为空间步长，$\tau > 0$为时间步长。和第2章一样，$U_j^k$是时刻$t_k = k\tau$在点$x = jh$处的计算值。这里$0 \le j \le N$，$U_j^0 = g(jh)$，$U_0^k = U_N^k = 0$。用向后的差商代替$u_t$，用时刻$t_k$处的二阶差分代替$u_{xx}$：
$$ \frac{U_j^{k+1} - U_j^k}{\tau} = \frac{U_{j-1}^k - 2U_j^k + U_{j+1}^k}{h^2} . $$
记$\lambda = \frac{\tau}{h^2}$，这就是*显式格式*
$$ U_j^{k+1} = \lambda U_{j-1}^k + (1 - 2\lambda) U_j^k + \lambda U_{j+1}^k , \qquad 0 < j < N . $$ {#eq:pht-explicit}
若$\lambda \le \frac12$，新值是三个旧值的加权平均，权重$\ge 0$，且权重之和为$1$。因此它介于这三个旧值的最小值与最大值之间。这是该格式的最大值原理。若$\lambda > \frac12$，权重$1 - 2\lambda$是负数。

::: proposition prop:pht-explicit (显式方案)
1. 若$\lambda \le \frac12$，则所有值满足$\min(0, \min_j U_j^0) \le U_j^k \le \max(0, \max_j U_j^0)$。
2. 设$u$是@eq:pht-rod的解，并且$u_t$、$u_{tt}$以及$u$关于$x$直到$4$阶的导数在$[0, 1] \times [0, T]$上连续，满足$|u_{tt}| \le M$和$|u_{xxxx}| \le M$。若$\lambda \le \frac12$，则
$$ \max_j \big| U_j^k - u(jh, t_k) \big| \le t_k M \Big( \frac\tau2 + \frac{h^2}{12} \Big) , \qquad t_k \le T . $$ {#eq:pht-scheme-error}
3. 在整个数轴上，当$j \in \mathbb{Z}$时，以数据$U_j^0 = (-1)^j$使用该格式得到$U_j^k = (1 - 4\lambda)^k (-1)^j$。当$\lambda > \frac12$时，这些值在$k \to \infty$时无界。
:::

::: lean prop:pht-explicit
:::

@exr:pht-explicit要求给出证明。精确解在每一步都近似满足该格式，误差很小；由最大值原理，这些误差只会累加。

由于$u_{tt} = u_{xxxx}$，同一个界$M$对两者都适用。取$\tau = \lambda h^2$，对于在起点处任意阶光滑的解，误差为$h^2$阶。

条件
$$ \tau \le \frac{h^2}{2} $$ {#eq:pht-parabolic-condition}
属于空间的一维。在$\mathbb{R}^n$的网格上采用同一方案时，中间点的权重为$1 - 2n\lambda$，因此条件是$\tau \le \frac{h^2}{2n}$。若$h$除以$10$，则$\tau$必须除以$100$。对于传输方程，$b\tau \le h$已经足够。若$\tau$与$h$成正比，则该方案对所有$h$都有有限速度，但该方程没有。

::: example ex:pht-schemes (几乎相同的步骤)
取$N = 20$，起始值$1$在$0.3 \le jh \le 0.7$处，其他地方取$0$。经过$20$步，使用$\lambda = 0.45$时，数值介于$0$与$0.709$之间。使用$\lambda = 0.55$时，数值介于$-1.48$与$2.73$之间，经过$40$步后介于$-68.8$与$70.5$之间。@fig:pht-schemes同时展示这两种情况。

这个网格上增长最快的模式是$\sin \frac{(N-1)j\pi}{N}$，它在每一步都改变符号，改变发生在$j$中。该方案在每一步将其乘以$1 - 4\lambda \cos^2 \frac{\pi}{2N} = -1.1865$，并且$1.1865^{20} = 30.6$。
:::

::: figure fig:pht-schemes {fig=n9-pht-schemes width=0.95}
显式方案@eq:pht-explicit，使用$N = 20$，经过$20$步：起始值在$0.3 \le x \le 0.7$处为$1$，其余位置为$0$（细线）。(a) $\lambda = 0.45$。(b) $\lambda = 0.55$。两张图的纵轴刻度不同。
:::

## 一个隐式方案

如果二阶差分取在新时间点$t_{k+1}$处，时间步长就不受限制：
$$ -\lambda U_{j-1}^{k+1} + (1 + 2\lambda) U_j^{k+1} - \lambda U_{j+1}^{k+1} = U_j^k , \qquad 0 < j < N , $$ {#eq:pht-implicit}
利用$U_0^{k+1} = U_N^{k+1} = 0$。这是*隐式格式*。每一步现在需要求解$N - 1$个线性方程。

::: proposition prop:pht-implicit (隐式格式) {lean="none: needs the invertibility of the tridiagonal matrix of the implicit scheme and the error bound of the scheme, a long computation not done here"}
对于每个$\lambda > 0$，方程组@eq:pht-implicit都恰有一个解，且@prop:pht-explicit的第1和第2部分对隐式格式成立，界同样为@eq:pht-scheme-error。
:::

::: proof
设$W_0, \dots, W_N$是一组数，满足$W_0 = W_N = 0$且
$$ -\lambda W_{j-1} + (1 + 2\lambda) W_j - \lambda W_{j+1} = r_j \qquad (0 < j < N) . $$
设$W_i$为$W_j$中的最大者。若$0 < i < N$，则$(1 + 2\lambda) W_i = r_i + \lambda W_{i-1} + \lambda W_{i+1} \le r_i + 2\lambda W_i$，因此$W_i \le r_i$。故
$$ \max_j W_j \le \max(0, \max_j r_j) , \qquad \max_j |W_j| \le \max_j |r_j| , $$ {#eq:pht-implicit-maximum}
其中第二个界由$W$和$-W$的第一个界推出。若所有$r_j = 0$，则$W = 0$。所以这个方阵线性方程组在右端为$0$时只有解$0$，并且对每个右端都恰有一个解。对$W = U^{k+1}$、$r = U^k$的第一个界，以及对$-W$的同样的界，通过关于$k$的归纳法得到第1部分。

对于误差，令$u_j^k = u(jh, t_k)$。由泰勒公式，存在数$|\varrho_j| \le M \big( \frac\tau2 + \frac{h^2}{12} \big)$，满足
$$ \frac{u_j^{k+1} - u_j^k}{\tau} = \frac{u_{j-1}^{k+1} - 2u_j^{k+1} + u_{j+1}^{k+1}}{h^2} + \varrho_j . $$
事实上，左边与$u_t(jh, t_{k+1})$的差至多为$\frac\tau2 M$。右边的分数与$u_{xx}(jh, t_{k+1})$的差至多为$\frac{h^2}{12} M$（@prop:hder-five-point有相同的估计）。误差$E_j^k = U_j^k - u_j^k$于是满足@eq:pht-implicit，其中右边为$E_j^k - \tau\varrho_j$，再由@eq:pht-implicit-maximum得
$$ \max_j |E_j^{k+1}| \le \max_j |E_j^k| + \tau M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
由于$E^0 = 0$，归纳法给出$\max_j |E_j^k| \le k\tau M\big( \frac\tau2 + \frac{h^2}{12} \big)$，且$k\tau = t_k$。
:::

每个方程最多含三个未知数。从左到右，把$U_j^{k+1}$写成$d_j + c_j U_{j+1}^{k+1}$。然后从右边往回，其中$U_N^{k+1} = 0$。一步的工作量与$N$成正比，和显式格式一样。

::: algorithm alg:pht-schemes (热方程的两种格式)
输入：起始值$U_0, \dots, U_N$，$\lambda = \frac{\tau}{h^2}$，以及步数。输出：这些步之后的数值。端点值不变。每一步做下面两种之一。

1. 显式：同时把所有$U_j$（$0 < j < N$）替换为$\lambda U_{j-1} + (1 - 2\lambda) U_j + \lambda U_{j+1}$。
2. 隐式：令$c_0 = 0$和$d_0 = U_0$。对$j = 1, \dots, N - 1$，令$p = 1 + 2\lambda - \lambda c_{j-1}$，$c_j = \frac{\lambda}{p}$和$d_j = \frac{U_j + \lambda d_{j-1}}{p}$。然后对$j = N - 1, \dots, 1$，把$U_j$替换为$d_j + c_j U_{j+1}$。
:::

```go file=examples/N9/heat/heat.go region=explicit
// Explicit does the given number of steps of the explicit scheme with
// lambda = tau/h^2, and keeps the two end values.
func Explicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    next := append([]float64(nil), u...)
    for ; steps > 0; steps-- {
        for j := 1; j < len(u)-1; j++ {
            next[j] = lambda*u[j-1] + (1-2*lambda)*u[j] + lambda*u[j+1]
        }
        u, next = next, u
    }
    return u
}
```

```go file=examples/N9/heat/heat.go region=implicit
// Implicit does the same with the implicit scheme. Each step solves the
// linear system by elimination from the left and substitution from the right.
func Implicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    n := len(u) - 1
    c := make([]float64, n)
    for ; steps > 0; steps-- {
        for j := 1; j < n; j++ {
            d := 1 + 2*lambda - lambda*c[j-1]
            c[j] = lambda / d
            u[j] = (u[j] + lambda*u[j-1]) / d
        }
        for j := n - 1; j > 0; j-- {
            u[j] += c[j] * u[j+1]
        }
    }
    return u
}
```

## 阶数

用$g(x) = \sin \pi x$和$u = e^{-\pi^2 t} \sin \pi x$的解在$t = 0.2$处检验两种格式。这里$M = \pi^4$。数值是网格点上的最大误差。

| $N$ | 显式，$\tau = 0.4 h^2$ | 隐式，$\tau = 0.4 h^2$ | 隐式，$\tau = h$ |
|---|---|---|---|
| $10$ | $3.18 \cdot 10^{-3}$ | $7.64 \cdot 10^{-3}$ | $1.17 \cdot 10^{-1}$ |
| $20$ | $7.91 \cdot 10^{-4}$ | $1.92 \cdot 10^{-3}$ | $6.26 \cdot 10^{-2}$ |
| $40$ | $1.97 \cdot 10^{-4}$ | $4.79 \cdot 10^{-4}$ | $3.25 \cdot 10^{-2}$ |
| $80$ | $4.93 \cdot 10^{-5}$ | $1.20 \cdot 10^{-4}$ | $1.66 \cdot 10^{-2}$ |

当$\tau = 0.4 h^2$时，$h$减半，误差缩小为原来的1/$4$：在$h$中的阶为$2$。当$\tau = h$时，隐式格式只需$16$步就能算到$N = 80$，而不需要$3200$步。它保持稳定，但误差是$\tau$阶，只缩小为原来的约1/$2$。

::: example ex:pht-sixth (幸运的步长)
对于显式格式，误差的两部分符号相反。由泰勒公式，一步的误差除以$\tau$等于$\frac\tau2 u_{tt} - \frac{h^2}{12} u_{xxxx}$加上更小的项，且$u_{tt} = u_{xxxx}$。若$\tau = \frac{h^2}{6}$，这两项相互抵消。取$\lambda = \frac16$时，程序在$N = 10$下得到误差$4.99 \cdot 10^{-6}$，在$N = 20$下得到误差$3.10 \cdot 10^{-7}$。此时因子为$16$，因此在$h$中的阶为$4$。
:::

::: check chk:pht-schemes
1. 对于哪些步长$\tau$，使用$h = 0.01$的显式格式满足@prop:pht-explicit的条件？算到$t = 1$需要多少步？
2. 用手计算一步显式格式，取$N = 4$，$\lambda = \frac12$和起始值$0, 0, 1, 0, 0$。然后取$\lambda = 1$再做一步。
3. 在@prop:pht-implicit的证明中，哪里用到了两端位于$0$这一条件？
:::
