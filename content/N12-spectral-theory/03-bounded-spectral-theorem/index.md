---
title: 有界自伴算子的谱定理
---

自伴矩阵在由特征向量组成的正交基下是对角矩阵，N7 把这一结论推广到了紧自伴算子（@thm:cst-spectral）。$L^2[0, 1]$上的乘法算子$M_x$是自伴的，而且完全没有特征向量。但它在算子的意义下已尽可能对角：它在每个点$x$处乘以数$x$。$\ell^2(\mathbb{Z})$上的离散拉普拉斯算子也没有特征向量，而傅里叶级数把它化为一个乘法算子（@fig:spbd-opening）。

::: figure fig:spbd-opening {fig=n12-spbd-opening width=0.95}
(a) $[-\pi, \pi]$上的函数$2 - 2 \cos \theta$。(b) 该函数在$20000$个等距点$\theta$处的取值直方图，与反正弦密度$1 / (\pi \sqrt{\lambda (4 - \lambda)})$对比。这些值集中在$0$和$4$附近，也就是图像平坦的地方。
:::

本章证明每个有界自伴算子都是这种类型。它把 N7 的连续函数演算推广到有界博雷尔函数，把$A = \int \lambda \, dE(\lambda)$写成以正交投影为值的测度$E$的积分，并使$A$酉等价于一个乘法算子。接着用向量的谱测度把谱分成纯点部分、绝对连续部分和奇异连续部分。最后几节讨论正规算子和酉算子，并用 Lanczos 过程计算谱测度。

## 目标

学完本章后，你可以：

- 计算矩阵、乘法算子和离散拉普拉斯算子的向量的谱测度；
- 对定义在有界博雷尔函数$f$上的$f(A)$给出定义，并使用其运算法则，包括强极限；
- 陈述并证明谱定理的投影值形式及其乘法形式；
- 把希尔伯特空间分解为算子的纯点部分、绝对连续部分和奇异连续部分，并求出这三部分的谱；
- 将定理推广到正规算子和酉算子，并求傅里叶变换的四个谱投影；
- 用 Lanczos 过程计算谱测度的矩和高斯求积公式。

## 预备知识

从 N7 需要连续函数演算及其推论（@thm:gelf-functional-calculus、@prop:gelf-spectral-mapping、@prop:gelf-square-root），自伴算子和正规算子的谱（@thm:sptr-self-adjoint、@thm:sptr-normal-radius）。还需要乘法算子$M$（@prop:sptr-multiplication）以及 Riesz-Fréchet 定理（@thm:hilb-riesz-frechet）。从 N6 需要 Riesz 表示定理（@thm:rmk-riesz、@thm:rmk-regular）、控制收敛定理（@thm:mct-dominated）和 Lebesgue 分解（@thm:radn-lebesgue-decomposition）。从 N8 需要 Herglotz 定理（@thm:ltwo-herglotz）以及 Hermite 基（@thm:plch-hermite-basis、@cor:plch-eigenvalues）。从 N3 需要 Stone-Weierstrass 定理（@thm:sw-stone-weierstrass），从第 1 章需要乘法算子的谱（@thm:ubd-multiplication-spectrum）。

$\mathcal{H}$是复希尔伯特空间，内积为$\langle x, y \rangle$，对$y$线性。N7 记作$H$和$T$；这里$A$是有界自伴算子，$T$是有界正规算子。从@sec:spbd-multiplication起，$\mathcal{H}$是可分的。
