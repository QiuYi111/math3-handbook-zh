---
title: 傅里叶变换
---

该变换是又一个把运算移到检验函数上的操作。由@thm:ftr-schwartz-invariant，映射$\varphi \mapsto \hat \varphi$把$\mathcal{S}(\mathbb{R}^n)$映到自身，并且连续。也就是说，对每个$N$，存在$C$和$M$，使得
$$ q_N(\hat \varphi) \le C \, q_M(\varphi) \qquad \text{for all } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-hat-bound}

::: definition def:tdis-fourier (缓增分布的傅里叶变换)
设$T \in \mathcal{S}'(\mathbb{R}^n)$。缓增分布$T$的**傅里叶变换**$\hat T$是满足下式的缓增分布：
$$ \hat T(\varphi) = T(\hat \varphi) \qquad \text{for all } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-fourier}
:::

::: lean def:tdis-fourier
:::

由@eq:tdis-hat-bound，$|\hat T(\varphi)| \le C' q_N(\hat \varphi) \le C C' q_M(\varphi)$，所以$\hat T$是缓增的。新定义不得改变旧的变换。

::: proposition prop:tdis-agreement (与$L^1$和$L^2$上的变换一致) {lean="none: this library has the agreement on `L²`, but not on `L¹`"}
1. 设$f \in L^1(\mathbb{R}^n)$。缓增分布$f$的变换是函数$\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$。
2. 设$f \in L^2(\mathbb{R}^n)$。缓增分布$f$的变换是函数$\mathcal{F} f$，其中包含@def:plch-transform-l2。
:::

::: proof
第一部分是乘法公式（@thm:ftr-multiplication）：$T_f(\hat \varphi) = \int f \hat \varphi = \int \hat f \varphi$。对于第二部分，取$f_k \in \mathcal{S}(\mathbb{R}^n)$，满足$f_k \to f$中的$L^2$（@prop:ftr-schwartz-dense）。再由第一部分得$\int f_k \hat \varphi = \int \hat f_k \varphi$。由普朗歇尔定理，在$L^2$中有$\hat f_k \to \mathcal{F} f$。由柯西-施瓦茨不等式，两边都收敛，且$\int f \hat \varphi = \int (\mathcal{F} f) \varphi$。
:::

由@prop:tdis-examples的第一部分，函数几乎处处由分布决定。因此，三个变换在其中有定义的地方都一致；因此对所有情况我们都写作$\hat f$。第六章把$f \in L^p(\mathbb{R}^n)$且$p > 2$的情形留给了本章。这样的$f$是缓增分布，所以$\hat f$存在。它未必是函数，$L^\infty$中的$f = 1$就是一例。

## 规则

::: proposition prop:tdis-rules (规则) {lean="none: this library has only the rule for one derivative, not the rules for translations and convolutions"}
设$T \in \mathcal{S}'(\mathbb{R}^n)$，设$\beta$为多重指标，$h, \eta \in \mathbb{R}^n$，$\varphi \in \mathcal{S}(\mathbb{R}^n)$。则

1. $\widehat{\partial^\beta T} = (2\pi i \xi)^\beta \, \hat T$，且$\widehat{x^\beta T} = \big( \frac{i}{2\pi} \big)^{|\beta|} \partial^\beta \hat T$；
2. $T(\cdot - h)$的变换是$e^{-2\pi i h \cdot \xi} \, \hat T$，$e^{2\pi i x \cdot \eta} \, T$的变换是$\hat T(\cdot - \eta)$；
3. $\widehat{T * \varphi} = \hat \varphi \, \hat T$.
:::

::: proof
第一部分：由@prop:ftr-derivative，$\partial_j \hat \varphi$是$-2\pi i x_j \varphi$的变换。所以
$$ \widehat{\partial_j T}(\varphi) = -T(\partial_j \hat \varphi) = T\big( \widehat{2\pi i x_j \varphi} \big) = \hat T(2\pi i \xi_j \, \varphi) = (2\pi i \xi_j \hat T)(\varphi) . $$
又$2\pi i \xi_j \hat \varphi$是$\partial_j \varphi$的变换，故$\widehat{x_j T}(\varphi) = T(\xi_j \hat \varphi) = \frac{1}{2\pi i} \hat T(\partial_j \varphi) = -\frac{1}{2\pi i} (\partial_j \hat T)(\varphi)$，且$-\frac{1}{2\pi i} = \frac{i}{2\pi}$。对$\beta$的每个因子重复此步骤。第二部分由@prop:ftr-rules对$\varphi$的规则同样推出。

第三部分：令$\psi \in \mathcal{S}(\mathbb{R}^n)$。由@prop:plch-product，$\hat \varphi \psi$的变换是$\hat{\hat \varphi} * \hat \psi$，而由反演$\hat{\hat \varphi} = \tilde \varphi$。所以由@prop:tdis-convolution-smooth的第二部分得$\widehat{T * \varphi}(\psi) = T(\tilde \varphi * \hat \psi) = T(\widehat{\hat \varphi \psi}) = \hat T(\hat \varphi \psi) = (\hat \varphi \hat T)(\psi)$。
:::

## delta、波与多项式

::: proposition prop:tdis-delta-transform (delta、波与多项式) {lean="none: this library has only the transform of the delta at `0`, not those of waves and polynomials"}
设 $a \in \mathbb{R}^n$，设 $\beta$ 为一个多指标。

1. $\hat \delta_a = e^{-2\pi i a \cdot \xi}$。特别地，$\hat \delta = 1$，且$\widehat{\partial^\beta \delta} = (2\pi i \xi)^\beta$。
2. $e^{2\pi i a \cdot x}$的变换是$\delta_a$。特别地，$\hat 1 = \delta$。
3. $x^\beta$的变换是$\big( \frac{i}{2\pi} \big)^{|\beta|} \, \partial^\beta \delta$。在$\mathbb{R}$上，$\hat x = \frac{i}{2\pi} \delta'$和$\widehat{x^2} = -\frac{1}{4\pi^2} \, \delta''$。
:::

::: proof
第1部分：$\hat \delta_a(\varphi) = \hat \varphi(a) = \int e^{-2\pi i a \cdot x} \varphi(x) \, dx$。第2部分：由反演公式得$\int e^{2\pi i a \cdot x} \hat \varphi(x) \, dx = \varphi(a)$。其余部分由@prop:tdis-rules分别应用于$\delta$和$1$得到。
:::

我们在第3部分用高斯函数$\varphi(x) = e^{-\pi x^2}$检验符号，其中$\hat \varphi = \varphi$且$\varphi''(0) = -2\pi$。左边得到$\int x^2 e^{-\pi x^2} \, dx = \frac{1}{2\pi} = 0.159155$。右边得到$-\frac{1}{4\pi^2} \varphi''(0) = \frac{1}{2\pi}$。

因为两边都是数，所以程序可以进行这样的检查。

::: algorithm alg:tdis-pairing (与检验函数配对)
1. 输入：一个函数$g$或空，点$a_i$及其系数$c_i$，一个检验函数$\varphi$，一个半宽$A$和一个步数$M$
2. 设 $s = \sum_i c_i \, \varphi(a_i)$
3. 如果函数$g$存在，就在$s$中加上对$\int_{-A}^{A} g \varphi \, dx$用$M$步的梯形法则的结果。
4. 返回$s$，它是$g + \sum_i c_i \delta_{a_i}$在$\varphi$处的值
:::

```go file=examples/N8/tempered/tempered.go region=pairing
for _, d := range deltas {
    s += d.C * phi(d.At)
}
if g == nil {
    return s
}
h := 2 * a / float64(m)
for j := 0; j <= m; j++ {
    w := h
    if j == 0 || j == m {
        w = h / 2
    }
    x := -a + float64(j)*h
    s += complex(w, 0) * g(x) * phi(x)
}
return s
```

设$T = 1 + 2 \cos 2\pi x = 1 + e^{2\pi i x} + e^{-2\pi i x}$。由第2部分可知$\hat T = \delta_0 + \delta_1 + \delta_{-1}$。对于$\varphi(x) = e^{-\pi(x - 1/2)^2}$，有$\hat T(\varphi) = 2 e^{-\pi/4} + e^{-9\pi/4} = 0.912728$。取$A = 6$和$M = 240$，该算法得到$T(\hat \varphi)$，其中$\hat \varphi(x) = e^{-\pi i x} e^{-\pi x^2}$，这两个值之差在$10^{-14}$以内。

## 符号函数与主值

::: proposition prop:tdis-principal-value (符号函数与主值) {lean="none: Mathlib has no principal value distribution"}
在$\mathbb{R}$上，
$$ \widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} , \qquad \widehat{\operatorname{pv} \tfrac1x} = -\pi i \operatorname{sgn}(\xi) . $$ {#eq:tdis-sign}
:::

::: proof
对$\varepsilon > 0$，设$f_\varepsilon(x) = e^{-\varepsilon |x|} \operatorname{sgn}(x)$。由控制收敛定理，当$\varepsilon \to 0$时，$f_\varepsilon \to \operatorname{sgn}$在$\mathcal{S}'(\mathbb{R})$中。所以$\hat f_\varepsilon(\varphi) = f_\varepsilon(\hat \varphi) \to \operatorname{sgn}(\hat \varphi) = \widehat{\operatorname{sgn}}(\varphi)$。由于$f_\varepsilon \in L^1$，
$$ \hat f_\varepsilon(\xi) = \int_0^\infty e^{-\varepsilon x} \big( e^{-2\pi i x \xi} - e^{2\pi i x \xi} \big) \, dx = \frac{1}{\varepsilon + 2\pi i \xi} - \frac{1}{\varepsilon - 2\pi i \xi} = \frac{-4\pi i \xi}{\varepsilon^2 + 4\pi^2 \xi^2} , $$
它是奇函数。因此
$$ \hat f_\varepsilon(\varphi) = -4\pi i \int_0^\infty \frac{\xi^2}{\varepsilon^2 + 4\pi^2 \xi^2} \cdot \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi . $$
第一个因子不超过$\frac{1}{4\pi^2}$且趋近于它，第二个因子根据@prop:tdis-examples的证明是可积的。因此极限是$-\frac{i}{\pi} \int_0^\infty \frac{\varphi(\xi) - \varphi(-\xi)}{\xi} \, d\xi$，且$-\frac{i}{\pi} = \frac{1}{\pi i}$。

对于第二个公式，由$\hat{\hat \varphi}(x) = \varphi(-x)$，把第一个公式用在$\hat \varphi$处，得到$\frac{1}{\pi i} \operatorname{pv} \frac{1}{\xi} (\hat \varphi) = \operatorname{sgn}(\hat{\hat \varphi}) = -\operatorname{sgn}(\varphi)$。再乘以$\pi i$。
:::

取$\varphi(x) = x e^{-\pi x^2}$，它有$\hat \varphi(\xi) = -i \xi e^{-\pi \xi^2}$。则$\operatorname{sgn}(\hat \varphi) = -i \int |\xi| e^{-\pi \xi^2} \, d\xi = -\frac{i}{\pi}$。右边也等于$\frac{1}{\pi i} \int e^{-\pi x^2} \, dx = -\frac{i}{\pi}$。这个公式对$\operatorname{sgn}' = 2\delta$也成立：由@prop:tdis-rules和@eq:tdis-products可知，$\operatorname{sgn}'$的变换是$2\pi i \xi \cdot \frac{1}{\pi i} \operatorname{pv} \frac1\xi = 2$。

@fig:tdis-sign展示了符号函数及其变换。

::: figure fig:tdis-sign {fig=n8-tdis-sign width=0.95}
左图：符号函数（实线）和阻尼函数$e^{-|x|/2} \operatorname{sgn}(x)$（虚线）。右图：变换除以$-i$。实线是$\frac{1}{\pi \xi}$，虚线是$\varepsilon = \frac12$取$\frac{4\pi \xi}{\varepsilon^2 + 4\pi^2 \xi^2}$时的图像，它是奇函数，并且在$0$附近有界。
:::

这解释了第6章中的乘子。对$\varphi \in \mathcal{S}(\mathbb{R})$，@prop:plch-principal-value中的函数$H_\varepsilon \varphi$在$L^2$中趋于$H \varphi$，并且在每一点都趋于$\frac1\pi \operatorname{pv} \frac1x * \varphi$。所以$H \varphi$几乎处处是这个卷积。由@prop:tdis-rules的第3部分得它的变换为$\frac1\pi (-\pi i) \operatorname{sgn}(\xi) \, \hat \varphi = -i \operatorname{sgn}(\xi) \, \hat \varphi$，如@def:plch-hilbert所示。

::: check chk:tdis-fourier
1. 求$\delta_1 - \delta_{-1}$在$\mathbb{R}$上的变换。
2. 求$x e^{2\pi i x}$在$\mathbb{R}$上的变换。
3. 设$f(x) = 1$（当$x > 0$时），且$f(x) = 0$（当$x \le 0$时）。用$1$和$\operatorname{sgn}$表示$f$，并求$\hat f$。
:::
