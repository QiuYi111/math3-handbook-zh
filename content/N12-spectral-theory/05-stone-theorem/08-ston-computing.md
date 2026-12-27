---
title: 分步计算
---

在一维情形下，薛定谔方程 $i u_t = -u_{xx} + V u$ 的解为 $u(t) = e^{-itH} u(0)$，其中 $H = A + V$，其中 $A = -\frac{d^2}{dx^2}$ 是乘子 $4\pi^2 \xi^2$，$V$ 是有界实值势。由 @prop:sadj-sum-product 的第3部分可知，$(A + V)^* = A^* + V = A + V$，因此 $H$ 在 $D(A)$ 上是自伴算子，并且由 @thm:ston-trotter 知 $e^{-itH} = \lim_n (e^{-itA/n} e^{-itV/n})^n$ 强收敛，且每个因子都是乘子，属于 $u$ 或其变换。在具有 $N$ 个点的周期盒 $[-\frac L2, \frac L2)$ 中，变换为离散变换，如 @alg:spub-fft-calculus 所示。

::: algorithm alg:ston-split-step (薛定谔方程的分裂步法)
1. 样本$u_j = u(x_j)$和$V_j = V(x_j)$在$x_j = -\frac L2 + j \frac LN$处，时间$t$，步数$n$，以及选择李方法或斯特朗方法
2. 令$\tau = t/n$，$p_j = e^{-i\tau V_j}$用于李氏方法，$p_j = e^{-i\tau V_j/2}$用于斯特朗格方法，$q_k = e^{-4\pi^2 i \tau \xi_k^2}$与$\xi_k$如@alg:spub-fft-calculus所示。
3. 重复 $n$ 次：将 $u_j$ 乘以 $p_j$；变换；将第 $k$ 个系数乘以 $q_k$；变换回来并除以 $N$；对于斯特朗，再将 $u_j$ 乘以 $p_j$。
4. 返回 $u_j$
:::

第3步的循环，从`examples/N12/stone/stone.go`开始：

```go file=examples/N12/stone/stone.go region=step
for j := range c {
    c[j] *= pot[j] // e^{-i h V}, with h = tau (Lie) or tau/2 (Strang)
}
_ = FFT(c, false)
for k := range c {
    c[k] *= kin[k] * scale // the multiplier e^{-i tau 4 pi^2 xi^2}
}
_ = FFT(c, true)
if s == Strang {
    for j := range c {
        c[j] *= pot[j] // the second half of the potential step
    }
}
```

每一步在网格上都是单位运算，因为离散变换除以$\sqrt N$是单位变换，且乘子的模为$1$。因此离散范数保持到舍入误差，该方法不会发散。结合$P = e^{-i\tau V/2}$和Strang步$S = P e^{-i\tau A} P$，Lie步为$e^{-i\tau A} P^2 = P^{-1} S P$，所以
$$ (e^{-i\tau A} e^{-i\tau V})^n = P^{-1} S^n P . $$ {#eq:ston-lie-strang}
兰兰步的一阶误差来自两端，是一阶的$\frac{i\tau}{2} [V, e^{-itH}]$。当$V$与精确的$e^{-itH}$可交换时，兰兰步也是$2$阶的；@exr:ston-harmonic-split符合这种情况。

## 测验

当$V = 0$时，唯一的误差来自盒子部分。对于$u = e^{-\pi x^2}$，取$L = 160$和$N = 2048$时，@eq:ston-free-gaussian在$t = 1$处的解及其变换都小于$e^{-100}$，误差小于$10^{-9}$。

对于阶数，测试取势$5 e^{-(x - 1)^2}$中的波包$e^{-x^2 + 2ix}$，放在长度为$40$、有$512$个点的盒子里，并与取$25600$步的 Strang 步法在$t = 1$处比较。步数翻倍后，Strang 方法的误差缩小为原来的 1/$4.001$（原为$100$步），Lie 方法的误差缩小为原来的 1/$1.999$（原为$400$步）。@fig:ston-split-step显示了一个碰到势垒的波包。

::: figure fig:ston-split-step {fig=n12-ston-split-step width=0.95}
(a) 波包$e^{-(x + 10)^2/4 + 2ix}$和势垒$V = 4 e^{-x^2}$（其四分之一为虚线）在$t = 0$、$1.5$、$2.5$、$3.5$和$5$时的$|u(t, x)|^2$。(b) 相对于$t = 0$的范数平方，以及它在$x < 0$和$x > 0$上的占比。
:::

## 时间平均

对于纯点测度$\mu = \sum_j w_j \delta_{\lambda_j}$，维纳定理的时间平均有闭式解。展开平方，如同证明@thm:ston-wiener一样，并取实部，
$$ \frac1T \int_0^T | \sum_j w_j e^{-it\lambda_j} |^2 dt = \sum_{j, k} w_j w_k \operatorname{sinc}( T (\lambda_j - \lambda_k) ) , \qquad \operatorname{sinc} y = \frac{\sin y}{y} , $$ {#eq:ston-time-mean}
其中$\operatorname{sinc} 0 = 1$。当$T \to \infty$时，只有满足$\lambda_j = \lambda_k$的数对保留下来，其和为@eq:ston-wiener。其他项按$1/T$衰减，所以对于$|\lambda_j - \lambda_k| = \delta$，时间平均要等到$T \gg 1/\delta$时才趋于稳定。

::: algorithm alg:ston-time-mean (纯点测度的时间均值)
1. 输入：权重$w_j \ge 0$、各点$\lambda_j$以及$T > 0$
2. 对所有数对$j, k$，求$w_j w_k \operatorname{sinc}(T(\lambda_j - \lambda_k))$的和
3. 求和
:::

```go file=examples/N12/stone/stone.go region=mean
sum := 0.0
for j := range w {
    for k := range w {
        y := T * (lambda[j] - lambda[k])
        sinc := 1.0
        if y != 0 {
            sinc = math.Sin(y) / y
        }
        sum += w[j] * w[k] * sinc
    }
}
```

对于振子向量@ex:ston-oscillator-returns，公式给出$\frac12 + \frac{\sin 4\pi T}{8\pi T}$，即$\cos^2(2\pi t)$的平均值，检验结果为$10^{-14}$。

::: check chk:ston-computing
1. 证明离散变换除以$\sqrt N$在$\mathbb{C}^N$上是幺正的，并由此推出每个分裂步都保持离散范数。
2. 使用@eq:ston-time-mean求$[0, T]$区间内$w = (\frac12, \frac12)$与$\lambda = (0, \delta)$的时间平均值，并证明该平均值对每一个$T \ge 50/\delta$都接近其极限，误差在$0.01$之内。
:::
