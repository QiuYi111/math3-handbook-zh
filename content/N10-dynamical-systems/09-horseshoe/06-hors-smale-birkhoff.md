---
title: 同宿点产生马蹄映射
---

第3章在受迫达芬方程的庞加莱映射中发现了横截同宿点（@ex:stm-duffing），并证明了这类点的轨道把不稳定流形折叠成一团缠绕（@prop:stm-homoclinic-accumulates）。本节说明，每个这样的缠绕中都藏着马蹄映射。所用的工具是一条关于穿过稳定流形的曲线的引理。

## λ 引理

@fig:hors-lambda展示了穿过鞍点稳定流形的曲线$\Delta$会怎样变化。它的像沿$W^s$被拉向鞍点，并沿$W^u$被拉伸。**λ 引理**指出，这些像在位置和方向上都与不稳定流形对齐。

::: figure fig:hors-lambda {fig=n10-hors-lambda panels=1 width=0.8}
$f(x, y) = (2x, \frac12 y)$的 λ 引理。线段$\Delta$在$(0, 1)$处穿过稳定流形$W^s$，即$y$轴。它的像$f^n(\Delta)$在$(0, 2^{-n})$处穿过，斜率为$-4^{-n}$，因此这些像在位置和斜率上都趋近于不稳定流形$W^u$，即$x$轴。
:::

::: theorem thm:hors-lambda-lemma (λ 引理)
设$p$是$C^1$微分同胚$f$在平面上的双曲鞍点不动点，设$\Delta$是一条与$W^s(p)$在一点处横截相交的$C^1$曲线。设$B$是$W^u(p)$的一个紧弧段，且包含$p$。对每一个$\varepsilon > 0$和所有足够大的$n$，曲线$f^n(\Delta)$包含一段弧，该弧在$C^1$意义下与$B$的$\varepsilon$-接近。也就是说，这两条弧各有参数化，使得两者之差小于$\varepsilon$，导数之差小于$\varepsilon$。
:::

这一结论未加证明；参见@palis1982第2章和@katok1995第6章。对于@fig:hors-lambda的线性映射，这是一个计算。从$(-\frac12, \frac32)$到$(\frac12, \frac12)$的线段$\Delta$的斜率为$-1$。该映射将斜率乘以$\frac14$，将高度乘以$\frac12$，因此$f^n(\Delta)$是经过点$(0, 2^{-n})$、斜率为$-4^{-n}$的线段，从$x = -2^{n-1}$到$x = 2^{n-1}$。在任意区间$\lvert x \rvert \le r$上，它与它的斜率一起收敛于$x$轴。一般情况下，该映射不是线性的，其证明用不变锥来控制斜率，如@prop:hors-cones。

## 斯梅尔与伯克霍夫定理

::: theorem thm:hors-smale-birkhoff (同宿点形成马蹄)
设$q$是平面上的$C^1$微分同胚$f$的双曲鞍点不动点$p$的横截同宿点（@def:stm-homoclinic-point，@def:stm-transverse）。那么对集合$\{ p \} \cup \{ f^k(q) : k \in \mathbb{Z} \}$的任意邻域$V$，存在$M \ge 1$和紧集$\Lambda \subset V$，使得$f^M(\Lambda) = \Lambda$。集合$\Lambda$是$f^M$的双曲集，且$f^M$在$\Lambda$上共轭于双符号双向移位。
:::

伯克霍夫发现了一些趋近于横截同宿点的周期轨道。斯梅尔看到了它们背后的马蹄，并证明了该定理@smale1965。莫泽的讲座给出了一个用序列证明的方法@moser1973，另一个证明见@katok1995第6章。我们在一个模型中证明该定理，其中$f$在$p$附近是线性的，而$q$离开$p$的那一段是一个平移。一般证明遵循同样的图景，只是用拉姆达引理和锥代替了精确公式。

*模型。* 设$\kappa \ge 2$和$0 < \delta < \frac13$，设$f$为平面的一个微分同胚，在条带$\{ \lvert x \rvert \le (1 + \delta)/\kappa, \ \lvert y \rvert \le 1 + \delta \}$上满足$f(x, y) = (\kappa x, y / \kappa)$。因此$p = 0$是一个鞍点，其局部流形为坐标轴。假设对某个$N \ge 1$，
$$ f^N(x, y) = (x - 1, \ y + 1) \qquad \text{on } B_u = [1 - \delta, 1 + \delta] \times [-\delta, \delta] . $$ {#eq:hors-excursion}
则$q_u = (1, 0) \in W^u(p)$在$f^N$的作用下映为$q_s = (0, 1) \in W^s(p)$，因此$q_s$是同宿点。在$q_u$附近，水平轴的像在$q_s$附近是水平的，并在那里横截穿过位于$W^s$处的竖直轴。@fig:hors-homoclinic(a) 显示了$\kappa = 3$、$\delta = 0.2$和$N = 1$时的图景。

::: figure fig:hors-homoclinic {fig=n10-hors-homoclinic panels=2 width=1.0}
斯梅尔与伯克霍夫定理的模型，其中$\kappa = 3$，$\delta = 0.2$，$n = 2$，$N = 1$。(a) 方框$U = [-\delta, 1 + \delta]^2$，鞍点$0$及其不稳定轴和稳定轴，同宿点$q_u$和$q_s$，方框$B_u$及其像$B_s = f^N(B_u)$，以及条带$D$。(b) 放大的条带$D$，其中有细条带$D_0$和$D_1$，以及它们在$F = f^3$下的像，这些像以相反的方向穿过$D$。
:::

选取满足$\kappa^{-n} (1 + \delta) \le \delta$的$n \ge 1$，令$M = n + N$，并令$D = [-\delta, \delta] \times [-\delta, 1 + \delta]$，这是一条沿稳定轴、包含$q_s$的条带。令
$$ D_0 = \{ (x, y) \in D : \lvert x \rvert \le \delta \kappa^{-M} \} , \qquad D_1 = \{ (x, y) \in D : x \in \kappa^{-n} [1 - \delta, 1 + \delta] \} . $$
这两条条带不相交，且由$\kappa^{-n}(1 + \delta) \le \delta$可知$D_1$位于$D$中。$D_0$中的点在直线条带中停留$M$步，因此在$D_0$上有$f^M(x, y) = (\kappa^M x, \kappa^{-M} y)$。$D_1$中的点在直线条带中停留$n$步，并落入$B_u$，因为$\kappa^{-n}(1 + \delta) \le \delta$；之后这一趟把该点带回$q_s$附近。所以
$$ F = f^M = \begin{cases} (\kappa^M x, \ \kappa^{-M} y) & \text{on } D_0 , \\ (\kappa^n x - 1, \ \kappa^{-n} y + 1) & \text{on } D_1 . \end{cases} $$ {#eq:hors-model-map}
每条分支都是仿射的，拉伸$x$并压缩$y$，并把它的条带映到$D$的水平条带上：
$$ F(D_0) = [-\delta, \delta] \times \kappa^{-M} [-\delta, 1 + \delta] , \qquad F(D_1) = [-\delta, \delta] \times \big( 1 + \kappa^{-n} [-\delta, 1 + \delta] \big) . $$
@fig:hors-homoclinic(b) 显示了$D_0 \cup D_1$与$F(D_0) \cup F(D_1)$相交的四个矩形。这是第9.1节中的马蹄，只是比值不同。

*模型中@thm:hors-smale-birkhoff的证明。* $F$下的第一坐标是映射$X$，它有两个分支$x \mapsto \kappa^M x$和$x \mapsto \kappa^n x - 1$。这两个分支定义在$I = [-\delta, \delta]$的两个不相交子区间上，各自通过一个扩张仿射映射把区间映满$I$。$F^{-1}$下的第二坐标是映射$Y$，它在$J = [-\delta, 1 + \delta]$的两个不相交子区间上有分支$y \mapsto \kappa^M y$和$y \mapsto \kappa^n (y - 1)$，各自映满$J$。@lem:hors-tent-itinerary的证明只用到了$T$的这些性质。因此，$I$中$X$-轨道始终留在定义域内的点构成康托集$C_X$，而符号序列是从$C_X$到$\Sigma_2$的同胚。对$Y$和康托集$C_Y$也有同样的结论。如同@prop:hors-product-cantor和@thm:hors-horseshoe-conjugacy，$F$-轨道留在$D_0 \cup D_1$中的点构成$\Lambda = C_X \times C_Y$，而符号编码是从$\Lambda$上的$F$到双向移位的共轭。在$D_0$和$\kappa^n$上$F$的导数是$\kappa^M$和$\kappa^{-M}$，在$D_1$上是$\kappa^{-n}$，所以$\Lambda$对$F$是双曲的。$\Lambda$在$f$下的轨道始终靠近同宿环，这一点仍有待验证。在这些方框$f^j(B_u)$（$0 < j < N$）之外，这些方框当$\delta \to 0$时缩为点$f^j(q_u)$，这条轨道上的点形如$(\kappa^k x_0, \kappa^{-k} y_0)$，其中$(x_0, y_0) \in \Lambda$，$0 \le k \le M$。这里$y_0$距$0$或$1$不超过$\delta$。分情况检查可知，这样的点在最大范数意义下距$p$中的一个点$f^{k-n}(q_u) = (\kappa^{k-n}, 0)$或点$f^k(q_s) = (0, \kappa^{-k})$不超过$\delta + 2\kappa^{-n/2}$。当$\delta$小、$n$大时，轨道位于$V$中。$\square$

对于$\kappa = 3$，$\delta = 0.2$，$n = 2$和$N = 1$，$F$在$D_1$中的不动点满足$9x - 1 = x$和$\frac19 y + 1 = y$，因此它是$(\frac18, \frac98)$。它在$f$下的轨道是
$$ \big( \tfrac18, \tfrac98 \big) \mapsto \big( \tfrac38, \tfrac38 \big) \mapsto \big( \tfrac98, \tfrac18 \big) \mapsto \big( \tfrac18, \tfrac98 \big) , $$
$f$的一个周期为$3$的周期轨道，沿同宿环走一圈。代码$0^k 1$给出这样的轨道：每次绕环之前，都在鞍点附近等待$kM$步。这些就是伯克霍夫在同宿轨道附近发现的周期轨道。

## 达芬方程

对于含$\omega = 1$的受迫阻尼达芬方程@ex:stm-duffing，当$\gamma / \delta > 0.7530$时，由@eq:stm-duffing-threshold可知，对所有足够小的$\varepsilon \ne 0$，梅尔尼科夫定理（@thm:stm-melnikov）给出庞加莱映射的横截同宿点。再由@thm:hors-smale-birkhoff，庞加莱映射的某个迭代就有马蹄。因此，该振子有周期为无穷多个不同值的周期解，且这些周期都是外力周期的倍数。对每一个由零和一组成的双向序列，它都有一个解：按该序列规定的顺序，在鞍点附近等待或沿同宿环走一圈。马蹄不是吸引子，因此典型的解在经历长时间的不规则暂态后，仍可能稳定到周期运动。

这种行为最早出现在受迫范德波尔方程中。卡特赖特与利特伍德发现，周期相差悬殊的两种周期解可以并存@cartwright1945。莱文森把方程简化为分段线性方程，并发现由符号序列编码的无穷多个周期解@levinson1949；马蹄正是从斯梅尔研读他的论文中产生的。

::: check chk:hors-smale-birkhoff
1. 在包含$\kappa = 3$、$\delta = 0.2$、$n = 2$和$N = 1$的模型中，计算$D_0$、$D_1$、$F(D_0)$和$F(D_1)$。
2. 求$F$在$D_0$中的不动点。它是$f$的哪个轨道？
3. 对于$\kappa = 2$和$\delta = 0.2$，使$\kappa^{-n}(1 + \delta) \le \delta$成立的最小$n$是多少？
:::
