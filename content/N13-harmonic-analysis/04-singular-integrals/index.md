---
title: Calderón-Zygmund 奇异积分
---

取$u(x) = e^{-|x|^2}$于平面。其拉普拉斯算子为$\Delta u = (4|x|^2 - 4) \, u$，其另一个二阶导数为$\partial_1 \partial_2 u = 4 x_1 x_2 \, u$。@fig:hcz-opening展示了三个函数。$\partial_1 \partial_2 u$与$\Delta u$的$L^2$范数之比为$\frac{1}{\sqrt 8} = 0.354$。最大的绝对值为$\frac2e = 0.736$和$4$。因此，混合导数在两种范数下均小于拉普拉斯算子。

::: figure fig:hcz-opening {fig=n13-hcz-opening width=0.95}
函数$u = e^{-|x|^2}$在正方形$|x_1|, |x_2| \le 2.5$上的图像、其拉普拉斯算子以及其导数$\partial_1 \partial_2 u$。蓝色表示正值，红色表示负值。每幅图使用各自的刻度：最大绝对值分别为$1$、$4$和$0.736$。
:::

拉普拉斯算子是$n$纯二阶导数的和，在这个和中较大的项可能会相互抵消。假设我们只知道$L^p$中的$\Delta u$的大小。是否存在一个常数$C$，使得
$$ \lVert \partial_i \partial_j u \rVert_p \le C \, \lVert \Delta u \rVert_p $$ {#eq:hcz-question}
对每个$u$都成立，还是$\partial_i \partial_j u$可能远大于$\Delta u$？对于$p = 2$，傅里叶变换给出的常数是$1$。对于$p = 1$和$p = \infty$，若$n \ge 2$，则不存在这样的常数。本章的定理说明：对每个满足$1 < p < \infty$的$p$，都存在一个常数。该定理对所有核大小满足$|x|^{-n}$、具有一定的光滑性且满足足够抵消条件的算子都成立。这是本书的里程碑。

## 目标

学完本章后，你可以：

- 把一个可积函数在某一高度处截断，得到一个有界部分和若干积分值为$0$的部分，这些部分位于互不相交的立方体上；
- 证明：一个在$L^2$上有界、核光滑的算子，在$L^1$上有弱界，并在$1 < p < \infty$时于$L^p$上有界；
- 依核的三个条件判断其截断在$L^p$上是否有界，以及是否收敛；
- 计算齐次核的符号，并用直线上的希尔伯特变换来界定奇核；
- 利用里兹变换，用拉普拉斯算子控制所有二阶导数；
- 同时控制所有截断，并几乎处处证明收敛性；
- 使用取值于希尔伯特空间的函数的定理；
- 计算表格的截断，以及环面上的奇异积分。

## 预备知识

第一章需要@sec:hmx-dyadic的停止立方体、弱$L^p$（@def:hmx-weak-lp）和柯尔莫哥洛夫不等式（@prop:hmx-kolmogorov）。第二章需要马尔钦凯维奇定理（@thm:hip-marcinkiewicz）以及霍尔德不等式的逆命题（@lem:hip-converse）。N6 需要极坐标（@thm:cvar-polar）、杨不等式（@prop:lsp-young-convolution）和极大函数（@thm:ldiff-maximal-inequality）。N8 需要普朗歇尔定理（@thm:plch-plancherel）、$L^2$上的乘子（@def:fpde-multiplier）和$L^2$上的希尔伯特变换（@thm:plch-hilbert-unitary）。第三章讨论$L^p$上的希尔伯特变换，本章以此为例，但本章的证明都不依赖它。

函数取复值，而$L^p$中的函数由博雷尔函数表示。若核是实值的，则其算子把实函数映射为实函数，并且所有界对实函数都成立。我们记$f_\rho$为函数$f(\rho x)$。球面$S^{n-1}$带有曲面测度$\sigma$，且$\sigma(S^{n-1}) = n \omega_n$。当$n = 1$时，该测度为$\{1, -1\}$，而$\sigma$计算球面上的点数。我们用$C_n$表示只依赖于$n$的常数。它在不同行之间可以变化。
