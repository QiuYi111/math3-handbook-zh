---
title: 缓增分布及其傅里叶变换
---

高斯函数$G_\delta(x) = \delta^{-1/2} e^{-\pi x^2/\delta}$对每个$\delta > 0$的面积都是$1$。当$\delta \to 0$时，它的全部面积集中到点$0$。它的变换$e^{-\pi \delta \xi^2}$同时变宽，并且在每个$\xi$处都趋于$1$（@fig:tdis-opening）。因此，位于$0$的单位质量，其变换应当是常数$1$。单位质量不是函数，而常数$1$既不可积，也不平方可积。第5、6章中的任何变换都不适用于它们。

::: figure fig:tdis-opening {fig=n8-tdis-opening width=0.95}
左：高斯函数$G_\delta$，其中$\delta = 1, \frac14, \frac1{16}$，高度为$1, 2, 4$，面积为$1$。右：它们的变换$e^{-\pi \delta \xi^2}$，逐渐变宽，并趋于常数$1$。
:::

本章对这两类对象都给出了变换。这些对象是缓增分布，即施瓦茨空间上的连续线性泛函。它们包括对每个$p$的$L^p$、有限测度、多项式增长函数，以及这些对象的所有导数。本书的重要定理@thm:tdis-isomorphism指出，傅里叶变换是该空间到自身的双射，并且在两个方向上都是连续的。在$L^2$上，它是普朗歇尔定理中的酉算子。

## 目标

学完本章后，你能：

- 用有限多个施瓦茨半范数来有界判断，一个函数、一个测度或一个分布是不是缓增的；
- 把每个运算移到检验函数上，从而对缓增分布求导、相乘、平移和卷积；
- 计算 delta 函数、多项式、波、符号函数以及$\frac1x$的主值的变换；
- 证明该变换是缓增分布空间上的弱*同胚，并说明每一步用的是哪个定理；
- 将周期分布展开为傅里叶级数，并证明狄拉克梳的变换是它自身；
- 用索博列夫空间$H^s(\mathbb{R}^n)$衡量光滑性，并通过除法求解$u - \Delta u = f$。

## 预备知识

第5章需要施瓦茨空间（@def:ftr-schwartz）及其半范数、不变性定理（@thm:ftr-schwartz-invariant）、乘法公式（@thm:ftr-multiplication）和反演（@thm:ftr-inversion）。第6章需要普朗歇尔定理（@thm:plch-plancherel）和希尔伯特变换（@def:plch-hilbert）。第8.6节用到泊松求和（@thm:psum-poisson，@thm:psum-lattice），第8.7节与圆上的索博列夫空间（@def:ltwo-sobolev）作比较。N6中需要控制收敛定理（@thm:mct-dominated）、富比尼定理（@thm:fub-fubini）、赫尔德不等式（@thm:lsp-holder）、磨光化（@prop:lsp-mollify）和极坐标（@thm:cvar-polar）。N7中需要弱*拓扑（@def:wtop-weak-star）和分布（@def:lcvx-distribution）。

有些习题还用到 Riesz-Fréchet 定理（@thm:hilb-riesz-frechet）和 Hahn-Banach 定理（@thm:hahn-complex）、$L^1$的对偶（@thm:refl-l1-dual）、恒等定理（@thm:cif-identity）以及狄利克雷积分（@prop:res-dirichlet-integral）。

N7的第12章定义了开集上的分布。这里回顾我们用到的内容，并沿用其记号：$\delta_a$表示$a$处的 delta，$\operatorname{pv} \frac1x$表示主值（@prop:lcvx-principal-value）。我们用$T(\varphi)$表示 N7 中写作$\langle T, \varphi \rangle$的配对，因为在本卷中$\langle \cdot , \cdot \rangle$表示内积。与前面一样，$\hat \varphi(\xi) = \int \varphi(x) e^{-2\pi i x \cdot \xi} \, dx$，$\check \varphi(x) = \hat \varphi(-x)$。
