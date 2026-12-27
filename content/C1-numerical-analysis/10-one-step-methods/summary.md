---
title: 本章小结
---

- *问题。* 一个初值问题 $y' = f(t, y)$、$y(t_0) = y_0$ 在 $\mathbb{R}^{n}$ 中具有利普希茨 $f$ 条件，则有唯一解，且误差增长至多像 $e^{L t}$（@eq:osm-growth）。高阶方程可化为一阶系统。
- *一阶方法。* 一阶方法是 $y_{n + 1} = y_n + h \Phi(t_n, y_n; h)$（@def:osm-one-step）。其局部截断误差是某一步从解出发的误差（@def:osm-local-error），若该误差为 $O(h^{p + 1})$（@def:osm-order），则其阶数为 $p$。一致性，$\Phi(t, y; 0) = f(t, y)$，保证阶数至少为 1（@prop:osm-consistent-order-one）。
- 收敛性。根据离散格罗沃尔引理（@lem:osm-discrete-gronwall），一个阶数为$p$且具有利普希茨$\Phi$的数值方法，其全局误差至多为$(C h^{p}/\Lambda)(e^{\Lambda (t_n - t_0)} - 1)$（@thm:osm-convergence）。该上界通常较为悲观。舍入引入了一个大小为$u/h$的项，仅在步长极小或精度较低时才显著。
- *泰勒方法。* 阶数为$p$的泰勒方法使用$f$沿解的导数$f^{[k]}$，并且具有$p$阶（@prop:osm-taylor-order）。自动微分使它切实可行。
- *龙格-库塔方法。* 龙格-库塔方法由其但克表（@def:osm-runge-kutta）给出。当满足 1、2、4 或 8 个多项式条件时，其阶数分别为 1、2、3 或 4（@thm:osm-order-conditions），每个根树对应一个条件。经典方法有 4 阶，包含 4 个阶段（@thm:osm-rk4-order）。显式方法的阶数最多等于其阶段数，阶数为 5 至少需要 6 个阶段（@prop:osm-butcher-barrier）。
- *步长控制。* 嵌入式配对可免费估计其低阶结果的局部误差（@thm:osm-embedded-estimate）。Dormand-Prince 配对 5(4) 使用步长公式 @eq:osm-step-formula追踪 Arenstorf 轨道，其步长变化超过 200 倍。容差限制的是局部误差，而非全局误差。
- *隐式方法。* 隐式欧拉法和梯形法的阶数分别为 1 和 2（@thm:osm-trapezoid-order）。当 $hL < 1$（@prop:osm-implicit-solvable）时，它们的方程可通过不动点迭代求解，而牛顿法则无需此限制。在刚性问题上，它们允许的步长远超显式方法的稳定性限制。
- *长时间运行时*，在振子系统中，欧拉方法的能量呈指数增长，RK4 方法的能量呈线性衰减。梯形法能精确保持能量，而辛欧拉方法保持一个附近的能量，因此其能量误差有界。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $h$ | 一阶方法的步长 | @sec:osm-one-step |
| $\Phi(t, y; h)$ | 一阶方法的增量函数 | @sec:osm-one-step |
| $\tau_{n + 1}$ | 一阶方法在第$n + 1$步的局部截断误差 | @sec:osm-one-step |
