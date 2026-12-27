---
title: 达朗贝尔原理
---

一根杆对摆球施加的力无法预先由公式给出：该力取决于运动状态。我们需要一个关于它的规律。这个规律说明了这种力可能指向哪个方向 [@arnold1989, §21]。

## 力与位移

我们用$\mathbf{x} \in \mathbb{R}^d$表示所有位置合在一起，用$m$表示对角矩阵，其对角线上各位置是对应质点的质量。点号表示$\mathbb{R}^d$中的点积。于是$m\mathbf{x}''$的元素是$m_i \mathbf{x}_i''$，动能为$T = \frac12 \mathbf{x}' \cdot m\mathbf{x}'$。已知的力，例如重力，构成向量$\mathbf{F}(\mathbf{x}, \mathbf{x}', t)$。

::: definition def:lagm-virtual-displacement (虚位移)
设$Q \subseteq \mathbb{R}^d$为一个系统的配置空间。在位置$\mathbf{x} \in Q$处的**虚位移**是切向量$\mathbf{w} \in T_{\mathbf{x}}Q$。
:::

::: lean def:lagm-virtual-displacement
:::

虚位移是通过$\mathbf{x}$的一条曲线在$Q$中的速度（@prop:sie-tangent-subspace）。它不必是实际运动的速度。它表示系统如果此刻移动会怎样运动，旧书用$\delta\mathbf{x}$表示它。

::: definition def:lagm-ideal-constraint (理想约束)
设$\mathbf{x}(t)$是$Q$中的光滑曲线。沿该曲线的**约束力**为
$$ \mathbf{R}(t) = m\mathbf{x}''(t) - \mathbf{F}(\mathbf{x}(t), \mathbf{x}'(t), t) . $$ {#eq:lagm-constraint-force}
如果$\mathbf{R}(t)$对虚位移不做功，即对所有$t$和所有$\mathbf{w} \in T_{\mathbf{x}(t)}Q$都有$\mathbf{R}(t) \cdot \mathbf{w} = 0$，则称约束沿曲线是理想约束。此时，该曲线是在理想约束下系统的运动。
:::

::: lean def:lagm-ideal-constraint
:::

力$\mathbf{R}$是必须加到$\mathbf{F}$上的力，才能使牛顿方程$m\mathbf{x}'' = \mathbf{F} + \mathbf{R}$成立。带自由关节的杆和平滑导轨是理想的。带摩擦的导轨不是，因为摩擦力的方向与速度相反，而速度与$Q$相切。约束也可以由强弹簧实现，它使系统保持在$Q$附近。当弹簧强度趋于无限大时，若运动从$Q$开始，且速度与$Q$相切，则该运动服从理想约束[@arnold1989, §17]。

## 原理

::: theorem thm:lagm-dalembert (达朗贝尔原理)
设$\mathbf{x}(t)$是配置空间$Q \subseteq \mathbb{R}^d$中的光滑曲线。下列条件等价。

1. 这条曲线是系统在理想约束下的运动。
2. 在每一个时刻$t$，向量$m\mathbf{x}'' - \mathbf{F}$在$\mathbf{x}(t)$处垂直于$Q$：
$$ (m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0 \qquad \text{for every virtual displacement } \mathbf{w} \in T_{\mathbf{x}(t)}Q . $$ {#eq:lagm-dalembert}
3. 在每一个时刻$t$，在$\mathbf{x}(t)$处取坐标卡，其逆映射为$\mathbf{X}$，此时成立$n$个方程$(m\mathbf{x}'' - \mathbf{F}) \cdot \partial\mathbf{X}/\partial q^i = 0$，$i = 1, \dots, n$。
:::

::: proof
设曲线满足 1。由@eq:lagm-constraint-force、$m\mathbf{x}'' - \mathbf{F} = \mathbf{R}$ 和 $\mathbf{R} \cdot \mathbf{w} = 0$ 可知，对每个 $\mathbf{w} \in T_{\mathbf{x}(t)}Q$，@def:lagm-ideal-constraint 都成立。这即是 2。反之，设 2 成立，并设 $\mathbf{R} = m\mathbf{x}'' - \mathbf{F}$。则牛顿方程在力 $\mathbf{F} + \mathbf{R}$ 的作用下成立，且 $\mathbf{R}$ 对虚位移不做功。这即是 1。

向量$\partial\mathbf{X}/\partial q^i$位于$T_{\mathbf{x}(t)}Q$中，因此2可得3。它们由@def:lagm-generalized-coordinates构成一组基，且@eq:lagm-dalembert左边关于$\mathbf{w}$是线性的。因此3可得2。
:::

::: lean thm:lagm-dalembert
:::

定理的第二部分是**达朗贝尔原理**。它不含未知力。在图@fig:lagm-dalembert中，$\mathbf{F}$和$m\mathbf{x}''$不必与$Q$相切或垂直于它，但它们的差值是垂直的。对于$m\mathbf{x}'' = \mathbf{0}$，该原理描述了平衡状态：已知力对任何虚位移不做功。

::: figure fig:lagm-dalembert {fig=c8-lagm-dalembert width=0.8}
达朗贝尔原理适用于球面上的一点。虚位移$\mathbf{w}$位于点$\mathbf{x}$处的切平面内。力$\mathbf{F}$方向向下，力$m\mathbf{x}''$指向球体内部。差值$m\mathbf{x}'' - \mathbf{F}$垂直于该平面。
:::

## 力的大小

该原理从方程中消除了约束力。当我们需要知道它时，例如选择不会断裂的绳子，约束的梯度便可将其恢复。

::: proposition prop:lagm-constraint-force (乘子法的约束力)
设 $Q = \mathbf{g}^{-1}(\mathbf{c})$ 如 @def:lagm-configuration-space 所示，并设 $\mathbf{x}(t)$ 是一个具有理想约束的运动。在每一时刻，都有唯一的一组数 $\lambda_1, \dots, \lambda_k$ 使得
$$ m\mathbf{x}'' - \mathbf{F} = \mathbf{R} = \lambda_1 \nabla g_1(\mathbf{x}) + \dots + \lambda_k \nabla g_k(\mathbf{x}) . $$ {#eq:lagm-multipliers}
它们满足线性方程组，其中 $i = 1, \dots, k$。
$$ \sum_{j=1}^k \bigl( \nabla g_i \cdot m^{-1} \nabla g_j \bigr) \lambda_j = -\mathbf{x}' \cdot D^2 g_i(\mathbf{x}) \, \mathbf{x}' - \nabla g_i \cdot m^{-1}\mathbf{F} , $$ {#eq:lagm-multiplier-system}
其中$D^2 g_i$是二阶偏导数的矩阵。该系统的矩阵是正定的。
:::

::: proof
固定 $t$，并令 $\mathbf{a} = \mathbf{x}(t)$ 和 $\mathbf{R} = \mathbf{R}(t)$。在 $\mathbf{a} = \mathbf{X}(q_0)$ 处的一个图表中，泰勒公式给出 $\mathbf{X}(q) - \mathbf{a} = \mathbf{w} + O(\lvert q - q_0\rvert^2)$，其中 $\mathbf{w} \in T_{\mathbf{a}}Q$。由于 $\mathbf{R} \cdot \mathbf{w} = 0$ 且 $\mathbf{X}$ 是浸入，存在常数 $K$，使得对 $\mathbf{a}$ 附近的 $\mathbf{y} \in Q$，有 $\lvert \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) \rvert \le K\lvert \mathbf{y} - \mathbf{a}\rvert^2$。因此函数
$$ f(\mathbf{y}) = \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) - (K + 1)\lvert \mathbf{y} - \mathbf{a}\rvert^2 $$
在 $Q$ 上于 $\mathbf{a}$ 处取得局部最大值，且 $\nabla f(\mathbf{a}) = \mathbf{R}$。由 @thm:lagrange-several-constraints 得 $\mathbf{R} = \sum_j \lambda_j \nabla g_j(\mathbf{a})$，其中 $\lambda_j$ 唯一。

对 $g_i(\mathbf{x}(t)) = c_i$ 求导两次：$\nabla g_i \cdot \mathbf{x}'' + \mathbf{x}' \cdot D^2 g_i \, \mathbf{x}' = 0$。代入 $\mathbf{x}'' = m^{-1}(\mathbf{F} + \sum_j \lambda_j \nabla g_j)$。这就是 @eq:lagm-multiplier-system。对于不全为 $0$ 的数 $z_i$，令 $\mathbf{n} = \sum_i z_i \nabla g_i \ne \mathbf{0}$。则 $\sum_{i,j} z_i z_j \nabla g_i \cdot m^{-1}\nabla g_j = \mathbf{n} \cdot m^{-1}\mathbf{n} > 0$，所以该矩阵是正定的。
:::

::: lean prop:lagm-constraint-force
:::

::: example ex:lagm-tension (单摆的张力)
质量为 $m$ 的摆球悬挂在长为 $\ell$ 的杆上，可以在平面内或空间中运动，受力为 $\mathbf{F} = -mg\mathbf{e}$，其中 $\mathbf{e}$ 方向向上。取 $g_1(\mathbf{x}) = \lvert\mathbf{x}\rvert^2$，于是 $\nabla g_1 = 2\mathbf{x}$，$D^2 g_1 = 2I$。约束组 @eq:lagm-multiplier-system 只有一个方程 $(4\ell^2/m)\lambda = -2\lvert\mathbf{x}'\rvert^2 + 2g\,\mathbf{x} \cdot \mathbf{e}$。当 $\mathbf{x} \cdot \mathbf{e} = -\ell\cos\theta$ 时，
$$ \mathbf{R} = 2\lambda\mathbf{x} = -m\Bigl( \frac{\lvert\mathbf{x}'\rvert^2}{\ell} + g\cos\theta \Bigr) \frac{\mathbf{x}}{\ell} . $$ {#eq:lagm-tension}
静止在最低点时，杆向上的拉力为 $mg$。摆球从静止、杆水平的位置开始运动，由能量守恒可知，它在最低点时 $\lvert\mathbf{x}'\rvert^2 = 2g\ell$，此时杆的拉力为 $3mg$。@fig:lagm-constraint 展示了球面单摆沿一次运动过程中的 $\mathbf{R}$。
:::

::: figure fig:lagm-constraint {fig=c8-lagm-constraint width=0.75}
球面单摆运动在五个点上的约束力$\mathbf{R}$。箭头沿杆方向，垂直于球面，且在最低点最长，此时摆锤速度最快。在计算出的运动路径上，$\mathbf{R}$垂直于速度$10^{-10}$。
:::

::: pitfall pit:lagm-moving-constraint (一个移动的约束可以做功)
设约束随时间变化，例如小珠在一个由电机带动的环上运动。在每一时刻 $t$，位置构成一个流形 $Q_t$，虚位移是 $Q_t$ 在该固定时刻于该流形上的切向量。小珠的速度还包含沿环运动方向的分量。因此，速度不一定是虚位移，约束力可以对小珠做功。
:::

::: check chk:lagm-dalembert
1. 一个块沿倾角为$\alpha$的光滑斜面下滑。求约束力的大小。
2. 质量为 $m$ 的质点以速度 $v$ 在半径为 $\ell$ 的圆上运动，且没有已知力作用。求 $g_1 = \lvert\mathbf{x}\rvert^2$ 时的 $\lambda$，以及 $\mathbf{R}$。
3. 对于问题1中的块，给出一个不是速度倍数的虚位移。
:::
