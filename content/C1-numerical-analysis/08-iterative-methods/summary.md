---
title: 本章小结
---

- 模型问题是$m \times m$网格（@def:itm-discrete-laplacian）上的五点离散拉普拉斯算子。其特征值为$\frac{4}{h^{2}} (\sin^{2} \frac{k\pi h}{2} + \sin^{2} \frac{l\pi h}{2})$，特征向量为正弦向量，并且$\kappa_2 \approx 4/(\pi^{2} h^{2})$（@prop:itm-laplacian-eigen）。
- 分裂 $A = M - N$（@def:itm-splitting）产生迭代 $x_{k + 1} = x_k + M^{-1}(b - A x_k)$，误差为 $e_k = G^{k} e_0$，$G = M^{-1} N$。当且仅当 $\rho(G) < 1$（@thm:itm-splitting-converges）时，对任意初值均收敛。
- 雅可比法（$M = D$，@def:itm-jacobi）对严格对角占优矩阵收敛（@thm:itm-jacobi-dominant）。高斯-赛德尔法（$M = D - L$，@def:itm-gauss-seidel）对对称正定矩阵收敛（@prop:itm-gauss-seidel-spd）。在模型问题上，两者的谱半径分别为$\cos \pi h$和$\cos^{2} \pi h$（@prop:itm-model-rates），因此两者都需要$O(h^{-2})$步。
- SOR（@def:itm-sor）对高斯-赛德尔修正量乘以$\omega$倍。只有当$0 < \omega < 2$（@prop:itm-kahan-bound）时它才可能收敛，而对对称正定矩阵（@thm:itm-ostrowski-reich）确实收敛。对模型问题，$\omega_{\mathrm{opt}} = 2/(1 + \sin \pi h)$给出$\rho \approx 1 - 2\pi h$（@prop:itm-optimal-omega），因此需要$O(h^{-1})$步。
- 对对称正定矩阵$A$，求解$Ax = b$等价于最小化$f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x$，且$f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2}$（@prop:itm-quadratic）。最陡下降法（@def:itm-steepest-descent）每迭代一步，A范数误差就乘以因子$(\kappa - 1)/(\kappa + 1)$（@thm:itm-descent-rate），误差的下降路径呈锯齿状。
- 共轭梯度法使A范数误差在Krylov子空间上最小，因此$\lVert e_k \rVert_A \le \min_{p(0) = 1} \max_i \lvert p(\lambda_i) \rvert \, \lVert e_0 \rVert_A$（@prop:itm-cg-polynomial）。当有$d$个不同特征值时，它在$d$步内结束（@cor:itm-cg-distinct）；切比雪夫界$2((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1))^{k}$（@thm:itm-cg-chebyshev）给出约$\frac{1}{2} \sqrt{\kappa} \ln(2/\varepsilon)$步。
- 预条件子$M$（@def:itm-preconditioner）是一个求逆代价低、并使$M^{-1} A$的特征值聚集的对称正定矩阵。预条件共轭梯度法只需解以$M$为系数的方程组，其界中的条件数取$\kappa(M^{-1} A)$（@prop:itm-pcg）。GMRES（@def:itm-gmres）用于非对称系统，在Krylov子空间上最小化残差。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $h$ | 模型问题的网格宽度 $1/(m + 1)$ | @sec:itm-model |
| $\rho(G)$ | 迭代矩阵的谱半径 | @sec:itm-splitting |
| $\omega$ | SOR 方法的松弛参数 | @sec:itm-sor |
| $\lVert v \rVert_A$ | A-范数 $(v^{\mathsf T} A v)^{1/2}$ | @sec:itm-descent |
| $\mathcal{P}_k$ | 次数不超过 $k$ 的多项式，且 $p(0) = 1$ | @sec:itm-cg |
