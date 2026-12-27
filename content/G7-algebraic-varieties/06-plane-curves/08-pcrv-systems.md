---
title: 过指定点的曲线
---

## 数条件

一条二次曲线经过五个点时，若其中没有四点共线（@prop:pvar-five-points），这样的二次曲线是唯一的。每个点给六个系数一个线性方程。二重点会给出更多方程，因为一阶导数也必须为零。

设$S_d$为$x, y, z$上次数为$d$的形式构成的空间，再加上$0$。由@eq:pcrv-dimension知其维数为$\frac{1}{2}(d + 1)(d + 2)$。次数为$d$的曲线是射影空间$\mathbb{P}(S_d)$中的点。

::: definition def:pcrv-system (线性系统)
设$W \subseteq S_d$为一个线性子空间，且$W \ne 0$。由$W$的非零元素确定的曲线集合，称为次数为$d$的**平面曲线的线性系**。它的*维数*是$\dim W - 1$。维数为$1$的线性系称为一个*射影束*。*基点*是指所有这些曲线都经过的点。
:::

::: lean def:pcrv-system
:::

射影束由曲线$sF + tG$组成，其中$[s : t] \in \mathbb{P}^1$，$F$和$G$是该射影束中的两条不同曲线。它的基点是$F$与$G$的公共点。经过其他任意点$p$，恰好有一条射影束中的曲线，因为$sF(p) + tG(p) = 0$有且仅有一个解$[s : t]$。

::: proposition prop:pcrv-conditions (多个点的条件) {lean="none: Mathlib has the homogeneous components of polynomials, but not the count of the linear conditions that a multiple point puts on forms of degree d"}
设$p_1, \dots, p_r$为$\mathbb{P}^2$中互不相同的点，并设$m_1, \dots, m_r \ge 0$和$d \ge 1$为整数。设$W \subseteq S_d$由$0$以及所有满足$m_{p_i}(F) \ge m_i$（对所有$i$成立）的形式$F$组成。

1. $W$是$S_d$的一个线性子空间，其余维数至多为$\sum_i \frac{1}{2}m_i(m_i + 1)$。
2. 对一个幂次为$m_1 \le d + 1$的点，余维数恰好是$\frac{1}{2}m_1(m_1 + 1)$。
:::

::: proof
先取一个点$p$，并令$m = m_1$。由@prop:pcrv-invariant可知，我们可以选取坐标系使$p = [0 : 0 : 1]$成立，因为坐标变换给出$S_d$的一个线性同构。写出
$$ F = \sum_{i + j \le d} c_{ij}\,x^iy^jz^{d - i - j} . $$
于是$m_p(F) \ge m$等价于对所有$i + j < m$都有$c_{ij} = 0$。这些是关于不同系数的线性方程。共有$l + 1$组，每组对应$i + j = l$。若$m \le d + 1$，则这些组全都对应$F$的系数，因此余维数为
$$ 1 + 2 + \cdots + m = \tfrac{1}{2}m(m + 1) . $$
若$m > d + 1$，则只剩下$F = 0$。其余维数为$\frac{1}{2}(d + 1)(d + 2)$，小于$\frac{1}{2}m(m + 1)$。

对于若干个点，$W$是各单点对应空间的交集。交集的余维数至多为各部分余维数之和。
:::

所以，一旦$\frac{1}{2}(d + 1)(d + 2) > \sum_i \frac{1}{2}m_i(m_i + 1)$成立，就有$W \ne 0$。

::: pitfall pit:pcrv-dependent (条件可以相互依赖。)
对于若干个点，这个不等式可以是严格的。考虑在两个点$p \ne q$处有二重点的二次曲线。计数给出$6$个条件，且$\dim S_2 = 6$。但$L^2$就是这样一条二次曲线，其中$L$是经过$p$和$q$的直线。不存在其他情况：由@prop:pcrv-lines可知$L$是一个分支，而剩下的直线也经过这两个点。因此余维数是$5$。
:::

::: example ex:pcrv-grid (过九个点的三次曲线)
设$\operatorname{char} k \ne 2$，并取九个点$(a, b)$，其中$a, b \in \{-1, 0, 1\}$。空间$S_3$的维数为$10$。因此我们预期有一条三次曲线经过这九个点。但$x^3 - xz^2$和$y^3 - yz^2$在九个点上全都为零，而且它们不成比例。

在这九个点之外没有其他零点。设$f$的次数至多为$3$，且在九个点上为零。减去$x^3 - x$和$y^3 - y$的倍数，使得不再出现$x^3$项和$y^3$项。对固定的$b \in \{-1, 0, 1\}$，多项式$f(x, b)$的次数至多为$2$，且有三个零点，所以它等于$0$。所以，把$f$看成关于$x$的多项式时，每个系数都是关于$y$、次数至多为$2$的多项式，并且有三个零点。因此$f = 0$。这九个点只给出$8$个条件。
:::

@fig:pcrv-pencil展示了其中一些三次曲线。

::: figure fig:pcrv-pencil {fig=g7-pcrv-pencil width=0.62}
射影束$s(x^3 - x) + t(y^3 - y)$中的六条曲线，虚线表示$st < 0$。它们都经过网格上的九个点。
:::

在第七章中，我们进一步证明：经过八个点的三次曲线也经过第九个点。

## 次数比次数少一的重数点

一条不可约曲线的次数为$d \ge 2$时，没有重数为$d$的点，因为两个变量中的次数为$d$的多项式是若干条直线的乘积。重数$d - 1$是可能的：对于$d = 3$，我们得到@thm:pcrv-cubics的奇异三次曲线。

::: proposition prop:pcrv-monoid (重数比次数少一的点) {lean="none: Mathlib has no rational curves in P^2 and no lines through a point of multiplicity d - 1 as a parametrization"}
设$F$为次数为$d \ge 2$的不可约曲线，它有一个重数为$d - 1$的点$p$。那么$V(F)$是有理曲线。
:::

::: proof
令$p$位于$[0 : 0 : 1]$。于是$F = z\,A(x, y) + B(x, y)$，其中$A$是次数为$d - 1$的形式，$B$是次数为$d$的形式。二者都非零，因为$F$不可约，且有$d \ge 2$以及$m_p(F) = d - 1$。它们没有公因式。现在任取$[s : t] \in \mathbb{P}^1$。经过$p$且方向为$(s, t)$的直线由$p$和点$[s : t : c]$组成。这样的点落在$F$上，当且仅当$c\,A(s, t) + B(s, t) = 0$。若$A(s, t) \ne 0$，则恰好有一个解$c$。于是我们定义
$$ \varphi : \mathbb{P}^1 \to V(F) , \qquad \varphi([s : t]) = [\,sA(s, t) : tA(s, t) : -B(s, t)\,] . $$ {#eq:pcrv-monoid}
这三个形式具有相同的次数$d$。它们没有公共零点，因为$A$和$B$没有公共零点。所以$\varphi$是一个态射，并且它的像落在$V(F)$中，因为
$$ F(sA, tA, -B) = -B \cdot A(sA, tA) + B(sA, tA) = -BA^{d - 1}A + A^dB = 0 . $$
从$V(F)$到$\mathbb{P}^1$的有理映射$[x : y : z] \mapsto [x : y]$是一个逆映射，其中$A \ne 0$和$(x, y) \ne (0, 0)$成立。所以$V(F)$和$\mathbb{P}^1$是双有理等价的。
:::

经过$p$的直线参数化了曲线（@fig:pcrv-monoid）。

::: figure fig:pcrv-monoid {fig=g7-pcrv-monoid width=0.6}
四次曲线$x^4 + y^4 = xy(x + y)$及其三重点。经过该点的每条直线最多与曲线相交于另一点。
:::

::: example ex:pcrv-monoid (一个四次曲线具有三重点)
设$\operatorname{char} k \ne 2$。由@fig:pcrv-monoid得到的四次曲线为$zA + B$，其中$A = -xy(x + y)$和$B = x^4 + y^4$。形式$A$和$B$没有公因式，因为$B$在点$(1, 0)$、$(0, 1)$和$(1, -1)$处不等于$0$。因此这条四次曲线不可约。在仿射坐标下，直线$y = tx$给出
$$ x = \frac{t(1 + t)}{1 + t^4} , \qquad y = \frac{t^2(1 + t)}{1 + t^4} . $$
在三重点处的三条切线是直线$t = 0$和$t = -1$，以及直线$x = 0$。对于$t^4 = -1$，该点位于无穷远，且为虚点。
:::

所以所有不可约的奇异三次曲线都是有理的。与之不同，光滑三次曲线@prop:mrat-cubic-not-rational不是。

::: check chk:pcrv-systems
1. 有多少个五次曲线在给定点处有三重点 $p$？给出线性系统的维数。
2. 两条没有公共分支的二次曲线确定一个射影束。这个射影束中的曲线可以全都是奇异的吗？用$x^2$和$y^2$试一试，其中$\operatorname{char} k \ne 2$。
3. 使用@eq:pcrv-monoid求得$y^2z = x^3$的参数化表达式。
:::
