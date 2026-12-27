---
title: 动量与能量
---

我们一般无法用闭式解来解出牛顿方程。但是，有些状态函数在每条运动轨迹上都保持不变，而且每个这样的函数都能消去一个未知量。本节找出其中两个这样的函数 [@arnold1989, §§3, 10]。该系统有$N$个质点，质量为$m_i > 0$，总质量为$m = m_1 + \dots + m_N$。

## 线性动量

::: definition def:nwtn-linear-momentum (动量)
系统的**动量**是 $\mathbf{P} = \sum_i m_i \mathbf{x}_i'$。它的质心是$\mathbf{X} = \frac{1}{m} \sum_i m_i \mathbf{x}_i$。
:::

::: lean def:nwtn-linear-momentum
:::

这是@def:centre-of-mass中的质心，只是用有限多个点上的质量代替了密度。由于$m\mathbf{X}' = \mathbf{P}$，并且由牛顿方程得$\mathbf{P}' = \sum_i \mathbf{F}_i$，所以动量的变化率等于总力。

::: proposition prop:nwtn-momentum (动量守恒)
在每一个状态都满足$\mathbf{F}_1 + \dots + \mathbf{F}_N = \mathbf{0}$。则$\mathbf{P}$沿每一条运动路径保持不变，质心做匀速运动：$\mathbf{X}(t) = \mathbf{X}(0) + t\mathbf{P}/m$。该假设在两种情况下成立：

1. 力成对出现，$\mathbf{F}_i = \sum_{j \ne i} \mathbf{F}_{ij}$与$\mathbf{F}_{ji} = -\mathbf{F}_{ij}$；
2. $\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$ 对于一个属于 $C^2$ 类的函数 $U$，对所有 $\mathbf{b} \in \mathbb{R}^3$ 成立。$U(\mathbf{x}_1 + \mathbf{b}, \dots, \mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$
:::

::: proof
我们已有 $\mathbf{P}' = \sum_i \mathbf{F}_i = \mathbf{0}$，所以 $\mathbf{P}$ 和 $\mathbf{X}' = \mathbf{P}/m$ 都是常量。在情形1中，和式中的两项 $\mathbf{F}_{ij}$ 和 $\mathbf{F}_{ji}$ 相互抵消。在情形2中，把$U$的恒等式对$\mathbf{b}$求导，并在$\mathbf{b} = \mathbf{0}$处取值。由链式法则得$\sum_i \partial U / \partial \mathbf{x}_i = \mathbf{0}$。
:::

::: lean prop:nwtn-momentum
:::

情形1就是牛顿第三定律。它不能由@prop:nwtn-galilean-invariance推出，所以它是一条额外的自然定律。对于有势的力，情形2由$U$在平移下的不变性推出该定律。

## 动能与保守力

::: definition def:nwtn-kinetic-energy (动能)
系统的**动能**是 $T = \frac12 \sum_i m_i \lvert \mathbf{x}_i' \rvert^2$。
:::

::: lean def:nwtn-kinetic-energy
:::

在运动过程中，$T' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' = \sum_i \mathbf{F}_i \cdot \mathbf{x}_i'$。当力仅依赖于位置时，积分可得力$\mathbf{F} = (\mathbf{F}_1, \dots, \mathbf{F}_N)$沿$\mathbf{x}$的路径$\boldsymbol{\gamma}$在$\mathbb{R}^{3N}$中的功：
$$ T(t_1) - T(t_0) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} . $$ {#eq:nwtn-work}
当$\mathbf{F}$是开集$D \subseteq \mathbb{R}^{3N}$上的保守场时，系统是保守的。我们将其势函数写作$-U$，因此有$\mathbf{F}_i = -\partial U / \partial \mathbf{x}_i$，并称$U$为势能。对于道路连通的$D$，@thm:conservative-iff-path-independent指出，这恰好成立当且仅当功@eq:nwtn-work仅取决于路径的端点。此时功为$U(\mathbf{x}(t_0)) - U(\mathbf{x}(t_1))$。

::: theorem thm:nwtn-energy (能量守恒)
设系统为保守系统，其势能$U$属于$C^2$类。则**总能量**$E = T + U$沿每一条运动保持不变。
:::

::: proof
由链式法则和牛顿方程可知，
$$ E' = \sum_i m_i \mathbf{x}_i' \cdot \mathbf{x}_i'' + \sum_i \frac{\partial U}{\partial \mathbf{x}_i} \cdot \mathbf{x}_i' = \sum_i \mathbf{x}_i' \cdot \Bigl( \mathbf{F}_i + \frac{\partial U}{\partial \mathbf{x}_i} \Bigr) = 0 . $$
:::

::: lean thm:nwtn-energy
:::

对于一条直线上的质点，这是@thm:phpl-energy。摩擦力取决于速度，没有势函数；有摩擦时，能量会减少。

::: example ex:nwtn-gravity (N个物体的引力)
由牛顿万有引力定律，设常数$G > 0$，其势能为
$$ U = -\sum_{i < j} \frac{G m_i m_j}{\lvert \mathbf{x}_i - \mathbf{x}_j \rvert} $$
其中任意两点都不重合。力$-\partial U / \partial \mathbf{x}_i$以强度$G m_i m_j / \lvert \mathbf{x}_i - \mathbf{x}_j \rvert^2$将点$i$拉向每一个点$j$。函数$U$在平移下不变，因此质心做匀速运动，且$E$为常量。对于$N = 2$，这些常量确定运动，正如@sec:nwtn-two-body所示。
:::

::: pitfall pit:nwtn-energy-frame (能量依赖于参考系)
在以速度$-\mathbf{u}$运动的参考系中，动量变为$\mathbf{P} + m\mathbf{u}$，且$T$也会发生变化。每一惯性参考系中都成立守恒定律，只是常量不同。
:::

::: check chk:nwtn-energy
1. 质量为1和3的两个质点分别位于$(0, 0, 0)$和$(4, 0, 0)$。它们的质心在何处？
2. 单位质量的质点在力场$(-x, -4y, 0)$中运动。求势能$U$，以及以速度$(0, 1, 0)$经过$(1, 0, 0)$时的能量。
3. 力场$(-y, x, 0)$是保守场吗？一个质点沿圆周$x^2 + y^2 = 1$逆时针运动时，该力场使其动能发生什么变化？
:::
