---
title: 恢复与下降锥
---

设$f$是$\mathbb{R}^n$上的范数，$x$是一个固定向量。什么时候$x$是$x + \ker A$上使$f(z)$最小的唯一点？这仅取决于$f$在$x$处不增加的方向。

::: definition def:aps-descent-cone (下降锥) {lean="none: not in Mathlib"}
范数$f$在$x$处的**下降锥**是
$$ D_x = \{ h \in \mathbb{R}^n : f(x + \tau h) \le f(x) \text{ for some } \tau > 0 \} . $$ {#eq:aps-descent-cone}
:::

如果$\tau$对$h$成立，那么每个更小的正数也成立，因为$f$是凸的。所以$D_x$是一个凸锥，并且包含$0$。当$x = 0$时，它是$\{0\}$。当$x \ne 0$时，它包含$-x$。这个锥不总是闭的。对于欧几里得范数和$x \ne 0$，它是由开半空间$\langle h, x \rangle < 0$和点$0$组成的。

对于$f = \lVert \cdot \rVert_1$，设$J$为$x$的支撑。对于小的$\tau > 0$，我们有$\lvert x_j + \tau h_j \rvert = \lvert x_j \rvert + \tau h_j \operatorname{sgn} x_j$成立于$j \in J$。所以
$$ D_x = \Big\{ h : \sum_{j \in J} h_j \operatorname{sgn} x_j + \sum_{j \notin J} \lvert h_j \rvert \le 0 \Big\} . $$ {#eq:aps-cone-l1}
这个圆锥是闭合的，仅依赖于$x$的符号。对于$x = (1, 0)$，它是$\lvert h_2 \rvert \le -h_1$中的@fig:aps-cone的象限平面。

::: proposition prop:aps-kernel (恢复与核) {lean="none: Mathlib has no recovery by a convex program"}
设$A$为一个$m \times n$矩阵。程序“在约束$Az = Ax$下最小化$f(z)$”有解。向量$x$是其唯一解，当且仅当$\ker A \cap D_x = \{0\}$成立。
:::

证明见@exr:aps-kernel。在@fig:aps-cone中，两种$x$在$x$处的夹角分别为$90$度和$180$度。随机方向的直线错过第一个锥的概率为$\frac12$，而它永远不会错过第二个锥。

::: figure fig:aps-cone {fig=p8-aps-cone width=0.85 panels=2}
球 $\lVert z \rVert_1 \le 1$，其边界上的一个点 $x$，集合 $x + D_x$（阴影部分），以及直线 $x + \ker A$。每个无界集合仅画出一部分。细线为坐标轴。（a）当 $x = (1, 0)$ 时，直线仅与 $x + D_x$ 相交于 $x$。（b）当 $x = (\frac12, \frac12)$ 时，锥体是一个半平面。直线穿过球的内部，且 $x$ 无法被恢复。
:::

锥越大，直线越难错过它。对于高斯矩阵，球面上锥的宽度就对应所需的测量次数。

::: theorem thm:aps-escape-recovery (从高斯测量中精确恢复) {lean="none: rests on thm:gcp-escape"}
设$x \ne 0$，设$T$为$D_x$闭包中单位向量的集合，再设$t \ge 0$。设$A$是一个$m \times n$矩阵，其元素为独立的$N(0, 1)$随机变量。若
$$ m \ge ( w(T) + t )^2 + 1 , $$ {#eq:aps-measurements}
则$x$是@prop:aps-kernel中规划模型的唯一解，其概率至少为$1 - e^{-t^2/2}$。
:::

::: proof
当$t = 0$时，无需证明。设$t > 0$。集合$T$是闭的，并且包含$-x/\lvert x \rvert$。由于$a_m \ge \sqrt{m - 1} \ge w(T) + t$，由@thm:gcp-escape得$\mathbb{P}(\ker A \cap T \ne \emptyset) \le e^{-(a_m - w(T))^2/2} \le e^{-t^2/2}$。若$\ker A \cap T = \emptyset$，则$\ker A \cap D_x = \{0\}$，因为两者都对正数倍封闭。现在使用@prop:aps-kernel。
:::

这里$x$在抽取$A$之前就已固定。对某个$x$有效的矩阵，对另一个可能失效。@sec:aps-isometry则一次处理所有稀疏向量。

::: lemma lem:aps-descent-width (稀疏向量的宽度) {lean="none: not in Mathlib"}
设$x \in \mathbb{R}^n$恰好有$s \ge 1$个非零坐标，令$T$为锥@eq:aps-cone-l1中的单位向量集合。则对任意$\tau \ge 0$
$$ w(T)^2 \le s (1 + \tau^2) + (n - s) \, \mathbb{E} ( \lvert g_1 \rvert - \tau )_+^2 , $$ {#eq:aps-width-tau}
其中 $u_+ = \max(u, 0)$。特别地
$$ w(T)^2 \le 2s \log \frac ns + \frac54 s . $$ {#eq:aps-descent-width}
:::

::: proof
设$h \in T$，设$z$是一个向量，对$j \in J$有$z_j = \tau \operatorname{sgn} x_j$，对$j \notin J$有$\lvert z_j \rvert \le \tau$。由@eq:aps-cone-l1，有$\langle z, h \rangle \le 0$，所以$\langle g, h \rangle \le \langle g - z, h \rangle \le \lvert g - z \rvert$。对$j \notin J$，取$[-\tau, \tau]$中离$g_j$最近的点$z_j$。则
$$ w(T)^2 \le \mathbb{E} \lvert g - z \rvert^2 = \sum_{j \in J} \mathbb{E} ( g_j - \tau \operatorname{sgn} x_j )^2 + \sum_{j \notin J} \mathbb{E} ( \lvert g_j \rvert - \tau )_+^2 , $$
它等于@eq:aps-width-tau。取$\tau^2 = 2\log(n/s)$得@eq:aps-descent-width，见@exr:aps-width。
:::

::: example ex:aps-count (1,000 个坐标中的十个非零坐标)
对于$n = 1{,}000$和$s = 10$，界@eq:aps-descent-width为$20 \log 100 + 12.5 = 104.6$。取$t = 3$，条件@eq:aps-measurements对$m \ge 176$成立，概率至少为$1 - e^{-9/2} > 0.988$。程序找到@eq:aps-width-tau中最好的$\tau$，给出$w(T)^2 \le 61.3$，于是$m = 119$就足够了。这个稀疏向量只有$20$个自由参数：十个位置和十个数。未知位置的代价是因子$2 \log(n/s)$。
:::

@fig:aps-success显示了恢复过程如何随$m$的增大而开始。从失败到成功的转变出现在$w(T)^2$的最优界@eq:aps-width-tau附近，@sec:aps-low-rank说明了原因。

::: figure fig:aps-success {fig=p8-aps-success width=0.8}
在$\mathbb{R}^{200}$中，从$m$次高斯测量中恢复出的$50$个随机向量的比例。对于$s = 5$（实线）、$s = 10$（虚线）和$s = 20$（点线），@alg:aps-l1最多进行$1{,}000$步。竖线段标在界@eq:aps-width-tau、$24.6$、$40.8$和$65.8$的最小值处。连续三次出现比例$1$后，所绘比例$1$不再逐次连续变化。横轴从$10$开始。
:::

::: check chk:aps-recovery
1. 求范数$\lVert \cdot \rVert_1$（定义在$\mathbb{R}$上）在$x = 1$处的$D_x$。@prop:aps-kernel需要多少次测量？
2. 为何定理使用$D_x$的闭包？
3. @eq:aps-descent-width对$s = n$说了什么，为什么这并不令人惊讶？
:::
