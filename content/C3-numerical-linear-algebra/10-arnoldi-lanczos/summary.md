---
title: 本章小结
---

- Arnoldi过程（@alg:arn-arnoldi）构建$\mathcal{K}_k(A, v)$的正交基$V_k$，满足$A V_k = V_{k + 1} \tilde{H}_k$，且$H_k = V_k^{\mathsf T} A V_k$是上Hessenberg矩阵（@thm:arn-arnoldi-relation）。当$\mathcal{K}_k$是不变子空间时过程恰好停止，此时$H_k$的特征值就是$A$的特征值（@prop:arn-breakdown）。
- Rayleigh–Ritz方法（@def:arn-ritz）把$H_k$的特征对作为近似。一个Ritz对的残差为$\lvert h_{k + 1, k} \rvert \lvert e_k^{\mathsf T} s \rvert$，不需要Ritz向量就能知道（@prop:arn-residual）。$H_k$的特征多项式是使它在$v_1$上最小的首一多项式（@thm:arn-minimal）。
- 当$A$对称时，$H_k$是三对角矩阵$T_k$，Lanczos过程（@def:arn-lanczos）的三项递推每步的计算量固定。Lanczos向量是$A$的正交多项式，$T_k$给出谱测度的高斯求积公式（@thm:arn-gauss-quadrature）。Ritz值相互交错（@prop:arn-ritz-interlace）。
- 最大Ritz值的收敛速率由$\gamma = (\lambda_1 - \lambda_2)/(\lambda_2 - \lambda_n)$决定（@thm:arn-kaniel-paige）。当$\gamma$较小时，每步的因子约为$1 - 4 \sqrt{\gamma}$；而对正定的$A$，幂法的因子为$(\lambda_2 / \lambda_1)^{2}$。
- 在浮点运算中，只要一个Ritz对收敛，由Paige关系式@eq:arn-paige（@thm:arn-paige），Lanczos向量就会失去正交性。结果是出现虚影特征值；完全、选择性或部分重新正交化可以消除这些虚影特征值。
- 隐式重启通过移位QR步骤对$H_m$作用以不需要的Ritz值为根的滤波多项式$\psi(A)$，不需要矩阵乘积（@thm:arn-implicit-restart）。位移求逆把$\sigma$附近特征值变成$(A - \sigma I)^{-1}$谱的端点。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{K}_k(A, v)$ | 由$v, A v, \dots, A^{k - 1} v$张成的Krylov子空间 | @sec:arn-arnoldi |
| $V_k$ | 向量$v_1, \dots, v_k$构成的矩阵，各列正交归一 | @sec:arn-arnoldi |
| $\tilde{H}_k$ | @eq:arn-arnoldi中的$(k + 1) \times k$上Hessenberg矩阵 | @sec:arn-arnoldi |
| $H_k$ | $k \times k$上Hessenberg矩阵，等于$V_k^{\mathsf T} A V_k$ | @sec:arn-arnoldi |
| $\theta_i$ | Ritz值，即$H_k$或$T_k$的特征值 | @sec:arn-ritz |
| $T_k$ | Lanczos矩阵，对称三对角，对角元为$\alpha_j$，次对角元为$\beta_j$ | @sec:arn-lanczos |
| $C_k$ | $k$次Chebyshev多项式，在C1中记为$T_k$ | @sec:arn-convergence |
