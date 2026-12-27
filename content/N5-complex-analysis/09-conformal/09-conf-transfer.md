---
title: 迁移问题
---

共形映射将一个区域映射到另一个区域。本节说明，它也把调和函数映射过去，因此将拉普拉斯方程的边值问题映射到解已知的区域。

## 调和函数与全纯映射

::: proposition prop:conf-harmonic-composition (全纯映射下的调和函数)
设$f \colon U \to V$为全纯映射，$u \colon V \to \mathbb{R}$为$C^2$类函数。则
$$ \Delta (u \circ f) = |f'|^2 \, (\Delta u) \circ f . $$ {#eq:conf-laplacian-chain}
特别地，如果$u$是$V$上的调和函数，那么$u \circ f$是$U$上的调和函数。
:::

::: proof
我们使用@def:hol-wirtinger的 Wirtinger 导数，其中$\Delta = 4 \frac{\partial^2}{\partial z \, \partial \bar z}$。它们的链式法则为$\frac{\partial}{\partial z} (u \circ f) = \big( \frac{\partial u}{\partial w} \circ f \big) \frac{\partial f}{\partial z} + \big( \frac{\partial u}{\partial \bar w} \circ f \big) \frac{\partial \bar f}{\partial z}$。由于$f$全纯，有$\frac{\partial f}{\partial z} = f'$，且$\frac{\partial \bar f}{\partial z} = \overline{\partial f / \partial \bar z} = 0$，因此
$$ \frac{\partial}{\partial z} (u \circ f) = \Big( \frac{\partial u}{\partial w} \circ f \Big) f' . $$
现在应用$\frac{\partial}{\partial \bar z}$。因子$f'$是全纯的，因此$\frac{\partial f'}{\partial \bar z} = 0$，链式法则给出$\frac{\partial}{\partial \bar z} \big( \frac{\partial u}{\partial w} \circ f \big) = \big( \frac{\partial^2 u}{\partial w \, \partial \bar w} \circ f \big) \overline{f'}$。再乘以$4$。
:::

::: lean prop:conf-harmonic-composition
:::

拉普拉斯算子会提取因子$|f'|^2$，它是$f$的雅可比矩阵的行列式。调和函数不需要这个因子：它们的拉普拉斯在映射前后都是$0$。

## 狄利克雷问题

区域$V$上的狄利克雷问题是：求$u$，使它在$V$上调和的、在$\overline V$上连续，并且在边界$\partial V$上等于给定的函数$\varphi$。在有界区域上，由调和函数的最大值原理可知解至多有一个，N2 由@prop:hder-no-interior-max推出该原理。第 8 章用泊松积分解决了圆盘上的情形。

::: corollary cor:conf-dirichlet-transfer (Dirichlet 问题的传递)
设$f$是将$U$共形映到$V$的映射，并延拓为$\overline U$到$\overline V$的同胚。若$u$是$U$上边界值为$\varphi \circ f$的狄利克雷问题的解，则$u \circ f$是$V$上边界值为$\varphi$的狄利克雷问题的解。
:::

::: proof
由@prop:conf-harmonic-composition可知，函数$u \circ f$在$U$上调和，在$\overline U$上连续，且在$\partial U$上等于$\varphi \circ f$，因为$f$将$\partial U$映满$\partial V$。
:::

::: lean cor:conf-dirichlet-transfer
:::

同样的结论适用于无界区域，也适用于边界值有跳跃的情况，只要要求$u$有界，并且除跳跃点外连续到边界。先从$\mathbb{H}$上三个简单的解举例。函数$\operatorname{Im} w$是调和的；函数$\arg w = \operatorname{Im} \operatorname{Log} w$在$\mathbb{H}$上也是调和的，取值为$(0, \pi)$。函数$\frac{1}{\pi} \arg w$在正实轴上为$0$，在负实轴上为$1$。

::: example ex:conf-dirichlet-regions (条带、扇形和半圆盘)
1. 在带状区域$\{ 0 < \operatorname{Im} z < \pi \}$上，若在$\mathbb{R}$上取$0$、在$\mathbb{R} + i\pi$上取$1$，则解为$u(z) = \frac{1}{\pi} \arg e^z = \frac{\operatorname{Im} z}{\pi}$。
2. 在扇形$\{ 0 < \arg z < \theta \}$上，两条边分别取$0$和$1$，映射$z^{\pi/\theta}$给出$u(z) = \frac{1}{\pi} \arg z^{\pi/\theta} = \frac{\arg z}{\theta}$。
3. 在上半圆盘上，若$(-1, 1)$上取$0$、弧上取$1$，则@ex:conf-half-disc给出
$$ u(z) = \frac{1}{\pi} \arg \Big( \frac{1 + z}{1 - z} \Big)^2 = \frac{2}{\pi} \arg \frac{1 + z}{1 - z} . $$ {#eq:conf-half-disc-solution}
在$z = \frac{i}{2}$处得$\frac{2}{\pi} \arg \frac{(1 + i/2)^2}{5/4} = \frac{4}{\pi} \arctan \frac12 \approx 0.590$。
:::

## 绕过机翼的流动

在无旋的理想平面流体流动中，速度场为$\overline{F'(z)}$，其中$F$是全纯函数，称为复势。流线是$\operatorname{Im} F$的等值线，固壁必须是流线。复势$F(z) = z + \frac1z$在单位圆上满足$\operatorname{Im} F = 0$，且在$\infty$处满足$F'(z) \to 1$，所以它描述了绕单位圆盘的均匀流动。若$g$把机翼型线的外部共形映到圆盘外部，则$F \circ g$就是绕机翼的流动。库塔和茹科夫斯基在$F$中加入涡旋项，使尖锐边缘处的速度有限，并由此求出机翼的升力。

::: check chk:conf-transfer
1. 求在象限 $\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$ 上的有界调和函数，其在正实轴上的值为 $0$，正虚轴上的值为 $1$。
2. 检查 @eq:conf-laplacian-chain 是否符合 $u(w) = |w|^2$ 和 $f(z) = z^2$。
3. 证明实轴上的部分 $|x| \ge 1$ 是 $F(z) = z + \frac1z$ 的流线，并求出流体在 $\pm i$ 处的速度 $|F'(z)|$。
:::
