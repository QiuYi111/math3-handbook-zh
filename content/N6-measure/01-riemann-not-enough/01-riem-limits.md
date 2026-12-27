---
title: 黎曼积分所丧失的极限
---

黎曼积分能很好地处理一种极限：若$f_n \to f$在$[a, b]$上一致收敛，且每个$f_n$可积，则$f$可积，并且$\int f_n \to \int f$（@thm:uniform-limit-integral）。大多数极限不是一致收敛的。本节举三个例子，说明黎曼积分跟不上极限。

## 有理数上的尖峰

把$[0, 1]$中的有理数按最简分数的分母排列，固定一个分母，从左到右依次列出：
$$ r_1 = 0, \quad r_2 = 1, \quad r_3 = \tfrac12, \quad r_4 = \tfrac13, \quad r_5 = \tfrac23, \quad r_6 = \tfrac14, \quad r_7 = \tfrac34, \quad r_8 = \tfrac15, \quad \dots $$
$[0, 1]$中的每个有理数恰好出现一次，因为给定分母的分数只有有限多个。设$f_n$是$[0, 1]$上的函数，在$r_1, \dots, r_n$处取$1$，在其他地方都取$0$。@fig:riem-rational-spikes画出了$f_3$、$f_7$、$f_{23}$以及它们的极限。

::: figure fig:riem-rational-spikes {fig=n6-riem-rational-spikes width=1.0}
函数$f_3$、$f_7$和$f_{23}$在$[0, 1]$中分母不超过$2$、分母不超过$4$和分母不超过$8$的有理数处取$1$，在其他地方取$0$。它们的黎曼积分都是$0$。它们的逐点极限$D$在每个有理数处取$1$，在每个无理数处取$0$，画成两条虚线。
:::

函数$f_n$除$n$个点外都取$0$。改变函数在一个点处的值，既不改变它的可积性，也不改变它的积分（@exr:ri-change-one-point），所以改变$n$次后，$f_n$仍可积，且$\int_0^1 f_n = \int_0^1 0 = 0$。这个序列是递增的：$f_n \le f_{n+1}$，因为$f_{n+1}$多了一个尖峰。在有理点$x = r_m$处，对所有$n \ge m$都有$f_n(x) = 1$；在无理点处，对所有$n$都有$f_n(x) = 0$。所以$f_n$逐点收敛到狄利克雷函数。
$$ D(x) = \begin{cases} 1 & \text{if } x \text{ is rational}, \\ 0 & \text{if } x \text{ is irrational}, \end{cases} \qquad x \in [0, 1] . $$
$[0, 1]$的每个分割的每一小段都含有有理数和无理数。所以$D$的每个上和都是$1$，每个下和都是$0$，因此$D$不是黎曼可积的（@prop:ri-dirichlet）。

::: theorem thm:riem-limit-not-integrable (单调极限但没有黎曼积分)
存在$[0, 1]$上的黎曼可积函数$0 \le f_1 \le f_2 \le \dots \le 1$，每个都满足$\int_0^1 f_n = 0$，使得$f_n(x)$在每个$x$处收敛到一个不是黎曼可积的函数。
:::

::: proof
取上面的$f_n$；其极限是$D$。
:::

任何合理的积分都应该给出$\int_0^1 D = 0$。黎曼积分做不到，因为收敛不是一致的：$D - f_n$在$r_{n+1}$处等于$1$。

## 没有极限的柯西序列

在可积函数之间，N3中的距离是$[0, 1]$（$d_1(f, g) = \int_0^1 |f - g|$）。（@eq:leb-d1）在N3中，胖康托集的阶段$S_k$构成一个柯西序列$\varphi_k = \mathbf 1_{S_k}$，该序列对$d_1$没有黎曼可积极限（@prop:leb-l1-not-complete）。阶段$S_k$由$S_{k-1}$出发，从中去掉每一段$2^{k-1}$中间的一个开区间，其长度为$4^{-k}$，从而得到$|S_k| = \frac12 + 2^{-k-1}$（@eq:leb-fat-length）。图@fig:riem-volterra展示了前几个阶段。

问题并不来自$\varphi_k$的跳跃：连续函数也会出现同样的情况。

::: theorem thm:riem-not-complete (没有黎曼可积极限的连续函数)
存在连续函数$g_k \colon [0, 1] \to [0, 1]$，它们对$d_1$构成柯西序列，却不存在$[0, 1]$上的黎曼可积函数$g$，使得$d_1(g_k, g) \to 0$。
:::

::: proof
设$g_k$为$1$在$S_k$上的函数，$0$距离$S_k$至少为$\delta_k = 8^{-k}$，且在坡道之间为线性函数。$S_k$的间隙长度至少为$4^{-k} \ge 2\delta_k$，因此$g_k$是连续的，并且在至多$2^{k+1}$个长度为$\delta_k$的坡道上，与$\varphi_k$之差不超过$1$。所以
$$ d_1(g_k, \varphi_k) \le 2^{k+1} \, 8^{-k} = 2 \cdot 4^{-k} \le 2^{-k} \qquad (k \ge 1) , $$
并且$g_0 = \varphi_0 = 1$。对$l > k$，由三角不等式和@prop:leb-l1-not-complete证明中的界$d_1(\varphi_k, \varphi_l) < 2^{-k-1}$可得
$$ d_1(g_k, g_l) \le d_1(g_k, \varphi_k) + d_1(\varphi_k, \varphi_l) + d_1(\varphi_l, g_l) \le 2^{-k} + 2^{-k-1} + 2^{-l} < 2^{1-k} . $$
所以$(g_k)$是柯西序列。如果存在黎曼可积的$g$满足$d_1(g_k, g) \to 0$，则
$$ d_1(\varphi_k, g) \le d_1(\varphi_k, g_k) + d_1(g_k, g) \le 2^{-k} + d_1(g_k, g) \to 0 , $$
这与@prop:leb-l1-not-complete矛盾。
:::

所以$C[0, 1]$关于$d_1$的完备化比黎曼可积函数集更大。这个序列想要的极限是胖康托集的指示函数$S = \bigcap_k S_k$，其积分为$\lim \int \varphi_k = \frac12$。要让它具有这个积分，我们必须说明$S$不含任何区间，长度为$\frac12$。

## 没有积分的导数

若$F$在$[a, b]$上可导，且$F'$黎曼可积，则$\int_a^b F' = F(b) - F(a)$。$F'$的可积性是真正需要的条件，即使$F'$有界也是如此。

::: remark rem:riem-volterra (沃尔泰拉函数)
伏尔特拉在$[0, 1]$上构造了一个可微函数$V$，它的导数有界，却不可黎曼积分［@volterra1881］（@rem:leb-volterra，@exr:leb-volterra）。它在胖康托集$S$上为$0$，而在为得到$S$所去掉的每个区间$(a, b)$上，它在$a$附近看起来像$(x - a)^2 \sin \frac{1}{x - a}$，在$b$附近则像其镜像。在每个端点$a$附近，导数$2(x - a) \sin \frac{1}{x - a} - \cos \frac{1}{x - a}$在接近$-1$与$1$的值之间振荡（@fig:riem-volterra）。$S$的每一点都是这类端点的极限，所以$V'$在$S$上为$0$，在长度为$\frac12$的集合$S$上不连续；由@thm:leb-criterion，$V'$不可黎曼积分。
:::

::: figure fig:riem-volterra {fig=n6-riem-volterra width=0.95}
左图：胖康托集的各阶段$S_0, \dots, S_5$，长度为$\frac12 + 2^{-k-1}$。右图：在被挖去区间的左端点$a$附近，沃尔泰拉函数是$V(x) = (x - a)^2 \sin \frac{1}{x - a}$，以$8V$绘制。它的导数$V'$（加粗）无论多接近$a$，都在接近$-1$和$1$的值之间摆动。
:::

所以$\int_0^1 V' = V(1) - V(0)$不能用黎曼积分写出来。第10章证明：有了勒贝格积分，导数有界的函数总等于其导数的积分。

这三个例子都只有一个根：一个极限或一个导数会产生一个函数，其间断点构成的集合不是零测集。黎曼积分只能通过区间来观察定义域，无法处理这样的集合。

::: check chk:riem-limits
1. 在$[0, 1]$的有理数表中找出$r_9, \dots, r_{13}$。
2. 设$h_n(x) = x^n$定义在$[0, 1]$上。$h_n$是否逐点收敛到一个黎曼可积函数？这种收敛是一致收敛吗？
3. 在@thm:riem-not-complete的证明中，精确计算$d_1(g_1, \varphi_1)$。
:::
