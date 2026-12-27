---
title: 关于施瓦茨空间的普朗歇尔定理
---

在施瓦茨空间中，一切收敛，且变换通过傅里叶逆变换是$\mathcal{S}(\mathbb{R}^n)$到自身的双射（@thm:ftr-inversion）。第6.1节中的恒等式由此来自公式$\int \hat \varphi \, \psi = \int \varphi \, \hat \psi$，该公式是@thm:ftr-multiplication中的乘积公式，对所有可积的$\varphi$和$\psi$成立。

::: theorem thm:plch-schwartz (关于 $\mathcal{S}(\mathbb{R}^n)$ 的普朗歇尔定理)
设 $f, g \in \mathcal{S}(\mathbb{R}^n)$。则
$$ \int_{\mathbb{R}^n} \overline{\hat f(\xi)} \, \hat g(\xi) \, d\xi = \int_{\mathbb{R}^n} \overline{f(x)} \, g(x) \, dx , $$ {#eq:plch-schwartz}
也就是说，$\langle \hat f, \hat g \rangle = \langle f, g \rangle$。特别地，$\lVert \hat f \rVert_2 = \lVert f \rVert_2$。
:::

::: proof
设 $\psi = \overline{\hat f}$。它位于 $\mathcal{S}(\mathbb{R}^n)$中，因为 $\hat f$由 @thm:ftr-schwartz-invariant得出。将共轭量放入积分内，
$$ \hat \psi(x) = \int \overline{\hat f(\xi)} \, e^{-2\pi i x \cdot \xi} \, d\xi = \overline{\int \hat f(\xi) \, e^{2\pi i x \cdot \xi} \, d\xi} = \overline{f(x)} , $$
通过傅里叶逆变换得到$\mathcal{S}(\mathbb{R}^n)$。$g$和$\psi$均可积，因此乘法公式给出$\int \hat g \, \psi = \int g \, \hat \psi$。这即是@eq:plch-schwartz。对于$g = f$，它表示为$\lVert \hat f \rVert_2^2 = \lVert f \rVert_2^2$。
:::

::: lean thm:plch-schwartz
:::

反变换也保持范数，因为$\check g(x) = \hat g(-x)$成立，且反射$x \mapsto -x$保持积分。该证明使用了反演，而@thm:ftr-inversion的证明基于高斯函数。

## 两个例子

设$a > 0$和$f(x) = e^{-\pi a |x|^2}$在$\mathbb{R}^n$上。由@thm:ftr-gaussian知，$\hat f(\xi) = a^{-n/2} e^{-\pi |\xi|^2 / a}$。以$\int_{\mathbb{R}^n} e^{-\pi b |x|^2} \, dx = b^{-n/2}$为$b > 0$，
$$ \lVert f \rVert_2^2 = (2a)^{-n/2} , \qquad \lVert \hat f \rVert_2^2 = a^{-n} \Big( \frac{2}{a} \Big)^{-n/2} = (2a)^{-n/2} . $$
一个大的$a$使$f$变窄而使$\hat f$变宽且低，这两种效果相互平衡。一般来说，对于$\delta > 0$，$f(\delta x)$具有变换$\delta^{-n} \hat f(\xi / \delta)$，缩放$f \mapsto \delta^{n/2} f(\delta x)$保持$f$的范数和$\hat f$的范数。

在直线上，设 $f(x) = x e^{-\pi x^2}$。根据@prop:ftr-derivative中的矩规则，$\hat f$等于$\frac{i}{2\pi}$倍的$e^{-\pi \xi^2}$的导数，因此$\hat f(\xi) = -i \xi e^{-\pi \xi^2} = -i f(\xi)$。两个范数一致，正如所必须的那样，$f$是变换的特征向量，其特征值为$-i$。第6.4节找出所有这样的特征向量。

定理中的常数取决于约定。若$F(\xi) = \int f(x) e^{-i x \xi} \, dx$在直线上，则$F(\xi) = \hat f(\frac{\xi}{2\pi})$，且代入$\xi = 2\pi \eta$得
$$ \int_{-\infty}^{\infty} |F(\xi)|^2 \, d\xi = 2\pi \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:plch-other-convention}

## 稠密子空间

由@prop:ftr-schwartz-dense可知，$C_c^\infty(\mathbb{R}^n)$在$L^2(\mathbb{R}^n)$中稠密，且包含于$\mathcal{S}(\mathbb{R}^n)$。因此，施瓦茨空间是$L^2(\mathbb{R}^n)$的一个稠密子空间。在此子空间上，$f \mapsto \hat f$是映射到同一子空间的线性双射，并且由@thm:plch-schwartz知它保持内积。具有这些性质的映射在希尔伯特空间的一个稠密子空间上可延拓至整个空间，该过程在第6.3节中完成。

该定理也成立于$L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$，由第6.3节可知，而@exr:plch-gauss-proof则直接用高斯函数证明了这一点。

::: check chk:plch-schwartz
1. 在直线上检查 @eq:plch-schwartz 是否等于 $f = g = e^{-\pi x^2}$。
2. 证明 $\lVert \check g \rVert_2 = \lVert g \rVert_2$ 对于 $g \in \mathcal{S}(\mathbb{R}^n)$。
3. 对于$f(x) = x e^{-\pi x^2}$，从$\int x^2 e^{-b x^2} \, dx = \frac{\sqrt{\pi}}{2 b^{3/2}}$计算$\lVert f \rVert_2^2$。
:::
