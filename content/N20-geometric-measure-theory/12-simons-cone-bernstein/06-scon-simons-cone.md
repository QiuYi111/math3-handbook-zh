---
title: Simons 锥具有最小面积
---

设 $n = 2k + 2$，且设

$$ E = \{ (x, y) \in \mathbb{R}^{k+1} \times \mathbb{R}^{k+1} : \lvert x \rvert < \lvert y \rvert \} . $$ {#eq:scon-simons-set}

$E$的边界是**西蒙锥**$\{ \lvert x \rvert = \lvert y \rvert \}$，其以$S^k \times S^k$为底。西蒙于1968年证明了它在$k = 3$下是稳定的。博米埃、德吉奥尔吉和吉乌斯蒂一年后证明了它具有最小面积[@bombieri1969]。我们给出德菲利皮斯和帕奥利尼[@dephilippispaolini2009]的证明，该证明需要一个显式的向量场。

## 带符号的向量场

我们用散度定理来比较面积。假设$\xi$是一个单位向量场，它等于$E$边界上的外法向量。如果$\operatorname{div} \xi = 0$成立，则$\xi$通过$E$边界的通量与通过一个竞争区域的通量相同。前者是面积，后者至多等于竞争区域的面积。这样的向量场称为校准场。只需知道散度的符号即可，而且更容易获得。

开集$E$的**子校准**是单位向量场$\xi$：它在$E$的边界上等于外法向量，且在$E$中满足$\operatorname{div} \xi \le 0$。对于@eq:scon-simons-set中的集合，我们取一个在锥面上等于$0$的函数的梯度：

$$ f(x, y) = \frac{\lvert x \rvert^4 - \lvert y \rvert^4}{4}, \qquad \nabla f = \bigl( \lvert x \rvert^2 x, \, - \lvert y \rvert^2 y \bigr), \qquad \xi = \frac{\nabla f}{\lvert \nabla f \rvert} . $$ {#eq:scon-field}

::: lemma lem:scon-subcalibration (场的散度) {lean="none: no tie is planned for this computation"}
设 $k \ge 1$。向量场$\xi$在$\mathbb{R}^{2k+2} \setminus \{0\}$上属于$C^\infty$类。记 $u = \lvert x \rvert$、$v = \lvert y \rvert$、$s = u^2 + v^2$以及$p = u^2 v^2$，

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = (u^2 - v^2) \, s \, \bigl( k s^2 - 3 (k+1) p \bigr) . $$ {#eq:scon-divergence-field}

若$k \ge 3$，则$\operatorname{div} \xi \le 0$在$E$和$\operatorname{div} \xi \ge 0$中，其中$\lvert x \rvert > \lvert y \rvert$。在无$0$的锥面上，场$\xi$是$E$的外法向量。
:::

::: proof
我们有 $\lvert \nabla f \rvert^2 = u^6 + v^6$，这在 $0$ 处仅等于 $0$。商法则给出

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = \lvert \nabla f \rvert^2 \, \Delta f - \nabla f \cdot (D^2 f) \nabla f . $$

$\lvert x \rvert^2 x$在$\mathbb{R}^{k+1}$中的散度为$(k + 3) u^2$，所以$\Delta f = (k+3)(u^2 - v^2)$。在$x$的径向方向上，$\frac{u^4}{4}$的二阶导数为$3u^2$，而$\nabla f$的$x$部分是径向的，长度为$u^3$。因此这部分贡献为$3 u^2 \cdot u^6 = 3 u^8$，而$y$部分贡献为$-3v^8$。故

$$ \lvert \nabla f \rvert^3 \operatorname{div} \xi = (k+3)(u^2 - v^2)(u^6 + v^6) - 3 (u^8 - v^8) . $$

现在 $u^6 + v^6 = s(s^2 - 3p)$ 和 $u^8 - v^8 = (u^2 - v^2) s (s^2 - 2p)$。因子 $(u^2 - v^2) s$ 是公因式，其余部分是 $(k+3)(s^2 - 3p) - 3(s^2 - 2p) = k s^2 - 3(k+1) p$。

我们有 $4p \le s^2$，因为 $s^2 - 4p = (u^2 - v^2)^2$。所以

$$ k s^2 - 3(k+1) p \ge \frac{k - 3}{4} \, s^2 , $$ {#eq:scon-sign}

当$k \ge 3$时，这个值至少为$0$。因此$\operatorname{div} \xi$的符号与$u^2 - v^2$相同，或者为$0$。在锥面上，$\xi = \frac{1}{\sqrt{2} \, u} (x, -y)$是垂直于锥面的单位向量，指向$u > v$的一侧，即指向$E$的外部。
:::

::: example ex:scon-field-point (一点的向量场)
设 $k = 3$、$\lvert x \rvert = 2$ 和 $\lvert y \rvert = 1$。则 $s = 5$、$p = 4$ 和 $\lvert \nabla f \rvert^2 = 65$。式 @eq:scon-divergence-field 的右边是 $3 \cdot 5 \cdot (75 - 48) = 405$。所以 $\operatorname{div} \xi = 405 / 65^{3/2} = 0.7728$。在满足 $\lvert x \rvert = 1$ 和 $\lvert y \rvert = 2$ 的点上，它等于 $-0.7728$。
:::

@fig:scon-field给出了四分之一平面内的向量场。当$k = 3$时，界@eq:scon-sign为$0$，且在锥面上取到。当$k = 2$时，括号内的值为负，且该值在锥面附近为负，向量场在那里的符号不正确（@exr:scon-field-fails）。

::: figure fig:scon-field {fig=n20-scon-field width=0.7}
在象限平面中，$\xi$对应于$k = 3$的区域。在对角线上，它是$E$区域上方部分的外法向量。阴影部分显示了散度的大小：对角线以下为正，以上为负。
:::

## 比较

::: theorem thm:scon-simons (邦皮耶里、德乔治、朱斯蒂) {lean="none: Mathlib has no sets of finite perimeter"}
设 $k \ge 3$。集合 $E = \{ \lvert x \rvert < \lvert y \rvert \}$是$\mathbb{R}^{2k+2}$中的周长最小化者，且 $\operatorname{sing} E = \{0\}$。
:::

::: proof
设$W$为有界开集，设$F$为可测集，它只在紧集$K \subset W$上不同于$E$。我们证明$P(E; W) \le P(F; W)$，并可以假设$P(F; W)$有限。则$F$具有局部有限周长。

*$E$的周长。* 在$0$之外，$E$的边界是光滑的；由@prop:scon-weight可知，它在每个球中的面积有限。对$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$以及下面的函数$\zeta_\varepsilon$，我们对$\zeta_\varepsilon X$应用@prop:fper-lipschitz，再令$\varepsilon \to 0$。含$\nabla \zeta_\varepsilon$的项至多为$C \varepsilon^{n-1}$。所以$E$具有局部有限周长，$\lvert D 1_E \rvert$是锥面的面积测度，点$0$的测度为$0$。

*通量。* 设$\eta \in C_c^\infty(W)$，其中$0 \le \eta \le 1$，且$\eta = 1$在$K$的邻域内成立。当$\varepsilon > 0$很小时，设$\zeta_\varepsilon$为光滑函数，满足$0 \le \zeta_\varepsilon \le 1$；在$B(0, \varepsilon)$内有$\zeta_\varepsilon = 0$，在$B(0, 2\varepsilon)$外有$\zeta_\varepsilon = 1$，且$\lvert \nabla \zeta_\varepsilon \rvert \le \frac{2}{\varepsilon}$。向量场$X = \eta \zeta_\varepsilon \xi$属于$C_c^1$类。我们对$E$和$F$使用@eq:fper-normal。在$K$外，两个集合相同；在$K$内有$\eta = 1$。因此

$$ \int \eta \zeta_\varepsilon \, d \lvert D 1_E \rvert - \int X \cdot \nu_F \, d \lvert D 1_F \rvert = \int_{E \setminus F} \operatorname{div}(\zeta_\varepsilon \xi) - \int_{F \setminus E} \operatorname{div}(\zeta_\varepsilon \xi) . $$ {#eq:scon-flux}

在左边，我们在$E$的边界上使用了$\xi = \nu_E$，其中不含$0$。在右边有$\operatorname{div}(\zeta_\varepsilon \xi) = \zeta_\varepsilon \operatorname{div} \xi + \xi \cdot \nabla \zeta_\varepsilon$。$\lvert \nabla \zeta_\varepsilon \rvert$的积分至多为$\frac{2}{\varepsilon} \, \omega_n (2 \varepsilon)^n = C \varepsilon^{n-1}$。

由@lem:scon-subcalibration可知，在$E \setminus F$上有$\operatorname{div} \xi \le 0$，在$F \setminus E$中几乎处处有$\operatorname{div} \xi \ge 0$。因此@eq:scon-flux的右边至多为$C \varepsilon^{n-1}$。因为$X \cdot \nu_F \le \eta$，

$$ \int \eta \zeta_\varepsilon \, d \lvert D 1_E \rvert \le \int \eta \, d \lvert D 1_F \rvert + C \varepsilon^{n-1} . $$

*取极限。* 设$\varepsilon \to 0$。由$\lvert D 1_E \rvert(\{0\}) = 0$得$\int \eta \, d \lvert D 1_E \rvert \le \int \eta \, d \lvert D 1_F \rvert$。在开集$W \setminus K$中，两个测度相等；在$K$上有$\eta = 1$。我们在两边加上$\int_{W \setminus K} (1 - \eta) \, d \lvert D 1_E \rvert$，得到$P(E; W) \le P(F; W)$。

*奇异集。* 在$0$之外，锥面是光滑超曲面，其一侧为$E$。假设$0$是正则点，其切平面为$P$。锥面的每条射线都是边界上的一条曲线，从$0$出发，所以位于$P$内。但锥面包含$(e, e')$和$(e, -e')$，其中$e$、$e'$取遍单位向量；而这些向量张成$\mathbb{R}^{2k+2}$。这与假设矛盾。
:::

该证明同时处理$F$在$E$内、$E$外以及两侧混合的情形，因为散度在每侧都有正确的符号。只用一个符号时，向量场只能把$E$与一侧的集合比较。

::: corollary cor:scon-sharp (八维是最优的) {lean="none: Mathlib has no sets of finite perimeter"}
在$\mathbb{R}^8$中，存在一个周长极小化集，它恰好有一个奇点。对每个$n \ge 9$，在$\mathbb{R}^n$中存在周长极小化集，其奇异集是$n - 8$维线性子空间。对$k = 1$和$k = 2$，集合$E$不是周长极小化集。
:::

::: proof
第一条结论是@thm:scon-simons，取$k = 3$。对$n \ge 9$，取$E \times \mathbb{R}^{n-8}$，其中用到这个$E$。我们把@lem:mnsr-product应用$n - 8$次：这个集合是极小化集，其奇异集为$\{0\} \times \mathbb{R}^{n-8}$。对$k = 1, 2$，有$n = 4, 6$，且锥面不稳定（@ex:scon-test）。由@prop:scon-minimizer-stable可知，$E$不是极小化集。
:::

所以@thm:scon-regularity中的第 2、3 条不能改进：对$n = 8$，奇异集可以非空；对$n \ge 9$，其维数可以是$n - 8$。

## 回到曲线

这个向量场也证明了第 12.1 节表格所提示的结论。平面内的直接证明只用高斯定理。

::: proposition prop:scon-curves (没有曲线能优于对角线) {lean="none: Mathlib has no weighted length of curves"}
设$k \ge 3$。闭第一象限内每条从$(1, 1)$到坐标轴上某一点的分段$C^1$曲线，都满足$\int_\gamma (uv)^k \, ds \ge \frac{\sqrt2}{2k+1}$。
:::

::: proof
用多边形逼近时，若长度收敛，费用也连续。所以设$\gamma$是多边形。费用对$u$与$v$对称，因此可以把$\gamma$位于对角线上方的部分反射。于是$\gamma$位于$\{ 0 \le v \le u \}$内，并终止于一点$(a, 0)$，其中$a \ge 0$。再稍作调整使$a > 0$后，$\gamma$除端点外位于$\{ 0 < v < u \}$内。去掉回路会使费用变小，所以$\gamma$是单射。

多边形、从$(a, 0)$到$0$的线段和对角线围成区域$D$。在平面上设$Y = (uv)^k (\xi_u, \xi_v)$，其中$(\xi_u, \xi_v) = (u^3, -v^3) / \sqrt{u^6 + v^6}$。由两个因子中极坐标下的散度公式，得$\operatorname{div} Y = (uv)^k \operatorname{div} \xi$。由@lem:scon-subcalibration可知，它在$D$中至少为$0$。向量场$Y$沿轴的外法向通量为$0$，轴上$(uv)^k = 0$。沿对角线的通量为$- \int (uv)^k \, ds = - \frac{\sqrt2}{2k+1}$，因为$(\xi_u, \xi_v)$是指向$D$的单位向量。沿$\gamma$的通量至多为$\gamma$的费用。总和为$\int_D \operatorname{div} Y \ge 0$，这就是要证的结论。
:::

## 两侧的最小曲面

邦别里、德·乔治和朱斯蒂利用最小曲面方程的精确解。由@eq:scon-profile可知，具有锥面对称性的极小超曲面属于一条具有$\theta' = k ( \frac{\cos \theta}{v} - \frac{\sin \theta}{u} )$的曲线。我们从轴上的点$(1, 0)$出发，沿方向$\theta = \frac{\pi}{2}$开始，并对解进行缩放。图@fig:scon-foliation展示了$k = 3$的情况。在计算中，这些曲线不与对角线相交，而是在无穷远处趋近于对角线，并且填充两侧而不相交。若这一性质对精确曲线成立，则所有这些曲面的单位法向量构成一个散度为$0$的场，即一个校准场。

::: figure fig:scon-foliation {fig=n20-scon-foliation width=0.75}
Simons锥两侧的最小超曲面曲线，位于$\mathbb{R}^8$中，对应$k = 3$。一侧的所有曲线都是同一条曲线的缩放副本。@eq:scon-profile的数值解。
:::

Hardt和Simon证明了，在每个具有孤立奇点的极小化锥的两侧都存在这样的光滑曲面@hardtsimon1985。他们利用这些曲面证明，对数据作微小改变可以消除$\mathbb{R}^8$中的奇点（第12.8节）。对于$k = 1$和$k = 2$，同一曲线在计算中多次穿过对角线。它的第一部分给出了第12.1节表格中代价较小的曲线。

::: check chk:scon-simons-cone
1. 证明@thm:scon-simons中哪一部分对$k = 2$不成立？
2. 点$0$对散度定理没有问题，尽管$\xi$在那里没有极限。
3. 求$\operatorname{div} \xi$在$k = 3$上某点处的值，其中该点满足$\lvert x \rvert = 1$和$y = 0$。
:::
