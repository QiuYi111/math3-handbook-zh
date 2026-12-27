---
title: Calderón-Zygmund 估计与 Lᵖ 理论
---

在$\Delta u$中能看到$D^2 u$的多少内容？拉普拉斯算子把$n$个二阶导数加起来，对混合导数只字未提。但对检验函数，$|D^2 u|^2$的积分仍等于$(\Delta u)^2$的积分。这个和在均方意义下知道自己的全部组成部分。

本章对$p$次方提出同样的问题。答案是：在$1 < p < \infty$时为“是”，在两个端点处为“否”。这是 Calderón 和 Zygmund 1952 年的一个定理，它开创了一个新的领域。证明需要一种新工具：把函数分成一个有界部分，以及一个只在少数立方体上很大的部分。

::: figure fig:ecz-opening {fig=n11-ecz-opening width=0.95}
考虑正方形$|x|, |y| \le 1$上的函数$u = xy \log r$。(a)$\Delta u = \frac{4xy}{r^2}$，其值在$-2$和$2$之间。(b)$\partial_{12} u$，它在$0$处趋于$-\infty$。两幅图中等值线的取值相同。
:::

借助拉普拉斯算子（Laplacian）的不等式，第六章的冻结系数法给出连续系数算子的估计。这些估计对$L^p$中的右端项成立，而右端项不必有界。该法还给出在$L^p$中有两个弱导数的解，且方程几乎处处成立。

最后一部分讲得更深。如果系数只是有界可测的，就得不到二阶导数。但弱解的梯度比定义所说的要好一些：对某个$p > 2$，它属于$L^p$。这种提升虽小，却是该理论中最有用的事实之一。

## 目标

学完本章后，你可以：

- 在高度$t$处用停止立方体分割函数，并利用分出的两部分；
- 用$\Delta u$在$L^p$中证明$D^2 u$的界，并说明该界在$p = 1$和$p = \infty$时不成立；
- 陈述连续系数算子在$W^{2,p}$中的估计，并说明常数依赖哪些量；
- 解$-\Delta u = f$在$W^{2,p}(U)$中关于$f \in L^p(U)$；
- 用反向 Hölder 不等式把指数提高；
- 用快速傅里叶变换计算二阶导数。

## 先决条件

第一章：空间 $W^{k,p}(U)$（@def:esb-sobolev-space）、密度（@prop:esb-local-approximation）和迹（@thm:esb-trace-kernel）。第二章：紧致性（@thm:esm-rellich-kondrachov）、梯度的插值（@lem:esm-interpolation）以及 Sobolev-Poincaré 不等式（@cor:esm-sobolev-poincare）。第四章：Caccioppoli 不等式（@prop:edq-caccioppoli）和光滑 Dirichlet 问题（@cor:edq-classical）。第六章：冻结系数和 @lem:esc-absorb。N6：极大函数的弱界（@thm:ldiff-maximal-inequality）、Vitali 引理（@thm:ldiff-vitali-lemma）和层饼公式（@prop:fub-layer-cake）。N7：$L^p$ 的对偶（@thm:refl-lp-dual）。N8：Plancherel 定理（@thm:plch-plancherel）。N9：牛顿位势（@thm:pgn-newtonian）。

本章$n \ge 2$。对于$n = 1$，只有一个二阶导数，所以无需证明。关于立方体的引理也适用于$n = 1$，此时立方体就是区间，有些例子会在直线上用到它们。我们用$\lVert f \rVert_p$表示$L^p(\mathbb{R}^n)$中的范数，用$p' = \frac{p}{p-1}$表示共轭指数，用$\lVert D^2 u \rVert_p$表示$|D^2 u| = \big( \sum_{i,j} (\partial_{ij} u)^2 \big)^{1/2}$的范数。字母$C$代表可以逐行变化的常数。
