---
title: 变形定理
---

立方体网格在一个球内只有有限多个面。我们把电流移到$m$维面上，并控制移动的代价。本节是全章证明最长的一节。初读时可先用@thm:fefl-deformation，然后接着读@sec:fefl-isoperimetric。

## 通往骨架的映射

边长为$\varepsilon$的 *网格* 由立方体$\varepsilon (z + [0, 1]^n)$组成，其中$z \in \mathbb{Z}^n$，并包括这些立方体的面。*$m$-骨架* 是所有$m$维面的并。它包含至少有$n - m$个坐标属于$\varepsilon \mathbb{Z}$的点。每个$m$维面$F$平行于$m$个坐标轴，且$[\![F]\!]$取这些轴按自然顺序的定向。

设$\varepsilon = 1$和$1 \le m \le n - 1$。当$m = 1$时，在正方形中可以从中心投影：除中心外的每个点$x$沿从中心指向边的射线移动。一般地，把每个坐标写成$x_i = k_i + \frac12 + u_i$，其中$k_i \in \mathbb{Z}$和$|u_i| \le \frac12$。设$\lambda(x)$是数$|u_1|, \dots, |u_n|$中第$(m+1)$小的数的两倍，所以$0 \le \lambda \le 1$。对$\lambda(x) > 0$，设
$$ \psi(x)_i = k_i + \tfrac12 + \max \Big( -\tfrac12, \, \min \Big( \tfrac12, \, \frac{u_i}{\lambda(x)} \Big) \Big) . $$ {#eq:fefl-retraction}
于是我们把立方体从中心拉伸$\frac{1}{\lambda}$倍，并把每个坐标截到边界处。如果$x_i \in \mathbb{Z}$，那么$k_i$有两种选择，而且两种都给出$\psi(x)_i = x_i$。

::: lemma lem:fefl-retraction (到骨架的映射) {lean="none: Mathlib has no currents, and we use this map only for them"}

1. 若$\lambda(x) > 0$，则点$\psi(x)$属于$m$-骨架，也属于每个包含$x$的面，并且$|\psi(x) - x| \le \frac12 \sqrt n$。若$x$属于$m$-骨架，则$\psi(x) = x$。
2. 函数$\lambda$的利普希茨常数是$2$。在集合$\{\lambda \ge r\}$上，其中$0 < r \le 1$，映射$\psi$的利普希茨常数是$\frac{2 \sqrt n}{r}$。
3. $\int_{[0, 1]^n} \lambda(x)^{-m} \, dx \le 1 + m \binom{n}{m+1}$.
:::

::: proof
1. 至多有$m$个$|u_i|$小于$\frac12 \lambda(x)$。$\psi(x)$的其他坐标都在边界处，所以都是整数。每个坐标都留在$[k_i, k_i + 1]$内，且在其所在中线的同一侧，所以至多移动$\frac12$。若$x$在$m$-骨架中，则$|u_i|$中至少有$n - m$个等于$\frac12$。所以$\lambda(x) = 1$，什么也不移动。

2. 数$|u_i|$是$x_i$到$\frac12 + \mathbb{Z}$的距离，所以它的利普希茨常数是$1$。如果$n$个数每个至多变化$\delta$，那么其中第$(m+1)$小的数至多变化$\delta$。这证明了关于$\lambda$的断言。坐标$\psi(x)_i$是$x_i$和$\lambda(x)$在凸集$\mathbb{R} \times [r, 1]$上的函数。这个函数连续且分段光滑。它对$x_i$的导数至多为$\frac1r$。它对$\lambda$的导数至多为$\frac{|u_i|}{\lambda^2} \le \frac{1}{2r}$，因为当$|u_i| > \frac \lambda2$时它为$0$。所以$|\psi(x)_i - \psi(y)_i| \le \big( \frac1r + \frac{2}{2r} \big) |x - y|$。

3. 设 $0 < t \le 1$。若 $\lambda(x) < t$，则对至少 $m + 1$个索引 $i$有 $|u_i| < \frac t2$。对于每组选择的 $m + 1$个索引，该集合在单位立方体中的测度为 $t^{m+1}$。因此 $|\{ \lambda < t \}| \le \binom{n}{m+1} t^{m+1}$，且
$$ \int_{[0, 1]^n} \lambda^{-m} \, dx = \int_0^\infty \big| \{ \lambda^{-m} > s \} \big| \, ds \le 1 + \binom{n}{m+1} \int_1^\infty s^{-(m+1)/m} \, ds = 1 + m \binom{n}{m+1} . $$ {#eq:fefl-average}
:::

满足$\lambda = 0$的点构成对偶骨架，其维数为$n - m - 1$。当$n = 2$且$m = 1$时，这些点是正方形的中心。在它们附近，$\psi$会无界地拉伸（@fig:fefl-center）。给定的电流可能位于这些点附近。但第3部分说，这种拉伸的$m$次幂可积。所以对大多数网格位置，它造成的损害很小。

::: figure fig:fefl-center {fig=n20-fefl-center width=0.95}
从正方形中心向其边界的投影。（a）一条远离中心的短曲线，其像也短。（b）同一条曲线靠近中心时，会绕过边界的一半。
:::

::: example ex:fefl-circle-grid (网格上的圆)
设$n = 2$和$m = 1$，并取边长为$\varepsilon = \frac12$、一个顶点在$0$的网格。设$T$为以$0$为圆心、逆时针方向的单位圆。沿@fig:fefl-deformation在第一象限的弧段前进。在正方形$[\frac12, 1] \times [0, \frac12]$中，该弧段经过圆心的右侧。因此它的像沿右边上升到$(1, \frac12)$，再沿上边前进。在正方形$[\frac12, 1]^2$中，圆心$(\frac34, \frac34)$到$0$的距离为$1.06$，所以该弧段经过另一侧。它的像沿下边前进到$(\frac12, \frac12)$，再沿左边上升。这个像的四分之一以$(1, 0), (1, \frac12), (\frac12, \frac12), (\frac12, 1), (0, 1)$为顶点。

所以$\psi_\# T = P$是$16$条边的和，每条边的重数为$1$，且$\mathbf{M}(P) = 8$。这等于$1.27$乘以$\mathbf{M}(T) = 2\pi$。$P$的多边形面积为$3$。这里$R$是$[\![D]\!]$减去这个多边形。它的质量是对称差的面积，即$0.489$，且$S = 0$。
:::

::: figure fig:fefl-deformation {fig=n20-fefl-deformation width=0.95}
(a) 边长为$\frac12$的网格上的单位圆。圆点是各正方形的中心。 (b) 边上的像$P$。电流$R$位于两条曲线之间的区域内。
:::

## 定理

::: theorem thm:fefl-deformation (变形定理) {lean="none: Mathlib has no currents"}
设$1 \le m \le n - 1$。存在一个常数$c = c(n, m)$，具有如下性质。设$T$是$\mathbb{R}^n$上支集紧的$m$维正常电流，并设$\varepsilon > 0$。则$T = P + \partial R + S$，其中$P = \sum_F p_F [\![F]\!]$是边长为$\varepsilon$的网格的$m$个面上的有限和，系数为实数$p_F$，而$R$和$S$分别是维数为$m + 1$和$m$的正常电流，且
$$ \mathbf{M}(P) \le c \, \mathbf{M}(T) , \quad \mathbf{M}(\partial P) \le c \, \mathbf{M}(\partial T) , \quad \mathbf{M}(R) \le c \, \varepsilon \, \mathbf{M}(T) , \quad \mathbf{M}(S) \le c \, \varepsilon \, \mathbf{M}(\partial T) . $$ {#eq:fefl-deformation}
$P$、$R$和$S$的支集位于$\operatorname{supp} T$的闭$2 \sqrt n \, \varepsilon$-邻域内。如果$T$是整的，那么所有$p_F$都是整数，且$P$、$R$和$S$也是整的。
:::

这是**变形定理**。数$\varepsilon$可以任意选取，而$\mathbf{M}(P)$的上界与它无关。证明分三步：选择网格的一个良好位置；用$\psi$推动$T$；使每个面上的重数为常数。最后一步需要一个关于函数的事实。

::: lemma lem:fefl-cube (立方体中的振荡) {lean="none: Mathlib has no functions of bounded variation of several variables"}
设$Q = (0, 1)^m$和$u \in BV(Q)$。则$\int_Q \int_Q |u(x) - u(y)| \, dx \, dy \le m \, |Du|(Q)$。
:::

::: proof
由@thm:fper-approximation可知，只需对满足$\int_Q |\nabla u| \, dx < \infty$的光滑$u$证明此结论。从$x$到$y$分$m$步进行，每步改变一个坐标。在第$i$步中，其余坐标保持不变，而$u$的变化至多是$|\partial_i u|$沿该直线的积分。对$x$和$y$积分。第$i$步至多给出$\int_Q |\partial_i u| \, dx$。
:::

::: proof {of=thm:fefl-deformation}
伸缩变换$x \mapsto x / \varepsilon$将$k$维电流的质量乘以$\varepsilon^{-k}$。所以可以假设$\varepsilon = 1$。

*第一步：位置。* 由于$\lambda$在每个坐标上的周期为$1$，所以对每个$x$，$\int_{[-1/2, 1/2]^n} \lambda(x - a)^{-m} \, da$就是@lem:fefl-retraction第3部分中的数。由托内利定理（@thm:fub-tonelli），$\int \lambda(x - a)^{-m} \, d\lVert T \rVert$在$a$上的平均值至多为$c \, \mathbf{M}(T)$，$\partial T$也是如此。一个非负函数$\ge 0$至多在三分之一的$a$上大于其平均值的$3$倍。所以存在一个$a$，使得$\ell(x) = \lambda(x - a)$满足
$$ \int \ell^{-m} \, d\lVert T \rVert \le c \, \mathbf{M}(T) , \qquad \int \ell^{-m} \, d\lVert \partial T \rVert \le c \, \mathbf{M}(\partial T) . $$ {#eq:fefl-good-position}
特别地，$\{\ell = 0\}$的两个测度都是$0$。固定这个$a$，令$\varphi(x) = \psi(x - a)$。这个映射的值在$m$-骨架中，且$|\varphi(x) - x| \le \frac12 \sqrt n + |a| \le \sqrt n$。

*第二步：推动。* 映射$\varphi$在$\{\ell = 0\}$附近不是利普希茨的，所以把$T$切成层。由@eq:curr-slicing取$L = 2$可知，对每个$j \ge 0$，存在数$r_j \in [2^{-j-1}, 2^{-j}]$满足
$$ \mathbf{M}(\langle T, \ell, r_j \rangle) \le 2^{j+2} \, \lVert T \rVert \big( \{ \ell \le 2^{-j} \} \big) , $$ {#eq:fefl-small-slice}
使得$T \llcorner \{\ell \le r_j\}$和$(\partial T) \llcorner \{\ell \le r_j\}$是正常的。设$A_0 = \{ \ell > r_0 \}$，并对$j \ge 1$设$A_j = \{ r_j < \ell \le r_{j-1} \}$。在$A_j$上有$r_j \ge \frac14 \ell$，所以$\varphi$在$A_j$的闭包上的利普希茨常数为$\frac{2 \sqrt n}{r_j}$，在$A_j$上为$\frac{2 \sqrt n}{r_j} \le \frac{8 \sqrt n}{\ell}$。由@prop:curr-lipschitz-image
$$ \sum_j \mathbf{M}( \varphi_\#(T \llcorner A_j) ) \le \sum_j c \int_{A_j} \ell^{-m} \, d\lVert T \rVert \le c \, \mathbf{M}(T) . $$ {#eq:fefl-layers}
对$\partial T$也有同样的结论，指数为$m - 1$，且$\ell^{-(m-1)} \le \ell^{-m}$。

设$T_J = T \llcorner \{ \ell > r_J \}$，它是前$J + 1$层之和。由切片的定义，$\partial T_J = (\partial T) \llcorner \{ \ell > r_J \} - \langle T, \ell, r_J \rangle$。设$h(t, x) = (1 - t) x + t \varphi(x)$。同伦公式@eq:curr-homotopy给出
$$ T_J = \varphi_\# T_J - \partial h_\#( [\![0, 1]\!] \times T_J ) - h_\#( [\![0, 1]\!] \times \partial T_J ) . $$ {#eq:fefl-push}
我们设 $J \to \infty$。切片消失：由 @eq:fefl-small-slice 和 $2^J \le \frac{1}{r_J}$，该切片的 $\varphi_\#$ 以及它扫过的电流，质量均至多为
$$ c \, r_J^{-(m-1)} \, \mathbf{M}( \langle T, \ell, r_J \rangle ) \le c \, r_J^{-m} \, \lVert T \rVert \big( \{ \ell \le 2^{-J} \} \big) \le c \int_{ \{ \ell \le 2^{-J} \} } \ell^{-m} \, d\lVert T \rVert \to 0 , $$
因为在这个集合上$\ell \le 2^{-J} \le 2 r_J$。其余部分的@eq:fefl-push按质量收敛。对$\varphi_\# T_J$而言，这就是@eq:fefl-layers。由@eq:curr-affine-homotopy可知，层$T \llcorner A_j$或$(\partial T) \llcorner A_j$扫出的电流至多为其像的界的$\sqrt n$倍。所以
$$ T = P_0 + \partial R + S_0 , \quad \mathbf{M}(P_0) + \mathbf{M}(R) \le c \, \mathbf{M}(T) , \quad \mathbf{M}(\partial P_0) + \mathbf{M}(S_0) \le c \, \mathbf{M}(\partial T) , $$ {#eq:fefl-first-form}
其中$P_0 = \lim \varphi_\# T_J$的支集在$m$-骨架中。$\partial P_0 = \lim \varphi_\# \partial T_J$的界来自$\partial T$的各层。

*第三步：常重数。* 设$F$是$m$-面，其相对内部为$F^\circ$，$V$是它的平面，$\pi$是到$V$的正交投影。设$\zeta$是光滑函数，其紧支集与$m$-骨架的交集只在$F^\circ$中。则$P_0 \llcorner \zeta$是正常的，且映射$\pi$和$x \mapsto x$在其支集上一致。由@prop:curr-lipschitz-image，$\pi_\#(P_0 \llcorner \zeta) = P_0 \llcorner \zeta$。所以在$F^\circ$附近，电流$P_0$是平面$V$中的电流。由@thm:curr-top-dimension，它在那里是$[\![F]\!] \llcorner u_F$，且$u_F \in BV(F^\circ)$和$|Du_F| = \lVert \partial P_0 \rVert$在$F^\circ$上成立。$(m-1)$-骨架的测度为$\mathcal{H}^m = 0$，所以它不增加任何东西（@thm:curr-absolute）。所以$P_0 = \sum_F [\![F]\!] \llcorner u_F$。

由@lem:fefl-cube，$\int_F |u_F(x) - u_F(y)| \, dx$在$y \in F$上的平均值至多为$m \, |Du_F|(F^\circ)$。$|u_F(y)|$的平均值是$\int_F |u_F| \, dx$。所以存在点$y \in F$，使这两个数都不超过它们各自平均值的$3$倍。令$p_F = u_F(y)$；若$u_F = 0$，则令$p_F = 0$。于是
$$ |p_F| \le 3 \int_F |u_F| \, dx , \qquad \int_F |u_F - p_F| \, dx \le 3m \, |Du_F|(F^\circ) . $$ {#eq:fefl-face-value}
设 $P = \sum_F p_F [\![F]\!]$ 和 $S = S_0 + (P_0 - P)$。对 $F$ 求和得 $\mathbf{M}(P) \le 3 \, \mathbf{M}(P_0)$ 和 $\mathbf{M}(P_0 - P) \le 3m \, \mathbf{M}(\partial P_0)$。因此 $P$、$R$ 和 $S$ 的界成立。

*$P$的边界。* 在$(m-1)$-面写上$\partial P = \sum_G q_G [\![G]\!]$。设$B_G$是围绕$G$中心、半径为$\frac14$的球，设$dx^G$是$G$各轴的$dx^i$的乘积。取$\zeta \in C_c^\infty(B_G)$与$\int_G \zeta = 1$和$\omega = \zeta \, dx^G$，所有$G$的$\zeta$形状相同。该球仅与包含$G$的面相交。所以
$$ |q_G| = |\partial P(\omega)| = |\partial P_0(\omega) - (P_0 - P)(d\omega)| \le c \, \lVert \partial P_0 \rVert (B_G) + c \sum_{F \supset G} |Du_F|(F^\circ) . $$
这些球互不相交，且每个$F$包含$2m$个面$G$。对$G$求和得$\mathbf{M}(\partial P) \le c \, \mathbf{M}(\partial P_0) \le c \, \mathbf{M}(\partial T)$。所以$P$是正常的，于是$\partial S = \partial T - \partial P$和$\partial R = T - P - S$的质量有限。

*支集。* 点移动的距离至多为$\sqrt n$，一个面的直径至多为$\sqrt n$。

*整电流。* 设$T$是整的。层$T \llcorner A_j$和$(\partial T) \llcorner A_j$是可求长的正常电流，所以它们的像以及它们扫出的电流都是可求长的（@prop:curr-rectifiable-image）。这些和按质量收敛，支集都在同一个紧集内，所以$P_0$、$R$和$S_0$是可求长的。于是$u_F$的值几乎处处为整数，选取$y$使$u_F(y) \in \mathbb{Z}$。所以$P$是整电流，$S$可求长，$\partial S = \partial T - \partial P$和$\partial R = T - P - S$也可求长。
:::

当$m = n$时无需推动。用$P_0 = T$进行第3步，得到$T = P + S$，其中$R = 0$，且界相同。当$m = 0$时，设$T$是有限个点按实数重数相加所得。把每个点沿线段移到最近的顶点。则$T = P + \partial R$，其中$\mathbf{M}(P) \le \mathbf{M}(T)$和$\mathbf{M}(R) \le \sqrt n \, \varepsilon \, \mathbf{M}(T)$。

::: pitfall pit:fefl-close
定理并未断言$P$在质量意义上接近$T$。例如对@ex:fefl-circle-grid的圆，推动得到的是边长为$\frac1N$的每个网格中质量为$8$，而非$2\pi$，因为边只有两个方向。差$T - P$只在平坦范数意义下小：$\mathbf{F}(T - P) \le c \, \varepsilon \, (\mathbf{M}(T) + \mathbf{M}(\partial T))$。
:::

::: check chk:fefl-deformation
1. 设$n = 3$和$m = 2$。对$x = (0.6, 0.7, 0.9)$计算$\lambda(x)$和$\psi(x)$。$\psi(x)$位于哪个面上？
2. 在维数$m$时，证明利用了$\lambda^{-m}$可积。为什么$\lambda^{-(m+1)}$在单位立方体上不可积？
3. 该定理在 $\partial T = 0$ 成立时对 $S$ 说了什么？当 $\mathbf{M}(T)$ 相对于 $\varepsilon^m$ 较小，且 $T$ 为整数时，该定理对 $P$ 说了什么？
:::
