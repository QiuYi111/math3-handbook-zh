---
title: 本章小结
---

- 右端连续并不能保证二阶导数连续。对$u = xy \sqrt{-\log r}$，拉普拉斯是连续的，但$\partial_{12} u$无界（@prop:esc-counterexample）。系数连续也不够（@ex:esc-continuous-coefficient）。
- 空间$C^{m,\gamma}(\bar U)$是完备的，每个有界序列都有子列在较小指数下收敛，且$\nabla u$和$D^2 u$由$[D^2 u]_\gamma$和$\sup |u|$控制（@prop:esc-rules、@prop:esc-compact、@lem:esc-interpolation）。
- 函数以指数$\gamma > 0$赫尔德连续，当且仅当对所有小球都有$J(u, B_r(x)) \le M^2 r^{n + 2\gamma}$（@thm:esc-campanato）。对$\gamma = 0$，函数$\log |x|$是反例。
- 常系数时，$J(\nabla v, B_r)$按$r^{n+2}$衰减（@lem:esc-decay）。大小为$R^b$且满足$b < n + 2$的误差，经尺度迭代变为$r^b$（@lem:esc-iteration）。
- 冻结系数把$(A(x_0) - A) \nabla u$移到右边（@eq:esc-frozen）。对$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$，当$A, F \in C^{0,\gamma}$和$f \in L^\infty$时，这给出$u \in C^{1,\gamma}$（@thm:esc-divergence）。
- 对$B_1$中的$Lu = f$，内部估计为$\lVert u \rVert_{C^{2,\gamma}(\bar B_{1/2})} \le C (\sup |u| + \lVert f \rVert_{C^{0,\gamma}})$（@thm:esc-interior）。反射给出半球中的相同结果，覆盖则给出全局估计（@thm:esc-global）。边界须为类$C^{2,\gamma}$。对$c \ge 0$，项$\sup |u|$可以略去。
- 若对所有从$L_0$到$L_1$的算子都有$\lVert x \rVert \le K \lVert L_t x \rVert$，且$L_0$是满射，则$L_1$是满射（@thm:esc-continuity）。因此，若$c \ge 0$且$\partial U$为类$C^\infty$，则$Lu = f$在$U$中、$u = G$在$\partial U$上在$C^{2,\gamma}(\bar U)$中恰好有一个解（@thm:esc-solvability）。对一般$c$，有二者择一（@cor:esc-fredholm）。
- 具有$k$多阶导数的数据给出具有$k$多阶导数的解（@thm:esc-higher）。对光滑的$f$，$-\Delta u = f(u)$的有界弱解是光滑的（@prop:esc-semilinear）。
- 在两个球上的积分可测出一个指数（@alg:esc-oscillation），连续性方法可在计算机上以与网格无关的步长运行（@alg:esc-continuation）。

## 符号表

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $L$ | 二阶椭圆算子 | @sec:esc-interior |
| $\Lambda$ | 一个算子在霍尔德空间中系数范数的上界 | @sec:esc-interior |
| $C^{m,\gamma}(\bar U)$ | 具有$m$阶导数的函数，其阶为$m$的霍尔德连续函数 | @sec:esc-spaces |
| $[u]_\gamma$ | 兰兰的霍尔德半范数为 $u$，指数为 $\gamma$ | @sec:esc-spaces |
| $J(g, E)$ | $E$上的$g$到其均值的平方距离的积分 | @sec:esc-campanato |
| $J_n(g, E)$ | $E$上$g$到最后一个单位向量的倍数的平方距离的最小整数 | @sec:esc-boundary |
| $L_t$ | 两个算子之间的算子 $(1 - t) L_0 + t L_1$ | @sec:esc-continuity |
