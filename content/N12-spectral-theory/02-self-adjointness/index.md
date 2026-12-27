---
title: 伴随算子、自伴性与亏指数
---

在量子力学中，区间$[0, 1]$上粒子的动量是算子$-i \frac{d}{dx}$，它作用在$L^2(0, 1)$上。这个公式并未确定算子：第一章已说明，定义域是算子的一部分。对每一个角度$\theta$，条件$u(1) = e^{i\theta} u(0)$给出一个定义域，在其上$-i \frac{d}{dx}$具有特征值$\theta + 2\pi k$、$k \in \mathbb{Z}$，并有一组标准正交的特征函数基（@fig:sadj-opening）。这些算子中的每一个都是动量的合适候选，它们的谱各不相同。本章解释为什么有这么多，以及为什么在$[0, \infty)$上没有这样的算子，而在整个实轴上恰好有一个。

::: figure fig:sadj-opening {fig=n12-sadj-opening width=0.85}
在$k = -2, \dots, 1$时，当$\theta$取遍$[0, 2\pi]$时，满足条件$u(1) = e^{i\theta} u(0)$的$-i \frac{d}{dx}$的特征值是$\theta + 2\pi k$。在$\theta = 2\pi$处，特征值集合又与$\theta = 0$处的相同。圆点标出周期情形$\theta = 0$和反周期情形$\theta = \pi$。
:::

这个工具是定义域稠密的算子的伴随算子。只有等于自身伴随算子（包括定义域也相同）的算子，才适用第四章的谱定理。一个对称算子可能有一个、多个或没有自伴扩张。冯·诺依曼用亏指数来计数这些扩张，而韦伊为半直线上的斯图姆-刘维尔算子找到了一个判别方法。

## 目标

学完本章后，你可以：

- 计算由公式及定义域给出的算子的伴随算子，并利用其图形判断该算子是否可闭。
- 通过分析$A \pm i$的值域，判断一个对称算子是自伴的还是本质自伴的；
- 证明全空间上乘法算子、$-i \frac{d}{dx}$和$-\Delta$以及谐振子的自伴性；
- 由$A^* u = \pm i u$的平方可积解求微分算子的亏指数；
- 用冯·诺依曼定理把所有自伴扩张描述为边界条件；
- 用韦伊二择一定理判断$-\frac{d^2}{dx^2} + q$在半直线上是否需要在无穷远处加条件。

## 先决条件

- 第一章：带定义域的算子（@def:ubd-operator），闭包与核心（@def:ubd-closable、@def:ubd-closure、@prop:ubd-closable-criterion、@def:ubd-core、@prop:ubd-laplacian-core），谱（@def:ubd-spectrum）和乘法算子（@prop:ubd-multiplication-dense、@thm:ubd-multiplication-spectrum）。
- N7：闭算子（@def:omap-closed-operator），@thm:omap-hellinger-toeplitz，@thm:hilb-riesz-frechet，有界伴随算子（@def:sptr-hilbert-adjoint、@prop:sptr-kernel-range），以及由@thm:hilb-decomposition得到$M^{\perp\perp}$是子空间$M$的闭包。
- N8：@thm:plch-plancherel，Sobolev 空间（@def:tdis-sobolev，@prop:tdis-sobolev-integer），@prop:fpde-laplacian-multiplier，@prop:uncp-oscillator和@thm:plch-hermite-basis。
- N3：皮卡-林德罗夫定理（@thm:cmap-picard-lindelof），见第2.8节。

希尔伯特空间$\mathcal{H}$是复数的，其内积$\langle x, y \rangle$在$y$上是线性的，在$x$上是共轭线性的，如同N7所述。在$L^2$上它是$\langle f, g \rangle = \int \overline{f} g$。算子$A$的定义域是$D(A)$，值域是$\operatorname{ran} A$，核是$\ker A$。当$B$是$A$的扩张时，我们写$A \subset B$，并用$\bar A$表示闭包。对于闭的$A$和$z \in \rho(A)$，有$R(z) = (z - A)^{-1}$。傅里叶变换是$\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$。如同第一章所述，对于有界区间$H^1(a, b)$是函数$u(x) = c + \int_a^x v$的空间，满足$v \in L^2(a, b)$，且$u' = v$；$H^2(a, b)$是$u \in H^1(a, b)$的空间，满足$u' \in H^1(a, b)$。
