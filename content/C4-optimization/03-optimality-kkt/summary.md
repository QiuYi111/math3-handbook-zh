---
title: 本章小结
---

- 一个问题在由$g_i(x) \le 0$和$h_j(x) = 0$所界定的可行域上最小化目标函数。在紧致可行域上或对于凸目标函数，极小值点存在。在凸规划中，每个局部极小值点都是全局极小值点（@def:kkt-problem，@prop:kkt-existence，@def:kkt-convex-problem，@prop:kkt-local-global）。
- 无约束时，极小值点满足$\nabla f = 0$，且海森矩阵半正定；若满足$\nabla f = 0$且海森矩阵正定，则该点为严格局部极小值点（@prop:kkt-second-order-unconstrained）。
- 在集合的一个局部极小点上，没有切方向是向下坡的。在凸集上，这表示为$-\nabla f(x^*) \in N_C(x^*)$，或$x^* = P_C(x^* - t \nabla f(x^*))$；对于凸$f$，这是充分条件（@def:kkt-tangent-cone、@def:kkt-normal-cone、@prop:kkt-normal-cone-examples、@thm:kkt-variational、@prop:kkt-fixed-point）。
- 在 LICQ 或更一般的 MFCQ 下，局部极小值点是 KKT 点：拉格朗日函数驻点、可行、$\lambda \ge 0$和互补松弛。没有约束规范时，仅 FJ 条件成立；在尖点处可能不存在乘子（@def:kkt-active，@prop:kkt-tangent-linearized，@def:kkt-licq，@def:kkt-mfcq，@thm:kkt-licq，@def:kkt-point，@thm:kkt-fritz-john，@prop:kkt-mfcq）。
- 拉格朗日函数在临界锥上的海森矩阵决定一个KKT点的类型（@def:kkt-critical-cone，@thm:kkt-second-order）。
- 对于凸规划，每个 KKT 点都是极小值点。若 Slater 条件成立，则每个极小值点都是 KKT 点，且同一组乘子适用于所有极小值点（@thm:kkt-sufficient，@def:kkt-slater，@thm:kkt-convex-slater，@prop:kkt-multipliers-independent）。
- 这些条件解出了马克维茨的投资组合问题，并给出水填充结果。小规模的二次规划问题可以通过尝试所有活跃集合来求解（@prop:kkt-markowitz，@prop:kkt-water-filling，@alg:kkt-active-set-qp，@alg:kkt-check，@alg:kkt-water-filling）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p^*$ | 问题的最优值，目标函数在可行集上的下确界 | @sec:kkt-problems |
| $T_C(x)$ | 全集$C$在一点$x$的切锥 | @sec:kkt-convex-set |
| $N_C(x)$ | 凸集 $C$ 在点 $x$ 处的法锥 | @sec:kkt-convex-set |
| $\mathcal{A}(x)$ | 可行点的活跃集 $x$，索引 $i$ 满足 $g_i(x) = 0$ | @sec:kkt-theorem |
| $\mathcal{L}(x, \lambda, \nu)$ | 有约束问题的拉格朗日函数，$\mathcal{L}(x, \lambda, \nu) = f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x)$ | @sec:kkt-theorem |
| $\mathcal{C}(x^*, \lambda^*)$ | 兰兰处的KKT点的临界锥 $x^*$ 与乘子 $\lambda^*$ | @sec:kkt-second-order |
