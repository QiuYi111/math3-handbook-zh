---
title: 自由刚体
---

自由刚体绕固定点的运动称为**欧拉-庞索运动**。它的两个积分几乎不用计算就能说明这一运动。在本节中，$\mathbb{I}$正定，坐标轴为主轴。

## 极迹

由@prop:rigb-integrals可知，向量$\mathbf{M}(t)$保持在球面$\lvert\mathbf{M}\rvert = \text{const}$上。它也保持在椭球面$M_1^2/I_1 + M_2^2/I_2 + M_3^2/I_3 = 2E$上。因此它沿两者的交线运动。

::: definition def:rigb-polhode (极迹)
**极迹**是物体坐标系中$\mathbf{M}(t)$所沿的曲线，对应于非常值的欧拉方程解。$\boldsymbol{\Omega} = \mathbb{I}^{-1}\mathbf{M}$的曲线也有同样的名称。
:::

::: lean def:rigb-polhode
:::

设$I_1 < I_2 < I_3$和$\mathbf{M} \ne \mathbf{0}$。在球面上，$2E$位于$\lvert\mathbf{M}\rvert^2/I_3$与$\pm\lvert\mathbf{M}\rvert\mathbf{e}_3$之间，处于$\lvert\mathbf{M}\rvert^2/I_1$与$\pm\lvert\mathbf{M}\rvert\mathbf{e}_1$之间。@fig:rigb-polhodes展示了这些曲线。具有$2E > \lvert\mathbf{M}\rvert^2/I_2$的曲线绕第一轴旋转，具有$2E < \lvert\mathbf{M}\rvert^2/I_2$的曲线绕第三轴旋转。对于$2E = \lvert\mathbf{M}\rvert^2/I_2$，从$2E$中减去$\lvert\mathbf{M}\rvert^2/I_2$：
$$ \Bigl(\frac1{I_1} - \frac1{I_2}\Bigr)M_1^2 = \Bigl(\frac1{I_2} - \frac1{I_3}\Bigr)M_3^2 . $$ {#eq:rigb-separatrix}
这是两个经过第二轴的平面。它们与球面相交于两个大圆，这两个大圆相交于$\pm\lvert\mathbf{M}\rvert\mathbf{e}_2$。两点之间的四段弧就是分界线。

::: figure fig:rigb-polhodes {fig=c8-rigb-polhodes width=0.7}
$I = (1, 2, 3)$的极迹如在$\lvert\mathbf{M}\rvert = 1$的球面上所示。绕第一轴和第三轴的曲线是闭合的。四条粗弧是@eq:rigb-separatrix的分界线，它们从中轴的一端连到另一端。
:::

## 定常转动

::: proposition prop:rigb-stationary (绕固定轴的转动)
欧拉方程的解是常数，当且仅当$\boldsymbol{\Omega} = \mathbf{0}$或$\boldsymbol{\Omega}$位于某条主轴上。此时$R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$：刚体绕一条在空间中和刚体中都固定的轴以恒定速率转动。
:::

::: lean prop:rigb-stationary
:::

证明见@exr:rigb-stationary。若$I_1 < I_2 < I_3$，则有三条主轴。若两个主转动惯量相等，则它们所在平面内的每个非零向量都是$\mathbb{I}$的特征向量，所以该平面内的每条轴都是主轴。@fig:rigb-polhodes中的极迹可以提示哪些轴是稳定的。

::: theorem thm:rigb-stability (稳定轴与不稳定轴)
设$I_1 < I_2 < I_3$和$c \ne 0$。作为欧拉方程的平衡点，$(c, 0, 0)$和$(0, 0, c)$稳定，$(0, c, 0)$不稳定。
:::

::: proof
第一轴，$\mathbf{p} = (c, 0, 0)$。函数
$$ V = \bigl(\lvert\mathbf{M}\rvert^2 - 2I_1E\bigr) + (2E - I_1c^2)^2 , \qquad \lvert\mathbf{M}\rvert^2 - 2I_1E = I_2(I_2 - I_1)\Omega_2^2 + I_3(I_3 - I_1)\Omega_3^2 , $$
在解上为常数，$V \ge 0$且$V(\mathbf{p}) = 0$。若$V = 0$，则$\Omega_2 = \Omega_3 = 0$且$\Omega_1^2 = c^2$。所以$\mathbf{p}$是$V$在以$\mathbf{p}$为中心、半径为$\lvert c\rvert$的球内的唯一零点。因此$V$是李雅普诺夫函数（@def:lyap-function），由@thm:lyap-stability可知$\mathbf{p}$稳定。对第三轴同样使用$2I_3E - \lvert\mathbf{M}\rvert^2$。

第二轴，$\mathbf{p} = (0, c, 0)$。设$c > 0$，且设$V = -\Omega_1\Omega_3$。由@eq:rigb-euler-components，
$$ V' = \Omega_2\Bigl(\frac{I_3 - I_2}{I_1}\,\Omega_3^2 + \frac{I_2 - I_1}{I_3}\,\Omega_1^2\Bigr) . $$ {#eq:rigb-chetaev}
设$B$是以$\mathbf{p}$为中心、半径为$c/2$的球，$G$是其中满足$V > 0$的点集。在$G$中有$\Omega_2 > 0$且$\Omega_1, \Omega_3 \ne 0$，所以$V' > 0$。在$G$于$B$中的边界上，$V = 0$。$G$中的点可以任意接近$\mathbf{p}$。所以由切塔耶夫定理（@thm:lyap-chetaev），$\mathbf{p}$不稳定。对于$c < 0$，用$V = \Omega_1\Omega_3$。
:::

::: lean thm:rigb-stability
:::

误差增长得有多快？在$(0, c, 0)$附近，在第一和第三个方程中令$\Omega_2 = c$。关于$\Omega_1$和$\Omega_3$的线性方程的解为$e^{\pm\sigma\lvert c\rvert t}$，其中
$$ \sigma = \sqrt{\frac{(I_3 - I_2)(I_2 - I_1)}{I_1I_3}} . $$ {#eq:rigb-rate}
对于$I = (1, 2, 3)$，这是$\sigma = 1/\sqrt3 = 0.57735$。在一圈内，时长为$2\pi/\lvert c\rvert$，误差的增长部分会乘以$e^{2\pi\sigma} \approx 38$。@fig:rigb-stability比较了三个轴。

::: figure fig:rigb-stability {fig=c8-rigb-stability width=0.8}
$\boldsymbol{\Omega}(t)$到轴的距离，取$I = (1, 2, 3)$，初始误差为$10^{-3}$。靠近中轴时，它很快沿着虚线$10^{-3}e^{\sigma t}$增长，直到变得很大。靠近另外两个轴时，它始终低于$2 \cdot 10^{-3}$。
:::

::: pitfall pit:rigb-stable-meaning (在刚体坐标系中稳定，在群中不稳定)
该定理讨论的是刚体坐标系中的$\boldsymbol{\Omega}$。它并不说明$R(t)$会保持在无误差时对应的转动附近。如果初值为$(c + \varepsilon, 0, 0)$，其中$c, \varepsilon > 0$，则刚体转得稍快，经过时间$\pi/\varepsilon$后会领先半圈。始终保持很小的，是刚体轴与固定向量$\mathbf{M}_s$之间的夹角。
:::

::: example ex:rigb-equal-moments (两个相等的转动惯量)
设$I_1 = I_2 < I_3$。第三轴稳定，可用同一个函数$2I_3E - \lvert\mathbf{M}\rvert^2$。转动$(c, 0, 0)$不稳定。由@ex:rigb-symmetric可知，从$(c, 0, \varepsilon)$出发的解满足$\Omega_1 = c\cos\kappa t$，其中$\kappa = \frac{I_3 - I_1}{I_1}\varepsilon$。对每个$\varepsilon \ne 0$，它在$t = \pi/\lvert\kappa\rvert$时到达$\Omega_1 = -c$。它离开得很慢，但确实会离开。所以最小的转动惯量不足以保证稳定：它必须小于另外两个。
:::

## 庞索的图像

庞索不用坐标描述了这种运动[@poinsot1834]。在时刻$t$，刚体的惯性椭球$\mathcal{E} = \{\mathbf{w} : \mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1\}$占据集合$R(t)\mathcal{E}$。

::: proposition prop:rigb-poinsot (椭球体在平面上滚动)
设自由刚体在$E > 0$下运动。平面
$$ \Pi = \{\mathbf{x} : \mathbf{x} \cdot \mathbf{M}_s = \sqrt{2E}\} $$ {#eq:rigb-poinsot}
固定在空间中，与$\mathbf{0}$相距$\sqrt{2E}/\lvert\mathbf{M}\rvert$。每个时刻，$R(t)\mathcal{E}$与$\Pi$恰好在一个点$\mathbf{x} = \boldsymbol{\Omega}_s/\sqrt{2E}$相切。刚体上点$\mathbf{x}$的速度为$\mathbf{0}$。因此椭球在$\Pi$上无滑动地滚动，其中心保持静止。
:::

::: proof
平面因$\mathbf{M}_s$和$E$为常数而固定。$\mathbf{x}$的物体分量为$\mathbf{w} = \boldsymbol{\Omega}/\sqrt{2E}$。我们有$\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 2E/2E = 1$，所以$\mathbf{x} \in R\mathcal{E}$，且$\mathbf{x} \cdot \mathbf{M}_s = \boldsymbol{\Omega} \cdot \mathbf{M}/\sqrt{2E} = \sqrt{2E}$，所以$\mathbf{x} \in \Pi$。

设$\mathbf{y}$是$R\mathcal{E}$上的一个具有体分量$\mathbf{v}$的点。则
$$ \mathbf{y} \cdot \mathbf{M}_s = \mathbf{v} \cdot \mathbb{I}\boldsymbol{\Omega} = \sqrt{2E}\;\mathbb{I}\mathbf{v} \cdot \mathbf{w} , \qquad 0 \le \mathbb{I}(\mathbf{v} - \mathbf{w}) \cdot (\mathbf{v} - \mathbf{w}) = 2 - 2\,\mathbb{I}\mathbf{v} \cdot \mathbf{w} . $$
所以 $\mathbf{y} \cdot \mathbf{M}_s \le \sqrt{2E}$，仅当 $\mathbf{v} = \mathbf{w}$时取等号。椭球位于 $\Pi$的一侧，并且仅在 $\mathbf{x}$处与之相交。由 @prop:rigb-velocities可知，位于 $\mathbf{x}$处的质点具有速度 $\boldsymbol{\Omega}_s \times \mathbf{x} = \mathbf{0}$。
:::

::: lean prop:rigb-poinsot
:::

接触点在椭球上描出一条曲线，即$\boldsymbol{\Omega}$除以$\sqrt{2E}$所得的极迹。它在平面上又描出另一条曲线，即赫尔极迹，如@fig:rigb-poinsot所示。除分界线外，极迹是闭合的。赫尔极迹一般不闭合，此时物体不会回到原来的位置。

::: figure fig:rigb-poinsot {fig=c8-rigb-poinsot width=0.8}
刚体$I = (1, 2, 3)$的惯性椭球在固定平面$\Pi$上滚动。圆点是接触点，向量$\mathbf{M}_s$垂直于该平面。椭球上粗的闭合曲线是极迹，平面上的曲线是赫尔极迹。
:::

::: check chk:rigb-euler-poinsot
1. 一个盒子的边长为$1$、$2$和$3$。哪个轴是不稳定的？
2. 对于$I = (1, 2, 3)$和$\lvert\mathbf{M}\rvert = 1$，求平面@eq:rigb-separatrix之间的夹角。
3. 庞索图中，椭球对应的是静止旋转吗？
:::
