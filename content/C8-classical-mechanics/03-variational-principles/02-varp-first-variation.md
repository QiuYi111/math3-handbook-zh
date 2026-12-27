---
title: 变化
---

一个函数在$\mathbb{R}^n$上有方向导数。泛函的自变量是一条曲线，方向则是沿该曲线的向量场。本节计算导数 [@arnold1989, §12]、[@gelfandfomin1963, Chapter 1]。

## 泛函

::: definition def:varp-functional (拉格朗日量的泛函)
设$W \subseteq \mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$为开集。设$L(q, v, t)$是在$W$上的连续函数，其偏导数$L_{q^i}$和$L_{v^i}$均连续。对于一条$C^1$曲线$q \colon [a, b] \to \mathbb{R}^n$，若对所有$t$都有$(q(t), q'(t), t) \in W$，则
$$ S(q) = \int_a^b L(q(t), q'(t), t) \, dt . $$ {#eq:varp-functional}
我们称$S$为拉格朗日函数$L$，并将这些曲线称为可容许曲线。
:::

::: lean def:varp-functional
:::

我们记$L_q = (L_{q^1}, \dots, L_{q^n})$、$L_v = (L_{v^1}, \dots, L_{v^n})$和$L_q \cdot h = \sum_i L_{q^i} h^i$。如第二章一样，$q$和$v$是$L$的独立变量。我们先求偏导数，再代入$v = q'(t)$。

集合$W$很重要。对于平面上的曲线长度，$L = \lvert v \rvert$。该函数在$v = 0$处不可微，所以$W$是集合$v \ne 0$，可容许曲线就是正则曲线。对于下滑时间，$W$还需要$y > 0$，所以珠子的起点在集合之外。这个点必须单独处理。

::: definition def:varp-variation (端点固定的变分)
设$q \colon [a, b] \to \mathbb{R}^n$为一条$C^1$曲线。$q$的变分是一族曲线$q_s$，对于$\lvert s \rvert < \varepsilon$，满足$q_0 = q$，其中$Q(s, t) = q_s(t)$具有连续的偏导数$\partial_s Q$、$\partial_t Q$和$\partial_s\partial_t Q$。其变分场为$h(t) = \partial_s Q(0, t)$。若对所有$s$都有$q_s(a) = q(a)$和$q_s(b) = q(b)$，则称为**具有固定端点的变分**。则$h(a) = h(b) = 0$。
:::

::: lean def:varp-variation
:::

在@fig:varp-variation中，变分的曲线共享两个端点。

::: figure fig:varp-variation {fig=c8-varp-variation width=0.75}
一条曲线$q$（粗线）和一个固定端点的变分$q_s$。箭头表示变分场$h$，在端点处为零。
:::

对每个满足$h(a) = h(b) = 0$的$C^1$场$h$，族$q_s = q + sh$都是这样的变分，其变分场为$h$。对一般的族，由@lem:li-differentiate-under可得
$$ \partial_s Q(s, t) = \partial_s Q(s, a) + \int_a^t \partial_s\partial_\tau Q(s, \tau) \, d\tau , $$ {#eq:varp-mixed}
所以$h$是$C^1$的，且$h'(t) = \partial_s\partial_t Q(0, t)$。

## 第一变分

::: theorem thm:varp-first-variation (首次变分)
设$q_s$是具有变分场$h$的可容许曲线$q$的变分，端点不一定固定。对于小的$\lvert s \rvert$，曲线$q_s$都是可容许的，$S(q_s)$在$s = 0$处可微，其导数为
$$ \delta S(q)[h] = \int_a^b \big( L_q \cdot h + L_v \cdot h' \big) \, dt , $$ {#eq:varp-first-variation}
其中$L_q$和$L_v$在$(q(t), q'(t), t)$处取值。若$t \mapsto L_v(q(t), q'(t), t)$是$C^1$的，则
$$ \delta S(q)[h] = \int_a^b \Big( L_q - \frac{d}{dt} L_v \Big) \cdot h \, dt + \big[ L_v \cdot h \big]_a^b . $$ {#eq:varp-first-variation-parts}
:::

::: proof
点集$(q(t), q'(t), t)$（$a \le t \le b$）在开集$W$中是紧致的。由于$Q$和$\partial_t Q$连续，且在$[-\varepsilon/2, \varepsilon/2] \times [a, b]$上一致连续，存在$\varepsilon_1 > 0$，使得对$\lvert s \rvert < \varepsilon_1$有$(q_s(t), q_s'(t), t) \in W$。在该区域上，函数$\varphi(s, t) = L(q_s(t), q_s'(t), t)$连续。由链式法则，它有连续的偏导数
$$ \partial_s \varphi = L_q \cdot \partial_s Q + L_v \cdot \partial_s\partial_t Q . $$
把$t = a + (b - a)\tau$代入，并在$0 \le \tau \le 1$上使用@lem:li-differentiate-under。因此$S(q_s)$可导，其导数为$\int_a^b \partial_s\varphi \, dt$。在$s = 0$处有$\partial_s Q = h$和$\partial_s\partial_t Q = h'$，即@eq:varp-first-variation。当$L_v$沿$q$变化时为$C^1$，对$L_v \cdot h'$分部积分（@thm:integration-by-parts）。
:::

::: lean thm:varp-first-variation
:::

导数只依赖于该族的$h$。它是$h$的线性函数，我们称其为$S$在$q$处的首次变分。

::: definition def:varp-stationary (驻定曲线)
若对每个满足$h(a) = h(b) = 0$的$C^1$场$h$都有$\delta S(q)[h] = 0$，则称可容许曲线$q$是$S$的**驻定曲线**。等价地，对每个端点固定的变分，$S(q_s)$在$s = 0$处的导数为$0$。
:::

::: lean def:varp-stationary
:::

较早的名称是极值曲线。若在端点与$q$相同的所有可容许曲线中，$S(q)$是$S$的最小值，则$S(q_s)$在$s = 0$处取得最小值，且$q$是驻定的。反之不成立，如@sec:varp-hamilton所示。

::: example ex:varp-not-stationary (不是驻定的直线路径)
设$S(q) = \frac12\int_0^1 (q'^2 - q^2) \, dt$，$q(t) = t$，$h(t) = t(1 - t)$。由@eq:varp-first-variation，$\delta S(q)[h] = \int_0^1 (h' - th) \, dt = -\frac1{12}$。所以$q$不是驻定的。全部写出即
$$ S(q + sh) = \tfrac13 - \tfrac1{12} s + \tfrac{3}{20} s^2 , $$
在$s = \frac{5}{18}$处取得最小值$\frac13 - \frac{5}{432} = 0.321759$。端点相同的驻定曲线是$\sin t/\sin 1$（@sec:varp-hamilton），其值为$\frac12\cot 1 = 0.321046$。
:::

::: pitfall pit:varp-regular (速度为零的点处的长度)
设$q$为平面上的一条常数曲线，设$q_s = q + sh$满足$h \ne 0$和$h(a) = h(b) = 0$。曲线$q_s$的长度为$\lvert s \rvert \int_a^b \lvert h' \rvert \, dt$。它在$s = 0$处不可导，尽管$q$具有最短长度。公式@eq:varp-first-variation需要沿整条曲线进行$v \ne 0$。
:::

## 基本引理

一条平稳曲线在许多场 $h$ 中给出 $\int (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$。下一个引理消除了积分。

::: lemma lem:varp-fundamental (基本引理)
设$f \colon [a, b] \to \mathbb{R}^n$连续，对每个在$a$及$b$附近消失的光滑函数$h \colon [a, b] \to \mathbb{R}^n$，有$\int_a^b f \cdot h \, dt = 0$，则$f = 0$。
:::

::: lean lem:varp-fundamental
:::

想法是选择$h$作为某一点附近的脉冲函数，如@fig:varp-bump所示。

::: figure fig:varp-bump {fig=c8-varp-bump width=0.7}
基本引理的证明。在满足$f(t_0) > 0$的点$t_0$附近，函数$f$始终大于$\frac12 f(t_0)$。一个位于该处的光滑隆起函数$\beta$使$\int f\beta \, dt$为正。
:::

这个隆起函数的证明见@exr:varp-fundamental。该引理只需要光滑的$h$。因此，若$L_v$沿$q$是$C^1$的，且对所有端点附近为零的光滑场有$\delta S(q)[h] = 0$，则曲线已经是驻定的。

::: check chk:varp-first-variation
1. 求 $\delta S(q)[h]$ 在 $S(q) = \int_0^1 q'^2 \, dt$ 关于 $q(t) = t$ 的值，并证明 $q$ 为极值点。
2. 证明$S(q) = \int_0^1 q \, dt$不存在驻曲线。
3. 证明每条$C^1$曲线对$S(q) = \int_a^b q\,q' \, dt$都是驻点，有两种方法。
:::
