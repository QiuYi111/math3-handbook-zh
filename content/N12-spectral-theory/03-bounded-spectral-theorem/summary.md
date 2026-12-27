---
title: 本章小结
---

- $M_x$在$L^2[0, 1]$上没有特征向量，$-\Delta$在$\ell^2(\mathbb{Z})$上也没有，但$\langle \delta_0, p(-\Delta) \delta_0 \rangle$是$p$关于反正弦分布的积分。测度取代了特征值权重。
- 每个向量$x$在$\sigma(A)$上都有一个谱测度$\mu_x$，使得对连续函数$f$有$\langle x, f(A) x \rangle = \int f \, d\mu_x$，这由 Riesz 表示定理得出（@def:spbd-spectral-measure，@ex:spbd-matrix-measure）。
- 博雷尔演算把$f \mapsto f(A)$推广到有界博雷尔函数。它是一个乘法$*$映射，满足$\lVert f(A) x \rVert^2 = \int |f|^2 \, d\mu_x$，并把有界点态收敛变成强收敛（@thm:spbd-borel-calculus）。
- 投影值测度把博雷尔集对应到正交投影，且在强意义下可数可加，有界博雷尔函数可以对它积分（@def:spbd-pvm，@prop:spbd-pvm-integral）。
- 谱定理：存在唯一的紧支撑投影值测度$E$，使得$A = \int \lambda \, dE(\lambda)$且$E(\Omega) = \chi_\Omega(A)$（@thm:spbd-spectral）。它的支撑是$\sigma(A)$，而$E(\{\lambda\})$是到$\ker(A - \lambda)$上的投影（@prop:spbd-support）。对$M_x$，$E(\Omega)$是乘以$\chi_\Omega$的乘法算子（@ex:spbd-position）。
- 在可分空间上，$\mathcal{H}$是若干个循环子空间的正交和（@def:spbd-cyclic，@lem:spbd-cyclic-decomposition），并且$A$与某个有限测度空间上的$L^2$空间上乘以一个实函数的算子是酉等价的（@thm:spbd-multiplication-form）。对$-\Delta$，偶向量和奇向量给出两个循环子空间（@ex:spbd-laplacian-form）。
- 谱测度的勒贝格分解把$\mathcal{H}$分解为约化子空间$\mathcal{H}_{pp} \oplus \mathcal{H}_{ac} \oplus \mathcal{H}_{sc}$，由此得到纯点谱、绝对连续谱和奇异连续谱（@thm:spbd-spectral-subspaces，@def:spbd-spectral-types）。康托测度是奇异连续的（@ex:spbd-cantor），而秩一扰动可以产生一个特征值（@ex:spbd-rank-one）。
- 有界正规算子是$\sigma(T) \subseteq \mathbb{C}$上的投影值测度的$\int z \, dE(z)$（@thm:spbd-normal）。对于傅里叶变换，四个谱投影都是$\mathcal{F}$的多项式（@ex:spbd-fourier）。
- $\mu_x$的矩可以由$A$的幂算出，但它们不能很好地确定测度（@alg:spbd-moments）。Lanczos 过程给出一个雅可比矩阵$J_N$，其特征值和第一个特征向量分量的平方分别是$\mu_x$的高斯求积公式的节点和权重（@alg:spbd-lanczos，@prop:spbd-gauss-quadrature，@ex:spbd-lanczos-laplacian）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mu_x$ | 向量 $x$ 的谱测度 | @sec:spbd-borel |
| $\mu_{x, y}$ | 复谱测度的$x$与$y$，由极化得到 | @sec:spbd-borel |
| $B_b(K)$ | 在$K$上的有界博雷尔函数 | @sec:spbd-borel |
| $f(A)$ | $A$ 的博雷尔函数演算 | @sec:spbd-borel |
| $\chi_\Omega$ | 集合 $\Omega$ 的指示函数 | @sec:spbd-borel |
| $E(\Omega)$ | 博雷尔集$\Omega$的谱投影 | @sec:spbd-pvm |
| $\int f \, dE$ | $f$对投影值测度的积分 | @sec:spbd-pvm |
| $\mathcal{H}_x$ | $x$的循环子空间 | @sec:spbd-multiplication |
| $\mathcal{H}_{pp}, \mathcal{H}_{ac}, \mathcal{H}_{sc}$ | 纯点部分、绝对连续部分和奇异连续子空间 | @sec:spbd-types |
| $\sigma_{pp}, \sigma_{ac}, \sigma_{sc}$ | 点谱、绝对连续谱和奇异连续谱 | @sec:spbd-types |
| $J_N$ | $N$ 步 Lanczos 过程的 Jacobi 矩阵 | @sec:spbd-computing |
