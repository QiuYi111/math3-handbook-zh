---
title: 本章小结
---

- 在可导函数的内部局部极值点处，梯度为零（@thm:fermat-rn）。具有$\nabla f(\mathbf{a}) = \mathbf{0}$的点称为临界点（@def:critical-point）。并非每一个临界点都是极值点，边界上的极值点或无导数的点也不一定是临界点。
- 对称矩阵根据其特征值的符号，分为正定、负定、不定或半正定（半负定）。正定型满足$\mathbf{h}^{\mathsf T} A \mathbf{h} \ge \lambda_{\min} \lVert \mathbf{h} \rVert^2$（@lem:ext-definite-bound）。对于$2 \times 2$矩阵，由行列式和一个对角元素即可判定（@prop:ext-two-by-two-forms）。
- 在$C^2$函数的临界点处，黑塞矩阵正定则为严格局部极小值，负定则为严格局部极大值，不定则无极值（@thm:second-derivative-test-rn）。对于二元函数，$D = f_{xx} f_{yy} - f_{xy}^2 > 0$给出极值，其符号与$f_{xx}$相同；$D < 0$则给出鞍点（@prop:two-by-two-test）。
- 无极值的临界点称为鞍点（@def:saddle-point）。当黑塞矩阵奇异时，该判别法不再适用，由高阶项决定，例如$x^2 \pm y^4$和猴鞍。沿过某点的每条直线都有极小值，并不能保证该点是极小值点（@ex:ext-peano）。
- 紧集上的连续函数，其极值在内部临界点或边界上取得（@prop:ext-candidates）：比较这些点的函数值即可。在$\mathbb{R}^n$上连续的强制函数有全局最小值（@prop:ext-coercive-min）。
- 平方误差$\lVert A\mathbf{x} - \mathbf{b} \rVert^2$的梯度为$2A^{\mathsf T}(A\mathbf{x} - \mathbf{b})$，其极小点就是正规方程的解（@prop:least-squares-minimum）。
- 开凸集上的$C^2$函数是凸函数，当且仅当其黑塞矩阵处处半正定（@prop:ext-convex-hessian）；凸函数的每个临界点都是全局最小值（@thm:convex-critical-global）。
- 梯度下降沿$-\nabla f$（@alg:gradient-descent）进行。对于二次函数，若步长固定，则在$0 < t < 2/\lambda_{\max}$处收敛，最佳情况下每步收敛因子为$(\kappa - 1)/(\kappa + 1)$，当$\kappa = \lambda_{\max}/\lambda_{\min}$较大时收敛速度较慢。
