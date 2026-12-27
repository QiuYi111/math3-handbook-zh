---
title: 不是函数的变换
---

$\mathbb{R}$上的常数函数$1$无法作为积分求出变换。截断积分
$$ \int_{-R}^{R} e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi R \xi}{\pi \xi} $$
当$R \to \infty$时对任何$\xi$都没有极限。对于$\xi \ne 0$，它们振荡；对于$\xi = 0$，它们是$2R$。我们换一种方式求$1$的变换。

## 常数1

用高斯函数衰减这个常数。由@thm:ftr-gaussian，函数$e^{-\pi \delta x^2}$的变换为$G_\delta(\xi) = \delta^{-1/2} e^{-\pi \xi^2 / \delta}$。当$\delta \to 0$时，该函数趋于$1$，而当$\xi \ne 0$和$G_\delta(0) \to \infty$时$G_\delta(\xi) \to 0$。所以这些变换没有趋于一个有用的函数。但它们与固定函数的积分确实有极限。设$\varphi \in \mathcal{S}(\mathbb{R})$。作代换$\xi = \sqrt\delta \, t$，再用控制收敛定理（@thm:mct-dominated），可得
$$ \int G_\delta(\xi) \, \varphi(\xi) \, d\xi = \int e^{-\pi t^2} \varphi(\sqrt\delta \, t) \, dt \to \varphi(0) . $$ {#eq:tdis-gauss-limit}
对于$\varphi(\xi) = e^{-\pi \xi^2}$，该积分等于$(1 + \delta)^{-1/2}$。当$\delta = 1, \frac14, \frac1{16}$时，它依次为$0.7071$、$0.8944$和$0.9701$，其极限是$\varphi(0) = 1$。

所以$1$的变换应该是把$\varphi$映到$\varphi(0)$的规则。这个规则不是函数，而是线性泛函：它接受一个函数$\varphi$，返回一个数。N7把它称为$0$处的狄拉克δ函数，记作$\delta$。

还有另一种方式得到同一规则。乘法公式（@thm:ftr-multiplication）说明，对于可积的$f$和$\varphi$，有$\int \hat f \, \varphi = \int f \, \hat \varphi$。右边对$f = 1$和$\varphi \in \mathcal{S}(\mathbb{R})$有意义。由反演公式（@thm:ftr-inversion），它等于
$$ \int 1 \cdot \hat \varphi(x) \, dx = \varphi(0) . $$ {#eq:tdis-one}
该公式给出了“$\int \hat 1 \, \varphi$”必须取的值，无需选择极限。

## 一个波和正弦函数

设$a \in \mathbb{R}$，$f(x) = e^{2\pi i a x}$。再次用反演可得$\int e^{2\pi i a x} \, \hat \varphi(x) \, dx = \varphi(a)$。所以频率为$a$的纯波的变换应是位于$a$的δ函数。整个波都集中在一个频率上。

设$f(x) = \frac{\sin x}{x}$。这个函数不可积，但它属于$L^2(\mathbb{R})$，所以第六章为它定义了变换。令$s(x) = \frac{\sin \pi x}{\pi x}$，则由第6.3节得$\mathcal{F} s = \mathbf{1}_{[-1/2, 1/2]}$。由于$f(x) = s(x/\pi)$，由缩放可得
$$ \mathcal{F} f(\xi) = \pi \, \mathcal{F} s(\pi \xi) = \pi \, \mathbf{1}_{[-1/(2\pi), \, 1/(2\pi)]}(\xi) . $$
这个变换也满足同样的公式。由普朗歇尔定理（@thm:plch-plancherel），对所有的$f \in L^2(\mathbb{R})$和$\varphi \in \mathcal{S}(\mathbb{R})$，都有$\int (\mathcal{F} f) \varphi = \int f \hat \varphi$。我们将在第8.4节证明这一点。因此这一个公式同时涵盖了$L^1$、$L^2$，以及其中没有用那种方式定义变换的例子。

## 思路

这些例子提示了三个步骤。

1. 把函数$f$换成$\mathcal{S}(\mathbb{R}^n)$上的泛函$\varphi \mapsto \int f \varphi$。任何多项式增长的函数都给出这样的泛函，δ函数也一样。
2. 把泛函$T$的变换定义为$\hat T(\varphi) = T(\hat \varphi)$。这是有意义的，因为$\hat \varphi$仍属于$\mathcal{S}(\mathbb{R}^n)$。
3. 把第五章和第六章的定理从检验函数搬到泛函上。

第二步是引入施瓦茨空间的原因。有紧支集的检验函数，其变换绝不会再有紧支集，除非该函数是$0$。所以$C_c^\infty(\mathbb{R}^n)$上的泛函，即N7中的分布（@def:lcvx-distribution），对第二步来说太多了。我们必须选取能延拓到$\mathcal{S}(\mathbb{R}^n)$的那些泛函。

::: check chk:tdis-examples
1. 公式$\int \hat f \, \varphi = \int f \, \hat \varphi$给$f = 1$和$\varphi(x) = e^{-\pi (x - 1)^2}$赋值多少？
2. $f(x) = \cos 2\pi x$的变换应该是什么泛函？
3. 为什么$\int e^x \, \hat \varphi(x) \, dx$对每个$\varphi \in \mathcal{S}(\mathbb{R})$都没有定义？
:::
