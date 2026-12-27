---
title: 本章小结
---

- 属于$C^2$类的函数是调和的，当且仅当它在每一点的值等于它在该点周围每个球面上的平均值，其中该球的闭球包含在集合内（@thm:plp-mean-value）。具有这一性质的连续函数是调和的，并且有任意阶的导数（@thm:plp-converse）。
- 径向调和函数在$n = 2$时为$A \log r + B$，在$n \ge 3$时为$A r^{2-n} + B$（@prop:plp-radial）。刚体运动与伸缩保持调和函数的调和性（@prop:plp-rotation）。
- 在连通的开集上，若调和函数在其内部有最大值，则该函数为常数。在每个有界开集上，其闭包上的最大值必在边界上（@thm:plp-strong-maximum）。
- 在有界区域上，狄利克雷问题至多有一个解，并且边界值的误差不会增长（@cor:plp-uniqueness）。二次函数给出了$-\Delta u = f$的解的界（@prop:plp-bound）。
- 设$u$是调和函数。若边界点处存在一个内含球，使$u$在该球内小于在边界点处的值，则该点处的外向导数为正（如果存在，见@thm:plp-hopf）。因此，在连通区域上，诺伊曼问题的解在相差一个常数意义下是唯一的（见@cor:plp-neumann）。
- 调和函数$u$在$x$处的$k$阶导数至多为$(nk/r)^k \max |u|$（@prop:plp-gradient）。因此调和函数是解析的（@prop:plp-analytic），在$\mathbb{R}^n$上有界的调和函数是常数（@cor:plp-liouville），一致收敛的极限也是调和的（@prop:plp-limits）。
- 对于满足$u \ge 0$的调和函数，它在连通集的任一紧子集上的最大值至多是其最小值的常数倍（@thm:plp-harnack）。一个递增序列要么处处收敛，要么处处不收敛（@cor:plp-harnack-principle）。
- 若一个局部可积函数对所有测试函数都满足$\int u \, \Delta\varphi \, dx = 0$，那么把它在一个零测集上改变之后，它就是调和的（@thm:plp-weyl）。
- 亚调和函数位于其平均值之下（@def:plp-subharmonic）。两个亚调和函数的最大值，以及一个亚调和函数的调和提升，仍是亚调和函数（@prop:plp-subharmonic-rules，@prop:plp-lift）。
- 五点格式方程有离散最大值原理；若$|u_{xxxx}| \le M$且$|u_{yyyy}| \le M$，其误差至多为$M h^2/48$（@prop:plp-five-point）。当$0 < \omega < 2$时，松弛法收敛（@prop:plp-relax）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M_u(x, r)$ | $u$在以$r$为半径、以$x$为中心的球面上的平均值 | @sec:plp-mean-values |
| $\omega_n$ | 单位球的体积；单位球面的面积是这个数值的 $n$ 倍 | @sec:plp-mean-values |
| $dS$ | 边界上的面积测度 | @sec:plp-mean-values |
| $\partial_\nu u$ | 沿外单位法向量的方向导数 | @sec:plp-hopf |
| $C_c^\infty(U)$ | 在$U$的紧子集外为零的光滑函数 | @sec:plp-weyl |
| $r_x$ | 使$v(x)$不超过$v$的平均值的一个半径 | @sec:plp-subharmonic |
| $V$ | $v$在球上的调和提升 | @sec:plp-subharmonic |
| $\Delta_h$ | 步长为$h$的网格上的五点拉普拉斯算子 | @sec:plp-discrete |
| $\omega$ | 松弛因子 | @sec:plp-discrete |
