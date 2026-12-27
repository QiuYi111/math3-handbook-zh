---
title: 零点与素数
---

黎曼的论文将$\zeta$在临界带内的零点与素数联系起来。设$\pi(x)$为不超过$p \le x$的素数个数。当$x$很大时，$\pi(x)$接近$x / \ln x$。本节证明使这一规律成立的零点性质，并陈述该规律以及黎曼猜想。

## 在直线 Re s = 1 上没有零点。

对于$\operatorname{Re} s > 1$，半平面是单连通的，且$\zeta$在该区域内没有零点，因此$\zeta$具有对数（@cor:cint-log-simply-connected）。欧拉乘积@eq:gz-euler-product和级数$-\ln(1 - w) = \sum_{k \ge 1} w^k / k$给出其中一个对数：
$$ \log \zeta(s) = \sum_p \sum_{k = 1}^{\infty} \frac{1}{k \, p^{ks}} . $$ {#eq:gz-log-zeta}
它的实部是$\ln |\zeta(s)|$。令$s = \sigma + it$，则$p^{-kit}$的实部是$\cos(kt \ln p)$。

::: theorem thm:gz-no-zeros-line (在直线 Re s = 1 上没有零点。)
对每一个实数$t \ne 0$，都有$\zeta(1 + it) \ne 0$。
:::

::: proof
对每个实数$\phi$，
$$ 3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2 \ge 0 . $$
设 $\sigma > 1$。取 @eq:gz-log-zeta 在 $\sigma$、$\sigma + it$ 和 $\sigma + 2it$ 处的实部，权重分别为 $3$、$4$ 和 $1$。
$$ \ln \big| \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it) \big| = \sum_p \sum_{k \ge 1} \frac{3 + 4 \cos \phi_{p,k} + \cos 2\phi_{p,k}}{k \, p^{k\sigma}} \ge 0 , $$
其中$\phi_{p,k} = kt \ln p$。因此乘积$P(\sigma) = \zeta(\sigma)^3 \zeta(\sigma + it)^4 \zeta(\sigma + 2it)$具有$|P(\sigma)| \ge 1$。

假设$\zeta(1 + it) = 0$。那么$\zeta$在$1 + it$处有某阶$m \ge 1$的零点，并且当$\sigma$在$1$附近时，$|\zeta(\sigma + it)| \le C (\sigma - 1)$。由@thm:gz-zeta-continuation，$|\zeta(\sigma)| \le \frac{2}{\sigma - 1}$在$1$附近。由于$2t \ne 0$，$\zeta$在$1 + 2it$处全纯，并且$\zeta(\sigma + 2it)$保持有界。所以
$$ |P(\sigma)| \le \frac{8}{(\sigma - 1)^3} \cdot C^4 (\sigma - 1)^4 \cdot C' = 8 C^4 C' (\sigma - 1) , $$
当$\sigma \to 1^+$时，它趋于$0$。这与$|P(\sigma)| \ge 1$矛盾。
:::

::: lean thm:gz-no-zeros-line
:::

## 质数定理

::: theorem thm:gz-prime-number (质数定理)
当$x \to \infty$时，
$$ \pi(x) \sim \frac{x}{\ln x} , \quad \text{that is,} \quad \lim_{x \to \infty} \frac{\pi(x) \ln x}{x} = 1 . $$
:::

::: lean thm:gz-prime-number
:::

哈达玛[@hadamard1896]与德·拉·瓦莱-普桑[@vallee1896]于1896年各自独立地证明了它。两种证明都基于@thm:gz-no-zeros-line，并结合了直线$\operatorname{Re} s = 1$附近$\zeta$的界估计，以及$\zeta'(s)/\zeta(s)$的围道积分。解析数论一书给出了完整的证明。当$x = 10^6$时，$\pi(x) = 78498$且$x / \ln x \approx 72382$，所以比值为$1.08$。它缓慢地趋于$1$。

## 黎曼猜想

黎曼计算了临界带内的头几个零点，并写道这些零点很可能都在临界线上[@riemann1859]。这就是**黎曼猜想**：$\zeta$在临界带$0 < \operatorname{Re} s < 1$内的每个零点，实部都是$\frac12$。至今无人证明或否定它。已知有无穷多个零点位于这条线上，计算也验证了其中超过$10^{12}$个零点确实位于该线上。

在临界线上，函数方程给出一个实值函数。设$s = \frac12 + it$，其中$t$为实数。由@eq:gz-functional-equation得$\Lambda(\frac12 + it) = \Lambda(\frac12 - it) = \overline{\Lambda(\frac12 + it)}$，所以$\Lambda(\frac12 + it)$是实数。再除以伽马因子的模。哈代函数
$$ Z(t) = \frac{\pi^{1/4} \, \Lambda(\frac12 + it)}{|\Gamma(\frac14 + \frac{it}{2})|} = e^{i\vartheta(t)} \, \zeta\Big( \frac12 + it \Big) , \quad e^{i\vartheta(t)} = \frac{\pi^{-it/2} \, \Gamma(\frac14 + \frac{it}{2})}{|\Gamma(\frac14 + \frac{it}{2})|} , $$ {#eq:gz-hardy-z}
是实数且连续，且$|Z(t)| = |\zeta(\frac12 + it)|$。$Z$在区间内每有一次符号变化，就是$\zeta$在临界线上的一个零点。本章的开篇图示了$0 \le t \le 40$的$|Z(t)|$，其中包含六个零点$14.1347$、$21.0220$、$25.0109$、$30.4249$、$32.9351$和$37.5862$。

## 计算黎曼ζ函数

交错级数@eq:gz-eta在$\operatorname{Re} s > 0$时收敛，但收敛很慢。Borwein[@borwein2000]给出了使它快速收敛的权重。对整数$n \ge 1$，令
$$ d_k = n \sum_{i = 0}^{k} \frac{(n + i - 1)! \, 4^i}{(n - i)! \, (2i)!} \quad (0 \le k \le n) . $$
那么对于$\operatorname{Re} s \ge \frac12$，交错和为
$$ \sum_{m = 1}^{\infty} \frac{(-1)^{m + 1}}{m^s} = \frac{1}{d_n} \sum_{k = 0}^{n - 1} \frac{(-1)^k (d_n - d_k)}{(k + 1)^s} + e_n(s) , $$
而且$\zeta(s)$的误差至多为$\frac{2}{(3 + \sqrt8)^n} \cdot \frac{1}{|\Gamma(s)| \, |1 - 2^{1 - s}|}$。由于$1/|\Gamma(\frac12 + it)| = \sqrt{\cosh(\pi t)/\pi}$（@exr:gz-gamma-critical），$n$必定与$|t|$成正比。

::: algorithm alg:gz-zeta (用 Borwein 权重计算ζ函数)
1. 给定 $s \ne 1$ 和计数 $n$
2. 如果 $\operatorname{Re} s < \frac12$
3. | 返回$2^s \pi^{s - 1} \sin(\frac{\pi s}{2}) \, \Gamma(1 - s) \, \zeta(1 - s)$，其中$\Gamma$由@alg:gz-lanczos得到
4. 计算$d_0, \dots, d_n$，和的每一项都由前一项得到
5. 设 $\eta = \sum_{k = 0}^{n - 1} (-1)^k \frac{d_n - d_k}{d_n} (k + 1)^{-s}$
6. 返回 $\eta / (1 - 2^{1 - s})$
:::

第3步是@eq:gz-asymmetric，其中将$s$与$1 - s$互换。第5步是求和。

```go file=examples/N5/zeta/zeta.go region=eta
d := weights(n)
var sum complex128
for k := 0; k < n; k++ {
    e := complex((d[n]-d[k])/d[n], 0)
    if k%2 == 1 {
        e = -e
    }
    sum += e * cmplx.Pow(complex(float64(k+1), 0), -s)
}
return sum
```

测试检查$\zeta(2) = \frac{\pi^2}{6}$、$\zeta(4)$、$\zeta(0) = -\frac12$、$\zeta(-1) = -\frac1{12}$和$\zeta(-3) = \frac1{120}$，以及$0 < t < 40$在临界线上的六个零点。取$n = 60$，$Z$的变号点接近$14.13$、$21.02$和$25.01$，用二分法可把它们定位到$10^{-9}$的精度。@exr:gz-hardy-zeros要求进行这项计算。

::: check chk:gz-primes
1. 验证恒等式 $3 + 4 \cos \phi + \cos 2\phi = 2 (1 + \cos \phi)^2$。
2. 为什么@thm:gz-no-zeros-line的证明在$t = 0$处失效？
3. 哈代函数在$14.13$附近变号。为什么这能说明$\zeta$在临界线上有零点，而不仅是零点在它附近？
:::
