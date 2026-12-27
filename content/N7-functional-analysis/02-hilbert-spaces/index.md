---
title: 希尔伯特空间与正交投影
---

哪个次数不超过$2$的多项式在$[-1, 1]$上最接近$f(x) = |x|$？答案取决于我们如何衡量误差。如果误差是$|f - p|$的最大值，则最佳二次多项式为$x^2 + \frac18$，误差为$\frac18$。如果误差是平方积分的平方根，即$\big( \int_{-1}^{1} |f - p|^2 \, dx \big)^{1/2}$，则最佳二次多项式为$\frac{3}{16} + \frac{15}{16} x^2$，误差为$1/\sqrt{96} \approx 0.102$。第二个答案来自一个线性方程组，因为第二种误差来源于一个内积。@fig:hilb-opening展示了两个答案。

::: figure fig:hilb-opening {fig=n7-hilb-opening width=0.95}
左图：函数$f(x) = |x|$在$[-1, 1]$（黑色）上的最佳二次$q(x) = x^2 + \frac18$（以上确界范数衡量）及其最佳二次$p(x) = \frac{3}{16} + \frac{15}{16} x^2$（以$L^2$范数衡量）。右图：误差$f - q$与$f - p$。误差$f - q$在五个点上交替取值$\pm \frac18$。
:::

本章研究由内积产生的范数的完备空间：希尔伯特空间。在这些空间中，每个点在每个闭子空间中都有最近点，每个有界线性泛函都是与某个固定向量的内积。每个向量都可以表示为其在一组正交归一基下的级数之和。这些事实将逼近问题和微分方程问题转化为线性代数问题。

## 目标

学完本章后，你可以：

- 判断一个范数是否来自内积，可使用平行四边形法则；
- 将向量沿闭子空间及其正交补空间分解，并利用Gram矩阵计算最佳逼近；
- 求有界线性泛函的向量及其范数；
- 将向量在完备正交系中展开，并利用帕塞瓦尔恒等式求和。
- 用Lax-Milgram定理和Galerkin方法，将边值问题转化为弱形式并求解。

## 先决条件

从A1和A2你需要内积空间（@def:inner-product-space，@def:cip-hermitian-inner-product），柯西-施瓦茨不等式（@thm:cip-cauchy-schwarz），格拉姆-施密特过程（@alg:gram-schmidt，@alg:cip-gram-schmidt），有限列表的贝塞尔不等式（@prop:cip-bessel），以及佐恩引理（@thm:fld-zorn）。从N6你需要空间$L^p$以及里斯-菲舍尔定理（@thm:lsp-riesz-fischer），阶梯函数和连续函数的稠密性（@thm:lsp-dense），以及投影定理（@thm:lsp-projection）。从N6你还需要在$L^2$上的泛函的里斯表示（@prop:lsp-l2-functional）以及绝对连续函数（@def:ldiff-absolutely-continuous，@thm:ldiff-ftc）。从N3你需要魏尔斯特拉斯定理及其三角形式（@thm:sw-weierstrass，@cor:sw-trigonometric），可分度量空间（@def:mtop-separable）和压缩原理（@thm:cmap-banach）。参见N4和C1中的勒让德多项式的公式（@thm:frob-legendre-orthogonal，@eq:frob-legendre-norm，@eq:bap-legendre）。从第一章你需要$\ell^p$、$c_{00}$和$C[0, 1]$（@sec:bsp-examples）。

在本章中，标量场$\mathbb{K}$是$\mathbb{R}$或$\mathbb{C}$。一个内积$\langle x, y \rangle$在$y$上是线性的，在$x$上是共轭线性的，如同A2中的$\langle c x, y \rangle = \overline{c} \langle x, y \rangle$。空间$H_0^1$由@sec:hilb-examples构成，Lax-Milgram定理属于@sec:hilb-lax-milgram，仅使用实数标量。
