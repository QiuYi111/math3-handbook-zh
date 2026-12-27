---
title: 高斯积分与球面
---

N2用极坐标（@prop:gaussian-integral-polar）求得$\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}$，用递推关系（@thm:volume-ball）求得$\mathbb{R}^n$中的高斯积分（@prop:gaussian-integral-rn），并求得单位球的体积$\omega_n$。球面的面积由薄球壳（@rem:cov-sphere-area）得到。这里的积分是勒贝格积分，面积是@def:cvar-surface-measure的测度$\sigma$，高斯积分直接给出$\sigma(S^{n-1})$。

::: proposition prop:cvar-gaussian (高斯积分)
对每一个$n \ge 1$，都有$\int_{\mathbb{R}^n} e^{-|x|^2} \, dm(x) = \pi^{n/2}$。
:::

::: proof
第七章利用托内利定理得到$\int_{\mathbb{R}} e^{-t^2} \, dm(t) = \sqrt{\pi}$（@ex:fub-gaussian）。由于$e^{-|x|^2} = e^{-x_1^2} \cdots e^{-x_n^2}$，托内利定理给出$n$个这类积分的乘积，其结果为$\pi^{n/2}$。
:::

::: proposition prop:cvar-sphere-area (球的表面积)
对每一个$n \ge 1$，
$$ \sigma(S^{n-1}) = n \omega_n = \frac{2 \pi^{n/2}}{\Gamma(n/2)} , \qquad \omega_n = \frac{\pi^{n/2}}{\Gamma(n/2 + 1)} . $$ {#eq:cvar-sphere-area}
:::

::: proof
第一个等式见@sec:cvar-polar。函数$e^{-|x|^2}$是径向的，因此@eq:cvar-radial和@prop:cvar-gaussian得出$\pi^{n/2} = n \omega_n \int_0^\infty e^{-r^2} r^{n-1} \, dr$。在每个满足$0 < c < b$的$[c, b]$上，定义$t = r^2$。由@thm:lint-improper及单调收敛定理，积分等于$\frac12 \int_0^\infty t^{n/2 - 1} e^{-t} \, dt = \frac12 \Gamma(\frac{n}{2})$，其中包含N1的伽马函数（@def:gamma-function）。所以$n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$。最后，由@exr:tech-gamma-recursion得$\Gamma(\frac n2 + 1) = \frac n2 \Gamma(\frac n2)$。
:::

所以$\sigma(S^1) = 2\pi$，$\sigma(S^2) = 4\pi$和$\sigma(S^3) = 2\pi^2$。由@eq:cov-ball-recursion得$(n + 2) \omega_{n+2} / (n \omega_n) = 2\pi / n$。因此面积从$n$增长到$n + 2$，当且仅当$n \le 6$。最大面积出现在$n = 7$，因为$7 \omega_7 = \frac{16\pi^3}{15} \approx 33.07$且$8 \omega_8 = \frac{\pi^4}{3} \approx 32.47$。体积在$n = 5$处最大，这是N2发现的。@fig:cvar-ball-volume同时展示了这两者。

::: figure fig:cvar-ball-volume {fig=n6-cvar-ball-volume width=0.9}
单位球的体积$\omega_n$（下排）和单位球面的面积$\sigma(S^{n-1}) = n \omega_n$（上排），其中$n = 1, \dots, 20$。体积在$n = 5$处最大，约为$5.26$；面积在$n = 7$处最大，约为$33.07$。两者都趋于$0$。
:::

@alg:cvar-ball-volume利用N2的递推关系@eq:cov-ball-recursion计算$\omega_n$，并通过采样进行验证。其误差随$N$个点呈$1 / \sqrt{N}$变化。

::: algorithm alg:cvar-ball-volume (单位球的体积和球面的面积)
1. 给定$n \ge 0$
2. 从$\omega_0 = 1$和$\omega_1 = 2$开始，对$k = 2, \dots, n$应用$\omega_k = 2\pi \omega_{k-2} / k$
3. 返回 $\omega_n$ 和面积 $n \omega_n$
4. 检验时，从$[-1, 1]^n$中取$N$个均匀分布的点，统计满足$|x| < 1$的点的个数$c$，再将$2^n c / N$与$\omega_n$比较
:::

```go file=examples/N6/jacobian/jacobian.go region=ball
w := [2]float64{1, 2} // omega_0 and omega_1
for k := 2; k <= n; k++ {
    w[k%2] = 2 * math.Pi * w[k%2] / float64(k)
}
```

N2 发现，在高维情况下，球体的大部分体积集中在表面附近。高斯向量也表现出类似的现象。设$X$在$\mathbb{R}^n$上具有密度$(2\pi)^{-n/2} e^{-|x|^2/2}$。由@eq:cvar-radial和@eq:cvar-sphere-area可知，对$0 \le a < b$，
$$ \mathbb{P}(a < |X| < b) = \int_a^b q_n(r) \, dr , \qquad q_n(r) = \frac{r^{n-1} e^{-r^2/2}}{2^{n/2 - 1} \, \Gamma(n/2)} . $$
密度$q_n$在$r = \sqrt{n - 1}$处最大，$|X|^2$的均值是$n$。因此$|X|$几乎总是接近$\sqrt n$，尽管$X$的密度在$0$处最大。当$n = 10$、$50$和$100$时，$\big| |X| - \sqrt n \big| < 1$的概率约为$0.84$，而$\big| |X| - \sqrt n \big| < 2$的概率超过$0.995$。@fig:cvar-shell展示了$q_n$。

::: figure fig:cvar-shell {fig=n6-cvar-shell width=0.9}
标准高斯向量$X$的长$|X|$的密度$q_n$，取在$\mathbb{R}^n$中，对应$n = 2$、$10$、$50$和$100$。峰值在$r = \sqrt{n - 1}$，即$1$、$3$、$7$和约$9.95$处，且高度大致相同。这些曲线向右移动，但并没有变宽。
:::

::: check chk:cvar-gaussian
1. 利用@eq:cvar-sphere-area求$\sigma(S^3)$。
2. 求 $\int_{\mathbb{R}^3} e^{-|x|^2} \, dm(x)$。
3. $q_3$在哪里最大？
:::
