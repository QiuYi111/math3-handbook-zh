---
title: 本章小结
---

- 重球法在梯度步中加入动量 $\beta (x_k - x_{k-1})$。在特征值位于 $[\mu, L]$ 的二次函数上，误差成对地满足线性递推，收敛速率是某个 $2n \times 2n$ 矩阵的谱半径。当 $\alpha = 4/(\sqrt{L} + \sqrt{\mu})^2$ 且 $\beta = ((\sqrt{L} - \sqrt{\mu})/(\sqrt{L} + \sqrt{\mu}))^2$ 时，每个特征值的模都是 $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$。在非二次的强凸函数上，相同的参数可能使该方法循环（@def:nest-heavy-ball，@alg:nest-heavy-ball，@thm:nest-heavy-ball-quadratic，@prop:nest-heavy-ball-fails）。
- 一阶方法把 $x_k$ 放在 $x_0$ 加上它所见梯度的张成空间中。在 Nesterov 的三对角最坏函数上，每个梯度揭示一个新坐标，因此 $x_k$ 在坐标 $k$ 之后为零。在凸 $L$-光滑函数上，任何一阶方法都无法超越 $3L \lVert x_0 - x^* \rVert^2 / (32 (k + 1)^2)$，在强凸函数上也无法超越因子 $((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1))^{2k}$（@def:nest-first-order-model，@prop:nest-worst-function，@alg:nest-worst，@prop:nest-krylov-zeros，@thm:nest-lower-convex，@thm:nest-lower-strong）。
- Nesterov 方法在动量到达的点上做梯度步，动量为$(t_k - 1)/t_{k+1}$，$t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$。其速率$2L \lVert x_0 - x^* \rVert^2 / (k + 1)^2$在常数倍意义下与下界相符。证明表明，由恒等式$t_{k+1}^2 - t_{k+1} = t_k^2$，能量不会增加。值$f(x_k)$不一定递减（@def:nest-accelerated、@prop:nest-t-sequence、@alg:nest-agd、@thm:nest-convex-rate、@prop:nest-lyapunov、@prop:nest-not-monotone）。
- 对于一个$\mu$-强凸函数，常数动量$(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$给出速率$(1 - 1/\sqrt{\kappa})^k$，大约需要$\sqrt{\kappa} \log(1/\varepsilon)$步，而不是$\kappa \log(1/\varepsilon)$步。（@alg:nest-agd-strong，@thm:nest-strong-rate）。
- 当$f$上升时重启，可消除该方法产生的轻微振荡。每$K$步重启一次，且$K + 1 \ge \sqrt{8 \kappa}$，则每个周期中间隙减半，因此凸情形的方法变为线性。加速对梯度误差很敏感；当步长趋于零时，该方法遵循$\ddot x + (3/t) \dot x + \nabla f(x) = 0$（@def:nest-restart，@alg:nest-restart，@prop:nest-restart-linear，@prop:nest-ode）。
- 在二次函数上，每个一阶方法都对初始误差作用一个矩阵多项式。缩放的切比雪夫多项式每步给出因子$(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$，切比雪夫迭代是参数变化的重球法，共轭梯度法在不知道$\kappa$的情况下达到这一速率，但仅限二次函数。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\beta$ | 重球法与常数动量 Nesterov 方法中的动量系数 | @sec:nest-heavy-ball |
| $t_k$ | Nesterov 方法的序列，$t_0 = 1$ 和 $t_{k+1} = (1 + \sqrt{1 + 4 t_k^2})/2$ | @sec:nest-method |
