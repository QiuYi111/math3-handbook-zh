---
title: 共振与混沌
---

KAM定理讨论的是存活的环面。这里我们来看环面破裂的地方。在每个共振附近，系统看起来像一个单摆，而单摆则说明了破坏有多大。

## 共振如同摆动

设 $\langle z, \nu(I_*)\rangle = 0$，其中向量 $z \in \mathbb{Z}^n$，$z \ne 0$。在 $I_*$ 附近，角度 $\psi = \langle z, \varphi\rangle$ 的变化很慢。其他角度组合的变化很快。平均后，$H_1$ 中只有依赖于 $\psi$ 的项保留下来。我们保留其中最大的一项。

::: proposition prop:kam-resonance-pendulum (接近共振)
设$\langle z, \nu(I_*)\rangle = 0$，设$c \ne 0$，并设
$$ \bar H(\varphi, I) = H_0(I) + \varepsilon c\cos\langle z, \varphi\rangle , \qquad a = \Bigl\langle z, \frac{\partial^2H_0}{\partial I^2}(I_*)z\Bigr\rangle \ne 0 . $$ {#eq:kam-resonant}

1. 直线$I = I_* + Jz$是不变的。在其上，$\psi = \langle z, \varphi\rangle$和$J$满足哈密顿方程，对应的函数为
$$ \mathcal{K}(\psi, J) = H_0(I_* + Jz) + \varepsilon c\cos\psi = H_0(I_*) + \tfrac12aJ^2 + \varepsilon c\cos\psi + O(J^3) . $$ {#eq:kam-pendulum}

2. 对于小的 $\varepsilon > 0$，点 $J = 0$，$\cos\psi = -\operatorname{sign}(ac)$ 是一个中心。围绕它的微小振动具有频率 $\sqrt{\varepsilon\lvert ac\rvert}$。
3. 对于小的 $\varepsilon > 0$，经过鞍点的分界线包围了中心，其在 $J$ 方向上的最大宽度是
$$ 4\sqrt{\varepsilon\Bigl\lvert\frac ca\Bigr\rvert} + O(\varepsilon) . $$ {#eq:kam-width}
:::

::: lean prop:kam-resonance-pendulum
:::

你将在@exr:kam-resonance-pendulum中证明这一点。宽度的数量级为$\sqrt\varepsilon$，而扰动的大小为$\varepsilon$。因此，共振会破坏厚度远大于 @eq:kam-trivial 所预期厚度的薄层中的环面。该层内的运动很慢：其周期的数量级为$1/\sqrt\varepsilon$。

对于一个解析函数$H_1$，其系数$c = c_z$随$\lvert z\rvert$呈指数衰减。因此，高共振层很薄，它们的总体尺寸很小。这与@thm:kam-kam中的主张2一致。

::: example ex:kam-rotor-resonances (转子的岛)
@eq:kam-rotor-hamiltonian 中的踢动具有傅里叶级数 $\sum_m\delta(t - m) = 1 + 2\sum_{m \ge 1}\cos 2\pi mt$。因此
$$ H = \frac{p^2}2 + K\sum_{m \in \mathbb{Z}}\cos(q - 2\pi mt) . $$ {#eq:kam-rotor-fourier}
每一项都是在$p = 2\pi m$处的共振，其中$a = 1$，$\varepsilon c = K$。该命题预测宽度为$4\sqrt K$。我们在直线 $q = \pi$ 上测量主岛：

| $K$ | 0.1 | 0.3 | 0.5 | 0.7 |
| --- | --- | --- | --- | --- |
| 由轨道得到的宽度 | 1.25 | 2.13 | 2.69 | 约 3 |
| $4\sqrt K$ | 1.26 | 2.19 | 2.83 | 3.35 |

该公式适用于较小的 $K$。对于较大的 $K$，混沌层会吞噬岛屿的边缘。
:::

@fig:kam-islands将轨道与单摆进行比较。

::: figure fig:kam-islands {fig=c8-kam-islands width=0.95}
踢动转子的主岛。（a）轨道$K = 0.3$，以及摆的分界线（加粗）在$p = 0$和$p = 2\pi$处。（b）沿直线$q = \pi$，由轨道得到的宽度（点）与预测值 $4\sqrt K$（加粗）。虚线标出相邻共振间的距离$2\pi$。
:::

## 重叠

奇里科夫问，各个单摆何时不再相互独立 [@chirikov1979]。转子的共振之间的距离为$2\pi$。在单摆图像中，当它们的岛相接触时，
$$ 4\sqrt K = 2\pi , \qquad K = \frac{\pi^2}4 \approx 2.47 . $$ {#eq:kam-chirikov}
超过这个值，轨道就能从一个共振进入下一个共振。这是一条规则，不是定理。真实值接近$0.97$，所以这条规则对有序性的估计过于乐观。它忽略了主共振之间的共振（例如在$p = \pi$处的共振），也忽略了分界线处的混沌层。它的长处是能快速给出估计，而其他方法做不到。

## 光滑势中的混沌

真实的系统会像转子一样运动吗？埃农和海勒斯用模型
$$ H = \tfrac12(p_1^2 + p_2^2 + x^2 + y^2) + x^2y - \tfrac13y^3 $$ {#eq:kam-henon-heiles}
他们寻找第二个积分@henon1964。他们画出轨道穿过平面$x = 0$的点。在能量$1/12$时，这些点似乎落在曲线上，仿佛有第二个积分。在能量$1/8$时，有曲线，也有一块区域，某个轨道的点在其中散乱分布。在能量$1/6$时（这是有界运动的最大能量），几乎所有的点都散乱分布。能量相当于$\varepsilon$，因为当$x$和$y$较小时，三次项很小。根据@prop:kam-section-area，每幅图都属于一个保持面积的映射，所以这些图像看起来像转子的图像。@fig:lagm-chaos的双摆是另一个例子。

## 高维中的间隙

能量面的维数是$2n - 1$，不变环面的维数是$n$。当$n = 2$时，它们分别是$3$和$2$。因此，环面把能量面分成两部分，位于两个环面之间的轨道永远不能离开。在这种情况下，如果$H$在每个能量面上都满足非退化条件，KAM 定理就保证所有初始点的稳定性，包括间隙中的点。

当$n \ge 3$时，维数分别是$5$和$3$，或更多。维数为$3$的环面不能把维数为$5$的空间分成两部分，正如曲线不能把$\mathbb{R}^3$分成两部分。这些间隙构成一个连通网络。阿诺德举出了一个系统的例子：轨道在网络中运动，因此即使扰动很小，其作用量的改变也达到一个固定值@arnold1964。这种运动称为阿诺德扩散。它是否出现在典型系统中，是一个难题。

::: check chk:kam-resonances
1. 求 $z$、$a$，以及 $H_0 = \frac12(I_1^2 + I_2^2)$ 和 $\varepsilon H_1 = \varepsilon\cos(\varphi_1 - \varphi_2)$ 的层宽。动作朝哪个方向移动？
2. 奇里科夫关于$H = \frac12p^2 + \varepsilon\cos q + \varepsilon\cos(q - t)$的法则：在$\varepsilon$取何值时，各个岛相接触？
3. 为什么尽管@eq:kam-nondegenerate成立，$a$仍可以取$0$？
:::
