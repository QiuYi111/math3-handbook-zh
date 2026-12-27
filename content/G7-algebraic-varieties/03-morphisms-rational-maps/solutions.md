---
title: 答案与解法
---

## 自我检测

::: answer chk:mrat-opening
1. 这个点是$(\tfrac{7}{25}, \tfrac{24}{25})$，三元组是$(7, 24, 25)$。
2. 由第一个表达式得$\varphi(1, 0) = [2 : 0] = [1 : 0]$，第二个表达式得$[0 : 0]$。两者都给出$\varphi(0, 1) = [1 : 1]$。
3. 当$t = \pm i$时。于是$1 + t^2 = 0$，第二个因式是常数$-(1 - t^2) = -2$。
:::

::: answer chk:mrat-regular
1. 由@eq:mrat-two-formulas，$f = y/(x + 1)$，其中两者都有定义。分母在$(1, 0)$处为$2 \ne 0$，并且$f(1, 0) = 0$。
2. 这个集合是$D(t(t - 1))$。由@thm:mrat-affine-regular，这些函数形如$g(t)/(t(t - 1))^m$，其中$g \in k[t]$，$m \ge 0$。
3. 集合$D(x)$是$p$在$X$中的一个开邻域。在它上面，$xy = 0$给出$y = 0$。
:::

::: answer chk:mrat-morphisms
1. 不，两种形式在$[0 : 1]$处都等于$0$。对于$x \ne 0$，这个映射是$[x^2 : xy] = [x : y]$，即$\mathbb{P}^1$上恒等映射的限制。
2. 形式$y$和$x$次数相同，它们唯一的公共零点是$[0 : 0 : 1]$。使用@prop:mrat-forms的第1部分。
3. 这个映射是$t \mapsto (t, 1/t)$。它的逆是投影$(x, y) \mapsto x$，是一个态射。
:::

::: answer chk:mrat-products
1. 在$\mathbb{P}^5$中。$3 \times 2$矩阵有三个$2 \times 2$子式，所以有三个方程。
2. 这个点是$\sigma([1 : 1], [1 : 1])$。这两条直线是$z = x$、$w = y$和$y = x$、$w = z$。
3. 是的，因为多项式$x_0y_0^2 - x_1y_1^2$是双齐次的，双次数为$(1, 2)$。当$y_1 = 0$时，我们得到$y_0 \ne 0$和$x_0 = 0$，所以唯一的点是$([0 : 1], [1 : 0])$。
:::

::: answer chk:mrat-complete
1. 所有$\mathbb{A}^1$，因为对每个$y$，$([y : 1], y)$都在该集合中。
2. 当$ae - bc = 0$时。矩阵$A_1$的行是$(a, b)$和$(c, e)$，它的行列式是$ae - bc$。这里次数$d = 1$就够了。
3. 这个函数在$[1 : 0]$处取值为$0$，在$[0 : 1]$处取值为$1$。这两个点在集合中都是开集，函数在每个点附近都是常数。这个簇不连通。
:::

::: answer chk:mrat-veronese
1. $N = \binom{5}{2} - 1 = 9$，且次数为$3$的曲线变为超平面截面。
2. 超平面为$x^2$的坐标等于$0$，因为$x^2 = 0$和$x = 0$有相同的点。
3. 三，因为$s^3 = t^3$有三个解$[s : t]$。
:::

::: answer chk:mrat-rational
1. $x/y$的定义域是$D(y)$。在$(a, 0)$处，当$a \ne 0$时，函数$y/x$取值为$0$，因此$x/y$不解析。原点位于这些点的闭包内。$[x : y]$的定义域是$\mathbb{A}^2 \setminus \{ (0, 0) \}$。在过原点的每条直线上，该映射是常数，而不同直线对应不同的值，因此原点上不可能有确定的值。
2. 地图 $t \mapsto t + 1/t$。
3. 图像是一条直线$y = 0$，它位于函数$x/y$的定义域$D(y)$之外。该映射不是主导的。
:::

::: answer chk:mrat-rational-varieties
1. $[x : y : z : w] \mapsto [y : z : w]$的逆映射为$[u : v : w] \mapsto [u^2 : uv : v^2 : vw]$。在$z \ne 0$且$v \ne 0$的地方，它们互为逆映射。
2. $\kappa([1 : 2 : 3]) = [6 : 3 : 2]$ 和 $\kappa([0 : 1 : 1]) = [1 : 0 : 0]$。
3. 方程 @eq:mrat-descent变为 $r^2q^3 = s^2p^2(p + q)$。它表明 $q$ 和 $p + q$ 是平方数，但对 $p$ 和 $p - q$ 没有说明。该引理需要四个平方数。
:::

## 练习题

::: solution exr:mrat-conic
三个形式$s^2, st, t^2$没有公共零点，因此映射$\psi$是态射，且$s^2 \cdot t^2 = (st)^2$。逆映射为
$$ \varphi([x : y : z]) = [x : y] = [y : z] . $$
在二次曲线$xz = y^2$上，两个表达式在两者均有定义的地方一致。如果$x = y = 0$且$y = z = 0$，则没有点剩余。因此$\varphi$是一个态射。我们有$\varphi(\psi([s : t])) = [s^2 : st] = [st : t^2] = [s : t]$。如果$x \ne 0$，则$\psi([x : y]) = [x^2 : xy : y^2] = [x^2 : xy : xz] = [x : y : z]$，同样地对于$z \ne 0$也成立。如果$x = z = 0$，则$y = 0$，所以这些情况都已涵盖。

第一个表达式在$[0 : 0 : 1]$处失效，第二个在$[1 : 0 : 0]$处失效。因此，两者均未能在整个圆锥曲线上定义反函数。
:::

::: solution exr:mrat-cusp-domain
在$x \ne 0$处函数是正则的。$Y$的唯一其他点是$(0, 0)$。由@ex:avar-cusp可知，环$k[Y]$是$k[t^2, t^3]$中关于$t$的多项式环，不含次数为$1$的项，包含$x = t^2$、$y = t^3$和$y/x = t$。假设$y/x$在$(0, 0)$处正则，则$t = g/h$满足$g, h \in k[t^2, t^3]$和$h(0) \ne 0$（@prop:mrat-local-ring）。在$g = th$中，$t$的系数是$h(0) \ne 0$，矛盾。因此该域是$Y \setminus \{ (0, 0) \}$。

函数$(y/x)^2 = x^3/x^2 = x$在$Y$上处处有定义。
:::

::: solution exr:mrat-segre-image
由$a = [a_0 : a_1]$和$b = [b_0 : b_1]$得坐标为$x = a_0b_0$、$y = a_0b_1$、$z = a_1b_0$和$w = a_1b_1$。对于$a = [1 : 2]$得到$z = 2x$和$w = 2y$，是一条直线。对于$b = [1 : 2]$得到$y = 2x$和$w = 2z$，是一条直线。对于$a = b$得到$y = z$，且点为$[a_0^2 : a_0a_1 : a_0a_1 : a_1^2]$。这是平面$y = z$中的二次曲线$xw = y^2$，由@exr:mrat-conic得出。它不是一条直线，因为它包含$[1 : 0 : 0 : 0]$、$[0 : 0 : 0 : 1]$和$[1 : 1 : 1 : 1]$。
:::

::: solution exr:mrat-node-inverse
反函数是有理函数$f = y/x$。对于$t \ne \pm 1$，我们有$f(\varphi(t)) = (t^3 - t)/(t^2 - 1) = t$。对于一个点$C$，其具有$x \ne 0$和$t = y/x$，方程给出$t^2 = x + 1$。因此$\varphi(t) = (x, tx) = (x, y)$。

假设$f$在$(0, 0)$的一个邻域$U$上是正则的。那么$f \circ \varphi$在开集$\varphi^{-1}(U)$上是正则的，该开集包含$1$和$-1$。它等于$t$，除了可能在$\pm 1$处，因此它处处等于$t$（@lem:mrat-continuous）。故有$f(0, 0) = f(\varphi(1)) = 1$和$f(0, 0) = f(\varphi(-1)) = -1$。但这不可能，因为在$k$中$1 \ne -1$。
:::

::: solution exr:mrat-line-minus-point
这个集合是$D(t)$，由@prop:mrat-affine-basis可知它是仿射的，其环为$k[t, t^{-1}]$。该环的单位$t$不是常数。环$k[t]$的单位是非零常数。所以这两个环不是$k$-代数同构，这两个簇也不同构。

同构对应于$k$-代数$k[t, t^{-1}]$的自同构$\alpha$。这样的$\alpha$把$t$送到一个单位。设$fg = 1$，并把$f = t^if_0$和$g = t^jg_0$写成多项式$f_0, g_0$，它们在$0$处不为$0$。则$f_0g_0 = t^{-i - j}$。左边是在$0$处不为$0$的多项式，所以它是$1$，且$f_0$是常数。所以$\alpha(t) = ct^i$等于$c \ne 0$。$\alpha$的像是$k[t^i, t^{-i}]$。它仅当$i = \pm 1$时才包含$t$。因此，同构是$t \mapsto ct$和$t \mapsto c/t$，其中$c \ne 0$。
:::

::: solution exr:mrat-line-to-affine
1. 设$f$在$\mathbb{P}^1$上正则，且$t = x_1/x_0$。在$x_0 \ne 0$上它是多项式$g(t)$，在$x_1 \ne 0$上是多项式$h(1/t)$，由@thm:mrat-affine-regular。对所有$t \ne 0$都有$g(t) = h(1/t)$。乘以$t^m$并满足$m = \deg h$。则$t^mg(t) = t^mh(1/t)$，其中右边是次数至多为$m$的多项式。所以$\deg g = 0$或$g = 0$，且$f$在一个稠密集上为常数，因此在整个$\mathbb{P}^1$上为常数。
2. 我们可以假设目标是一个$\mathbb{A}^m$的闭子集。该态射的坐标是$\mathbb{P}^1$上的正则函数，由@prop:mrat-to-affine可知，它们是常数。
3. 设$p \ne q$为$\mathbb{P}^n$上的点。连接它们的直线是映射$\mathbb{P}^1 \to \mathbb{P}^n$、$[s : t] \mapsto [sa + tb]$的像，且满足$p = [a]$和$q = [b]$。由第2部分可知，该映射在此直线上为常值，因此在$p$和$q$处取相同的值。
:::

::: solution exr:mrat-graph
1. 设 $Y \subseteq \mathbb{P}^m$。点 $([a], [b])$ 在 $\mathbb{P}^m \times \mathbb{P}^m$ 上，满足 $a_ib_j = a_jb_i$ 对所有 $i, j$ 成立，这些点是使得 $a$ 与 $b$ 线性相关的点，即 $[a] = [b]$。这些方程是双次齐次的。因此，$\mathbb{P}^m$ 的对角线是闭合的，而 $\Delta_Y$ 是它与 $Y \times Y$ 的交点。
2. 中的$X \times Y \to Y \times Y$，$(p, q) \mapsto (\varphi(p), q)$，由@prop:mrat-product的第3部分是态射，因为它的各分量都是态射。所以它是连续的，且$\Gamma_\varphi$是$\Delta_Y$的原像。映射$X \to \Gamma_\varphi$，$p \mapsto (p, \varphi(p))$，由同一命题是态射，且向$X$的投影是它的逆映射。
3. 映射 $X \to Y \times Y$、$p \mapsto (\varphi(p), \psi(p))$是态射，$\Delta_Y$的原像集合是满足 $\varphi = \psi$的点集。因此该集合是闭集。如果它包含一个稠密集，则它是 $X$。
:::

::: solution exr:mrat-cremona-line
*设 $a, b, c$ 全非零。* 那么 $L$ 不含角点，且位于定义域内。对于 $xyz \ne 0$，点 $\kappa([x : y : z]) = [u : v : w]$ 满足 $x : y : z = vw : uw : uv$。所以 $\kappa$ 给出了一个双射：从 $L$ 中满足 $xyz \ne 0$ 的点，到方程为 $avw + buw + cuv = 0$ 的二次曲线 $\Gamma$ 中满足 $uvw \ne 0$ 的点。 $L$ 的其余点是 $[0 : c : -b]$、$[c : 0 : -a]$ 和 $[b : -a : 0]$。它们映到三个角点。二次曲线 $\Gamma$ 与三角形的边只在角点处相交：对 $u = 0$，我们得到 $vw = 0$。所以 $\kappa(L) = \Gamma$，它是闭集。它不是直线，因为三个角点不共线。

其中有一个为零，设为$a = 0$。则$L$经过角点$[1 : 0 : 0]$，其上的点是$[u : cr : -br]$。当$r \ne 0$时，像是$[-bcr^2 : -bur : cur] = [-bcr : -bu : cu]$。这些是直线$cy + bz = 0$上的点，除去$[0 : -b : c]$。闭包是这条直线，它也经过同一个角点。

*其中两个为零*，设为$b = c = 0$。则$L$是边$x = 0$，它定义域内的点满足$yz \ne 0$。它们都映到$[1 : 0 : 0]$。像是一个点，而且是闭集。

所以，像的闭包是直线，当且仅当直线恰好经过一个角点。
:::

::: solution exr:mrat-complement
1. 写出$\mathbb{P}^5$的坐标对应的单项式。超平面$H_F$是$z_{xy} - z_{zz} = 0$。在其外部，我们除以$z_{xy} - z_{zz}$，并取$\mathbb{A}^5$在$X$上的函数的坐标$a, b, c, u, v$。
$$ a = \frac{x^2}{F} , \quad b = \frac{y^2}{F} , \quad c = \frac{z^2}{F} , \quad u = \frac{xz}{F} , \quad v = \frac{yz}{F} . $$
第六个商是$xy/F = c + 1$，因为$xy = F + z^2$。方程@eq:mrat-veronese-equations说明：以$(a, c + 1, u)$、$(c + 1, b, v)$、$(u, v, c)$为行的对称矩阵，所有$2 \times 2$阶子式都是$0$：
$$ ab = (c + 1)^2 , \quad ac = u^2 , \quad bc = v^2 , \quad av = (c + 1)u , \quad bu = (c + 1)v , \quad uv = c(c + 1) . $$
这六个方程定义了$\mathbb{A}^5$的闭子集，并且由@prop:mrat-veronese可知，它同构于$X$。例如$[1 : 1 : 0]$对应于$(1, 1, 0, 0, 0)$。
2. 形如$G/F^m$的商在$X$上是正则的，因为$F$在那里没有零点。反过来，设$\ell = \sum c_\alpha z_\alpha$是$H_F$的线性形式。$\mathbb{P}^N \setminus H_F \cong \mathbb{A}^N$的坐标函数是函数$z_\alpha/\ell$的线性组合。由@thm:mrat-affine-regular可知，$\nu_d(X)$上每个正则函数都是这些函数的多项式。$z_\alpha/\ell$的拉回是$x^\alpha/F$。所以$X$上每个正则函数都是函数$x^\alpha/F$的多项式，其中$|\alpha| = d$。取公分母$F^m$，得$G/F^m$，其中$G$是$md$次形式。
3. 函数$x_0/x_1 = x_0^2/F$在$X$上是正则的，其反函数$x_1/x_0 = x_1^2/F$也是正则的。它不是常数函数，因为在$[1 : \lambda : 0 : \dots : 0]$处取值为$1/\lambda$，且满足$\lambda \ne 0$。所以$\mathcal{O}_X(X)$有一个非常数的单位。$k[x_1, \dots, x_n]$的所有单位都是常数。因此，正则函数环在$k$-代数意义下不相等，$X$也不与$\mathbb{A}^n$同构。
:::

::: solution exr:mrat-quadric-plane
1. 假设$V(F, G) = \emptyset$。由@thm:pvar-nullstellensatz可知，理想$(F, G)$包含$S_d$，对所有充分大的$d$成立，其中$S = k[x, y, z]$。令$D(e) = \dim S_e = \binom{e + 2}{2}$对$e \ge 0$成立，并取$d \ge m + n$。该理想中次数为$d$的部分是以下映射的像：
$$ S_{d - m} \times S_{d - n} \to S_d , \qquad (A, B) \mapsto AF + BG . $$
核包含数对$(GC, -FC)$，其中$C \in S_{d - m - n}$。它们构成一个维数为$D(d - m - n)$的空间，因为$S$是整环。所以像的维数至多为
$$ D(d - m) + D(d - n) - D(d - m - n) = D(d) - mn . $$
为看到最后一个等式，代入$D(e) = \tfrac12(e + 1)(e + 2)$。在$D(d) - D(d - m) - D(d - n) + D(d - m - n)$中，常数项和线性项相互抵消，剩下$\tfrac12\bigl( d^2 - (d - m)^2 - (d - n)^2 + (d - m - n)^2 \bigr) = mn$。由于$mn > 0$，像不是$S_d$，矛盾。
2. 开集$U_0 \times U_0$在$\mathbb{P}^1 \times \mathbb{P}^1$中，与$\mathbb{A}^2$同构（由@prop:mrat-product），因此也是$\mathbb{P}^2$的开集。此外，$\mathbb{P}^1 \times \mathbb{P}^1$是不可约的：四个集合$U_i \times U_j$都是不可约的，且每个都与$U_0 \times U_0$相交。所以$U_0 \times U_0$是稠密且不可约的。现在使用@cor:mrat-birational。
3. 设$\varphi : \mathbb{P}^1 \times \mathbb{P}^1 \to \mathbb{P}^2$是一个同构。集合$A = \{ [1 : 0] \} \times \mathbb{P}^1$和$B = \{ [0 : 1] \} \times \mathbb{P}^1$是闭的、无限的且互不相交。所以$\varphi(A)$和$\varphi(B)$也是闭的、无限的且互不相交，且它们都不是$\mathbb{P}^2$。我们断言：任何闭的无限集$Z \ne \mathbb{P}^2$都包含一条曲线$V(F)$，其方程是正次数的形式$F$。其中一块，比如$U_0 \cong \mathbb{A}^2$，包含$Z$的无穷多个点。它不包含在$Z$中，因为它是稠密的。由@prop:avar-plane-closed可知，$\mathbb{A}^2$的闭真子集是一个有限集与一个集合$V(f)$的并，而这里$f$不是常数。所以$Z$包含$V(f)$在$\mathbb{P}^2$中的闭包。由@cor:pvar-hypersurface-closure可知，这个闭包是$V(F)$，其中$F$是$f$的齐次化。因此$\varphi(A)$和$\varphi(B)$分别包含曲线$V(F)$和$V(G)$。由第1部分可知，这两条曲线有公共点，矛盾。
:::

::: solution exr:mrat-to-affine
设$y_1, \dots, y_m$为$Y$上的坐标函数，因此$\varphi_i = y_i \circ \varphi$。

1. $y_i$在$Y$上正则。所以如果$\varphi$是态射，则$\varphi_i$正则。反之，设所有$\varphi_i$都正则。对于$m$个变量中的多项式$g$，函数$g \circ \varphi = g(\varphi_1, \dots, \varphi_m)$是正则函数的乘积之和，所以它是正则的。集合$V(g) \cap Y$的原像是它的零点集，由@lem:mrat-continuous可知是闭集。$Y$的每个闭子集都是这类集合的交，所以$\varphi$是连续的。现在设$V \subseteq Y$为开集，$f \in \mathcal{O}_Y(V)$且$p \in \varphi^{-1}(V)$。在$\varphi(p)$的一个邻域$V'$上，有$f = g/h$，其中$g, h$是多项式，且$h$在$V'$上没有零点。那么在开集$\varphi^{-1}(V')$上，$f \circ \varphi = (g \circ \varphi)/(h \circ \varphi)$是正则函数的商，且分母没有零点。所以$f \circ \varphi$在$p$附近正则。
2. 拉回$\varphi^* : k[Y] \to \mathcal{O}_X(X)$决定了坐标$\varphi_i = \varphi^*y_i$，因此决定了$\varphi$。设$\alpha : k[Y] \to \mathcal{O}_X(X)$是$k$-代数的同态。令$\varphi_i = \alpha(y_i)$，并设$\varphi : X \to \mathbb{A}^m$是以这些坐标为分量的映射。对于$G \in I(Y)$，有$G(\varphi_1, \dots, \varphi_m) = \alpha(G(y_1, \dots, y_m)) = 0$。所以$\varphi(X) \subseteq V(I(Y)) = Y$。由第1部分可知，$\varphi$是到$Y$的态射。同态$\varphi^*$和$\alpha$在$k[Y]$的生成元$y_i$上一致，因此它们相等。
:::

::: solution exr:mrat-curve-extend
1. 由@prop:mrat-forms可知，映射$\varphi$在非空开集$U \subseteq \mathbb{P}^1$上由一个一次的二元形式$F_0, \dots, F_m$给出。它们并非全为$0$。将它们除以它们的最大公因式。该映射在$U$上，或在一个更小的非空开集上，不会改变。新形式的公共零点$[a : b]$将给出公共因子$bs - at$。因此它们没有公共零点，且定义了一个态射$\psi : \mathbb{P}^1 \to \mathbb{P}^m$。预像$\psi^{-1}(X)$是闭集，并包含一个非空开集，所以它是$\mathbb{P}^1$。因此$\psi$是到$X$的态射，表示$\varphi$。
2. 二次Cremona变换$\mathbb{P}^2 \dashrightarrow \mathbb{P}^2$在三个点上没有定义（@prop:mrat-cremona）。有理函数$x_1/x_0 : \mathbb{P}^1 \dashrightarrow \mathbb{A}^1$不是常数。由@cor:mrat-constant可知，它在$\mathbb{P}^1$上不正则。
:::

::: solution exr:mrat-pgl2
设$\varphi$是$\mathbb{P}^1$的同构，且设$\infty = [1 : 0]$。由@prop:pvar-frames可知，存在射影映射$\alpha$，满足$\alpha(\varphi(\infty)) = \infty$。则$\alpha \circ \varphi$是把$\infty$映到$\infty$的同构。所以它限制为$\mathbb{P}^1 \setminus \{ \infty \} = \mathbb{A}^1$（坐标为$s/t$）的同构。这个限制是多项式$g$，其逆是多项式$h$，满足$h(g(x)) = x$。所以$\deg g \cdot \deg h = 1$和$g(x) = \lambda x + \mu$，且$\lambda \ne 0$。因此$\alpha \circ \varphi$在$\mathbb{A}^1$上与射影映射$\beta : [s : t] \mapsto [\lambda s + \mu t : t]$一致，并且在$\infty$处也一致。所以$\varphi = \alpha^{-1} \circ \beta$是射影映射，由一个可逆矩阵给出。
:::

::: solution exr:mrat-resultant
1. 集合$Z = \{ (p, F, G) : F(p) = G(p) = 0 \}$在$\mathbb{P}^1 \times \mathbb{A}^{m + n + 2}$中是闭的，依据@prop:mrat-product的第4部分：它的两个方程关于$s, t$是齐次的，系数是坐标$a_i, b_j$的多项式。集合$R$是$Z$在$\mathbb{A}^{m + n + 2}$中的像。由@thm:mrat-complete可知它是闭的。
2. 源具有维度$n + m$，$S_{m + n - 1}$也具有该维度。设$(F, G) \in R$有一个公共零点$p$。则所有$AF + BG$都在$p$处为$0$。存在一个次数为$m + n - 1$的单项式，在$p$处不为$0$。因此该映射不是满射，其行列式为$0$。现在设$(F, G) \notin R$。则$F \ne 0$和$G \ne 0$，因为每一个正次数的二元形式都有零点。假设$AF + BG = 0$。形式$F$是若干一次形式的乘积，且其中任何一个都不整除$G$，因为不存在公共零点。所以$F$整除$B$。由于$\deg B = m - 1 < m$，得到$B = 0$，进而得到$A = 0$。该映射是单射，其行列式不是$0$。
3. 把$f(x) = F(x, 1) = a_0x^m + \dots + a_m$和$g(x) = G(x, 1) = b_0x^n + \dots + b_n$放在一起。萨维斯特矩阵的行是乘积$x^if$的系数，对应于$i < n$与$x^jg$分别乘以$j < m$。所以如果$a_0b_0 \ne 0$，那么$\operatorname{Res}(F, G)$就是萨维斯特行列式，由A5可知，它是$f$与$g$的结式。符号取决于基的顺序。在这种情况下，$[1 : 0]$不是$F$的零点。如果仅有一个$a_0, b_0$等于$0$，那么$[1 : 0]$就不是公共零点。对于非零的$f$和$g$，$\operatorname{Res}(F, G)$则在符号上等于$f$与$g$的结式乘以另一个$a_0, b_0$的幂。因此没有遗漏。如果$a_0 = b_0 = 0$，那么$[1 : 0]$是$F$与$G$的公共零点，但$f$与$g$的次数小于$m$与$n$，可能没有公共零点。例如，$F = st$与$G = (s + t)t$有公共零点$[1 : 0]$，而$f = x$与$g = x + 1$的结式为$1$。$f$与$g$的结式遗漏了无穷远点。
:::

::: solution exr:mrat-pgln
1. *存在性。* 由@prop:mrat-forms可知，$\varphi$在非空开集上表现为一次形式。将它们除以它们的最大公因式（一个形式），在该因式不为$0$的地方，这一操作不会改变结果。

一个除法。设$F_0, \dots, F_m$为互无公因式的形式，设$G_0, \dots, G_m$为任意的一次形式，在某个非空开集上满足$\varphi$。我们证明存在一个形式$H$，使得$G_i = HF_i$对所有$i$成立。在某个非空开集上，向量$F(p)$与$G(p)$成比例，因此$F_iG_j = F_jG_i$在那里成立，并作为形式成立。假设$F_j \ne 0$，设$\pi$是$F_j$的一个素因子，其重数为$e$。存在一个$i$，使得$\pi$不能整除$F_i$。由$F_iG_j = F_jG_i$可知，$\pi^e$整除$G_j$。所以$F_j$整除$G_j$和$G_j = H_jF_j$。若$F_j = 0$，则$F_iG_j = 0$对所有$i$成立，故$G_j = 0$。若$F_i$和$F_j$均非零，则$F_iH_jF_j = F_jH_iF_i$，故$H_i = H_j$。这就是$H$。

*唯一性。* 如果 $G_i$ 也没有公因子，那么 $H$ 是常数。

*定义域。* 当$F_i$并非全为$0$时，它们定义$\varphi$。反之设$p \in \operatorname{dom} \varphi$。由@prop:mrat-forms可知，$\varphi$在$p$附近由形式$G_i$给出，而这些形式在$p$处并非全为$0$。由于$G_i = HF_i$，$F_i$在$p$处并非全为$0$。

2. 对于$n = 0$无需证明。设$n \ge 1$。设$\varphi$是$\mathbb{P}^n$的一个同构，且设$F = (F_0, \dots, F_n)$和$G = (G_0, \dots, G_n)$分别是$\varphi$和$\varphi^{-1}$在第1部分中的形式，次数为$d$和$e$。这两个映射处处有定义，因此由第1部分可知，$F_i$没有公共零点，$G_i$也没有公共零点。次数为$de$的形式$G_i(F_0, \dots, F_n)$给出恒等式，该恒等式也由$x_0, \dots, x_n$给出。由第1部分的除法可知
$$ G_i(F_0, \dots, F_n) = H\,x_i , \qquad i = 0, \dots, n , $$
使得形式$H$的次数为$de - 1$。若$H$不是常数，则它在$\mathbb{P}^n$中有一个零点$p$。于是$F(p)$是非零向量，并且是所有$G_i$的公共零点，这是不可能的。所以$H$是常数，$de = 1$，且$d = 1$。$F_i$是线性形式。它们没有公共零点，所以其矩阵可逆。由第1部分的唯一性，两个矩阵给出相同映射当且仅当其中一个是另一个的倍数。这就是群$\mathrm{PGL}_{n + 1}(k)$。
:::

::: solution exr:mrat-cubic-threefold
我们使用两个事实。由@exr:mrat-quadric-plane知，平面上两个正次形式必有公共零点，即使其中一个或两个为零形式也成立。若一个形式是$G_1H_1 + G_2H_2$之和，则由乘积法则，它及其所有偏导数在$G_1, H_1, G_2, H_2$的每一个公共零点处都为零。

*第1步.* 假设 $F = GH$，其中 $\deg G, \deg H > 0$。$G$ 和 $H$ 限制在 $\mathbb{P}^4$ 中的一个平面上，有公共零点。由第二条事实并取 $G_2 = H_2 = 0$，它是 $F$ 及其所有偏导数的公共零点。这与光滑性矛盾。所以 $F$ 不可约，$X$ 也不可约。假设 $X$ 包含一个平面，这个平面由两个线性形式 $\ell = m = 0$ 给出。则 $F = \ell A + mB$，其中 $A, B$ 是次数为 $2$ 的形式。它们在这个平面上有公共零点，而且在该点处 $\ell = m = A = B = 0$。这又是矛盾。

*第2步.* 因为$F$在$L$上为零，所以它的每个单项式都包含某个$y_j$。按$s$和$t$的幂次整理，得到@eq:mrat-threefold。在$p = [s : t : 0]$处，形式$F$以及对$s$和$t$的偏导数都是$0$。对$y_j$的偏导数是$\ell_p$中$y_j$的系数，因为其他各项都含两个因子$y_i$。由于$X$是光滑的，这些系数中必有一个不为$0$。

*第3步.* 将$p = (s, t, 0)$和$q = (u, v, y)$写成向量形式。在$F(\lambda p + \mu q)$中按$\lambda$和$\mu$的幂次排序：
$$ F(\lambda p + \mu q) = \lambda^2\mu\,\ell_p(y) + \lambda\mu^2 D + \mu^3 F(q) , $$
$$ D = 2su\,a(y) + (sv + tu)\,b(y) + 2tv\,c(y) + s\,d(y) + t\,e(y) . $$
若$\ell_p(y) = 0$，则为$\mu^2(\lambda D + \mu F(q))$。所以$p$，其中$\mu = 0$被计算两次，第三个点是$Dq - F(q)p$。当$D$和$F(q)$不同时为$0$时定义，即直线不位于$X$内。

对$p = [1 : t]$，把$\ell_p(y) = \alpha_1(t)y_1 + \alpha_2(t)y_2 + \alpha_3(t)y_3$写成多项式$\alpha_j \in k[t]$的形式。它们不全为$0$，且可假设$\alpha_3 \ne 0$。对$(t, v, \eta_1, \eta_2) \in \mathbb{A}^4$，令
$$ p = (1, t, 0) , \qquad q = (0, v, y) , \qquad y = (\alpha_3(t)\eta_1, \ \alpha_3(t)\eta_2, \ -\alpha_1(t)\eta_1 - \alpha_2(t)\eta_2) . $$
然后 $\ell_p(y) = 0$，且 $(t, v, \eta_1, \eta_2) \mapsto [Dq - F(q)p]$由多项式给出。如果这些多项式并非全为 $0$，则这是一个有理映射 $\Phi : \mathbb{A}^4 \dashrightarrow X$。步骤5表明它们并非如此。

*第4步.* 对$y \in k^3 \setminus \{ 0 \}$，设$P_y$为形如$[s : t : \mu y]$的点所构成的平面，坐标为$s, t, \mu$。在这个平面上，$F = \mu Q_y$，其中
$$ Q_y = a(y)s^2 + b(y)st + c(y)t^2 + \mu\bigl( d(y)s + e(y)t \bigr) + \mu^2f(y) . $$
这里 $\mu = 0$ 是 $L$，且由第1步知 $Q_y \ne 0$。假设对每个 $y$，$Q_y$ 都是两个一次形式的乘积。我们由此推出矛盾。

*过$L$中每一点的许多直线。* 设$p \in L$。方程$\ell_p(y) = 0$定义了一个$2$维子空间$K \subseteq k^3$。对$y \in K \setminus \{ 0 \}$，有$Q_y(p) = \ell_p(y) = 0$。所以$Q_y$的两个线性因子中有一个在$p$处为零。它定义一条过$p$的直线$M_y \subseteq X \cap P_y$。若$M_y = L$，则$\mu$整除$Q_y$，且$a(y) = b(y) = c(y) = 0$。这只能对有限多个$[y] \in \mathbb{P}(K)$发生。否则线性形式$a, b, c$在$K$上为$0$，于是它们分别是$a_0\ell_p$、$b_0\ell_p$、$c_0\ell_p$的倍数。二元形式$a_0s^2 + b_0st + c_0t^2$有零点$p'$，于是$\ell_{p'} = 0$，与第2步矛盾。对不同$[y]$，平面$P_y$只交于$L$。所以$X$中有无穷多条直线经过$p$。

*$p$处的方程。* 选取$\mathbb{P}^4$的坐标$x_0, \dots, x_4$，使$p = [1 : 0 : \dots : 0]$，并写出
$$ F = x_0^2\,\ell + x_0\,q + g $$
其中$\ell, q, g$是$x_1, \dots, x_4$中次数为$1, 2, 3$的形式。则$\ell \ne 0$，如第2步。过$p$和$[0 : x_1 : \dots : x_4]$的直线位于$X$中，当且仅当在该点处$\ell = q = g = 0$。所以，在$\mathbb{P}^3$中由$x_1, \dots, x_4$为坐标的平面$\ell = 0$上，限制$\bar q$和$\bar g$有无穷多个公共零点。两个二元多项式若没有公因子，就只有有限多个公共零点（@prop:avar-plane-closed）。我们在该平面的三个仿射块上应用这一点。由此得到$\bar q = 0$，或者$\bar q \ne 0$与$\bar g$有公因子。

- 假设它们有一个公共的线性因子$\bar m$，其中$m$是$x_1, \dots, x_4$中的一个线性形式。则$\ell$、$q$和$g$在$\ell = m = 0$处为零，$F$也为零。因此$X$包含一个平面，与步骤1矛盾。
- 假设$\bar q$不可约且整除$\bar g$。则$g = \ell r + qm$，其中$r$是次数为$2$的形式，$m$是次数为$1$的形式，并且
$$ F = \ell\,(x_0^2 + r) + q\,(x_0 + m) . $$
线性形式$\ell$和$x_0 + m$线性无关，所以它们在$\mathbb{P}^4$中定义了一个平面。在这个平面上，形式$x_0^2 + r$和$q$有公共零点。由第二个事实，这与光滑性矛盾。
- 所以 $\bar q = 0$，也就是说 $\ell$整除 $q$。这对 $L$ 上的每一个点 $p$ 都成立。

*$L$上的三个点。* 我们从@eq:mrat-threefold计算$\ell$和$q$。在$p = [1 : 0]$处取$x_0 = s$。于是$\ell = a$且$q = bt + d$。所以$a$整除$b$。同理，点$[0 : 1]$表明$c$整除$b$。对点$[1 : 1]$，用$t + s$代替$t$。于是$\ell = a + b + c$，而$q$中含$t$的项是$(b + 2c)t$。所以$a + b + c$整除$b + 2c$。若$a$和$c$成比例，则$a, b, c$都是同一个线性形式的倍数，而前面已看到这不可能。所以$a$和$c$线性无关，且都整除线性形式$b$。因此$b = 0$，且$a + c$整除$2c$。由于$\operatorname{char} k \ne 2$，这与线性无关矛盾。

*第5步.* *一个不在$X$的任何与$L$相交的直线上的点。* 取第4步中的$y$，使$Q_y$不可约。它在$P_y$中的零点集是无限的，不含直线，与$L$至多交于两点。所以它有一个点$x \notin L$。假设直线$M \subseteq X$过$x$且与$L$相交。则$M \subseteq P_y$且$M \ne L$；因此，在$M$上$\mu Q_y = 0$推出在$M$上$Q_y = 0$，矛盾。

*这样的点构成开集。* 考虑点$(p, x) \in L \times X$，其中$x = [q]$，$q = (u, v, y)$，且满足$\ell_p(y) = 0$和$D = 0$。这些方程对$p$和$q$是双齐次的，所以它们定义闭集$T$。由第3步的公式，当$x \notin L$时，点对属于$T$当且仅当过$p$和$x$的直线位于$X$中。由@thm:mrat-complete，$T$在$X$中的像是闭集；由本步第一部分，它不是$X$。所以像的补集$X_1$是开集且非空。当$x \in L$时，有$y = 0$，所以$(p, x) \in T$。因此$X_1$不含$L$中的任何点。

*结束。* 设$p_1, \dots, p_r$是点$[0 : 1]$和$L$中满足$\alpha_3(t) = 0$的点$[1 : t]$。设$X_2$是所有$x \in X_1$组成的集合，其中对一切$i$都有$\ell_{p_i}(y) \ne 0$。不可约三次曲线$X$不包含在任何超平面中，所以$X_2$是开集且非空。设$x = [u : v : y] \in X_2$。二元形式$a(y)s^2 + b(y)st + c(y)t^2$有零点$p$。所以$\ell_p(y) = 0$，而$p$不等于任何$p_i$。因此$p = [1 : t]$，且$\alpha_3(t) \ne 0$。过$p$和$x$的直线不在$X$内，并且经过点$[0 : v - ut : y]$。由于$\ell_p(y) = 0$和$\alpha_3(t) \ne 0$，向量$y$具有第3步中的形式，其中对$j = 1, 2$取$\eta_j = y_j/\alpha_3(t)$。因此$\Phi(t, v - ut, \eta_1, \eta_2)$有定义，它是这条直线上的第三个点，即$x$。

因此，$\Phi$的像包含不可约簇$X$的非空开集$X_2$。所以$\Phi$是支配映射。由于$\mathbb{A}^4$是$\mathbb{P}^4$中的开集，簇$X$是有理单有理的。
:::

::: solution exr:mrat-quadric-f7
该程序计算两个列表。函数`normal`将点在$\mathbb{F}_7$上缩放，使其第一个非零坐标为$1$，且`Second`为@alg:mrat-param。

```go file=examples/G7/maps/maps.go region=census
q := X(0).Mul(X(3)).Sub(X(1).Mul(X(2)))
p := []int{1, 0, 0, 0}
for _, a := range points(3, m) {
    if q.At(a)%m == 0 {
        if u := normal(a[1:], m); u != nil {
            over[[3]int(u)] = append(over[[3]int(u)], a)
        }
    }
}
for _, u := range points(2, m) {
    back[[3]int(u)] = Second(q, p, append([]int{0}, u...), m)
}
```

对于$m = 7$它得到如下结果。

| 平面上的点 $[y : z : w]$ | 数量 | 每个点上方二次曲面上的点数 | 在 $\rho$ 下的像 |
|---|---|---|---|
| $w \ne 0$ | $49$ | $1$ | 该点上方二次曲面上唯一的点 |
| $[1 : 0 : 0]$ 和 $[0 : 1 : 0]$ | $2$ | $7$ | 未定义 |
| 其余满足 $w = 0$ 的点 | $6$ | $0$ | $p$ |

手工计算：对于$w \ne 0$，方程有一个解$x = yz/w$。对于$w = 0$，它是$yz = 0$，有$x$个自由变量。因此在$[1 : 0 : 0]$和$[0 : 1 : 0]$上，有$7$个点$[x : 1 : 0 : 0]$和$[x : 0 : 1 : 0]$，而在直线$w = 0$上的其他$6$个点上则没有。点$p$没有像点。二次曲面有$49 + 2 \cdot 7 + 1 = 64 = 8^2$个点，如同@ex:mrat-quadric所示，平面有$49 + 2 + 6 = 57$个点。双射在二次曲面上通过$p$的两条直线以及平面上的直线$w = 0$上失效。
:::

::: solution exr:mrat-segre-lean
由于 $b' \ne 0$，存在指标 $j$ 使 $b'_j \ne 0$。令 $r = c\,b_j/b'_j$。则对一切 $i$，有 $a'_i = c\,a_ib_j/b'_j = r\,a_i$。若 $r$ 为 $0$，则 $a'$ 为 $0$。所以 $r \ne 0$。由对称性，$b'$ 是 $b$ 的非零倍数，而两组点给出相同的点。Lean 中的证明按此进行。假设 $c \ne 0$ 并不需要，因为它可由 $a' \ne 0$ 和 $b' \ne 0$ 推出。

```lean
import Mathlib.Algebra.Field.Basic
import Mathlib.Tactic

example {k : Type*} [Field k] {a a' b b' : Fin 2 → k} (ha' : a' ≠ 0) (hb' : b' ≠ 0)
    {c : k} (h : ∀ i j, a' i * b' j = c * (a i * b j)) :
    ∃ r : k, r ≠ 0 ∧ ∀ i, a' i = r * a i := by
  obtain ⟨j, hj⟩ := Function.ne_iff.mp hb'
  have hj' : b' j ≠ 0 := by simpa using hj
  have key : ∀ i, a' i = c * b j / b' j * a i := fun i => by
    field_simp
    linear_combination h i j
  refine ⟨c * b j / b' j, fun hr => ha' ?_, key⟩
  funext i
  simp [key i, hr]
```
:::
