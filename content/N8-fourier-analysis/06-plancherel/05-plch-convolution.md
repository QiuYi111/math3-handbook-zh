---
title: 乘积、卷积与自相关
---

对于可积函数，变换把卷积变为乘积。在$L^2$中，情况正好相反：两个$L^2$中函数的乘积是可积的，其变换是两个变换的卷积。

@prop:ftr-rules中关于平移、调制和共轭的规则在$L^2(\mathbb{R}^n)$上成立。对于$f \in L^2$和$h, \eta \in \mathbb{R}^n$，
$$ \mathcal{F}\big(f(\cdot - h)\big)(\xi) = e^{-2\pi i h \cdot \xi} \mathcal{F} f(\xi) , \quad \mathcal{F}\big(e^{2\pi i x \cdot \eta} f\big)(\xi) = \mathcal{F} f(\xi - \eta) , \quad \mathcal{F} \overline{f}(\xi) = \overline{\mathcal{F} f(-\xi)} , $$ {#eq:plch-rules}
几乎处处。事实上，由 @thm:plch-plancherel 的第 2 部分，它们在 $L^1 \cap L^2$ 上成立，该集合包含稠密集 $\mathcal{S}(\mathbb{R}^n)$。两边都是 $f$ 的连续函数，取值于 $L^2$，由第 1 部分可知。所以每个规则都延拓到 $L^2$。

::: proposition prop:plch-product (乘积的变换) {lean="none: Mathlib has no transform of a product of two L2 functions as a convolution"}
设$f, g \in L^2(\mathbb{R}^n)$。则$f g \in L^1(\mathbb{R}^n)$，且积分
$$ (\mathcal{F} f * \mathcal{F} g)(\xi) = \int \mathcal{F} f(\zeta) \, \mathcal{F} g(\xi - \zeta) \, d\zeta $$
对每一个$\xi$都绝对收敛，对每一个$\xi$都$\widehat{f g}(\xi) = (\mathcal{F} f * \mathcal{F} g)(\xi)$。
:::

::: proof
这两个可积性结论都来自柯西-施瓦茨不等式。固定 $\xi$，令 $u = \overline{f}$ 和 $v(x) = g(x) e^{-2\pi i x \cdot \xi}$。则 $\widehat{f g}(\xi) = \int \overline{u} \, v = \langle u, v \rangle$，它等于 $\langle \mathcal{F} u, \mathcal{F} v \rangle$ 由 @thm:plch-plancherel 得出。由 @eq:plch-rules，得 $\mathcal{F} u(\eta) = \overline{\mathcal{F} f(-\eta)}$ 和 $\mathcal{F} v(\eta) = \mathcal{F} g(\eta + \xi)$。因此
$$ \widehat{f g}(\xi) = \int \mathcal{F} f(-\eta) \, \mathcal{F} g(\eta + \xi) \, d\eta , $$
再作代换$\zeta = -\eta$即得卷积。
:::

## 自相关

对于$f \in L^2(\mathbb{R}^n)$，$f$的自相关是
$$ A_f(x) = \int \overline{f(y)} \, f(y + x) \, dy = \langle f, f(\cdot + x) \rangle . $$ {#eq:plch-autocorrelation}
它衡量的是$f$与其自身平移后的相似程度。由柯西-施瓦茨不等式可知，它对每一个$x$都有定义，且满足$|A_f(x)| \le A_f(0) = \lVert f \rVert_2^2$。它连续，因为平移在$L^2$中是连续的（@prop:lsp-translation）。

::: proposition prop:plch-autocorrelation (自相关与$|\hat f|^2$) {lean="none: Mathlib has no autocorrelation of a function"}
设 $f \in L^2(\mathbb{R}^n)$。则 $|\mathcal{F} f|^2 \in L^1(\mathbb{R}^n)$，且对每一个 $x$
$$ A_f(x) = \int |\mathcal{F} f(\xi)|^2 \, e^{2\pi i x \cdot \xi} \, d\xi . $$ {#eq:plch-autocorrelation-transform}
此外，若$A_f \in L^1(\mathbb{R}^n)$，则$\hat A_f = |\mathcal{F} f|^2$几乎处处成立。
:::

::: proof
第一个结论是@thm:plch-plancherel的第1部分。对@eq:plch-rules取$h = -x$，$f(\cdot + x)$的变换为$e^{2\pi i x \cdot \xi} \mathcal{F} f$。于是由普朗歇尔定理得$A_f(x) = \langle \mathcal{F} f, e^{2\pi i x \cdot \xi} \mathcal{F} f \rangle$，即@eq:plch-autocorrelation-transform。令$\Phi = |\mathcal{F} f|^2$。则@eq:plch-autocorrelation-transform表明$\hat \Phi(x) = A_f(-x)$。若$A_f$可积，则由傅里叶逆定理的第2部分（@thm:ftr-inversion）得$\Phi(\xi) = \int A_f(-x) e^{2\pi i x \cdot \xi} \, dx = \hat A_f(\xi)$几乎处处成立。
:::

在$x = 0$处，@eq:plch-autocorrelation-transform又等于$\lVert f \rVert_2^2 = \lVert \mathcal{F} f \rVert_2^2$。量$|\mathcal{F} f(\xi)|^2$是$f$在频率$\xi$处的能量。该命题表明，自相关是能量谱的逆变换。

令$f(x) = e^{-x}$（$x \ge 0$），并令$f(x) = 0$（$x < 0$）。则$\hat f(\xi) = \frac{1}{1 + 2\pi i \xi}$，故$|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$。对$x \ge 0$，有$A_f(x) = \int_0^\infty e^{-y} e^{-y - x} \, dy = \frac12 e^{-x}$；而$A_f$是偶函数，因为$f$是实值的。所以$A_f(x) = \frac12 e^{-|x|}$（@fig:plch-autocorrelation），其变换确实是$\frac{1}{1 + 4\pi^2 \xi^2}$（见第6.1节）。

::: figure fig:plch-autocorrelation {fig=n8-plch-autocorrelation width=0.95}
左：$f(x) = e^{-x}$（$x \ge 0$）。中：其自相关$A_f(x) = \frac12 e^{-|x|}$，且$A_f(0) = \lVert f \rVert_2^2 = \frac12$。右：$|\hat f(\xi)|^2 = \frac{1}{1 + 4\pi^2 \xi^2}$，总面积为$\frac12$。
:::

## $(\sin x / x)^4$的积分

矩形函数$\chi$是实值偶函数，所以$A_\chi(x) = \int \chi(y) \chi(y + x) \, dy$是$[-\frac12, \frac12] \cap [-\frac12 - x, \frac12 - x]$的长度。它是一个三角形$\Lambda(x) = \max(1 - |x|, 0)$，因而可积。由@prop:plch-autocorrelation得$\hat \Lambda(\xi) = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$，这与@sec:ftr-table用卷积定理得到的结果一致（@thm:ftr-convolution）。对$\Lambda$应用普朗歇尔定理，并作代换$x = \pi \xi$，得
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin x}{x} \Big)^4 dx = \pi \int_{-\infty}^{\infty} \hat \Lambda(\xi)^2 \, d\xi = \pi \lVert \Lambda \rVert_2^2 = 2\pi \int_0^1 (1 - x)^2 \, dx = \frac{2\pi}{3} . $$ {#eq:plch-sinc-fourth}

下面的算法通过梯形法则来验证这些等式。

::: algorithm alg:plch-check (函数及其变换的范数)
1. 输入：在$[-A, A]$外很小的函数$f$，频率窗$[-B, B]$，步数$M$和$K$
2. 计算$N$：用$M$步的梯形法则求$\int_{-A}^{A} |f|^2$
3. 对$\xi_j = -B + 2Bj/K$（$j = 0, \dots, K$），计算$T_j$：用$M$步的梯形法则求$\int_{-A}^{A} f(x) e^{-2\pi i x \xi_j} \, dx$
4. 由$|T_j|^2$计算$\hat N$：用梯形法则求$\int_{-B}^{B} |\hat f|^2$
5. 返回 $\sqrt{N}$ 和 $\sqrt{\hat N}$
:::

清单显示第3至第5步；$N$已按同样方法算出。

```go file=examples/N8/plancherel/plancherel.go region=check
g := 2 * b / float64(k)
for j := 0; j <= k; j++ {
    w := g
    if j == 0 || j == k {
        w = g / 2
    }
    v := cmplx.Abs(Transform(f, -b+float64(j)*g, a, m))
    nhat += w * v * v
}
nf, nhat = math.Sqrt(nf), math.Sqrt(nhat)
```

对于$\Lambda$（$A = 1$，$M = 4000$，$B = 50$，$K = 10000$），$\pi \hat N$为$2.094395$，而$\frac{2\pi}{3} = 2.0943951$= 2.0943951。对于$e^{-|x|}$（$A = 30$，$M = 30000$，$B = 10$，$K = 2000$），$\hat N / 4$为$0.25000$，与第6.1节中$\int \frac{d\xi}{(1 + 4\pi^2 \xi^2)^2}$的值一致。

::: check chk:plch-convolution
1. 为什么$f g$在$f, g \in L^2(\mathbb{R}^n)$上可积？
2. 计算$\mathbf{1}_{[0, 2]}$的自相关。
3. 对于$f \in L^2$，证明$A_f(-x) = \overline{A_f(x)}$。
:::
