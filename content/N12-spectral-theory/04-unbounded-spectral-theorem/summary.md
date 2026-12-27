---
title: 本章小结
---

- $-\frac{d^2}{dx^2}$在$H^2(\mathbb{R})$上是变换的乘子$4\pi^2 \xi^2$。它无界，谱为$[0, \infty)$，没有特征值，其谱投影是乘子$\chi_\Omega(4\pi^2 \xi^2)$（@eq:spub-laplacian-projections）。
- 对无界博雷尔函数$f$，可以关于投影值测度积分，定义域为满足$\int |f|^2 \, d\mu_x < \infty$的向量构成的稠密定义域$D_f$。该积分是闭的正规算子，伴随为$\int \bar f \, dE$，当$f$为实函数（@prop:spub-integral）时是自伴的。一般说来，和与积只给出扩张。
- 谱定理：每个自伴算子$A$都恰好是一个投影值测度$E$在$\mathbb{R}$（@thm:spub-spectral）上的积分$\int \lambda \, dE(\lambda)$。证明把酉凯莱变换的测度从圆移到直线上，点$1$没有质量（@lem:spub-image）。
- 函数演算$f(A) = \int f \, dE$对每个博雷尔函数$f$都有定义（@def:spub-functional-calculus）。在可分空间上，$A$酉等价于乘以一个实函数（@thm:spub-multiplication-form）。谱是$E$的支集，也是该函数的本质值域；特征值是$E$的原子（@prop:spub-spectrum-support）。
- 当自伴算子的谱投影交换时，称它们强交换；等价地，它们的预解式交换（@def:spub-strongly-commuting、@prop:spub-commuting-resolvents）。有限个这样的算子在$\mathbb{R}^n$上有联合投影值测度和联合乘法形式（@thm:spub-joint）。仅在公共不变核上交换是不够的（@exr:spub-nelson）。
- $-\Delta$在$\mathbb{R}^n$上具有纯绝对连续谱$[0, \infty)$，而$f(-\Delta)$是乘子$f(4\pi^2 |\xi|^2)$（@prop:spub-laplacian）。$e^{-\pi x^2}$的谱测度具有密度$e^{-\lambda/2\pi}/(2\pi\sqrt\lambda)$和质量$\frac{1}{\sqrt 2}$（@ex:spub-gaussian）。正弦变换使半直线上的狄利克雷算子对角化；振子有厄米特基，特征值为$2\pi(2n + 1)$（@prop:spub-oscillator）。
- 自伴算子具有紧预解式，当且仅当它有由特征向量组成的正交归一基，其特征值具有有限重数且趋于无穷（@def:spub-compact-resolvent，@thm:spub-compact-resolvent）。区间上的狄利克雷算子和周期算子都是例子（@ex:spub-dirichlet-interval，@ex:spub-periodic），而$[0, \pi]$上狄利克雷算子的热核是正弦级数（@ex:spub-heat-interval）。
- 在周期盒上，快速傅里叶变换计算$f(-\frac{d^2}{dx^2})$（@alg:spub-fft-calculus），盒子计算的是答案在直线上的周期化（@eq:spub-periodization）。奇延拓把区间上的狄利克雷算子化为盒子上的算子（@alg:spub-sine-calculus）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D_f$ | 博雷尔函数$f$关于投影值测度的积分的定义域 | @sec:spub-integrals |
| $E(\Omega)$ | 自伴算子对应于博雷尔集$\Omega$的谱投影 | @sec:spub-theorem |
| $f(A)$ | 自伴算子$A$的函数演算作用于博雷尔函数$f$ | @sec:spub-multiplication |
| $A_D^{+}$ | 半直线上的狄利克雷算子$-\frac{d^2}{dx^2}$，满足$u(0) = 0$ | @sec:spub-examples |
| $\Delta_{\mathrm{per}}$ | $[0, 1]$上的周期拉普拉斯算子$\frac{d^2}{dx^2}$ | @sec:spub-compact-resolvent |
| $A_L$ | 长度为$L$的周期盒上的算子$-\frac{d^2}{dx^2}$ | @sec:spub-computing |
