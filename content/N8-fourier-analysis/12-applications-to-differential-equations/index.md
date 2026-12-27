---
title: 微分方程的首批应用
---

为了在直线上求解$u - u'' = f$，我们没有积分两次。第5章先取变换，除以$1 + 4\pi^2 \xi^2$，再还原。@fig:fpde-opening展示了这一过程。本章把这条路用于四个物理方程：热传导、波动、半平面内的稳态温度，以及自由量子粒子的运动。

::: figure fig:fpde-opening {fig=n8-fpde-opening width=0.9}
应用$\Delta$的两种方法。直接方式是求导。另一种方式是取变换，乘以$-4\pi^2 |\xi|^2$，再取反变换。
:::

变换之后，每个方程都成了关于时间$t$的常微分方程，每个频率$\xi$对应一个方程。热传导的因子$e^{-4\pi^2 t |\xi|^2}$使高频变小。波动的因子保持能量不变，薛定谔方程的因子绝对值为$1$。

## 目标

学完本章后，你可以：

- 求解$\mathbb{R}^n$上的热方程，初值分别属于$\mathcal{S}$、$L^p$、$L^\infty$和$\mathcal{S}'$，并说明解在什么意义下趋于初值；
- 证明多项式增长解的唯一性；
- 求解波动方程，导出达朗贝尔公式，并证明能量是常数；
- 求半平面内满足给定边界值的有界调和函数及其共轭函数；
- 在$\mathcal{S}'$和$L^2$上定义傅里叶乘子，并证明$u - \Delta u = f$在尺度$H^s$中提升两阶导数；
- 求解自由薛定谔方程，并证明其解会衰减，而$L^2$范数保持不变。

## 先决条件

第5章需要逆变换（@thm:ftr-inversion）、卷积定理（@thm:ftr-convolution）和高斯核（@eq:ftr-gauss-kernel）。第6章需要普朗歇尔定理（@thm:plch-plancherel）和希尔伯特变换（@def:plch-hilbert）。第8章需要缓增分布（@def:tdis-tempered）、缓增增长函数（@def:tdis-temperate-growth）、变换的法则（@prop:tdis-rules、@thm:tdis-isomorphism）以及索博列夫空间（@def:tdis-sobolev）及其嵌入（@thm:tdis-sobolev-embedding）。第4.5节求解圆上的热方程。

从 N2 需要热方程和拉普拉斯算子。从 N5 需要调和函数以及反射原理（@thm:harm-schwarz-reflection）、刘维尔定理（@cor:harm-liouville）和恒等定理（@thm:cif-identity）。从 N6 需要控制收敛定理（@thm:mct-dominated）、积分号下求导（@thm:mct-parameter-derivative）、杨不等式（@prop:lsp-young-convolution）以及$L^p$中平移的连续性（@prop:lsp-translation）。
