---
title: 交点数
---

## 定义

在公共点$p$附近，两条曲线$f = 0$和$g = 0$有它们自己的环：平面在$p$处的局部环，模去$f$和$g$。对于抛物线$f = y - x^2$和直线$g = y$，这个环是$k[x]/(x^2)$，它是$k$上的维数为$2$的向量空间。对于$g = y - x$，它是$k$，维数为$1$。我们把这个维数作为交点数。

设$\mathcal{O}_p = \mathcal{O}_{\mathbb{P}^2, p}$是平面在$p$处的局部环。次数为$d$的形式$F$不是函数；但如果$L$是满足$L(p) \ne 0$的线性形式，那么当$F/L^d$属于$\mathcal{O}_p$时，就成立。换一个选择$L'$，会把$F/L^d$乘以单位$(L/L')^d$。因此，对于次数分别为$d$和$e$的非零形式$F$和$G$，理想
$$ (F, G)_p = \left( \frac{F}{L^d}, \frac{G}{L^e} \right) \subseteq \mathcal{O}_p $$
与$L$无关。

::: definition def:bzt-number (交点数)
设$F$和$G$是$k[x, y, z]$和$p \in \mathbb{P}^2$中的非零形式，允许重复因子和公因子。平面曲线$F$和$G$在$p$处的**交点数**为
$$ i_p(F, G) = \dim_k \mathcal{O}_p/(F, G)_p , $$
一个整数 $\ge 0$ 或 $\infty$。对于非零多项式 $f, g \in k[x, y]$ 和 $p \in \mathbb{A}^2$，我们定义 $i_p(f, g) = \dim_k \mathcal{O}_{\mathbb{A}^2, p}/(f, g)$。
:::

::: lean def:bzt-number
:::

两个版本一致。若$p = [a : b : 1]$，取$L = z$。则$\mathcal{O}_p$是$k[x, y]$在$(a, b)$的极大理想（@prop:mrat-local-ring）处的局部化，而$F/z^d$是$f = F(x, y, 1)$的去齐次化。因此$i_p(F, G) = i_{(a, b)}(f, g)$，在其他仿射部分也成立。仿射坐标变换$T$作用于$\mathbb{P}^2$，给出同构$\mathcal{O}_{T(p)} \to \mathcal{O}_p$，$u \mapsto u \circ T$。它把$(F, G)_{T(p)}$映射到$(F \circ T, G \circ T)_p$。所以这个数与坐标无关。

对于直线，我们已经知道这个数了。设$f = y$和$p = (a, 0)$。那么$\mathcal{O}_p/(y, g)$是$k[x]_{(x - a)}$模$g(x, 0)$的商，因此
$$ i_{(a, 0)}(y, g) = \text{the order of the zero of } g(x, 0) \text{ at } x = a , $$ {#eq:bzt-line}
当$g(x, 0) = 0$时，这就是$\infty$。经过坐标变换后，这就是任意直线上的@prop:pcrv-lines的数量。

::: proposition prop:bzt-finite (当维数为零或无穷时（{lean="none：Lean 文件把交点数定义为 k 上的维数，但其有限性需要理想 (f, g) 的零点定理) in the local ring, which Mathlib does not give as a short proof"}
设$F$和$G$是$k[x, y, z]$和$p \in \mathbb{P}^2$中的非零形式。

1. $i_p(F, G) = 0$当且仅当$F(p) \ne 0$或$G(p) \ne 0$。
2. $i_p(F, G)$是有限的，当且仅当$F$和$G$在$p$处没有公共的不可约因式。
:::

::: proof
设$p$为一个仿射部分的原点，$f$和$g$是其去齐次化多项式。设$\mathcal{O} = k[x, y]_{(x, y)}$，其极大理想为$\mathfrak{m} = (x, y)\mathcal{O}$。$F$的一个不可约因子若在$p$处为零，就对应$f$的一个在原点处为零的不可约因子，反之亦然（@lem:pvar-homogenization）。

*第一部分.* 商为$0$当且仅当$(f, g) = \mathcal{O}$。在局部环中，这意味着$f$或$g$是单位，也就是在原点处不取$0$。

*第二部分，公因子.* 设$h$是$h(0, 0) = 0$的一个公不可约因子，并设$\mathcal{O}/(f, g)$的维数有限，为$N$。那么它的商$M = \mathcal{O}/(h)$的维数至多为$N$。由中山引理（@thm:jrad-nakayama），链$M \supseteq \mathfrak{m}M \supseteq \mathfrak{m}^2M \supseteq \cdots$严格递降，直到达到$0$。因此$\mathfrak{m}^NM = 0$，且$x^N$和$y^N$都属于$h\mathcal{O}$。去分母：有$ux^N = ha$，其中$u$和$a$是多项式，且$u(0, 0) \ne 0$。不可约的$h$不整除$u$，因此它整除$x$。同理它也整除$y$。这是不可能的。

*第二部分，无公因式。* 写出$f = cf_1$和$g = cg_1$，其中$c$是$f$与$g$的最大公因式。由假设得$c(0, 0) \neq 0$。因此$c$是$\mathcal{O}$和$(f, g)\mathcal{O} = (f_1, g_1)\mathcal{O}$的单位。集合$V(f_1, g_1)$是有限集（@prop:avar-plane-closed）。选取一个多项式$u$，使其满足$u(0, 0) \neq 0$，且在$V(f_1, g_1)$中的非原点处取值为零。则$ux$和$uy$在$V(f_1, g_1)$上恒为零。由零点定理（@thm:avar-dictionary）可知存在$N$使得$(ux)^N, (uy)^N \in (f_1, g_1)$成立。由于$u$是$\mathcal{O}$的单位，故$x^N$和$y^N$均属于$(f, g)\mathcal{O}$。

所以$\mathcal{O}/(f, g)$是$\mathcal{O}/(x^N, y^N)$的一个商环。在$k[x, y]/(x^N, y^N)$中，每个常数项非零的多项式都可逆，因为它是一个常数加上一个幂零元素。因此这个环已经是$\mathcal{O}/(x^N, y^N)$。它的维数是$N^2$。
:::

## 数单项式的个数

::: example ex:bzt-cusp-node (尖点与结点)
设 $F = y^2z - x^3$ 和 $G = y^2z - x^3 - x^2z$。在原点处有 $g - f = -x^2$，因此理想为
$$ (y^2 - x^3, x^2) = (y^2, x^2) . $$
商的基是$1, x, y, xy$，数值是$4$。

在公共点处$x^2z = 0$。若$z = 0$，则由$F = 0$可得$x = 0$。因此唯一的另一个公共点是$q = [0 : 1 : 0]$。在$y = 1$这一部分中，方程为$z = x^3$和$z = x^3 + x^2z$。理想是$(z - x^3, x^2z) = (z - x^3, x^5)$，商环是$k[x]/(x^5)$。所以$i_q(F, G) = 5$，且$4 + 5 = 9 = 3 \cdot 3$。这对任何特征都成立（@fig:bzt-cusp-node）。
:::

::: figure fig:bzt-cusp-node {fig=g7-bzt-cusp-node width=0.95}
平面两个仿射部分中的尖点$y^2 = x^3$和结点$y^2 = x^3 + x^2$（虚线）。左图是$z = 1$这一部分，在原点的交数为$4$；右图是$y = 1$这一部分，在点$5$处的交数为$[0 : 1 : 0]$。两个部分都没有同时显示这两个点。
:::

一般来说，单项式基看起来像一个阶梯。原点处的另一对曲线也能说明这一点：$f = y^2 - x^3$和$g = x^2y$。这里$y^2$等于$x^3$，且$x^5 = x^2y^2 = 0$，$y^3 = x^3y = 0$。因此这七个单项式
$$ 1, \; x, \; x^2, \; x^3, \; x^4, \; y, \; xy $$
张成商环。我们将在@sec:bzt-rules中看到这个数是$7$，因此它们构成一组基（@fig:bzt-stairs）。

::: figure fig:bzt-stairs {fig=g7-bzt-stairs width=0.85}
第$a$列第$b$行的方框代表$x^ay^b$。填满的方框构成$\mathcal{O}/(f, g)$的一组基，左图对应$(y^2 - x^3, x^2)$，右图对应$(y^2 - x^3, x^2y)$。其余单项式在商环中为$0$，或等于基中的某个单项式，例如右图中的$y^2 = x^3$。
:::

::: check chk:bzt-number
1. 计算$i_p(y - x^2, y - x^3)$在$p = (0, 0)$和$p = (1, 1)$处的值。
2. 对于哪些点$p$，$i_p(xy, xz)$是无穷的？
:::
