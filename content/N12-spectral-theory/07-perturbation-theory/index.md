---
title: 扰动理论：Kato-Rellich 定理与解析族
---

氢的哈密顿量是$L^2(\mathbb{R}^3)$中的$-\Delta - 1/|x|$。势能无界，所以第二章关于有界扰动的结论不适用。但在奇点附近，动能增长得更快（@fig:krel-opening）。

::: figure fig:krel-opening {fig=n12-krel-opening width=0.95}
(a) 势能$V(x) = -1/|x|$，基态能量$-\frac14$，以及基态$\psi = e^{-r/2}$的密度$4\pi r^2 |\psi|^2 / \lVert \psi \rVert^2$，其中$r = |x|$。(b) 高斯函数$u = e^{-r^2/2s^2}$（$\lVert u \rVert = 1$）的动能$\lVert \nabla u \rVert^2$与势能$\langle u, V u \rangle$，随宽度$s$的变化。当$s \to 0$时，前者按$s^{-2}$增长，后者只按$s^{-1}$增长。
:::

本章把这一比较说得更精确。相对于$A$较小的扰动保持自伴性、定义域和下界；而二次型方法可以处理更奇异的势能。$A + \beta B$的一个孤立特征值随$\beta$解析变化，但对非谐振子，这个级数发散。预解式的两种收敛方式决定了谱在极限下如何变化。

## 目标

学完本章后，你可以：

- 计算相对界，并证明Kato-Rellich定理及Kato关于$-\Delta + V$的定理；
- 用 KLMN 定理，借助 Hardy 不等式和 δ 势，把算子$-\Delta + V$定义为二次型之和；
- 用 Riesz 投影证明孤立特征值是稳定的，并证明 (A) 型解析族的单特征值是解析的；
- 计算瑞利-薛定谔级数的前几项，并解释非谐振子的级数为什么发散；
- 把范数收敛和强预解收敛与谱的收敛联系起来，并在 Hermite 基中计算特征值。

## 先决条件

第一章至第六章：算子的核心、自伴性的判据、预解式与谐振子（@def:ubd-core、@thm:sadj-basic-criterion、@thm:ubd-resolvent-analytic、@ex:sadj-oscillator）、带紧预解式的谱定理（@thm:spub-spectral、@thm:spub-compact-resolvent）以及闭二次型（@thm:qfrm-representation）。N8：Sobolev 空间与傅里叶反演定理（@thm:tdis-sobolev-embedding、@thm:ftr-inversion）。N7 和 N5：Banach-Steinhaus 定理与柯西定理（@thm:omap-banach-steinhaus、@thm:cint-general）。

$\mathcal{H}$上的内积$\langle x, y \rangle$关于$y$是线性的。闭算子$A$的预解式是$R(z) = (z - A)^{-1}$，对$z \in \rho(A)$成立；自伴算子$A$有投影值测度$E$和谱测度$\mu_x$。$H_0 = -\Delta$在$H^2(\mathbb{R}^n)$上成立。傅里叶变换是$\hat u(\xi) = \int u(x) e^{-2\pi i x \xi} \, dx$，所以$H_0$是乘子$4\pi^2 |\xi|^2$。振子是$-\frac{d^2}{dx^2} + x^2$，其特征函数为 Hermite 函数$g_n$，特征值为$2n + 1$（@ex:sadj-oscillator）。
