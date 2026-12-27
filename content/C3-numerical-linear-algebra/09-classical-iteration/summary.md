---
title: 本章小结
---

- Z矩阵是M矩阵（@def:cit-m-matrix），当且仅当$A^{-1} \ge 0$，并且当且仅当对某个$x > 0$有$Ax > 0$（@thm:cit-m-matrix）。五点矩阵就是这样的矩阵，其逆为正（@prop:cit-five-point-m）。
- 正则分裂（@def:cit-regular-splitting）收敛，当且仅当$A^{-1} \ge 0$，且$\rho(G) = \tau/(1 + \tau)$（@thm:cit-regular-splitting）。$N$越小，半径越小（@prop:cit-comparison）。
- 对于对角线为正的Z矩阵，雅可比法收敛当且仅当高斯-赛德尔法收敛，且高斯-赛德尔法至少同样快（@thm:cit-stein-rosenberg）。
- 对于一致有序矩阵（@def:cit-consistently-ordered），SOR和雅可比法的特征值满足$(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$（@thm:cit-young）。所以$\rho(G_{GS}) = \rho_J^{2}$，而由$\omega_{\mathrm{opt}} = 2/(1 + \sqrt{1 - \rho_J^{2}})$得$\rho = \omega_{\mathrm{opt}} - 1$（@thm:cit-best-omega）。红黑排序对每个具有性质A且主对角线非零的矩阵都是一致有序的（@prop:cit-red-black）。
- 采用最佳步长的Richardson迭代速率为$(\kappa - 1)/(\kappa + 1)$（@prop:cit-richardson-optimal）。切比雪夫迭代（@def:cit-chebyshev-iteration）使用移位的切比雪夫多项式，其速率为$(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$（@thm:cit-chebyshev-semi）。
- SSOR是一种对称分裂，$M^{-1} A$的特征值位于$(0, 1]$（@prop:cit-ssor-split）内，因此可应用切比雪夫加速。线方法的间隙是点方法的两倍。经典方法会留下光滑的误差，多重网格法则可以消除它。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G_J$ | 当$A = D - L - U$时，Jacob 迭代矩阵$D^{-1}(L + U)$ | @sec:cit-opening |
| $G_{GS}$ | 高斯-赛德尔迭代矩阵 $(D - L)^{-1} U$ | @sec:cit-opening |
| $G_\omega$ | 参数$\omega$的超松弛迭代矩阵 | @sec:cit-opening |
| $\rho_J$ | $G_J$的谱半径 | @sec:cit-opening |
| $B \ge C$, $x > 0$ | 矩阵和向量的逐元素顺序 | @sec:cit-m-matrices |
| $J(\alpha)$ | 矩阵 $\alpha D^{-1} L + \alpha^{-1} D^{-1} U$ | @sec:cit-young |
| $\omega_{\mathrm{opt}}$ | 最佳SOR参数 | @sec:cit-young |
