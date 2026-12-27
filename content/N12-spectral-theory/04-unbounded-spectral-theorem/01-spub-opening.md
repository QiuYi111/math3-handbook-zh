---
title: 直线上的拉普拉斯算子
---

设$A = -\frac{d^2}{dx^2}$在$H^2(\mathbb{R})$上。由@prop:fpde-laplacian-multiplier可知，$-u''$的变换为$4\pi^2 \xi^2 \hat u$，而@prop:sadj-laplacian的证明表明
$$ A = \mathcal{F}^{-1} M_{4\pi^2 \xi^2} \mathcal{F} , $$ {#eq:spub-laplacian-line}
其中$M_{4\pi^2 \xi^2}$作用在$L^2(\mathbb{R})$中的最大定义域上。因此$A$是自伴的，其谱为$[0, \infty)$，即$4\pi^2 \xi^2$的本质值域（@thm:ubd-multiplication-spectrum）。它没有特征值，因为$4\pi^2 \xi^2$的每个水平集至多有两个点。它是无界的：对$u_a(x) = e^{-\pi a^2 x^2}$，$\lVert A u_a \rVert / \lVert u_a \rVert$的增长像$a^2$一样。

@eq:spub-laplacian-line提示了谱定理应该怎么说。对于博雷尔集$\Omega \subseteq \mathbb{R}$，乘子$\chi_\Omega(4\pi^2 \xi^2)$是一个正交投影，并且
$$ E(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(4\pi^2 \xi^2)} \mathcal{F} $$ {#eq:spub-laplacian-projections}
按照@def:spbd-pvm的意义，它是$\mathbb{R}$上的投影值测度（@fig:spub-opening）。由 Plancherel 定理（@thm:plch-plancherel），它的谱测度是$\mu_u(\Omega) = \lVert E(\Omega) u \rVert^2 = \int_{\{ 4\pi^2 \xi^2 \in \Omega \}} |\hat u(\xi)|^2 \, d\xi$，即$[0, \infty)$上的有限测度，满足$\int \lambda^2 \, d\mu_u = \int (4\pi^2 \xi^2)^2 |\hat u(\xi)|^2 \, d\xi$。它有限当且仅当$\xi^2 \hat u \in L^2$，也就是$u \in H^2(\mathbb{R}) = D(A)$。所以$D(A)$可以从谱测度读出，而$E$的支撑无界。

对有界博雷尔函数$f$∈$[0, \infty)$上，定义$f(A) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$。当$f(\lambda) = e^{-t\lambda}$时，它是热半群乘子$e^{-4\pi^2 t \xi^2}$（@thm:fpde-heat），所以$e^{-tA} u$是$u$与@def:fpde-heat-kernel的热核的卷积。当$f(\lambda) = e^{-it\lambda}$时，它是求解薛定谔方程的乘子$e^{-4\pi^2 i t \xi^2}$（@thm:fpde-schrodinger）。

还有两个问题。没有傅里叶变换的情况下，每一个自伴算符是否都具有如同 @eq:spub-laplacian-projections 所述的投影值测度？以及对于像 $f(\lambda) = \lambda$ 这样的无界算符 $f$，如何定义 $f(A)$ 及其定义域？@sec:spub-integrals 回答了第二个问题，@sec:spub-theorem 回答了第一个问题。

::: check chk:spub-opening
1. 利用$\hat u_a(\xi) = a^{-1} e^{-\pi \xi^2 / a^2}$，求$u_a(x) = e^{-\pi a^2 x^2}$的$\lVert A u_a \rVert^2 / \lVert u_a \rVert^2$。
2. 通过其元素的变换来描述$E([0, 4\pi^2])$的值域。$e^{-\pi x^2}$在此值域中吗？
:::
