---
title: 映射族与流族
---

一个模型有参数：增长率、外力振幅、耦合常数。因此，研究的对象是一族映射$x \mapsto f(x, \mu)$，或一族向量场$x' = f(x, \mu)$，其中$f$定义在$\mathbb{R}^n \times \mathbb{R}$的一个开集上，并且对两个变量同时是$C^k$的。我们还记作$f_\mu = f(\cdot, \mu)$。本节说明，分岔只能发生在不动点非双曲的地方。然后回顾 N4 中的分岔，并补充跨临界分岔。

## 双曲不动点不会发生分岔

在 N4 中，直线上方程的分岔值是指平衡点的个数或类型发生变化的参数值（@def:foe-bifurcation）。我们以同样的意义将这个词用于$\mathbb{R}^n$中的映射和流，即在一个点$p_0$附近讨论。则当对任意接近$\mu_0$的$\mu$，$f_\mu$在$p_0$附近的相图都与$f_{\mu_0}$的相图不同时，称$\mu_0$是$p_0$处的分岔值。@sec:bif-normal-forms把“相同的相图”说得更精确。

::: proposition prop:bif-hyperbolic (双曲不动点在一族映射中保持不变)
设$f(x, \mu)$在$(p_0, \mu_0)$附近是$C^1$的，且设$p_0$是$f_{\mu_0}$的双曲不动点。存在$p_0$的邻域$V$、$\mu_0$的邻域$I$，以及一条满足$p(\mu_0) = p_0$的$C^1$曲线$p \colon I \to V$，使得对$\mu \in I$：

1. $p(\mu)$是$f_\mu$在$V$中的唯一不动点；
2. $p(\mu)$是双曲的，且$D_x f_\mu(p(\mu))$在单位圆内的特征值个数与$D_x f_{\mu_0}(p_0)$相同；
3. $f_\mu$在$p(\mu)$附近与$f_{\mu_0}$在$p_0$附近拓扑共轭。
:::

::: proof
设$B$是如@thm:sst-persistence中那样关于$p_0$的闭球。导数$D_x f$在紧集$B \times [\mu_0 - 1, \mu_0 + 1]$上一致连续，所以当$\mu \to \mu_0$时，在$B$上有$d_1(f_{\mu_0}, f_\mu) \to 0$。因此，当$\mu$接近$\mu_0$时，@thm:sst-persistence给出 1 和 2。由隐函数定理，该曲线是$C^1$的，如@eq:sst-branch中那样。

对于 3，令$A = D_x f_{\mu_0}(p_0)$和$A_\mu = D_x f_\mu(p(\mu))$。由@thm:hgr-hartman-grobman，$p(\mu)$附近的$f_\mu$共轭于$0$附近的$A_\mu$，$p_0$附近的$f_{\mu_0}$共轭于$0$附近的$A$。剩下只需将$0$附近的$A_\mu$共轭到$A$。令$F(x) = (A_\mu - A)x$，并按@prop:hgr-cutoff的方式将其截断。截断后的$\tilde F$有界，在$0$附近与$F$一致，且其 Lipschitz 常数至多为$\lVert A_\mu - A \rVert$的某个固定倍数，而该倍数趋于$0$。由@lem:hgr-unique，以$0$和$\tilde F$为两个扰动，存在同胚$h$满足$h \circ A = (A + \tilde F) \circ h$。这两个映射都以$0$为唯一不动点，故$h(0) = 0$。在$0$附近，映射$A + \tilde F$是$A_\mu$。复合这三个共轭即得 3。
:::

因此，在$p_0$处发生分岔需要一个非双曲的不动点：某个乘子位于单位圆上。对于流的平衡点，则需要一个特征值位于虚轴上。流的时间一映射对特征值$\lambda$有乘子$e^\lambda$（@prop:hgr-time-one），所以两个条件一致：$\lambda = 0$给出乘子$1$，$\lambda = \pm i\omega$给出$e^{\pm i\omega}$。在只有一个参数的族中，通常一次只有一个实乘子或一对复乘子到达圆周。这就给出本章的几种情形。

- 乘子为$1$，或流的特征值为$0$：折叠情形（@sec:bif-saddle-node）；当该族对每个$\mu$都有不动点时，还有下面的跨临界分岔。
- 乘子为$-1$：翻转（@sec:bif-flip）。流在平衡点处没有类似情形，因为对实数$\lambda$，有$e^\lambda \ne -1$。
- 单位圆上的一对复共轭乘子：Neimark-Sacker 分岔（@sec:bif-neimark-sacker）。对于流，虚轴上的一对特征值给出 Hopf 分岔（@sec:bif-hopf）。

## N4 中的分岔

N4 在直线上发现了两种分岔。在$y' = r + y^2$的鞍结分岔中（@eq:foe-saddle-node），两个平衡点相遇并消失，而@prop:foe-saddle-node给出检验条件$f = f_y = 0$，$f_{yy} \ne 0$，$f_r \ne 0$。在$y' = ry - y^3$的叉式分岔中（@eq:foe-pitchfork），对称性使$0$对所有$r$都是平衡点，并从它分岔出两个新的平衡点。@fig:bif-opening的 (a) 和 (c) 子图用本章的记号画出了它们。@sec:bif-saddle-node证明映射的鞍结检验，@exr:bif-pitchfork-theorem给出叉式分岔的检验。

## 跨临界分岔

许多族有一个不随参数移动的不动点。在种群模型中，状态$0$（即灭绝）对每个增长率都是平衡点。于是折叠检验不成立，因为沿$x = 0$有$f_\mu = 0$。最简单的例子是
$$ x' = \mu x - x^2 . $$ {#eq:bif-transcritical}
其平衡点为$0$和$\mu$，对应的特征值为$f_x(0, \mu) = \mu$和$f_x(\mu, \mu) = \mu - 2\mu = -\mu$。对于$\mu < 0$，平衡点$0$吸引，而$\mu$排斥；对于$\mu > 0$，情况则相反。两条分支在$\mu = 0$相交，并交换稳定性（@fig:bif-transcritical）。

::: figure fig:bif-transcritical {fig=n10-bif-transcritical width=0.62}
$x' = \mu x - x^2$在$(\mu, x)$平面中的跨临界分岔。平衡点位于直线$x = 0$和$x = \mu$上；吸引部分为实线（强调色），排斥部分为虚线。垂直箭头表示每个$\mu$处相线上流的方向。在$\mu = 0$处，两条分支相交并交换稳定性。
:::

::: definition def:bif-transcritical (跨临界分岔)
设$f(x, \mu)$是$\mathbb{R}$上的$C^2$族，且对所有接近$0$的$\mu$都有$f(0, \mu) = 0$。若满足以下条件，则流族$x' = f(x, \mu)$在$(0, 0)$处有**跨临界分岔**：
$$ f_x(0, 0) = 0 , \qquad f_{x\mu}(0, 0) \ne 0 , \qquad f_{xx}(0, 0) \ne 0 . $$ {#eq:bif-transcritical-test}
若将$f_x(0, 0) = 0$换成$f_x(0, 0) = 1$后同样成立，则映射族$x \mapsto f(x, \mu)$在$(0, 0)$处发生跨临界分岔。
:::

::: proposition prop:bif-transcritical (稳定性交换)
设流族$x' = f(x, \mu)$在$(0, 0)$处发生 transcritical 分岔。在$(0, 0)$附近，平衡点为点$x = 0$以及一条$C^1$曲线$x = q(\mu)$上的点。
$$ q(0) = 0 , \qquad q'(0) = -\frac{2 f_{x\mu}(0, 0)}{f_{xx}(0, 0)} . $$
它们的特征值是
$$ f_x(0, \mu) = f_{x\mu}(0, 0) \, \mu + o(\mu) , \qquad f_x(q(\mu), \mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) , $$
对于较小的$\mu \ne 0$，两个之中一个吸引，另一个排斥，当$\mu$经过$0$时，它们互换角色。对于一族映射，同样成立，其乘数为$1 + f_{x\mu}(0, 0)\mu + o(\mu)$和$1 - f_{x\mu}(0, 0)\mu + o(\mu)$。
:::

::: proof
写出$f(x, \mu) = x \, g(x, \mu)$，其中
$$ g(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds , $$
由于$f(0, \mu) = 0$，上式成立。函数$g$是$C^1$的，且$g(0, \mu) = f_x(0, \mu)$、$g_x(0, 0) = \frac12 f_{xx}(0, 0)$、$g_\mu(0, 0) = f_{x\mu}(0, 0)$。函数$f$的零点是$x = 0$以及函数$g$的零点。由于$g(0, 0) = 0$且$g_x(0, 0) \ne 0$，由@thm:bder-implicit-function得知，在$(0, 0)$附近，$g$的零点构成一条$C^1$曲线$x = q(\mu)$，且$q'(0) = -g_\mu(0, 0)/g_x(0, 0)$，这正是所给的值。在$x = 0$处，特征值为$g(0, \mu) = f_{x\mu}(0, 0)\mu + o(\mu)$。在$x = q(\mu)$处，有$g = 0$，因此
$$ f_x = g + x g_x = q(\mu) \, g_x(q(\mu), \mu) = -\frac{2 f_{x\mu}(0, 0) \, \mu}{f_{xx}(0, 0)} \cdot \frac{f_{xx}(0, 0)}{2} + o(\mu) = -f_{x\mu}(0, 0) \, \mu + o(\mu) . $$
对于映射，将其应用于$f(x, \mu) - x$，其平衡点是$f_\mu$的不动点，其导数为$f_x - 1$。当乘数位于$(-1, 1)$时，不动点吸引；当乘数超过$1$时，不动点排斥（@thm:orb-attracting，@prop:orb-repelling）。
:::

::: example ex:bif-logistic-transcritical (逻辑斯蒂映射在$\mu = 1$)
对于$f(x, \mu) = \mu x(1 - x)$，有$f(0, \mu) = 0$、$f_x(0, 1) = 1$、$f_{x\mu}(0, 1) = 1$和$f_{xx} = -2\mu = -2$。因此，逻辑斯蒂族在$\mu = 1$处发生跨临界分岔，参数$\mu - 1$代替$\mu$。第二支是$q(\mu) = 1 - 1/\mu$，且$q'(1) = 1 = -2 \cdot 1/(-2)$。此处乘子在$0$处恰为$\mu = 1 + (\mu - 1)$，在$q(\mu)$处恰为$2 - \mu = 1 - (\mu - 1)$。对于$\mu < 1$，固定点$0$吸引，第二个固定点为负，且排斥；对于$\mu$，即略高于$1$时，角色互换。
:::

::: check chk:bif-families
1. 为何函数$x \mapsto \frac12 x + \mu x^2$在$\mu = 0$处的不动点$0$不会发生分岔？
2. 求$\mu = 0.1$时@eq:bif-transcritical的时间1映射的不动点的乘子。
3. $x \mapsto \mu \sin x$在$(0, 1)$处是否有跨临界分岔？@def:bif-transcritical的哪个条件不成立？
:::
