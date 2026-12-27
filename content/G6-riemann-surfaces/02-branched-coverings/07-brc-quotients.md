---
title: 对有限群取商
---

本节用有限自同构群对紧黎曼面$X$取商。商仍是紧黎曼面，黎曼-赫尔维茨公式用$X$的亏格限制群的大小。

## 稳定子是循环的

设$G$是紧黎曼面$X$的一个有限自同构群，对$p \in X$，令$G_p$为其在$p$处的稳定子群。我们记$hk$为$h \circ k$。

::: lemma lem:brc-stabilizer-cyclic (稳定子是循环的) {lean="none: the proof needs a chart that the stabilizer keeps, made by an average over the stabilizer, and Mathlib has no such construction"}
设$p \in X$，且$m = |G_p|$。在$p$处有坐标图$w$，满足$w(p) = 0$，其定义域是圆盘$|w| < \varepsilon$，被$G_p$映到自身；并且$G_p$有生成元$h_0$，满足$w \circ h_0 = e^{2 \pi i / m} w$。特别地，$G_p$是循环群，满足$G_p \ne 1$的点$p$是每个$h \in G_p$、$h \ne 1$的孤立不动点。
:::

::: proof
设$z$是$p$处的坐标图，满足$z(p) = 0$。每个$h \in G_p$都固定$p$，所以在$p$附近可写为$z \circ h = a_h z + O(z^2)$，其中$a_h \ne 0$，因为$h$有全纯逆。由链式法则，$a_{hk} = a_h a_k$。在$p$附近令
$$ w = \frac{1}{m} \sum_{k \in G_p} a_k^{-1} \, (z \circ k) . $$ {#eq:brc-average-chart}
于是$w = z + O(z^2)$，所以$w$是$p$邻域上的坐标图。对$h \in G_p$，在和中把$k$换成$kh$，得到$w \circ h = a_h w$。所以$h \mapsto a_h$是从$G_p$到$\mathbb{C}^\ast$的同态，且$|a_h| = 1$，因为$a_h^m = a_{h^m} = 1$。若$a_h = 1$，则$h$在$p$附近是恒等映射，所以由@prop:rsurf-identity得$h = 1$。像是$\mathbb{C}^\ast$中阶为$m$的子群，其中每个元素都是$u^m = 1$的根。这个多项式有$m$个根，所以像就是$m$次单位根群，由$e^{2 \pi i / m}$生成。令$h_0$是满足$a_{h_0} = e^{2 \pi i / m}$的元素。当$\varepsilon$很小时，每个$h \in G_p$都保持圆盘$|w| < \varepsilon$，因为$w \circ h = a_h w$，且$|a_h| = 1$。若$h \ne 1$，映射$w \mapsto a_h w$只固定$0$。
:::

具有非平凡稳定子的点构成紧致集合$X$的一个离散子集，且其数量是有限的。

## 商曲面

::: theorem thm:brc-quotient (有限群的商) {lean="none: Mathlib has no complex structure on the quotient of a surface by a finite group with fixed points, and no Riemann-Hurwitz formula"}
设$X$为一个亏格为$g$的紧黎曼面，设$G$为$X$的一个有限自同构群，设$q \colon X \to Y = X / G$为映射到轨道空间（@def:spq-orbit-space）的映射。则$Y$是一个紧黎曼面，$q$是度数为$|G|$的全纯映射，且对每个$p \in X$有$e_p = |G_p|$。若$Y$的亏格为$h$，且$y_1, \dots, y_r$是$q$的分支点，其中$m_i = |G_p|$表示$p$在$y_i$上的分支，则
$$ 2g - 2 = |G| \Big( 2h - 2 + \sum_{i=1}^{r} \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$ {#eq:brc-quotient-rh}
:::

::: proof
*空间。* 映射$q$是连续且开的（@prop:spq-orbit-open），所以$Y$是紧致且连通的，且$X$的一个可数基的像构成$Y$的一个可数基。设$Gp \ne Gp'$为两个轨道。它们都是有限集，因此有不相交的开邻域$W$和$W'$。集合$\bigcap_{h \in G} h W$和$\bigcap_{h \in G} h W'$是开集、互不相交且在$G$下保持不变，它们包含这两个轨道。它们的像是在$Y$中的两个不相交的开集，因此$Y$是豪斯多夫空间。

*图表。* 设 $p \in X$, $m = |G_p|$，且设 $w$为 @lem:brc-stabilizer-cyclic的图表。将 $\varepsilon$缩小，使得盘 $\Delta = \{ |w| < \varepsilon \}$不与 $h \Delta$相交，对 $h \notin G_p$成立。此时，$\Delta$中的两个点恰在同一轨道上，当且仅当它们在 $G_p$的轨道中属于同一轨道，即它们的 $w$值相差一个 $m$次单位根。这等价于它们的 $u = w^m$值相同。因此，$u$诱导了一个从开集 $q(\Delta)$到盘 $|u| < \varepsilon^m$的同胚。将这些映射作为 $Y$上的图表。设 $u'$为另一类这样的图表，来自盘 $\Delta'$，其对应图表为 $w'$。除点 $p$外，点 $x \in \Delta$的稳定子是平凡的，因此 $q$将围绕 $x$的小邻域同胚地映射到 $q(x)$的一个邻域。在此邻域内，过渡映射为 $w'^{m'} \circ h \circ v$，其中 $v$是 $w^m$的局部反函数，且 $h \in G$将 $x$映射至 $\Delta'$，故其为全纯函数。该映射在图表中心处连续，因此在这些点处也是全纯的（@thm:laur-riemann-removable）。

*映射。* 在图表$w$与$u$中，映射$q$为$w \mapsto w^m$。故$q$全纯，且$e_p = m = |G_p|$。点$q(p)$上的纤维是轨道$Gp$，由轨道-稳定子定理（@thm:act-orbit-stabilizer）可知它有$|G| / m$个点，而且这些点的稳定子阶数都是$m$，因为$G_{hp} = h G_p h^{-1}$。于是，覆盖$q(p)$的各重数之和为$|G|$，并且由@thm:brc-degree得$\deg q = |G|$。在$y_i$上方有$|G| / m_i$个点，每个点的重数为$e_p - 1 = m_i - 1$。它们在@eq:brc-riemann-hurwitz的和中贡献$|G| (1 - 1/m_i)$，从而得到@eq:brc-quotient-rh。
:::

列表$(h; m_1, \dots, m_r)$是该作用的特征。在$Y$除去分支点后，$G$作用自由，且$q$是@thm:covr-orbit的正规覆盖，其覆盖变换群为$G$。第2.6节由群构造的覆盖都是这一类，且$Y = \mathbb{P}^1$。

::: example ex:brc-quotient-examples (两个对合)
在环面$E = \mathbb{C} / \Lambda$上，映射$z \mapsto -z$是阶为$2$的自同构。其不动点是方程$2z \in \Lambda$的解，即点$0$以及@eq:brc-half-periods的三个半周期。因此@eq:brc-quotient-rh可写为$0 = 2 (2h - 2 + 4 \cdot \frac{1}{2})$，且$h = 0$（@fig:brc-quotient）。函数$\wp$是偶函数，因此在轨道上为常数，诱导出一个度为$1$的映射$E / \{ \pm 1 \} \to \mathbb{P}^1$，这是一个双全纯映射。

在亏格为$g$的超椭圆曲面上，设$y^2 = h(x)$，则映射$\iota(x, y) = (x, -y)$是阶为$2$的自同构，即超椭圆对合。它的轨道正是$x$的纤维，所以$X / \langle \iota \rangle$就是$\mathbb{P}^1$，而它的不动点是$x$的$2g + 2$个分歧点（@prop:brc-hyperelliptic-genus）。该公式为$2g - 2 = 2 (-2 + (2g + 2) \cdot \frac{1}{2})$。
:::

::: figure fig:brc-quotient {fig=g6-brc-quotient width=0.8}
环面关于$z \mapsto -z$的商。左图是周期平行四边形，标出四个不动点：$0$和三个半周期；映射将$z$与$-z$配对，因此平行四边形的一半是基本域。右图是商球面，四个不动点的像作为其分歧点。
:::

## Hurwitz界

::: theorem thm:brc-hurwitz-bound (Hurwitz自同构定理) {lean="none: the proof needs quotients of surfaces by finite groups and the Riemann-Hurwitz formula, which Mathlib does not have"}
设$X$为亏格为$g \ge 2$的紧黎曼面，$G$为$X$的有限自同构群。则$|G| \le 84 (g - 1)$。等号成立当且仅当$X / G$的亏格为$0$，且特征为$(0; 2, 3, 7)$。
:::

::: proof
设$A = 2h - 2 + \sum_i (1 - 1/m_i)$。由@eq:brc-quotient-rh得$|G| A = 2g - 2 > 0$，从而$A > 0$且$|G| = (2g - 2) / A$。下面证明$A \ge 1/42$，且等号仅在$(0; 2, 3, 7)$时成立。每个$m_i \ge 2$，所以每项$1 - 1/m_i$至少为$1/2$。

若$h \ge 2$，则$A \ge 2$。若$h = 1$，则$A = \sum_i (1 - 1/m_i) > 0$，从而$r \ge 1$且$A \ge 1/2$。设$h = 0$，于是$A = -2 + \sum_i (1 - 1/m_i)$。每项都小于$1$，故$r \ge 3$。若$r \ge 5$，则$A \ge -2 + 5/2 = 1/2$。若$r = 4$，则各$m_i$不可能全为$2$，否则$A = 0$，从而$A \ge -2 + 3/2 + 2/3 = 1/6$。

设$r = 3$，且$m_1 \le m_2 \le m_3$，于是$A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$。若$m_1 \ge 3$，则该三元组不是$(3, 3, 3)$，故$m_3 \ge 4$且$A \ge 1 - (1/3 + 1/3 + 1/4) = 1/12$。若$m_1 = 2$，则$1/m_2 + 1/m_3 < 1/2$，故$m_2 \ge 3$。当$m_2 \ge 5$时，$A \ge 1 - (1/2 + 1/5 + 1/5) = 1/10$。当$m_2 = 4$时，$m_3 \ge 5$且$A \ge 1 - (1/2 + 1/4 + 1/5) = 1/20$。当$m_2 = 3$时，$m_3 \ge 7$且$A \ge 1 - (1/2 + 1/3 + 1/7) = 1/42$，等号仅在$m_3 = 7$时成立。因此$A \ge 1/42$，且$|G| \le 42 (2g - 2) = 84 (g - 1)$。
:::

这就是**Hurwitz自同构定理**[@hurwitz1893]，$84 (g - 1)$即Hurwitz界。@fig:brc-hurwitz-values给出$h = 0$和$r = 3$时$A$的取值。后面一章将说明，亏格为$g \ge 2$的曲面的全体自同构构成有限群，因此该定理给出了它的上界。

::: figure fig:brc-hurwitz-values {fig=g6-brc-hurwitz-values width=0.8}
将三元组$2 \le m_1 \le m_2 \le m_3$的$A = 1 - (1/m_1 + 1/m_2 + 1/m_3)$值$0 < A \le 1/6$作为刻度，标在$m_3 \le 36$时从$0$到$1/6$的线段上。$(2, 3, m_3)$的值$1/6 - 1/m_3$在$1/6$处聚集，而满足$m_3 > 36$的那些则填满阴影带。最小的三个是$(2, 3, 7)$处的$1/42$、$(2, 3, 8)$处的$1/24$和$(2, 4, 5)$处的$1/20$；满足$m_1 = 3$的最小值是$(3, 3, 4)$处的$1/12$。因此，$|G| = (2g - 2)/A$在$(2, 3, 7)$时最大。
:::

## 克莱因四次曲面

克莱因四次曲线是平面曲线
$$ K \colon \; x^3 y + y^3 z + z^3 x = 0 $$ {#eq:brc-klein}
在$\mathbb{P}^2$@klein1879中。设$\zeta = e^{2 \pi i / 7}$。

::: proposition prop:brc-klein-automorphisms (克莱因四次曲线的自同构)
曲线$K$是光滑的，亏格为$3$。这些映射
$$ \alpha (x : y : z) = (\zeta x : \zeta^4 y : \zeta^2 z) , \qquad \beta (x : y : z) = (y : z : x) $$ {#eq:brc-klein-maps}
兰兰、本和小金是$K$的阶为$7$和$3$的自同构，满足$\beta \alpha \beta^{-1} = \alpha^4$，且它们生成一个阶为$21$的群。映射$\alpha$固定$K$上的三个点，而$K / \langle \alpha \rangle$的亏格为$0$。映射$\beta$固定两个点，而$K / \langle \beta \rangle$的亏格为$1$。
:::

::: proof
曲线$K$由@prop:rsurf-fermat-klein-smooth可知是光滑的，因此由@prop:brc-plane-curve-genus可知其亏格为$(4 - 1)(4 - 2)/2 = 3$。设$F = x^3 y + y^3 z + z^3 x$。

在 $\alpha$ 下，$F$ 的三个单项式分别乘以 $\zeta^{3 + 4}$，$\zeta^{12 + 2}$ 和 $\zeta^{6 + 1}$，均等于 $1$。在 $\beta$ 下，它们循环置换。因此两个映射都保持 $K$，并且它们是 $\mathbb{P}^2$ 的自同构，且限制为 $K$ 的自同构。幂 $\alpha^k$ 将坐标乘以 $\zeta^k$，$\zeta^{4k}$ 和 $\zeta^{2k}$。对 $k \not\equiv 0 \pmod 7$ 而言，这是三个互不相同的数，因此 $\alpha^k \ne 1$，而它在 $\mathbb{P}^2$ 中的不动点是对应的特征直线 $(1 : 0 : 0)$，$(0 : 1 : 0)$ 和 $(0 : 0 : 1)$，这些直线位于 $K$ 上。接下来，$\beta \alpha \beta^{-1} (x : y : z) = \beta (\zeta z : \zeta^4 x : \zeta^2 y) = (\zeta^4 x : \zeta^2 y : \zeta z)$，而这就是 $\alpha^4$，因为 $\zeta^{16} = \zeta^2$ 和 $\zeta^8 = \zeta$。所以 $\langle \alpha \rangle$ 在 $\langle \alpha, \beta \rangle$ 中正规，其阶为 $7 \cdot 3 = 21$。

$\alpha$的三个不动点的稳定子为$\langle \alpha \rangle$，其阶为$7$，其余点的稳定子平凡。因此@eq:brc-quotient-rh写为$4 = 7 (2h - 2 + 3 \cdot \frac{6}{7}) = 14 h + 4$，且$h = 0$。$\beta$的不动点是满足$(y, z, x) = \lambda (x, y, z)$的点，即$(1 : \lambda : \lambda^2)$，其中$\lambda^3 = 1$。由于$F(1, \lambda, \lambda^2) = \lambda + \lambda^5 + \lambda^6$，而$3$在$\lambda = 1$时成立，$0$则在$\lambda = e^{\pm 2 \pi i / 3}$时成立，其中有两个点在$K$上。因此$4 = 3 (2h - 2 + 2 \cdot \frac{2}{3}) = 6 h - 2$，且$h = 1$。
:::

::: lean prop:brc-klein-automorphisms
:::

阶为$21$的群是$K$的全体自同构群的一个子群。Klein证明了该群的阶为$168$，且同构于$\operatorname{PSL}(2, \mathbb{F}_7)$[@klein1879; @elkies1999]，这里不加证明地给出。由于$168 = 84 (3 - 1)$，Klein四次曲线达到Hurwitz界，并且由@thm:brc-hurwitz-bound知它的商为$\mathbb{P}^1$，特征为$(0; 2, 3, 7)$。

::: check chk:brc-quotients
1. 证明$z \mapsto i z$是$\mathbb{C} / (\mathbb{Z} + i \mathbb{Z})$的一个自同构，求其不动点及稳定子群，并求商空间的符号。
2. 求$\langle \iota \rangle$在曲面$y^2 = x^5 - 1$上作用的签名，以及满足$\zeta_5 = e^{2 \pi i / 5}$的映射$(x, y) \mapsto (\zeta_5 x, y)$的签名。
3. 设群$G$作用在亏格为$g \ge 2$的曲面上，且$h = 0$与$r = 4$成立。证明$|G| \le 12 (g - 1)$。
:::
