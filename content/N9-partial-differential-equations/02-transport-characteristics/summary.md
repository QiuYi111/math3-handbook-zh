---
title: 本章小结
---

- 方程$u_t + b \cdot \nabla u = 0$（$b$为常数）表示，方向导数为$0$。满足$u(x, 0) = g(x)$的$C^1$类解只有一个，即$g(x - bt)$（@prop:pfo-constant）。有源项和阻尼时，解是沿路径的积分（@prop:pfo-source）。
- 设场$b$属于$C^1$类，且其流对所有时间都存在。此时解为$u(x, t) = g(\varphi_{-t}(x))$（@thm:pfo-transport）。解沿流的每条路径保持不变。
- 对于$\sum a_i(x, u)u_{x_i} = c(x, u)$，解的图形由特征曲线组成。如果数据表面在某点是非特征的，则在该点附近存在唯一的解（@thm:pfo-local）。
- 方程$u_t + a(u)u_x = 0$以速度$F = a \circ g$传播每个值。$C^1$类解存在到$T = -1/\inf F'$为止；若$F' \ge 0$，则对所有时间存在（@thm:pfo-breaking）。若$g$有界且$0 < T < \infty$，则$u$保持有界，但$u_x$当$t \to T$时无界。对$u_t + uu_x = 0$且$g = \frac{1}{1 + x^2}$的情形，有$T = \frac{8}{3\sqrt3} = 1.5396$。
- 随$b$运动的物质的密度为$\rho_0(\varphi_{-t}(x)) \det D\varphi_{-t}(x)$，运动的物质集合的质量保持不变（@prop:pfo-continuity）。
- 在分年龄的人口模型中，生命线是特征线，出生人数是边界数据。增长率是$\int e^{-ra} \beta(a) S(a) \, da = 1$的唯一实根（@prop:pfo-population）。
- 当$g$局部可积时，$g(x - bt)$是积分方程的唯一的解，除测度为$0$的集合外（@prop:pfo-integrated）。跃变以速度$b$移动，不会被抹平。
- 当柯朗数$\lambda = \frac{b\tau}{h}$不超过$1$时，迎风格式取旧值的平均。此时它满足最大值原理，对满足$|g''| \le M$的数据，其误差至多为$\frac12 (1 - \lambda) btMh$（@thm:pfo-upwind）。中心显式格式对每个$\lambda > 0$都增长（@prop:pfo-centered）。

## 符号说明

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $\varphi_t$ | 场$b$的流。从$\xi$出发的粒子在时刻$t$的位置为$\varphi_t(\xi)$ | @sec:pfo-flow |
| $T$ | 破裂时间，即使$C^1$类解在$0 \le t < T$上存在的最大$T$ | @sec:pfo-breaking |
| $J_t$ | 流的雅可比行列式$\det D \varphi_t$ | @sec:pfo-continuity |
| $S(a)$ | 活到年龄$a$的新生儿所占比例 | @sec:pfo-population |
| $R_0$ | 一个新生儿一生中平均生育的子女数 | @sec:pfo-population |
| $\lambda$ | 柯朗数$b \tau/h$ | @sec:pfo-upwind |
| $U_j^k$ | 格式在$x = jh$和$t = k \tau$处算出的值 | @sec:pfo-upwind |
