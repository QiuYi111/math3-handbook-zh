---
title: 本章小结
---

- $H$在$L^2(\mathbb{R})$上的符号是$-i \operatorname{sgn} \xi$。一个块的变换在两端有对数，并按$\frac1x$衰减，因此$L^\infty$或$L^1$上都无界（@eq:hht-block）。
- 对$f \in L^2 \cap L^\infty$，有$(Hf)^2 = f^2 + 2 H(f \, Hf)$（@lem:hht-square）。所以$H$在$L^p(\mathbb{R})$上是有界算子，其中$1 < p < \infty$，有界常数为$\cot \frac{\pi}{2p}$，对$p = 2, 4, 8, \dots$成立（@thm:hht-riesz）。
- 对于$f \in L^1(\mathbb{R})$，$\alpha \, |\{ |Hf| > \alpha \}| \le 9 \lVert f \rVert_1$（@thm:hht-kolmogorov）。证明将$f$分为有界部分和积分值为$0$的若干部分。
- 对于每个测度有限的集合$E$和$\alpha > 0$，有$|\{ |H 1_E| > \alpha \}| = \frac{2|E|}{\sinh \pi \alpha}$（@thm:hht-stein-weiss）。
- 设$f \in L^p(\mathbb{R})$、$1 \le p < \infty$。则$Hf$和$f$的极大函数控制$H^* f$（@thm:hht-cotlar），并且对几乎每一个$x$，都有$H_\varepsilon f(x) \to Hf(x)$（@cor:hht-pointwise）。
- $S_R$和$S_N$由$H$的调制副本组成。所以当$1 < p < \infty$时，部分和在$L^p$中收敛；而当$p = 1$时，这不成立（@thm:hht-partial-sums）。
- 若一个正交级数满足$\sum |a_k|^2 (1 + \log_2 k)^2 < \infty$，则它几乎处处收敛（@thm:hht-rademacher-menshov）。Carleson定理对傅里叶级数去掉了对数（@rem:hht-carleson）。
- 作用在$L^2(\mathbb{R})$上的有界算子，若与平移和缩放可交换，且与反射反交换，则是$H$（@prop:hht-characterization）的倍数。
- 矩阵$\frac{1}{i - j}$、$i \ne j$在$\ell^2(\mathbb{Z})$（@thm:hht-discrete）上具有范数$\pi$，并在$\ell^p(\mathbb{Z})$上对于$1 < p < \infty$（@cor:hht-discrete-lp）有界。
- 离散傅里叶变换计算 $H$，其误差来自周期（@alg:hht-fft），二分法寻找 $H 1_E$ 的水平集（@alg:hht-level-set）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N_p$ | $H$在指数为$p$的空间上的范数 | @sec:hht-riesz |
| $H_\varepsilon f$ | 截断变换 | @sec:hht-truncations |
| $H^* f$ | 极大希尔伯特变换 | @sec:hht-truncations |
| $\tilde f$ | 周期共轭函数 | @sec:hht-fourier |
| $S_R, S_N$ | 部分积分与部分和 | @sec:hht-fourier |
| $\mathcal{C}$ | 卡尔松算子 | @sec:hht-fourier |
| $H_d$ | 离散希尔伯特变换 | @sec:hht-discrete |
