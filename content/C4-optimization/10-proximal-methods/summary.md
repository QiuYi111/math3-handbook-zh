---
title: 本章小结
---

- 次梯度法 $x_k = x_{k-1} - \alpha_k g_{k-1}$ 不是下降法。步数 $k$ 预先选定，使用固定步长 $R/(G\sqrt{k})$ 时，最优值与 $f^*$ 之差不超过 $RG/\sqrt{k}$。任何只用次梯度的方法，都无法比这个值的常数倍更好（@def:cvxf-subgradient，@alg:prox-subgradient，@thm:prox-subgradient-rate）。
- 近端算子$\operatorname{prox}_{\lambda f}(v)$是使$f(x) + \lVert x - v \rVert^2/(2\lambda)$达到最小的算子。它的特征由$(v - p)/\lambda \in \partial f(p)$刻画；它的不动点是$f$的最小化点。对指示函数来说，近端算子就是投影；对 1-范数来说，它是软阈值化（@def:prox-operator，@prop:prox-well-defined，@prop:prox-characterization，@prop:prox-fixed-points，@prop:prox-indicator-projection，@def:prox-soft-thresholding，@prop:prox-soft-thresholding，@prop:prox-separable）。
- 近邻算子是紧致非扩张的。莫雷包络$M_{\lambda f}$是$\frac{1}{\lambda}$-光滑的，其梯度为$(v - \operatorname{prox}_{\lambda f}(v))/\lambda$，且具有$f$的最小化点。另外$v = \operatorname{prox}_f(v) + \operatorname{prox}_{f^*}(v)$（@def:prox-firmly-nonexpansive，@thm:prox-firmly-nonexpansive，@def:prox-moreau-envelope，@thm:prox-moreau-smooth，@prop:prox-huber，@prop:prox-moreau-decomposition）。
- 当$F = f + g$，且$f$是 L-光滑时，近端梯度法在$f$上取一个梯度步，在$g$上取一个近端步，收敛速率为$L \lVert x_0 - x^* \rVert^2/(2k)$。对于 Lasso 问题，这就是 ISTA 算法；当且仅当$\lambda \ge \lambda_{\max}$时，解恰好是$0$（@def:prox-gradient-method，@thm:prox-gradient-rate，@def:prox-lasso，@prop:prox-lasso-zero，@alg:prox-ista，@alg:prox-lasso-path）。
- FISTA 融入了 Nesterov 的动量项，具有速率 $2L \lVert x_0 - x^* \rVert^2/(k + 1)^2$，这是最优的阶数（@def:prox-fista、@thm:prox-fista-rate、@alg:prox-fista）。
- ADMM 在满足$Ax + Bz = c$的条件下最小化$f(x) + g(z)$：对$x$和$z$各做一次更新，再更新乘子。当拉格朗日函数有鞍点时，对每个$\rho > 0$都收敛（@def:prox-admm，@prop:prox-scaled-admm，@thm:prox-admm-convergence，@alg:prox-admm）。
- 当列向量是标准正交时，岭回归把最小二乘估计乘以$1/(1 + \lambda)$，而 Lasso 对其应用$S_\lambda$，从而选择变量。

## 符号与记号

| 符号 | 含义 | 所在章节 |
| --- | --- | --- |
| $\alpha_k$ | 第$k$步时次梯度法所用的步长 $\alpha_k$ | @sec:prox-subgradient |
| $\operatorname{prox}_{\lambda f}$ | $\lambda f$ 的近端算子，即使$f(x) + \lVert x - v \rVert^2/(2\lambda)$达到最小的点 | @sec:prox-operator |
| $S_\lambda$ | 阈值为$\lambda$的软阈值化，即$S_\lambda(v) = \operatorname{sign}(v) \max(\lvert v \rvert - \lambda, 0)$ | @sec:prox-operator |
| $H_\lambda$ | 硬阈值化算子$H_\lambda(v)$：当$\lvert v \rvert > \lambda$时等于$v$，否则等于$0$ | @sec:prox-operator |
| $M_{\lambda f}$ | $f$的 Moreau 包络，参数为$\lambda$ | @sec:prox-moreau |
| $G_{1/L}(x)$ | 近端梯度法的梯度映射$L (x - \operatorname{prox}_{g/L}(x - \nabla f(x)/L))$ | @sec:prox-gradient |
| $\lambda_{\max}$ | 解的 Lasso 权重的最小值：当解为$0$时，取$\lVert A^{\mathsf T} b \rVert_\infty$ | @sec:prox-gradient |
| $x^\circ$ | 只有少数非零项的向量$x^\circ$，它生成了 Lasso 的数据$b$ | @sec:prox-gradient |
| $t_k$ | FISTA 的序列$t_k$，其中$t_0 = 1$，且$t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$ | @sec:prox-fista |
| $E_k$ | 第7章 Nesterov 方法中的能量$E_k$ | @sec:prox-fista |
| $\rho$ | ADMM 中增广拉格朗日函数的参数$\rho > 0$ | @sec:prox-admm |
| $\mathcal{L}_\rho$ | ADMM 问题的增广拉格朗日函数$\mathcal{L}_\rho(x, z, y)$，以及它的拉格朗日函数$\mathcal{L}_0$ | @sec:prox-admm |
| $u_k$ | ADMM 的缩放乘子$u_k = y_k/\rho$ | @sec:prox-admm |
| $r_k$ | ADMM 的原始残差$r_k = Ax_k + Bz_k - c$ | @sec:prox-admm |
| $s_k$ | ADMM 的对偶残差$s_k = \rho A^{\mathsf T} B (z_k - z_{k-1})$ | @sec:prox-admm |
| $V_k$ | ADMM 收敛性证明中的能量$V_k$ | @sec:prox-admm |
