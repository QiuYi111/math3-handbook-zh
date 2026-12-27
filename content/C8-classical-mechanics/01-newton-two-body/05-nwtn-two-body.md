---
title: 两体问题
---

太阳并非固定不动的中心：每个行星拉扯太阳，正如太阳拉扯行星一样。本节将两体运动分解为质心的匀速运动，以及一个物体在固定中心场中的运动 [@arnold1989, §10], [@landau1976, §13]。

**两体问题**是两个质量分别为$m_1, m_2 > 0$的点的运动，其势能$U(r)$属于类$C^2$，其中$r = \lvert \mathbf{x}_1 - \mathbf{x}_2 \rvert > 0$：
$$ m_1 \mathbf{x}_1'' = -U'(r) \frac{\mathbf{x}_1 - \mathbf{x}_2}{r} , \qquad m_2 \mathbf{x}_2'' = -U'(r) \frac{\mathbf{x}_2 - \mathbf{x}_1}{r} . $$ {#eq:nwtn-two-body}
作用力与反作用力大小相等、方向相反，正如牛顿第三定律所述。

::: definition def:nwtn-reduced-mass (约化质量)
质量分别为$m_1$和$m_2$的两个点的**约化质量**是$\mu = m_1 m_2/(m_1 + m_2)$，因此$1/\mu = 1/m_1 + 1/m_2$。
:::

::: lean def:nwtn-reduced-mass
:::

约化质量小于两个质量中的任何一个。对于行星和太阳，$\mu$接近行星的质量。

::: theorem thm:nwtn-two-body (二体问题的简化)
设$m = m_1 + m_2$，令$\mathbf{X} = (m_1\mathbf{x}_1 + m_2\mathbf{x}_2)/m$，$\mathbf{x} = \mathbf{x}_1 - \mathbf{x}_2$。则$(\mathbf{x}_1, \mathbf{x}_2)$是@eq:nwtn-two-body的解，当且仅当
$$ \mathbf{X}'' = \mathbf{0} \qquad \text{and} \qquad \mu \, \mathbf{x}'' = -U'(\lvert \mathbf{x} \rvert) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$ {#eq:nwtn-relative}
所以质心做匀速运动，而$\mathbf{x}$作为一个质量为$\mu$的质点，在势能为$U$的中心场中运动。两物体位于
$$ \mathbf{x}_1 = \mathbf{X} + \frac{m_2}{m} \mathbf{x} , \qquad \mathbf{x}_2 = \mathbf{X} - \frac{m_1}{m} \mathbf{x} , $$ {#eq:nwtn-bodies}
能量是 $E = \frac12 m \lvert \mathbf{X}' \rvert^2 + \frac12 \mu \lvert \mathbf{x}' \rvert^2 + U(\lvert \mathbf{x} \rvert)$。
:::

::: proof
直接计算可验证@eq:nwtn-bodies。令$\mathbf{G} = -U'(r)\mathbf{x}/r$，则@eq:nwtn-two-body给出$m_1\mathbf{x}_1'' = \mathbf{G}$和$m_2\mathbf{x}_2'' = -\mathbf{G}$。若这些式子成立，则有$m\mathbf{X}'' = \mathbf{G} - \mathbf{G} = \mathbf{0}$和$\mathbf{x}'' = \mathbf{G}/m_1 + \mathbf{G}/m_2 = \mathbf{G}/\mu$。反之，若@eq:nwtn-relative成立，则由@eq:nwtn-bodies得$m_1\mathbf{x}_1'' = (m_1 m_2/m) \mathbf{x}'' = \mathbf{G}$和$m_2\mathbf{x}_2'' = -\mu\mathbf{x}'' = -\mathbf{G}$。

对于能量，将@eq:nwtn-bodies代入$\frac12 m_1\lvert\mathbf{x}_1'\rvert^2 + \frac12 m_2\lvert\mathbf{x}_2'\rvert^2$。交叉项$\pm (m_1 m_2/m) \mathbf{X}' \cdot \mathbf{x}'$相消，得$(m_1 m_2^2 + m_2 m_1^2)/m^2 = \mu$。
:::

::: lean thm:nwtn-two-body
:::

在质心参考系中，$\mathbf{X} = \mathbf{0}$，两个物体分别沿相对轨道的复制轨迹运动，尺度分别为$m_2/m$和$-m_1/m$。因此，@sec:nwtn-central的结果适用于$\mathbf{x}$，其中用$\mu$代替$m$。

对于万有引力，$U = -G m_1 m_2/r$，而@eq:nwtn-relative变为
$$ \mathbf{x}'' = -G(m_1 + m_2) \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert^3} . $$ {#eq:nwtn-relative-gravity}
相对位置像一个质量为$m_1 + m_2$的固定中心引力场中的物体那样运动。这就是@sec:nwtn-kepler中的开普勒问题。

::: example ex:nwtn-two-body (质量比为3的两个物体)
设$G = 1$、$m_1 = 3/4$和$m_2 = 1/4$。则$\mu = 3/16$且$G(m_1 + m_2) = 1$，所以$\mathbf{x}$满足运行轨道的方程。初始取$\mathbf{x} = (1, 0)$、$\mathbf{x}' = (0, 1.2)$，质心静止于$\mathbf{0}$。则$\mathbf{x}$沿运行椭圆运动，且$\mathbf{x}_1 = \frac14 \mathbf{x}$、$\mathbf{x}_2 = -\frac34 \mathbf{x}$。重物的椭圆是轻物椭圆的1/3大小，位于另一侧。两者都以质心为焦点，如@fig:nwtn-two-body所示。
:::

::: figure fig:nwtn-two-body {fig=c8-nwtn-two-body width=0.85}
两个物体（$m_1 = 3/4$，$m_2 = 1/4$）绕其质心（叉号）运动。线段在五个等时间点连接两物体，并经过质心。在龙格-库塔积分中，质心保持在$\mathbf{0}$，误差不超过$10^{-12}$，而$\mathbf{x}_1 - \mathbf{x}_2$保持在运行椭圆上，误差不超过$10^{-6}$。
:::

::: pitfall pit:nwtn-two-body-sun (只有两个物体，没有更多)
这种简化仅适用于两个天体。在太阳系中，各个行星之间也会相互吸引，太阳会绕整个系统的质心运动。两体轨道是主要项，其他行星的作用则作为微小修正项。
:::

::: check chk:nwtn-two-body
1. 求两个单位质量的约化质量，并当$\mathbf{X} = \mathbf{0}$时用$\mathbf{x}$表示它们的位置。
2. 在@ex:nwtn-two-body中，轻质物体到质心的最大距离是多少？
3. 两个单位质量相互吸引，作用力为$U = -1/r$。写出$\mathbf{x}$的方程。当$m_1$加倍而$U$保持不变时，它如何变化？
:::
