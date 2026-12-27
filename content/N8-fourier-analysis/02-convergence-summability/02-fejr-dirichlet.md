---
title: 狄利克雷核
---

::: definition def:fejr-dirichlet-kernel (狄利克雷核)
对$N \ge 0$，**狄利克雷核**是三角多项式
$$ D_N(t) = \sum_{n=-N}^{N} e^{int} = 1 + 2 \sum_{k=1}^{N} \cos kt . $$
:::

::: lean def:fejr-dirichlet-kernel
:::

它是 N3 中@eq:baire-dirichlet-kernel的核，第一章写出了$S_N f = D_N * f$。

::: proposition prop:fejr-dirichlet-formula (用卷积表示部分和) {lean="none: Mathlib has no Dirichlet kernel and no partial sums as a convolution"}
设$f$在圆上可积且$N \ge 0$。

1. $S_N f = D_N * f$，即对每一个$\theta$都有$S_N f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - t) D_N(t) \, dt$。
2. $D_N(t) = \dfrac{\sin \big( (N + \frac12) t \big)}{\sin \frac{t}{2}}$对于$t \notin 2\pi\mathbb{Z}$，和$D_N(2\pi k) = 2N + 1$。
3. $D_N$是实数且为偶函数，且$\frac{1}{2\pi} \int_{-\pi}^{\pi} D_N(t) \, dt = 1$。
:::

::: proof
第1部分和第2部分是第一章的公式$S_N f = D_N * f$和@eq:baire-dirichlet-kernel。

$\pm n$的各项之和为$2 \cos nt$，其平均值为$0$。
:::

@fig:fejr-dirichlet展示了$D_5$和$D_{10}$，且@alg:fejr-kernels计算核函数。

::: figure fig:fejr-dirichlet {fig=n8-fejr-dirichlet width=0.95}
狄利克雷核$D_5$和$D_{10}$在$[-\pi, \pi]$上的表现，峰值位于$11$和$21$处，对应位置为$0$，包络线为$\pm 1/\sin \frac{t}{2}$（虚线）。两者均具有平均值$1$，且均取负值。
:::

::: algorithm alg:fejr-kernels (用闭式表示三个核)
1. 已知$N$或$r$及一点$t$
2. 如果 $|\sin \frac{t}{2}| < 10^{-12}$，返回 $D_N(0) = 2N + 1$ 和 $F_N(0) = N + 1$
3. 否则返回$D_N(t) = \sin \big( (N + \frac12) t \big) / \sin \frac{t}{2}$和$F_N(t) = \sin^2 \big( \frac{(N+1) t}{2} \big) / \big( (N + 1) \sin^2 \frac{t}{2} \big)$
4. 对$0 \le r < 1$，返回$P_r(t) = (1 - r^2) / (1 - 2r \cos t + r^2)$
:::

```go file=examples/N8/kernels/kernels.go region=kernels
func Dirichlet(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(2*n + 1)
    }
    return math.Sin((float64(n)+0.5)*t) / s
}

func Fejer(n int, t float64) float64 {
    s := math.Sin(t / 2)
    if math.Abs(s) < 1e-12 {
        return float64(n + 1)
    }
    u := math.Sin(float64(n+1) * t / 2)
    return u * u / (float64(n+1) * s * s)
}

func Poisson(r, t float64) float64 {
    return (1 - r*r) / (1 - 2*r*math.Cos(t) + r*r)
}
```

测验检验$D_N(0) = 2N + 1$和$F_N(0) = N + 1$，即闭式与余弦和的对比，以及均值$1$。

## 勒贝格常数

阶数为$N$的勒贝格常数是$|D_N|$的平均值。
$$ L_N = \lVert D_N \rVert_1 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_N(t)| \, dt . $$
由第1部分、$|S_N f(\theta)| \le L_N \lVert f \rVert_\infty$及性质N3可知，$f \mapsto S_N f(0)$在实数$C(\mathbb{T})$上具有范数$L_N$，依此类推$C(\mathbb{T})$（@prop:baire-lebesgue-constants）。

::: example ex:fejr-lebesgue-bounds ($L_N$的大小)
对于$N \ge 1$，
$$ \frac{4}{\pi^2} \log(N + 1) \le L_N \le 1 + \log \big( \pi (N + \tfrac12) \big) . $$ {#eq:fejr-lebesgue-bounds}
左边不等式是 @eq:baire-lebesgue-constants。对于右边不等式，$D_N$是偶函数且在 $[0, \pi]$上满足 $\sin \frac{t}{2} \ge \frac{t}{\pi}$，由凹性可知。所以
$$ L_N = \frac{1}{\pi} \int_0^\pi \frac{|\sin (N + \frac12) t|}{\sin \frac{t}{2}} \, dt \le \int_0^\pi \frac{|\sin (N + \frac12) t|}{t} \, dt . $$
设 $a = 1/(N + \frac12)$。在 $[0, a]$ 上，被积函数至多为 $N + \frac12$，因此该部分至多为 $1$。在 $[a, \pi]$ 上，它至多为 $\frac1t$，积分值为 $\log(\pi / a)$。
:::

N7中的@alg:omap-lebesgue在程序包里复述了一句，给出$L_{10} = 2.2234$和$L_{100} = 3.1388$。差值$L_N - \frac{4}{\pi^2} \log N$在$N = 100$和$N = 1000$处接近$1.27$，所以$\frac{4}{\pi^2}$是正确的常数（@fig:fejr-lebesgue）。

::: figure fig:fejr-lebesgue {fig=n8-fejr-lebesgue width=0.95}
勒贝格常数 $L_N$ 对于 $N = 1, \dots, 100$（点）与 $\frac{4}{\pi^2} \log N$ 和 $\frac{4}{\pi^2} \log N + 1.27$（曲线）。
:::

## 狄利克雷核为何失效

第2.4节表明，三个性质迫使收敛：均值$1$，对$|K_N|$中各均值的共同上界，以及每组中离开的质量$\delta \le |t| \le \pi$。狄利克雷核仅有第一个性质。

::: check chk:fejr-dirichlet
1. 写出$D_1(t) = 1 + 2 \cos t$并求其零点于$[-\pi, \pi]$中。将结果与闭式解$\frac{2\pi j}{2N + 1}$的零点进行对比。
2. 设$f(\theta) = e^{ik\theta}$。按卷积的定义计算$D_N * f$，并验证：当$|k| \le N$时结果为$f$，当$|k| > N$时结果为$0$。
3. 为什么对每个$N$都有$L_N \ge 1$？
:::
