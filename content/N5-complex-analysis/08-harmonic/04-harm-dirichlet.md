---
title: 圆盘中的狄利克雷问题
---

圆周上连续函数的泊松积分在圆盘内是调和的。本节说明它在圆周上取给定的值，因此它解决了狄利克雷问题。

## 圆盘内的存在性

::: theorem thm:harm-dirichlet-disc (圆盘内的狄利克雷问题的解) {lean="none: Mathlib does not have the limit of the Poisson integral at the boundary; the proof is long"}
设$g$在$\mathbb{R}$上连续，周期为$2\pi$。在$\mathbb{D}$上取$u = P[g]$，在圆周上取$u(e^{i\theta}) = g(\theta)$。则$u$在$\mathbb{D}$上调和，且在$\bar{\mathbb{D}}$上连续。它是$\mathbb{D}$上以这些值为边界值的狄利克雷问题的唯一解。
:::

::: proof
@eq:harm-herglotz表明$u$在$\mathbb{D}$上调和。唯一性由@cor:harm-uniqueness得到。还需证明：当$z \to e^{i\theta_0}$时，$u(z) \to g(\theta_0)$。

设$\varepsilon > 0$，并设$M = \max |g|$。函数$g$一致连续，因此存在$\delta \in (0, \pi/2)$，使得当$|t - \theta_0| < 2\delta$时，$|g(t) - g(\theta_0)| < \varepsilon$。设$z = re^{i\theta}$，且$|\theta - \theta_0| < \delta$。由@prop:harm-kernel-properties的第2部分，
$$ u(z) - g(\theta_0) = \frac{1}{2\pi} \int_{\theta - \pi}^{\theta + \pi} P_r(\theta - t) \big( g(t) - g(\theta_0) \big) \, dt . $$
将积分拆开。在$|t - \theta| < \delta$处有$|t - \theta_0| < 2\delta$；由于$P_r > 0$且均值为$1$，这部分积分的绝对值至多为$\varepsilon$。在其余部分，$|g(t) - g(\theta_0)| \le 2M$，这部分积分的绝对值至多为$2M \max_{\delta \le |s| \le \pi} P_r(s)$。由@prop:harm-kernel-properties的第3部分，当$r$足够接近$1$时，它小于$\varepsilon$。因此，对所有在圆盘内且靠近$e^{i\theta_0}$的$z$，有$|u(z) - g(\theta_0)| < 2\varepsilon$。结合$g$在圆周上的连续性，可知$u$在$e^{i\theta_0}$处连续。
:::

该证明只用到核的三个性质。一族正函数，若均值为$1$，且质量集中在$0$附近，就称为近似单位。N8中还会遇到傅里叶级数理论中的其他近似单位。

## 有跳跃的边界值

当$g$仅分段连续时，积分$P[g]$仍有意义，且它仍在圆盘内调和。设$g = 1$在$(0, \pi)$上，$g = 0$在$(\pi, 2\pi)$上。计算（@exr:harm-step）可得
$$ P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{2r \sin\theta}{1 - r^2} . $$ {#eq:harm-step}
@fig:harm-radius展示了该函数在三个圆上的图像。在$g$的每个连续点，它趋于$g$。在两个跳跃点处，它取两侧单侧值的平均值$1/2$。

::: figure fig:harm-radius {fig=n5-harm-radius width=0.6}
圆上半部分边界值$u(re^{i\theta})$和下半部分边界值$1$的泊松积分，作为$0$函数关于$\theta \in [-\pi, \pi]$的函数，对于$r = 0.5$、$0.9$和$0.99$的情况。当$r \to 1$时，这些曲线趋近于阶跃函数。在$\theta = 0$和$\theta = \pm\pi$时，所有曲线都经过$1/2$。
:::

## 傅里叶级数图示

设$g$是三角多项式$g(t) = \sum_{|n| \le N} c_n e^{int}$。由@eq:harm-poisson-series，其泊松积分为$\sum_{|n| \le N} c_n r^{|n|} e^{in\theta}$。当$n \ge 0$时，项$r^n e^{in\theta}$为$z^n$；当$n < 0$时，它为$\bar z^{|n|}$。因此，以$g$为边界值的狄利克雷问题的解是关于$x$和$y$的多项式。将$g$中的$e^{int}$换成$z^n$、$e^{-int}$换成$\bar z^n$，即可求得它。

这也给出了@thm:harm-dirichlet-disc的第二个证明。由@cor:sw-trigonometric，存在实三角多项式$g_k$，使得$g_k \to g$一致成立。设$u_k$是圆周上满足$u_k = g_k$的调和多项式。由最大值原理，$\max_{\bar{\mathbb{D}}} |u_k - u_l| = \max |g_k - g_l|$。因此，$u_k$在$\bar{\mathbb{D}}$上构成一致柯西序列，其极限在$\bar{\mathbb{D}}$上连续，且在圆周上等于$g$。在圆盘内部，$u_k = P[g_k] \to P[g]$，所以该极限是$P[g]$。

## 一个从其实部出发的全纯函数

关于@eq:harm-herglotz的函数$H[g]$全纯，其实部为$P[g]$。这给出了由圆周上实部的值恢复全纯函数的方法。

::: proposition prop:harm-schwarz-formula (施瓦茨公式)
设$f$在包含$\bar{\mathbb{D}}$的开集上全纯，且$u = \operatorname{Re} f$。则对$z \in \mathbb{D}$
$$ f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, u(e^{it}) \, dt + i \operatorname{Im} f(0) . $$
:::

::: proof
两边都在$\mathbb{D}$上全纯。由@thm:harm-poisson-formula和@eq:harm-herglotz，它们的实部都是$u$。其差的实部为$0$，因此由@prop:hol-modulus-constant，它是一个纯虚常数。在$z = 0$处，积分是$u$的平均值，即$\operatorname{Re} f(0)$。所以在$z = 0$处，该差为$0$。
:::

::: lean prop:harm-schwarz-formula
:::

例如，设$u(e^{it}) = \cos t$。展开$\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$，然后逐项与$\cos t$相乘并积分。只有$n = 1$对应的项保留下来，积分值为$z$。因此，在圆周上实部为$\cos t$的全纯函数是$z + ic$，其中$c$为实数。

## 计算泊松积分

泊松积分的被积函数关于$t$的周期为$2\pi$。对$N$个等距点使用梯形法则正合适，见第4章（@prop:cif-trapezoid-error）。

::: algorithm alg:harm-poisson (泊松积分的梯形法则)
输入：边界值$g$，点$z = re^{i\theta}$，满足$r < 1$，以及节点数$N$。

1. 对$k = 0, \dots, N - 1$，取$t_k = 2\pi k/N$。
2. 返回 $\frac{1}{N} \sum_{k = 0}^{N - 1} P_r(\theta - t_k) \, g(t_k)$。
:::

下面的 Go 函数实现这一点。

```go file=examples/N5/poisson/poisson.go region=poisson
var s float64
for k := 0; k < n; k++ {
    t := 2 * math.Pi * float64(k) / float64(n)
    s += Kernel(r, phi-t) * g(t)
}
return s / float64(n), nil
```

$t \mapsto P_r(\theta - t)$的傅里叶系数为$r^{|n|} e^{-in\theta}$。因此，对于次数为$d$的三角多项式$g$，误差至多是一个常数乘以$r^{N - d}$；当$r$不接近$1$时，误差下降得很快。测试在三个点、取$N = 64$检查$u = x$、$x^2 - y^2$和$1 + 3x^2 y - y^3$；误差均小于$10^{-11}$。

有跳跃时，精度由核决定。$r = 1$附近的峰值宽度为$1 - r$，节点必须能分辨它。对于@eq:harm-step在$z = ir$处的阶跃，取$N = 64$时，$r = 0.9$处的误差为$2 \cdot 10^{-3}$；但在$r = 0.99$处得到的是$3.2$，而不是$0.997$。取$N = 256$时，$r = 0.99$处的误差仍为$0.17$。我们需要$N$远大于$1/(1 - r)$。

## 网格上的松弛法

第二种方法不用公式，且适用于任意区域。用步长为$h$的正方形网格覆盖圆盘。由@prop:hder-five-point可知，节点处调和函数的值接近其四个邻点值的平均。松弛法逐步使这一关系精确成立。

::: algorithm alg:harm-relax (雅可比松弛法)
输入：边界值$g$，正方形$[-1, 1]^2$上步长为$h = 2/m$的网格，以及一个容差。

1. 对开圆盘外的每个节点，固定其值为圆周上最近点处的边界值$g$。对圆盘内的每个节点，以$0$作为初值。
2. 将每个内部节点的值替换为其四个邻近节点旧值的平均值。
3. 重复步骤2，直到最大变化小于容差。
:::

```go file=examples/N5/poisson/poisson.go region=relax
var change float64
for i := 1; i < m; i++ {
    for j := 1; j < m; j++ {
        if !g.Inside[i][j] {
            continue
        }
        v := (g.U[i-1][j] + g.U[i+1][j] + g.U[i][j-1] + g.U[i][j+1]) / 4
        change = math.Max(change, math.Abs(v-g.U[i][j]))
        next[i][j] = v
    }
}
g.U, next = next, g.U
```

对于$g(t) = \cos 2t$，解是$x^2 - y^2$。取$m = 20$、$40$和$80$，容差为$10^{-10}$，则需要$309$、$1141$和$4171$次扫掠，节点处的最大误差分别为$0.057$、$0.040$和$0.020$。误差为$h$量级。它来自靠近圆周的节点：这些节点取的是距离至多为$h$的点的边界值。扫掠次数按$m^2$的规律增长。对圆形区域，泊松积分法更快、更精确；对其他区域，迭代松弛法仍然有效。

::: check chk:harm-dirichlet
1. 在圆盘内求解狄利克雷问题，边界值为$\sin^2 \theta$。
2. 找出在$\mathbb{D}$上全纯的$f$，使其在圆周上满足$\operatorname{Re} f = \cos 2\theta + \sin \theta$，且满足$f(0) = 0$。
3. 使用@eq:harm-step求$u(0)$，并求$u(ir)$当$r \to 1$时的极限。
:::
