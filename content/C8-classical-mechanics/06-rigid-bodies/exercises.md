---
title: 练习
---

::: exercise exr:rigb-rod {level=1}
一根质量为$m$、长度为$l$的细杆沿$\mathbf{e}_3$放置，密度恒定。通过积分计算其关于一端的主惯性矩，并与关于中心的主惯性矩以及@prop:rigb-parallel-axis进行比较。
:::

::: exercise exr:rigb-cube {level=1}
计算边长为$a$、质量为$m$的立方体关于一个顶点的惯性张量，坐标轴沿棱边。证明立方体的空间对角线是主轴，并求出三个主惯性矩。
:::

::: exercise exr:rigb-disk {level=1}
一个质量为$m$、半径为$r$的薄盘位于平面$b_3 = 0$内。求它关于中心的主惯性矩。然后求它关于盘缘一点的惯性矩：分别绕垂直于盘的轴、切线轴，以及过该点的直径。
:::

::: exercise exr:rigb-wobble {level=1}
你抛出一个扁盘，使它以速率$\Omega_3$绕其轴旋转，但转速有一点误差。它的轴随后会绕$\mathbf{M}_s$晃动。利用@prop:rigb-triangle和@ex:rigb-symmetric，把晃动的速率与$\Omega_3$进行比较。
:::

::: exercise exr:rigb-konig {level=2}
一个没有固定点的物体的位置为$\mathbf{x}_i = \mathbf{y} + R\mathbf{b}_i$，其中$\mathbf{y}$是质心，且$\sum_i m_i\mathbf{b}_i = \mathbf{0}$。证明在重力$-g\,\mathbf{e}_3$作用下……
$$ L = \tfrac12m\lvert\mathbf{y}'\rvert^2 - mg\,y_3 + \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$
为什么抛出的书本仿佛没有重力般翻转？
:::

::: exercise exr:rigb-angular-velocity {level=2}
证明@prop:rigb-angular-velocity。此外证明：若$R' = R\hat{\boldsymbol{\Omega}}(t)$的解中$\boldsymbol{\Omega}(t)$连续，且$R(0) \in SO(3)$，则该解始终留在$SO(3)$中。
:::

::: exercise exr:rigb-triangle {level=2}
证明@prop:rigb-triangle。再证明：任意三个满足这三个不等式的正数，都是某个刚体的三个主惯性矩。
:::

::: exercise exr:rigb-integrals {level=2}
证明 @prop:rigb-integrals。
:::

::: exercise exr:rigb-stationary {level=2}
证明@prop:rigb-stationary，对任意主惯性矩$I_1, I_2, I_3 > 0$成立。
:::

::: exercise exr:rigb-precession {level=2}
设$I_1 = I_2$，$\mathbf{M}_s \ne \mathbf{0}$，$\mathbf{m} = \mathbf{M}_s/\lvert\mathbf{M}_s\rvert$和$\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$。证明自由刚体的运动为
$$ R(t) = R\Bigl(\mathbf{m}, \frac{\lvert\mathbf{M}\rvert}{I_1}t\Bigr)\,R(0)\,R(\mathbf{e}_3, -\kappa t) . $$
求转轴$R(t)\mathbf{e}_3$的锥面的角度。转轴在什么时候保持不动？
:::

::: exercise exr:rigb-flip-time {level=2 compute=true}
编写一个使用@alg:rigb-euler的程序，取$I = (1, 2, 3)$，从$\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$开始。找出$t > 0$中$\Omega_2$首次反向的前三个时刻，并将它们与@eq:rigb-flip-time比较。然后把$\boldsymbol{\Omega}(0)$加倍。这些时刻会怎样变化？为什么？
:::

::: exercise exr:rigb-lean {level=2 lean=true}
在 Mathlib 中，旋转是`Matrix.specialOrthogonalGroup`中的一个矩阵。证明以下三个事实。最后一个事实是@prop:rigb-angular-velocity的证明中的一步，其中$A$表示$R'$。有用的结论是`Matrix.mem_orthogonalGroup_iff'`和`Matrix.mem_specialOrthogonalGroup_iff`。

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  sorry

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 := by
  sorry

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  sorry
```
:::

::: exercise exr:rigb-torque {level=3}
设力$\mathbf{F}_i$作用于具有固定点且受理想约束的刚体上。由@thm:lagm-dalembert证明@eq:rigb-torque。再由所得结果重新推导自由刚体的欧拉方程。
:::

::: exercise exr:rigb-lagrange-so3 {level=3}
在$SO(3)$上利用拉格朗日方程推导欧拉方程，不使用诺特定理。

1. 设$q(s, t)$是坐标图中的一族光滑曲线，且在$s = 0$处有$V = \partial q/\partial s$。证明：对所有具有这条曲线的曲线族，当且仅当在$s = 0$处满足$\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \frac{\partial L}{\partial s}$时，$q(0, t)$恰好满足拉格朗日方程。
2. 对于一族$R(s, t)$，设$\hat{\boldsymbol{\Omega}} = R^{\mathsf T}\partial_tR$和$\hat{\boldsymbol{\eta}} = R^{\mathsf T}\partial_sR$。证明$\partial_s\boldsymbol{\Omega} = \partial_t\boldsymbol{\eta} + \boldsymbol{\Omega} \times \boldsymbol{\eta}$。
3. 推导出$L = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$。
:::

::: exercise exr:rigb-stability {level=3}
证明关于第三轴的结论，比@thm:rigb-stability所说的更强。

1. 设$I_1 \le I_2 < I_3$。证明对所有$t$，都有$\Omega_1^2 + \Omega_2^2 \le C(\Omega_1(0)^2 + \Omega_2(0)^2)$，其中常数$C$只取决于主惯性矩。第三轴稳定吗？
2. 证明$R(t)\mathbf{e}_3$与$\mathbf{M}_s$之间的夹角在$t = 0$处较小时保持较小。
3. 如果$I_1 < I_2 = I_3$，哪些静止旋转是稳定的？
:::

::: exercise exr:rigb-sleeping-top {level=3}
证明@prop:rigb-sleeping-top中的不稳定性。设$p^2 < 4I_1mgl$，其中$p = I_3\Omega_3$。从$\theta$中的静止状态出发，在很小的$\theta(0) > 0$处满足$M_3 = M_z = p$，证明$\theta$会增长到与$\theta(0)$无关的大小。
:::

::: exercise exr:rigb-poinsot-cones {level=4 source=poinsot1834}
借助彭索的图示推导自由运动。设$\delta$是$\Pi$到$\mathbf{0}$的距离。

1. 证明$\mathcal{E}$在$\mathbf{w}$处的切平面到$\mathbf{0}$的距离为$1/\lvert\mathbb{I}\mathbf{w}\rvert$。证明极迹位于锥面$\sum_i I_i(1 - \delta^2I_i)w_i^2 = 0$上。
2. 证明这个圆锥在固定于空间中的另一个圆锥上无滑动地滚动。
3. 对于$I = (1, 2, 3)$和起点$\boldsymbol{\Omega}(0) = (1, 1, 1)$，找出$\Pi$中包含空间极迹的圆环。
:::

::: exercise exr:rigb-kovalevskaya {level=4 source=kowalevski1889}
科瓦列夫斯卡娅陀螺关于固定点有$I_1 = I_2 = 2I_3$，其质心位于相等两个主惯性矩所在的平面内：$\mathbf{c} = l\mathbf{e}_1$。设$\mu = mgl/I_3$。

1. 把@eq:rigb-heavy用$z = \Omega_1 + i\Omega_2$、$\zeta = \gamma_1 + i\gamma_2$、$\Omega_3$和$\gamma_3$写出来。
2. 证明 $\lvert z^2 - \mu\zeta\rvert^2 = (\Omega_1^2 - \Omega_2^2 - \mu\gamma_1)^2 + (2\Omega_1\Omega_2 - \mu\gamma_2)^2$ 是常数。
3. 用计算检验$I = (2, 2, 1)$和$\mu = 1$，再用相同的$mgl = 1$和相同的函数检验$I = (2, 2, 1.1)$。
:::
