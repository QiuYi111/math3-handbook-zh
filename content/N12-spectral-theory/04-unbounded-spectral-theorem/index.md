---
title: 无界自伴算子的谱定理
---

物理中的算子是无界算子。拉普拉斯算子$-\Delta$在$H^2(\mathbb{R}^n)$上、振子算子$-\frac{d^2}{dx^2} + 4\pi^2 x^2$和动量算子$-i \frac{d}{dx}$都是自伴且无界的，因此第三章不适用于它们。然而，傅里叶变换将$-\Delta$转化为乘以$4\pi^2 |\xi|^2$（@prop:sadj-laplacian），而乘法算子是算子所能达到的最对角化的形式（@fig:spub-opening）。

::: figure fig:spub-opening {fig=n12-spub-opening width=0.95}
(a) $-\frac{d^2}{dx^2}$的符号$4\pi^2 \xi^2$。它的值域是$[0, \infty)$，每个正值只在两点处取到。纵轴上的区间$\Omega = [20, 60]$的原像在$\xi$轴上被阴影标出。(b) 谱投影$E(\Omega)$的乘子$\chi_\Omega(4\pi^2 \xi^2)$，即该原像的指示函数。
:::

本章证明每个自伴算子都是这种形式。它关于投影值测度对无界函数积分，借助第二章的凯莱变换证明谱定理$A = \int \lambda \, dE(\lambda)$，并使$A$酉等价于乘以实函数的算子。然后对每个博雷尔函数$f$定义$f(A)$，热算子$e^{-tA}$和酉群$e^{-itA}$是特例。后几节讨论可交换族、拉普拉斯算子、半直线、振子和具有紧预解式的算子，并用快速傅里叶变换计算$f(-\frac{d^2}{dx^2})$。

## 目标

学完本章后，你可以：

- 关于投影值测度对一个无界博雷尔函数积分，并求出该积分的定义域；
- 陈述并证明无界自伴算子的谱定理，包括投影值形式和乘法形式；
- 对博雷尔函数$f$定义$f(A)$，并计算$-\Delta$、动量算子和振子算子的谱投影、谱测度与热算子；
- 判断何时两个无界自伴算子可交换，并同时对角化一个可交换族；
- 通过特征值识别具有紧预解式的算子；
- 在周期盒子和区间上，用快速傅里叶变换和正弦变换计算$f(-\frac{d^2}{dx^2})$。

## 先决条件

从第1章到第3章，你需要乘法算子的谱（@thm:ubd-multiplication-spectrum）、伴随算子与自伴性（@def:sadj-adjoint、@def:sadj-self-adjoint），以及凯莱变换（@def:sadj-cayley、@prop:sadj-cayley）。你还需要有界谱定理及其乘法形式和正规情形（@thm:spbd-spectral、@thm:spbd-multiplication-form、@thm:spbd-normal）。从N8中，你需要普朗歇尔定理（@thm:plch-plancherel）、高斯函数（@thm:ftr-gaussian）、作为乘子的拉普拉斯算子（@prop:fpde-laplacian-multiplier）、热核（@def:fpde-heat-kernel）以及埃尔米特基（@thm:plch-hermite-basis、@prop:uncp-oscillator）。从N7中，你需要紧自伴算子的谱定理（@thm:cst-spectral）和希尔伯特-施密特算子（@prop:cst-hs-compact）。从N6中，你需要单调收敛定理和控制收敛定理（@thm:mct-monotone、@thm:mct-dominated）。

$\mathcal{H}$是复希尔伯特空间，内积为$\langle x, y \rangle$，对$y$线性。$A$是自伴算子，定义域为$D(A)$，$R(z) = (z - A)^{-1}$是它的预解式，$\mathcal{F}$是傅里叶变换，定义为$\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$。
