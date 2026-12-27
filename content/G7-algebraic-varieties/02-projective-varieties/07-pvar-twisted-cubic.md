---
title: 扭曲三次曲线与一般位置的点
---

## 扭曲三次曲线

秩为$3$的二次曲线是$[s : t] \mapsto [s^2 : st : t^2]$的像。把它再嵌入一个更高维的空间，曲线就弯出每个平面。

::: definition def:pvar-twisted-cubic (扭曲三次曲线)
**扭曲三次曲线**是集合
$$ C = \{ [s^3 : s^2t : st^2 : t^3] : [s : t] \in \mathbb{P}^1 \} \subset \mathbb{P}^3 . $$
$C$在$\mathbb{P}^3$的射影映射下的像，也称扭曲三次曲线。
:::

::: lean def:pvar-twisted-cubic
:::

$\lambda$在$s$和$t$上的因子，给出四个坐标上的因子$\lambda^3$，且这四个坐标不全为$0$。在$x_0 \ne 0$中取$s = 1$，则$C$是@ex:pvar-extra-line中的仿射曲线$(t, t^2, t^3)$。唯一的另一个点是$[0 : 0 : 0 : 1]$，对应$s = 0$（@fig:pvar-twisted）。

::: figure fig:pvar-twisted {fig=g7-pvar-twisted width=0.55}
$x_0 = 1$中扭曲三次曲线的实点，即$-1 \le t \le 1$时的曲线$(t, t^2, t^3)$，位于一个盒子内。灰色曲线是它在两面墙和地板上的影子：$x_2 = x_1^2$、$x_3 = x_1^3$和$x_3^2 = x_2^3$。
:::

$C$的点满足三个$2$次方程：
$$ Q_1 = x_0x_2 - x_1^2 , \qquad Q_2 = x_0x_3 - x_1x_2 , \qquad Q_3 = x_1x_3 - x_2^2 . $$ {#eq:pvar-three-quadrics}

::: proposition prop:pvar-twisted-cubic (扭曲三次曲线的方程) {lean="none: Mathlib has no projective closure, and the ideal of the twisted cubic needs a computation with polynomial ideals that Mathlib does not give"}
1. $C = V(Q_1, Q_2, Q_3)$，所以$C$是射影簇。
2. $C$是仿射曲线$\{ (t, t^2, t^3) : t \in k \}$的射影闭包。
3. $I(C) = (Q_1, Q_2, Q_3)$.
:::

::: proof
1. 令$x_i = s^{3 - i}t^i$。三个形式都变成$0$，所以$C \subseteq V(Q_1, Q_2, Q_3)$。反过来，设$p = [a_0 : a_1 : a_2 : a_3]$是公共零点。若$a_0 \ne 0$，可以取$a_0 = 1$。则$a_2 = a_1^2$和$a_3 = a_1a_2 = a_1^3$，所以$p$是$C$中$[s : t] = [1 : a_1]$对应的点。若$a_0 = 0$，则$Q_1$给出$a_1 = 0$，$Q_3$给出$a_2 = 0$。所以$p = [0 : 0 : 0 : 1]$，也就是$s = 0$对应的那一点。
2. 设$X$为仿射曲线。由第1部分，集合$C$是闭集，且包含$X$，所以$\overline{X} \subseteq C$。集合$C$比$X$多一个点。设$F$是次数为$d$且在$X$上为零的型。则$F(s^3, s^2t, st^2, t^3)$是关于$s$和$t$的型，并在所有$[1 : t]$处为零。这些是无穷多个零点，所以它是零多项式（@prop:pvar-line-hypersurface）。因此$F$在最后一个点处也为零，且$C \subseteq \overline{X}$。
3. 这是@exr:pvar-cubic-ideal。
:::

::: example ex:pvar-planes-cubic (平面与三次曲线最多交于三个点。)
平面$c_0x_0 + c_1x_1 + c_2x_2 + c_3x_3 = 0$与$C$交于满足$c_0s^3 + c_1s^2t + c_2st^2 + c_3t^3 = 0$的点。这是关于两个变量的次数为$3$的非零型，因此由@prop:pvar-line-hypersurface，它至少有一个、至多有三个零点。平面$x_3 = x_1$给出$t^3 - s^2t = t(t - s)(t + s)$，所以它与$C$交于满足$t/s = 0$、$1$和$-1$的点。
:::

$\mathbb{P}^3$中的一条直线由两个方程截出。但我们这三个二次曲面中的任意两个都不够，且@fig:pvar-two-quadrics展示了第一个和第三个的公共部分。

::: proposition prop:pvar-two-quadrics (三个二次曲面中的两个) {lean="none: the zero sets of two of the three quadrics are a computation with points of P^3 that Mathlib does not give as a short proof"}
$$ V(Q_1, Q_2) = C \cup \{ x_0 = x_1 = 0 \} , \quad V(Q_1, Q_3) = C \cup \{ x_1 = x_2 = 0 \} , \quad V(Q_2, Q_3) = C \cup \{ x_2 = x_3 = 0 \} . $$
三条直线均不包含于$C$。
:::

::: proof
由@prop:pvar-twisted-cubic的第1部分，$C$包含在这三个集合的每一个中，每条直线也是如此，这从方程可以看出。位于$C$中的直线位于一个平面内，这与@ex:pvar-planes-cubic矛盾。现在取这两个型的公共零点$a$。

- 设$Q_1(a) = Q_2(a) = 0$。若$a_0 \ne 0$，则$a \in C$，正如@prop:pvar-twisted-cubic的证明中所做的那样；该证明只用了这两个型。若$a_0 = 0$，则$a_1^2 = 0$，且$a$在这条直线上。
- 设$Q_1(a) = Q_3(a) = 0$。则$a_1^2a_2^2 = a_0a_2 \cdot a_1a_3$，所以$a_1a_2(a_1a_2 - a_0a_3) = 0$。若$a_1a_2 \ne 0$，则$Q_2(a) = 0$且$a \in C$。若$a_1 = 0$，则由$Q_3$得$a_2 = 0$。若$a_2 = 0$，则由$Q_1$得$a_1 = 0$。在两种情形下，$a$都在这条直线上。
- 情形$Q_2(a) = Q_3(a) = 0$是在坐标变换$x_i \mapsto x_{3 - i}$之后的第一种情形，该变换交换$Q_1$与$Q_3$，并保持$Q_2$与$C$不变。
:::

::: figure fig:pvar-two-quadrics {fig=g7-pvar-two-quadrics width=0.55}
$x_0 = 1$中的二次曲面$x_2 = x_1^2$和$x_1x_3 = x_2^2$。它们交于用粗线画出的扭三次曲线，也交于竖直线$x_1 = x_2 = 0$。第一个曲面是抛物线上的柱面，第二个是以原点为顶点的锥面。
:::

两个多项式$f, g \in I(C)$永远不能生成$I(C)$。这个理想是齐次的。它不含非零常数，由@ex:pvar-planes-cubic知也不含次数为$1$的非零型，因此$f$和$g$的所有部分次数至少为$2$。$af + bg$中次数为$2$的部分是$a(0)f_2 + b(0)g_2$。这些型张成的空间维数至多为$2$，且$Q_1, Q_2, Q_3$线性无关。

## 处于一般线性位置的点

::: definition def:pvar-general-position (一般线性位置)
设$n \ge 1$。如果$\mathbb{P}^n$中有限个点$m \ge n + 1$中任意$n + 1$个都不在同一个超平面内，就说这些点**处于一般线性位置**。换句话说，它们的任意$n + 1$个坐标向量都是$k^{n + 1}$的一组基。
:::

::: lean def:pvar-general-position
:::

在$\mathbb{P}^1$中，这说明这些点互不相同。在$\mathbb{P}^2$中，这说明其中没有三个点共线。由@ex:pvar-planes-cubic知，扭三次曲线上任意四个或更多个点都在$\mathbb{P}^3$中处于一般线性位置。

::: proposition prop:pvar-frames (移动点) {lean="none: Mathlib has no projective maps of P^n, so the unique map that moves n + 2 points in general position has no statement there"}
设$n \ge 1$。设$p_0, \dots, p_{n + 1}$和$q_0, \dots, q_{n + 1}$是$\mathbb{P}^n$中两组处于一般线性位置的$n + 2$个点。存在唯一的射影映射$T$，使得对所有$i$都有$T(p_i) = q_i$。
:::

::: proof
@exr:pvar-frames证明了这样的映射至多有一个。我们来构造一个。设$e_0, \dots, e_n$为标准基，$u = e_0 + \dots + e_n$。只需求找到一个把$[e_0], \dots, [e_n], [u]$映到$p_0, \dots, p_{n + 1}$的射影映射。然后对$q_i$做同样的计算，并把第二个映射与第一个映射的逆复合。

选取向量$a_i$使得$p_i = [a_i]$。向量$a_0, \dots, a_n$是一组基，所以$a_{n + 1} = c_0a_0 + \dots + c_na_n$，其中$c_i \in k$。若某个$c_i$等于$0$，则$a_{n + 1}$，于是$n$个向量$a_j$与$j \le n$、$j \ne i$一起线性相关，与假设矛盾。所以所有$c_i \ne 0$。以$c_0a_0, \dots, c_na_n$为列的矩阵$A$可逆，且$Ae_i = c_ia_i$，$Au = a_{n + 1}$。因此$[e_i] \mapsto p_i$且$[u] \mapsto p_{n + 1}$。
:::

在$\mathbb{P}^1$中，这个命题说明：任意三个不同的点都可以映到任意另三个点。

## 过五个点的圆锥曲线

关于$x, y, z$的次数为$2$的型有六个系数，而条件$Q(p) = 0$是关于它们的一个线性方程。所以五个点应该确定一条圆锥曲线。事实确实如此，只有一个例外。

::: proposition prop:pvar-five-points (过五个点的圆锥曲线) {lean="none: Mathlib has no count of the conditions that five points put on a conic, which needs the linear algebra of the space of quadratic forms in three variables"}
设$p_1, \dots, p_5$是$\mathbb{P}^2$中五个不同的点，其中没有四点共线。则恰有一条圆锥曲线过这五个点：除一个常数因子外，恰有一个次数为$2$的非零型$Q$，使得对所有$i$都有$Q(p_i) = 0$。如果这五个点中没有三点共线，那么$Q$不可约。
:::

::: proof
由@eq:pvar-dim-forms，次数为$2$的型构成一个维数为$6$的空间。五个线性方程留下一个维数至少为$1$的空间，所以存在型$Q \ne 0$。

有$p_1, p_2, p_3$三点在直线$\ell = 0$上。设$Q$是任意一个在五个点处都为零的次数为$2$的非零型。$Q$在这条直线上至少有三个零点，多于它的次数，因此它在这整条直线上都为零。取坐标使$\ell = x$，凡在$x = 0$时为零的型都能被$x$整除。所以$Q = \ell m$，其中$m$是一次型。点$p_4$和$p_5$不在$\ell = 0$上，因为没有四点共线。因此$m$在$p_4$和$p_5$处为零，它是过这两点的直线方程（差一个因子）。所以$Q$在差一个因子的意义下是唯一的。

*任意三点不共线。* 假设$Q$和$Q'$在五个点处都为零，且不成比例。设$\ell = 0$为过$p_1$和$p_2$的直线，任取其上一点$p$。条件$aQ(p) + bQ'(p) = 0$是关于$(a, b)$的一个线性方程，其中我们使用$p$的固定坐标向量来计算。它有解$(a, b) \ne (0, 0)$。形式$R = aQ + bQ'$不是$0$，且在直线上有三个零点$p_1, p_2, p$。如前所述，$R = \ell m$。点$p_3, p_4, p_5$不在$\ell = 0$上，因此它们位于直线$m = 0$上。但任意三点不共线，矛盾。

如果$Q$是两个一次型的乘积，那么这五个点在两条直线上，其中三个点在其中一条上。所以如果没有三点共线，那么$Q$不可约。
:::

这个假设不能再加强。如果$p_1, \dots, p_4$在直线$\ell = 0$上，那么每个满足$m(p_5) = 0$的圆锥曲线$\ell m = 0$都经过这五个点，而且这样的直线$m$有无穷多条。

::: example ex:pvar-five-points (过五个点的圆锥曲线)
取$[1 : 0 : 0]$、$[0 : 1 : 0]$、$[0 : 0 : 1]$、$[1 : 1 : 1]$和$[1 : 2 : 3]$。前三个点说明$x^2$、$y^2$和$z^2$具有系数$0$。所以$Q = axy + byz + cxz$，另外两个点给出
$$ a + b + c = 0 , \qquad 2a + 6b + 3c = 0 . $$
把$c = -a - b$代入第二个方程：得$-a + 3b = 0$。取$b = 1$，得$a = 3$和$c = -4$，所以
$$ Q = 3xy + yz - 4xz . $$ {#eq:pvar-five}
在片$z = 1$中，这条二次曲线是$y = 4x/(3x + 1)$，即一条经过$(0, 0)$、$(1, 1)$和$(\tfrac13, \tfrac23)$的双曲线。它的两个无穷远点是列表中前两个点（@fig:pvar-five）。
:::

::: figure fig:pvar-five {fig=g7-pvar-five width=0.95}
过五个点的圆锥曲线$3xy + yz - 4xz = 0$。(a) 片$z = 1$：三个点可见，另外两个点在坐标轴方向上的无穷远处。(b) 点$[x : y : z]$画在把质量$x, y, z$放在三角形各顶点$A, B, C$上所得到的质心处，五个点全部可见。
:::

在 (b) 中，把三个质量同乘以一个数，质心不变，所以质心只取决于点$[x : y : z]$。质量可以是负的，这时该点在三角形之外。这个图中的无穷远直线是$x + y + z = 0$。

::: check chk:pvar-twisted-cubic
1. 在$\mathbb{C}$上，平面$x_0 = x_3$在哪些点处与扭三次曲线相交？
2. 点$[1 : 0 : 0]$、$[0 : 1 : 0]$、$[1 : 1 : 0]$和$[0 : 0 : 1]$在$\mathbb{P}^2$中是否处于一般线性位置？
3. 求经过$[1 : 0 : 0]$、$[0 : 1 : 0]$、$[1 : 1 : 0]$、$[0 : 0 : 1]$和$[1 : 1 : 1]$的二次曲线。
:::
