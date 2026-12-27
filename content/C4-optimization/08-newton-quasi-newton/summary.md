---
title: 本章小结
---

- 牛顿步最小化二次模型 $f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} \nabla^2 f(x_k) p$。牛顿法在变量的仿射变换下保持不变，因此减慢梯度下降的缩放不会影响它。在极小值点附近，若海森矩阵正定且利普希茨连续，每一步的误差都会平方（@def:qnwt-newton-step，@prop:qnwt-affine-invariance，@thm:qnwt-local-quadratic）。
- 远离极小值点时，纯牛顿法可能使函数值上升，趋向极大值点或鞍点，甚至发散。当海森矩阵正定时，牛顿步是下降方向，回退可使该方法收敛。牛顿减量$\lambda(x)$用海森矩阵度量极小值点到当前点的距离，$\lambda(x)^2/2$是模型预测的下降量。对于海森矩阵利普希茨连续的强凸函数，阻尼牛顿法分为两个阶段：阻尼阶段每步有固定的下降量，纯阶段二次收敛。总步数约为一个常数加上$\log_2 \log_2 (1/\varepsilon)$（@prop:qnwt-descent、@def:qnwt-decrement、@alg:qnwt-damped-newton、@thm:qnwt-damped）。
- 不定海森矩阵可以加上单位矩阵的倍数来平移，也可以修改其特征值。信赖域方法在一个球内最小化模型，并根据实际下降量与预测下降量之比调整半径。柯西点保证模型下降，而狗腿法比它更进一步（@def:qnwt-trust-region，@prop:qnwt-cauchy-point，@alg:qnwt-trust-region）。
- 拟牛顿法用一个满足割线方程$B_{k+1} s_k = y_k$的矩阵$B_k$替代海森矩阵。BFGS更新通过一个秩为二的矩阵修改$B_k$。它的逆形式每步代价为$O(n^2)$，并在$s_k^{\mathsf T} y_k > 0$时保持正定。Wolfe条件保证这一点，且满足这些条件的步存在。海森矩阵正定且利普希茨连续时，BFGS在极小值点附近超线性收敛；证明检验了Dennis和Moré的条件（@def:qnwt-secant-equation，@def:qnwt-bfgs，@prop:qnwt-bfgs-inverse，@prop:qnwt-bfgs-positive，@def:qnwt-wolfe，@thm:qnwt-wolfe-exists，@prop:qnwt-dennis-more，@thm:qnwt-bfgs-superlinear）。
- L-BFGS保存最近的$m$对$(s_i, y_i)$，并用双循环递推在$O(mn)$次运算内把逆矩阵作用于向量。它只需要函数值和梯度的值，是中等和较大规模光滑问题的常用方法（@def:qnwt-lbfgs，@prop:qnwt-two-loop，@alg:qnwt-lbfgs）。
- 对于$f = \frac12 \lVert r(x) \rVert^2$，高斯-牛顿法忽略$r$的二阶导数，每一步求解一个系数矩阵为雅可比矩阵$J(x)$的线性最小二乘问题。解处残差小时收敛快，残差为零时二次收敛。莱文伯格-马夸特法在$J^{\mathsf T} J$中加上$\lambda I$，相当于带信赖域的高斯-牛顿法（@def:qnwt-gauss-newton，@thm:qnwt-gauss-newton，@prop:qnwt-levenberg-marquardt，@alg:qnwt-gauss-newton）。
- 求极小值的牛顿法是求解方程组$\nabla f = 0$的牛顿法，拟牛顿法则是割线法的延续。用Cholesky分解计算一次牛顿步约需$n^3/3$次运算，一次BFGS步约需$O(n^2)$次，一次L-BFGS步约需$O(mn)$次。不精确牛顿法用共轭梯度法近似求解牛顿方程组。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $m_k$ | $f$在点$x_k$附近的二次模型$m_k(p)$ | @sec:qnwt-newton |
| $\lambda(x)$ | $f$在$x$处的牛顿减量，即$\nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x)$的平方根 | @sec:qnwt-damped |
| $\Delta_k$ | 第$k$步的信赖域半径 | @sec:qnwt-modified |
| $\rho_k$ | 第$k$步时$f$的实际下降量与模型预测下降量之比 | @sec:qnwt-modified |
| $B_k$ | 在第$k$步对海森矩阵的准牛顿近似 | @sec:qnwt-bfgs |
| $H_k$ | 第$k$步海森矩阵逆的拟牛顿近似 | @sec:qnwt-bfgs |
| $s_k$ | 拟牛顿法的一步$s_k = x_{k+1} - x_k$ | @sec:qnwt-bfgs |
| $y_k$ | 梯度沿步$s_k$的变化$y_k = \nabla f(x_{k+1}) - \nabla f(x_k)$ | @sec:qnwt-bfgs |
| $J(x)$ | 最小二乘问题中残差映射$r$在$x$处的雅可比矩阵 | @sec:qnwt-gauss-newton |
