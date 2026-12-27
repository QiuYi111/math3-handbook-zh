---
title: 横截线
---

平面进入理论只靠一个事实：一条轨道若两次穿过一条线段，就把平面分成两部分，并且不能再穿回来。本节用约当曲线定理证明这个事实。所用的工具是一小段线段，向量场在它上面处处朝同一方向穿过。

## 向量场穿过的线段

::: definition def:pbt-transversal (横截线)
设$\mathbf{p} \in W$，设$\mathbf{v} \in \mathbb{R}^2$为单位向量。开线段$L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$以$a < b$为端点是**截线**，如果其闭包$\bar L$位于$W$内，且$\mathbf{f}(\mathbf{x})$在任何$\mathbf{x} \in \bar L$处都不与$\mathbf{v}$平行。特别地，$\mathbf{f}$在$\bar L$上无零点。
:::

::: lean def:pbt-transversal
:::

令 $\mathbf{n}$ 为 $\mathbf{v}$ 的单位法向量。函数 $\mathbf{n} \cdot \mathbf{f}$ 连续且在连通线段 $\bar L$ 上无零点，故其在该线段上同号。我们选取 $\mathbf{n}$，使在 $\bar L$ 上 $\mathbf{n} \cdot \mathbf{f} > 0$，并称开半平面 $\{ \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) > 0 \}$ 为 $L$ 的 *正侧*，另一个为 *负侧*。沿一个解，$\frac{d}{dt} \, \mathbf{n} \cdot (\mathbf{x}(t) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{x}(t))$，当 $\mathbf{x}(t) \in \bar L$ 时其为正。因此，与 $L$ 相交的每条轨道都从负侧穿过它到正侧。

每个不是平衡点的点$\mathbf{z}$都位于某条横截线上。取$\mathbf{n} = \mathbf{f}(\mathbf{z}) / \lVert \mathbf{f}(\mathbf{z}) \rVert$，再取$\mathbf{v}$与它垂直。则$\mathbf{n} \cdot \mathbf{f}(\mathbf{z}) > 0$，并且由连续性，只要$\delta > 0$足够小，就有在闭线段$\{ \mathbf{z} + s \mathbf{v} : |s| \le \delta \}$上$\mathbf{n} \cdot \mathbf{f} > 0$。

## 流动方框

在横截线上的一点附近，流看起来像一簇平行线，它们都沿同一方向穿过$L$。

::: lemma lem:pbt-flow-box (流动盒子)
设 $L = \{ \mathbf{p} + s \mathbf{v} : a < s < b \}$ 为截线，且 $a < s_0 < b$。对每个足够小的 $\delta > 0$，映射 $\Psi(s, u) = \varphi_u(\mathbf{p} + s \mathbf{v})$ 是从矩形 $R = (s_0 - \delta, s_0 + \delta) \times (-\delta, \delta)$ 到 $\mathbf{q}_0 = \mathbf{p} + s_0 \mathbf{v}$ 的一个开邻域 $U$ 的 $C^1$ 类微分同胚。它将 $R$ 的线段 $u = 0$ 映入 $L$，将 $R$ 的半边 $u > 0$ 映入 $L$ 的正侧。它将 $R$ 的竖直线映成轨道的片段，沿 $u$ 增大的方向运行。此外：

1. 解与$L$相交的时刻是孤立的：每个这样的时刻都有一个邻域，其中不包含其他相交时刻。
2. 若$\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}_0$对时刻$t_k \to \infty$成立，则存在时刻$t_k' \to \infty$，满足$\varphi_{t_k'}(\boldsymbol{\xi}) \in L$且$\varphi_{t_k'}(\boldsymbol{\xi}) \to \mathbf{q}_0$。
:::

::: proof
流在其开定义域（@thm:dep-differentiable）上属于$C^1$类，因此$\Psi$在$(s_0, 0)$附近属于$C^1$类。它在$(s_0, 0)$处的偏导数为$\partial_s \Psi = \mathbf{v}$和$\partial_u \Psi = \mathbf{f}(\mathbf{q}_0)$，由于$L$是截线，这两个偏导数线性无关。由逆函数定理（@thm:inverse-function）可得$(s_0, 0)$的一个邻域，其中包含一个小矩形$R$，在该矩形上$\Psi$是到某个开集上的微分同胚。我们还把$\delta$取得足够小，使得$\Psi(s, u)$位于$L$的正侧当且仅当$u > 0$；这一点成立，因为在$(s_0, 0)$附近有$\frac{\partial}{\partial u} \mathbf{n} \cdot (\Psi(s, u) - \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\Psi(s, u)) > 0$，且该函数在$u = 0$处为零。关于各直线的结论由$\Psi$的定义和流的性质得出。

对于1，设$\varphi_{t_0}(\boldsymbol{\xi}) \in L$。函数$g(t) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\xi}) - \mathbf{p})$在$t_0$和$g'(t_0) = \mathbf{n} \cdot \mathbf{f}(\varphi_{t_0}(\boldsymbol{\xi})) > 0$处为零。因此$g \ne 0$在$t_0$的去心邻域内成立，且该邻域内不存在穿过$L$的其他交点。

对于2，当$k$很大时，$\mathbf{x}_k = \varphi_{t_k}(\boldsymbol{\xi})$位于$U$中。记$\mathbf{x}_k = \Psi(s_k, u_k)$，其中$(s_k, u_k) \to (s_0, 0)$，因为$\Psi^{-1}$连续。于是$\varphi_{-u_k}(\mathbf{x}_k) = \mathbf{p} + s_k \mathbf{v} \in L$，我们取$t_k' = t_k - u_k$。
:::

@fig:pbt-transversal展示的是范德波尔系统的一个流动框图以及一条轨道与横截线的交点。面板（b）中的交点按顺序向外移动，下一节将证明这种情况总是会发生。

::: figure fig:pbt-transversal {fig=n4-pbt-transversal panels=2 width=1.0}
范德波尔系统@eq:pbt-van-der-pol在$\mu = 0.2$时的截线。(a) $\mathbf{z} = (1, 1)$处的流盒：线段$L$（斜线）垂直于$\mathbf{f}(\mathbf{z}) = (1, -1)$，向量场（箭头）及附近的轨道以相同方向穿过它。(b) 从$(0.3, 0)$出发的轨道在正$x$轴上与$\mathbf{q}_1, \mathbf{q}_2, \dots$处相交，$x = 0.548, 0.941, 1.409, 1.759$按递增顺序排列。
:::

## 交叉是单调的

一条截线 $L$ 由其参数 $s$ 排序。我们称 $\mathbf{q}_2$ 在 $L$ 上位于 $\mathbf{q}_1$ 和 $\mathbf{q}_3$ *之间*，如果它的参数严格位于二者的参数之间。如果解在两次之间不交于 $L$，则解与 $L$ 相交的两个时刻是*相继的*。

::: theorem thm:pbt-monotone (单调交叉)
设解$\mathbf{x}(t)$在三个相邻时刻$t_1 < t_2 < t_3$依次与截线$L$相交，交点为$\mathbf{q}_i = \mathbf{x}(t_i)$。则或者$\mathbf{q}_1 = \mathbf{q}_2 = \mathbf{q}_3$，此时解是周期的；或者$\mathbf{q}_2$在$L$上位于$\mathbf{q}_1$与$\mathbf{q}_3$之间。
:::

::: proof
若$\mathbf{q}_1 = \mathbf{q}_2$，则解是周期的，且$t_2 - t_1$是其周期$T$的倍数。时刻$t_1 + T$是区间$(t_1, t_2]$中的一个相交时刻，因此它就是$t_2$。同样，$t_3 = t_2 + T$，且$\mathbf{q}_3 = \mathbf{q}_2$。

设$\mathbf{q}_1 \ne \mathbf{q}_2$，参数满足$s_1 < s_2$；情形$s_1 > s_2$相同，只需把$\mathbf{v}$换成$-\mathbf{v}$。弧$\mathbf{x}([t_1, t_2])$没有自交点。若$\mathbf{x}(\sigma) = \mathbf{x}(\sigma')$且$t_1 \le \sigma < \sigma' \le t_2$，则解是周期的，周期$T \le t_2 - t_1$，与上面一样有$t_2 = t_1 + T$和$\mathbf{q}_2 = \mathbf{q}_1$。由于这些时刻是相邻的，该弧只在端点处与$\bar L$相交。因此，该弧与$L$的线段$[\mathbf{q}_1, \mathbf{q}_2]$一起构成简单闭曲线$C$，如@fig:pbt-jordan所示。由 Jordan 曲线定理（@thm:jordan-curve），$\mathbb{R}^2 \setminus C$由两个开连通集组成，且$C$是每个连通集的边界。

*线段的两侧。* 设$\mathbf{m}$是开线段$(\mathbf{q}_1, \mathbf{q}_2)$上的一点，设$B$是以$\mathbf{m}$为中心的圆盘，且不与这条紧致弧相交。则$B \setminus C$是两个开半圆盘的并集，分别位于$L$的两侧，且每个半圆盘都位于一个连通分支中。两个连通分支都与$B$相交，因为$\mathbf{m}$位于每个分支的边界上。所以这两个半圆盘位于不同的连通分支中。线段上邻近点处的半圆盘相互重叠，因此包含正侧半圆盘的分支对所有$\mathbf{m}$都相同。称它为$D$，另一个连通分支称为$E$。

*在端点附近。* 取@lem:pbt-flow-box在$\mathbf{q}_2$处的流盒$\Psi$，取得足够小，使得$s_1 < s_2 - \delta$，且弧$\mathbf{x}([t_1, t_2 - \delta])$不与$U$相交。在坐标$(s, u)$中，曲线$C$与盒子相交的部分是竖直段$\{ s = s_2, u \le 0 \}$（弧的端点所在）和水平段$\{ u = 0, s \le s_2 \}$。盒子的其余部分是开象限$\{ s < s_2, u < 0 \}$，以及一个包含线段正侧的连通集，因此它位于$D$中。该集合包含$\{ s = s_2, u > 0 \}$，所以对略大于$t_2$的$t$，有$\mathbf{x}(t) \in D$。同理，在$\mathbf{q}_1$处，曲线$C$与小盒子相交的部分是$\{ s = s_1, u \ge 0 \}$和$\{ u = 0, s \ge s_1 \}$。开象限$\{ s > s_1, u > 0 \}$位于$D$中，盒子的其余部分包含线段的负侧，位于$E$中。特别地，$L$中参数略小于$s_1$的点位于$E$中，对略小于$t_1$的$t$，$\mathbf{x}(t)$也是如此。

*解停留在$D$内。* 假设对某个$t > t_2$有$\mathbf{x}(t) \notin D$，设$t^*$是$t_2$之后最早满足$\mathbf{x}(t^*) \in C$的时刻。它存在，因为对略大于$t_2$的$t$有$\mathbf{x}(t) \in D$，且$D$是开集，边界为$C$。若$\mathbf{x}(t^*)$在弧上，则$\mathbf{x}(t^*) = \mathbf{x}(\sigma)$，其中$\sigma \in [t_1, t_2]$，并且对所有$r$有$\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$。当$r > 0$很小时，左端不在$C$上，所以$\sigma - r \notin [t_1, t_2]$，且$\sigma = t_1$。因此在所有情形下，$\mathbf{x}(t^*)$都在线段$[\mathbf{q}_1, \mathbf{q}_2]$上，且它不是$\mathbf{q}_2$（后者在弧上，有$\sigma = t_2$）。在$t^*$之前不久，解在$L$的负侧。若$\mathbf{x}(t^*)$在开线段上，则它附近负侧的点在$E$中。若$\mathbf{x}(t^*) = \mathbf{q}_1$，则对小$r > 0$有$\mathbf{x}(t^* - r) = \mathbf{x}(t_1 - r) \in E$。二者都与$t_2 < t < t^*$时的$\mathbf{x}(t) \in D$矛盾。因此对所有$t > t_2$有$\mathbf{x}(t) \in D$。

*第三次相交。* 点$\mathbf{q}_3$位于$D \cap L$中。集合$L \setminus [\mathbf{q}_1, \mathbf{q}_2]$由两个开区间组成，参数分别为$s < s_1$和$s > s_2$。每个区间都连通且不与$C$相交，所以各自位于一个连通分支中。第一个区间包含$E$中的点，所以它位于$E$中。因此$s_3 > s_2$。
:::

::: figure fig:pbt-jordan {fig=n4-pbt-jordan width=0.7}
范德波尔系统（$\mu = 0.3$，截线$L$取在正$x$轴上）的@thm:pbt-monotone的证明。从$\mathbf{q}_1$到$\mathbf{q}_2$的弧与线段$[\mathbf{q}_1, \mathbf{q}_2]$构成闭曲线$C$。$C$的内部$E$用阴影表示。向量场向下穿过该线段，从$E$进入外部分支$D$，因此$\mathbf{q}_2$之后的轨道停留在$D$中，下一次相交点$\mathbf{q}_3$位于$\mathbf{q}_2$之外。
:::

相交时刻的顺序与$L$上的顺序一致，意思是：非周期解的交点在$L$上构成严格单调的序列。周期轨道只在$L$上相交于一点，因为它的交点随周期重复，且保持单调。

::: proposition prop:pbt-one-crossing (极限集与横截线相交一次)
设$L$为一条截线。

1. 一个周期轨道最多与$L$相交于一个点。
2. 若$\boldsymbol{\xi}$的解对$t \ge 0$存在，则$\omega(\boldsymbol{\xi})$与$L$至多相交于一点。
:::

::: proof
1. 设周期解与$L$相交。相交时刻构成的集合在按周期$T$平移下不变。由@lem:pbt-flow-box，它是离散的，所以一个周期内只有有限个相交时刻，交点的周期为$T$。由@thm:pbt-monotone，交点序列单调或为常数。重复的单调序列必为常数。

2. 设$\mathbf{y}_1 \ne \mathbf{y}_2$是$\omega(\boldsymbol{\xi}) \cap L$中的点。由@lem:pbt-flow-box，解在任意晚的时刻都靠近$\mathbf{y}_1$和$\mathbf{y}_2$处与$L$相交。相交时刻是孤立的，因此构成递增序列$t_1 < t_2 < \cdots$，且$t_k \to \infty$。由@thm:pbt-monotone，交点的参数$s_k$单调，所以在$[a, b]$中收敛，且每条子列都有相同的极限。但有一条交点子列趋于$\mathbf{y}_1$，另一条趋于$\mathbf{y}_2$，矛盾。
:::

::: check chk:pbt-transversals
1. 线段$\{ (s, 0) : 0 < s < 2 \}$是$x' = y$、$y' = -x + y$的截线吗？是$x' = x$、$y' = y$的截线吗？
2. 平面上哪些点没有截线通过？
3. 在@thm:pbt-monotone的证明中，为何解在$t_2$之后不再与弧相交？
:::
