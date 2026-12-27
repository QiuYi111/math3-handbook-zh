---
title: 本章小结
---

- 一种仅通过内积使用数据的方法，在特征空间中以核函数$k(x, y) = \langle \varphi(x), \varphi(y) \rangle$（@sec:krn-opening）运行。
- 正定核是一个对称函数，其格拉姆矩阵是半正定的（@def:krn-kernel）。核的和、积以及极限仍是核（@thm:krn-schur、@prop:krn-closure），高斯核也是如此（@prop:krn-gaussian）。
- 每一个正定核都有且仅有一个相应的复希尔伯特空间（RKHS），其中$f(x) = \langle f, k(\cdot, x) \rangle$（@def:krn-rkhs，@thm:krn-moore-aronszajn）。评估值由范数有界（@prop:krn-evaluation）。
- RKHS 中的带惩罚拟合问题，其最小值点可在形如$\sum_i \alpha_i k(\cdot, x_i)$的和中找到（@thm:krn-representer）。核岭回归的解为$\alpha = (K + \lambda I)^{-1} y$（@prop:krn-ridge，@alg:krn-ridge）。
- 软间隔支持向量机最小化铰链损失加$\frac12 \lVert f \rVert^2$。其对偶问题是 C4 的对偶问题，只是用 Gram 矩阵代替内积（@thm:krn-svm-dual），SMO 算法可求解它（@alg:krn-svm-smo）。
- 核主成分是中心化 Gram 矩阵$J K J$的特征向量（@def:krn-kpca，@prop:krn-centring）。
- 随机傅里叶特征满足$\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$（高斯核），对一对点的误差界为$2 \exp(-D \varepsilon^2 / 8)$（@thm:krn-random-features）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varphi$ | 映入内积空间的特征映射 | @sec:krn-opening |
| $k(x, y)$ | 正定核 | @sec:krn-kernels |
| $K$ | 数据的 Gram 矩阵 $(k(x_i, x_j))$ | @sec:krn-kernels |
| $\sigma$ | 高斯核的宽度 | @sec:krn-kernels |
| $\mathcal{H}_k$ | 核$k$的 RKHS | @sec:krn-rkhs |
| $\lambda$ | 核岭回归的惩罚项 | @sec:krn-representer |
| $C$ | 支持向量机乘子的上界 | @sec:krn-svm |
| $K_c$ | 中心化 Gram 矩阵 $J K J$ | @sec:krn-kpca |
| $z(x)$ | $x$ 的随机傅里叶特征 | @sec:krn-random-features |
