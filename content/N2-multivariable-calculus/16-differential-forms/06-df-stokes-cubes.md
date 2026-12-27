---
title: 立方体上的斯托克斯定理
---

要积分一个$k$形式，我们需要一个带有方向的$k$维集合。最简单的这类集合是立方体$[0, 1]^k$的像。

## 立方体及其积分

::: definition def:singular-cube (奇异立方体)
设$k \ge 1$。$U$中的$k$维**奇异立方体**（简称奇异$k$-立方体）是光滑映射$c \colon [0, 1]^k \to U$。“光滑”是指$c$可以延拓为包含$[0, 1]^k$的某个开集上的光滑映射。奇异$0$-立方体就是$U$中的一个点。**立方体链**是若干奇异$k$-立方体以整数为系数的形式和$m_1 c_1 + \dots + m_r c_r$。
:::

::: lean def:singular-cube
:::

“奇异”是指$c$不必是一一的：像可以是曲线，也可以是点。$[0, 1]$上的曲线是奇异1-立方体，单位正方形上的曲面片是奇异2-立方体。$[0, 1]^k$上的恒等映射$I^k$是$\mathbb{R}^k$中的奇异$k$-立方体。

::: definition def:integral-form-cube (一个形式在立方体上的积分)
设$k \ge 1$，设$\omega$是$U$上的连续$k$-形式，设$c$是$U$中的奇异$k$-立方体。拉回$c^{*} \omega$是$[0, 1]^k$上的$k$次形式，$\omega$在$c$上的积分是
$$ \int_c \omega = \int_{[0, 1]^k} c^{*} \omega , $$ {#eq:df-integral-cube}
右边如@eq:df-integral-top所示。对于奇异0-立方体，即一个点$\mathbf{p}$，以及函数$f$，积分就是$f(\mathbf{p})$。在链上，$\int_{m_1 c_1 + \dots + m_r c_r} \omega = m_1 \int_{c_1} \omega + \dots + m_r \int_{c_r} \omega$。
:::

::: lean def:integral-form-cube
:::

当$k = 1$时，这是向量场@eq:df-line-integral沿曲线$c$的线积分。当$k = 2$在$\mathbb{R}^3$中时，令$\omega$为$\mathbf{F}$的通量形式。由@eq:df-pullback-value和@eq:df-two-form-flux，有$c^{*} \omega = \mathbf{F}(c) \cdot (c_u \times c_v) \, du \wedge dv$。所以$\int_c \omega$是向量场$\mathbf{F}$穿过曲面$c$的通量，法向量为$c_u \times c_v$，如@def:flux-integral所示。

## 边界

立方体的边界是一个低一维的立方体链。对于$1 \le i \le k$和$\alpha \in \{0, 1\}$，$c$的面$(i, \alpha)$是奇异$(k - 1)$-立方体
$$ c_{(i, \alpha)}(t_1, \dots, t_{k-1}) = c(t_1, \dots, t_{i-1}, \alpha, t_i, \dots, t_{k-1}) , $$ {#eq:df-face}
其中位置$i$处填入$\alpha$。$c$的边界是链
$$ \partial c = \sum_{i=1}^{k} \sum_{\alpha = 0, 1} (-1)^{i + \alpha} \, c_{(i, \alpha)} . $$ {#eq:df-cube-boundary}
对于1-立方体，$\partial c = c(1) - c(0)$，即终点减起点。对于正方形$I^2$，带符号的四个面就是四条边，按逆时针方向走（@fig:df-cube-boundary）。

::: figure fig:df-cube-boundary {fig=n2-cube-boundary width=0.6}
单位正方形$I^2$及其四个面。面$(i, \alpha)$把坐标$t_i$固定在$\alpha$，沿另一个坐标的方向延伸，并带符号$(-1)^{i + \alpha}$。加上符号后，底边和右边沿正方向，顶边和左边沿反方向，所以边界按逆时针方向走。
:::

## 定理

::: theorem thm:stokes-cube (立方体上的斯托克斯定理) {lean="none: the statement uses the boundary of a singular cube, which this library has not defined yet"}
设$k \ge 1$，设$\omega$是$U$上的$C^1$类$(k - 1)$次微分形式，设$c$是$U$中的奇异$k$-立方体。则
$$ \int_c d\omega = \int_{\partial c} \omega . $$ {#eq:df-stokes-cube}
:::

::: proof
首先令$c = I^k$，即$\mathbb{R}^k$中的单位立方体。$\mathbb{R}^k$上的$(k - 1)$次形式是若干项之和$f \, dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$，其中“帽子”表示省去因子$dx_i$。式@eq:df-stokes-cube的两边关于$\omega$都是线性的，所以取$\omega$为其中一项。在$d\omega = \sum_j f_{x_j} \, dx_j \wedge dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$中只有$j = i$这一项保留下来，把$dx_i$移到第$i$个位置要越过$i - 1$个因子。由富比尼定理（@thm:fubini-box），先对$x_i$积分，再用微积分基本定理（@thm:ftc-second），得到
$$ \int_{I^k} d\omega = (-1)^{i-1} \int_{[0, 1]^k} f_{x_i} = (-1)^{i-1} \int_{[0, 1]^{k-1}} \big( f(\dots, 1, \dots) - f(\dots, 0, \dots) \big) , $$
其中$f(\dots, \alpha, \dots)$在位置$i$处取值为$\alpha$，在其他位置取值为$t_1, \dots, t_{k-1}$。现在考虑边界。在面$(j, \alpha)$上，坐标$x_j$是常数$\alpha$，所以$dx_j$的拉回为0。当$j \ne i$时，形式$\omega$含有$dx_j$，它拉到该面上为0。当$j = i$时，该面把$x_1, \dots, \widehat{x_i}, \dots, x_k$映到$t_1, \dots, t_{k-1}$，$\omega$的拉回是$f(\dots, \alpha, \dots) \, dt_1 \wedge \dots \wedge dt_{k-1}$。对$\alpha = 1$取符号$(-1)^{i+1}$，对$\alpha = 0$取符号$(-1)^i$，则
$$ \int_{\partial I^k} \omega = (-1)^{i+1} \int_{[0, 1]^{k-1}} f(\dots, 1, \dots) + (-1)^{i} \int_{[0, 1]^{k-1}} f(\dots, 0, \dots) , $$
这就是同一个数。

现在设$c$是奇异$k$-立方体。由@thm:pullback-commutes-d和第一步，
$$ \int_c d\omega = \int_{I^k} c^{*}(d\omega) = \int_{I^k} d(c^{*} \omega) = \int_{\partial I^k} c^{*} \omega . $$
$c$的面$(i, \alpha)$是$c \circ I^k_{(i, \alpha)}$，故$\int_{I^k_{(i, \alpha)}} c^{*} \omega = \int_{[0, 1]^{k-1}} (c \circ I^k_{(i, \alpha)})^{*} \omega = \int_{c_{(i, \alpha)}} \omega$。按符号对各面求和，得到$\int_{\partial c} \omega$。
:::

## 四个定理的统一

该定理包含了@eq:df-four-theorems中关于立方体的四个定理，如@fig:df-stokes-unified所示。

- 当$k = 1$时，对0-形式$f$和曲线$c$，定理就是$\int_c df = f(c(1)) - f(c(0))$，即梯度定理。
- 当$k = 2$在$\mathbb{R}^2$中且$\omega = P \, dx + Q \, dy$时，有$d\omega = (Q_x - P_y) \, dx \wedge dy$。若$c$是到$D = c([0, 1]^2)$上的微分同胚，且$\det Dc > 0$，则@eq:df-cov-forms把左边化为$\iint_D (Q_x - P_y) \, dA$，右边是绕$\partial D$逆时针的线积分。这就是$D$上的格林定理。
- 当$k = 2$在$\mathbb{R}^3$中，取$\mathbf{F}$的功形式$\omega$时，$d\omega$是$\operatorname{curl} \mathbf{F}$的通量形式，该定理就是单位正方形上的曲面片$c$的斯托克斯定理（@thm:stokes-patch）。
- 对于$k = 3$，立方体$c(\mathbf{t}) = (a_1 + (b_1 - a_1) t_1, \ a_2 + (b_2 - a_2) t_2, \ a_3 + (b_3 - a_3) t_3)$和$\omega$形式的$\mathbf{F}$，$d\omega = \operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$。面$(1, 0)$位于平面$x = a_1$内，其法向量$c_{t_2} \times c_{t_3}$沿$+\mathbf{e}_1$方向，符号为$-1$。因此它采用向外法向量$-\mathbf{e}_1$，其他五个面也是如此。这是立方体的高斯定理（@thm:gauss-box）。

::: check chk:df-stokes-cube
1. 对$c = I^2$和$\omega = x \, dy$检验@thm:stokes-cube：计算两边。
2. 一个奇异3-立方体有多少个面？写出面$(1, 0)$、$(2, 1)$和$(3, 1)$的符号。
:::
