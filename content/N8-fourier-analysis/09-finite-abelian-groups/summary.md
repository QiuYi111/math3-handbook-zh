---
title: 本章小结
---

- 有限阿贝尔群$G$的一个特征是一个函数，它的值的模为$1$，且满足$\chi(x + y) = \chi(x)\chi(y)$（@def:fagr-character）。在$\mathbb{Z}/N\mathbb{Z}$上，特征是$\chi_k(j) = e^{2\pi i jk/N}$（@prop:fagr-cyclic-characters）；在乘积群上，特征是乘积（@prop:fagr-product）。
- 这些特征构成标准正交集（@thm:fagr-orthogonality），共有$|G|$个（@thm:fagr-dual-size）。
- 变换$\hat f(\chi)$是$f \overline{\chi}$（@def:fagr-fourier）的平均值。它有反演公式（@thm:fagr-inversion），保持内积（@thm:fagr-plancherel），并将卷积变为乘积（@prop:fagr-convolution）。对偶的对偶是$G$（@thm:fagr-double-dual）。
- 狄利克雷特征来自模$q$的单位（@def:fagr-dirichlet-character），它们的线性组合可以挑出一个剩余类（@prop:fagr-progression）。
- 特征把与平移可交换的映射对角化（@prop:fagr-circulant）。$\mathbb{Z}/N\mathbb{Z}$上的懒惰随机游走的特征值为$\cos^2 \frac{\pi k}{N}$，大约需要$N^2$步达到混合。
- 沃尔什-哈达玛变换只使用正负号，需要$n 2^n$次加法和减法（@prop:fagr-walsh）。
- 基 2 变换用$\frac N2 \log_2 N$次乘法代替$N^2$次乘法（@thm:fagr-fft）。做三次变换可以把两个多项式相乘（@cor:fagr-multiplication）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\chi(x)$ | 有限阿贝尔群的一个特征或狄利克雷特征的值 | @sec:fagr-characters |
| $\chi_k$ | $\mathbb{Z}/N\mathbb{Z}$的特征$e^{2\pi i jk/N}$；平凡特征的指标是 0 | @sec:fagr-characters |
| $\hat G$ | $G$的对偶群，即特征在乘法下构成的群 | @sec:fagr-fourier |
| $\hat f(\chi)$ | $f$在$G$上的傅里叶变换，即$f$乘以特征的共轭后的平均值 | @sec:fagr-fourier |
| $f * g$ | $G$上的卷积，即$f(x - y) g(y)$对$y$的平均值 | @sec:fagr-fourier |
| $W_n$ | 阶为$2^n$的沃尔什-哈达玛矩阵 | @sec:fagr-uses |
| $\omega_N$ | 单位根 $e^{2\pi i/N}$ | @sec:fagr-fft |
