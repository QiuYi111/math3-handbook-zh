---
title: 保持能量的方案
---

自带能量的差分格式，误差不会无控制地增长。我们考察一个热传导差分格式和一个波动差分格式，二者都定义在$(0, 1)$上，两端值都为$0$。设$\delta = \frac1N$为空间步长，$\tau$为时间步长，$U_j^k$为$x = j\delta$、$t = k\tau$处的计算值，且$U_0^k = U_N^k = 0$。对于第$V$行和第$W$行，当$V_0 = V_N = W_0 = W_N = 0$时，令
$$ \langle V, W \rangle = \delta \sum_{j=1}^{N-1} V_j W_j , \qquad (AV)_j = V_{j+1} - 2V_j + V_{j-1} , \qquad (DV)_j = V_{j+1} - V_j . $$
设 $\lVert V \rVert = \langle V, V \rangle^{1/2}$。分部求和得，以 $\lVert DV \rVert^2 = \delta \sum_{j=0}^{N-1} (DV)_j^2$ 和乘积的相同和为基准，
$$ \langle AV, W \rangle = -\langle DV, DW \rangle . $$ {#eq:pne-sum-parts}

## Crank-Nicolson 格式

设 $\mu = \frac{\tau}{\delta^2}$。显式格式在旧时间步取二阶差分，隐式格式在新时间步取二阶差分（@alg:pht-schemes）。**Crank-Nicolson 格式**取两者平均值 [@cranknicolson1947]：
$$ U^{k+1} - U^k = \frac\mu2 \big( A U^{k+1} + A U^k \big) . $$ {#eq:pne-crank}

::: proposition prop:pne-crank (每走一步，范数都下降) {lean="none: needs the invertibility of the Crank-Nicolson matrix and Taylor bounds for the scheme, a long computation not done here"}
1. 对每个$\mu > 0$和每一行$U^k$，方程@eq:pne-crank恰有一个解$U^{k+1}$。它满足
$$ \lVert U^{k+1} \rVert^2 = \lVert U^k \rVert^2 - \frac\mu2 \, \lVert D (U^{k+1} + U^k) \rVert^2 , $$ {#eq:pne-crank-energy}
并且当$U^k \ne 0$时，$\lVert U^{k+1} \rVert < \lVert U^k \rVert$。
2. 设$u$解$u_t = u_{xx}$，在$x = 0$和$x = 1$处取值为$u = 0$。设$u$关于$t$直到$3$阶、关于$x$直到$4$阶的导数在$[0, 1] \times [0, T]$上连续，且$|u_{ttt}|, |u_{xxxx}| \le M$。若$U_j^0 = u(j\delta, 0)$，而$u^k$是取值$u(j\delta, k\tau)$的行，则当$k\tau \le T$时，$\lVert U^k - u^k \rVert \le \frac{M}{12} \, k\tau \, (\tau^2 + \delta^2)$。
:::

::: proof
*第1部分。* 若$V = \frac\mu2 AV$，则$\lVert V \rVert^2 = -\frac\mu2 \lVert DV \rVert^2 \le 0$，所以$V = 0$。因此，关于$U^{k+1}$的线性方程组每行每列各有一个未知数，恰有一个解。@eq:pne-crank与$W = U^{k+1} + U^k$的乘积为@eq:pne-crank-energy。若$DW = 0$，则$W = 0$。于是$U^{k+1} = -U^k$，由@eq:pne-crank得$-2U^k = 0$。

*第2部分。* 梯形公式的误差为$\frac{u^{k+1} - u^k}{\tau} = \frac12 (u_t^{k+1} + u_t^k) + \varrho$，其中$|\varrho| \le \frac{\tau^2}{12} M$。而$u_t = u_{xx}$与其二阶差分最多相差$\frac{\delta^2}{12} M$。因此$e^k = U^k - u^k$满足@eq:pne-crank，但多出一个误差项$\tau r$，其中$|r_j| \le \frac{M}{12} (\tau^2 + \delta^2)$。与$e^{k+1} + e^k$相乘得
$$ \lVert e^{k+1} \rVert^2 - \lVert e^k \rVert^2 \le \tau \langle r, e^{k+1} + e^k \rangle \le \tau \lVert r \rVert \big( \lVert e^{k+1} \rVert + \lVert e^k \rVert \big) , $$
所以 $\lVert e^{k+1} \rVert \le \lVert e^k \rVert + \tau \lVert r \rVert$。由于 $e^0 = 0$，该结论成立。
:::

方程@eq:pne-crank表示$U^{k+1} - \frac\mu2 A U^{k+1} = U^k + \frac\mu2 A U^k$。因此，一步包含一个显式步和一个隐式步，两者均采用$\frac\mu2$。

::: algorithm alg:pne-crank (Crank-Nicolson 格式)
输入：第$U^0$行，数值$\mu$以及步数。输出：经过这些步骤后的行。每一步先进行一个显式步骤，再进行一个隐式步骤，两者均使用@alg:pht-schemes，且参数为$\lambda = \frac\mu2$。
:::

```go file=examples/N9/energy/energy.go region=crank
// CrankNicolson does the given number of steps of the Crank-Nicolson scheme
// with mu = tau/delta^2, and keeps the two end values.
func CrankNicolson(u []float64, mu float64, steps int) []float64 {
    for ; steps > 0; steps-- {
        u = heat.Implicit(heat.Explicit(u, mu/2, 1), mu/2, 1)
    }
    return u
}
```

得到的增益是$\tau^2$阶的。对于初值$\sin \pi x$，取$\tau = \delta$，在$t = 0.2$时，最大误差依次为$2.14 \cdot 10^{-2}$、$5.08 \cdot 10^{-3}$、$1.25 \cdot 10^{-3}$、$3.13 \cdot 10^{-4}$，对应$N = 10, 20, 40, 80$。每次$N$加倍，误差约除以$4$。对隐式格式，只约除以$2$。

范数并非万能。对于$\mu \le 1$，两个半步都满足最大原理（@prop:pht-explicit、@prop:pht-implicit），因此Crank-Nicolson格式也满足。当$\mu$较大时，它不再满足，正如@fig:pne-crank所示。原因在于模态：第$\sin(m\pi j\delta)$行获得因子$\frac{1 - 2\mu s}{1 + 2\mu s}$，带有$s = \sin^2 \frac{m\pi\delta}{2}$。对于$s$接近$1$且$\mu$较大的情况，它接近$-1$。初始值的一个粗糙部分在每一步中改变符号，并缓慢消失。

::: figure fig:pne-crank {fig=n9-pne-crank width=0.95}
用$N = 20$和$\mu = 10$走两步。初值在三个网格点$0.45$、$0.5$、$0.55$处为$1$，其余各点为$0$。(a) 显式格式得到的值在$-280$到$281$之间。(b) Crank-Nicolson 格式得到的值在$-0.12$到$0.42$之间。它的范数从$0.387$降到$0.180$，但出现了负值。细线是精确解在$t = 0.05$时的图像，其初值在$0.425 < x < 0.575$上为$1$，其余各点为$0$。
:::

## 跃迁的能量

对于$u_{tt} = c^2 u_{xx}$，跃迁格式@eq:pwv-leapfrog写成$U^{k+1} - 2U^k + U^{k-1} = \lambda^2 A U^k$，其中 Courant 数为$\lambda = \frac{c\tau}{\delta}$。它的能量涉及相邻两行：
$$ E^{k+1/2} = \frac12 \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \, \langle D U^{k+1} , D U^k \rangle . $$ {#eq:pne-leapfrog-energy}

::: proposition prop:pne-leapfrog (跃迁格式保持能量) {lean="none: needs the summation by parts for the leapfrog scheme with the boundary values, a long computation not done here"}
1. 对于每一个$\lambda > 0$，跃迁格式解的能量$E^{k+1/2}$不依赖于$k$。
2. 设平均值$M^k = \frac12 (U^{k+1} + U^k)$
$$ E^{k+1/2} \ge \frac{1 - \lambda^2}{2} \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \lVert D M^k \rVert^2 . $$ {#eq:pne-leapfrog-positive}
所以对于$\lambda < 1$，能量为正，除非$U^k = U^{k+1} = 0$，且$\max_j |M_j^k| \le \frac{\sqrt{2E}}{c}$对所有$k$成立，能量的常数值为$E$。
:::

::: proof
第一部分：将方案与$U^{k+1} - U^{k-1} = (U^{k+1} - U^k) + (U^k - U^{k-1})$相乘，再除以$2\tau^2$。由@eq:pne-sum-parts和$\frac{\lambda^2}{\tau^2} = \frac{c^2}{\delta^2}$可得
$$ \frac{\lVert U^{k+1} - U^k \rVert^2 - \lVert U^k - U^{k-1} \rVert^2}{2\tau^2} = -\frac{c^2}{2\delta^2} \, \langle DU^k, DU^{k+1} - DU^{k-1} \rangle , $$
这就是$E^{k+1/2} = E^{k-1/2}$。

*第二部分.* 设 $V = U^{k+1} - U^k$。则 $DU^{k+1}$ 和 $DU^k$ 是 $DM^k \pm \frac12 DV$，所以它们的乘积是 $\lVert DM^k \rVert^2 - \frac14 \lVert DV \rVert^2$。由 $(V_{j+1} - V_j)^2 \le 2V_{j+1}^2 + 2V_j^2$ 得到 $\lVert DV \rVert^2 \le 4 \lVert V \rVert^2$。这得到 @eq:pne-leapfrog-positive。若右边是 $0$，则 $V = 0$ 且 $M^k = 0$。最后，由柯西-施瓦茨不等式得 $|M_j^k| \le \sum_i |(DM^k)_i| \le \frac1\delta \lVert DM^k \rVert \le \frac{\sqrt{2E}}{c}$。
:::

这比@prop:pwv-leapfrog所述的更进一步。在那处，界限@eq:pwv-stable的增长趋势如同$k$。而在这里，两端固定且具有$\lambda < 1$时，两行的平均值对所有时间都保持有界。

::: algorithm alg:pne-energy (跃迁格式的能量)
输入：行$U^k$和$U^{k+1}$，以及数$c$、$\delta$、$\tau$。输出：能量$E^{k+1/2}$。对$j = 0, \dots, N - 1$求$\big( \frac{U_j^{k+1} - U_j^k}{\tau} \big)^2 + \frac{c^2}{\delta^2} (DU^{k+1})_j (DU^k)_j$的和，再乘以$\frac\delta2$。
:::

```go file=examples/N9/energy/energy.go region=energy
// Energy returns the discrete energy of two rows of the leapfrog scheme.
func Energy(old, now []float64, c, delta, tau float64) float64 {
    sum := 0.0
    for j := 0; j < len(now)-1; j++ {
        v := (now[j] - old[j]) / tau
        sum += v*v + c*c/(delta*delta)*(now[j+1]-now[j])*(old[j+1]-old[j])
    }
    return delta / 2 * sum
}
```

对于被拨动的弦，取$N = 100$、$\lambda = 0.9$和初值@eq:pwv-leapfrog-start，经过$10^5$步后能量为$2.637867$，变化小于$10^{-12}$。弦本身具有能量$\frac83 = 2.667$。如果程序中这个数值在变化，说明代码有错。

::: check chk:pne-schemes
1. 证明$\lVert D U^k \rVert$在 Crank-Nicolson 格式中也不增长。将@eq:pne-crank乘以$U^{k+1} - U^k$。
2. 对于$\mu = 10$和$N = 20$计算模态$m = 19$的因子。
3. 对于$N = 2$，跃迁格式$U_1^k$只有一个未知数。对于哪些$\lambda$，它的能量对所有非零行都为正？
:::
