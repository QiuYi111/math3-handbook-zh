---
title: 反演公式
---

兰兰给出的黎曼和@eq:ftr-riemann-sum表明，$f$可由$\hat f$通过符号相反的同一积分恢复。我们给这个积分命名，证明一个把帽子从一个因子移到另一个因子的公式，然后证明反演。

::: definition def:ftr-inverse (反变换)
设 $g \in L^1(\mathbb{R}^n)$。其反变换是函数
$$ \check g(x) = \int_{\mathbb{R}^n} g(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi , \qquad x \in \mathbb{R}^n . $$
:::

::: lean def:ftr-inverse
:::

所以 $\check g(x) = \hat g(-x)$，且对 $\hat g$ 成立的一切也适用于 $\check g$。

::: theorem thm:ftr-multiplication (乘法公式)
设 $f, g \in L^1(\mathbb{R}^n)$。则
$$ \int_{\mathbb{R}^n} \hat f(y) \, g(y) \, dy = \int_{\mathbb{R}^n} f(x) \, \hat g(x) \, dx . $$ {#eq:ftr-multiplication}
:::

::: proof
两个积分都收敛，因为$\hat f$和$\hat g$有界。函数$f(x) g(y) e^{-2\pi i x \cdot y}$在$\mathbb{R}^n \times \mathbb{R}^n$上可积，其模的积分等于$\lVert f \rVert_1 \lVert g \rVert_1$。先对$x$积分得到左边，先对$y$积分得到右边，由@thm:fub-fubini可知。
:::

::: lean thm:ftr-multiplication
:::

这个恒等式是**乘法公式**。第六章用它证明关于$\mathcal{S}(\mathbb{R}^n)$的普朗歇尔定理。第八章用它定义缓增分布$T$的变换，定义为$\hat T(\varphi) = T(\hat \varphi)$。

反演需要一个替代卷积单位元的对象（第5.3节）。在圆周上，第二章使用了良核：均值为$1$且质量集中在$0$（@def:fejr-good-kernel）的正函数。在$\mathbb{R}^n$上，高斯函数充当这一角色。对$\delta > 0$，令
$$ G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta} , \qquad \hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2} , $$ {#eq:ftr-gauss-kernel}
其中变换来自@thm:ftr-gaussian的第2部分，以$\frac{1}{\delta}$代替$\delta$。于是$G_\delta > 0$且$\int G_\delta = \hat G_\delta(0) = 1$。代入$x = \sqrt{\delta} \, y$得$\int_{|x| > \eta} G_\delta = \int_{|y| > \eta / \sqrt{\delta}} e^{-\pi |y|^2} \, dy$，对每个$\eta > 0$，当$\delta \to 0$时它趋于$0$。

这些是@def:fejr-good-kernel的性质1到3，其中$\mathbb{R}^n$对应圆周，$\delta \to 0$对应$n \to \infty$。关于@thm:fejr-good-kernel的第2和第3部分的证明无需修改。在$|y| = \eta$处拆分积分$\int G_\delta(y) (f(x - y) - f(x)) \, dy$。若$f$有界且一致连续，则$G_\delta * f \to f$一致成立。若$f \in L^1(\mathbb{R}^n)$，则由平移的连续性（@prop:lsp-translation），$\lVert G_\delta * f - f \rVert_1 \to 0$。

::: theorem thm:ftr-inversion (傅里叶逆变换)
1. 设$f \in \mathcal{S}(\mathbb{R}^n)$。则对每个$x$，都有$f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$。傅里叶变换是$\mathcal{S}(\mathbb{R}^n)$到自身的双射，其逆为$g \mapsto \check g$，且两个映射都连续。
2. 设 $f \in L^1(\mathbb{R}^n)$ 与 $\hat f \in L^1(\mathbb{R}^n)$。则 $f(x) = \int_{\mathbb{R}^n} \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi$ 对几乎每一个 $x$ 成立，且在每一个 $x$ 处成立，其中 $f$ 连续。
:::

::: lean thm:ftr-inversion
:::

公式$f = (\hat f)^\vee$是**傅里叶逆变换公式**。它说明$f$是波$e^{2\pi i x \cdot \xi}$的叠加，其振幅为$\hat f(\xi)$。

::: proof
计划有三个步骤。

1. 乘法公式将$G_\delta * f$写成$\hat f$关于一个高斯因子的积分。
2. 由于$\delta \to 0$，该积分由控制收敛定理趋于$\check{\hat f}$。
3. 核性质给出$G_\delta * f \to f$，一致地或在$L^1$中。

第一步：固定$x$，令$g(\xi) = e^{2\pi i x \cdot \xi} e^{-\pi \delta |\xi|^2}$。由@thm:ftr-gaussian的第2部分和@prop:ftr-rules的第2部分，得$\hat g(y) = G_\delta(y - x)$。由于$G_\delta$为偶函数，由@thm:ftr-multiplication得
$$ \int_{\mathbb{R}^n} \hat f(\xi) \, e^{-\pi \delta |\xi|^2} e^{2\pi i x \cdot \xi} \, d\xi = \int_{\mathbb{R}^n} f(y) \, G_\delta(x - y) \, dy = (G_\delta * f)(x) . $$ {#eq:ftr-gauss-means}

第二步：两部分都用到$\hat f \in L^1$；第1部分是依据@thm:ftr-schwartz-invariant。左边的被积函数被$|\hat f|$所界，并趋于$\hat f(\xi) e^{2\pi i x \cdot \xi}$。由@thm:mct-dominated，对每个$x$，当$\delta \to 0$时左边趋于$\check{\hat f}(x)$。

第三步：第1部分中，$f$有界且一致连续，所以对每个$x$都有$G_\delta * f(x) \to f(x)$。由此得到$f = \check{\hat f}$。映射$g \mapsto \check g$将$\mathcal{S}(\mathbb{R}^n)$连续地映到自身，因为$\check g(x) = \hat g(-x)$。将公式用于$f(-x)$，得到$(\check f)^\wedge = f$。因此这两个映射互为逆映射。

在第2部分，$G_\delta * f \to f$是在$L^1$中收敛。由@thm:lsp-riesz-fischer，序列$\delta_k \to 0$给出$G_{\delta_k} * f \to f$几乎处处成立。所以$f = \check{\hat f}$几乎处处成立。函数$\check{\hat f}$由@thm:ftr-riemann-lebesgue可知是连续的。若$f$在$x$处连续，则$x$的每个邻域内都有两个函数相等，故$f(x) = \check{\hat f}(x)$。
:::

第1部分还给出了$\hat{\hat f}(x) = f(-x)$在$\mathcal{S}(\mathbb{R}^n)$上成立，所以四次变换得到恒等变换。第六章求出了由此得到的特征值$1$、$-i$、$-1$和$i$。第2部分的假设$\hat f \in L^1$对区间的指示函数不成立。第5.7节把这一变换作为反常积分来求逆变换。

::: corollary cor:ftr-injective (唯一性) {lean="none: Mathlib has Fourier inversion for continuous functions with integrable transform but no uniqueness for all of L1"}
设 $f, g \in L^1(\mathbb{R}^n)$ 与 $\hat f = \hat g$。则 $f = g$ 几乎处处成立。
:::

::: proof
$f - g$的变换是$0$，它是可积的。根据@thm:ftr-inversion的第2部分，$f - g$几乎处处是$0$。
:::

逆变换积分可以在$[-R, R]$上计算，而不必沿整条直线。

::: algorithm alg:ftr-inverse (利用梯形法则进行反变换)
1. 输入：$g$，一个点 $x$，一个半宽 $R$ 和一个步数 $M$
2. 设定$h = 2R / M$和$\xi_j = -R + jh$用于$j = 0, \dots, M$。
3. 返回 $h \sum_{j=0}^{M} w_j g(\xi_j) e^{2\pi i x \xi_j}$，加上 $w_0 = w_M = \frac12$ 和另一项 $w_j = 1$
:::

```go file=examples/N8/ftrans/ftrans.go region=inverse
h := 2 * R / float64(M)
var s complex128
for j := 0; j <= M; j++ {
    xi := -R + float64(j)*h
    w := h
    if j == 0 || j == M {
        w = h / 2
    }
    s += complex(w*g(xi), 0) * cmplx.Exp(complex(0, 2*math.Pi*x*xi))
}
return s
```

对$g(\xi) = \frac{2}{1 + 4\pi^2 \xi^2}$，$[-R, R]$上的积分在$x = 0$处为$\frac{2}{\pi} \arctan(2\pi R)$。@alg:ftr-inverse在$R = 1$时返回$0.8995$，在$R = 4$时返回$0.9747$。极限是$e^{0} = 1$，其趋近方式如同$1 - \frac{1}{\pi^2 R}$。@fig:ftr-inversion展示了截断积分作为$x$的函数。它们是光滑的，并把$e^{-|x|}$的尖角变圆滑。

::: figure fig:ftr-inversion {fig=n8-ftr-inversion width=0.85}
积分$\int_{-R}^{R} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi$对于$R = 1$（点线）和$R = 4$（虚线），以及它们的极限$e^{-|x|}$（实线），在$[-2, 2]$上。在$x = 0$处，它们分别是$0.8995$和$0.9747$。远离$0$时，这些曲线接近$e^{-|x|}$，带有小波纹。
:::

::: check chk:ftr-inversion
1. 用@thm:ftr-multiplication和$f = g = e^{-\pi x^2}$在一种情形下检验它。
2. 对$g(\xi) = e^{-\pi \xi^2} e^{2\pi i \xi}$计算$\check g$。
3. 设 $f \in L^1(\mathbb{R})$ 与 $\hat f(\xi) = e^{-2\pi |\xi|}$。$f$ 是什么？为什么它是唯一的？
:::
