---
title: 希尔伯特变换
---

在圆上，函数$f$的共轭函数把系数$\hat f(n)$乘以$-i \operatorname{sgn}(n)$，所以$\cos n\theta$的共轭函数是$\sin n\theta$。普朗歇尔定理在直线上给出同样的运算。

::: definition def:plch-hilbert (希尔伯特变换)
对于$f \in L^2(\mathbb{R})$，$f$的**希尔伯特变换**是
$$ H f = \mathcal{F}^{-1} \big( m \, \mathcal{F} f \big) , \qquad m(\xi) = -i \operatorname{sgn}(\xi) . $$
:::

::: lean def:plch-hilbert
:::

::: theorem thm:plch-hilbert-unitary ($L^2$上的希尔伯特变换) {lean="none: Mathlib has no Hilbert transform"}
希尔伯特变换是$L^2(\mathbb{R})$上的酉算子，满足$H^2 = -I$和$\langle H f, g \rangle = -\langle f, H g \rangle$。若$f$是实的，则$H f$也是实的。
:::

::: proof
乘以$m$在$L^2(\mathbb{R})$上是线性的且保范数，因为$|m| = 1$几乎处处成立。由于$m^2 = -1$几乎处处成立，它与其逆相差一个符号，所以是满射。因此$H$是三个酉算子的复合，且$H^2 = \mathcal{F}^{-1} m^2 \mathcal{F} = -I$。由普朗歇尔定理和$\overline{m} = -m$，
$$ \langle H f, g \rangle = \int \overline{m \, \mathcal{F} f} \, \mathcal{F} g = -\int \overline{\mathcal{F} f} \, m \, \mathcal{F} g = -\langle f, H g \rangle . $$
设$f$为实数且$u = H f$。由共轭规则@eq:plch-rules，得$\mathcal{F} f(-\xi) = \overline{\mathcal{F} f(\xi)}$，及$m(-\xi) = \overline{m(\xi)}$。因此$\mathcal{F} \overline{u}(\xi) = \overline{m(-\xi) \mathcal{F} f(-\xi)} = m(\xi) \mathcal{F} f(\xi) = \mathcal{F} u(\xi)$，所以$\overline{u} = u$。
:::

例如，设 $P(x) = \frac{1}{\pi (1 + x^2)}$。由 @ex:ftr-four的第4部分可知，$\hat P(\xi) = e^{-2\pi |\xi|}$。函数 $m \hat P$是可积的，且
$$ H P(x) = -i \int_0^\infty e^{-2\pi \xi (1 - i x)} \, d\xi + i \int_0^\infty e^{-2\pi \xi (1 + i x)} \, d\xi = \frac{-i}{2\pi} \Big( \frac{1}{1 - ix} - \frac{1}{1 + ix} \Big) = \frac{x}{\pi (1 + x^2)} . $$
这里$P + i H P = \frac{i}{\pi (x + i)}$，在上半平面是全纯的。

## 主值

核$\frac{1}{\pi y}$的截断给出用变量$x$表示的$H f$的公式。

::: proposition prop:plch-principal-value (希尔伯特变换作为主值) {lean="none: Mathlib has no Hilbert transform and no principal value integrals"}
对于$f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$和$0 < \varepsilon < 1$，设
$$ H_\varepsilon f(x) = \frac{1}{\pi} \int_{\varepsilon < |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
于是当$\varepsilon \to 0$时，$\lVert H_\varepsilon f - H f \rVert_2 \to 0$。若$f$还连续可微且具有紧支集，则对每个$x$，极限$\lim_{\varepsilon \to 0} H_\varepsilon f(x)$都存在，并且对几乎每个$x$，它等于$H f(x)$。
:::

::: proof
设$\varepsilon < |y| < \frac{1}{\varepsilon}$时$k(y) = \frac{1}{\pi y}$，否则$k(y) = 0$。则$k \in L^1$，且由 Young 不等式（@prop:lsp-young-convolution），$H_\varepsilon f = k * f$属于$L^1 \cap L^2$。由卷积定理（@thm:ftr-convolution），其变换为$\hat k \hat f$，于是由@thm:plch-plancherel的第2部分，$\mathcal{F}(H_\varepsilon f) = \hat k \, \mathcal{F} f$。由于$k$是奇函数，
$$ \hat k(\xi) = -\frac{2i}{\pi} \int_\varepsilon^{1/\varepsilon} \frac{\sin 2\pi y \xi}{y} \, dy = -\frac{2i}{\pi} \operatorname{sgn}(\xi) \int_{2\pi |\xi| \varepsilon}^{2\pi |\xi| / \varepsilon} \frac{\sin t}{t} \, dt . $$
对$1 \le a < b$，分部积分得$\big| \int_a^b \frac{\sin t}{t} dt \big| \le \frac1a + \frac1b + \big( \frac1a - \frac1b \big) \le 2$。在$[0, 1]$上，被积函数不超过$1$。因此$(0, \infty)$中任一区间上的积分都不超过$3$，且$|\hat k| \le \frac{6}{\pi} < 2$。对$\xi \ne 0$，由狄利克雷积分（@prop:res-dirichlet-integral），$\hat k(\xi) \to m(\xi)$。由 Plancherel 定理，
$$ \lVert H_\varepsilon f - H f \rVert_2^2 = \int |\hat k(\xi) - m(\xi)|^2 \, |\mathcal{F} f(\xi)|^2 \, d\xi , $$
由控制收敛定理，它趋于$0$，且有界$9 |\mathcal{F} f|^2$。

现设$f$连续可微且具有紧支集。由于$\frac{1}{y}$是奇函数，
$$ \pi H_\varepsilon f(x) = \int_{\varepsilon < |y| < 1} \frac{f(x - y) - f(x)}{y} \, dy + \int_{1 \le |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
第一个被积函数有界于$\sup |f'|$，而当$\frac{1}{\varepsilon}$充分大时，第二个积分是常数。因此对每个$x$，$H_\varepsilon f(x)$都收敛。由@prop:lsp-modes和@prop:lsp-riesz-subsequence，一个子列几乎处处收敛于$H f$，所以两个极限几乎处处相等。
:::

所以$H f$是$f$与$\frac{1}{\pi x}$的卷积，在$0$处及无穷远处按主值理解，如@def:res-principal-value所定义。对矩形$\mathbf{1}_{[-1, 1]}$和$x \ne \pm 1$，满足$x - 1 \le y \le x + 1$和$\varepsilon < |y| < \frac{1}{\varepsilon}$的$y$构成的集合是一个或两个区间，$\frac1y$在这些区间上的积分给出
$$ H \mathbf{1}_{[-1, 1]}(x) = \frac{1}{\pi} \ln \Big| \frac{x + 1}{x - 1} \Big| . $$ {#eq:plch-hilbert-box}
由@prop:plch-principal-value的第一部分，这几乎处处成立。@fig:plch-hilbert显示跳跃处的对数峰值。

::: figure fig:plch-hilbert {fig=n8-plch-hilbert width=0.85}
矩形函数$\mathbf{1}_{[-1, 1]}$（虚线）及其希尔伯特变换$\frac{1}{\pi} \ln \big| \frac{x + 1}{x - 1} \big|$。该变换是奇函数，在$\pm 1$处有对数峰值。它在$2$和$\frac12$处取值为$\frac{\ln 3}{\pi} = 0.3497$，并按$\frac{2}{\pi x}$衰减。其平方的积分为$2$，与矩形函数相同。
:::

这个例子说明在$L^2$之外哪些性质会失效。矩形函数有界且可积，但其希尔伯特变换在$\pm 1$附近无界，且不可积，因为它在无穷远处的性态像$\frac{2}{\pi |x|}$。对$1 < p < \infty$则没有这种失效。M. Riesz 于1928年证明，存在常数$C_p$，使$\lVert H f \rVert_p \le C_p \lVert f \rVert_p$对$f \in L^2 \cap L^p$成立，于是$H$可延拓为$L^p$上的有界算子。圆周上的共轭函数也是如此@riesz1928。我们给出此结论而不证明。

## 计算希尔伯特变换

在$N$个等间隔的周期采样点上，离散傅里叶变换起$\mathcal{F}$的作用，乘子对频率$|k| < \frac{N}{2}$变为$-i \operatorname{sgn}(k)$。

::: algorithm alg:plch-hilbert (用离散变换计算希尔伯特变换)
1. 输入：在$x_j = -\frac{L}{2} + \frac{jL}{N}$处取样本$f_j = f(x_j)$，$j = 0, \dots, N - 1$，其中$N$是$2$的幂
2. 用快速傅里叶变换计算离散变换$c_k = \sum_j f_j e^{-2\pi i jk/N}$
3. 设 $c_0 = c_{N/2} = 0$；将 $c_k$ 乘以 $-i$ 得 $0 < k < \frac{N}{2}$，乘以 $i$ 得 $\frac{N}{2} < k < N$
4. 返回$\frac{1}{N} \sum_k c_k e^{2\pi i jk/N}$的实部
:::

```go file=examples/N8/plancherel/plancherel.go region=hilbert
c := make([]complex128, n)
for j := range f {
    c[j] = complex(f[j], 0)
}
FFT(c, false)
c[0], c[n/2] = 0, 0
for k := 1; k < n/2; k++ {
    c[k] *= -1i
    c[n-k] *= 1i
}
FFT(c, true)
for j := range out {
    out[j] = real(c[j]) / float64(n)
}
```

测试时取$f = \big( \frac{x}{1 + x^2} \big)' = \frac{1 - x^2}{(1 + x^2)^2}$。算子$H$与$\frac{d}{dx}$可交换，因为二者都以乘子作用，且$H \frac{x}{1 + x^2} = \pi H^2 P = -\pi P$。所以$H f = \big( \frac{-1}{1 + x^2} \big)' = \frac{2x}{(1 + x^2)^2}$。取$L = 400$和$N = 16384$时，算法返回$H f$，最大误差为$6.5 \cdot 10^{-6}$。对一个周期的$\cos 3\theta$个采样点，它返回$\sin 3\theta$，误差不超过$5 \cdot 10^{-15}$。

::: check chk:plch-hilbert
1. $H$应用于$H f$是什么？$\lVert H f \rVert_2$是什么？
2. 设$f \in L^2(\mathbb{R})$为偶函数。为什么$H f$是奇函数？
3. 为什么这个盒子显示$H$并不将$L^\infty(\mathbb{R})$映射到自身？
:::
