---
title: 函数演算与斯通定理
---

N8 用乘子$e^{-4\pi^2 t |\xi|^2}$和$e^{-4\pi^2 i t |\xi|^2}$求解热方程和自由薛定谔方程。根据第4章，它们分别是$H = -\Delta$的$e^{-tH}$和$e^{-itH}$。第二个构成一个酉群；在它的作用下，高斯波包会扩散，但范数保持不变（@fig:ston-opening）。

::: figure fig:ston-opening {fig=n12-ston-opening width=0.95}
(a) 当$t = 0$、$0.1$、$0.2$和$0.4$时，$|e^{-itH} u|^2$在$u = e^{-\pi x^2}$和$H = -\frac{d^2}{dx^2}$下的密度。(b) 面积$\lVert e^{-itH} u \rVert^2 = 1/\sqrt 2$保持不变，而宽度几乎线性增长。
:::

在无界函数的函数演算之后，斯通定理表明：每个强连续酉群都是唯一一个自伴算子$A$的$e^{itA}$。因此，自伴算子、投影值测度和酉群彼此相互确定。后面的各节求核心，把$e^{-itA} x$的长期行为与$x$的谱类型联系起来，并用乘积逼近$e^{it(A + B)}$，由此得到分裂步方法。

## 目标

学完本章后，你可以：

- 运用无界自伴算子的函数演算：复合函数，取极限，用谱映射求谱，并构造$A^s$和$e^{-tA}$；
- 识别强连续酉群，求其生成元，并证明斯通定理；
- 证明定义域中一个稠密的不变子空间是核心，并将此结果用于平移、伸缩和$-\Delta$；
- 通过维纳定理和 RAGE 定理，将$e^{-itA} x$的长期行为与$x$的谱测度联系起来；
- 证明特罗特乘积公式，并用李分裂步和斯特朗分裂步计算薛定谔方程的解。

## 预备知识

第4章：谱定理与函数演算（@thm:spub-spectral、@prop:spub-integral、@lem:spub-image），以及拉普拉斯算子、动量与谐振子（@prop:spub-laplacian、@ex:spub-momentum、@prop:spub-oscillator）。第1至3章：核心、自伴性的判据与谱子空间（@def:ubd-core、@thm:sadj-basic-criterion、@thm:spbd-spectral-subspaces）。N8：热方程与薛定谔方程（@thm:fpde-heat、@thm:fpde-schrodinger）。N7：巴拿赫-斯坦豪斯定理（@thm:omap-banach-steinhaus）与紧算子（@prop:fred-finite-rank-limit）。

$\mathcal{H}$是复希尔伯特空间，内积为$\langle x, y \rangle$，对$y$线性。$A$是自伴算子，有投影值测度$E$、谱测度$\mu_x$和预解式$R(z) = (z - A)^{-1}$。酉群记作$U(t) = e^{itA}$，其生成元为$A$；哈密顿量$H$的量子时间演化为$e^{-itH}$。傅里叶变换为$\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$。
