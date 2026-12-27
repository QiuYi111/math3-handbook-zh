---
title: 本章小结
---

- $\mathbb{R}^n$上的线性映射$T$把可测集映成可测集，且$m(T(E)) = |\det T| \, m(E)$（@thm:cvar-linear）。证明把$T$分解为初等映射。旋转保持 Lebesgue 测度（@prop:cvar-rotation）。
- 对于一个$C^1$映射$\varphi$，小立方体$Q(x, s)$的像的测度至多为$(|\det D\varphi(x)| + \varepsilon) s^n$（@prop:cvar-cube-image）。
- 利普希茨映射把零测集映为零测集（@thm:cvar-lipschitz-null）。因此，$C^1$映射把零测集和可测集映为同类集合（@cor:cvar-c1-measurable），并且$C^1$映射从$\mathbb{R}^n$到$\mathbb{R}^n$的临界值构成零测集（@thm:cvar-sard）。
- 对于一个$C^1$微分同胚$\varphi : U \to V$，$m(\varphi(E)) = \int_E |\det D\varphi| \, dm$，以及$\int_V f \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm$，对每一个$f \ge 0$和每一个可积函数$f$（@thm:cvar-change-of-variables）。证明通过沿小立方体对测度$E \mapsto m(\varphi(E))$进行求导，并利用逆映射得到反向不等式。
- 球面的面积测度是 $\sigma(A) = n \, m(C_A)$（@def:cvar-surface-measure）。每一个贝尔集 $f \ge 0$都满足 $\int f \, dm = \int_0^\infty \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \, r^{n-1} \, dr$，且 $\sigma$在旋转下不变（@thm:cvar-polar）。
- 一个径向函数$f(x) = f_0(|x|)$具有$\int f \, dm = n \omega_n \int_0^\infty f_0(r) r^{n-1} \, dr$（@def:cvar-radial）。因此，$|x|^{-a}$在$0$附近可积当且仅当$a < n$，在无穷远处可积当且仅当$a > n$（@prop:cvar-power-integrable）。
- 高斯积分是$\int e^{-|x|^2} \, dm = \pi^{n/2}$（@prop:cvar-gaussian）。用径向公式可以得到球面的面积$\sigma(S^{n-1}) = n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$和球体的体积$\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$（@prop:cvar-sphere-area，@alg:cvar-ball-volume）。当$n = 7$时面积最大。$\mathbb{R}^n$中标准高斯向量的长度几乎总是落在$\sqrt n$的$2$范围以内。
- 若$X$的密度为$f$，则$\varphi(X)$的密度为$f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)|$（@prop:cvar-density）。盒-穆勒方法将两个均匀值转化为两个相互独立的标准正态值（@prop:cvar-box-muller）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\det D\varphi(x)$ | $\varphi$在$x$处的雅可比行列式 | @sec:cvar-cubes |
| $Q(x, s)$ | 以$x$为中心、边长为$s$的闭立方体 | @sec:cvar-cubes |
| $\lVert A \rVert$ | 矩阵$A$的算子范数 | @sec:cvar-cubes |
| $S^{n-1}$ | $\mathbb{R}^n$的单位球面 | @sec:cvar-polar |
| $\omega_n$ | $\mathbb{R}^n$中单位球的体积 | @sec:cvar-polar |
| $C_A$ | 由满足$0 < r < 1$且$\xi \in A$的点$r\xi$构成的锥 | @sec:cvar-polar |
| $\sigma$ | $S^{n-1}$上的表面测度 | @sec:cvar-polar |
