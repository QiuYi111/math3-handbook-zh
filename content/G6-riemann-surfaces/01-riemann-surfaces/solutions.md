---
title: 答案与解法
---

## 自我检测

::: answer chk:rsurf-many-valued
1. 沿环路$\log z$增加$2 \pi i$，所以$z^{1/3} = e^{(\log z)/3}$增加因子$e^{2 \pi i/3}$。绕三圈后，因子为$e^{2 \pi i} = 1$。
2. 它是$w$平面上的图$z = w^3$：在$z \neq 0$上方有三片，它们在$0$处相交。映射$(z, w) \mapsto w$是连续的，连续逆映射为$w \mapsto (w^3, w)$。
3. 这个环同伦于$\gamma^2$。所以$\sqrt{z}$回到自身，因为$(-1)^2 = 1$，而$\log z$获得$4 \pi i$。
:::

::: answer chk:rsurf-charts
1. 过渡映射$z \mapsto 2z + 1$是全纯的，其全纯逆为$(w - 1)/2$。映射$f(z) = z |z|$对$z \neq 0$有$\partial f/\partial \bar{z} = z^2/(2|z|) \neq 0$，因此不是全纯的。
2. 这里$u = x^2 - y^2$，$v = 2xy$，雅可比行列式为$4x^2 + 4y^2 = 4|z|^2$。在$1 + i$处，行列式为$8$，且$|f'(z)|^2 = |2 + 2i|^2 = 8$。
3. 设$\psi$为这样的坐标图，$\varphi'$为极大图集中的一个坐标图。在一点附近，取$\mathcal{A}$的一个坐标图$\varphi$。于是在该点附近$\psi \circ \varphi'^{-1} = (\psi \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1})$，它是全纯映射的复合。
:::

::: answer chk:rsurf-first-examples
1. 定义域是$\varphi_1(\mathbb{P}^1 \setminus \{ 0, 1 \}) = \mathbb{C} \setminus \{ 1 \}$，且$\psi(\varphi_1^{-1}(w)) = 1/(1/w - 1) = w/(1 - w)$。它在$w = 0$处也成立，此点为$\infty$。这是一个莫比乌斯变换，它是全纯的，逆映射为$u/(1 + u)$。
2. 最短向量的长度为$1$，所以$\varepsilon = 1/2$。在$0.45$附近，两个圆盘都包含该点，过渡映射为$z \mapsto z$。点$-0.45 + 0.2 i$在$D(0, 1/2)$中，点$0.55 + 0.2 i$在$D(0.9, 1/2)$中，因此该处的映射为$z \mapsto z + 1$。
3. 函数$[z] \mapsto \operatorname{Im} z$在$\mathbb{C}/\mathbb{Z}$上定义良好、连续且无界。
:::

::: answer chk:rsurf-functions
1. 零点$\pm i$的阶为$1$，极点$0$的阶为$-1$，且$\operatorname{ord}_\infty f = 1 - 2 = -1$。总和为$1 + 1 - 1 - 1 = 0$。
2. 函数$f \circ \pi$是亚纯的且以$\Lambda$为周期的，因此对边上的积分相互抵消，积分为$0$。由留数定理，它等于内部唯一单极点的留数乘以$2 \pi i$，而该极点不是$0$。这给出@cor:ell-no-order-one。
3. 函数$z$在$\mathbb{D}$上是全纯且非常数的。该圆盘不是紧集。
:::

::: answer chk:rsurf-maps
1. $F(z) = (z + \frac{1}{2})^2 - \frac{1}{4}$。在$p$处取坐标图$u = z + \frac{1}{2}$，在$F(p) = -\frac{1}{4}$处取坐标图$w = F + \frac{1}{4}$，映射写成$w = u^2$。由于$F'(z) = 2z + 1$，在$-\frac{1}{2}$处$k = 2$，在其余各点$k = 1$。
2. $T(z) = 1/(1 - z)$。于是$T^2(z) = (z - 1)/z$和$T^3(z) = z$，而$T \neq \mathrm{id}$且$T^2(0) = \infty$。
3. 它的导数$e^z$处处不为零，所以$k = 1$处处成立，且$e^{z + 2 \pi i} = e^z$。
:::

::: answer chk:rsurf-affine-curves
1. $F = xy - 1$有$F_x = y$和$F_y = x$，二者仅在$(0, 0)$处同时为零，而在该处$F = -1$。在曲线上$x \neq 0$且$y = 1/x$，所以$(x, y) \mapsto x$是到$\mathbb{C} \setminus \{ 0 \}$的同胚。该曲线与$\mathbb{C} \setminus \{ 0 \}$双全纯。
2. $F_y = 2y$和$F_x = -3x^2 + 3$在$(\pm 1, 0)$处为零。由于$x^3 - 3x + 2 = (x - 1)^2 (x + 2)$，曲线上只有$(1, 0)$，它就是唯一的奇点。
3. $dy/dx = 5x^4/(2y) = 40/\sqrt{31}$。代入$x = 1 + t$，$(1 + t)^5 - 1 = 5t + 10 t^2 + \cdots = y^2$给出$x = 1 + y^2/5 - 2y^4/25 + O(y^6)$。
:::

::: answer chk:rsurf-projective-curves
1. 对费马曲线，令$z = 0$，得到$x^d + y^d = 0$，所以满足$\eta^d = -1$的$d$个点为$(1 : \eta : 0)$。对克莱因四次曲线，令$z = 0$，得到$x^3 y = 0$，所以点为$(1 : 0 : 0)$和$(0 : 1 : 0)$。
2. 偏导数$y$、$x$和$-2z$仅在$0$处同时为零。点$(t^2 : 1 : t)$在二次曲线上，$z/y$可确定$t$。满足$y \neq 0$的点经缩放使$y = 1$后为$(z^2 : 1 : z)$；满足$y = 0$的点有$z = 0$，所以它是$(1 : 0 : 0)$。
3. 在$\mathbb{F}_2$、$a^3 = a$和$-1 = 1$上，因此方程变为$x + y + z = 0$。它的点是$(1 : 1 : 0)$、$(1 : 0 : 1)$和$(0 : 1 : 1)$，共三个点。
:::

::: answer chk:rsurf-genus
1. $g(\mathbb{P}^1) = 0$，且$H_1 = 0$；环面的亏格为$1$，且$H_1 \cong \mathbb{Z}^2$。
2. $V - E + F = 6 - 12 + 8 = 2 = 2 - 2 \cdot 0$.
3. 分支点是三个根和$\infty$，所以$\chi = 2 \cdot 2 - 4 = 0$，亏格是$1$。
:::

::: solution exr:rsurf-sphere-transition
1. 两张图都是$\mathbb{C} \setminus \{ 0 \}$，过渡映射是$z \mapsto 1/z$。
2. 它在$\mathbb{C} \setminus \{ 0 \}$处全纯，并且是其自身的反函数。
3. 从$\bar{z}$到$1/z$的过渡映射是$w \mapsto 1/\bar{w}$，它具有$\partial/\partial \bar{w} = -1/\bar{w}^2 \neq 0$。因此它不是全纯的。
:::

::: solution exr:rsurf-liouville
1. $|f|$在紧致空间$\mathbb{P}^1$上是连续的，因此是有界的。
2. 限制在$\mathbb{C}$上的函数是有界的整函数，因此根据@thm:cif-liouville它是常数$c$。由连续性可知$f(\infty) = c$也成立。
:::

::: solution exr:rsurf-order-rational
1. $f = (z - 1)(z + 1)/z^3$，所以$\operatorname{ord}_1 f = \operatorname{ord}_{-1} f = 1$和$\operatorname{ord}_0 f = -3$。$\mathbb{C}$上的其他所有点的阶都是$0$。
2. $f(1/w) = (w^{-2} - 1) w^3 = w (1 - w^2)$，所以 $\operatorname{ord}_\infty f = 1$，即 $3 - 2$，为分母的次数减去分子的次数。
3. $1 + 1 - 3 + 1 = 0$.
:::

::: solution exr:rsurf-torus-orders
1. 由@prop:ell-wp-laurent，$\wp(z) = z^{-2} + O(z^2)$，所以$\operatorname{ord}_{[0]} \wp = -2$和$\operatorname{ord}_{[0]} \wp' = -3$。
2. $\wp$是偶数，所以$\wp'$是奇数。对于半个周期$\omega/2$，$\wp'(\omega/2) = -\wp'(-\omega/2) = -\wp'(\omega/2 - \omega) = -\wp'(\omega/2)$，因此$\wp'(\omega/2) = 0$。由@thm:ell-zeros-poles可知，$\wp'$在一个周期平行四边形内有三个零点（计入重数），其数量等于它的极点数。三个半周期是$\mathbb{C}/\Lambda$上三个不同的点，因此每个都是单零点。
3. $1 + 1 + 1 - 3 = 0$.
:::

::: solution exr:rsurf-circle
1. $F_x = 2x$和$F_y = 2y$仅在$(0, 0)$处同时为零，此时$F = -1$。
2. 代入 $t = x + iy$。则 $t (x - iy) = x^2 + y^2 = 1$，所以 $t \neq 0$ 和 $x - iy = 1/t$。解得 $x$ 和 $y$ 的公式。反之，这些 $x, y$ 满足 $x^2 + y^2 = ((t + t^{-1})^2 - (t - t^{-1})^2)/4 = 1$。
3. 关于$x$和$y$的多项式在$C$上是全纯的，因为在坐标图$x$中，坐标$y$是$x$的全纯函数，同样在坐标图$y$中也成立。因此$x + iy$是全纯的，并且是双射，故由第1.5节可知它是双全纯的。这里$C$是连通的：第2部分中的逆映射是连续的，所以$C$是$\mathbb{C} \setminus \{ 0 \}$的连续像。
:::

::: solution exr:rsurf-fermat
1. 偏导数$d x^{d-1}$、$d y^{d-1}$和$-d z^{d-1}$仅在$0$处同时为零。在无穷远处，$x^d + y^d = 0$给出$d$个点$(1 : \eta : 0)$，具有$\eta^d = -1$。
2. $y^d = 1 - x^d$不等于$0$，所以它有$d$个不同的根$\zeta^k y$。
3. 在$x = 1$附近，$1 - x^d = (1 - x) u(x)$与$u(1) = d \neq 0$。因此$y = (1 - x)^{1/d} u(x)^{1/d}$，其中$u^{1/d}$在一个小圆盘上具有全纯分支。沿该闭合路径，第一个因子获得$e^{2 \pi i/d}$，所以$y$变为$\zeta y$。具有$x^d \neq 1$的仿射点构成$\mathbb{C}$去掉$d$次单位根后的覆叠，有$d$片，由@thm:rsurf-affine-curve给出。该闭合路径循环地置换各片，因此这个开集$C^\circ$是连通的。$C$中其余有限多个点，均位于某个坐标图中，其中$C^\circ$是有限点集的补集，因此这些点属于$C^\circ$的闭包。所以$C$是某个连通集的闭包，且是连通的。
:::

::: solution exr:rsurf-infinity
1. 设$a$为$h$的首项系数。则$v^2 = h(x)/x^{2m} = u^{2m} h(1/u) = k(u)$，是一个多项式。对于$n = 2m$，有$k(0) = a$。对于$n = 2m - 1$，有$k(u) = u (a + O(u))$。$k$的非零根是$h$的非零根的倒数，且$0$是奇数$n$时的单根。因此$k$有互异的根，且$v^2 = k(u)$是一条光滑曲线$C'$，由@prop:rsurf-hyperelliptic-chart决定。
2. 在$u = 0$上我们需要$v^2 = k(0)$。对于奇数$n$，这是$v = 0$，一个点。对于偶数$n$，它是$v = \pm \sqrt{a}$，两个点。
3. $C$和$C'$都是 Hausdorff 空间，所以只剩下把加入的点$P$与$C$中的点$Q$分开，且满足$x(Q) = x_0$。取$\{ |x - x_0| < 1 \}$为$Q$的邻域，取$\{ |u| < r \}$为$P$的邻域，并取$r < 1/(|x_0| + 1)$。在第二个集合$|x| > |x_0| + 1$上，所以这两个集合不相交。两个加入的点都在$C'$中。
:::

::: solution exr:rsurf-compact-onto
1. $F$在任意一点附近不是常数，因为连通$X$上的局部常数映射是常数（第1.5节）。因此，在每个$p$附近，以$k \ge 1$为坐标系的局部坐标下，它表示为$z \mapsto z^k$，并将关于$p$的每个小圆盘映射到关于$F(p)$的一个小圆盘。所以$F(X)$是开集。
2. $F(X)$是紧致的，所以在Hausdorff空间$Y$中是闭集。它既是开集又非空，且$Y$是连通的，因此$F(X) = Y$，而$Y$是紧致的。
3. 由@prop:rsurf-meromorphic-maps可知，该函数是到$\mathbb{P}^1$的全纯映射，且不是常值映射。由第2部分可知，它取$0$和$\infty$这两个值。
:::

::: solution exr:rsurf-klein-points
1. 直线$z = 0$与$C$相交于$x^3 y = 0$，交点为$(1 : 0 : 0)$和$(0 : 1 : 0)$。直线$x = 0$给出$(0 : 1 : 0)$和$(0 : 0 : 1)$，直线$y = 0$给出$(1 : 0 : 0)$和$(0 : 0 : 1)$。
2. 在$\mathbb{F}_2$和$\mathbb{F}_3$上，$a^3 = a$，所以在有理点上，$F$取值为$xy + yz + zx$。在$\mathbb{F}_2$上，三个坐标点给出$0$，而$(1 : 1 : 0)$、$(1 : 0 : 1)$、$(0 : 1 : 1)$和$(1 : 1 : 1)$给出$1$。因此共有$3$个点。在$\mathbb{F}_3$上，零点是三个坐标点和$(1 : 1 : 1)$，因为$3 = 0$。若一个点恰有一个坐标为零，则它给出两个单位的乘积，这不等于$0$。点$(1 : b : c)$满足$bc \neq 0$，则需$b + bc + c = 0$，而只有$b = c = 1$成立。因此共有$4$个点，正如程序所发现的那样。
3. $F(y, z, x) = y^3 z + z^3 x + x^3 y = F(x, y, z)$.
:::

::: solution exr:rsurf-pole-orders
1. 在坐标图$y$中，$x - 1 = y^2/5 + O(y^4)$，所以$\operatorname{ord}_{(1, 0)} (x - 1) = 2$和$\operatorname{ord}_{(1, 0)} y = 1$。
2. 在$(u, v) = (0, 0)$处，坐标图是$v$，且$u = v^2 + O(v^{12})$，所以$\operatorname{ord}_\infty u = 2$。然后$x = 1/u$的阶是$-2$，而$y = v/u^3$的阶是$1 - 6 = -5$。
3. $x^i$有一个阶为$2i$的极点，$x^i y$有一个阶为$2i + 5$的极点。这些极点涵盖了除$1$和$3$之外的所有阶。
:::

::: solution exr:rsurf-irreducible
1. 在$C \cap U_z \cap U_x$上，比值$x/z = t$不为$0$，且$z/x = 1/t$，它是$t$处的全纯函数。
2. $F_x = G_x H + G H_x$，对$y$和$z$也同样成立。所有项在$G = H = 0$处都为零。
3. 选取坐标，使$(0 : 0 : 1)$不在任一条曲线上。则$G$和$H$分别含有项$c z^{\deg G}$和$c' z^{\deg H}$，且满足$c, c' \neq 0$。它们在$z$中的结式是关于$x, y$的齐次多项式，次数为$\deg G \deg H \ge 1$或$0$。两种情形下它都有零点$(a, b) \neq (0, 0)$。于是$G(a, b, z)$和$H(a, b, z)$有公共根$c$，因为它们的首项系数都不为$0$。所以$(a : b : c)$是公共零点，由第2部分可知，它是$C$的奇点。因此，光滑的$F$是不可约的。
:::

::: solution exr:rsurf-klein-mod-p
1. 若$x = 0$，则由$F_x = z^3$得$z = 0$，由$F_z = y^3$得$y = 0$；循环移位可处理$y = 0$和$z = 0$。若$xyz \neq 0$，将$z^3 = -3x^2 y$、$x^3 = -3y^2 z$和$y^3 = -3z^2 x$相乘得$28 (xyz)^3 = 0$。除非$p$整除$28$，否则这不可能成立。
2. $F = 2 + 32 + 64 = 98$、$F_x = 6 + 64 = 70$、$F_y = 1 + 48 = 49$和$F_z = 8 + 48 = 56$，都能被$7$整除。
3. $(2 : 4 : 1) = (2 : 4 : 8) = 2 \cdot (1 : 2 : 4)$模$7$。
:::

::: solution exr:rsurf-aut-c
1. $F^{-1}$是连续的，因此$F^{-1}(\{ |w| \le R \})$是紧致的，并且包含在某个圆盘$|z| \le R'$内。当$|z| > R'$时，$|F(z)| > R$。
2. 对于小的$w \neq 0$，由第1部分得$F(1/w) \neq 0$，因此$g(w) = 1/F(1/w)$是全纯的，且当$w \to 0$时$g(w) \to 0$。由@thm:laur-riemann-removable可知，$g$可以延拓，且$g(0) = 0$。所以，延拓为$F(\infty) = \infty$的$F$在坐标图$1/z$中是全纯的。
3. 由@prop:rsurf-meromorphic-maps可知，$F$是$\mathbb{P}^1$上的亚纯函数，所以由@prop:rsurf-sphere-functions可知它是有理函数。它在$\mathbb{C}$中没有极点，所以是多项式，且不是常函数。若其次数至少为$2$，则$F'$会在$z_0$处有零点，且$F$在$z_0$处的重数至少为$2$。由@thm:rsurf-local-normal-form可知，$F$不是单射。所以$F(z) = a z + b$，其中$a \neq 0$。
:::

::: solution exr:rsurf-triangulable
1. 全纯映射看作$\mathbb{R}^2$之间的映射是光滑的，因此这个图册是光滑的。坐标图逆映射的导数是乘以一个非零复数，因此是单射。
2. 由@thm:pou-triangulation可知，$X$有光滑三角剖分。它局部有限，且$X$是紧致的，所以它只有有限个三角形。
3. 用正向坐标图给每个三角形定向。两个共边的三角形在这条边上诱导出相反的方向，因为$X$的定向在两侧相同。因此在三角形的词中，每个字母一次以指数$1$出现，一次以指数$-1$出现，而粘贴保持这一点。该词可定向，所以由@thm:cw-classification可知$X$是$S^2$或$M_g$。
:::

::: solution exr:rsurf-rado
1. 设$\mathcal{U}$为集合$f^{-1}(V)$的连通分支构成的族，针对有理圆盘$V$，且具有可数基。首先，$\mathcal{U}$是一个基。给定$y$及一个邻域$W$，取一个关于$y$的相对紧致坐标圆盘$W' \subseteq W$，其边界避开离散纤维$f^{-1}(f(y))$。取一个避开紧集$f(\partial W')$的有理圆盘$V \ni f(y)$。通过$y$的$f^{-1}(V)$的分支是连通的且避开$\partial W'$，因此位于$W'$中，并具有可数基。其次，集合$U_0 \in \mathcal{U}$仅与$\mathcal{U}$中的可数多个成员相交。对每个$V$，$U_0$中的开集$U_0 \cap f^{-1}(V)$具有可数个分支。由于$Y$是连通的，每个$\mathcal{U}$成员都可通过有限链与固定成员$U_0$相连，依次相交。因此，$\mathcal{U}$是可数的。
2. 这是被接受的。
3. 由于$X$是连通的，所以$X \setminus D$也是连通的。局部上$u = \operatorname{Re} h$与$h$是全纯的，且$\partial u = \frac{1}{2} h' \, dz$，因此$\partial u$是全纯的。它不是$0$，因为$u$不是常数。在$X \setminus D$的universal cover$\tilde{Y}$上，从基点出发的积分是一个全纯函数，且不是常数。它的纤维由恒等定理可知是离散的。由第1部分知，$\tilde{Y}$具有可数基，其在开覆盖映射下的像$X \setminus D$也具有可数基。在$D$处添加一个坐标邻域后，得到$X$的一个可数基。
:::

::: solution exr:rsurf-polynomial-inverse
1. $F = P(w) - z$有$F_z = -1 \neq 0$，所以$X$是光滑的。映射$(z, w) \mapsto w$具有全纯逆$w \mapsto (P(w), w)$，并在$X$上，$P(w) = z$。
2. $w$的多重根有$P(w) - z$，因此$P'(w) = 0$，所以$z$是一个临界值。否则有$n$个不同的根。
3. $P(w) - P(w_0) = (w - w_0)^k g(w)$与$g(w_0) \neq 0$相关。则$s = (w - w_0) g(w)^{1/k}$是$w$中的局部坐标，具有$z - P(w_0) = s^k$。反向求解，$w - w_0$是关于$s$的幂级数，首项系数为$g(w_0)^{-1/k}$，且$s$是$k$次根 of $z - P(w_0)$。
4. $P'(w) = 3w^2 - 3$在$\pm 1$处消失，临界值为$P(1) = -2$和$P(-1) = 2$。在$z = 2$上，根为$-1$，重根为$2$。在$-1$附近，$w + 1$是关于$(z - 2)^{1/2}$的级数，因此围绕$2$的小环会交换靠近$-1$的两个值，并保持靠近$2$的值不变。在$-2$处同样成立。
:::

::: solution exr:rsurf-compute
1. 循环$|x - 1| = 1/2$仅包围根$1$，因为其他五次单位根到它的距离至少为$2 \sin(\pi/5) > 1/2$。程序返回$-y_0 = -i \sqrt{31/32}$，误差在容差范围内。
2. 在$|x| \ge 2$、$y = x^{5/2} (1 - x^{-5})^{1/2}$上，第二个因子有单值分支，因为$|x^{-5}| < 1$。绕一圈后，$x^{5/2}$获得因子$e^{5 \pi i} = -1$。程序返回$-\sqrt{31}$。
3. 每个根都是$x^5 - 1$的单重根，因此每个小环交换两个值。大环是五个小环的乘积，即五次交换，等价于一次交换。它也是一个围绕$\infty$的小环，因此$\infty$也是分支点，对应第1.7节中$x = \infty$的那一点。
:::

::: solution exr:rsurf-lean
该引理给出$c$，并给出$f$与值为$c$的常值函数之间的方程。然后`congrFun`在每个点上对该方程进行求值。

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  obtain ⟨c, hc⟩ := hf.exists_eq_const_of_compactSpace
  exact ⟨c, fun x => congrFun hc x⟩
```
:::
