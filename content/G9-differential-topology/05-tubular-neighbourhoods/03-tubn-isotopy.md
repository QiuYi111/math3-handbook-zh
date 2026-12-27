---
title: 同痕
---

一根闭合的弦状曲线位于水中。当你移动这根弦时，它会带动附近的水一起运动，而远处的水保持静止。本节证明，每一个光滑的紧致子流形运动，都可以这样延拓为整个流形的运动。

## 两种运动

设$M$为无边界的流形，设$S$为有边界或无边界的流形。

::: definition def:tubn-isotopy (嵌入的同痕) {lean="none: Mathlib has smooth embeddings as IsSmoothEmbedding, and no isotopies between them"}
$S$在$M$中的一个**嵌入同痕**是光滑映射$F \colon S \times J \to M$，其中$J$是包含$[0, 1] \subseteq J$的开区间，并且对每个$t \in J$，$F_t = F(\cdot, t)$都是光滑嵌入。这时称$F_0$和$F_1$是*同痕的*。若两个子流形分别是两个同痕嵌入的像，就称它们是*同痕的*。
:::

这个条件包含两部分：每个映射$F_t$都是嵌入，并且$F$关于两个变量一起是光滑的。

若只对$t \in [0, 1]$给出映射$F$并且它在那里光滑，则$F(x, h(t))$是$S \times \mathbb{R}$上的同痕，其中$h$取@lem:pou-step中的步函数，两端不变。它对$t \leq 0$和$t \geq 1$都关于$t$为常值。因此，从$F_0$到$F_1$的同痕与从$F_1$到$F_2$的同痕可以拼接成从$F_0$到$F_2$的同痕。所以“同痕”是一个等价关系。

::: definition def:tubn-ambient-isotopy (环境同痕) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$M$的一个**环境同痕**是光滑映射$\Phi \colon M \times \mathbb{R} \to M$，使得每个$\Phi_t$都是$M$的微分同胚，且$\Phi_0$是恒等映射。如果存在紧集$K \subseteq M$，使得对所有$t$和所有$y \notin K$都有$\Phi_t(y) = y$，就称它有*紧支集*。这时说它的支集包含在$K$中。
:::

若$\Phi$是环境同痕，且$S \subseteq M$是子流形，则$\Phi_t|_S$是嵌入的同痕。问题在于，每个同痕是否都具有这种形式。环境同痕可以复合：若$\Phi$和$\Psi$是环境同痕，则$\Psi_t \circ \Phi_t$也是，并且终止于$\Psi_1 \circ \Phi_1$。

## 依赖时间的流动

我们把环境同痕看成随时间变化的向量场的流。为后续使用，我们允许带边界。

::: lemma lem:tubn-time-flow (紧支集向量场) {lean="none: Mathlib has local flows of time dependent fields on vector spaces, and no global statement for manifolds"}
设$X$为带边界或不带边界的流形，且$K \subseteq X$是紧集。对每个$t \in \mathbb{R}$，设$V_t$是$X$上的向量场，它在$K$外为零，并在$\partial X$的每一点处与$\partial X$相切；设$V_t(x)$关于$(x, t)$是光滑的。则存在唯一映射$\Phi \colon X \times \mathbb{R} \to X$，满足
$$ \Phi_0(x) = x , \qquad \frac{\partial}{\partial t} \Phi_t(x) = V_t(\Phi_t(x)) . $$ {#eq:tubn-time-flow}
它是光滑的；每个$\Phi_t$都是$X$的微分同胚，把$\partial X$映到$\partial X$上；并且对$x \notin K$，有$\Phi_t(x) = x$。
:::

::: proof
在$Y = X \times \mathbb{R}$上考虑向量场$(V_t(x), \partial/\partial t)$，它不随时间变化，并且与$\partial Y = \partial X \times \mathbb{R}$相切。

*局部曲线。*在$Y$上位于$\partial Y$之外的一点处，存在只定义在一小段时间上的积分曲线，并且它们光滑地依赖于起点（@thm:vff-fundamental-flows）。在$\partial Y$的一点处取坐标图，把该点附近映到半空间，并把向量场光滑延拓到$\mathbb{R}^{n + 1}$的一个开集上。延拓后的向量场与半空间的边界相切，所以它在这个边界内有积分曲线。积分曲线是唯一的。因此，从开半空间内出发的曲线不会到达边界，从边界上出发的曲线则一直留在边界上。于是，延拓向量场从半空间内出发的曲线在短时间内留在半空间内，并且关于起点是光滑的。

*所有时间。*设$T > 0$。由@lem:vff-uniform-time，紧集$K \times [-T, T]$存在$\varepsilon > 0$，使得过其每一点的积分曲线都存在于$|s| < \varepsilon$。对$x \notin K$，过$(x, t)$的积分曲线对一切$s$都定义为$(x, t + s)$。所以$X \times [-T, T]$的每一点都有一条存在于$|s| < \varepsilon$的曲线。极大曲线以时间为第二分量。若它有有限端点，取$T$大于该端点处时间的绝对值。曲线上距该端点不到$\varepsilon$的一点会给出更长的曲线，矛盾。因此这些曲线对一切时间都存在；并且流$\theta_s$在$Y$上是光滑的，因为它是短时间内各流的复合。

现在$\theta_t(x, 0) = (\Phi_t(x), t)$定义了$\Phi$，而@eq:tubn-time-flow是积分曲线的方程。$\Phi_t$的逆是$x \mapsto \theta_{-t}(x, t)$的第一分量，它是光滑的。在$\partial Y$中开始的曲线对于正负时间都保持在$\partial Y$内。
:::

每个具有紧支集的环境同痕都这样产生：来自满足$x = \Phi_t^{-1}(y)$的向量场$V_t(y) = \frac{\partial}{\partial t}\Phi_t(x)$。

## 延拓定理

$S$的同痕$F$给出运动子流形上的速度$\partial F/\partial t$，别处则没有。 $F$的*轨迹*是$\widehat{F}(x, t) = (F(x, t), t)$在$M \times J$中的像。轨迹中不同时刻的子流形彼此不交，尽管它们在$M$中可能相交。所以这个速度是轨迹上定义良好的函数。我们把它延拓到整个空间。

::: lemma lem:tubn-extend (从单射浸入延拓函数) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
设$P$为流形，可以带边界也可以不带边界，$Q$为无边界的流形，$i \colon P \to Q$为单射浸入，$C \subseteq P$为紧集。设$g \colon P \to \mathbb{R}^K$为光滑映射。存在紧支集的光滑映射$G \colon Q \to \mathbb{R}^K$，使得对所有$p \in C$有$G(i(p)) = g(p)$。
:::

::: proof
设$p \in C$。取$p$附近的一个坐标图；若$p \in \partial P$，则坐标值位于一个半空间内。在此坐标图中，映射$i$和$g$可光滑延拓到$\mathbb{R}^m$的一个开集上，且延拓后的$i$在$p$附近仍是浸入。由@cor:sie-local-forms可知，存在光滑映射$r$：从$i(p)$的一个开邻域$Q'$到这同一个开集，使得$r(i(p')) = p'$对所有位于$P$中$p$的某个邻域$P_p$内的$p'$成立。令$G_p = g \circ r$，定义在$Q'$上。由于$i$是单射，紧集$i(C \setminus P_p)$不含$i(p)$。因此$Q_p = Q' \setminus i(C \setminus P_p)$是$i(p)$的一个开邻域，且对所有满足$i(p') \in Q_p$的$p' \in C$，有$G_p(i(p')) = g(p')$。

集合$Q_p$和$Q \setminus i(C)$覆盖集合$Q$。借助一个从属的分划为一$(\psi_p)$，$\psi$将$G = \sum_p \psi_p G_p$。在点$i(p')$处，具有$p' \in C$的所有出现函数$G_p$的值均为$g(p')$，且$\psi = 0$。因此$G(i(p')) = g(p')$。将$G$乘以一个具有紧支集的光滑函数，该函数在$i(C)$上为$1$。
:::

::: theorem thm:tubn-isotopy-extension (等距同痕延拓定理) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$M$为无边界的流形，$S$为任意维数至多为$\dim M$的紧流形（可以有边界），$F \colon S \times J \to M$为嵌入的等距同痕。

1. 存在$M$的环境等距同痕$\Phi$，具有紧支集，使得对所有$t \in [0, 1]$有$\Phi_t \circ F_0 = F_t$。
2. 若$U \subseteq M$是开集，且对所有$t \in [0, 1]$有$F_t(S) \subseteq U$，则$\Phi$的支集可选在$U$中。
3. 设$A \subseteq M$为闭集，$O \supseteq A$为开集。假设对每个$x \in S$，要么对所有$t \in J$，$F_t(x)$都是同一个点；要么对所有$t \in J$有$F_t(x) \notin O$。则$\Phi$可以这样选取：对所有$t$以及$A$邻域内的所有$y$，$\Phi_t(y) = y$成立。
:::

这是**等距同痕延拓定理**。@fig:tubn-isotopy展示了一条移动的闭曲线，以及我们构造的场。

::: figure fig:tubn-isotopy {fig=g9-tubn-isotopy width=1.0}
平面内一个圆的等距同痕。(a) 五个$t$值对应的位置$F_t(S)$。(b) 某一时刻，曲线自身具有速度$\partial F/\partial t$。(c) 场$V_t$延拓了这个速度。它在虚线曲线外为零，其流带动整个平面运动。
:::

::: proof
*第1部分。* 设$M \subseteq \mathbb{R}^K$。从$S \times J$到$M \times J$的映射$\widehat{F}(x, t) = (F(x, t), t)$是单射。它是浸入：其微分核中的向量$(u, a)$满足$a = 0$，于是$d(F_t)(u) = \mathbf{0}$，所以$u = \mathbf{0}$。对$\widehat{F}$、紧集$S \times [0, 1]$和取值在$\mathbb{R}^K$中的函数$\partial F/\partial t$应用@lem:tubn-extend。我们得到光滑的$G \colon M \times J \to \mathbb{R}^K$，具有紧支集，并用$\mathbf{0}$将其延拓到$M \times \mathbb{R}$。设$V_t(y)$为$G(y, t)$到$T_yM$的正交投影。这是一个光滑场，在某个紧集$K \subseteq M$之外的$K \times \mathbb{R}$上为零，并且
$$ V_t(F_t(x)) = \frac{\partial F}{\partial t}(x, t) \qquad \text{for } x \in S , \ 0 \leq t \leq 1 , $$ {#eq:tubn-track-field}
因为这个速度已经是$M$的切向量。设$\Phi$为@lem:tubn-time-flow的流。对$x \in S$，曲线$\Phi_t(F_0(x))$和$F_t(x)$都在$0 \leq t \leq 1$上满足@eq:tubn-time-flow，且起点相同。所以它们相等。

*第2部分。* 满足$F_t(S) \subseteq U$的$t \in J$所成的集合是开集，因为$S$紧。所以把$J$缩小后，$F$是流形$U$中的等距同痕。在$U$中应用第1部分，得到$U$的紧支集环境等距同痕，再用恒等映射将其延拓。

*第3部分。* 选取光滑的$\chi \colon M \to [0, 1]$，它在$A$的邻域内为$0$，在$O$之外为$1$。场$\chi V_t$仍满足@eq:tubn-track-field。若$F_t(x) \notin O$，则在该处$\chi = 1$；若$F_t(x)$不动，则两边都是$\mathbf{0}$。$\chi V_t$的流在$\chi = 0$处是常值的。
:::

该定理包含$\dim S = \dim M$的情形，例如一个闭球在$M$中移动。第2部分和第3部分可以一起使用。若$M$是带边界的流形$X$的内部，则$\Phi$可用恒等映射延拓到$X$。

::: corollary cor:tubn-complements (推论) {lean="none: Mathlib has no isotopies between smooth embeddings"}
设$S_0$和$S_1$是$M$的等距同痕紧子流形，可以带边界也可以不带边界。存在$M$的紧支集微分同胚，把$S_0$映到$S_1$上。特别地，$M \setminus S_0$和$M \setminus S_1$是微分同胚的。
:::

所以，补集的不变量（例如基本群）可以证明两个子流形不是等距同痕的。

::: example ex:tubn-two-knots (圆与三叶结)
圆在$\mathbb{R}^3$中的补集的基本群是$\mathbb{Z}$（@prop:svk-circle-complement）。三叶结的补集的基本群是$\langle x, y \mid x^2 = y^3 \rangle$（@prop:svk-trefoil），它不是阿贝尔群（@ex:svk-amalgam-23）。所以不存在从圆到三叶结的等距同痕。两条曲线都是$S^1$的像，且两个嵌入是同伦的，因为每个到$\mathbb{R}^3$的映射都与常值映射同伦。
:::

## 两种绕过假设的方法

两个假设都是必要的：$S$是紧的，且$F$对两个变量都光滑。例子中需要*长结*：一个光滑嵌入$k \colon \mathbb{R} \to \mathbb{R}^3$，满足在$|u| \geq 1$时$k(u) = (u, 0, 0)$，在$|u| \leq 1$时$|k(u)| \leq 1$，且其补集的基本群与三叶结补集的基本群相同。

这样的$k$存在。取$\mathbb{R}^3$中的一个三叶结，把其上一点$p$附近的一小段弧换成该点处切线段的一部分。若弧足够短，则曲线及其导数的变化都很小；由@thm:trnv-stability可知，从旧曲线到新曲线之间直线路径上的每条曲线都是嵌入。所以新曲线与三叶结等距同痕，它在$S^3 = \mathbb{R}^3 \cup \{\infty\}$中的补集有相同的基本群。反演$x \mapsto p + (x - p)/|x - p|^2$是$S^3$的微分同胚，交换$p$和$\infty$。它把该曲线映为一条过$\infty$的曲线，使其在一个球外是直线。经过相似变换和重新参数化后，这就是$\mathbb{R}^3$中的$k$，并且
$$ \mathbb{R}^3 \setminus k(\mathbb{R}) = S^3 \setminus (k(\mathbb{R}) \cup \{\infty\}) . $$ {#eq:tubn-long-knot}

::: example ex:tubn-long-knot (一个跑到远处的结)
对$t > 0$，令$F_t(u) = k(u - \tfrac1t) + (\tfrac1t, 0, 0)$；对$t \leq 0$，令$F_t(u) = (u, 0, 0)$。对$t > 0$，其像是长结，打结的部分在点$(\tfrac1t, 0, 0)$附近。在点$(u_0, 0) \in \mathbb{R} \times \mathbb{R}$附近，$t$较小时，打结的部分在远处：若$|u| \leq |u_0| + 1$且$\tfrac1t > |u_0| + 2$，则$F_t(u) = (u, 0, 0)$。所以$F$在$\mathbb{R} \times \mathbb{R}$上光滑，且每个$F_t$都是像为闭集的嵌入。这是从直线到长结的等距同痕。

直线的补集的基本群是$\mathbb{Z}$，因为去掉$x$轴的$\mathbb{R}^3$是一条直线与去掉一点的平面的乘积。$k(\mathbb{R})$的补集的基本群不是阿贝尔群。所以不存在$\mathbb{R}^3$的微分同胚把一个像映到另一个像，也不存在把$F_0$变成$F_1$的环境等距同痕。定理不适用，因为$S = \mathbb{R}$不紧。轨道上各点的速度随$t \to 0$无界增大。
:::

::: example ex:tubn-pulled-knot (被拉紧的结)
现在对$0 < t \leq 1$令$G_t(u) = t \, k(u/t)$，并令$G_0(u) = (u, 0, 0)$。打结的部分位于以$\mathbf{0}$为中心、半径为$t$的球内，如@fig:tubn-shrink所示。由于$|G_t(u) - (u, 0, 0)| \leq 2t$，映射$G$在$\mathbb{R} \times [0, 1]$上连续。每个$G_t$都是光滑嵌入。在单位球外不动，所以可以添上点$\infty$，得到圆在$S^3$中的一族嵌入。在$t = 1$时它是三叶结，在$t = 0$时它是大圆。不存在$S^3$的微分同胚把一个映到另一个，因为补集的基本群不同。

所以，紧的$S$的一族连续的光滑嵌入未必是等距同痕。问题出在$G$在$(0, 0)$处对两个变量不光滑。对每个$t > 0$，导数$\partial G_t/\partial u = k'(u/t)$取遍$k'$所取的值。所以它在$(0, 0)$处没有极限。
:::

::: figure fig:tubn-shrink {fig=g9-tubn-shrink width=1.0}
一个结被拉成一个点。对$t = 1$、$t = 1/2$、$t = 1/4$和$t = 0$，曲线$G_t$是长结的缩放副本。每条曲线都光滑，末端的直线也光滑。圆的半径是$t$。
:::

在维数$2$时，图示掩盖了这一点。平面上一条曲线若以同样方式缩小其摆动，最终也会成为直线，但那里的两条曲线可以通过另一种运动等距同痕。

::: check chk:tubn-isotopy
1. 令$F_t(x) = x + t(y - x)$把$\mathbb{R}^n$的点$x$移到$y$。@thm:tubn-isotopy-extension的第1部分延拓的是$\mathbb{R}^n$上的哪个场？从哪里延拓？
2. 为何$F_0(x)$和$F_1(x')$在$x \neq x'$时可以相等，而不与速度的唯一性矛盾？
3. $\mathbb{R}^3$中两条不相交的圆的环绕数是$1$。另一对圆的环绕数是$0$。是否存在把一对圆变成另一对圆的$S^1 \sqcup S^1$的等距同痕？
4. 在@ex:tubn-long-knot中，打结部分中间的点处速度$\partial F/\partial t$是多少？
:::
