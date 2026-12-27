---
title: 本章小结
---

- 一个类函数在$G$上的积分是$\frac{1}{|W|}\int_T fJ \, dt$（@thm:wint-integration）。对于$U(n)$，特征值的密度与$\prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2$（@cor:wint-eigenvalues）成正比。
- 对于半单$G$，有$\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$（@prop:wint-lattices）。
- 不可约特征标是$A_{\lambda + \rho}/A_\rho$（@thm:wint-character-formula）。
- 不可约表示对应于$X^*(T)$中@thm:wint-highest-weight的主权重。
- 维度是正根的乘积（@cor:wint-dimension）。
- 在$U(n - 1)$下，表示$V(\lambda)$分解为位于$\lambda$（@thm:wint-branching）各项之间的$V(\mu)$。其维数是模式的个数。
- $V(\lambda)$的矩阵系数是$-\Omega$的特征函数，特征值为$c_\lambda$（@prop:wint-laplacian）。$V(\lambda)$是$G$上函数构成的$\Gamma(\lambda)$空间（@thm:wint-borel-weil）。
- 特征标与张量积用整数计算（@alg:wint-character，@alg:wint-tensor）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M_k(n)$ | $\lvert\operatorname{tr} g\rvert^{2k}$在$U(n)$上的平均值 | @sec:wint-opening |
| $\rho$ | 正根之和的一半 | @sec:wint-opening |
| $J$ | 在$T$上的权重函数 | @sec:wint-integration |
| $P$ | 在共根上的整数权重 | @sec:wint-weights |
| $V_\mu$ | $V$中权重$\mu$的空间 | @sec:wint-weights |
| $\mu \le \lambda$ | $\lambda - \mu$ 是正根的和 | @sec:wint-weights |
| $A_\nu$ | $e^{w\nu}$的交替和 | @sec:wint-character |
| $V(\lambda)$，$\chi_\lambda$ | 最高权为$\lambda$的不可约表示，及其特征标 | @sec:wint-highest-weight |
| $f^\lambda$ | 在$\mathbb{C}^n$的张量幂中，$V(\lambda)$的重数 | @sec:wint-unitary |
| $\Omega$，$c_\lambda$ | 卡西米尔算子，及其符号取反后的特征值 | @sec:wint-laplacian |
| $\Gamma(\lambda)$ | 博雷尔-韦伊定理中$G$上的函数 | @sec:wint-laplacian |
