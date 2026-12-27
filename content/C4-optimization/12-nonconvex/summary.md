---
title: 本章小结
---

- 没有凸性时，临界点不必是极小值点。对下有界且 L-光滑的函数，取步长 $1/L$ 的梯度下降法在 $2L(f(x_0) - f_{\inf})/\varepsilon^2$ 步内可到达 ε-驻点，且任何一阶方法都无法改进界 $1/\varepsilon^2$。迭代序列的极限点都是临界点（@def:ncvx-eps-stationary，@thm:ncvx-gd-stationary，@alg:ncvx-gd-stationary，@prop:ncvx-limit-points）。
- PL 不等式 $\frac12 \lVert \nabla f(x) \rVert^2 \ge \mu (f(x) - f_{\inf})$ 对强凸函数成立，对某些非凸函数（如 $x^2 + 3\sin^2 x$）也成立，对任意秩的最小二乘问题也成立（取 $\mu = \sigma_r^2$）。在它成立时，梯度下降法线性收敛到全局极小值点。Łojasiewicz 不等式是它在解析函数情形下的局部形式（@def:ncvx-pl，@prop:ncvx-strongly-convex-pl，@prop:ncvx-pl-example，@thm:ncvx-pl-linear，@prop:ncvx-least-squares-pl）。
- 二阶驻点的梯度为零，Hessian 矩阵半正定。在严格鞍点处，Hessian 矩阵有一个负特征值。在 $\frac12 x^2 - \frac12 y^2 + \frac14 y^4$ 处，鞍点的稳定流形是直线 $y = 0$，在鞍点附近停留的时间按 $\log(1/\delta)$ 增长（@def:ncvx-second-order-stationary，@def:ncvx-strict-saddle，@prop:ncvx-saddle-example）。
- 步长小于 $1/L$ 的梯度下降法只会从测度为零的初始点集合收敛到严格鞍点。扰动梯度下降法在忽略对数因子后，用 $O(L(f(x_0) - f_{\inf})/\varepsilon^2)$ 步即可找到 ε-二阶驻点。牛顿法会被鞍点吸引（@thm:ncvx-saddle-measure-zero，@alg:ncvx-perturbed，@thm:ncvx-perturbed，@prop:ncvx-newton-saddle）。
- 判定一个点是否为局部极小值是 NP 难问题。对 L-利普希茨函数，要在一维中把全局最小值求到误差不超过 $\varepsilon$，至少需要 $L(b - a)/(2\varepsilon)$ 次函数求值，而 Piyavskii 算法最多需要 $L(b - a)/\varepsilon + 1$ 次。在 $n$ 个变量时，大约需要 $(L/(2\varepsilon))^n$ 次。分支定界法用松弛给出界（@thm:ncvx-local-min-hard，@def:ncvx-piyavskii，@alg:ncvx-piyavskii，@prop:ncvx-piyavskii-count，@prop:ncvx-lower-bound-dimension，@alg:ncvx-branch-bound）。
- 在良性函数上，每个局部极小值都是全局极小值，其他临界点都是严格鞍点。球面上的瑞利商函数是良性的，幂法是它的梯度上升法，并且主成分和因子分解 $UV^{\mathsf T}$ 没有坏的局部极小值（@def:ncvx-benign，@thm:ncvx-rayleigh-landscape，@alg:ncvx-power，@prop:ncvx-baldi-hornik）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varepsilon$ | 容差 $\varepsilon > 0$，用于梯度范数或 $f$ 的值 | @sec:ncvx-stationary |
| $L$ | 利普希茨常数，用于 $f$ 的梯度；在全局方法中，用于 $f$ 本身 | @sec:ncvx-stationary |
| $\mu$ | Polyak-Lojasiewicz 不等式中的常数 $\mu > 0$ | @sec:ncvx-pl |
| $\theta$ | Lojasiewicz 不等式 $[1/2, 1)$ 中的指数 $\theta$ | @sec:ncvx-pl |
| $\lambda_{\min}(\cdot)$ | 对称矩阵的最小特征值 | @sec:ncvx-saddles |
| $\rho$ | $f$ 的 Hessian 矩阵的利普希茨常数 $\rho$ | @sec:ncvx-escape |
| $\ell_k$ | Piyavskii 算法在 $k$ 次函数求值后的锯齿状下界 $\ell_k$ | @sec:ncvx-hard |
| $\lambda_i$ | 对称矩阵的第 $i$ 大特征值 | @sec:ncvx-benign |
