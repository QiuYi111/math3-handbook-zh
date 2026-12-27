---
title: 本章小结
---

- 线性系统的系数为$A_{ij}^{\alpha\beta}$，每对分量对应一个矩阵。如果对所有矩阵都有$A\xi : \xi \ge a_0 |\xi|^2$，称系统为强椭圆；如果只对矩阵$p \otimes q$成立（@def:esy-legendre），则称为弱椭圆。形式$|\xi|^2 + t \det \xi$把两者区分开（@prop:esy-separate）。
- 在Legendre-Hadamard条件及连续系数下，能量强制，至多相差$\int |u|^2$的倍数（@thm:esy-garding）。
- 弹性能量只看到应变$e(u)$。边界值为零时$\int |\nabla u|^2 \le 2 \int |e(u)|^2$（@thm:esy-korn），因此夹紧的弹性体只有唯一的位移，即使$\lambda$和$\mu$发生跳跃（@cor:esy-elasticity）。
- 以能量和常数系数为基础的结论对系统也成立：Caccioppoli不等式；对Lipschitz连续系数有$H^2$；对Hölder连续系数有$C^{1,\gamma}$（@thm:esy-linear）。
- 以最大值原理或水平集为基础的结论失效。当$n = N \ge 3$时，有界系数的线性系统有解$x \, |x|^{-\gamma}$，其中$\gamma > 1$，且该解无界（@thm:esy-de-giorgi）。
- 如果光滑系数依赖于$u$，它们也无济于事。向量场$\frac{x}{|x|}$解一个系数光滑的系统$A(u)$（@prop:esy-giusti-miranda）。
- 如果缩放能量$E(x, r)$在某一个小半径处很小，那么它像$r$的幂一样趋于$0$（@lem:esy-small-energy）。因此，$\operatorname{div}(A(x, u) \nabla u) = 0$的解在闭集$S$外是Hölder连续的，且$\mathcal{H}^{n-2}(S) = 0$（@thm:esy-partial）。
- 在平面中，$S$为空（@cor:esy-plane）。对能量最小的球面值映射，集合$S$的维数至多为$n - 3$；而$\frac{x}{|x|}$在$\mathbb{R}^3$的球上表明这是最优估计（@rem:esy-schoen-uhlenbeck）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e(u)$ | 应变，位移$u$的梯度的对称部分 | @eq:esy-strain |
| $\sigma(u)$ | 位移为$u$的弹性体的应力 | @eq:esy-stress |
| $\lambda$ | 第一拉梅常数，应力中散度项的系数 | @eq:esy-stress |
| $\mu$ | 第二拉梅常数，应力中应变项系数的一半 | @eq:esy-stress |
| $A_{ij}^{\alpha\beta}$ | 椭圆系统的系数 | @eq:esy-coefficients |
| $\xi : \eta$ | 两个相同尺寸矩阵对应元素乘积的和 | @sec:esy-opening |
| $\operatorname{sym} \xi$ | 方阵的对称部分 | @sec:esy-opening |
| $p \otimes q$ | 元素为$p^\alpha q_i$的矩阵，对应向量$p \in \mathbb{R}^N$和向量$q \in \mathbb{R}^n$ | @sec:esy-ellipticity |
| $\omega$ | 点 $x$ 的方向 $x/\lvert x \rvert$ | @sec:esy-counterexample |
| $E(x, r)$ | 缩放后的能量 $r^{2-n}$ 乘以球域 $B_r(x)$ 上 $\lvert \nabla u \rvert^2$ 的积分 | @eq:esy-scaled-energy |
| $\chi$ | 系数的连续模，是距离平方的凹函数 | @eq:esy-modulus |
| $S$ | 弱解的奇点集，即尺度化能量不趋于0的点 | @eq:esy-singular-set |
