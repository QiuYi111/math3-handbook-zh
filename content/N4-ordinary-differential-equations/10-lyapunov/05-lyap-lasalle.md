---
title: 拉萨尔不变性原理
---

对于阻尼摆$x_1' = x_2$，$x_2' = -\sin x_1 - b x_2$，能量满足$\dot E = -b x_2^2$，它在整个$x_1$轴上为零，因此@thm:lyap-asymptotic不适用。在@fig:lyap-opening中，能量仍然下降，只是当解穿过$x_1$轴时，图象会出现平坦的一段。解不可能停留在该轴上，因为除平衡点外，向量场都会穿过该轴。因此能量不断下降，解趋于$\mathbf{0}$。拉萨尔不变性原理把这个论证变成了一个定理：解趋于集合$\dot V = 0$中这样一部分，整个轨线都能留在其中。

## 解的极限点

设点$\boldsymbol{\xi} \in W$的解对所有$t \ge 0$都存在。如果存在趋近于无穷的时间$t_k \to \infty$，使得$\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$，则称点$\mathbf{q}$为该解的极限点。我们用$\omega(\boldsymbol{\xi})$表示这些点组成的集合。第12章称它为$\omega$-极限集，并在平面中研究它。这里我们只需它的四条性质。

::: lemma lem:lyap-limit-set (有界解的极限点)
设$\boldsymbol{\xi} \in W$，并假设$\varphi_t(\boldsymbol{\xi})$对所有$t \ge 0$都存在，且都落在紧集$K \subseteq W$中。则$\omega(\boldsymbol{\xi})$非空、紧致，且包含在$K$中。它是不变集，其中每一点的解对所有$t \in \mathbb{R}$都存在。当$t \to \infty$时，$\varphi_t(\boldsymbol{\xi})$到$\omega(\boldsymbol{\xi})$的距离趋于$0$。
:::

::: proof
$\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$。序列 $\mathbf{x}(k)$、$k = 1, 2, \dots$位于 $K$中，因此存在一个子列收敛于 $K$中的某一点，且该点属于 $\omega(\boldsymbol{\xi})$。$\omega(\boldsymbol{\xi})$中的每一个点都是 $K$中某些点的极限，所以 $\omega(\boldsymbol{\xi}) \subseteq K$。

这个集合是闭集。令$\mathbf{q}_j \in \omega(\boldsymbol{\xi})$趋近于$\mathbf{q}$。对每个$j$，选取一个时间$s_j > j$，使得$\lVert \mathbf{x}(s_j) - \mathbf{q}_j \rVert < 1/j$成立。则$\mathbf{x}(s_j) \to \mathbf{q}$，因此$\mathbf{q} \in \omega(\boldsymbol{\xi})$。紧集$K$的闭子集是紧集。

这个集合是不变的。设$\mathbf{q} \in \omega(\boldsymbol{\xi})$与$\mathbf{x}(t_k) \to \mathbf{q}$，且设$s$在通过$\mathbf{q}$的最大解的区间$J(\mathbf{q})$内。流的定义域是开集，且在该定义域上连续（@prop:dep-flow-continuous）。因此，对于大的$k$，点$\varphi_s(\mathbf{x}(t_k))$是有定义的，并趋近于$\varphi_s(\mathbf{q})$。由流的性质（@thm:exu-flow），得$\varphi_s(\mathbf{x}(t_k)) = \mathbf{x}(s + t_k)$和$s + t_k \to \infty$。所以$\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi}) \subseteq K$成立。通过$\mathbf{q}$的解在整个$J(\mathbf{q})$上始终位于紧集$K$内，而@thm:exu-blowup给出$J(\mathbf{q}) = \mathbb{R}$。

该距离趋于$0$。若不然，则存在$\varepsilon > 0$和时间$t_k \to \infty$，使得$\mathbf{x}(t_k)$与$\omega(\boldsymbol{\xi})$的距离至少为$\varepsilon$。$\mathbf{x}(t_k)$的一个子列收敛，其极限属于$\omega(\boldsymbol{\xi})$，且到它的距离至少为$\varepsilon$。这与假设矛盾。
:::

## 不变性原理

不变集的并仍是不变集。因此，每个集合$E \subseteq W$包含一个最大的不变子集：即$E$的所有不变子集的并。它可能是空集。

::: theorem thm:lyap-lasalle (拉萨尔不变性原理)
设$V \colon U \to \mathbb{R}$在开集$U \subseteq W$上属于类$C^1$，设$\Omega \subseteq U$紧致且正不变，并对所有$\mathbf{x} \in \Omega$有$\dot V(\mathbf{x}) \le 0$。设$E = \{ \mathbf{x} \in \Omega : \dot V(\mathbf{x}) = 0 \}$，令$M$为$E$的最大不变子集。则对每个$\boldsymbol{\xi} \in \Omega$，当$t \to \infty$时，$\varphi_t(\boldsymbol{\xi})$到$M$的距离趋于$0$。
:::

::: proof
计划：$V$在极限点上为常数，因此其导数在那里为零，且极限点构成一个不变集。

设 $\boldsymbol{\xi} \in \Omega$ 和 $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$。解保持在紧集 $\Omega$内，因此由 @thm:exu-blowup可知，它对所有 $t \ge 0$均存在。由 @eq:lyap-chain 和 $\dot V \le 0$ 在 $\Omega$ 上可知，函数 $v(t) = V(\mathbf{x}(t))$ 不增。它在 $\Omega$ 上的下界为 $V$ 的最小值，因此趋于极限 $L$。

设 $\mathbf{q} \in \omega(\boldsymbol{\xi})$，且 $\mathbf{x}(t_k) \to \mathbf{q}$。因为 $\Omega$ 是闭集，所以 $\mathbf{q} \in \Omega$；由连续性，$V(\mathbf{q}) = \lim v(t_k) = L$。因此在 $\omega(\boldsymbol{\xi})$ 上有 $V = L$。由 @lem:lyap-limit-set，对所有 $s$ 有 $\varphi_s(\mathbf{q}) \in \omega(\boldsymbol{\xi})$，所以对所有 $s$ 有 $V(\varphi_s(\mathbf{q})) = L$。由 @eq:lyap-chain，该常数在 $s = 0$ 处的导数为 $\dot V(\mathbf{q}) = 0$，所以 $\mathbf{q} \in E$。因此 $\omega(\boldsymbol{\xi})$ 是 $E$ 的不变子集，且 $\omega(\boldsymbol{\xi}) \subseteq M$。由 @lem:lyap-limit-set，$\mathbf{x}(t)$ 到 $\omega(\boldsymbol{\xi})$ 的距离趋于 $0$，到更大的集合 $M$ 的距离也如此。
:::

该定理不要求 $V$ 有任何符号，且 $V$ 不一定在任何地方取得最小值。集合 $\Omega$ 常常是一个子水平集 $\{ V \le c \}$；当它为紧集时，根据 @prop:lyap-sublevel 证明的第一部分，它是正不变的。讨论稳定性时，我们采用该定理的这种形式。

::: corollary cor:lyap-lasalle-asymptotic (没有严格函数的渐近稳定性)
设$\mathbf{p}$为一个平衡点，设$V \colon U \to \mathbb{R}$为在$\mathbf{p}$处的李雅普诺夫函数。假设除$\{ \mathbf{p} \}$之外，没有其他轨道位于集合$Z = \{ \mathbf{x} \in U : \dot V(\mathbf{x}) = 0 \}$中。则$\mathbf{p}$是渐近稳定的。
:::

::: proof
由 @thm:lyap-stability 可知点 $\mathbf{p}$ 是稳定的。选取满足 $\overline{B}_\varepsilon \subseteq U$ 的 $\varepsilon > 0$，令 $m > 0$ 为 $V$ 在球面 $S_\varepsilon$ 上的最小值，并固定 $c \in (0, m)$。令 $\Omega = \{ \mathbf{x} \in \overline{B}_\varepsilon : V(\mathbf{x}) \le c \}$，它是紧集。从 $\Omega$ 出发的解不能到达 $S_\varepsilon$：若首次到达 $S_\varepsilon$ 上的时刻，它将如 @thm:lyap-stability 的证明中那样满足 $V \le c < m$。因此它以 $V \le c$ 留在 $B_\varepsilon$ 中，且 $\Omega$ 是正向不变的。$Z \cap \Omega$ 的每个不变子集与其每一点一起包含该点的整个轨道，故它是 $\emptyset$ 或 $\{ \mathbf{p} \}$。由 @thm:lyap-lasalle，从 $\Omega$ 出发的每个解都趋于 $\mathbf{p}$。集合 $\Omega$ 包含开集 $\{ \mathbf{x} \in B_\varepsilon : V(\mathbf{x}) < c \}$，后者包含 $\mathbf{p}$，从而包含一个球 $B_\eta$。
:::

## 例子

::: example ex:lyap-damped-pendulum (阻尼摆)
设 $b > 0$，在 $U = \{ \mathbf{x} : |x_1| < \pi \}$ 上取 $x_1' = x_2$、$x_2' = -\sin x_1 - b x_2$。能量 $E = \frac12 x_2^2 + 1 - \cos x_1$ 是 $\mathbf{0}$ 处关于 $U$ 的李雅普诺夫函数，且 $\dot E = -b x_2^2$。因此 $Z$ 是线段 $x_2 = 0$，满足 $|x_1| < \pi$。在 $Z$ 中的轨道上，对所有 $t$ 有 $x_2 = 0$，所以 $x_2' = -\sin x_1 = 0$ 且 $x_1 = 0$。因此 $Z$ 中唯一的轨道是平衡点，由 @cor:lyap-lasalle-asymptotic 可知 $\mathbf{0}$ 是渐近稳定的。

该定理还给出了吸引域中的一个区域。对于 $c < 2$，集合 $\Omega = \{ \mathbf{x} \in U : E(\mathbf{x}) \le c \}$ 是紧集，因为 $E \ge 2$，其中 $|x_1| = \pi$。它是正不变的，因为 $E$ 沿解不增加，且 $\Omega$ 中的解不能到达直线 $|x_1| = \pi$。它在 $\{ x_2 = 0 \}$ 中唯一的不变子集是 $\{ \mathbf{0} \}$。因此，从 $U$ 出发且满足 $E < 2$ 的每个解都趋于 $\mathbf{0}$。这是无摩擦单摆两条分离线之间的区域。
:::

::: example ex:lyap-lasalle-circle (一个解可以趋近于一个闭合轨道)
拿
$$ x_1' = x_2 , \qquad x_2' = -x_1 + x_2 (1 - x_1^2 - x_2^2) , $$ {#eq:lyap-lasalle-system}
并记 $r^2 = x_1^2 + x_2^2$。则 $\frac{d}{dt} r^2 = 2 x_2^2 (1 - r^2)$。因此单位圆是不变集：在单位圆上，场为 $(x_2, -x_1)$，解 $(\cos t, -\sin t)$ 沿单位圆绕行。对 $V = (r^2 - 1)^2$，我们在整个 $\mathbb{R}^2$ 上得到 $\dot V = -4 x_2^2 (1 - r^2)^2 \le 0$。这个 $V$ 在任何平衡点处都不是李雅普诺夫函数，而 @thm:lyap-lasalle 也不需要这样的函数。

设 $0 < c < 1$，并设 $\Omega$ 为闭圆环 $V \le c$，其中 $1 - \sqrt c \le r^2 \le 1 + \sqrt c$。它是紧集，且是正不变的，因为 $V$ 沿任何解都不增加。集合 $E$ 由 $\Omega$ 中位于 $x_1$ 轴上的点和单位圆上的点组成。在满足 $x_1 \ne 0$ 的点 $(x_1, 0)$ 处，场为 $(0, -x_1)$，所以解会立即离开该轴。因此 $M$ 是单位圆，并且从 $\Omega$ 出发的每个解都趋于它。每个满足 $0 < r^2 < 2$ 的点都位于这样的圆环中，而 @exr:lyap-circle-outside 处理满足 $r^2 \ge 2$ 的点。@fig:lyap-lasalle 展示了轨道。第12章把这样的圆称为极限环。
:::

::: figure fig:lyap-lasalle {fig=n4-lyap-lasalle width=0.7}
系统 @eq:lyap-lasalle-system，其中 $V = (x_1^2 + x_2^2 - 1)^2$、 $\dot V = -4 x_2^2 (1 - r^2)^2$。集合 $\dot V = 0$ 是 $x_1$ 轴（虚线）连同单位圆。它最大的不变子集是圆（加粗）连同原点。来自圆内和圆外的轨道都趋于它，并且穿过 $x_1$ 轴而不会在那里停住。
:::

::: pitfall pit:lyap-lasalle-set (集合$E$不是极限)
@thm:lyap-lasalle 说明解趋于 $M$，而不是趋于 $E$，也不是趋于单个点。对阻尼摆，$E$ 是 $x_1$ 轴上的一整条线段，而 $M$ 是一个点。在 @ex:lyap-lasalle-circle 中，集合 $M$ 是一个圆，解永远绕着它转，没有极限。此外，该定理需要紧的正不变集 $\Omega$。没有它，解可能在 $V$ 减小的同时逃向无穷远。
:::

::: check chk:lyap-lasalle
1. 对于$x_1' = x_2$、$x_2' = -x_1$和$V = x_1^2 + x_2^2$，在盘$V \le 1$中求$E$和$M$。@thm:lyap-lasalle说了什么？
2. 对于通过任意 $\boldsymbol{\xi}$ 的 $x_1' = -x_1$、$x_2' = -2 x_2$ 的解，求其 $\omega(\boldsymbol{\xi})$。
3. 对于阻尼弹簧 $x_1' = x_2$，$x_2' = -x_1 - x_2$ 和 $V = x_1^2 + x_2^2$，求 $Z$，并验证 @cor:lyap-lasalle-asymptotic 的条件。
:::
