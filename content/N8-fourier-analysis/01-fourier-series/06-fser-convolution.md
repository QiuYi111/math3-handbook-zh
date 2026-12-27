---
title: 圆上的卷积
---

N6 定义了$\mathbb{R}^n$上两个可积函数的卷积（@def:fub-convolution）。在圆上，同样的积分在一个周期上进行，测度为$d\varphi / 2\pi$。

::: definition def:fser-convolution (圆上的卷积)
设 $f, g \in L^1(\mathbb{T})$。函数 $f$ 与 $g$ 在圆上的**卷积**为
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) \, g(\varphi) \, d\varphi $$ {#eq:fser-convolution}
在每个使积分绝对收敛的$\theta$处。
:::

::: lean def:fser-convolution
:::

由@eq:fser-shift可知，$f * g$的周期为$2\pi$，且积分可沿任意长度为$2\pi$的区间进行。

::: theorem thm:fser-convolution (圆上的卷积) {lean="none: Mathlib has no convolution on the circle and no transform of a convolution of coefficients"}
设 $f, g, k \in L^1(\mathbb{T})$。

1. 积分@eq:fser-convolution对几乎每一个$\theta$绝对收敛，且$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$。
2. $\widehat{f * g}(n) = \hat f(n) \, \hat g(n)$ 对所有 $n \in \mathbb{Z}$。
3. $f * g = g * f$和$(f * g) * k = f * (g * k)$几乎处处成立。
4. 若$g \in L^\infty(\mathbb{T})$，则@eq:fser-convolution在每一个$\theta$处收敛，$f * g$连续，且$\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$。若$g \in L^p(\mathbb{T})$与$1 \le p \le \infty$，则$\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$。
:::

::: proof
我们证明第1和第2部分。@exr:fser-convolution-proof证明了第3和第4部分。

1. 函数$(\theta, \varphi) \mapsto f(\theta - \varphi) g(\varphi)$在$[-\pi, \pi]^2$上是可测的，如同在@prop:fub-convolution-l1的证明中所示。由Tonelli定理（@thm:fub-tonelli）及@eq:fser-shift，
$$ \frac{1}{4\pi^2} \int_{-\pi}^{\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi)| \, |g(\varphi)| \, d\theta \, d\varphi = \frac{1}{2\pi} \int_{-\pi}^{\pi} |g(\varphi)| \, \lVert f \rVert_1 \, d\varphi = \lVert f \rVert_1 \lVert g \rVert_1 . $$
另一种顺序下，左边是$\frac{1}{2\pi} \int \big( \frac{1}{2\pi} \int |f(\theta - \varphi)| |g(\varphi)| \, d\varphi \big) d\theta$。因此，对于几乎每一个$\theta$，内层积分是有限的，且$|f * g|$至多等于内层积分。这给出了上界。
2. $e^{-i n \theta} = e^{-i n (\theta - \varphi)} e^{-i n \varphi}$。由第1部分可知，函数$f(\theta - \varphi) g(\varphi) e^{-i n \theta}$在正方形上可积，因此福比尼定理（@thm:fub-fubini）允许我们先对$\theta$进行积分：
$$ \widehat{f * g}(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} g(\varphi) e^{-i n \varphi} \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) e^{-i n (\theta - \varphi)} \, d\theta \Big) d\varphi = \hat g(n) \, \hat f(n) , $$
其中内层积分由@eq:fser-shift等于$\hat f(n)$。
:::

## 部分和与核函数

函数$e_m$选取一个系数：
$$ (e_m * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m (\theta - \varphi)} f(\varphi) \, d\varphi = \hat f(m) \, e^{i m \theta} . $$
将$|m| \le N$相加可将部分和@eq:fser-partial-sum表示为卷积。
$$ S_N f = D_N * f , \qquad D_N(\theta) = \sum_{|n| \le N} e^{i n \theta} . $$ {#eq:fser-partial-sum-kernel}
三角多项式$D_N$称为狄利克雷核。第二章给出了它的闭式表达，并通过它研究了$S_N f$的收敛性。

同样地，N5 把函数$g$在圆上的泊松积分定义为$P[g](r e^{i \theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) g(t) \, dt$（@def:harm-poisson-integral）。它就是$(P_r * g)(\theta)$。由第2部分和@prop:fser-poisson-coefficients，它的系数是$r^{|n|} \hat g(n)$。所以$P_r * g$是$g$的级数，其中乘入了因子$r^{|n|}$；当$r \to 1$时，这些因子趋于$1$。

## 磨光

设$0 < \delta < \pi$，令帽函数$h_\delta$在$|\theta| < \delta$时取$\frac{2\pi}{\delta} (1 - |\theta|/\delta)$，在$[-\pi, \pi]$上的其他位置取$0$。它连续，$h_\delta \ge 0$，均值为$\hat h_\delta(0) = 1$。对$n \ne 0$，
$$ \hat h_\delta(n) = \frac{1}{\delta} \int_{-\delta}^{\delta} \Big( 1 - \frac{|\theta|}{\delta} \Big) \cos n\theta \, d\theta = \Big( \frac{\sin(n \delta / 2)}{n \delta / 2} \Big)^2 , $$ {#eq:fser-hat}
这是分部积分的结果。此时$f * h_\delta$是$f$在$[\theta - \delta, \theta + \delta]$上的平均，权重在$\theta$处最大。由于$h_\delta$有界，第4部分说明它对每个$f \in L^1(\mathbb{T})$都连续。@fig:fser-convolution对阶梯函数说明了这一点。

::: figure fig:fser-convolution {fig=n8-fser-convolution width=0.95}
左：帽函数$h_\delta$（$\delta = 0.5$），峰值$2\pi/\delta \approx 12.57$，均值$1$。右：阶梯函数$f = \mathbf{1}_{(-\pi/2, \pi/2)}$和$f * h_\delta$。卷积在$[-\pi/2 + \delta, \pi/2 - \delta]$上等于$1$，在$\pi/2 + \delta \le |\theta| \le \pi$时等于$0$。在每段斜坡上，它在新$f$的跳跃处经过$\frac12$，并在$\pi/2 + \delta/2$处等于$\frac18$。
:::

$f * h_\delta$的系数是$\hat f(n) \hat h_\delta(n)$。由@eq:fser-hat，它们至多是$4 |\hat f(n)| / (n \delta)^2$，所以磨光表现为更快的衰减。

## 计算卷积

在$\theta_j = 2\pi j / M$处对$f$和$g$进行采样，并将@eq:fser-convolution应用梯形法则，得到循环和$\frac{1}{M} \sum_{k} f(\theta_{j - k}) g(\theta_k)$，其中下标$j - k$取模$M$。离散变换将这个和转化为积，正如第2部分对积分所做的那样。

::: algorithm alg:fser-convolution (用离散变换进行卷积)
1. 函数$f$和$g$在$\mathbb{T}$上的取值，样本数量$M$
2. 对于$j = 0, \dots, M - 1$：
3. | $x_j \leftarrow f(\theta_j)$, $y_j \leftarrow g(\theta_j)$, 其中 $\theta_j = 2\pi j / M$
4. $a \leftarrow$系数 @eq:fser-trapezoid的 $x$，$b \leftarrow$那些的 $y$，对于 $n = 0, \dots, M - 1$
5. 对于$n = 0, \dots, M - 1$：$a_n \leftarrow a_n b_n$
6. 对于$j = 0, \dots, M - 1$：$w_j \leftarrow \sum_{n} a_n e^{2\pi i j n / M}$
7. 返回 $w_0, \dots, w_{M - 1}$，$(f * g)(\theta_j)$的近似值
:::

```go file=examples/N8/fseries/fseries.go region=convolution
x := make([]complex128, M)
y := make([]complex128, M)
for j := 0; j < M; j++ {
    theta := 2 * math.Pi * float64(j) / float64(M)
    x[j], y[j] = complex(f(theta), 0), complex(g(theta), 0)
}
a, b := dft(x, false), dft(y, false)
for n := range a {
    a[n] *= b[n] // the coefficient of f * g is the product
}
h := dft(a, true)
out := make([]float64, M)
for j := range out {
    out[j] = real(h[j])
}
```

第4至6步得到$w_j = \frac{1}{M} \sum_k x_{j-k} y_k$，由离散指数的正交性得出。

::: check chk:fser-convolution
1. 设$f$为方波。求$e_2 * f$和$e_1 * f$。
2. 证明 $S_N(S_M f) = S_{\min(N, M)} f$ 对于 $f \in L^1(\mathbb{T})$。
3. 设$f$为方波。求$f * f$的系数，并与三角波的系数进行比较。
:::
