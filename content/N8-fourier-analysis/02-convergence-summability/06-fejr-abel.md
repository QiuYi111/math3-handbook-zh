---
title: 阿贝尔平均与泊松核
---

另一种求和级数的方法是通过$r < 1$的幂来衰减其各项，并让$r \to 1$。根据阿贝尔定理（@thm:abel），该方法保持收敛级数的和。

::: definition def:fejr-abel-mean (阿贝尔平均值)
设$\sum_{n \ge 0} a_n$为一组复数，其$\sum_n a_n r^n$在$0 \le r < 1$处收敛。其**阿贝尔平均**在$r$处为$A(r) = \sum_{n \ge 0} a_n r^n$，若$A(r) \to s$当$r \to 1-$时成立，则称该级数阿贝尔可和于$s$。对于定义在圆上的可积函数$f$，其傅里叶级数的阿贝尔平均为
$$ A_r f(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} \hat f(n) e^{in\theta} . $$ {#eq:fejr-abel-mean}
:::

::: lean def:fejr-abel-mean
:::

这里的傅里叶级数读作 $\sum_{n \ge 0} a_n$，其中代入 $a_0 = \hat f(0)$ 和 $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$，其部分和是 $S_N f(\theta)$。由于 $|\hat f(n)| \le \lVert f \rVert_1$，@eq:fejr-abel-mean 在 $r < 1$ 上绝对收敛。

对于格兰迪级数$1 - 1 + 1 - \dots$，其阿贝尔平均为$\sum (-1)^n r^n = \frac{1}{1 + r}$，它趋近于 Cesàro 和$\frac12$。

## 泊松核是一个良好的核函数

::: proposition prop:fejr-poisson-good (阿贝尔平均是泊松积分。) {lean="none: Mathlib has no Abel means of Fourier series and no Poisson kernel on the circle"}
设$f$在圆上可积且$0 \le r < 1$。

1. $A_r f = P_r * f$，利用@def:harm-poisson-kernel的泊松核$P_r(t) = \sum_{n} r^{|n|} e^{int} = \dfrac{1 - r^2}{1 - 2r \cos t + r^2}$。
2. $(P_r)_{0 \le r < 1}$家族是良好的核家族，因为$r \to 1$。更精确地说，$P_r > 0$，$P_r$的均值为$1$，且对$0 < \delta \le |t| \le \pi$和$0 < r < 1$，
$$ P_r(t) \le \frac{1 - r^2}{2r (1 - \cos \delta)} . $$ {#eq:fejr-poisson-bound}
:::

::: proof
第一部分，级数$\sum_n r^{|n|} e^{in(\theta - s)}$在$s$内一致收敛，根据魏尔斯特拉斯判别法，所以
$$ A_r f(\theta) = \sum_n r^{|n|} \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) e^{in(\theta - s)} \, ds = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) P_r(\theta - s) \, ds . $$
闭式解为 @eq:harm-kernel。

第2部分。正性与均值分别由@prop:harm-kernel-properties的第1部分和第2部分给出。当$\delta \le |t| \le \pi$时，分母$(1 - r)^2 + 2r (1 - \cos t)$至少为$2r (1 - \cos \delta)$。因此当$r \to 1$时，$\int_{\delta \le |t| \le \pi} P_r \le \frac{2\pi (1 - r^2)}{2r(1 - \cos \delta)} \to 0$。
:::

::: corollary cor:fejr-dirichlet-problem (阿贝尔平均与狄利克雷问题) {lean="none: Mathlib has no Poisson integral for the disc and no Dirichlet problem"}
1. 若$f$在圆上连续，则当$r \to 1$时，$A_r f \to f$一致成立。函数$u$在$u(re^{i\theta}) = A_r f(\theta)$（$r < 1$）和$u(e^{i\theta}) = f(\theta)$时满足这些条件，它在开单位圆盘内调和，并在闭圆盘上连续。
2. 若$f \in L^p(\mathbb{T})$与$1 \le p < \infty$，则$\lVert A_r f - f \rVert_p \to 0$。
3. 如果$f$有界且在$\theta$处有单侧极限，则$A_r f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$。
:::

::: proof
极限是@thm:fejr-good-kernel的第2、3、4部分，因为$P_r$是偶函数。对于调和性，写出$z = re^{i\theta}$，然后写出$u(z) = \sum_{n \ge 0} \hat f(n) z^n + \sum_{n \ge 1} \hat f(-n) \bar z^n$。两个幂级数的系数有界，因此它们在开圆盘上收敛；第一个是全纯函数，第二个是全纯函数的共轭。所以$u$是调和的。对于边界点$e^{i\varphi}$处的连续性，
$$ |u(re^{i\theta}) - f(\varphi)| \le \sup_{\theta'} |A_r f(\theta') - f(\theta')| + |f(\theta) - f(\varphi)| , $$
且当$r$接近$1$，且$\theta$接近$\varphi$时，两项都较小。
:::

所以，连续函数$f$的阿贝尔平均是@thm:harm-dirichlet-disc的狄利克雷问题的解$P[f]$。N5 第8章将其写成级数@eq:harm-poisson-series，并承诺泊松核能求和傅里叶级数；第一部分延续了这一承诺。@fig:fejr-poisson展示了核函数及平方波的阿贝尔平均。

::: example ex:fejr-square-abel (平方波的阿贝尔平均值)
由@eq:fejr-square-sum，结合$z = re^{i\theta}$，
$$ A_r w(\theta) = \frac{4}{\pi} \sum_{k \text{ odd}} \frac{r^k \sin k\theta}{k} = \frac{4}{\pi} \operatorname{Im} \sum_{k \text{ odd}} \frac{z^k}{k} = \frac{2}{\pi} \operatorname{Im} \log \frac{1 + z}{1 - z} , $$
使用$\sum_{k \text{ odd}} z^k / k = \frac12 \log \frac{1 + z}{1 - z}$代入$|z| < 1$，采用主对数。如同N5中的$\frac{1 + z}{1 - z} = \frac{1 - r^2 + 2ir \sin \theta}{|1 - z|^2}$，其具有正实部。所以
$$ A_r w(\theta) = \frac{2}{\pi} \arctan \frac{2r \sin \theta}{1 - r^2} . $$ {#eq:fejr-square-abel}
对于$0 < \theta < \pi$，其值严格位于$0$与$1$之间，因此阿贝尔平均值永远不会超前，并且当$r \to 1$趋近于无穷时趋于$1$。在$\theta = 0$和$\theta = \pi$处，它等于$0$。
:::

::: figure fig:fejr-poisson {fig=n8-fejr-poisson width=0.95}
(a) $r = 0.8$和$r = 0.95$时的泊松核$P_r$，峰值分别为$P_r(0) = \frac{1 + r}{1 - r} = 9$和$39$。(b) @eq:fejr-square-abel中平方波的阿贝尔平均$A_r w$，对应相同的两个$r$值。它们保持在$-1$和$1$之间。
:::

## Cesàro 与 Abel

::: proposition prop:fejr-cesaro-abel (Cesàro 可和的级数是 Abel 可和的) {lean="none: Mathlib has no Cesàro or Abel summability of series"}
若$\sum a_n$可 Cesàro 求和为$s$，则它可 Abel 求和为$s$。
:::

::: proof
Cesàro 平均收敛，所以对某个$C$有$|\sigma_n| \le C$。于是由$s_n = (n + 1) \sigma_n - n \sigma_{n-1}$得$|s_n| \le (2n + 1) C$和$|a_n| \le 4(n + 1) C$，所以下面的级数在$0 \le r < 1$时绝对收敛。与$\frac{1}{1 - r} = \sum r^n$作 Cauchy 乘积，得到部分和：
$$ \sum_n a_n r^n = (1 - r) \sum_n s_n r^n = (1 - r)^2 \sum_n (n + 1) \sigma_n r^n . $$
因为$(1 - r)^2 \sum_n (n + 1) r^n = 1$，
$$ \sum_n a_n r^n - s = (1 - r)^2 \sum_n (n + 1) (\sigma_n - s) r^n . $$
设$\varepsilon > 0$，取$K$，使当$n > K$时$|\sigma_n - s| < \varepsilon$成立。满足$n > K$的项总共至多贡献$\varepsilon (1 - r)^2 \sum (n + 1) r^n = \varepsilon$。满足$n \le K$的项是关于$r$的多项式乘以$(1 - r)^2$，当$r \to 1$时它趋于$0$。
:::

逆命题不成立（@exr:fejr-abel-not-cesaro）。使可求和级数收敛的条件称为陶伯型条件，得名于 1897 年的陶伯定理[@tauber1897]（@exr:fejr-tauber）。@alg:fejr-means计算这两种平均。

::: algorithm alg:fejr-means (Cesàro 平均与 Abel 平均)
1. 已知项 $a_0, \dots, a_{M-1}$ 和一个数 $r \in [0, 1)$
2. 令$s = 0$和$t = 0$
3. 对于$n = 0, \dots, M - 1$：将$a_n$加上$s$，将$s$加上$t$，并设定$\sigma_n = t / (n + 1)$
4. 令$v = 0$；对从$n = M - 1$到$0$的每个值，令$v = vr + a_n$
5. 返回$\sigma_0, \dots, \sigma_{M-1}$以及截断的 Abel 平均$v$
:::

```go file=examples/N8/kernels/kernels.go region=means
sigma := make([]float64, len(a))
s, sum := 0.0, 0.0 // s is s_N, sum is s_0 + ... + s_N
for n, an := range a {
    s += an
    sum += s
    sigma[n] = sum / float64(n+1)
}
return sigma
```

对格兰迪级数，程序检验得到$\sigma_2 = \frac23$与$\sigma_{100000}$，二者都在$\frac12$的$10^{-5}$以内。对$\sum (-1)^n n$，在$r = 0.999$处的 Abel 平均在$-\frac14$的$10^{-6}$以内，而$\sigma_{9999}$和$\sigma_{10000}$接近$-\frac12$和$0$。

::: check chk:fejr-abel
1. 计算$f(\theta) = \cos 2\theta$的 Abel 平均，并与 N5 的调和函数$x^2 - y^2$比较。
2. 对$r = 0.8$计算$P_r(\pi)$，并用$\delta = \pi$与@eq:fejr-poisson-bound核对。
3. 格兰迪级数的 Abel 平均是$\frac{1}{1 + r}$。求$1 + 0 - 1 + 1 + 0 - 1 + \dots$的 Abel 平均及其极限。
:::
