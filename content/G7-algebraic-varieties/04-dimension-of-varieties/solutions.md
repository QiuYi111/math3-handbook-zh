---
title: 答案与解法
---

## 自我检测

::: answer chk:vdim-opening
1. 方程$z^2 = z$给出$z = 0$或$z = 1$。当$z = 0$时，另两个方程成立；当$z = 1$时，它们给出$x = y = 0$。所以分量是平面$z = 0$和点$(0, 0, 1)$。维数应为$2$和$0$。
2. 多项式$x$和$x - 1$没有公共零点。多项式$z$和$xy(x - y)$没有公因式，它们的公共零点在平面$z = 0$中构成三条直线。
3. 一个点$[s^3 : s^2t : st^2 : t^3]$满足$s^3 = 0$，因而有$s = 0$。所以只有$[0 : 0 : 0 : 1]$同时在两者上。在直线$x = y = 0$上，齐次多项式$xz - y^2$和$xw - yz$取零值，而$yw - z^2$等于$-z^2$，后者在直线上不取零值。
:::

::: answer chk:vdim-definition
1. 原点、直线$x = y = 0$和锥面构成一条长度为$2$的链。它不能细化：锥面是不可约曲面，所以由@thm:vdim-trdeg，所有不能再加入集合的链长度都是$2$。
2. $V(xy, xz)$的分量是平面$x = 0$和直线$y = z = 0$。所以维数是$2$。开子集$x \ne 0$是去掉原点的直线，其维数是$1$。
3. 像的闭包$Y$是不可约的。映射$k[y_1, \dots, y_m] \to k[x_1, \dots, x_n]$（$y_i \mapsto f_i$）的核是$I(Y)$。所以$k[Y] \cong k[f_1, \dots, f_m]$，且$k(Y) \cong k(f_1, \dots, f_m)$。现在用@thm:vdim-trdeg。
:::

::: answer chk:vdim-finite
1. 是的。设$s$为目标中的坐标。那么$t$是$k[s]$上首一多项式$T^3 - T - s$的一个根，所以$k[t]$作为$k[s]$-模由$1, t, t^2$生成。
2. 投影忽略了$y$。所以这个映射是$[s : t] \mapsto [s^2 : t^2]$。如果$\operatorname{char} k \ne 2$，则$[1 : 0]$和$[0 : 1]$上的纤维各有一个点，其余纤维都有两个点。如果$\operatorname{char} k = 2$，每个纤维都只有一个点。
3. 在$p$处，所有形式$L_0, \dots, L_{n - 1}$都等于$0$，所以该公式在那里没有值。证明利用$p \notin X$，在$I(X)$中找出含有项$x_n^d$的形式。由此得到首一方程。
:::

::: answer chk:vdim-cutting
1. 集合$V(x)$是直线$x = 0$，是$X$的一个分量。它的维数是$1$，不是$0$。代数簇$X$不是不可约的，而且$x$在它的一个分量上取零值。
2. 它不可能为空，因为由@cor:vdim-many-equations，$m = 2 \le r = 2$。它可以是一条曲线，例如当$F = G$，且$F$在$X$上不恒为零时。
3. 在$\mathbb{P}^4$中，答案是肯定的：平面$x_0 = x_1 = 0$和$x_2 = x_3 = 0$只有公共点$[0 : 0 : 0 : 0 : 1]$。在$\mathbb{P}^3$中，答案是否定的：交集非空，且每个不可约分量的维数至少为$2 + 2 - 3 = 1$。
:::

::: answer chk:vdim-fibres
1. $(a, b)$上的纤维是平面$z = b$中的曲线$xy = a$。对每个点，它的维数都是纯的，等于$1$。当$a \ne 0$时，它是不可约的双曲线；当$a = 0$时，它由两条直线组成。
2. 非空纤维的每个不可约分量的维数至少为$2 - 1 = 1$。所以没有非空且有限的纤维。纤维可以为空，例如把$V(xy - 1) \times \mathbb{A}^1$投影到坐标$x$。
3. 不对。像$C$在$\mathbb{A}^2$中稠密。如果$C$在这个闭集中是开集，那么这个闭集就包含闭包$\mathbb{A}^2$，所以$C$在$\mathbb{A}^2$中是开集。但原点的任何邻域都不在$C$中。
:::

::: answer chk:vdim-irreducible
1. 行列式是一个多项式方程，它不是常数，也不是$0$。所以维数是$n^2 - 1$。取$m = n$和$r = n - 1$时，公式给出余维数$(n - (n - 1))^2 = 1$。
2. 是的。第一个投影是闭映射且满射，并且每个纤维只有一个点。所以@thm:vdim-irreducible适用，维数为$n$。这个代数簇是对角线，它同构于$\mathbb{P}^n$。
3. 设$X = (\{ p \} \times \mathbb{P}^1) \cup (\mathbb{P}^1 \times \{ q \})$，配以第一个投影。过$p$的纤维是一条直线，过其他任何点的纤维都只有一个点。所有纤维都不可约，但$X$有两个分量。
:::

::: answer chk:vdim-hypersurface-model
1. 两个方程的差是$y^2 - z^2 = 2$。所以像包含在双曲线$(y - z)(y + z) = 2$中，而$x = y^2 - 1$给出了逆映射。所以这个投影是同构，映到这条双曲线上。
2. 的导数是$T^p - a_1$，而$0$在$k(t)$上不可分。$k(a_1)$是一个合适的选择：$a_2$在$k(t)$上的次数为$p + 1$，而$k(a_2)$的导数是$T^{p + 1} - a_2$，它与$T^p$没有公共根。
3. 本原元定理。如果没有本原元，除了$t_1, \dots, t_r$之外，我们还需要不止一个新坐标。
:::

::: answer chk:vdim-computing
1. 超曲面的理想由一个多项式生成，即其方程中不可约因子的乘积。所以第一个问题的答案是肯定的。一个平面和一条不在其中的直线维数分别为$2$和$1$，所以它们的并没有纯维数。它不是一个集合论意义下的完全交。
2. 一个好的集合不含三个乘积中任何一个的两个变量。集合$\{ x, z \}$、$\{ x, w \}$和$\{ y, w \}$都是好的。在列表$x, y, z, w$中，三个变量里总有两个相邻。所以维数是$2$。
3. 点的数量是$q^{3m} + q^{2m}$，根据定理，它等于$q^{mr}$乘以一个常数乘以$q^{m(r - 1/2)}$。当$m$很大时，这只有在$r = 3$成立的情况下才可能。
:::

## 练习题

::: solution exr:vdim-axes
如果一个点的两个坐标不是$0$，那么其中一个乘积不是$0$。因此$X$是三条坐标轴的并集。这些是直线，所以它们是不可约的，且其中任何一个都不包含另一个。因此$X$具有纯维数$1$。

取$xyz$和$xy + yz + zx$。两者在$X$上都为零。反之，设两者都在某点为零。其中一个坐标是$0$，比如$x = 0$。那么第二个多项式是$yz$，因此另一个坐标也是$0$，该点位于坐标轴上。其他情况由对称性类似处理。
:::

::: solution exr:vdim-sl
这个群是函数$\det - 1$在$\mathbb{A}^{n^2}$上的零点集。该函数不是$0$，因为其在零矩阵处的取值为$-1$。它的零点集包含单位矩阵，因此非空。由@thm:vdim-hypersurface可知，其纯维数为$n^2 - 1$。
:::

::: solution exr:vdim-conics
设$S_2$为$x, y, z$中次数为$2$的形的空间。其维数为$6$。设$p \ne q$为点集。固定$p$与$q$的坐标向量。则$F \mapsto F(p)$和$F \mapsto F(q)$是线性映射$S_2 \to k$。因此条件$F(p) = F(q) = 0$定义了$S_2$中的一个线性子空间$W$。

这两个映射线性无关。对于满足$L(p) = 0$和$L(q) \ne 0$的线性形式$L$，形式$L^2$在$p$处取值为$0$，在$q$处取值不为零。交换$p$和$q$后结论相同。因此$\dim W = 6 - 2 = 4$，过$p$和$q$的二次曲线构成一个维数为$3$的线性子空间。
:::

::: solution exr:vdim-cusp
环$k[C] = k[x, y]/(y^2 - x^3)$作为$k[x]$上的模由$1$和$y$生成，因为$y^2 = x^3$。它由$1, x, x^2$在$k[y]$上生成，因为$x^3 = y^2$。集合$C$与直线都是仿射的，所以两个映射都是有限的。

对于映射$x$，过$0$的纤维由$y^2 = 0$给出，且只有一个点。过$1$的纤维由$y^2 = 1$给出。当$\operatorname{char} k \ne 2$成立时，它有两点；当$\operatorname{char} k = 2$成立时，只有一个点。对于映射$y$，过$0$的纤维有一个点。过$1$的纤维由$x^3 = 1$给出。当$\operatorname{char} k \ne 3$成立时，它有三个点；当$\operatorname{char} k = 3$成立时，只有一个点，因为此时$x^3 - 1 = (x - 1)^3$。
:::

::: solution exr:vdim-proper-subset
1. 若$Y = \emptyset$，则$\dim Y = -1 < \dim X$。否则，令$Z_0 \subsetneq \dots \subsetneq Z_s$为$Y$中不可约闭子集的链，且满足$s = \dim Y$。这样的链存在：由@thm:vdim-trdeg知，$Y$每个成分的维数是有限数。$Z_i$在$X$中是闭集，因为$Y$是闭集。也满足$Z_s \subseteq Y \subsetneq X$，且$X$是不可约的。因此$Z_0 \subsetneq \dots \subsetneq Z_s \subsetneq X$是$X$中的一个链，且$\dim X \ge s + 1$。
2. 设$X = V(xz, yz) \subseteq \mathbb{A}^3$，设$Y$为平面$z = 0$。则$Y \ne X$且$\dim Y = 2 = \dim X$。
:::

::: solution exr:vdim-product
*约化。* 设$X_i$和$Y_j$分别是$X$和$Y$的不可约分支。集合$X_i \times Y_j$是闭的且不可约，并且覆盖$X \times Y$。因此$\dim(X \times Y)$等于各数$\dim(X_i \times Y_j)$中的最大值，于是可以假设$X$和$Y$是不可约的。非空开子集具有相同的维数，因此也可以假设$X$和$Y$是仿射的。

*超越次数。* 设$r = \dim X$，$s = \dim Y$。由 A5，@thm:aclo-degree-invariant，$k[X]$ 的某些生成元构成$k(X)$在$k$上的一个超越基$u_1, \dots, u_r$。同样地，取$v_1, \dots, v_s \in k[Y]$。我们把它们都看作$X \times Y$上的函数。域$k(X \times Y)$由$k[X]$和$k[Y]$生成。它们的元素在$k(u_1, \dots, u_r)$上和$k(v_1, \dots, v_s)$上都是代数的。因此$k(X \times Y)$在$k(u_1, \dots, u_r, v_1, \dots, v_s)$上是代数的。

*独立性。*设多项式$P = \sum_\alpha c_\alpha(v)u^\alpha$（系数在$k$中）在$X \times Y$上满足$P(u, v) = 0$。固定$q \in Y$。函数$\sum_\alpha c_\alpha(v(q))u^\alpha$在$X$上恒为$0$，而$u_i$在$k$上代数无关。所以对所有$\alpha$都有$c_\alpha(v(q)) = 0$。这对每个$q$都成立。所以$k[Y]$中$c_\alpha(v) = 0$，且由于$v_j$代数无关，多项式$c_\alpha$是$0$。因此$P = 0$。所以这$r + s$个函数构成超越基，且由@thm:vdim-trdeg有$\dim(X \times Y) = r + s$。
:::

::: solution exr:vdim-curve-finite
设$q \in Y$。纤维$\varphi^{-1}(q)$在$X$中是闭集，且不等于$X$，因为$\varphi$不是常值函数。所以由@exr:vdim-proper-subset可知，它的维数小于$1$，因而它是一个有限集。由@prop:vdim-finite-fibres可知，态射$\varphi$是有限的。由@prop:vdim-finite可知，它的像集是闭集，维数为$1$。它是不可约集，因为它是不可约集的像。
:::

::: solution exr:vdim-plane-to-line
设$\varphi : \mathbb{P}^n \to \mathbb{P}^1$是一个非常数的态射。它的像在$\mathbb{P}^1$（@cor:mrat-image）中是闭的、不可约的，且不是单点。因此它是$\mathbb{P}^1$。选取$\mathbb{P}^1$中的两个不同点$q$和$q'$，取$\varphi^{-1}(q)$的一个分支$Z$和$\varphi^{-1}(q')$的一个分支$Z'$。由@thm:vdim-fibres可知，二者维数至少为$n - 1$。由于$2(n - 1) \ge n$对$n \ge 2$成立，集合$Z$和$Z'$有公共点，由@thm:vdim-intersection可得。但不同的纤维是不相交的，矛盾。
:::

::: solution exr:vdim-two-surfaces
1. 平面$x = y = 0$和$z = w = 0$在$\mathbb{A}^4$中只交于原点。该定理给出维数的上界$2 + 2 - 4 = 0$，所以这里恰好取等。
2. 若$x = y = 0$或$z = w = 0$，则$xw - yz = 0$。因此两个平面都位于$Q$中。若定理的界在把$\mathbb{A}^4$换成三维的$3$$Q$之后仍然成立，则交集的每个分支的维数都至少为$2 + 2 - 3 = 1$。但交集只有一个点。证明不成立，原因是$Q$的对角线在原点附近不能由$Q \times Q$中的三个方程给出。
:::

::: solution exr:vdim-codimension-one
设$X_1, \dots, X_l$为$X$的分量。固定$i$。由于$X_i \ne \mathbb{P}^n$，$I(X_i)$中存在一个非零形式。理想$I(X_i)$是素理想，因此包含这个形式的一个不可约因子$F_i$，而$F_i$是某个形式的因子。由唯一分解性，理想$(F_i)$是素理想。所以$V(F_i)$是不可约的，其理想为$(F_i)$，且由@thm:vdim-hypersurface知其维数为$n - 1$。闭子集$X_i$在$V(F_i)$中的维数相同。因此$X_i = V(F_i)$由@exr:vdim-proper-subset，且$I(X_i) = (F_i)$。

各成分不同，因此没有$F_i$是另一个的常数倍。令$F = F_1 \cdots F_l$。则$X = V(F)$是一个超曲面。一个多项式属于$I(X) = I(X_1) \cap \dots \cap I(X_l)$当且仅当每个$F_i$整除它，即当且仅当$F$整除它。所以$I(X) = (F)$。
:::

::: solution exr:vdim-semicontinuous
*第一部分，约化。* 我们对$\dim X$用归纳法证明，其中$X$取遍所有簇，$\varphi$取遍所有态射。当$X = \emptyset$时，无需证明。设$X_1, \dots, X_l$是$X$的不可约分支，并设$e_i(p)$是$e(p)$这个数，它对应$\varphi$在$X_i$上的限制$\varphi_i$。数$e(p)$是纤维中包含$p$的不可约闭子集的最大维数。每个这样的子集都包含在某个$X_i$中。因此，$e(p)$是所有满足$p \in X_i$的$e_i(p)$中的最大值，并且
$$ \{ p \in X : e(p) \ge m \} = \bigcup_{i = 1}^l \{ p \in X_i : e_i(p) \ge m \} . $$
因此，只需研究每一个$X_i$，我们可以假设$X$是不可约的。我们将$Y$替换为$\varphi(X)$的闭包。这不会改变纤维，现在$\varphi$是主导的，且$Y$是不可约的。设$r = \dim X$和$s = \dim Y$。

*第一部分，不可约 $X$.* 如果 $m \le r - s$，则该集合由@thm:vdim-fibres的第一部分可知是 $X$。设 $m > r - s$，并令 $V \subseteq Y$为该定理第二部分中的开集。如果 $\varphi(p) \in V$，则 $e(p) = r - s < m$。因此，该集合位于 $X' = \varphi^{-1}(Y \setminus V)$中。这是 $X$的一个闭子集，且不是整个 $X$，所以 $\dim X' < r$。对于 $p \in X'$，通过 $p$的整个纤维位于 $X'$中，因此 $e(p)$在 $\varphi : X' \to Y$处取相同的数值。由归纳法可知，该集合在 $X'$中是闭集，因而也在 $X$中。

*第二部分。* 当且仅当存在点$p$，满足$e(p) \ge m$且$q = \varphi(p)$时，对于$m \ge 0$，$\varphi^{-1}(q)$的维数至少为$m$。因此第二部分的集合是第一部分的闭集的像，并且由假设它是闭集。如果$X$是射影的，那么$X$的每个闭子集都是射影的，并且它的像是闭集（@cor:mrat-image）。
:::

::: solution exr:vdim-nilpotent
*方程。* 矩阵$A$是幂零的，当且仅当它的特征多项式等于$T^n$，即它的所有特征值都是$0$。因此，$N$是$\det(T - A)$中的$T^{n - 1}, \dots, 1$的$n$个系数的公共零点集。这些系数是矩阵$A$元素的多项式。所以$N$是闭集，它包含零矩阵，且由@cor:vdim-many-equations可知，它的每个分支的维数至少为$n^2 - n$。

*参数。* 设$U$为严格上三角矩阵的空间。它的维数是$n(n - 1)/2$。一个幂零矩阵可以化为对角线元素为$0$的三角矩阵。因此，该映射
$$ \psi : \mathrm{GL}_n(k) \times U \to N , \qquad (g, u) \mapsto gug^{-1} $$
是满射。其定义域是仿射空间的一个开子集，因此是不可约的。所以$N$是不可约的。

*纤维。* 让 $B$ 是可逆上三角矩阵群。它在维数为 $n(n + 1)/2$ 的空间中是开集。若 $\psi(g, u) = A$，则也必有 $\psi(gb, b^{-1}ub) = A$ 对于 $b \in B$，且 $b^{-1}ub \in U$。映射 $B \to \psi^{-1}(A)$$b \mapsto (gb, b^{-1}ub)$ 是到纤维的一个闭子集的同构：像集是所有 $(h, v)$ 在 $\mathrm{GL}_n(k) \times U$ 中满足 $g^{-1}h \in B$ 和 $v = h^{-1}Ah$ 的元素。因此每个纤维的维数至少为 $n(n + 1)/2$。由 @thm:vdim-fibres 的第2部分可知，存在一个维数为 $n^2 + n(n - 1)/2 - \dim N$ 的纤维。故
$$ \dim N \le n^2 + \frac{n(n - 1)}2 - \frac{n(n + 1)}2 = n^2 - n . $$
结合第一个上界，得到$\dim N = n^2 - n$。
:::

::: solution exr:vdim-linear-subspace
我们需要这个说明：对有限多个非空射影簇$Z_1, \dots, Z_l$，存在一个线性形式，它在其中任何一个上都不恒为零。在$Z_i$上恒为零的线性形式构成$S_1$的一个真线性子空间。由于$k$是无限集，$S_1$不可能是有限多个真子空间的并。

1. 设$L_0$是一个线性形式，它在$X$的任何分支上都不恒为零。由@thm:vdim-hypersurface，$X \cap V(L_0)$的每个分支的维数至多为$r - 1$。再取一个在$X \cap V(L_0)$的任何分支上都不恒为零的线性形式$L_1$，依此类推。经过$r + 1$步后什么都不剩，所以$X \cap V(L_0, \dots, L_r) = \emptyset$。线性子空间$\Lambda = V(L_0, \dots, L_r)$的维数至少为$n - r - 1$。由第2部分，它的维数小于$n - r$，因为它不与$X$相交。所以$n - r - 1$。
2. 设$\Lambda$是维数为$s \ge n - r$的线性子空间，$X_1$是$X$的一个维数为$r$的连通分支。则$r + s \ge n$，因此由@thm:vdim-intersection得$X_1 \cap \Lambda \ne \emptyset$。
3. 设$M = \mathbb{A}^{(r + 1)(n + 1)}$。满足$L_0(x) = \dots = L_r(x) = 0$的所有$(x, (L_0, \dots, L_r))$在$X \times M$中组成的集合$Z$是闭集，因为这些方程关于$x$是齐次的，关于$L_i$的系数是多项式（@prop:mrat-product）。由@thm:mrat-complete，$Z$在$M$中的像是闭集。该像由在$X$中有公共零点的那些列表组成。所以其余的列表组成一个开集，且由第1部分知它非空。
:::

::: solution exr:vdim-two-quadrics
*经过$C$的二次超曲面。* 设$S_2$是$x, y, z, w$中二次型组成的空间，维数为$10$。代入$x = s^3$、$y = s^2t$、$z = st^2$、$w = t^3$。这给出一个从$S_2$到次数为$6$的二元齐次式空间的线性映射，该空间的维数为$7$。这个映射是满射，因为每个单项式$s^{6 - i}t^i$都是这四个单项式中两个的乘积。所以，在$C$上恒为零的二次型组成一个维数为$3$的空间。三个形式@eq:vdim-three-quadrics线性无关，且都在这个空间中，所以它们是一组基。相差符号后，它们是以$\ell = (x, y, z)$和$\ell' = (y, z, w)$为两行的矩阵的$2 \times 2$阶余子式。按第一行展开行列式。我们看到，经过$C$的形式恰好是行列式$Q_c = \det(c, \ell, \ell')$，其行分别为$c \in k^3$、$\ell$和$\ell'$；并且$c \mapsto Q_c$是线性的、双射的。

*其中两个。* 设$C = V(Q_c, Q_{c'})$。若$c$和$c'$线性相关，则$Q_c$和$Q_{c'}$的零点集包含一个二次超曲面，或等于$\mathbb{P}^3$。前者维数至少为$2$，矛盾。所以$c$和$c'$线性无关。存在非零向量$v \in k^3$（$v \ne 0$），满足$c \cdot v = c' \cdot v = 0$，其中点乘是两个向量的坐标乘积之和。考虑两个线性方程
$$ \ell \cdot v = v_1x + v_2y + v_3z = 0 , \qquad \ell' \cdot v = v_1y + v_2z + v_3w = 0 $$
在$\mathbb{P}^3$中，它们的公共零点包含一条直线$\Lambda$。在$\Lambda$上的任一点，三个向量$c, \ell, \ell'$都在由所有满足$a \cdot v = 0$的$a \in k^3$组成的平面内。所以它们线性相关，且在该点处$Q_c = 0$。同理有$Q_{c'} = 0$。因此$\Lambda \subseteq V(Q_c, Q_{c'}) = C$。

但$C$不包含任何直线。一个平面与$C$至多有三个交点（@ex:pvar-planes-cubic）。若一个平面包含$\Lambda$，它与$C$就会有无限多个公共点。这个矛盾说明，两个二次型的零点集永远不可能是$C$。
:::

::: solution exr:vdim-lang-weil
第2部分使用了Lang–Weil定理，该定理在@sec:vdim-computing中被引用，但本书没有证明。第1部分和第3部分是完整的证明。

1. 设$X$是$f_1, \dots, f_h \in \mathbb{F}_q[x_1, \dots, x_n]$的零点集，并设$A = \mathbb{F}_q[x_1, \dots, x_n]/(f_1, \dots, f_h)$。由于$X \ne \emptyset$，有$A \ne 0$。由域$\mathbb{F}_q$上的诺特正规化（A7，@prop:nlst-finite-field-normalization），存在$y_1, \dots, y_d \in A$，它们在$\mathbb{F}_q$上代数无关，使得$A$在$\mathbb{F}_q[y_1, \dots, y_d]$上是有限模。现在从$\mathbb{F}_q$过渡到$k$。环$A_k = k[x_1, \dots, x_n]/(f_1, \dots, f_h)$在$k[y_1, \dots, y_d]$上是有限模，并且$y_i$仍然代数无关：$A$在$\mathbb{F}_q$上的一组基也是$A_k$在$k$上的一组基。所以$\dim A_k = d$（A7，@cor:nlst-polynomial-dimension）。环$A_k$与$k[X]$只差幂零元，所以它们有相同的素理想，且$d = r$。每个坐标$x_i$都满足某个次数为$d_i$、系数在$\mathbb{F}_q[y_1, \dots, y_r]$中的首一方程。$X(\mathbb{F}_{q^m})$中的一点给出$y_1, \dots, y_r$在$\mathbb{F}_{q^m}$中的一组取值，所以这样的取值列表至多有$q^{mr}$个。对每个列表，至多有$c = d_1 \cdots d_n$个点。所以$\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$。
2. 设$X_1, \dots, X_l$是维数为$r$的各分支，$X_{l + 1}, \dots, X_t$是其余的分支。若$X$中的一点没有被$\sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert$恰好计数一次，则它属于某个满足$i < j \le l$的$X_i \cap X_j$，或者属于某个满足$j > l$的$X_j$。所有这些集合都是$\mathbb{F}_q$上多项式的零点集，其维数至多为$r - 1$。由第1部分，它们总共有至多$c_1q^{m(r - 1)}$个点，其中$c_1$是常数。每个点至多被计数$l$次，所以
$$ \Bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - \sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert \, \Bigr\rvert \le l\,c_1q^{m(r - 1)} . $$
每个满足$i \le l$的$X_i$在$k$上都是不可约的。由Lang–Weil定理，$\lvert X_i(\mathbb{F}_{q^m}) \rvert$与$q^{mr}$之差至多是常数倍的$q^{m(r - 1/2)}$。把这$l$个不等式与上面的不等式相加。
3. 满足$a^2 = -b^2$的点$(a, b) \ne (0, 0)$有$b \ne 0$和$(a/b)^2 = -1$。群$\mathbb{F}_{3^m}^\times$是阶为$3^m - 1$的循环群，所以它含有阶为$4$的元素，当且仅当$4$整除$3^m - 1$，也就是当且仅当$m$为偶数。当$m$为奇数时，只有一个点。当$m$为偶数时，该集合由两条直线$x = iy$和$x = -iy$组成，其中$i^2 = -1$，所以它共有$2 \cdot 3^m - 1$个点。这里$r = 1$，且两种情形下点数与$3^m$之差都是$3^m - 1$。当$m$很大时，这个差并不不超过$c \cdot 3^{m/2}$。该簇在$\mathbb{F}_3$上不可约，但在$k$上可约。这两个分支不是$\mathbb{F}_3$上多项式的零点集，所以第2部分也不适用。
:::

::: solution exr:vdim-n-hypersurfaces
证明完毕。证明沿用Eisenbud和Evans的思路：一次取一个形式，使坏集越来越小。

1. 我们可以选取坐标，使得$p = [0 : \dots : 0 : 1] \in X$，因为$X \ne \emptyset$。令$S' = k[x_0, \dots, x_{n - 1}]$，$S = S'[x_n]$。集合$C_B$由$p$以及所有这样的点组成：其前$n$个坐标给出$B$中的一点。当$B = \mathbb{P}^{n - 1}$时，有$C_B = \mathbb{P}^n$和$\dim B + 1 = n$。所以对这个$B$，命题就是定理。
2. 设$B$不可约，$P \subseteq S'$是它的素理想。形式$h \in S$是$x_n$中系数在$S'$中的多项式。我们用$\bar{h}$表示同一个多项式，但系数在整环$S'/P$中。若对所有形式$h \in I(X)$都有$\bar{h} = 0$，则$C_B \subseteq X$，并且取$g = 0$和$B' = \emptyset$即可。否则，取一个满足$\bar{g} \ne 0$的形式$g \in I(X)$，使$\bar{g}$关于$x_n$的次数$e$尽可能小。设$\rho \in S'$是一个形式，其类是$\bar{g}$的首项系数，所以$\rho \notin P$。设$h \in I(X)$是一个形式。带余除法给出，存在$N$，使得
$$ \bar\rho^N\bar{h} = u\,\bar{g} + v , \qquad u, v \in (S'/P)[x_n] , \quad \deg v < e . $$
我们可以取$u$和$v$为齐次形式。把$u$提升为$S$中的一个形式。则$v$是形式$\rho^Nh - ug$的类，它属于$I(X)$。由$e$的选取，得到$v = 0$。设$x \ne p$是$C_B$中的一点，满足$\rho(x) \ne 0$和$g(x) = 0$。$P$中的多项式在$x$处为零，所以我们可以用类来计算，于是$\rho(x)^Nh(x) = u(x)g(x) = 0$。因此，对每个形式$h \in I(X)$都有$h(x) = 0$，从而$x \in X$。所以，在$C_{B'}$之外，$g$对$B' = B \cap V(\rho)$是够用的。
3. 我们对$d = \dim B$作归纳来证明命题。当$d = -1$时，有$C_B = \{ p \} \subseteq X$，不需要任何形式。设$d \ge 0$，并设$B_1, \dots, B_l$是$B$的各分支。步骤2给出一个形式$g_i \in I(X)$，并对每个$B_i$给出一个形式$\rho_i \in S'$，其中当$g_i = 0$时$\rho_i = 1$。对每个$i$，选取一个形式$h_i \in S'$，它在所有满足$j \ne i$的$B_j$上为零，但在$B_i$上不为零。这样的形式存在，因为$B_j \not\supseteq B_i$。对每个$j$各取一个形式，作乘积。选取一个线性形式$L \in S'$，它在任何$B_i$上都不恒为零。现在令
$$ g = \sum_{i = 1}^l L^{m_i}h_ig_i , $$
其中数$m_i \ge 0$使所有非零项都是同次数的形式。则$g \in I(X)$。在$C_{B_i}$上只剩下下标为$i$的那一项。

设 $B' = \bigcup_i B_i \cap V(\rho_ih_iL)$。这是一个闭集。$B_i$的理想是素理想，并且不包含 $\rho_i$、$h_i$、$L$。因此有 $B_i \cap V(\rho_ih_iL) \ne B_i$，且 $\dim B' \le d - 1$。由归纳法可知，$I(X)$中存在 $d$个形式，它们在 $C_{B'}$中的公共零点正是 $X \cap C_{B'}$中的点（若所需形式不足，则加上形式 $0$）。再加上 $g$，这些形式共构成 $d + 1$个 $I(X)$中的形式。设 $x \in C_B$是这些形式的公共零点。若 $x = p$或 $x \in C_{B'}$，则 $x \in X$。否则 $\pi(x)$属于某个 $B_i$而不属于 $V(\rho_ih_iL)$。于是 $0 = g(x) = L(x)^{m_i}h_i(x)g_i(x)$给出 $g_i(x) = 0$，且由第2步得 $x \in X$。这证明了该命题。
:::

::: solution exr:vdim-monomials
1. @alg:vdim-monomial的程序及所有点的列表给出了下表。

| $n$ | $\dim P_n$ | $q = 2$ | $q = 3$ | $q = 5$ |
| --- | --- | --- | --- | --- |
| 2 | 1 | 3 | 5 | 9 |
| 3 | 2 | 5 | 11 | 29 |
| 4 | 2 | 8 | 21 | 65 |
| 5 | 3 | 13 | 43 | 181 |
| 6 | 3 | 21 | 85 | 441 |

2. 一个点属于$P_n$当且仅当没有两个相邻坐标同时不同于$0$。若$x_n = 0$，则前$n - 1$个坐标取$P_{n - 1}$中任意一点的值。若$x_n \ne 0$，则$x_n$有$q - 1$种取值，于是$x_{n - 1} = 0$，前$n - 2$个坐标取$P_{n - 2}$中任意一点的值。所以
$$ N_n(q) = N_{n - 1}(q) + (q - 1)N_{n - 2}(q) , \qquad N_0 = 1 , \quad N_1 = q , $$
其中$P_1 = \mathbb{A}^1$，且$P_0$是一个点。这给出
$$ \begin{aligned} N_2 &= 2q - 1 , & N_3 &= q^2 + q - 1 , & N_4 &= 3q^2 - 2q , \\ N_5 &= q^3 + 3q^2 - 4q + 1 , & N_6 &= 4q^3 - 2q^2 - 2q + 1 . \end{aligned} $$
$q = 2, 3, 5$的值与表格一致。$N_n$的次数是$\dim P_n$。首项系数是最高维分支的个数，即没有相邻元素的$\dim P_n$变量集合的个数。对于$n = 4$，这些是$\{ x_1, x_3 \}$、$\{ x_1, x_4 \}$和$\{ x_2, x_4 \}$。这与@exr:vdim-lang-weil的第2部分一致。
:::

::: solution exr:vdim-lean
```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X :=
  Topology.IsInducing.topologicalKrullDim_le Topology.IsInducing.subtypeVal
```

包含映射`Subtype.val : Y → X`诱导了`Y`的拓扑。该引理把`Y`中的不可约闭子集映射为它在`X`中的闭包。此映射保持严格包含关系，正如@thm:vdim-trdeg的证明所示，因此`Y`中的链可对应为`X`中长度相同的链。
:::
