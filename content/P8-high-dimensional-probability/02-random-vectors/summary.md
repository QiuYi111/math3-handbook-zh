---
title: 本章小结
---

- $\mathbb{R}^n$中一个标准高斯向量的长度，均值接近$\sqrt n$，方差小于$1$，并趋于$\frac12$（@ex:rvd-gaussian-length）。
- 若各坐标相互独立，$\mathbb{E}[X_i^2] = 1$，且每个坐标的范数至多为$K$，则$\big\lVert \lvert X \rvert - \sqrt n \big\rVert_{\psi_2} \le C K^2$（@thm:rvd-norm）。
- 称$X$是各向同性的，如果$\mathbb{E}[X X^{\mathsf T}] = I_n$（@def:rvd-isotropic）。那么$\mathbb{E} \langle X, x \rangle^2 = \lvert x \rvert^2$，$\mathbb{E} \lvert X \rvert^2 = n$，且对独立的各向同性$Y$有$\mathbb{E} \langle X, Y \rangle^2 = n$（@prop:rvd-isotropic）。
- $g$的方向在球面上均匀分布，且与长度独立（@lem:rvd-direction）。球面、立方体、高斯分布、缩放后的基，以及满足$\sum u_i u_i^{\mathsf T} = A I_n$的向量族，都给出各向同性的分布（@prop:rvd-gallery）。
- 范数$\lVert X \rVert_{\psi_2}$是所有投影的上确界（@def:rvd-sub-gaussian）。对独立坐标（@prop:rvd-product）和球面（@thm:rvd-sphere）情形，它不依赖于$n$就有界。若随机向量取为基础向量，则其范数为$\sqrt{n/\log(n+1)}$。
- $\sqrt n \, \theta$的若干个坐标收敛于标准高斯向量（@thm:rvd-maxwell），而$k$个坐标的误差阶为$k/n$（@rem:rvd-diaconis-freedman）。
- 在$\mathbb{R}^n$中，有$e^{n \varepsilon^2/4}$个单位向量，其两两点积的绝对值均小于$\varepsilon$（@prop:rvd-almost-orthogonal）。
- $\langle g, u \rangle$与$\langle g, v \rangle$的符号之积，其均值为$\frac2\pi \arcsin \langle u, v \rangle$（@lem:rvd-sign-identity）。由此得到带Krivine常数的Grothendieck不等式（@thm:rvd-grothendieck），以及最大割问题的因子$0.8786$（@prop:rvd-rounding）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $g$ | $\mathbb{R}^n$中的一个标准高斯向量 | @sec:rvd-opening |
| $\Sigma$ | 第二阶矩矩阵 $\mathbb{E}[X X^{\mathsf T}]$ | @sec:rvd-isotropic |
| $\sigma_{n-1}$ | 在$S^{n-1}$上的均匀概率测度 | @sec:rvd-gallery |
| $\theta$ | 一个服从$\sigma_{n-1}$分布的随机点 | @sec:rvd-gallery |
| $\lVert X \rVert_{\psi_2}$ | 随机向量的子高斯范数 | @sec:rvd-sub-gaussian |
| $c_n$ | $n \ge 3$时$\sqrt n \, \theta_1$的密度的最大值 | @sec:rvd-maxwell |
| $\varphi_k$ | 标准高斯向量在 $\mathbb{R}^k$ 中的密度 | @sec:rvd-maxwell |
| $x^{\otimes q}$ | 由$x$的坐标的所有乘积构成的向量，坐标个数为$q$ | @sec:rvd-grothendieck |
