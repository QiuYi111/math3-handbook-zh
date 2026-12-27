---
title: 答案与解法
---

## 自我检测

::: answer chk:pvar-opening
1. 对于$x = 0$它给出$(0, -1)$，对于$x = 1$它给出$(1, 0)$。
2. 这条直线张成平面$2x + 3y = 5z$。取$z = 0$后，得到过$(3, -2, 0)$的直线。
3. 平面$z = 1$不经过锥面中满足$z = 0$的直线。那里$x^2 + y^2 = 0$，所以这些直线是过$(1, i, 0)$和$(1, -i, 0)$的直线。
:::

::: answer chk:pvar-space
1. 它存在于$y \ne 0$和$z \ne 0$这两部分中。在第一部分中是$(x, z) = (0, 2)$，在第二部分中是$(x, y) = (0, \tfrac12)$。
2. 两个方程之差为$z = 0$，于是$x = -y$。该点是$[1 : -1 : 0]$。
3. 在$\mathbb{P}^4$中，它们在一个至少为$2 + 2 - 4 = 0$维的线性子空间内相交，因此至少在一点处相交。在$\mathbb{P}^5$中，它们可能互不相交，因为$2 + 2 = 5 - 1$。如果确实如此，则通过每个位于它们之外的点，恰好有一条直线能同时与两者相交。
:::

::: answer chk:pvar-varieties
1. 第一个是$(x, y^2)$，由形式生成，因此是齐次的。第二个不是。它包含$x + y^2$，但不包含$x$，因为每一个非零的$x + y^2$的倍数的次数至少为$2$。
2. 它是三条过$0$且在$\mathbb{A}^2$中的直线的并集。
3. $\binom{2 + 3}{2} = 10$.
:::

::: answer chk:pvar-nullstellensatz
1. 一个单项式$x^ay^b$属于理想当且仅当$a \le 2$且$b \le 1$。这样的单项式的最高次数是$3$，因此$d = 4$。
2. 零点是 $[1 : 0]$ 和 $[0 : 1]$。理想是 $(xy)$：它是素理想，且 $(xy)^2 = x^2y \cdot y$ 在给定的理想中。
3. 由$y = 0$得$x^3 - xz^2 = x(x - z)(x + z) = 0$。这些点是$[0 : 0 : 1]$、$[1 : 0 : 1]$和$[-1 : 0 : 1]$。在特征$2$下，后两个点相同。
:::

::: answer chk:pvar-closure
1. $y^2z = x^3 + x^2z$。对于$z = 0$，我们得到$x^3 = 0$，所以唯一的无穷远点是$[0 : 1 : 0]$。
2. 其闭包是$yz^3 = x^4$，而$y = 1$给出$z^3 = x^4$。
3. 例如$F = xz$。集合$V(F) \cap \mathbb{A}^2$是直线$x = 0$的一部分，其闭包是$V(x)$，但缺少无穷远处的其余部分。
:::

::: answer chk:pvar-quadrics
1. 秩分别是$4$和$2$。
2. 矩阵$\lambda I$与$\lambda \ne 0$相乘，得@lem:pvar-pgl。
3. 顶点的维度是$n - r = 0$。它是一个点。
:::

::: answer chk:pvar-twisted-cubic
1. 这个方程是 $s^3 = t^3$，所以 $t/s$ 是一个三次单位根。由 $\omega = e^{2\pi i/3}$ 可知，这些点分别是 $[1 : 1 : 1 : 1]$、$[1 : \omega : \omega^2 : 1]$ 和 $[1 : \omega^2 : \omega : 1]$。
2. 不对。前三个点在直线$z = 0$上。
3. 直线$z = 0$经过三个点，因此是二次曲线的一部分。另一部分是经过另外两个点的直线$x = y$。该二次曲线是$z(x - y) = 0$。
:::

::: answer chk:pvar-computing
1. 点有$15$个，平面有$7$个。
2. $7$点，因为唯一具有$x = 0$的点是$[0 : 0 : 1]$。
3. 在$\mathbb{F}_3$中，元素$-1$不是平方，因此$x^2 + y^2 = 0$给出$x = y = 0$和一个点$[0 : 0 : 1]$。形式$x^2 - y^2$给出两条直线，共$2 \cdot 3 + 1 = 7$个点。
:::

## 练习题

::: solution exr:pvar-hyperbola-infinity
闭包由$x^2 - y^2 = z^2$构成，由@cor:pvar-hypersurface-closure决定。对$z = 0$，我们得到$(x - y)(x + y) = 0$，因此无穷远点是$[1 : 1 : 0]$和$[1 : -1 : 0]$，即渐近线的方向。在特征$2$下，这两点合并为一点。此时$x^2 - y^2 - 1 = (x + y + 1)^2$，而“双曲线”退化为一条直线。
:::

::: solution exr:pvar-parabola-tangent
闭包是$x^2 = yz$。对$z = 0$，我们得到$x^2 = 0$，所以唯一的公共点是$[0 : 1 : 0]$，计两次。在$y = 1$这一片里，坐标用$(x, z)$，曲线是$z = x^2$，该点是原点，无穷远直线是$z = 0$。这是抛物线$z = x^2$在原点处的切线，因为$x^2$在$x = 0$处的导数是$0$。
:::

::: solution exr:pvar-space-f3
由@prop:pvar-count-space可知，$\mathbb{P}^3(\mathbb{F}_3)$有$1 + 3 + 9 + 27 = 40$个点，而一个平面有$1 + 3 + 9 = 13$个点。固定一点$p$。其余$39$个点各在唯一一条过$p$的直线上，而每条这样的直线有$4$个点，所以每条直线上有$3$个其他点。这样共得到$39/3 = 13$条直线。
:::

::: solution exr:pvar-rank-xyz
对称矩阵在对角线上有$0$，其余位置均为$\tfrac12$。其行列式为$2 \cdot (\tfrac12)^3 = \tfrac14 \ne 0$，因此秩为$3$。由@thm:pvar-quadrics的第3部分可知，该形式不是两个线性形式的乘积。
:::

::: solution exr:pvar-homogeneous-ideal
设$J$是齐次的。$J$中每个元素的各齐次部分都在$J$中，且每个元素都是其各部分之和。所以这些齐次形式生成$J$。反过来，设$J$由次数为$d_j$的形式$G_j$生成。任一元素可写成$f = \sum_j h_jG_j$，其中只有有限项。它的$e$次齐次部分是$\sum_j (h_j)_{e - d_j}G_j$，其中$(h_j)_i$是$h_j$的$i$次齐次部分。它在$J$中。

若$\operatorname{char} k \ne 2$，该理想包含$2x$和$2y^2$，因此它是$(x, y^2)$，且是齐次的。若$\operatorname{char} k = 2$，则两个生成元相等，该理想是$(x + y^2)$。每一个非零倍数的$x + y^2$的次数至少为$2$，所以$x$不在该理想中。该理想不是齐次的。
:::

::: solution exr:pvar-ideal-homogeneous
1. 设$f = \sum_d f_d$在$I(X)$中，设$a$是$X$上某点的坐标向量。对每一个$\lambda \ne 0$∈$K$，向量$\lambda a$是该点的坐标向量。因此$0 = f(\lambda a) = \sum_d f_d(a)\lambda^d$。这是关于$\lambda$的多项式，有无穷多个零点，所以所有系数$f_d(a)$均为$0$。故$f_d \in I(X)$对任意$d$成立。
2. $\mathbb{F}_2$中唯一的非零元素是$1$，因此该点的坐标向量仅为$(1, 0)$。多项式$x^2 + x$在此处为零，而它的齐次部分$x^2$和$x$则不为零。
:::

::: solution exr:pvar-linear
设$L = \mathbb{P}(V)$和$M = \mathbb{P}(W)$。题设说明$V \cap W = 0$和$\dim V + \dim W = (\dim L + 1) + (\dim M + 1) = n + 1$。所以$k^{n + 1} = V \oplus W$。设$p = [a]$不在$L \cup M$上，并写成$a = v + w$，其中$v \in V$，$w \in W$。两者均非零，因为$p$既不在$M$中，也不在$L$中。直线$\mathbb{P}(\operatorname{span}(v, w))$包含$p$，即$L$中的点$[v]$，以及$M$中的点$[w]$。

现在设$N$是过$p$的任意一条直线，它与$L$交于$[v']$，与$M$交于$[w']$。这两个点不同，所以$N = \mathbb{P}(\operatorname{span}(v', w'))$，$a = \alpha v' + \beta w'$。向量$a$在$V \oplus W$中的分解唯一，所以$v = \alpha v'$，$w = \beta w'$。因此$N$就是上面的直线。向量$\alpha v + \beta w$仅在$\beta = 0$时属于$V$，所以$[v]$是直线与$L$的唯一交点，$[w]$是直线与$M$的唯一交点。
:::

::: solution exr:pvar-irreducible-cone
由于 $X \ne \emptyset$，我们有 $I(X) \ne S$，而 $I(X)$是 $C(X)$的理想，由 @prop:pvar-cone得出。

$C(X)$不可约当且仅当$I(X)$是素的。这是@thm:avar-dictionary的第2部分。

若$I(X)$是素的，则$X$不可约。设$X = X_1 \cup X_2$，其中各闭集为$X_i \ne X$。由$X_i = V(I(X_i))$可知，存在形式$F_i \in I(X_i)$不在$I(X)$中。乘积$F_1F_2$在$X$上为零，所以属于$I(X)$。因此$I(X)$不是素的。

*若$X$不可约，则$I(X)$是素的。* 假设$fg \in I(X)$，但$f$和$g$都不在$I(X)$中。从$f$和$g$中去掉所有属于$I(X)$的齐次部分。乘积仍在$I(X)$中，而此时最高次的齐次部分$f_d$和$g_e$都不在$I(X)$中。$fg$的最高次齐次部分是$f_dg_e$，它属于$I(X)$，因为$I(X)$是齐次的。所以$X$是其两个闭子集$X \cap V(f_d)$和$X \cap V(g_e)$的并，且两者都不是$X$。矛盾。
:::

::: solution exr:pvar-closure-irreducible
由@prop:pvar-pieces可知，$\mathbb{A}^n$的拓扑就是它作为$\mathbb{P}^n$的子集所具有的拓扑。

1. 设$X$不可约，并设$\overline{X} = Y_1 \cup Y_2$，其中各集合为闭集。则$X = (X \cap Y_1) \cup (X \cap Y_2)$，所以$X \subseteq Y_1$对某个下标成立。由于$Y_1$是闭集，所以$\overline{X} \subseteq Y_1$。
2. 并集$\overline{X_1} \cup \dots \cup \overline{X_r}$是闭的，它包含$X$，且包含于$\overline{X}$，所以它是$\overline{X}$。由第1部分，每个$\overline{X_i}$都不可约。若$\overline{X_i} \subseteq \overline{X_j}$，则由@thm:pvar-closure把两边与$\mathbb{A}^n$相交，得到$X_i \subseteq X_j$，从而$i = j$。并集为$\overline{X}$、彼此之间没有包含关系的闭不可约集，称为不可约分量（@sec:avar-components）。每个$\overline{X_i}$都包含非空集合$X_i \subseteq \mathbb{A}^n$，所以它不包含于$H_\infty$。
:::

::: solution exr:pvar-cubic-ideal
1. 模三种形式，有$x_1^2 \equiv x_0x_2$，$x_1x_2 \equiv x_0x_3$和$x_2^2 \equiv x_1x_3$。取一个单项式，其中$x_1$和$x_2$同时出现的次数至少为两次。它含有$x_1^2$，$x_1x_2$或$x_2^2$之一，可用同余式替换。因子$x_1$和$x_2$的个数减少$1$或$2$。经过有限步，至多只剩一个这样的因子。
2. 这三种形式属于$I(C)$。设$F \in I(C)$是次数为$d$的形式。由第1部分，$F \equiv G$，其中$G$是列表中单项式的线性组合，且$G \in I(C)$。令$x_i = s^{3 - i}t^i$。列表中的单项式变为
$$ x_0^ax_3^b \mapsto s^{3a}t^{3b} , \qquad x_0^ax_1x_3^b \mapsto s^{3a + 2}t^{3b + 1} , \qquad x_0^ax_2x_3^b \mapsto s^{3a + 1}t^{3b + 2} . $$
关于$s$和$t$的这些单项式互不相同：$t$的指数模$3$可确定类型，再由指数确定$a$和$b$。所以$G$的系数就是多项式$G(s^3, s^2t, st^2, t^3)$的系数。它对所有$s, t \in k$都为零，所以$0$。因此$G = 0$和$F \in (Q_1, Q_2, Q_3)$。由于$I(C)$由齐次形式生成，这两个理想相等。
3. $C$中每个点的坐标向量都具有形式$(s^3, s^2t, st^2, t^3)$：当$\lambda = \mu^3$时，$\lambda(s^3, s^2t, st^2, t^3)$是$(\mu s, \mu t)$的坐标向量。所以多项式$f$属于$I(C)$，当且仅当$f(s^3, s^2t, st^2, t^3) = 0$在$k[s, t]$中成立。因此$I(C)$是从$S$到$k[s, t]$的环同态的核。商环$S/I(C)$同构于一个整环的子环，所以它本身是整环。
:::

::: solution exr:pvar-frames
1. 文中给出一个射影映射$T_0$，它把$[e_0], \dots, [e_n], [u]$映为$p_0, \dots, p_{n + 1}$。如果$T$固定所有$p_i$，则$T_0^{-1}TT_0$固定$[e_0], \dots, [e_n], [u]$。设$A$是它的矩阵。则$Ae_i = \lambda_ie_i$，$Au = \mu u$。但$Au = \sum_i \lambda_ie_i$，所以所有$\lambda_i = \mu$，于是该映射是恒等映射。所以$T$是恒等映射。如果$T$和$T'$对所有$i$都把$p_i$映为$q_i$，则$T^{-1}T'$固定所有$p_i$，于是$T = T'$。
2. 第一个点有$q^2 + q + 1$种选法，第二个点有$q^2 + q$种选法。第三个点不能在过前两点的直线上，因此剩下$q^2$种选法。第四个点必须避开三条直线，它们两两相交于三个不同的点。三条直线共有$3(q + 1) - 3 = 3q$个点，因此剩下$q^2 + q + 1 - 3q = (q - 1)^2$种选法。@prop:pvar-frames的证明和第一部分对任意域都成立。所以$\mathrm{PGL}_3(\mathbb{F}_q)$中每个点列恰好对应一个元素，即把标准点列映到该点列的那个映射。因此
$$ |\mathrm{PGL}_3(\mathbb{F}_q)| = (q^2 + q + 1)(q^2 + q)\,q^2(q - 1)^2 . $$
对于$q = 2$这是$7 \cdot 6 \cdot 4 \cdot 1 = 168$。
:::

::: solution exr:pvar-char-two
1. 点$p$不在$X$上，因为$1 \ne 0$。过$p$和$[0 : b : c]$的直线上的其他点是$[t : b : c]$，其中$t \in k$。这样的点在$X$上，当且仅当$t^2 = bc$。在特征$2$下，方程$t^2 = e^2$即$(t - e)^2 = 0$，所以$k$中每个元素恰好有一个平方根。因此恰好有一个点。
2. 设$p$具有该性质。选取坐标使$p = [1 : 0 : 0]$，并写成$Q = \alpha x^2 + x\,\ell(y, z) + g(y, z)$。若$\alpha = 0$，则$p$在二次曲线上，且$\ell \ne 0$，否则秩至多为$2$。若$\ell(b, c) \ne 0$，则过$p$和$[0 : b : c]$的直线还包含另一点，其中$t = -g(b, c)/\ell(b, c)$。这矛盾。若$\alpha \ne 0$，则$\alpha t^2 + \ell(b, c)t + g(b, c)$对每个$(b, c) \ne 0$恰有一个零点$t$。所以它的判别式$\ell(b, c)^2 - 4\alpha g(b, c)$为$0$。由于$k$无穷多，故作为多项式有$\ell^2 = 4\alpha g$。于是$Q = \alpha\bigl(x + \ell/(2\alpha)\bigr)^2$，其秩为$1$。
:::

::: solution exr:pvar-transversals
每一点都有一条过该点的直线。设$p \in L_1$。直线$L_2$和$L_3$互不相交，$1 + 1 = 3 - 1$，且$p$不在其中任一条上。由@prop:pvar-linear的第2部分可知，存在唯一一条过$p$的直线$T_p$，它与$L_2$和$L_3$相交。一条与三条直线都相交的直线不是$L_1$，因为$L_1$不与$L_2$相交。因此，它与$L_1$相交于一个点$p$，且它是$T_p$。

这些直线是异面的，它们的并集是一个二次曲面。设$L_i = \mathbb{P}(V_i)$，则$k^4 = V_1 \oplus V_2$。由$k^4$的$V_3$与$V_1$和$V_2$都仅交于$0$。因此，每个$v \in V_1$恰有一个$g(v) \in V_2$满足$v + g(v) \in V_3$，且$g : V_1 \to V_2$是同构。直线$T_{[v]}$就是$\mathbb{P}(\operatorname{span}(v, g(v)))$，因为它包含$[v]$、$[g(v)]$和$[v + g(v)]$。若$\alpha v + \beta g(v) = \alpha'w + \beta'g(w) \ne 0$且$v, w \in V_1$非零，则$\alpha v = \alpha'w$且$\beta v = \beta'w$，所以$[v] = [w]$。因此，不同的直线$T_{[v]}$和$T_{[w]}$是异面的。

取$V_1$的一组基$e_1, e_2$，把向量写成$x_0e_1 + x_1e_2 + x_2g(e_1) + x_3g(e_2)$。对$v = v_1e_1 + v_2e_2$，$T_{[v]}$中的点坐标为$(\alpha v_1, \alpha v_2, \beta v_1, \beta v_2)$。它们满足
$$ x_0x_3 - x_1x_2 = 0 . $$
反过来，若一个向量满足这个方程，则$(x_0, x_1)$和$(x_2, x_3)$线性相关，因此它们是某个向量$(v_1, v_2) \ne 0$的倍数。所以这些直线的并集就是这个二次曲面。其对称矩阵的行列式为$\tfrac1{16} \ne 0$，秩为$4$。
:::

::: solution exr:pvar-four-points
一个射影映射通过可逆的线性代换改变理想，这保持了生成元的个数及其次数。因此，由@prop:pvar-frames可知，我们可以取$X = \{ [1 : 0 : 0], [0 : 1 : 0], [0 : 0 : 1], [1 : 1 : 1] \}$。设
$$ G_1 = xy - xz , \qquad G_2 = xy - yz . $$
两者都在$X$上消失。设$J = (G_1, G_2)$，于是$xy \equiv xz \equiv yz$模$J$。

*单项式。* 如果一个单项式至少含有两个变量，就称它为混合单项式。我们通过对 $d \ge 2$ 的归纳证明：所有次数为 $d$ 的混合单项式在模 $J$ 下同余。对于 $d = 2$，这正是上文那一行。设它对 $d$ 成立，并设 $m$ 是次数为 $d$ 的混合单项式。那么
$$ mx \equiv y^{d - 1}z \cdot x = y^{d - 1} \cdot xz \equiv y^{d - 1} \cdot yz \equiv my , \qquad mz \equiv x^{d - 1}y \cdot z = x^{d - 1} \cdot yz \equiv x^{d - 1} \cdot xy \equiv mx . $$
次数为$d + 1 \ge 3$的混合单项式是次数为$d$的混合单项式乘以一个变量。因此它们都彼此同余。

*形式。* 设$F \in I(X)$是次数为$d$的形式。当$d = 0$时，$F = 0$。当$d = 1$时，在前三个点处取零给出$F = 0$。当$d \ge 2$时，
$$ F \equiv \alpha x^d + \beta y^d + \gamma z^d + \delta\, x^{d - 1}y \pmod J . $$
右边在$X$处为零。前三个点给出$\alpha = \beta = \gamma = 0$，然后$[1 : 1 : 1]$得到$\delta = 0$。因此$F \in J$，且$I(X) = J$。
:::

::: solution exr:pvar-pappus
记 $P_{ij} = A_iB_j \cap A_jB_i$。我们使用点 $D(x, y, 1)$ 的仿射部分，其无穷远直线为点 $D(x, y, 0)$。经过 $D(x, y, 1)$ 和 $D(x', y', 1)$ 的直线的无穷远点为 $D(x - x', y - y', 0)$。

*一个判据。* 设$\ell$为直线$y = 0$，$m$为直线$x = 0$。设$A_i = (a_i, 0)$和$B_i = (0, b_i)$满足$a_i, b_i \ne 0$。直线$A_iB_j$的无穷远点是$D(a_i, -b_j, 0)$，直线$A_jB_i$的无穷远点是$D(a_j, -b_i, 0)$。这两个点相等当且仅当存在某个$\lambda \in D$满足$\lambda a_i = a_j$和$\lambda b_j = b_i$。所以
$$ P_{ij} \text{ is at infinity} \iff a_ja_i^{-1} = b_ib_j^{-1} . $$

帕普斯定理给出$pr = rp$。设$p$和$r$是$D$中的非零元素。若$p = 1$、$r = 1$或$rp = 1$，则它们可交换。否则，将
$$ a_1 = 1 , \quad a_2 = p , \quad a_3 = rp , \qquad b_1 = pr , \quad b_2 = r , \quad b_3 = 1 . $$
$a_i$不同，$b_i$也不同。我们有$a_2a_1^{-1} = p = b_1b_2^{-1}$和$a_3a_2^{-1} = r = b_2b_3^{-1}$。因此，根据该准则，点$P_{12}$和$P_{23}$在无穷远。它们是$D(1, -r, 0)$和$D(p, -1, 0) = D(1, -p^{-1}, 0)$，且彼此不同，因为$rp \ne 1$。由帕普斯定理可知，$P_{13}$位于过这两点的直线上，即无穷远线。所以$a_3a_1^{-1} = b_1b_3^{-1}$，也就是$rp = pr$。因此$D$具有交换性。

*域满足帕普斯定理。* 设$D$是可交换的。若$P_{12} = P_{23}$，则无需证明。否则，设$h$为过$P_{12}$和$P_{23}$的直线。必须证明$P_{13} \in h$。

没有$A_i$也没有$B_i$在$h$上。首先，$P_{ij}$不等于$A_i, A_j, B_i, B_j$中的任何一个：直线$A_jB_i$与$\ell$只交于$A_j$，与$m$只交于$B_i$；而当$A_iB_j$时，这两个点就是$A_i$和$B_j$。若$A_1 \in h$，则$h = A_1P_{12} = A_1B_2$。点$P_{23}$在$h$和$A_3B_2$上，所以它是$B_2$，矛盾。若$A_3 \in h$，则把$1$和$3$互换，情形相同。若$A_2 \in h$，则$h = A_2P_{12} = A_2B_1$且$h = A_2P_{23} = A_2B_3$，但这两条直线不同。对$B_i$的情形，交换字母$A$和$B$。

设 $O = \ell \cap m$。我们选择坐标系，使得 $h$为无穷远线 $z = 0$。

- 若$O \notin h$，则$h$、$\ell$和$m$的方程是彼此独立的线性形式；我们可以像判据中那样取$\ell$和$m$。在交换环$D$中，该判据说明$P_{ij}$在无穷远处当且仅当$a_ib_i = a_jb_j$。这对点对$12$和$23$成立，所以$a_1b_1 = a_2b_2 = a_3b_3$，且$P_{13}$在无穷远处。
- 若$O \in h$，则在此仿射部分中$\ell$与$m$平行，可取方程$y = 0$和$y = 1$。设$A_i = (a_i, 0)$和$B_i = (b_i, 1)$。直线$A_iB_j$的无穷远点是$D(b_j - a_i, 1, 0)$。因此$P_{ij}$在无穷远处当且仅当$b_j - a_i = b_i - a_j$，即$a_i + b_i = a_j + b_j$。同样，点对$12$和$23$给出点对$13$。
:::

::: solution exr:pvar-rational-normal-curve
射影映射把有理正规曲线映成有理正规曲线，因为可逆矩阵把基$F_0, \dots, F_n$映成基。设这些点为$p_0, \dots, p_{n + 2}$。由@prop:pvar-frames，我们可以假设
$$ p_i = [e_i] \ (0 \le i \le n) , \qquad p_{n + 1} = [1 : \dots : 1] , \qquad p_{n + 2} = [a_0 : \dots : a_n] . $$
若$a_i = 0$，则超平面$x_i = 0$包含$p_{n + 2}$以及$n$个点$p_j$，其中$j \le n$，$j \ne i$。若$a_i = a_j$且$i \ne j$，则超平面$x_i = x_j$包含$p_0, \dots, p_n$中除$p_{n + 1}$以外的点$p_{n + 2}$和$n - 1$。两者都不可能，所以$a_i$非零且互不相同。设$b_i = 1/a_i$。

*存在性。* 设$F_i = \prod_{j \ne i} (t - b_js)$，其中$j$从$0$取到$n$。这是次数为$n$的形式。对$l \ne i$，它在$[1 : b_l]$处取$0$；而它在$[1 : b_i]$处不取$0$。因此$F_0, \dots, F_n$线性无关；又因为$s, t$中次数为$n$的形式的维数是$n + 1$，所以它们构成一组基。该曲线经过所有这些点：

- 在$[1 : b_i]$处，只有$F_i$不等于$0$，该点就是$p_i$；
- 在$[0 : 1]$处，所有$F_i$都等于$1$，该点就是$p_{n + 1}$；
- 在$[1 : 0]$处，有$F_i = \prod_{j \ne i}(-b_j)$，它是$1/b_i = a_i$的常数倍，该点就是$p_{n + 2}$。

*唯一性。* 设有以$G_0, \dots, G_n$为基的有理正规曲线经过这些点，并设$\tau_i \in \mathbb{P}^1$是$p_i$的参数。这些$\tau_i$互不相同。射影变换$\mathbb{P}^1$改变参数而保持曲线不变，所以可以假设$\tau_{n + 1} = [0 : 1]$和$\tau_{n + 2} = [1 : 0]$。于是$\tau_i = [1 : \beta_i]$，其中$\beta_i \ne 0$，$i \le n$。形式$G_i$次数为$n$，并对$n$个点$\tau_j$取$0$，其中$j \le n$，$j \ne i$。所以$G_i = c_i\prod_{j \ne i}(t - \beta_js)$。在$[0 : 1]$处，该点是$[c_0 : \dots : c_n] = p_{n + 1}$，所以所有$c_i$都相等，可取$c_i = 1$。在$[1 : 0]$处，该点是$[1/\beta_0 : \dots : 1/\beta_n] = p_{n + 2}$。所以存在$\lambda \ne 0$满足$1/\beta_i = \lambda a_i$，即对所有$i$有$\beta_i = b_i/\lambda$。现在$G_i(\lambda s, t) = \prod_{j \ne i}(t - b_js) = F_i(s, t)$。两条曲线只相差一个参数变换，因此它们相同。
:::

::: solution exr:pvar-conics-f5
程序的核心是两层循环：$\mathbb{P}^5(\mathbb{F}_5)$的循环套着$\mathbb{P}^2(\mathbb{F}_5)$的循环。两者都用@alg:pvar-count。

```go file=examples/G7/projective/projective.go region=by-rank
Count(5, p, func(a []int) int {
    q := Conic(a)
    points := Count(2, p, func(b []int) int { return q.At([3]int(b)) })
    classes[Class{q.Rank(p), points}]++
    return 0
})
```

它找出这些数。

| 排名 | 得分 | 圆锥曲线数量 |
|---|---|---|
| $1$ | $6$ | $31$ |
| $2$ | $11$ | $465$ |
| $2$ | $1$ | $310$ |
| $3$ | $6$ | $3100$ |

总数为$(5^6 - 1)/4 = 3906$。手工计算：秩为$1$的圆锥曲线是$\ell^2 = 0$，对应$31$条直线中的一条。秩为$2$且可分解的圆锥曲线由两条不同直线给出，共有$\binom{31}{2} = 465$对。其余秩为$2$的圆锥曲线以$31$个点中的某一个为顶点。若顶点是$[1 : 0 : 0]$，该形式在相差一个因子的意义下是$y$和$z$中次数为$2$的不可约形式。它们对应于$\mathbb{F}_5$上次数为$2$的首一不可约多项式。次数为$2$的首一多项式有$25$个，其中$5 + \binom52 = 15$个是乘积形式，所以有$10$个不可约。这给出$31 \cdot 10 = 310$。其余$3906 - 31 - 465 - 310 = 3100$个圆锥曲线的秩为$3$。
:::

::: solution exr:pvar-homogenize-product
1. 设$d = \deg f$，$e = \deg g$。$fg$中次数为$d + e$的部分，是$f$和$g$的最高次部分的乘积。它不为$0$，因为域上的多项式环是整环。所以$\deg(fg) = d + e$，且
$$ (fg)^{\mathrm{h}} = x_0^{d + e}\, f\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) g\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) = f^{\mathrm{h}} g^{\mathrm{h}} . $$
2. 在Lean中，这两步是引理`natDegree_mul`（需要$f \ne 0$和$g \ne 0$）以及`Polynomial.homogenize_mul`。

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  by_cases hf : f = 0
  · simp [hf]
  by_cases hg : g = 0
  · simp [hg]
  rw [natDegree_mul hf hg]
  exact homogenize_mul f g le_rfl le_rfl
```
:::
