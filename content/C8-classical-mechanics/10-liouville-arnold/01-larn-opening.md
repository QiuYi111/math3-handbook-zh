---
title: 对合的积分
---

一个积分消去一个维度：运动保持在某个水平集上。对于一个自由度，这已足够，因为$H$的水平集是曲线。对于$n$个自由度，相空间的维数是$2n$。似乎需要$2n - 1$个积分才能求出轨道。事实上，只要它们的泊松括号为零，$n$个就够了。

## 两个定义

本章中$(N, \omega)$是维数为$2n$的辛流形，例如$T^*Q$，且所有函数均为光滑函数。

::: definition def:larn-involution (对合)
在$N$上的光滑函数$F_1, \dots, F_n$如果满足下述条件，就是哈密顿函数$H$的**对合积分**：
$$ \{F_i, H\} = 0 \quad\text{and}\quad \{F_i, F_j\} = 0 \qquad \text{for all } i, j . $$ {#eq:larn-involution}
:::

第一个条件说明每个$F_i$都是第一积分（@prop:cano-first-integral）。第二个条件说明每个$F_i$沿每个$F_j$的流保持不变。可以取$F_1 = H$，此时第一个条件包含在第二个条件里。

::: definition def:larn-integrable (可积系统)
若$H$有$n$个对合积分$F_1, \dots, F_n$，满足$2n = \dim N$，并且使$dF_1, \dots, dF_n$线性相关的点集测度为零，则系统$(N, \omega, H)$是一个**刘维尔可积系统**。
:::

零测度意味着在每张坐标图中都是零测度，且这与坐标图无关（@prop:pou-measure-zero-invariant）。我们称一个点为正则点，如果$dF_1, \dots, dF_n$在那里是线性无关的。正则点构成一个开集，根据定义，这个集合是稠密的。在正则点处，$n$是关于泊松括号的线性无关函数的最大个数，正如我们在@prop:larn-lagrangian中将看到的那样。因此，该定义要求尽可能多的函数。

::: pitfall pit:larn-integrable (定义没有要求什么)
- 它并不要求积分在各处都相互独立。在单摆的平衡点$dH = 0$处，这些积分就不相互独立，而单摆是可积的。
- 独立函数并不足够。坐标$q^1$和$p_1$是独立的，但$\{q^1, p_1\} = 1$。
- 在具有$dH \ne 0$的点附近，总是存在标准坐标，使得$p_1 = H$成立，且$p_1, \dots, p_n$是正则的[@arnold1989, §43]。该定义要求函数在整个$N$上定义。这是整个系统的性质。
:::

## 例子

::: example ex:larn-one-degree (一个自由度)
设$n = 1$和$F_1 = H$。若$H$的临界点测度为零，则该系统可积。对于$H = \frac12p^2 - \cos q$，其临界点为$(\pi m, 0)$，具有$m \in \mathbb{Z}$，因此单摆是可积的。
:::

::: example ex:larn-free (自由粒子)
在$T^*\mathbb{R}^n$上设$H = \lvert p \rvert^2/(2m)$和$F_i = p_i$。所有括号为零，且$dp_1, \dots, dp_n$处处线性无关。等值集$p = \text{const}$是$\mathbb{R}^n$的副本。它们不紧致，且除静止外没有运动会返回。
:::

::: example ex:larn-oscillators (振子)
在$\mathbb{R}^{2n}$上令
$$ H = \sum_{i = 1}^nF_i , \qquad F_i = \tfrac12\bigl( p_i^2 + \nu_i^2(q^i)^2 \bigr) , \qquad \nu_i > 0 . $$ {#eq:larn-oscillators}
每个$F_i$只依赖于它自己的那一对$(q^i, p_i)$，所以所有括号都为零。微分恰好只在某个对$(q^i, p_i)$为$(0, 0)$的地方线性相关。这些是有限多个维数为$2n - 2$的线性子空间之并，其测度为零。在简正坐标（@thm:sosc-normal-modes）下，任意关于非退化极小值的微振动系统，在线性化后都具有这种形式。
:::

::: example ex:larn-central (中心场)
质量为$m$的质点位于平面中，势能为$U(r)$，$r > 0$，它具有积分$H$和$M = q^1p_2 - q^2p_1$。在极坐标下
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad M = p_\theta . $$ {#eq:larn-central}
由于$\theta$不出现在$H$中，故$\{M, H\} = 0$。因为$dM = dp_\theta$，微分恰好同时在$\partial H/\partial p_r = 0$和$\partial H/\partial r = 0$时线性相关，即取值为$M$时，$p_r = 0$和$U_{\mathrm{eff}}'(r) = 0$。这些是圆轨道的状态，以及满足$U' = 0$的静止状态。集合$p_r = 0$的测度为零，因此该系统是可积的。在空间中，由@prop:cano-angular-brackets可知，$H$、$\lvert\mathbf{M}\rvert^2$和$M_3$两两泊松括号为零。
:::

::: example ex:larn-top (对称陀螺)
重对称陀螺@def:rigb-heavy-top的位形空间是$SO(3)$，因此$n = 3$。它的积分是$H$：沿刚体轴的角动量分量$M_3$，以及沿竖直方向的角动量分量$M_z$（@prop:rigb-top-integrals）。它们两两泊松括号为零，且在零测集外相互独立。你将在@exr:larn-top中证明这一点。在稳态进动处，以及在“睡陀螺”@prop:rigb-sleeping-top处，它们线性相关。自由刚体也是可积的（@prop:rigb-integrals）。若其主转动惯量（@def:rigb-principal-moments）不全相等，则取$H$、$\lvert\mathbf{M}\rvert^2$和$M_z$；若全相等，则取$H$、$M_3$和$M_z$。
:::

双摆呢？对于$n = 2$，除$H$外我们还需要一个积分。能量较低时，它的运动接近两个振子的运动。能量较高时，@fig:lagm-chaos的轨迹显示出运动以指数速度分离，而我们将看到本章中环面上的运动都不会如此。这是数值证据，并非证明。对于接近某个可积极限情形的参数，Dullin 用 Melnikov 方法证明了双摆是混沌的[@dullin1994]。我们不使用这个结果。

::: check chk:larn-opening
1. 设$n = 2$和$H = \frac12(p_1^2 + p_2^2) + U(q^1)$。求两个对合的积分。它们在什么条件下于零测集外相互独立？
2. $q^1 + p_2$和$q^2 + p_1$在$\mathbb{R}^4$上是否对合？
3. 在@ex:larn-oscillators中，用$H, F_2, \dots, F_n$代替$F_1, \dots, F_n$。它们在哪里线性相关？
:::
