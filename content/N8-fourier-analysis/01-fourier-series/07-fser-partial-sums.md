---
title: 唯一性与绝对收敛
---

## 唯一性

::: theorem thm:fser-uniqueness (系数的唯一性) {lean="none: Mathlib has uniqueness of coefficients in L2 by the Hilbert basis but not in L1"}
设 $f \in L^1(\mathbb{T})$ 与 $\hat f(n) = 0$ 对所有 $n \in \mathbb{Z}$ 成立。则 $f = 0$ 几乎处处成立。因此，两个具有相同系数的 $L^1(\mathbb{T})$ 函数几乎处处相等。
:::

::: proof
*第一步：连续函数。* 设$g$在$\mathbb{T}$上连续，且对所有$n$有$\hat g(n) = 0$。则对所有$n$有$g \in L^2(\mathbb{T})$和$\langle e_n, g \rangle = \hat g(n) = 0$。由@thm:hilb-trig-complete可知系统$(e_n)$是完备的，因此$\lVert g \rVert_2 = 0$。一个具有$\int |g|^2 = 0$的连续函数在处处是$0$。

*第二步：平滑。* 设 $0 < \delta < \pi$，设 $h_\delta$为第1.6节中的帽子函数。由 @thm:fser-convolution知，$f * h_\delta$是连续的，其系数为 $\hat f(n) \hat h_\delta(n) = 0$。由第一步知，$f * h_\delta = 0$。

*第3步：极限。* 因为$h_\delta \ge 0$的均值是$1$，且在$\delta \le |\varphi| \le \pi$处为零，
$$ (f * h_\delta)(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\delta}^{\delta} \big( f(\theta - \varphi) - f(\theta) \big) h_\delta(\varphi) \, d\varphi $$
对几乎每一个 $\theta$。取绝对值，将在 $\theta$上积分，并利用托尔尼定理改变积分顺序：
$$ \lVert f * h_\delta - f \rVert_1 \le \frac{1}{2\pi} \int_{-\delta}^{\delta} \lVert f(\cdot - \varphi) - f \rVert_1 \, h_\delta(\varphi) \, d\varphi \le \sup_{|\varphi| \le \delta} \lVert f(\cdot - \varphi) - f \rVert_1 . $$
由 @lem:fser-translation 可知，右边在 $\delta \to 0$ 下趋于 $0$。由于 $f * h_\delta = 0$，左边对每一个 $\delta$ 都是 $\lVert f \rVert_1$。因此得 $\lVert f \rVert_1 = 0$。
:::

## 绝对收敛

::: theorem thm:fser-absolute-convergence (可求和的系数) {lean="none: this library has it only for a continuous function, not for an integrable one"}
设 $f \in L^1(\mathbb{T})$ 与 $\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$。则 $S_N f$ 在 $\mathbb{T}$ 上一致收敛于一个连续函数 $g$，且在 $f = g$ 处几乎处处收敛。若 $f$ 连续，则 $S_N f \to f$ 一致收敛。
:::

::: proof
各项$\hat f(n) e^{i n \theta}$有界$|\hat f(n)|$，其和有限。对实部与虚部分别应用M判别法（@thm:weierstrass-m-test），得$S_N f$一致收敛于函数$g$。该函数由@thm:nsp-uniform-limit知连续。对固定的$m$，有$S_N f(\theta) e^{-i m \theta} \to g(\theta) e^{-i m \theta}$一致成立，因此由@thm:uniform-limit-integral和@eq:fser-orthogonality
$$ \hat g(m) = \lim_{N \to \infty} \frac{1}{2\pi} \int_{-\pi}^{\pi} S_N f(\theta) e^{-i m \theta} \, d\theta = \hat f(m) . $$
由@thm:fser-uniqueness知，$f = g$几乎处处成立。若$f$连续，则$f - g$连续且$0$几乎处处成立，因此$f = g$处处成立。
:::

::: corollary cor:fser-c2-convergence (光滑函数的收敛性) {lean="none: a rate of uniform convergence of partial sums; Mathlib has no such bound"}
设 $f \in C^1(\mathbb{T})$ 由 $f'$ 段分段 $C^1$。则对 $N \ge 1$
$$ \sup_{\theta} |f(\theta) - S_N f(\theta)| \le \frac{2 \lVert f'' \rVert_1}{N} . $$
:::

::: proof
由@prop:fser-decay与$k = 2$，得$|\hat f(n)| \le \lVert f'' \rVert_1 / n^2$对$n \ne 0$成立，因此系数可求和且$f = \sum \hat f(n) e_n$一致收敛。所以$|f - S_N f| \le \sum_{|n| > N} |\hat f(n)| \le 2 \lVert f'' \rVert_1 \sum_{n > N} n^{-2}$。由于$n^{-2} < \int_{n-1}^{n} x^{-2} \, dx$，最后一项和小于$\int_N^\infty x^{-2} \, dx = 1/N$。
:::

## 三角波

三角波是连续且分段$C^1$的，其奇$n$项的系数$\pi/2$和$-2/(\pi n^2)$可求和。由@thm:fser-absolute-convergence可知，其级数一致收敛于该三角波：
$$ |\theta| = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ odd}} \frac{\cos k \theta}{k^2} \qquad (|\theta| \le \pi) . $$ {#eq:fser-triangle-sum}

::: corollary cor:fser-odd-squares (平方倒数之和)
$$ \sum_{k \text{ odd}} \frac{1}{k^2} = \frac{\pi^2}{8} , \qquad \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
将$\theta = 0$代入@eq:fser-triangle-sum：$0 = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ odd}} k^{-2}$。对于第二个和，偶数项是$\sum_m (2m)^{-2} = \frac14 \sum_n n^{-2}$。所以$\frac34 \sum_n n^{-2} = \pi^2/8$。
:::

::: lean cor:fser-odd-squares
:::

N7 用锯齿波的帕塞瓦尔恒等式求出了第二个和（@prop:hilb-basel）。这里它是从某一点的收敛性得到的。部分和的误差是
$$ |\theta| - S_N(\theta) = -\frac{4}{\pi} \sum_{k \text{ odd}, \, k > N} \frac{\cos k\theta}{k^2} , $$
它的大小在$\theta = 0$和$\theta = \pm \pi$处最大，此时所有余弦值均为$\pm 1$。因此上界误差为$\frac{4}{\pi} \big( \frac{\pi^2}{8} - \sum_{k \text{ odd}, \, k \le N} k^{-2} \big)$。@fig:fser-triangle展示了各项的和及其误差。

::: figure fig:fser-triangle {fig=n8-fser-triangle width=0.95}
左图：三角波 $|\theta|$（黑色）及其部分和 $S_1$（虚线）、$S_5$（点线）和 $S_{10}$（实线）。右图：相同样式下的误差 $|\theta| - S_N$。每个误差在 $0$ 和 $\pm\pi$ 处最大，上确界误差为 $0.2976$、$0.1052$ 和 $0.0635$。由于偶数系数为 $0$、$S_{10} = S_9$。
:::

::: algorithm alg:fser-partial-sum (某点处的部分和)
1. 系数$c_n$对于$|n| \le N$，阶数$N$，一点$\theta$
2. $s \leftarrow c_0$
3. 对于$n = 1, \dots, N$：
4. | $s \leftarrow s + c_n e^{i n \theta} + c_{-n} e^{-i n \theta}$
5. 返回 $s$
:::

```go file=examples/N8/fseries/fseries.go region=partialsum
s := c(0)
for n := 1; n <= N; n++ {
    s += c(n)*cmplx.Rect(1, float64(n)*theta) + c(-n)*cmplx.Rect(1, -float64(n)*theta)
}
```

## 余弦级数

N3 证明了 $\sum \cos(k x)/k^2$在 $[0, 2\pi]$上一致收敛，并承诺其和（@ex:nsp-cosine-series）。这里就是了。

::: proposition prop:fser-cosine-series (余弦级数)
对于$0 \le x \le 2\pi$，
$$ \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} . $$ {#eq:fser-cosine-series}
:::

::: proof
设$g(x) = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$在$[0, 2\pi]$上。则$g(0) = g(2\pi) = \pi^2/6$，因此$g$可延拓为定义在$\mathbb{T}$上的连续函数。它分段$C^1$，在$(0, 2\pi)$上为$g'(x) = (x - \pi)/2$。这等于$-1$倍的A2的锯齿波$(\pi - x)/2$，其系数在$n \ne 0$处为$-i/(2n)$，在$n = 0$处为$0$（@ex:cip-sawtooth）。所以$\widehat{g'}(n) = i/(2n)$，且由@prop:fser-derivative
$$ \hat g(n) = \frac{\widehat{g'}(n)}{i n} = \frac{1}{2 n^2} \qquad (n \ne 0) . $$
也 $2\pi \hat g(0) = \int_0^{2\pi} g = \frac{\pi^3}{3} - \pi^3 + \frac{2\pi^3}{3} = 0$。系数是可求和的，且 $g$是连续的，因此由 @thm:fser-absolute-convergence，对所有 $x$，
$$ g(x) = \sum_{n \ne 0} \frac{e^{i n x}}{2 n^2} = \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} . $$
:::

::: lean prop:fser-cosine-series
:::

@fig:fser-cosine-series展示了带宽为N3的闭式解。

::: figure fig:fser-cosine-series {fig=n8-fser-cosine-series width=0.6}
$\frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$ 是 $\sum \cos(k x)/k^2$ 在 $[0, 2\pi]$（实线）上的和，位于 M-检验带状区域，其半宽为 $t_2 = \pi^2/6 - \frac54 \approx 0.395$。部分和 $s_2 = \cos x + \frac14 \cos 2x$（虚线）保持在该带状区域内，并在 $0$ 和 $2\pi$ 处触及带状区域的下边缘，此时每个余弦值为 $1$。
:::

::: check chk:fser-partial-sums
1. 使用@eq:fser-cosine-series求$\sum_{k \ge 1} (-1)^{k+1} / k^2$。
2. 用两种方式解释方波的系数为什么不可求和：从它们的值，以及从跳跃处。
3. $\theta^2$、$[-\pi, \pi]$中的哪一个，$|\sin \theta|$以及锯齿波的系数是可和的？
:::
