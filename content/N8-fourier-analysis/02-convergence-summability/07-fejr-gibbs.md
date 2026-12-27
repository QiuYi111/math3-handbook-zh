---
title: 吉布斯现象
---

在$0$处的跳跃附近，方波$w$的部分和会过冲$1$（@fig:fejr-opening）。峰值向跳跃点移动，并趋于正弦积分的一个值。
$$ \operatorname{Si}(x) = \int_0^x \frac{\sin u}{u} \, du . $$
因为$\operatorname{Si}' (x) = \frac{\sin x}{x}$，$\operatorname{Si}$在$[0, \pi]$上递增，在$[\pi, 2\pi]$上递减，依此类推；它在$[0, \infty)$上的最大值是$\operatorname{Si}(\pi) = 1.85194$，并且当$x \to \infty$时$\operatorname{Si}(x) \to \frac{\pi}{2}$。由于对偶数$n$有$\hat w(n) = 0$，所以$S_{2m} w = S_{2m-1} w$，因此取$N = 2m - 1$。

::: theorem thm:fejr-gibbs (方波的吉布斯现象) {lean="none: an analysis of the partial sums of the square wave; Mathlib has no Gibbs phenomenon"}
设$m \ge 1$，且$N = 2m - 1$。

1. 对$0 \le \theta \le \pi$有$S_N w(\theta) = \dfrac{2}{\pi} \displaystyle\int_0^\theta \frac{\sin 2mt}{\sin t} \, dt$。
2. 在$[0, \pi]$上，$S_N w$的最大值在$\theta = \frac{\pi}{2m} = \frac{\pi}{N + 1}$和$\pi - \frac{\pi}{N + 1}$处取得。
3. 当$N \to \infty$时，$S_N w \big( \frac{\pi}{N + 1} \big) \to \frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$。
4. 对每个$\delta \in (0, \frac{\pi}{2})$，$S_N w \to 1$在$[\delta, \pi - \delta]$上一致成立。
:::

::: proof
第 1 部分。由@eq:fejr-square-sum得$\frac{d}{d\theta} S_N w(\theta) = \frac{4}{\pi} \sum_{j=1}^{m} \cos (2j - 1) \theta$。乘积公式给出$2 \sin \theta \cos (2j - 1)\theta = \sin 2j\theta - \sin (2j - 2)\theta$，对$j$求和得到裂项相消：
$$ \sum_{j=1}^{m} \cos (2j - 1) \theta = \frac{\sin 2m\theta}{2 \sin \theta} , \qquad 0 < \theta < \pi . $$ {#eq:fejr-odd-cosines}
由于$S_N w(0) = 0$，积分得到第一部分。

第 2 部分。对每个奇$k$$\sin k\theta$，它关于$\frac{\pi}{2}$对称，所以$S_N w(\pi - \theta) = S_N w(\theta)$，只需看$[0, \frac{\pi}{2}]$。令$\theta_k = \frac{k\pi}{2m}$。由第 1 部分，对偶$k$，$S_N w$在$[\theta_k, \theta_{k+1}]$上递增；对奇$k$，它递减。所以它在$[0, \frac{\pi}{2}]$上的最大值在点$\theta_k$之一处取得，其中$k$为奇数且$k \le m$。令$k$为奇数，且$k + 2 \le m$。对$t \in [\theta_k, \theta_{k+1}]$，令$t' = t + \frac{\pi}{2m}$。则$\sin 2mt' = -\sin 2mt \ge 0$，且$\sin t' > \sin t > 0$，因为$t < t' \le \frac{\pi}{2}$。所以
$$ \int_{\theta_{k+1}}^{\theta_{k+2}} \frac{\sin 2mt'}{\sin t'} \, dt' = \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin (t + \frac{\pi}{2m})} \, dt < \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin t} \, dt , $$
并且由第1部分可知，这表示$S_N w(\theta_{k+2}) < S_N w(\theta_k)$。在$\theta_1, \theta_3, \dots$处的值减小，最大值出现在$\theta_1 = \frac{\pi}{2m}$。

第三部分：将$u = 2mt$代入第一部分：
$$ S_N w \Big( \frac{\pi}{2m} \Big) = \frac{2}{\pi} \int_0^\pi \frac{\sin u}{2m \sin (u / 2m)} \, du . $$
当$m \to \infty$时，对每个$u$有$2m \sin (u/2m) \to u$。由于$\sin x \ge \frac{2x}{\pi}$在$[0, \frac{\pi}{2}]$上成立，且$\frac{u}{2m} \le \frac{\pi}{2}$，分母至少为$\frac{2u}{\pi}$，被积函数至多为$\frac{\pi}{2}$。由控制收敛定理，积分趋于$\int_0^\pi \frac{\sin u}{u} \, du = \operatorname{Si}(\pi)$。

第 4 部分。由对称性，只需考虑$\theta \in [\delta, \frac{\pi}{2}]$。由第 2.3 节，有$S_N w(\frac{\pi}{2}) \to 1$。由第 1 部分和分部积分可得，
$$ \int_\theta^{\pi/2} \frac{\sin 2mt}{\sin t} \, dt = \Big[ -\frac{\cos 2mt}{2m \sin t} \Big]_\theta^{\pi/2} - \int_\theta^{\pi/2} \frac{\cos 2mt \cos t}{2m \sin^2 t} \, dt . $$
边界项至多为 $\frac{1}{2m} + \frac{1}{2m \sin \delta}$。最后一个积分至多为 $\frac{1}{2m} \int_\theta^{\pi/2} \frac{\cos t}{\sin^2 t} \, dt = \frac{1}{2m} \big( \frac{1}{\sin \theta} - 1 \big)$。因此 $|S_N w(\theta) - S_N w(\frac{\pi}{2})| \le \frac{2}{\pi} \cdot \frac{3}{2m \sin \delta}$对每一个 $\theta \in [\delta, \frac{\pi}{2}]$成立。
:::

所以部分和在每个$[\delta, \pi - \delta]$上收敛到$1$，但它们在$(0, \pi)$上的最大值趋于$1.17898$。$w$在$0$处的跳跃为$2$，过冲$0.17898$是它的$8.95$%。这就是**吉布斯现象**。@fig:fejr-gibbs显示峰值移向$0$，高度不变。在变量$u = \frac{(N + 1) \theta}{\pi}$下，曲线趋于$\frac{2}{\pi} \operatorname{Si}(\pi u)$；这由第 3 部分的证明得到，只需把$\pi$换成$\pi u$。

::: figure fig:fejr-gibbs {fig=n8-fejr-gibbs width=0.95}
(a) $S_9 w$（虚线）、$S_{99} w$（点线）和$S_{999} w$（实线）在$[0, 0.8]$上的图象，峰值$1.18233$、$1.17901$和$1.17898$位于$\frac{\pi}{N + 1}$处（用小圆点标出）。(b) 同样的和式作为$u = \frac{(N + 1) \theta}{\pi}$的函数，极限曲线为$\frac{2}{\pi} \operatorname{Si}(\pi u)$（虚线）。峰值在$u = 1$处。
:::

亨利·威尔布拉姆于 1848 年发现了这一过冲[@wilbraham1848]，J. 威拉德·吉布斯于 1899 年再次描述了它[@gibbs1899]。

## 计算峰值

下面的程序不依靠第 2 部分就能找到峰值。

::: algorithm alg:fejr-gibbs (部分和的峰值)
1. 给定一个奇数 $N$
2. 设 $x = 3/(N + 1)$
3. 重复：计算$d_1 = \sum_{k \text{ odd} \le N} \cos kx$和$d_2 = -\sum_{k \text{ odd} \le N} k \sin kx$，用$x - d_1/d_2$替换$x$，直到这一步的变化小于$10^{-15} x$。
4. 返回 $x$ 和 $S_N w(x)$
:::

```go file=examples/N8/kernels/kernels.go region=gibbs
x = 3 / float64(n+1) // a first guess near pi/(N + 1)
for step := 0; step < 50; step++ {
    d1, d2 := 0.0, 0.0 // the first and second derivatives
    for k := 1; k <= n; k += 2 {
        d1 += math.Cos(float64(k) * x)
        d2 -= float64(k) * math.Sin(float64(k)*x)
    }
    dx := d1 / d2
    x -= dx
    if math.Abs(dx) < 1e-15*x {
        break
    }
}
return x, Square(n, x)
```

程序检验得到$1.18233$、$1.17901$和$1.17898$分别是$N = 9$、$99$和$999$的峰值，位置在$\frac{\pi}{N + 1}$的$10^{-12}$以内；并用辛普森法则算出$\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$。

## 其他跳跃与 Fejér 平均

同样的百分比出现在分段光滑函数的每一次跳跃处。A2 第 8.7 节在锯齿波$\frac{\pi - x}{2}$于@ex:cip-sawtooth的情形观察到了它，@exr:fejr-gibbs-sawtooth证明其过冲是跳跃$\pi$的$(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$倍。对在$x_i$处有跳跃$J_i$的分段光滑函数$f$，减去$\frac{J_i}{\pi}$乘以平移到$x_i$的锯齿波。剩下的部分是一个连续的分段光滑函数$g$，对$n \ne 0$有$\hat g(n) = \widehat{g'}(n)/(in)$。由 Cauchy-Schwarz 不等式和贝塞尔不等式，有$\sum_n |\hat g(n)| < \infty$，因此由 Fejér 定理，$S_N g \to g$一致成立。每个锯齿波在远离自身跳跃处一致收敛，所以在$x_i$附近，$f$的部分和极限中的过冲为$0.0895 \, |J_i|$。

兰兰的平均值表现不同。如果$m \le f \le M$，则$m \le \sigma_N f \le M$，因为$\sigma_N f(\theta)$是$f(\theta - t)$的平均值，权重为$F_N \ge 0$的算术平均$1$。对于平方波$-1 < \sigma_N w < 1$，由于$F_N$仅在有限个点上消失。兰兰的平均值永远不会超调。@fig:fejr-fejer-means将它们与部分和进行了比较。

::: figure fig:fejr-fejer-means {fig=n8-fejr-fejer-means width=0.95}
(a) 方波在$[-\pi, \pi]$上的 Fejér 平均$\sigma_9 w$和$\sigma_{99} w$。它们始终严格位于$-1$和$1$之间。(b) 在跳跃附近：$S_{99} w$及其峰值$1.17901$，以及$\sigma_{99} w$，后者上升到$1$而不发生过冲。
:::

::: check chk:fejr-gibbs
1. $S_3 w = \frac{4}{\pi} (\sin \theta + \frac13 \sin 3\theta)$在$(0, \pi)$中的局部极大值点在哪里？与@thm:fejr-gibbs的第 2 部分作比较。
2. 为什么给$w$加上一个常数也不能消除过冲？
3. 若函数$f$满足$0 \le f \le 1$，关于$\sigma_N f$和$S_N f$能说什么？
:::
