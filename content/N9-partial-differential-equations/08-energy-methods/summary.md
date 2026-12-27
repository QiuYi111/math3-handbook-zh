---
title: 本章小结
---

- 将方程乘以$u$或乘以$u_t$，分部积分，再判断符号（@def:pne-energy-method）。将这一方法用于两个解之差，就得到唯一性。
- $-\Delta u = f$在$\bar U$上属于$C^2$类的解，在狄利克雷条件和罗宾条件下唯一；在诺伊曼条件下，在每个连通分支上唯一到相差一个常数（@prop:pne-elliptic）。
- 在$\bar U$上属于$C^2$类的调和函数，在所有具有相同边界值的函数中，其狄利克雷积分最小（@thm:pne-dirichlet）。但存在连续的边界值，使得所有这些积分都是无穷大（@prop:pne-hadamard）。
- 在能量空间$V(U)$中，能量$\frac12 D(v) - \int_U f v \, dx$在每个有界开集上，对每个$f \in L^2(U)$恰好有一个最小值。它是$-\Delta u = f$的弱解（@thm:pne-weak）。
- 在有界区域上，具有固定或自由边界的波的能量是恒定的，且解是唯一的（@thm:pne-wave-uniqueness）。
- 在维数每增加一维时，该锥体仍以速度$1$收缩，锥体内的能量不会增加（@thm:pne-cone）。因此，波在所有维数中都有有限的速度。在$\mathbb{R}^3$中，柯西问题是适定的（@cor:pne-wave-r3）。
- 在冷壁情形下，$\lVert u \rVert^2$至少以速率$2\lambda_1$衰减，且$D(u) \le \frac{\lVert g \rVert^2}{2t}$（@prop:pne-heat-decay）。$\lVert u \rVert$的对数是凸函数，因此过去是唯一的（@thm:pne-backward）。
- 阻尼在有界集上产生指数衰减，最佳阻尼是 $2\sqrt{\lambda_1}$（@prop:pne-damped）。在直线上，能量的两部分变得相等（@prop:pne-equipartition）。
- 克兰克-尼科尔森方法在每一步都减小范数（@prop:pne-crank）。蛙跳格式保持一个离散能量，该能量在$\lambda < 1$时为正（@prop:pne-leapfrog）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D(v)$ | $v$的狄利克雷积分 | @sec:pne-laplace |
| $D(u, v)$ | $u$与$v$的梯度之积的积分 | @sec:pne-counterexample |
| $J(v)$ | 含源项$f$的$v$的能量 | @sec:pne-counterexample |
| $E(t)$ | 波在时间$t$时的能量 | @sec:pne-waves |
| $e(t)$ | 锥体在时刻$t$的切片中的能量 | @sec:pne-cone |
| $\langle V, W \rangle$ | 两行的离散内积 | @sec:pne-schemes |
| $E^{k+1/2}$ | 蛙跳格式第$k$行和第$k + 1$行的离散能量 | @sec:pne-schemes |
