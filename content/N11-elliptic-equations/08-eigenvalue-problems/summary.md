---
title: 本章小结
---

- 对称算子$-\operatorname{div}(A \nabla u) + cu = \lambda \rho u$具有有界可测系数，其特征函数构成完备系，且$\lambda_k \to \infty$（@thm:eei-spectrum）。极小-极大公式比较两个问题：刚度越大或域越小，音调越高；质量越大，音调越低（@cor:eei-monotone）。
- 在数据光滑且边界光滑的情况下，特征函数在$\bar U$（@prop:eei-regularity）上是光滑的。
- Neumann 特征值从 $\mu_1 = 0$开始，$\mu_2^{-1/2}$是泊松-维廷格不等式中的最佳常数（@prop:eei-neumann）。它们在域中不单调（@ex:eei-rectangles）。
- 具有漂移的算子有一个实特征值$\lambda_1$，其对应的特征函数为正。该特征值是单重的，其余所有特征值的实部均更大（@thm:eei-principal）。最大原理成立当且仅当$\lambda_1 > 0$（@thm:eei-maximum）。每一个正函数$w$都给出下界$\inf \frac{Lw}{w} \le \lambda_1$（@cor:eei-min-max）。
- $-\Delta$的特征函数对于$\lambda_k$最多有$k$个节点域（@thm:eei-courant）。
- 当边界以速度$V$移动时，一个简单特征值的变化率为$-\int_{\partial U} (\partial_\nu \varphi)^2 \, V \cdot \nu \, dS$（@prop:eei-hadamard）。在面积固定的各个域中，圆具有最小的$\lambda_1$（见@eq:eei-faber-krahn）。
- 对于$2 < p < 2^*$，方程$-\Delta u = |u|^{p-2} u$存在能量最小的正解（@thm:eei-ground-state）。对于$p \ge 2^*$，星形域不存在正解（@thm:eei-pohozaev）。
- $-\Delta u = f(u)$的一个解若在每个方向上能量具有二阶导数$\ge 0$，则该解是稳定的（@def:eei-stable）。$v$的正解$-\Delta v \ge f'(u) v$证明了这一点（@prop:eei-positive-stable）。
- 在平面内，方程$-\Delta u = u - u^3$与$\partial_y u > 0$的每一个有界解，都是沿一个方向的轮廓$\tanh \frac{s}{\sqrt2}$（@thm:eei-de-giorgi-plane）。
- 反迭代在每一步都给出矩阵$\lambda_1$的上界和下界，无需对称性（@alg:eei-principal）。遍历网格可统计节点域的数量（@alg:eei-nodal）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\rho$ | 膜的密度，一个介于两个正数之间的函数 | @sec:eei-opening |
| $a(u, v)$ | 椭圆算子的双线性型 | @sec:eei-symmetric |
| $\langle u, v \rangle_\rho$ | 两个函数的乘积与密度 $\rho$ 的积分 | @sec:eei-symmetric |
| $\lambda_k$ | 对称椭圆算子的第$k$个特征值，按递增顺序排列，重复的特征值重复计数 | @sec:eei-symmetric |
| $\varphi_k$ | 第$k$个特征值对应的特征函数 | @sec:eei-symmetric |
| $\mu_k$ | 诺伊曼特征值的第$k$个，按递增顺序排列，重复的特征值重复计数 | @sec:eei-neumann |
| $\psi_k$ | 诺伊曼特征值第$k$个对应的特征函数 | @sec:eei-neumann |
| $\lambda_1(L)$ | 椭圆算子的主特征值 $L$ | @sec:eei-principal |
| $\Phi_t$ | 将每个点 $x$ 映射到 $x + t V(x)$ | @sec:eei-shape |
| $U_t$ | 区域 $U$ 在将每个点 $x$ 映射到 $x + t V(x)$ 的变换下的像 | @sec:eei-shape |
| $2^*$ | 指数为2的索伯列夫指数$2n/(n - 2)$，当$n$不超过2时，该指数为无穷大 | @sec:eei-ground-state |
| $J(w)$ | 其临界点是方程$p - 1$的解的能量 | @sec:eei-ground-state |
| $E(u)$ | 阿伦-坎方程的能量 | @sec:eei-stable |
