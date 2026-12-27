---
title: 波前与射线
---

光学用射线或波前描述光。哈密顿-雅可比方程给力学提供了同样的两幅图景［@arnold1989，§46］。

## 运动作为射线

设$H = \frac12\lvert p \rvert^2 + U(q)$为自然系统的哈密顿函数。这里$\langle v, w \rangle$是黎曼度量，在该度量下$\frac12\langle v, v \rangle$是动能，第3章称之为$g$；$\lvert p \rvert$是该度量中一个余向量的长度。设$\operatorname{grad}$为其梯度（@def:tlie-gradient）。则对应于$p = dS$的速度为$\operatorname{grad}S$。

::: proposition prop:hjac-fronts (波前与射线)
设$S$是方程$\frac12\lvert dS \rvert^2 + U = E$在开集$V$上的光滑解，且$U < E$。

1. $q' = \operatorname{grad}S(q)$的每个解都是能量为$E$的运动，其动量为$dS$。我们称这些运动为$S$的射线。
2. $S$的等值面称为波前，它们是超曲面。射线在度量$\langle\cdot, \cdot\rangle$下以直角穿过它们。
3. 设$g_E$为雅可比度量（@def:varp-jacobi-metric）。$V$中从$q_0$到$q_1$的每条曲线，其$g_E$长度至少为$S(q_1) - S(q_0)$。一条正则曲线恰好具有此长度，当且仅当它是射线（至多相差参数的重新参数化）。
:::

::: proof
1. 在坐标$p_i(t) = \partial_iS(q(t))$和$q'^j = \partial H/\partial p_j$中。对$H(q, dS(q)) = E$关于$q^i$求导：
$$ \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\,\partial_i\partial_jS = 0 , \qquad \text{so} \qquad p_i' = \sum_j\partial_i\partial_jS\;q'^j = -\frac{\partial H}{\partial q^i} . $$
2. 我们有$\lvert\operatorname{grad}S\rvert^2 = 2(E - U) > 0$，所以$dS \ne 0$，且等值面是超曲面。如果$v$与某个等值面相切，则$\langle\operatorname{grad}S, v\rangle = dS(v) = 0$。
3. 对每个切向量$v$，柯西-施瓦茨不等式给出
$$ dS(v) = \langle\operatorname{grad}S, v\rangle \le \sqrt{2(E - U)}\,\lvert v \rvert = \lvert v \rvert_{g_E} . $$ {#eq:hjac-calibration}
沿曲线积分。对$v \ne 0$，等号成立当且仅当$v$是$\operatorname{grad}S$的正倍数。
:::

第3部分是与莫佩尔蒂的联系。由@thm:varp-jacobi-metric可知，能量为$E$的运动对$g_E$长度（即约化作用）是驻定的。这里，一条射线甚至是$V$中连接其两端的最短曲线。这需要在整个$V$上有一个光滑的$S$。在射线相交处，不存在这样的$S$，运动也不必是最短的。

::: pitfall pit:hjac-normal (在哪个度量意义下垂直？)
动量$dS$是余向量，速度是向量。对空间中单质点情形，两者方向相同，射线在通常意义下垂直于波前。对$H = \frac12(p_1^2 + \frac14p_2^2)$——直线上质量分别为$1$和$4$的两个质点，取$S = q^1 + 2q^2$。波前是直线$q^1 + 2q^2 = \text{const}$，其法线$(1, 2)$位于$q^1$平面内，即$q^2$。但速度是$(1, \frac12)$。
:::

## 惠更斯原理

如何由波前$S = s$求波前$S = s + \delta$？取第一个波前上的点$q_0$。由第3部分，$V$中从$q_0$出发、$g_E$距离小于$\delta$的每个点都满足$S < s + \delta$。从$q_0$出发的射线恰好经过距离$\delta$到达新波前。因此，以$q_0$为心、半径为$\delta$的小球在新波前处与该射线末端相切，且不穿过它。

这是固定能量运动的惠更斯原理：新波前是以旧波前各点为心的小球的包络。这需要很小的$\delta$和旧波前的一个紧致部分，使它全部保持在$V$内。在度量$\langle\cdot, \cdot\rangle$中，这些球的半径约为$\delta/\sqrt{2(E - U)}$，且随位置变化。@fig:hjac-fronts展示了均匀场中的情形。

::: figure fig:hjac-fronts {fig=c8-hjac-fronts width=0.8}
单位质量在$U = y$中、且$E = 1$时的惠更斯构造。从波前$S = 0$（下方黑曲线）上各点出发，作出$g_E$距离为$0.3$的曲线。这些曲线与波前$S = 0.3$（强调色）相切。越往上，物体越慢，曲线越大。
:::

函数$S - Et$满足含时方程，其等值面会移动。若$E > 0$，等值面在时间$\delta/E$内从一个波前移到下一个波前。因此等值面以速度$E/\sqrt{2(E - U)}$移动：物体越慢处，移动越快。

::: check chk:hjac-fronts
1. 求平面中无$0$作用的自由单位质量的$S = \sqrt{2E}\,\lvert q \rvert$的波前和射线。
2. 设$E = 1$和$U = y$为平面内单位质量的情形。一个小$g_E$-圆，以$g_E$-半径$0.1$，关于$(0, 0)$和关于$(0, \frac12)$，到一阶近似时的通常半径是多少？
3. 球面上从北极出发的大圆，是距离北极$S =$的射线。在哪个集合$V$上，$S$是光滑的？@prop:hjac-fronts的第3部分在那里说了什么？
:::
