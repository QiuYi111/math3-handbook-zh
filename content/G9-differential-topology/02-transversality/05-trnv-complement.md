---
title: 工作中的一般位置
---

空间中的曲线可以绕过一根线，但不能绕过一堵墙。一张跨越一个环的薄膜可以避开一个点，但不能避开一根线。本节对子流形证明这类事实。然后，在空间足够时，消除曲面的自交点。

## 补集

::: proposition prop:trnv-complement (子流形的补集) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$M$为无边的连通流形，设$Z \subseteq M$是余维数为$k$的子流形，且为闭集，并设$x_0 \in M \setminus Z$。子流形$Z$可能有无穷多个连通分支。

1. 若$k \geq 2$，则$M \setminus Z$连通，且包含映射给出一个满同态$\pi_1(M \setminus Z, x_0) \to \pi_1(M, x_0)$。
2. 若$k \geq 3$，则这个同态是同构。
:::

::: proof
*路径。* 设$k \geq 2$，设$a \colon [0, 1] \to M$是$M \setminus Z$中两点之间的一条路径。路径$a_1(t) = a(h(3t - 1))$与$a$路径同伦，且在$0$附近和$1$附近为常值，因此在那里光滑。由关于$A = \{0, 1\}$的@thm:trnv-whitney-approximation可知，存在光滑路径$a_2$，它与$a_1$路径同伦。在$C = \{0, 1\}$的点处，映射$a_2$及其边界映射都避开$Z$。因此@thm:trnv-extension给出一条路径$a_3 \pitchfork Z$，它与$a_2$路径同伦。由于$1 < k$，路径$a_3$避开$Z$。

连通流形是路径连通的。所以$M \setminus Z$中任意两点可由$M$中的一条路径相连，再由$M \setminus Z$中的一条路径相连。对于以$x_0$为基点的闭路，结论说明它的同伦类来自$\pi_1(M \setminus Z, x_0)$。这证明了陈述1。

*圆盘。* 设$k \geq 3$，设$a$是$M \setminus Z$中基于$x_0$的闭路，它在$\pi_1(M, x_0)$中是平凡的。在流形$M \setminus Z$中应用第一步，可使$a$光滑，且在$0$和$1$附近为常值。于是$\varphi(e^{2\pi i t}) = a(t)$是光滑映射$\varphi \colon S^1 \to M \setminus Z$。因为$a$平凡，$\varphi$可延拓为连续映射$u \colon D^2 \to M$（@prop:htpy-nullhomotopic-extends）。该映射
$$ u_1(x) = \begin{cases} u(2x) & \text{if } |x| \leq 1/2, \\ \varphi(x/|x|) & \text{if } |x| \geq 1/2 \end{cases} $$
在$D^2$上连续，并且当$|x| > 1/2$时是光滑的。由定理@thm:trnv-whitney-approximation（取$A = \{ |x| \geq 3/4 \}$），存在光滑映射$u_2 \colon D^2 \to M$，它在$S^1$上等于$\varphi$。在$C = S^1$上，映射$u_2$和$\partial u_2$的值都避开$Z$。所以@thm:trnv-extension给出$u_3 \pitchfork Z$，使得$u_3 = \varphi$在$S^1$上成立。因为$2 < k$，映射$u_3$的值避开$Z$。所以$\varphi$可以延拓为映射$D^2 \to M \setminus Z$。回路$a$是$u_3$之下回路$t \mapsto e^{2\pi i t}$的像，而该回路位于$D^2$中，是平凡的。所以$a$在$\pi_1(M \setminus Z, x_0)$中是平凡的。
:::

两个界限都是锐的。$\mathbb{R}^n$中的球面$S^{n-1}$余维数为$1$，并且使空间不连通。对于陈述2，设$Z$是$S^3 = \mathbb{R}^3 \cup \{\infty\}$中的一个圆，其余维数为$2$。在$\mathbb{R}^3$中，它的补集的群是$\mathbb{Z}$（@prop:svk-circle-complement）。这个空间是$S^3 \setminus Z$去掉点$\infty$。一个点的余维数是$3$，因此由陈述2，$S^3 \setminus Z$的群也是$\mathbb{Z}$。但$\pi_1(S^3)$是平凡的（@prop:fgrp-sphere）。

## 曲线的双点

设$f \colon S^1 \to \mathbb{R}^n$光滑。双点是一对$x \neq y$，满足$f(x) = f(y)$。对$x \in S^1 \subset \mathbb{R}^2$，用小的线性映射$L \colon \mathbb{R}^2 \to \mathbb{R}^n$把$f$变为$f_L(x) = f(x) + Lx$。在满足$x \neq y$的对$(x, y)$上——这是一个维数为$2$的流形——考虑$d(x, y, L) = f(x) - f(y) + L(x - y)$。对于固定的$x \neq y$，映射$L \mapsto L(x - y)$是到$\mathbb{R}^n$的满射。所以$d$是淹没。由@prop:pou-parametric，对几乎所有的$L$，映射$d(\cdot, \cdot, L)$以$\mathbf{0}$为正则值。对于$n \geq 3$，这意味着它避开$\mathbf{0}$，因为$2 < n$。所以$f_L$是单射，$\mathbb{R}^3$中相交的两条弧可经微小改变分开，如@fig:trnv-double-point所示。对于$n = 2$，双点是孤立的对，微小改变不会去掉它们。例如，八字形$(\sin t, \sin 2t)$在$t = 0$和$t = \pi$两处经过$\mathbf{0}$，速度分别为$(1, 2)$和$(-1, 2)$。所以$(x, y) \mapsto f(x) - f(y)$在该处的导数可逆。由隐函数定理，对每个足够小的$L$，$f_L$在附近都有一个双点。

::: figure fig:trnv-double-point {fig=g9-trnv-double-point width=0.95}
$\mathbb{R}^3$中的两幅图。(a) 一个曲面的两片沿一条曲线相交。微小改变会移动这条曲线，但去不掉它，因为$2 + 2 > 3$。(b) 一条曲线的两条弧在一点相交。对其中一条弧作微小改变（用虚线表示），可把它们分开，因为$1 + 1 < 3$。
:::

维数为$s$的流形，其点对构成维数为$2s$的流形。$\mathbb{R}^3$中的曲面，其双点形成曲线；在维数$4$时双点孤立。从维数$5$起，双点可以消去。

## 曲面可以嵌入

::: proposition prop:trnv-discs (五维及更高维空间中的曲面) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$S$是紧致曲面，可以带边界也可以不带边界；设$N$是无边流形，维数为$n \geq 5$；设$f \colon S \to N$连续。假设$f$在$\partial S$的一个开邻域$V$上是光滑的单射浸入。设$\delta > 0$。那么$f$同伦于一个光滑嵌入$g$，同伦在$\partial S$的一个邻域上保持不动，且与$f$的距离始终不超过$\delta$。

又设$Z_1, \dots, Z_r$是$N$的子流形，余维至少为$3$，并假设$f(V \setminus \partial S)$避开它们。那么可选$g$，使$g(S \setminus \partial S)$也避开它们。
:::

第九章需要第二部分。有一个$S$，其边界位于给定的子流形上，而其余部分必须远离这些子流形。

::: proof
*计划。* 我们用一族形变来推动$f$，这族形变能独立移动两个不同的点，并能转动每点处的切平面。$S$的单位切向量构成一个维数为$3$的集合，点对构成一个维数为$4$的集合。这两个数都小于$5$。

*准备。* 用@thm:trnv-whitney-approximation，以$V$中$\partial S$的一个闭邻域作为集合$A$，取$\delta/2$，先作一次同伦使$f$光滑。把$V$缩小，使$f$在那里不变。设$\gamma \colon S \to [0, 1]$光滑，在$\partial S$的一个邻域上等于$0$，在$S \setminus V$上等于$1$。设$j \colon S \to \mathbb{R}^q$是单射浸入。@eq:pou-compact-embedding的映射也是单射浸入，对带边曲面也成立。参数是从$\mathbb{R}^q$到$\mathbb{R}^K$的仿射映射$\sigma(\mathbf{u}) = \mathbf{a} + L\mathbf{u}$，满足在$S$上$|\sigma(j(x))| < 1$。它们构成一个向量空间中的开集$\Pi$。按@eq:trnv-family中的$\rho$和$\eta$，对新的$f$和$\delta/2$，令
$$ f_\sigma(x) = \rho\bigl( f(x) + \eta(x) \gamma(x)^2 \sigma(j(x)) \bigr) . $$ {#eq:trnv-affine-family}
设$S' = \{ x \in S : \gamma(x) > 0 \}$，这是没有边界点的开集。对于$x \notin S'$，有$x \in V$、$f_\sigma(x) = f(x)$和$d(f_\sigma)_x = df_x$，因为$\gamma^2$在$x$处的导数为$0$。

*浸入。* 设$T$是满足$x \in S'$、$v \in T_xS$和$|v| = 1$的对$(x, v)$构成的流形，其中取$dj_x(v)$的长度。它的维数是$3$。考虑映射$T \times \Pi \to TN$，它把$(x, v, \sigma)$映到$d(f_\sigma)_x(v)$。假设这个向量在某个$(x, v, \sigma)$处为$0$，并设$y = f_\sigma(x)$。用仿射映射$\tau$改变$\sigma$，其中$\tau(j(x)) = \mathbf{0}$，线性部分为$\Lambda$。那么$f_\sigma(x)$不变，取$d\rho$的点也不变。含$\eta \gamma^2$导数的项带有因子$\tau(j(x)) = \mathbf{0}$。所以$d(f_\sigma)_x(v)$改变$\eta(x) \gamma(x)^2 \, d\rho( \Lambda \, dj_x(v) )$。由于$dj_x(v) \neq \mathbf{0}$，且$d\rho$是到$T_yN$的满射，这些改变充满$T_yN$。所以微分的像包含沿$TN$的纤维$T_yN$的所有向量。它与零截面的切空间一起张成$TN$的切空间。因此该映射与零截面横截，而零截面在$TN$中的余维为$n$。由@prop:pou-parametric，对几乎所有的$\sigma$，映射$T \to TN$与零截面横截。由于$3 < n$，它避开零截面。所以$f_\sigma$在$S'$上是浸入，在$S$的其余部分上也是浸入，因为$f$是浸入。

*单射性。* 设$Q$是$S$中不同点对$(x, y)$的集合，其中$x \in S'$。其中满足$y \notin \partial S$的部分$Q_1$是维数为$4$的流形，满足$y \in \partial S$的部分$Q_2$是维数为$3$的流形。我们来证明映射$(x, y, \sigma) \mapsto (f_\sigma(x), f_\sigma(y))$在$Q_1 \times \Pi$上和$Q_2 \times \Pi$上与$N \times N$的对角线$\Delta$横截。设$f_\sigma(x) = f_\sigma(y) = w$。因为$j(x) \neq j(y)$，存在仿射映射$\tau$，满足$\tau(j(y)) = \mathbf{0}$，并且在$j(x)$处可取任意给定值。用这类映射改变$\sigma$会保持$f_\sigma(y)$，并在$T_wN$的每个方向上移动$f_\sigma(x)$。所以微分的像包含$T_wN \times \{\mathbf{0}\}$，它与$T\Delta$一起张成$T_wN \times T_wN$。$\Delta$的余维为$n > 4$。所以对几乎所有的$\sigma$，$Q$中不存在满足$f_\sigma(x) = f_\sigma(y)$的对。对于$S'$外的两点，有$f_\sigma = f$，且两点都在$V$中，而$f$在那里是单射。

*结束。* 在$S' \times \Pi$上，映射$(x, \sigma) \mapsto f_\sigma(x)$是淹没。所以对几乎所有的$\sigma$，它与$S'$上的每个$Z_i$横截，并且避开$Z_i$，因为$2 < 3$。不属于$\partial S$的$S \setminus S'$中的点位于$V \setminus \partial S$，而$f$在那里避开$Z_i$。选取对所有条件都适用的$\sigma$，并令$g = f_\sigma$。由于$S$紧致，单射浸入$g$是其像上的同胚，因此是嵌入。G4 对无边流形陈述了这一结论（@thm:sie-proper-embedding），此处的证明相同。同伦先取准备阶段的那一个，然后取$f_{h(t)\sigma}$。每一部分移动点的距离都小于$\delta/2$。
:::

只要$n \geq 2s + 1$，且每个$Z_i$的余维大于$s$，这个证明对任意维数$s$的紧致$S$都成立。对于$n = 4$，它仍给出带孤立双点的曲面的浸入，然后就到此为止。第九章在强假设下成对消去双点。

::: check chk:trnv-complement
1. 设$L$是$\mathbb{R}^n$中的一条直线。对于哪些$n$，$\mathbb{R}^n \setminus L$是连通的？对于哪些$n$，它是单连通的？
2. @prop:trnv-complement的证明在哪里用到$Z$是闭集？
3. 在证明@prop:trnv-discs时，为什么平移形式的$\sigma = \mathbf{a}$不足以分离两个点？
:::
