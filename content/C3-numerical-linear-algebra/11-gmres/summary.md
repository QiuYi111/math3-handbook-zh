---
title: 本章小结
---

- GMRES 取残差最小的向量 $x_0 + \mathcal{K}_k(A, r_0)$。Arnoldi 关系将其转化为一个 $(k + 1) \times k$ 最小二乘问题，涉及 $\tilde{H}_k$（@eq:gmr-residual）。Givens 旋转逐步求解该问题，并给出 $\lVert r_k \rVert = \beta \lvert s_1 \cdots s_k \rvert$，而无需形成 $x_k$（@prop:gmr-givens-residual）。
- 残差为$p_k(A) r_0$，其中$p_k \in \mathcal{P}_k^0$是最佳的（@eq:gmr-minpoly）。残差不增，并在最小多项式的次数处达到 0（@prop:gmr-finite）。
- 对可对角化的$A$，残差不超过$\kappa(X)$乘以一个关于特征值的多项式问题的最优值（@thm:gmr-diagonalizable）。Elman 界使用值域（@thm:gmr-elman），伪谱界使用围绕$\Lambda_\varepsilon(A)$的围道（@thm:gmr-pseudospectral）。
- 对任意一组非零实特征值，都可能出现任意递减的残差曲线（@thm:gmr-any-curve），所以仅由特征值得出的界不能对所有非正规矩阵成立。
- GMRES($m$) 只存储$m + 1$个向量，但可能停滞，例如对循环移位（@prop:gmr-stagnation）。FOM 是 GMRES 的 Galerkin 对应方法（@eq:gmr-fom）。由 Faber-Manteuffel 定理，短递推的最优方法只对特殊矩阵存在（@thm:gmr-faber-manteuffel）。
- MINRES 是利用 Lanczos 过程和三对角更新实现的对称矩阵 GMRES（@alg:gmr-minres）。在围绕 0 的两个区间上，其收敛速率由$\kappa^2$决定，而非$\kappa$（@prop:gmr-minres-intervals）。
- BiCG、QMR、CGS 和 BiCGSTAB 用第二个 Krylov 空间或多项式乘积来保持短递推。它们牺牲了极小性，可能中断。MGS-GMRES 是向后稳定的（@thm:gmr-mgs-stable）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $r_k$ | 第$k$步的残差$b - A x_k$ | @sec:gmr-algorithm |
| $c_k$ | Givens 旋转的余弦 $G_k$ | @sec:gmr-algorithm |
| $s_k$ | 正弦值为Givens旋转 $G_k$ | @sec:gmr-algorithm |
| $\gamma_k$ | 旋转后的$\beta e_1$的最后一项，带有$\lVert r_k \rVert = \lvert \gamma_{k + 1} \rvert$ | @sec:gmr-algorithm |
| $R_k$ | 旋转后的上三角矩阵 $\tilde{H}_k$ | @sec:gmr-algorithm |
| $\mathcal{P}_k^0$ | 最高次数为 $k$ 的多项式，带有 $p(0) = 1$ | @sec:gmr-polynomial |
| $\kappa(X)$ | 特征向量矩阵的条件数 | @sec:gmr-polynomial |
| $W(A)$ | $A$的值域 | @sec:gmr-polynomial |
| $\Lambda_\varepsilon(A)$ | 兰兰的$\varepsilon$-伪谱为$A$ | @sec:gmr-polynomial |
| $C_l$ | 度为$l$的切比雪夫多项式，记为$T_l$在C1 | @sec:gmr-minres |
| $\tilde{T}_k$ | Lanczos 或正交化过程中的 $(k + 1) \times k$ 三对角矩阵 | @sec:gmr-minres |
| $\tilde{r}_0$ | 第二个Krylov空间的影子残差 | @sec:gmr-bicg |
