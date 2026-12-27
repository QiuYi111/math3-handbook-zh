---
title: 超额与 Lipschitz 逼近
---

从现在起$m < n$。本节和下一节的目标是 Allard 定理。如果一个平均曲率有界的整变分测度在一个球内接近一个重数为$1$的平面，那么在更小的球内它是一个光滑图形。我们需要一个量来刻画“接近平面”。有两个好的选择：切平面的倾斜和平面上的高度。@fig:vrfd-excess表明二者可以不同。

::: definition def:vrfd-excess (倾斜超额) {lean="none: Mathlib has no varifolds"}
设$V$是$U$中的变分测度，设$B(x, r) \subset U$和$T \in \mathbf{G}(n, m)$。$V$在$B(x, r)$中关于$T$的**倾斜超额**是
$$ E(x, r, T) = r^{-m} \int_{B(x, r) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV(y, S) . $$ {#eq:vrfd-excess}
:::

若球的质量有限，则$E(x, r, T)$连续地依赖于$T$，所以它在紧集$\mathbf{G}(n, m)$上取得最小值（见@exr:vrfd-best-plane）。超额在伸缩下不变：$V$在$B(x, r)$中与$(\eta_{x,r})_\# V$在$B(0, 1)$中相同。若$B(y, s) \subset B(x, r)$，则$E(y, s, T) \le (\frac rs)^m E(x, r, T)$。平均曲率的界$\Lambda$经过伸缩后变为$\Lambda r$。因此在证明中可以取$x = 0$和$r = 1$。

::: figure fig:vrfd-excess {fig=n20-vrfd-excess width=0.95}
(a) 球内的一条近乎平直的曲线和一条直线$T$。除一个因子外，超额是$|P_S - P_T|^2 = 2 \sin^2 \beta$的平均值，其中$\beta$是切线与$T$的夹角。(b) 处处高度很小，但切线很陡。对平均曲率有界的曲面，@lem:vrfd-caccioppoli排除了这种情况。
:::

::: example ex:vrfd-saddle (鞍面的超额)
设$M$是$u = \varepsilon x_1 x_2$在$\mathbb{R}^3$中的图像，设$T$是平面$x_3 = 0$。取单位法向量$N = \frac{(-\nabla u, 1)}{\sqrt{1 + |\nabla u|^2}}$，得到$|P_S - P_T|^2 = 2 - 2 N_3^2 = \frac{2 |\nabla u|^2}{1 + |\nabla u|^2}$。面积元是$\sqrt{1 + |\nabla u|^2}$，且$|\nabla u| = \varepsilon |x|$。所以
$$ E(0, r, T) = r^{-2} \int_{\{ |x|^2 + u^2 < r^2 \}} \frac{2 \varepsilon^2 |x|^2}{\sqrt{1 + \varepsilon^2 |x|^2}} \, dx \approx r^{-2} \cdot 2 \varepsilon^2 \cdot 2\pi \frac{r^4}{4} = \pi \varepsilon^2 r^2 $$ {#eq:vrfd-saddle}
精确到$\varepsilon^2$的一阶。当$r = 1$时，程序`SaddleExcess`给出：当$\varepsilon = 0.1$时$0.994 \, \pi \varepsilon^2$，当$\varepsilon = 0.01$时$1.000 \, \pi \varepsilon^2$。因子$r^2$是光滑曲面与其切平面的典型特征。在下一节中，我们对所有超额很小的曲面，都得到几乎相同的衰减速度。
:::

## 倾斜由高度控制

::: lemma lem:vrfd-caccioppoli (Caccioppoli 不等式) {lean="none: Mathlib has no varifolds"}
设$V$在$B(x, r)$中的平均曲率以$\Lambda$为界。对任意$T \in \mathbf{G}(n, m)$和$z \in \mathbb{R}^n$，
$$ E \big( x, \tfrac r2, T \big) \le 2^m \Big( \frac{146}{r^{m+2}} \int_{B(x, r)} |P_{T^\perp}(y - z)|^2 \, d\lVert V \rVert(y) + 2 \Lambda^2 r^2 \cdot \frac{\lVert V \rVert(B(x, r))}{r^m} \Big) . $$ {#eq:vrfd-caccioppoli}
:::

::: proof
设$\varphi \in C_c^1(B(x, r))$满足$0 \le \varphi \le 1$，在$B(x, \frac r2)$上$\varphi = 1$，且$|\nabla \varphi| \le \frac3r$。令$w(y) = P_{T^\perp}(y - z)$，并取向量场$X = \varphi^2 w$。其导数为$\varphi^2 P_{T^\perp} + 2 \varphi \, w \otimes \nabla \varphi$。由@eq:vrfd-plane-distance，
$$ \operatorname{div}_S X = \varphi^2 \operatorname{tr}(P_S P_{T^\perp}) + 2 \varphi \, \nabla \varphi \cdot P_S w = \tfrac12 \varphi^2 |P_S - P_T|^2 + 2 \varphi \, \nabla \varphi \cdot P_S w . $$ {#eq:vrfd-height-field}
由于$P_T w = 0$，我们有$P_S w = (P_S - P_T) w$和$|P_S w| \le |P_S - P_T| \, |w|$。结合@eq:vrfd-bounded-curvature，得到
$$ \begin{aligned} \tfrac12 \int \varphi^2 |P_S - P_T|^2 \, dV &\le 2 \int \varphi |\nabla \varphi| \, |P_S - P_T| \, |w| \, dV + \Lambda \int \varphi^2 |w| \, d\lVert V \rVert \\ &\le \tfrac14 \int \varphi^2 |P_S - P_T|^2 \, dV + 4 \int |\nabla \varphi|^2 |w|^2 \, d\lVert V \rVert + \Lambda \int \varphi^2 |w| \, d\lVert V \rVert . \end{aligned} $$
减去右边的第一项，乘以$4$，再用$4 \Lambda |w| \le 2 \Lambda^2 r^2 + 2 r^{-2} |w|^2$。$\varphi^2 |P_S - P_T|^2$的积分至多为$(144 + 2) r^{-2} \int_{B(x, r)} |w|^2 \, d\lVert V \rVert + 2 \Lambda^2 r^2 \lVert V \rVert(B(x, r))$。除以$(\frac r2)^m$。
:::

证明与调和函数的证明相同，只是用$w$代替解。对小斜率的图形，高度就是解。@eq:vrfd-height-field说明了为什么倾斜的平方出现时不带误差项：坐标函数在静止变分测度上是调和的。

## 近乎平坦的球

下一个引理汇集了我们需要从紧性得到的内容。它说明：超额小、质量小的变分测度，在忽略尺度为$\varepsilon r$的细节时看起来像一个圆盘。其中的常数$\delta$不显式。

::: lemma lem:vrfd-flat (近乎平坦的球) {lean="none: Mathlib has no varifolds"}
对每个$\varepsilon \in (0, \frac14)$，存在一个$\delta = \delta(n, m, \varepsilon) \in (0, 1)$，具有如下性质。设$V$是$B(x, r)$中的整变分测度，其平均曲率以$\Lambda$为界。设$M$是$\lVert V \rVert$的支集，设$x \in M$，并且
$$ \Lambda r \le \delta , \qquad \lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m , \qquad E(x, r, T) \le \delta . $$ {#eq:vrfd-flat-hypothesis}

1. 若$y \in M$且$|y - x| \le (1 - \varepsilon) r$，则$|P_{T^\perp}(y - x)| \le \varepsilon r$。
2. 若$z \in x + T$且$|z - x| \le (1 - \varepsilon) r$，则存在$y \in M$满足$|y - z| \le \varepsilon r$。
3. 若$y \in M$满足$|y - x| \le \frac34 r$且$0 < s \le \frac r8$，则$\lVert V \rVert(B(y, s)) \le (1 + \varepsilon) \, \omega_m s^m$。
:::

::: proof
取$x = 0$和$r = 1$，并旋转，使$T$始终是同一个平面。假设对某个$\varepsilon$不存在$\delta$。则存在变分测度$V_j$，对$\delta = \frac1j$满足@eq:vrfd-flat-hypothesis，使三个结论之一不成立，并且可以假设总是不行的那一个。令$\mu_j = \lVert V_j \rVert$，并设$M_j$是其支集。

*极限。* 由@thm:vrfd-compactness，一个子列在$B(0, 1)$中收敛于静止变分测度$V$。对满足$0 \le \psi \le 1$的$\psi \in C_c(B(0, 1))$，有$\int \psi |P_S - P_T|^2 \, dV_j \le \frac1j$。所以$\int \psi |P_S - P_T|^2 \, dV = 0$，且$V = \mu \otimes \delta_T$。质量满足$\mu(B(0, 1)) \le \liminf_j \mu_j(B(0, 1)) \le \omega_m$。对$s < r < 1$，界@eq:vrfd-lower-mass给出$\mu(B(0, r)) \ge \mu(\overline{B}(0, s)) \ge \limsup_j \mu_j(\overline{B}(0, s)) \ge \omega_m s^m$。令$s \to r$。则@lem:vrfd-one-direction说明$\mu = \mathcal{H}^m \llcorner (T \cap B(0, 1))$。

*$M_j$中的点趋于$T$。* 设$y_j \in M_j$满足$y_j \to y$和$|y| < 1$。当$s > 0$很小、$j$很大时，由@eq:vrfd-lower-mass有$\mu(\overline{B}(y, 2s)) \ge \limsup_j \mu_j(B(y_j, s)) \ge \omega_m s^m$。所以$y$属于$\mu$的支集，即在$T$中。

*结论 1。* 若它对所有$j$都不成立，则存在$y_j \in M_j$满足$|y_j| \le 1 - \varepsilon$和$|P_{T^\perp} y_j| > \varepsilon$。某子列的极限$y$满足$|P_{T^\perp} y| \ge \varepsilon$，且属于$T$。这是矛盾。

*结论 2。* 若不成立，则存在$z_j \in T$满足$|z_j| \le 1 - \varepsilon$和$\mu_j(B(z_j, \varepsilon)) = 0$。取子列，其极限为$z$，并且$\mu(B(z, \frac\varepsilon2)) \le \liminf_j \mu_j(B(z, \frac\varepsilon2)) = 0$。但$z \in T$，矛盾。

*结论 3。* 若不成立，则取子列使$y_j \to y$。于是$y \in T$且$|y| \le \frac34$。对$t > \frac18$，得到$\limsup_j \mu_j(B(y_j, \frac18)) \le \mu(\overline{B}(y, t)) = \omega_m t^m$。所以当$j$足够大时$\mu_j(B(y_j, \frac18)) \le (1 + \frac\varepsilon2) \omega_m 8^{-m}$。由@thm:vrfd-monotonicity，界$\mu_j(B(y_j, s)) \le e^{1/j} (1 + \frac\varepsilon2) \omega_m s^m$对所有$s \le \frac18$成立。当$j$足够大时，它小于$(1 + \varepsilon) \omega_m s^m$，矛盾。
:::

由结论 3，在$x$附近，$M$上的密度至多为$1 + \varepsilon$。密度至少为$1$，且几乎处处是整数。所以在$B(x, \frac34 r)$中几乎处处重数为$1$。

## 变分测度的大部分是图形

一个球内超额小，并不排除存在小的陡峭部分。我们舍弃那些在某个尺度下超额较大的点附近的点。通过覆盖论证，这些点的质量很小。其余的点位于一个图形上。@fig:vrfd-approximation给出了图示。

::: figure fig:vrfd-approximation {fig=n20-vrfd-approximation width=0.95}
一条曲线在大部分区域内斜率较小，其图像为$D$。在阴影部分，某些尺度上的超额较大。这些区域被替换为Lipschitz函数的图像$f$（虚线）。阴影部分的总长度至多为超额的常数倍。
:::

::: lemma lem:vrfd-lipschitz-approximation (Lipschitz 逼近) {lean="none: Mathlib has no varifolds"}
设$0 < L \le 1$，$0 < h \le \frac{1}{16}$。存在只依赖于$n, m, L$的数$\eta > 0$和$C$，以及依赖于$n, m, L, h$的$\delta > 0$，具有以下性质：设$V$是位于$B(0, r)$中的整变分元，满足@lem:vrfd-flat中在$x = 0$和此$\delta$下的假设。设$E = E(0, r, T)$，$D = \{ z \in T : |z| < \frac r4 \}$，$Z = \{ y : |P_T y| < \frac r4 , \, |P_{T^\perp} y| < \frac r4 \}$。设
$$ G = \Big\{ y \in M \cap \overline{B} \big( 0, \tfrac r2 \big) : E(y, s, T) \le \eta \text{ for all } 0 < s \le \tfrac{r}{16} \Big\} . $$ {#eq:vrfd-good-set}
则$G$是紧的，并且存在函数$f \colon T \to T^\perp$，满足$\operatorname{Lip}(f) \le L$和$|f| \le h r$，使得：

1. $y = P_T y + f(P_T y)$ 对所有 $y \in G$；
2. $\lVert V \rVert \big( \overline{B}(0, \frac r2) \setminus G \big) \le C E r^m$ 和 $\mathcal{H}^m(D \setminus P_T(G)) \le C E r^m$；
3. $V$在$B(0, \frac r2)$中几乎处处具有重数$1$，在几乎每一个$y \in G$处，$V$的切平面与$f$的图形的切平面相同；
4. $|P_{T^\perp} y| \le h r$ 对所有 $y \in M \cap Z$；
5. 如果 $G = M \cap \overline{B}(0, \frac r2)$，那么 $M \cap Z = \{ z + f(z) : z \in D \}$。
:::

::: proof
设$r = 1$，$\mu = \lVert V \rVert$。选取$\varepsilon = \min(\frac L4, \frac{1}{16})$，令$\delta_1 = \delta(n, m, \varepsilon)$为@lem:vrfd-flat的个数，并令$\eta = \delta_1$。然后选取$\varepsilon_1 \le \min(h, \frac{L}{128}, \frac{1}{200}, \delta_1)$。最终的$\delta$至多为$\delta(n, m, \varepsilon_1)$，也至多为$\delta_1$，并且我们在第3步中再把它调小一次。所以@lem:vrfd-flat的三个结论在$B(0, 1)$中成立，其中$\varepsilon_1$。特别地
$$ \mu(B(y, s)) \le (1 + \delta_1) \, \omega_m s^m \qquad \text{for } y \in M \cap \overline{B} \big( 0, \tfrac12 \big) , \ 0 < s \le \tfrac18 . $$ {#eq:vrfd-mass-all-scales}
对于$y \in G$和$s \le \frac{1}{16}$，球$B(y, s)$在$\varepsilon$下满足@lem:vrfd-flat的假设。第4个论断就是该引理的第1个论断，因为$Z \subset B(0, \frac12)$。第3个论断的前一半已在上文证明。

*第1步：其余部分很小。* 集合$M \cap \overline{B}(0, \frac12)$是紧的。若$y_j \in G$且$y_j \to y$，则由Fatou引理得到$E(y, s, T) \le \eta$，因为这些球是开的。所以$G$是紧的。对每个$y \in M \cap \overline{B}(0, \frac12) \setminus G$，都存在$s \le \frac{1}{16}$，满足$\int_{B(y, s) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV > \eta s^m$。由@thm:ldiff-vitali-lemma，存在可数多个互不相交的这类球$B(y_i, s_i)$，使得球$B(y_i, 5 s_i)$覆盖该集合。由球$B(y_i, \frac12)$上的单调性，我们有$\mu(B(y_i, 5s_i)) \le C s_i^m$，其中$C = C(n, m)$。因此
$$ \mu \big( \overline{B}(0, \tfrac12) \setminus G \big) \le C \sum_i s_i^m \le \frac C\eta \sum_i \int_{B(y_i, s_i) \times \mathbf{G}(n, m)} |P_S - P_T|^2 \, dV \le \frac C\eta \, E . $$

*第2步：$G$是函数的图像。* 设$y, y' \in G$，$d = |y - y'| > 0$。若$2d \le \frac{1}{16}$，则由@lem:vrfd-flat在$B(y, 2d)$中的断言1得到$|P_{T^\perp}(y - y')| \le 2 \varepsilon d \le \frac L2 d$。若$d > \frac{1}{32}$，则由$B(0, 1)$中的同一断言得到$|P_{T^\perp}(y - y')| \le 2 \varepsilon_1 \le 64 \varepsilon_1 d \le \frac L2 d$。两种情形都有$|P_T(y - y')| \ge (1 - \frac L2) d \ge \frac d2$，所以
$$ |P_{T^\perp}(y - y')| \le L \, |P_T(y - y')| . $$ {#eq:vrfd-graph-slope}
所以$G$是$P_T(G)$上某个函数的图像，其Lipschitz常数为$L$，取值在半径为$\varepsilon_1 \le h$的球内。由@thm:lipf-kirszbraun，它可以延拓到$T$，且Lipschitz常数不变。到$T^\perp$中半径为$h$的闭球上的最近点投影的Lipschitz常数为$1$。这两个映射的复合就是$f$，因此断言1成立。断言3的后一半是说，对$M$和$f$的图像有@cor:rcfb-locality。

*第3步：$G$的投影。* 设$z \in D$。在$\varepsilon_1$下对@lem:vrfd-flat用断言2，可得$y_1 \in M$，满足$|y_1 - z| \le \varepsilon_1$。由@eq:vrfd-lower-mass，球$B(y_1, \varepsilon_1)$的质量至少为$e^{-1} \omega_m \varepsilon_1^m$。若$\delta$小到使$\frac C\eta \delta$小于这个数，则该球包含$G$中的一点。所以$z$到紧集$P_T(G)$的距离$\rho$至多为$2 \varepsilon_1 \le \frac{1}{100}$。

设$\rho > 0$，选取$y \in G$，使$|P_T y - z| = \rho$。点$z' = y + (z - P_T y)$位于$y + T$，且$P_T z' = z$。在$B(y, 4\rho)$中，取$\varepsilon \le \frac{1}{16}$，对@lem:vrfd-flat用断言2。它给出$y'' \in M$，满足$|y'' - z'| \le \frac\rho4$。球$B(y'', \frac\rho4)$位于$B(0, \frac12)$中，且$P_T$把它映入$\{ z_1 \in T : |z_1 - z| < \frac\rho2 \}$。该圆盘与$P_T(G)$不相交。所以该球与$G$不相交，并且
$$ \mu \Big( \big\{ y \in \overline{B}(0, \tfrac12) \setminus G : |P_T y - z| < \tfrac\rho2 \big\} \Big) \ge e^{-1} \omega_m \big( \tfrac\rho4 \big)^m . $$ {#eq:vrfd-hole}
用这些圆盘覆盖$D \setminus P_T(G)$。由@thm:ldiff-vitali-lemma，存在半径为$\frac{\rho_i}{2}$的互不相交的圆盘，使得半径为$\frac{5 \rho_i}{2}$的圆盘仍能覆盖。它们的测度之和至多为$C \sum_i \rho_i^m$。由@eq:vrfd-hole，这至多为$C \mu(\overline{B}(0, \frac12) \setminus G) \le \frac C\eta E$。这就是断言2。

*第4步：没有坏点。* 若$G = M \cap \overline{B}(0, \frac12)$，则@eq:vrfd-hole的左边为$0$。所以没有$z \in D$到$P_T(G)$的距离为$\rho > 0$，从而$D \subset P_T(G)$。对$z \in D$，点$z + f(z)$在$G \subset M$中。反过来，$M \cap Z \subset G$在图上。
:::

我们需要对$f$给出两个估计。在满足$y \in G$的点$z = P_T y$处，设$A = Df(z)$，且断言3成立，并设$a_1, a_2, \dots$是$A$的奇异值。切平面是$S = \{ v + Av : v \in T \}$。平面$S$和$T$的夹角为$\arctan a_i$，所以
$$ |P_S - P_T|^2 = 2 \sum_i \frac{a_i^2}{1 + a_i^2} , \qquad |A|^2 \le |P_S - P_T|^2 \le 2 |A|^2 , $$ {#eq:vrfd-slope-tilt}
其中下界使用了$a_i \le L \le 1$。从图到$T$的投影$P_T$不增加测度。在$D \setminus P_T(G)$上，有$|Df|^2 \le m$。因此，命题2给出
$$ \int_D |Df|^2 \, dz \le E r^m + m \, \mathcal{H}^m(D \setminus P_T(G)) \le C E r^m . $$ {#eq:vrfd-energy}

::: check chk:vrfd-excess
1. @lem:vrfd-caccioppoli的证明在哪里用到了$V$接近平稳这一条件？
2. 两个平行平面相距很近时，过剩为$0$。对其中一个平面上某点附近的球，@lem:vrfd-flat的哪个假设不成立？哪个断言也不成立？
3. 在@lem:vrfd-lipschitz-approximation的证明中，为什么先选$\eta$，再选$\varepsilon_1$和$\delta$？
:::
