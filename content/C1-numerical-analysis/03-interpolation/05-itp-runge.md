---
title: 龙格现象与切比雪夫点
---

这个Go示例用$n = 10, 20, 40$次多项式对龙格函数$f(x) = 1/(1 + 25 x^2)$在$[-1, 1]$上插值。它输出$n$（等距节点上的最大误差）、切比雪夫点上的最大误差，以及本节定义的两个数$\Lambda_n$，各对应一组节点：

```text
10  1.916e+00  1.322e-01  2.990e+01  2.4210
20  5.982e+01  1.774e-02  1.099e+04  2.8678
40  1.046e+05  3.399e-04  4.692e+09  3.3105
```

在等距节点上误差无限增长，尽管$f$在整个实轴上解析。这种区间端点附近的发散称为**龙格现象**[@runge1901]。误差公式@eq:itp-error揭示了部分原因：$f$的导数按$(n + 1)! \, 5^{n + 1}$增长，且$\lvert \ell \rvert$在两端间隙处很大。另一个原因是，等距插值会放大数据中的每一个误差，包括最佳逼近的误差和舍入误差。

## 勒贝格常数

::: definition def:itp-lebesgue-constant (勒贝格函数与勒贝格常数)
设$x_0, \dots, x_n$是$[a, b]$中的互异点，其拉格朗日基函数为$\ell_0, \dots, \ell_n$。这些点的**勒贝格函数**是$\lambda_n(x) = \sum_{j = 0}^{n} \lvert \ell_j(x) \rvert$，**勒贝格常数**是$\Lambda_n = \max_{x \in [a, b]} \lambda_n(x)$。
:::

::: lean def:itp-lebesgue-constant
:::

设$I_n f$为$f$在这些点上的插值函数。若每个值$f_j$的变化至多为$\varepsilon$，则$I_n f$的变化为$\sum_j \delta_j \ell_j$，其大小至多为$\Lambda_n \varepsilon$，且存在符号选择可达到此值。因此$\Lambda_n$是线性映射$I_n$在$C[a, b]$上以一致范数定义的范数：它是插值的条件数。由于$\sum_j \ell_j = 1$，恒有$\Lambda_n \ge 1$。对于两个点$a, b$，函数$\ell_0, \ell_1$在$[a, b]$上为正，故$\Lambda_1 = 1$。

::: theorem thm:itp-lebesgue (勒贝格不等式)
设$p^*$是$f \in C[a, b]$在$\mathcal{P}_n$中关于一致范数的最佳逼近。则
$$ \lVert f - I_n f \rVert_\infty \le (1 + \Lambda_n) \, \lVert f - p^* \rVert_\infty . $$ {#eq:itp-lebesgue}
:::

::: proof
映射$I_n$再现$\mathcal{P}_n$中的函数，所以$I_n p^* = p^*$。于是$f - I_n f = (f - p^*) - I_n (f - p^*)$，并且对每个$g$都有$\lVert I_n g \rVert_\infty \le \Lambda_n \lVert g \rVert_\infty$。
:::

::: lean thm:itp-lebesgue
:::

由魏尔斯特拉斯定理（@thm:weierstrass-approximation），$\lVert f - p^* \rVert_\infty \to 0$。所以当$\Lambda_n$较小时，插值几乎与最佳逼近一样好。@fig:itp-lebesgue比较了两组各10个点的勒贝格函数。

::: figure fig:itp-lebesgue {fig=c1-itp-lebesgue width=0.9}
$[-1, 1]$上10个点的勒贝格函数。黑色：等距点，在两端间隙处达到$\Lambda_9 = 17.85$。强调色：切比雪夫点，达到$\Lambda_9 = 2.36$，各拱形高度几乎相等。两个函数在各自的节点处都等于$1$。
:::

当$n$增大时，这两个常数表现出不同的行为[@trefethen2019, 第15章]。对于等间距的点
$$ \Lambda_n \sim \frac{2^{n + 1}}{e \, n \log n} , $$
以及下一小节的切比雪夫点
$$ \Lambda_n = \frac{2}{\pi} \log n + 0.9625 + O(n^{-1}), \qquad \Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1 . $$
@fig:itp-lebesgue-growth 展示了两者。没有任何一组点能比切比雪夫点好多少：对任意 $n + 1$ 个点，$\Lambda_n \ge \frac{2}{\pi} \log(n + 1) + 0.52$。所以对任意节点选择，都有 $\Lambda_n \to \infty$；并且对每一个固定的节点族，都存在一个连续函数 $f$，其插值不收敛。这并不违背魏尔斯特拉斯定理：好的多项式确实存在，但在固定节点上插值未必能找到它们。

::: figure fig:itp-lebesgue-growth {fig=c1-itp-lebesgue-growth width=0.9}
勒贝格常数 $\Lambda_n$ 随 $n$ 的变化，以十的幂为尺度。黑点：等距点，在 $n = 50$ 处约为 $4 \cdot 10^{12}$。彩色的点：切比雪夫点，低于 $3.5$。虚线是两条渐近公式。
:::

## 切比雪夫点

::: definition def:itp-chebyshev-points (切比雪夫点)
次数为 $n$ 的**切比雪夫点**是 $x_j = \cos(j \pi/n)$，$j = 0, \dots, n$，位于 $[-1, 1]$ 上。在 $[a, b]$ 上，它们是 $\frac{a + b}{2} + \frac{b - a}{2} \cos(j \pi/n)$。
:::

::: lean def:itp-chebyshev-points
:::

它们是单位圆上半圆上 $n + 1$ 个等距点在轴上的投影，如 @fig:itp-chebyshev-points 所示。它们也是切比雪夫多项式 $T_n(\cos \theta) = \cos n \theta$ 取极值 $\pm 1$ 的点。两端附近的间隙约为 $\pi^2/(2 n^2)$；中间的间隙约为 $\pi/n$。

::: figure fig:itp-chebyshev-points {fig=c1-itp-chebyshev-points width=0.7}
$n = 10$ 的切比雪夫点。十一个点把上半圆分成弧长为 $\pi/10$ 的弧段；它们的投影（彩色）向 $\pm 1$ 靠拢。
:::

::: proposition prop:itp-weights-chebyshev (切比雪夫点的节点多项式及其权重) {lean="none: the statement uses the barycentric weights of the Chebyshev points, which this library has not stated yet"}
对于次数 $n \ge 1$、且 $x = \cos \theta$ 的切比雪夫点，
$$ \ell(x) = -2^{1 - n} \sin \theta \, \sin n \theta , $$
所以 $\lvert \ell(x) \rvert \le 2^{1 - n}$ 在 $[-1, 1]$ 上成立。重心权重与 $(-1)^{j} \delta_j$ 成正比，其中 $\delta_0 = \delta_n = \frac{1}{2}$，其余为 $\delta_j = 1$。
:::

::: proof
函数 $U(\cos \theta) = \sin n \theta/\sin \theta$ 是关于 $\cos \theta$ 的 $n - 1$ 次多项式，首项系数为 $2^{n - 1}$，这一点可由 $\sin (k + 1) \theta + \sin (k - 1) \theta = 2 \cos \theta \sin k \theta$ 归纳得出。它的零点是 $x_1, \dots, x_{n - 1}$。所以 $\ell(x) = 2^{1 - n} (x^2 - 1) \, U(x)$，而 $x^2 - 1 = -\sin^2 \theta$ 给出了公式。接下来，由 $dx/d\theta = -\sin \theta$ 得到
$$ \ell'(x) = 2^{1 - n} \, \frac{\cos \theta \, \sin n \theta + n \sin \theta \cos n \theta}{\sin \theta} . $$
当 $\theta_j = j \pi/n$ 且 $0 < j < n$ 时，有 $\sin n \theta_j = 0$ 和 $\cos n \theta_j = (-1)^{j}$，所以 $\ell'(x_j) = 2^{1 - n} n (-1)^{j}$。当 $\theta \to 0$ 时，该分式趋于 $2n$；当 $\theta \to \pi$ 时，它趋于 $2n (-1)^{n}$。由于 $w_j = 1/\ell'(x_j)$，所有插值权重都是 $2^{n - 1}/n$ 倍的 $(-1)^{j} \delta_j$。
:::

第二个重心公式 @eq:itp-bary 中公共因子会被约去，所以计算权重 $(-1)^{j} \delta_j$ 不费劲，也不会溢出。界 $2^{1 - n}$ 是 @fig:itp-node-polynomial 中最高切比雪夫拱的高度。程序从 1 向下生成各点，直到 $-1$；`ChebyshevWeights` 返回 $(-1)^{j} \delta_j$。

```go file=examples/C1/interp/interp.go region=chebyshev-points
x := make([]float64, n+1)
for j := 0; j <= n; j++ {
    x[j] = math.Cos(float64(j) * math.Pi / float64(n))
}
return x
```

这些权重也给出了一个证明：$\Lambda_n$ 的增长只像 $\log n$ 那样。

::: proposition prop:itp-chebyshev-log (对数界) {lean="none: the proof needs a bound of a sum of cotangents by a logarithm, and it is long"}
对于次数 $n \ge 1$ 的切比雪夫点，$\Lambda_n \le 2 \log n + 2 + 2\pi$。
:::

::: proof
令 $x = \cos \theta$，其中 $0 \le \theta \le \pi$。由 @eq:itp-lj-from-ell 和上面的命题，得 $\lvert \ell_j(x) \rvert = \delta_j \lvert \sin \theta \sin n \theta \rvert / (n \lvert \cos \theta - \cos \theta_j \rvert)$。写成 $\cos \theta - \cos \theta_j = -2 \sin \frac{\theta + \theta_j}{2} \sin \frac{\theta - \theta_j}{2}$。由于 $\sin$ 在 $[0, \pi]$ 上是凹函数，有 $\sin \frac{\theta + \theta_j}{2} \ge \frac{1}{2} \sin \theta$。对 $\lvert t \rvert \le \pi$ 取 $\lvert \sin (t/2) \rvert \ge \lvert t \rvert/\pi$，得到
$$ \lvert \ell_j(x) \rvert \le \frac{\pi \lvert \sin n \theta \rvert}{n \lvert \theta - \theta_j \rvert} . $$
此外，$\lvert \sin n \theta \rvert = \lvert \sin n (\theta - \theta_j) \rvert \le n \lvert \theta - \theta_j \rvert$。令 $s = n \theta/\pi$，则 $\lvert \ell_j(x) \rvert \le \min(\pi, 1/\lvert s - j \rvert)$。在 $s$ 旁边最接近的两个下标 $j$ 最多贡献 $2\pi$。在每一侧，其余下标都满足 $\lvert s - j \rvert \ge 1, 2, \dots$，所以它们最多贡献 $2 (1 + \frac{1}{2} + \dots + \frac{1}{n}) \le 2 (1 + \log n)$。
:::

该程序通过在每个区间内采样$\lambda_n$，并用黄金分割搜索优化最大的采样值来求得$\Lambda_n$。

```go file=examples/C1/interp/interp.go region=lebesgue
w := Weights(x)
f := func(t float64) float64 { return LebesgueFunction(x, w, t) }
for i := 0; i+1 < len(x); i++ {
    h := (x[i+1] - x[i]) / float64(m)
    best := 1
    for k := 1; k < m; k++ {
        if f(x[i]+float64(k)*h) > f(x[i]+float64(best)*h) {
            best = k
        }
    }
    a, b := x[i]+float64(best-1)*h, x[i]+float64(best+1)*h
    g := (math.Sqrt(5) - 1) / 2
    for b-a > 1e-13*(1+math.Abs(a)) { // golden section on [a, b]
        c, d := b-g*(b-a), a+g*(b-a)
        if f(c) > f(d) {
            b = d
        } else {
            a = c
        }
    }
    if v := f((a + b) / 2); v > lam {
        lam, at = v, (a+b)/2
    }
}
return lam, at
```

## 在切比雪夫点上的收敛性

在切比雪夫点上，龙格现象消失了。如果 $f$ 在 $[-1, 1]$ 的一个邻域内解析，则误差按 $\rho^{-n}$ 下降，其中 $\rho > 1$ 取决于到最近奇点的距离；第四章证明了这一点。对龙格函数来说，极点在 $\pm i/5$，给出 $\rho = \frac{1}{5} + \sqrt{1 + 1/25} \approx 1.22$。对光滑性较差的函数，@eq:itp-lebesgue 与最佳逼近的收敛速度仍然保证收敛：对 $f(x) = \lvert x \rvert$，误差约为 $0.6/n$。@fig:itp-convergence 展示了这三种情形。

::: figure fig:itp-convergence {fig=c1-itp-convergence width=0.9}
$n$ 次插值在 $[-1, 1]$ 上的最大误差，以十的幂为尺度。黑点：龙格函数在等距点上的情况，在 $n = 60$ 时高于 $10^{8}$。彩色的点：龙格函数在切比雪夫点上的情况，按虚线 $\rho^{-n}$ 的斜率下降，直到 $10^{-15}$ 附近的舍入水平。空心点：$\lvert x \rvert$ 在切比雪夫点上的情况，约为 $0.6/n$。
:::

一个反例：增加节点未必有帮助，即使在切比雪夫点上也是如此。因为对每一组节点都有$\Lambda_n \to \infty$，所以存在一个连续函数$f$，它在切比雪夫点上的插值多项式不收敛。由@eq:itp-lebesgue、@prop:itp-chebyshev-log以及利普希茨函数$f$的界$\lVert f - p^* \rVert_\infty = O(1/n)$（杰克逊定理），这样的$f$不可能是利普希茨连续的。对于练习中的函数，切比雪夫点上的重心公式在$n$达数千时是稳定的[@higham2004]，它是在区间上做插值的标准方法。

::: pitfall pit:itp-equispaced-data
等间距网格上的数据很常见。不要用一个高次多项式拟合所有数据：$\Lambda_n$的增长速度如同$2^{n}$，因此即使数据的舍入误差也会在$n = 40$处被$10^{9}$放大。应改用样条（@sec:itp-splines）或在每一段上使用低次多项式。
:::

::: check chk:itp-runge
1. 证明：对任意一组点成立 $\Lambda_n \ge 1$。
2. 写出二次切比雪夫点及其重心权重，并写出$f$在这些点上的插值多项式。
3. 由@eq:itp-lebesgue可知，以41个切比雪夫点进行插值，其误差比次数为40的最佳逼近函数差多少？
:::
