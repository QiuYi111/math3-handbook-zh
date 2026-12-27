---
title: 本章小结
---

- 分离变量法先求乘积形式的解，再把它们相加（@def:psv-separation）。对杆，只要数据连续且在两端为零，这个和就是解（@thm:psv-rod）。对弦，只要数据光滑且满足角点条件，这个和就是$C^2$类函数（@prop:psv-string）。
- 在长方体上，正弦与余弦的乘积构成完备系（@prop:psv-rectangle）。在圆盘上，$J_m(j_{m,k} r)$与$\cos m\theta$和$\sin m\theta$的乘积构成完备系，特征值为$j_{m,k}^2$（@thm:psv-disc）。
- 球面上次数为$l$的调和多项式维数为$2l + 1$，特征值为$l(l+1)$（@prop:psv-dimension），且构成完备系（@thm:psv-spherical-harmonics）。球上的泊松积分是$\sum r^l Y_l$（@prop:psv-laplace-series）。
- 在每个有界开集上，能量空间中都有一组完备的正交归一特征函数。它们在内部光滑，且$\lambda_k \to \infty$（@thm:psv-eigenfunctions）。在连通集上，$\lambda_1$是单的，且$\varphi_1$没有零点（@prop:psv-first）。
- 级数$\sum c_k e^{-\lambda_k t} \varphi_k$对所有数据（属于$L^2(U)$）解热方程，在$t > 0$时光滑，并按$e^{-\lambda_1 t}$衰减（@prop:psv-heat-general）。
- $\lambda_k$是瑞利商的最小-最大值（@thm:psv-minmax）。所以集合越大，特征值越小（@cor:psv-monotone），每个试探函数都从上方给出$\lambda_1$的上界。
- 如果边界是零测集，则 $N(\lambda) \lambda^{-n/2} \to \frac{\omega_n |U|}{(2\pi)^n}$（@thm:psv-weyl）。
- 带逆迭代的五点矩阵计算$\lambda_1$（@alg:psv-inverse-iteration）。向内凸出的角或弯曲的边界会使误差增大。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J_m$ | 整数阶贝塞尔函数 $m$ | @sec:psv-disc |
| $j_{m,k}$ | 贝塞尔函数$J_m$的第$k$个正零点 | @sec:psv-disc |
| $\mathcal{H}_l$ | 度为$l$的调和齐次多项式在$\mathbb{R}^3$上 | @sec:psv-sphere |
| $P_l$ | 度为$l$的勒让德多项式 | @sec:psv-sphere |
| $Y_l$ | 球面上函数的$l$次部分 | @sec:psv-sphere |
| $V(U)$ | 开集 $U$ 的能量空间 | @sec:psv-general |
| $D(u, v)$ | $u$与$v$梯度乘积的积分 | @sec:psv-general |
| $\lambda_k$ | 盖尔特征值序号 $k$，依递增顺序并重复排列 | @sec:psv-general |
| $\varphi_k$ | 相应于狄利克雷特征值编号$k$的特征函数，其范数为1 | @sec:psv-general |
| $e^{t\Delta}$ | 从初始状态到时间$t$时热方程解的映射 | @sec:psv-evolution |
| $N(\lambda)$ | 夹布里厄特征值中不超过 $\lambda$ 的个数 | @sec:psv-minmax |
| $\lambda_1^h$ | 五点差分矩阵的最小特征值，步长为 $h$ | @sec:psv-computing |
