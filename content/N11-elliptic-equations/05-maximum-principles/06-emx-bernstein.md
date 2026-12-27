---
title: 伯恩斯坦法
---

## 梯度平方的方程

最大原理限制了$u$。它能否也限制$\nabla u$？伯恩斯坦为$|\nabla u|^2$本身找到了一个不等式。对于$u$属于类$C^3$的情况
$$ \Delta |\nabla u|^2 = 2 |D^2 u|^2 + 2 \nabla u \cdot \nabla (\Delta u) , \qquad |D^2 u|^2 = \sum_{i,j} (\partial_{ij} u)^2 . $$ {#eq:emx-bochner}
这是乘积法则：$\partial_{ii} (\partial_j u)^2 = 2 (\partial_{ij} u)^2 + 2 \, \partial_j u \, \partial_{iij} u$。若 $u$ 是调和的，则取 $P = |\nabla u|^2$ 可得 $\Delta P \ge 0$。因此 $|\nabla u|$ 在边界上取得最大值。好项 $2 |D^2 u|^2$ 还没用到。它用来支付一个截断函数的代价，之后就不需要边界上的信息了。

::: proposition prop:emx-bernstein (内部梯度界)
设$f$在$\mathbb{R}$上属于$C^1$类，且$u$在球$B = B_R(y)$内属于$C^3$类，并在其中满足$-\Delta u = f(u)$和$|u| \le M$。设$F$是$|f|$的最大值，$G$是$f'_+$在$[-M, M]$上的最大值。则
$$ |\nabla u(y)|^2 \le \Big( G + \frac{2n + 16}{R^2} \Big) \Big( M^2 + \frac{R^2}{n} \, M F \Big) . $$ {#eq:emx-bernstein}
:::

::: proof
取$y = 0$。只需对每个更小的半径证明这个界，再让半径趋于$R$。因此设$u$在$\bar B$上属于$C^3$类。设$\zeta = 1 - |x|^2 / R^2$，$P = |\nabla u|^2$，$z = \zeta^2 P + \lambda u^2$，且$\lambda = G + \frac{2n + 16}{R^2}$。

*第一部分。* 由@eq:emx-bochner和$\nabla (\Delta u) = -f'(u) \nabla u$得$\Delta P \ge 2 |D^2 u|^2 - 2 G P$。又因为$\nabla P = 2 D^2 u \, \nabla u$，所以
$$ 2 \nabla (\zeta^2) \cdot \nabla P \ge -8 \zeta \, |\nabla \zeta| \, |D^2 u| \, |\nabla u| \ge -2 \zeta^2 |D^2 u|^2 - 8 |\nabla \zeta|^2 P . $$
有$|\nabla \zeta|^2 = 4 |x|^2 / R^4 \le 4 / R^2$和$\Delta (\zeta^2) = 2 \zeta \Delta \zeta + 2 |\nabla \zeta|^2 \ge -4n / R^2$。合起来
$$ \Delta (\zeta^2 P) = \zeta^2 \Delta P + 2 \nabla (\zeta^2) \cdot \nabla P + P \, \Delta (\zeta^2) \ge -\Big( 2G + \frac{4n + 32}{R^2} \Big) P = -2 \lambda P . $$

第二部分。$\Delta (u^2) = 2 |\nabla u|^2 + 2 u \Delta u = 2P - 2 u f(u) \ge 2P - 2MF$。所以$\Delta z \ge -2 \lambda M F$，未知数$P$已消去。

*比较。* 函数$z + \frac{\lambda M F}{n} |x|^2$的拉普拉斯算子不为负。由@thm:emx-weak可知，它在$0$处的值至多等于其在$\partial B$上的最大值，其中$\zeta = 0$。因此$|\nabla u(0)|^2 \le z(0) \le \lambda M^2 + \frac{\lambda M F}{n} R^2$。
:::

当 $f = 0$ 时，这个界是 $|\nabla u(y)| \le \sqrt{2n + 16} \, \frac MR$。@prop:plp-gradient 中的常数更小，但证明用了平均值性质。新证明不用平均值性质，还允许 $f \ne 0$。

这是**伯恩斯坦梯度法**。证明需要$u$有三阶导数，但界中并不出现这些导数。

::: example ex:emx-front (整个空间上的估计)
设$u$是$-\Delta u = u - u^3$在$\mathbb{R}^2$上属于$C^3$类且满足$|u| \le 1$的解。我们取$M = 1$应用该命题。$|s - s^3|$在$[-1, 1]$上的最大值是$F = \frac{2}{3 \sqrt 3} = 0.3849$，且$G = 1$。在每个球内
$$ |\nabla u(y)|^2 \le \Big( 1 + \frac{20}{R^2} \Big) \Big( 1 + \frac{F}{2} R^2 \Big) . $$
当 $R^2 = \sqrt{40 / F} = 10.19$ 时右边最小，其值为 $8.77$。因此在整个平面上，对每个解都有 $|\nabla u| \le 2.97$。解 $u = \tanh (x_1 / \sqrt 2)$ 具有最大的梯度 $\frac{1}{\sqrt 2} = 0.707$。
:::

::: check chk:emx-bernstein
1. 设$u$在$\mathbb{R}^n$上调和且有界。当 $R \to \infty$ 时，@eq:emx-bernstein 给出什么？
2. 设 $f' \le 0$，设 $u$ 在 $\bar U$ 上属于 $C^3$ 类，并在有界区域 $U$ 中满足 $-\Delta u = f(u)$。证明 $|\nabla u|$ 在 $\bar U$ 上的最大值出现在 $\partial U$ 上。
3. 若$A$仅是有界的，那么$-\operatorname{div}(A \nabla u) = 0$的证明在哪里失效？
:::
