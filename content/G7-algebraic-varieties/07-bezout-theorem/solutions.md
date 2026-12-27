---
title: 答案与解法
---

## 自我检测

::: answer chk:bzt-opening
1. 两方程之差为$2x - 1 = 0$。因此$x = \frac{1}{2}$，$y = \pm\frac{1}{2}\sqrt{3}$。另外两个点是$[1 : i : 0]$和$[1 : -i : 0]$。
2. 我们得到$t^4 - s^4 = 0$，它有四个不同的零点$[s : t]$：$t = s$、$t = -s$、$t = is$和$t = -is$。这些点是$[1 : 1 : 1]$、$[-1 : 1 : 1]$、$[i : -1 : 1]$和$[-i : -1 : 1]$。后两个点不是实点。
3. 在直线$y = 0$上，方程化为$x^2(x - 1) = 0$，其中零点$x = 0$的阶为$2$。因此这条直线在原点与曲线相交两次，在$(1, 0)$处相交一次。
:::

::: answer chk:bzt-number
1. 在$y = x^2$上，第二个方程化为$x^2 - x^3 = x^2(1 - x)$。第一个商环是$k[x]_{(x)}/(x^2)$，它的交数是$2$。在$x = 1$处，零点的阶为$1$，所以交数是$1$。
2. 公因式是$x$。由@prop:bzt-finite，交数为无穷大恰好发生在点$[0 : b : c]$处。另一个公共点$[1 : 0 : 0]$的交数为$1$。
:::

::: answer chk:bzt-rules
1. 我们有$y^2 - x^3 - (y + x)(y - x) = x^2 - x^3$。因此交数为$i_0(x^2(1 - x), y - x) = 2\,i_0(x, y - x) = 2\,i_0(x, y) = 2$。重数分别是$2$和$1$，而$y = x$不是尖点的切线。所以可以达到下界$2$。
2. 多项式$x + y^2$整除$x^3 + y^6$。因此由规则7，可以用$y + x^3 - (x^3 + y^6) = y(1 - y^5)$替换$g$。于是$i_0(f, g) = i_0(f, y) + i_0(f, 1 - y^5) = i_0(x, y) + 0 = 1$。
3. 当且仅当$F$和$G$在$p$处有相同的切线。这正是@prop:bzt-multiplicities中条件$m_p(F) = m_p(G) = 1$的情形。
4. 如果$(f, g)\mathcal{O}$是这个理想，那么$i_0(f, g) = 3$。但@prop:bzt-multiplicities给出$i_0(f, g) \ge 2 \cdot 2 = 4$。
:::

::: answer chk:bzt-theorem
1. 节点上的数字是$2 \cdot 2 = 4$，因为没有公切线。其他数字相加为$16 - 4 = 12$，所以至多有$12$个其他点。
2. 它被用了三次。公共点集是有限的。在@eq:bzt-koszul中，方程$PF + QG = 0$推出$G$整除$P$。@lem:bzt-graded的第2部分需要一条不经过公共点的直线。
3. 用$y = x^2$得到$R = x^4 - x^3$，次数为$4$。点$[0 : 1 : 0]$在$yz = x^2$上，也在$y^2z = x^3$上，所以@prop:bzt-resultant不适用。在$y = 1$部分，两条曲线是$z = x^2$和$z = x^3$，它们在该处的交数为$2$。事实上，$4 + 2 = 6$。
:::

::: answer chk:bzt-consequences
1. 这个上界是 $\frac{1}{2} \cdot 4 \cdot 3 = 6$。三重点值为 $3$，因此至多有 $3$个二重点。
2. 证明需要$d - 1 \ne 0$在$k$中，并且$\varphi''$的阶为$n - 2$。当$n(n - 1) \ne 0$在$k$中时，这成立。对于特征为$3$的曲线$yz^3 = x^2z^2 + x^4$，有$d - 1 = 0$，且证明中的行列式有一列全为零。因此$h_F = 0$。但原点不是拐点，因为切线$y = 0$在该处的交数为$2$。
3. $3 \cdot 5 \cdot 3 = 45$.
:::

::: answer chk:bzt-noether
1. 设$q \in L$不同于这三个点。存在一条三次曲线$H = aF + bG$，满足$(a, b) \ne (0, 0)$，且在$q$和$H \ne 0$处取值为零。直线$L$与$H$交于四个点，因此$H = LC$，其中$C$是二次曲线。由于$L$不是$F$的分量，它至多经过九个点中的三个。因此其余六个点不在$L$上，而在$C$上。
2. 我们需要它两次。这九个点各不相同，最后$r_3 \in V(QM)$必须推出$r_3$在$M$上。
:::

::: answer chk:bzt-degree
1. 维数是$1$，次数是$4$。由@prop:bzt-linear-section，一般平面与$X$相交于$4$个点。
2. 这些直线的次数是$1$，总和必须是$1 \cdot 2$。因此，每条直线的重数是$1$。
3. 这些点属于$s^3 - t^3$的零点。若$\operatorname{char} k \ne 3$，则共有三个点。在特征$3$下，有$s^3 - t^3 = (s - t)^3$，唯一的点是$[1 : 1 : 1 : 1]$。这个平面并不一般：具有三个不同零点的二元三次式构成一个非空开集，在特征$3$下也是如此。
:::

::: answer chk:bzt-computing
1. 这里 $r = 2$ 和 $s = 3$。第6步得到 $g - xf = y^2(1 - x)$，因为项 $x^3$ 相互抵消。现在 $y$ 对一个多项式进行两次除法，另一个是 $-x^2$ 除以 $y = 0$。因此第5步发生两次，得到 $n = 4$。剩下的部分是 $1 - x$，输出结果是 $4$。
2. 第6步将$g$替换为$g - xf = x - x^2y$，再替换为$g - f = -xy(1 + x)$。第5步得到$n = 1$，这一对是$-(x + x^2)$和$x + xy$。这正是第一对，只是顺序和符号可能不同。因此，若没有第7步，程序将永远不会停止。两条曲线有公共分支$x = 0$，但两个多项式互不整除。有了第7步，只要$n = 5 > 2 \cdot 2$，程序就返回$\infty$。
3. 因子$q$在含$101^3$个元素的域中有三个不同的零点。因此$R$有四个阶为$1$的零点。每个零点上方有一个公共点，两条二次曲线共有四个公共点。位于$x = 3$上方的点是其所在直线上唯一的点，所以弗罗贝尼乌斯映射固定它，且它属于$\mathbb{P}^2(\mathbb{F}_{101})$。其余三个点则不属于。
:::

## 练习题

::: solution exr:bzt-parabola-circle
当$z = 0$时，第一个方程给出$x = 0$，而$[0 : 1 : 0]$不在第二条二次曲线上。因此所有公共点都是仿射平面的点$(t, t^2)$。第一条二次曲线是光滑的，且$x - t_0$是$(t_0, t_0^2)$处的统一化参数。因此由@prop:bzt-order，该点处的交数等于$q(t) = t^4 + t^2 - 1$在$t_0$处的零点阶数。

令$u = t^2$，得到$u^2 + u - 1$，其判别式为$5$，常数项为$-1$。若$\operatorname{char} k \ne 2, 5$，则有两个值$u \neq 0$，每个对应两个根$t$。因此有四个点，交数都为$1$。在特征$5$下，有$q = (t^2 - 2)^2$，两个点$(t, 2)$满足$t^2 = 2$，交数为$2$。在特征$2$下，有$q = (t^2 + t + 1)^2$，同样有两个点，交数为$2$。所有情形下总和都是$4$。
:::

::: solution exr:bzt-contact
由@eq:bzt-line，第一个数是$-x^n$在$0$处的阶，即$n$。对第二个数，规则7将$y - x^n$变为$x^m - x^n = x^m(1 - x^{n - m})$。因此该数为$m\,i_0(y - x^m, x) + 0 = m\,i_0(y, x) = m$。
:::

::: solution exr:bzt-quartics
由@thm:bzt-bezout，这些数之和为$16$。因此公共点至少有$1$个，至多有$16$个。有一个点出现在@pit:bzt-points中。四条直线$x = a_iz$与四条直线$y = a_iz$，对不同的$a_1, \dots, a_4 \in k$，共有十六个公共点。曲线$y^4 = 0$与$\prod_i(x - a_iz) = 0$恰好有四个公共点$[a_i : 0 : 1]$，每个的交数为$4$。
:::

::: solution exr:bzt-veronese
设$z_0, \dots, z_5$为$\mathbb{P}^5$的坐标。我们将六个次数为$2$的单项式代入次数为$m$的形式中，位于$z_i$内。结果是一个关于$x_0, x_1, x_2$的次数为$2m$的形式，且每一个次数为$2m$的单项式都是$m$个次数为$2$的单项式的乘积。因此，该映射到次数为$2m$的形式上是满射的。其核为$I(V)_m$，因为一个形式在$V$上恒为零，当且仅当它变为$0$。故
$$ \dim S(V)_m = \binom{2m + 2}{2} = (2m + 1)(m + 1) = 2m^2 + 3m + 1 . $$
维数为$2$，且$\deg V = 2! \cdot 2 = 4$。这与@ex:mrat-veronese-degree一致。
:::

::: solution exr:bzt-two-cusps
最低次项为$y^2$和$-x^2$。两者的重数都是$2$，切线$y = 0$和$x = 0$不同。因此由@prop:bzt-multiplicities，$i_0 = 4$。

这两个形式为$y^2z - x^3$和$y^3 - x^2z$。令$z = 0$，得到$x = 0$和$y = 0$，所以无穷远处没有公共点。第一条曲线的点可以写成$(t^2, t^3)$。代入第二个方程，得到$t^9 - t^4 = t^4(t^5 - 1)$。对$t \neq 0$，该点在第一条曲线上光滑，且$t = y/x$是它附近的坐标。因此交数是$t^5 - 1$的零点阶数。若$\operatorname{char} k \ne 5$，则有五个点，交数都是$1$。在特征$5$下，有$t^5 - 1 = (t - 1)^5$，唯一另一个点是$(1, 1)$，交数为$5$。两种情形都有$4 + 5 = 9$。
:::

::: solution exr:bzt-one-double-point
1. 假设$F = GH$，其中两个形式的次数为$a, b \ge 1$和$a + b = d$。在$G$和$H$的每个公共点处，$F$的重数至少为$2$。因此$p$是唯一的公共点，且二者没有公因式，所以$m_p(G) = m_p(H) = 1$。由@thm:bzt-bezout，$i_p(G, H) = ab \ge d - 1 \ge 2$。因此$G$和$H$在$p$处有相同的切线$L$（@prop:bzt-multiplicities）。$F$在$p$处的切线是$G$和$H$的切线（@exr:pcrv-product）。所以$L$是$F$唯一的切线，$p$不是节点。若$p$是尖点，则$F|_L$非零，且在$p$处的零点阶数恰为$3$（@exr:pcrv-one-tangent）。但$F|_L = G|_L \cdot H|_L$，而每个因子为$0$，或者零点阶数至少为$2$。所以$p$不是尖点。
2. 对$d = 2$，取$xy$，它在$[0 : 0 : 1]$处有一个节点。对$d = 3$，取二次曲线$yz = x^2$及其切线$y = 0$。它们只在$z = 1$部分【z = 1】的原点相交。在那里$y(y - x^2) = (y - \frac{1}{2}x^2)^2 - \frac{1}{4}x^4$，这是一个双切点。
:::

::: solution exr:bzt-quartic-three
1. 假设不可约四次曲线$F$有四个奇点。在$F$上取第五个点$q$。二次曲线构成一个 proyect 维数为$5$的射影空间，每个点给出一个线性条件。因此存在一条经过这五个点的二次曲线$Q$。由于$F$不可约且次数为$4$，它与$Q$没有公因式。但这时交数之和至少为$4 \cdot 2 + 1 = 9 > 8$，与@thm:bzt-bezout矛盾。
2. 令$F = x^2y^2 + y^2z^2 + z^2x^2$。将它看作关于$x$的多项式，它是$(y^2 + z^2)x^2 + y^2z^2$。这两个系数没有公因式。因此，如果$F$可约，它在$x$中有两个次数为$1$的因式。那么$-(y^2 + z^2)y^2z^2$在$k(y, z)$中是平方，而$-(y^2 + z^2) = -(y + iz)(y - iz)$在$i^2 = -1$的条件下也是平方。这两个线性因式不成比例，因为$\operatorname{char} k \ne 2$。所以这是错误的，从而$F$不可约。

   导数为$2x(y^2 + z^2)$、$2y(x^2 + z^2)$和$2z(x^2 + y^2)$。若$xyz \ne 0$，则三个和都为$0$，因此$y^2 = -z^2 = x^2$且$x^2 + y^2 = 2x^2 \ne 0$，这不可能。若$x = 0$，则$yz^2 = 0$且$zy^2 = 0$，所以$y = 0$或$z = 0$。由对称性，奇点是$[1 : 0 : 0]$、$[0 : 1 : 0]$和$[0 : 0 : 1]$。所以上界$3$可以达到。
:::

::: solution exr:bzt-tangent-conic
1. 点$[0 : 1 : 0]$不在三次曲线上。在二次曲线的点$(t, t^2)$处，三次式给出$t^6 + 1 - 2t^3 = (t^3 - 1)^2$。$1$有三个立方根，每个都是$2$阶零点。
2. 三次式$F$不可约（@cor:bzt-smooth-irreducible）。设$T_i$是在$p_i$和$H = T_1T_2T_3$处的切线。曲线$F$和$Q$没有公因式，它们唯一的公共点是$p_i$，因为$2 + 2 + 2 = 6$。我们有$i_{p_i}(F, H) \ge i_{p_i}(F, T_i) \ge 2 = i_{p_i}(F, Q)$。因此由@cor:bzt-noether-smooth，$H = AF + BQ$成立，其中$A \in k$且$B$是一次形式，或者$0$。若$B = 0$，则$F$将整除三个一次式的乘积。所以$B$是一条直线。由规则7和6，对每个点$q$都有
$$ i_q(F, B) + i_q(F, Q) = i_q(F, BQ) = i_q(F, H) = \sum_{i = 1}^{3} i_q(F, T_i) . $$
   右边的和计算了$2p_1 + 2p_2 + 2p_3 + r_1 + r_2 + r_3$的贡献，而$Q$计算了$2p_1 + 2p_2 + 2p_3$。因此$B$恰好与$F$相交于$r_1, r_2, r_3$，且计入重数。

对第1部分的三次曲线，这条直线是$x = 0$。在$(1, 1)$处的切线是$y + z = 2x$，它与三次曲线再次交于$[0 : 1 : -1]$。
:::

::: solution exr:bzt-reducible-bound
设$F = F_1 \cdots F_c$，其中$F_i$不可约，次数为$d_i$，并记$m_{p, i} = m_p(F_i)$。则$m_p = \sum_i m_{p, i}$，所以
$$ \tfrac{1}{2}m_p(m_p - 1) = \sum_i \tfrac{1}{2}m_{p, i}(m_{p, i} - 1) + \sum_{i < j} m_{p, i}m_{p, j} . $$
对所有$p$求和。由@prop:bzt-singular-bound、@prop:bzt-multiplicities和@thm:bzt-bezout，结果至多为
$$ \sum_i \tfrac{1}{2}(d_i - 1)(d_i - 2) + \sum_{i < j} d_id_j . $$
现在$\frac{1}{2}(d_i - 1)(d_i - 2) = \frac{1}{2}d_i^2 - \frac{3}{2}d_i + 1$。令$\sum d_i = d$，上界变为$\frac{1}{2}d^2 - \frac{3}{2}d + c = \frac{1}{2}(d - 1)(d - 2) + c - 1$。

由于$c \le d$，左边至多为$\frac{1}{2}(d - 1)(d - 2) + d - 1 = \frac{1}{2}d(d - 1)$。若取等号，则$c = d$，且$F$是$d$条不同直线的乘积。反之，对$d$条不同直线，$\frac{1}{2}m_p(m_p - 1)$是相交于$p$的直线对数。每一对交于一个点，所以和为$\frac{1}{2}d(d - 1)$。
:::

::: solution exr:bzt-multiplicities
1. 这个映射是良定义的，因为$M^nf \subseteq M^{m + n}$且$M^mg \subseteq M^{m + n}$。它的像为$(I + M^{m + n})/M^{m + n}$，即第二个映射的核。第二个映射是满射。由$\dim P/M^j = \frac{1}{2}j(j + 1)$，最后一个空间的维数至少为
$$ \tfrac{1}{2}\bigl((m + n)(m + n + 1) - n(n + 1) - m(m + 1)\bigr) = mn , $$
   当且仅当第一个映射是单射时取等号。
2. 设$c$是$f_m$和$g_n$的公因式，次数至少为$1$。令$a = g_n/c$且$b = -f_m/c$。则$a \notin M^n$。在$af + bg$中，$af_m + bg_n$部分为$0$，其余各项次数至少为$m + n - \deg c + 1$。对$\deg c = 1$，这等于$m + n$，我们可以取$c$为一次式，因为$k$是代数闭域。因此该映射不是单射。

   现在设$f_m$和$g_n$没有公因式，并设$af + bg \in M^{m + n}$。假设$a \notin M^n$。设$a_i$是$a$的最低次部分，其中$i < n$。项$a_if_m \ne 0$的次数为$i + m < m + n$。所以它必须抵消：$b$的最低次部分为$b_j$，其中$j + n = i + m$且$a_if_m + b_jg_n = 0$。（若$b$有更低次的项，则$b_jg_n$将是其所在次数的唯一项，而该次数小于$m + n$。）因此$g_n$整除$a_if_m$，从而$a_i$。但$i < n$，矛盾。所以$a \in M^n$，同理$b \in M^m$。

   存在一条公切线。常数项非零的多项式是$P/M^{m + n}$中的单位。因此，$P/(I + M^{m + n})$是$\mathcal{O}/I\mathcal{O}$的商，并且$i_0(f, g) \ge \dim P/(I + M^{m + n}) > mn$。没有公切线时，同样的论证得到$i_0(f, g) \ge mn$。
3. 设$P_t$为次数为$t$的型的空间，当$t \ge -1$时，其维数为$t + 1$。对于$t \ge m + n - 1$，考虑映射$P_{t - m} \times P_{t - n} \to P_t$，$(a, b) \mapsto af_m + bg_n$。其核由满足$c \in P_{t - m - n}$的对$(cg_n, -cf_m)$组成。因此，像的维数为$(t - m + 1) + (t - n + 1) - (t - m - n + 1) = t + 1$，且该映射是满射。

   设$h = af_m + bg_n$为次数为$t \ge m + n - 1$的型。则$h - (af + bg)$中只有次数至少为$t + 1$的项。所以$M^t \subseteq I + M^{t + 1}$。令$N = (M^t\mathcal{O} + I\mathcal{O})/I\mathcal{O}$。这是一个有限生成模，满足$N = MN$，因此由中山引理（@thm:jrad-nakayama）得$N = 0$。由$t = m + n - 1$可得$M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$。故$\mathcal{O}/I\mathcal{O} = \mathcal{O}/(I + M^{m + n})\mathcal{O} = P/(I + M^{m + n})$，且由第1部分和第2部分可知，其维数为$mn$。

如果$p$不同时在两条曲线上，不等式的两边都是$0$，并且在$p$处没有公切线。
:::

::: solution exr:bzt-residual
由于$F$与$G$只有有限个交点，它们没有公共分量。取$E$上一点$q$，使其不是那$n^2$个点之一。条件$aF(q) + bG(q) = 0$是对$(a, b)$的一个线性方程。因此存在形式$H = aF + bG$，满足$H(q) = 0$且$(a, b) \ne (0, 0)$。它不是$0$，因为$F$与$G$不成比例。它在全部$n^2$个点处取值为零。所以$E$与$H$至少有$mn + 1$个公共点。由@thm:bzt-bezout，它们有公因子。由于$E$不可约，故$H = EC$，其中$C \neq 0$是次数为$n - m$的形式。在另一个$n(n - m)$个点处，$H$取值为$0$，而$E$不为零（原文如此）。因此在那里$C$为$0$。

对于$n = 3$和$m = 2$这又是帕斯卡定理。
:::

::: solution exr:bzt-segre
设$z_{ij}$为坐标，其中$z_{ij} = x_iy_j$在$\Sigma_{a, b}$上。这个代换把$z_{ij}$中次数为$m$的型变成$x_i$中次数为$m$、在$y_j$中次数为$m$的多项式。它是满射：单项式$x_{i_1} \cdots x_{i_m}y_{j_1} \cdots y_{j_m}$是$z_{i_1j_1} \cdots z_{i_mj_m}$的像。$z_{ij}$中一个型在$\Sigma_{a, b}$上为零，当且仅当它的像是$0$，因为$k$是无限的。因此
$$ P(m) = \binom{m + a}{a}\binom{m + b}{b} , $$
以$m^{a + b}/(a!\,b!)$为最高次项。所以维数是$a + b$，且
$$ \deg \Sigma_{a, b} = \frac{(a + b)!}{a!\,b!} = \binom{a + b}{a} . $$
当$a = 1$且$b = n$时，这个数是$n + 1$。当$a = b = 1$时，它就是二次曲面的次数$2$。
:::

::: solution exr:bzt-flex-line
三次曲线$F$不可约（@cor:bzt-smooth-irreducible）。设$L$是经过$p$和$q$的直线，设$T_x$是$x \in V(F)$处的切线。我们有$i_p(F, T_p) = 3$，所以$T_p$与$F$只交于$p$。对$q$也一样成立。因此$L$既不是$T_p$也不是$T_q$，且$i_p(F, L) = i_q(F, L) = 1$。由于这个和等于$3$，存在第三个点$s$，满足$i_s(F, L) = 1$，且与$p$、$q$都不同。

设$G = L^2$和$H = T_pT_qT_s$。设$F$与$G$的公共点为$p$、$q$、$s$，每个点的重数都是$2$。在这些点上$i(F, H) \ge 2$。因此由@cor:bzt-noether-smooth可得$H = AF + BL^2$，其中$A \in k$是数，而$B$是线性形式或$0$。这里$B \ne 0$，因为$F$不能整除三条直线的乘积。由规则6和7
$$ i_x(F, B) + 2\,i_x(F, L) = i_x(F, H) $$
对每个点$x$都成立。在$x = p$处，这给出$i_p(F, B) \ge 3 - 2 = 1$；同样可得$i_q(F, B) \ge 1$。所以$B$与直线$L$相差一个因子。在$x = s$处，我们得到$i_s(F, H) = 3$。直线$T_p$和$T_q$不经过$s$。所以$i_s(F, T_s) = 3$，因此$s$是拐点。
:::

::: solution exr:bzt-dual-degree
由@cor:bzt-smooth-irreducible$F$不可约。设$C = V(F)$，且设$T_p$为$p$处的切线。映射$\gamma : C \to \check{\mathbb{P}}^2$$p \mapsto T_p = [F_x(p) : F_y(p) : F_z(p)]$是态射。其像为闭集（@thm:mrat-complete），因此是$C^*$。

*具有两个接触点的直线。* 我们使用@exr:tspc-biduality。对于有限集$E$之外的所有$p \in C$，点$T_p$在$C^*$上是光滑的，且$C^*$在该点处的切空间包含于过$p$的直线$p^\vee$中。曲线$C^*$不是一个点：否则所有$T_p$都会是同一条直线$T$，且$C \subseteq T$。所以$\dim C^* = 1$，并且$C^*$在$T_p$处的切线是$p^\vee$，其中$p \notin E$。若$T_p = T_q$且$p, q \notin E$，则$p^\vee = q^\vee$，且$p = q$。

*一个一般点。* 曲线有有限个拐点（@cor:bzt-flexes）。设$a \in \mathbb{P}^2$既不在$C$上，也不在拐点处或在$E$中那些点处的切线上。这些点$a$构成一个非空开集。形式$F_a$是$F$在方向$a$上的导数。它不是$0$：否则我们取坐标使$a = [1 : 0 : 0]$成立，则$F$只依赖于$y$和$z$。那么它是$d \ge 2$个线性形式的乘积，但它不可约。$F_a$的次数是$d - 1$，所以$F$不整除它。由@thm:bzt-bezout得$\sum_p i_p(F, F_a) = d(d - 1)$。

一个点$p \in C$是$F_a$的零点，当且仅当$a \in T_p$。此时选择坐标使得$p = [0 : 0 : 1]$、$a = [1 : 0 : 0]$和$T_p : y = 0$成立。则$F_a = F_x$。如同证明@cor:bzt-flexes一样，令$y = \varphi(x)$为$C$在$p$处的幂级数。它的阶为$2$，因为$p$不是拐点。在$C$上，有$f_x = -f_y\varphi'$，其中$f_y(p) \ne 0$。因此$i_p(F, F_a) = 1$。

*计数。* 所以恰好有$d(d - 1)$个点$p \in C$满足$a \in T_p$。它们的切线互不相同：若$T_p = T_q$且$p \ne q$，则$p \in E$或$q \in E$，而$a$不在这条直线上。因此，$\check{\mathbb{P}}^2$中的直线$a^\vee$与$C^*$恰好交于$d(d - 1)$个点。这对非空开集中的所有$a$都成立；由@prop:bzt-linear-section可知，$\deg C^*$就是一条一般直线的交点数。$\mathbb{P}^2$的两个非空开子集有公共点，所以$\deg C^* = d(d - 1)$。
:::

::: solution exr:bzt-plucker
沿用上一解的记号，$C_0$是$C$的光滑点集。令$\Omega = k[[x, y]]$。若$i_p(f, g)$有限，则它也是$\dim_k \Omega/(f, g)$，因为对某个$N$有$\mathfrak{m}^N \subseteq (f, g)$，且$\mathcal{O}/\mathfrak{m}^N = \Omega/(x, y)^N$。

*第1部分。* @exr:tspc-biduality的簇$C_X$在这里是不可约曲线，并且它以点对$(p, T_p)$（其中$p \in C_0$）的集合作为开子集。所以$C^*$由直线$T_p$（其中$p \in C_0$）和有限多条其他直线组成。拐点只有有限多个：在光滑点处，@cor:bzt-flexes的证明给出$h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$，而它不是$0$。否则$\varphi$是线性的；又因$\varphi$的阶至少为$2$，它就会是$0$。于是切线会成为一条分支。

选取$a$在$C$之外，不在拐点处的切线上，不在$E$中的点处，也不在奇点处，并且不在$C^*$中有限多条其他直线上。和前面一样，$\sum_p i_p(F, F_a) = d(d - 1)$。点$p \in C_0$出现当且仅当$a \in T_p$，此时数值为$1$。每个奇点也出现，因为所有导数在那里都是$0$。我们来计算它的数值。

设$p$为原点，$a = [1 : 0 : 0]$，于是$F_a = F_x$，且过$p$和$a$的直线$y = 0$不是$p$处的切线。设$q$为$f$的最低次部分，次数为$2$。它含$x^2$，系数不为$0$。所以$q_x$是$f_x$的最低次部分，次数为$1$。

- 设$p$为节点。若$q_x$整除$q$，则由$2q = xq_x + yq_y$它也会整除$yq_y$。它与$y$不成比例，所以$q_y$是$q_x$的倍数，从而$q$是平方。这是错的。所以不存在公切线，且$i_p(F, F_a) = 2 \cdot 1 = 2$。
- 设$p$为尖点。我们可以把$x$换成$x + cy$，这保持$a$和直线$y = 0$。于是设切线为$x = 0$，并设$q = x^2$。$f$中$y^3$的系数$c_3$不是$0$，因为切线恰有$3$阶零点（@exr:pcrv-one-tangent）。曲线$f_x = 2x + \cdots$在$p$处光滑，切线为$x = 0$。在它上面，$x = \psi(y)$，其中幂级数的阶至少为$2$。在$f(\psi(y), y)$中，项$c_3y^3$的阶为$3$，其余各项的阶至少为$4$。所以$i_p(F, F_a) = 3$。

因此恰好有$d(d - 1) - 2\delta - 3\kappa$个点$p \in C_0$满足$a \in T_p$。和前面一样，它们的切线互不相同，而$a^\vee$不包含$C^*$中有限多个其他点中的任何一个。由@prop:bzt-linear-section，这个数是$\deg C^*$。

*第2部分。* 不可约二次曲线是光滑的，且两边都是$0$。设$d \ge 3$。由第1部分，$F$不整除$h_F$，所以$\sum_p i_p(F, h_F) = 3d(d - 2)$。由@cor:bzt-flexes的证明，光滑点的数值是$i_p(F, T_p) - 2$。我们来证明节点的数值是$6$，尖点的数值是$8$。令
$$ B = f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2 . $$
由@eq:bzt-hessian-affine（它模$f$成立），有$i_p(F, h_F) = \dim \Omega/(f, B)$。

*结点。* 设切线为$y = 0$和$x = 0$。结点在形式上等价于$y^2 = x^2$。所以在$\Omega$中$f = gh$，其中$g$和$h$的次数为$1$，最低次部分为$y$和$cx$，且$c \neq 0$。由 Hensel 引理，$g$是$y - \varphi(x)$乘以一个单位，我们把这个单位移到$h$中。于是令$g = y - \varphi(x)$，其中$\varphi$的次数至少为$2$。按假设，$f(x, 0) = -\varphi(x)h(x, 0)$的次数为$3$，而$h(x, 0)$的次数为$1$。所以$\varphi$的次数恰为$2$。在$y = \varphi(x)$上我们有$f = 0$。两次求导给出$B = -f_y^3\varphi''$，如@cor:bzt-flexes的证明中那样。这里在该分支上$f_y = h$，次数为$1$，而$\varphi''$的次数为$0$。所以$\Omega/(g, B) = k[[x]]/(x^3)$的维数为$3$。由于$B$关于$x$和$y$对称，也有$\dim \Omega/(h, B) = 3$。序列
$$ 0 \longrightarrow \Omega/(h, B) \xrightarrow{\ g\ } \Omega/(gh, B) \longrightarrow \Omega/(g, B) \longrightarrow 0 $$
是正合的。因为若$gu = \alpha gh + \beta B$，则在整环$\Omega/(g) = k[[x]]$中$\beta B = 0$，其中$B \ne 0$。所以$\beta = g\beta'$和$u = \alpha h + \beta'B$。因此该数为$3 + 3 = 6$。

*尖点。* 设切线为$y = 0$。环$R = \Omega/(f)$同构于$k[[t^2, t^3]] \subset k[[t]]$，因为尖点在形式上等价于$y^2 = x^3$。对$R$中的$b \ne 0$，我们有$\dim R/bR = \operatorname{ord}_t(b)$。事实上$\dim k[[t]]/bk[[t]] = \operatorname{ord}_t(b)$，且$\dim k[[t]]/R = 1 = \dim bk[[t]]/bR$。令$x(t)$和$y(t)$为$x$和$y$的像。直线$y = 0$的数为$3$，其中$f$，而$x = 0$的数为$2$。所以$\operatorname{ord}_t y(t) = 3$和$\operatorname{ord}_t x(t) = 2$。

我们写成$f = cy^2 + \cdots$，其中$c \ne 0$，其余项的次数至少为$3$。因此$f_y = 2cy + \cdots$，其中其他项关于$x$和$y$的次数至少为$2$，从而关于$t$的阶至少为$4$。故$f_y$的阶为$3$。令$\sigma = y'(t)/x'(t)$，其阶为$2 - 1 = 1$。由$f(x(t), y(t)) = 0$得$f_x + \sigma f_y = 0$。对此求导并除以$x'$：
$$ f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy} + f_y\,\frac{\sigma'}{x'} = 0 . $$
由$f_x = -\sigma f_y$得$B = f_y^2(f_{xx} + 2\sigma f_{xy} + \sigma^2f_{yy}) = -f_y^3\sigma'/x'$。它的阶是$9 + 0 - 1 = 8$。所以$i_p(F, h_F) = 8$。

*第三部分.* 由第一部分可知，对偶$C^*$的次数为$12$。由@cor:bzt-flexes知，$C$有$24$个屈点，且每个屈点计一次，因为没有一条直线具有阶数为$4$的接触。一个屈点切线仅有一次接触，因为$3 + 2 > 4$。所以有$24$条不同的切线，且$C^*$有$24$个尖点。设$\delta$为它的结点个数。曲线$C^*$是不可约的，其对偶为$C$（@exr:tspc-biduality），次数为$4$。由第一部分可知，对于$C^*$
$$ 4 = 12 \cdot 11 - 2\delta - 3 \cdot 24 . $$
所以$\delta = 28$。该解法并未证明关于$C^*$的奇点性质这一陈述，而第3部分允许我们使用它。普吕克公式见Brieskorn和Knörrer的书[@brieskornknorrer1986]第9章。
:::

::: solution exr:bzt-cayley-bacharach
由于$\Gamma$是有限的，$F$和$G$没有公因子。由@thm:bzt-bezout，所有$de$个数都为$1$。因此对$p \in \Gamma$有$(F, G)_p$是$\mathcal{O}_p$的极大理想，且由@thm:bzt-noether，一个形式属于$(F, G)$当且仅当它在$\Gamma$上为零。

*第1部分。* 假设$H$的次数为$s$，在$\Gamma \setminus \{ p \}$上为零，且$H(p) \ne 0$。设$\ell_1, \ell_2$是在$p$处为零的线性无关的一次形式。则$\ell_iH$在$\Gamma$上为零，所以$\ell_iH = A_iF + B_iG$，其中$\deg A_i = s + 1 - d = e - 2$或$A_i = 0$。由
$$ (\ell_2A_1 - \ell_1A_2)F = (\ell_1B_2 - \ell_2B_1)G $$
我们看到$G$整除第一个括号。这个括号是$0$或次数为$e - 1 < e$。因此它是$0$，第二个括号也是如此。故$\ell_1$整除$A_1$和$B_1$，且$H \in (F, G)$在$p$处为零，矛盾。

*第2部分。* 设$L$是$\Gamma$上无处为零的线性形式。设$B_m \subseteq k^\Gamma$是$\Gamma$上满足$H \in S_m$的函数$H/L^m$构成的空间。$S_m \to B_m$的核是$(F, G)_m$，即该理想的$m$次部分。因此$\dim B_m = \dim A_m$，其中$A = S/(F, G)$。令$D(j) = \frac{1}{2}(j + 1)(j + 2)$及$D^+(j) = \dim S_j$，则$D(j)$对$j \ge 0$成立，且$0$对$j < 0$成立。由@eq:bzt-koszul，
$$ \dim B_m = D^+(m) - D^+(m - d) - D^+(m - e) + D^+(m - d - e) . $$
对每个整数$j$，有$D(-3 - j) = D(j)$和$D(-1) = D(-2) = 0$。所以$D^+(j) + D^+(-3 - j) = D(j)$。$m = s - h$的四个论证按逆序为$-3 - h$、$-3 - (h - d)$、$-3 - (h - e)$和$-3 - (h - d - e)$。因此
$$ \dim B_h + \dim B_{s - h} = D(h) - D(h - d) - D(h - e) + D(h - d - e) = de , $$
由@lem:bzt-graded证明中的计算可知，该式对所有整数$h$成立。

对于$h = 0$，这得到$\dim B_s = de - 1$。因此$B_s$是线性形式$v \mapsto \sum_p \lambda_pv_p$在$k^\Gamma$上的核。所有$\lambda_p$均不同于$0$。如果$\lambda_p = 0$，则在$p$处为$1$、在其余点处为$0$的函数属于$B_s$，与第1部分矛盾。所以
$$ \langle u, v \rangle = \sum_{p \in \Gamma} \lambda_pu_pv_p $$
在$k^\Gamma$上是一个非退化的对称双线性型。若$u \in B_h$且$v \in B_{s - h}$，则$uv \in B_s$，所以$\langle u, v \rangle = 0$。由维数可知，$B_{s - h}$恰好是$B_h$的正交空间，反之亦然。

第一个数是$\dim(B_h \cap k^{\Gamma''})$，其中$k^{\Gamma''}$是由在$\Gamma'$上取值为$0$的函数构成的空间。设$W$是$B_{s - h}$中的函数限制到$\Gamma''$后的像。它的维数是$\Gamma''$对次数为$s - h$的形式所施加的独立条件个数。函数$u \in k^{\Gamma''}$与$W$正交，当且仅当它与$B_{s - h}$正交，即当且仅当$u \in B_h$。该形式在$k^{\Gamma''}$上也是非退化的。所以$\dim(B_h \cap k^{\Gamma''}) = |\Gamma''| - \dim W$。

*第三部分.* 对于$d = e = 3$我们有$s = 3$。由第1部分可知，一条三次$H$经过$\Gamma$的八个点，在$\Gamma$上恒为零。所以$H \in (F, G)$，且$H = aF + bG$与$a, b \in k$相交。

该解法只涉及公共点中有$de$个互不相同的点的曲线对。对于重数（大于1）的情形，要用理想代替子集，见Eisenbud、Green和Harris的论文[@eisenbudgreenharris1996]。
:::

::: solution exr:bzt-compute
在一次使用$20000$对曲线进行的程序运行中，测试发现了以下数字。

| 数目 | $6$ | $7$ | $8$ | $9$ |
| --- | --- | --- | --- | --- |
| 曲线对 | $19789$ | $209$ | $2$ | $0$ |

*证明。* 设$f = y^2 + c_1$和$g = y^2 + c_2$是满足$z = 1$和$c = c_1 - c_2$的方程。若$c = 0$，两条曲线相同，该数值为$\infty$。否则$i_0(f, g) = i_0(f, c)$。在代数闭域上，$c$可以分解为关于$x$和$y$的三个一次形式的乘积。对于直线$y = 0$，该数值是$f(x, 0)$的阶$3$。过原点的其他直线都不是尖点的切线，所以其数值为$2$。因此
$$ i_0(f, g) = 6 + \mu , $$
其中$\mu$是整除$c$的$y$的最高次幂的指数。若$c_1$和$c_2$中$x^3$的系数不同，则$\mu = 0$。平均而言，这对$100$对中的$99$对成立。值$7$需要系数之间满足一个方程，$8$需要两个，$9$需要三个。预期的比例约为$1/100$、$1/10^4$和$1/10^6$。因此$9$可能出现，但程序很少能找到它。
:::

::: solution exr:bzt-lean
Mathlib 知道，当且仅当一个多项式不为$0$且两者不互素时，结果式为$0$。所以我们必须把它与公因子联系起来。若$f$和$g$不互素，则它们的最大公因式不是单位，也不是$0$，因为$f \ne 0$。所以它的次数为正。反过来，互素多项式的公因子是单位，而单位的次数为$0$。

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  classical
  rw [resultant_eq_zero_iff]
  constructor
  · rintro ⟨-, hn⟩
    have hu : ¬IsUnit (EuclideanDomain.gcd f g) := fun h =>
      hn (EuclideanDomain.gcd_isUnit_iff.mp h)
    have h0 : EuclideanDomain.gcd f g ≠ 0 := fun h =>
      hf (EuclideanDomain.gcd_eq_zero_iff.mp h).1
    exact ⟨_, degree_pos_of_ne_zero_of_nonunit h0 hu,
      EuclideanDomain.gcd_dvd_left f g, EuclideanDomain.gcd_dvd_right f g⟩
  · rintro ⟨h, hd, h1, h2⟩
    refine ⟨Or.inl hf, fun hc => ?_⟩
    have := degree_eq_zero_of_isUnit (hc.isUnit_of_dvd' h1 h2)
    exact hd.ne' this
```
:::
