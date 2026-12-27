---
title: 有理代数簇
---

$\mathbb{P}^n$的点很容易列出。如果一个代数簇与$\mathbb{P}^n$双有理，那么它几乎所有的点都能用$n$个自由参数表示，就像圆一样。

::: definition def:mrat-rational-variety (有理代数簇) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so rational varieties have no statement there"}
不可约拟射影簇$X$如果与某个$\mathbb{P}^n$双有理，其中$n \ge 0$，就称为**有理簇**。由@cor:mrat-birational可知，这表示$k(X)$是$k$的纯超越扩张$k(t_1, \dots, t_n)$。
:::

## 二次曲面

经过圆上一点的直线可找到所有其他点。对于空间中的二次曲面我们也做同样的事（@fig:mrat-projection）。

::: proposition prop:mrat-quadric (不可约二次曲面是理性的) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so the rationality of a quadric has no statement there"}
设$\operatorname{char} k \ne 2$，$X \subseteq \mathbb{P}^n$为秩$r \ge 3$的二次曲面。则$X$不可约，且与$\mathbb{P}^{n - 1}$双有理等价。
:::

::: proof
由@thm:pvar-quadrics可知，$X$的形式不是线性形式的乘积，因为$r \ge 3$。因此它不可约，生成素理想$I(X)$，且$X$不可约（@exr:pvar-irreducible-cone）。由@thm:pvar-quadrics可知，可假设$X$是如下多项式的零点集：
$$ Q = x_0x_1 + g(x_2, \dots, x_n) , \qquad g \ne 0 , $$ {#eq:mrat-quadric}
因为在适当坐标下，两个平方之和是乘积$x_0x_1$。形式$g$的秩为$r - 2 \ge 1$。该二次曲面包含点$p = [1 : 0 : \dots : 0]$。从$p$出发的投影及其逆映射为
$$ \begin{aligned} \pi &: X \dashrightarrow \mathbb{P}^{n - 1} , & [x_0 : x_1 : \dots : x_n] &\mapsto [x_1 : \dots : x_n] , \\ \rho &: \mathbb{P}^{n - 1} \dashrightarrow X , & [u_1 : \dots : u_n] &\mapsto [-g(u_2, \dots, u_n) : u_1^2 : u_1u_2 : \dots : u_1u_n] . \end{aligned} $$ {#eq:mrat-projection}
点$\rho([u])$在$X$上，因为$-g(u) \cdot u_1^2 + g(u_1u_2, \dots, u_1u_n) = 0$。在开集$u_1 \ne 0$上有$\pi \circ \rho = \mathrm{id}$。在$X$的开集$x_1 \ne 0$上有$-g(x_2, \dots, x_n) = x_0x_1$。因此$\rho(\pi([x])) = [x_0x_1 : x_1^2 : x_1x_2 : \dots : x_1x_n] = [x]$。两个开集都非空，所以这两个映射是它们之间的同构。
:::

证明也包含奇异的二次超曲面。如果$r \le n$，则$X$是锥，且$p$是锥外一点。秩为$1$的二次超曲面是一个超平面计两次，秩为$2$的是两个超平面的并。

::: figure fig:mrat-projection {fig=g7-mrat-projection width=0.62}
一个球从最高点$p$投影到一个平面上。过$p$和平面上的点$u$的直线与球相交于另一个点$\rho(u)$。过$p$且与球相切的直线平行于该平面，因此不给出图像中的点。
:::

在开集之外会怎样？对于$\mathbb{P}^3$中的二次超曲面$xw = yz$和点$p = [1 : 0 : 0 : 0]$，这些映射为
$$ \pi([x : y : z : w]) = [y : z : w] , \qquad \rho([u : v : w]) = [uv : uw : vw : w^2] . $$ {#eq:mrat-segre-plane}
二次超曲面的两条直线$y = w = 0$和$z = w = 0$都经过$p$。映射$\pi$把第一条直线上除$p$外的所有点送到$[0 : 1 : 0]$，把第二条直线上的点送到$[1 : 0 : 0]$。在这两个点处$\rho$未定义，因为它的四个形式没有公因子，且在该处全为$0$（@exr:mrat-pgln）。同样，$\pi$在$p$处未定义，因为它在两条直线上取不同的常数值。直线$w = 0$上其余的点都映到$p$。因此双有理映射可以把曲线缩成点，而其逆映射则对另一些曲线这样做。

对二次曲面的一般做法是先取一点$p$，再用来过这一点的直线。设$B(p, v) = Q(p + v) - Q(p) - Q(v)$。若$Q(p) = 0$，则$Q(\lambda p + v) = \lambda B(p, v) + Q(v)$。因此，过$p$和$v$的直线上的第二点为
$$ B(p, v)\,v - Q(v)\,p . $$ {#eq:mrat-second-point}
若$B(p, v) = 0$且$Q(v) \ne 0$，则该直线与二次曲面在$p$处相切，公式又给出$p$。

::: algorithm alg:mrat-param (一个二次曲面从其上一点出发)
输入：系数在$\mathbb{Z}$或$\mathbb{F}_m$中（$m$为素数）的$2$次形式$Q$，满足$Q(p) = 0$的点$p$，以及不是$p$的倍数的向量$v$。输出：过$p$和$v$的直线与二次曲面的第二个交点。

1. 计算 $Q(v)$ 和 $B(p, v) = Q(p + v) - Q(v)$。
2. 计算$B(p, v)\,v - Q(v)\,p$。若结果为$0$，则整条直线都在二次曲面上，没有答案。
3. 除以各项的最大公约数；在$\mathbb{F}_m$上则用第一个非$0$的项去除。
:::

```go file=examples/G7/maps/maps.go region=second
b := make([]int, len(p))
for i := range p {
    b[i] = p[i] + v[i]
}
qv := q.At(v)
bpv := q.At(b) - qv // Q(p) = 0
for i := range p {
    b[i] = bpv*v[i] - qv*p[i]
}
return normal(b, m)
```

对于圆$x^2 + y^2 - z^2$，点$p = (-1, 0, 1)$和$v = (2, 1, 0)$，函数返回的$(3, 4, 5)$只差一个符号；而$v = (3, 2, 0)$给出$(5, 12, 13)$。@exr:mrat-quadric-f7在$\mathbb{F}_7$上用此算法。

## 二次克雷莫纳变换

::: proposition prop:mrat-cremona (二次克雷莫纳变换) {lean="none: this library has only the identity of the coordinate vectors, not the rational map and its domain"}
有理映射
$$ \kappa : \mathbb{P}^2 \dashrightarrow \mathbb{P}^2 , \qquad \kappa([x : y : z]) = [yz : xz : xy] $$ {#eq:mrat-cremona}
它满足$\kappa \circ \kappa = \mathrm{id}$，所以是双有理的。其定义域是$\mathbb{P}^2$去掉三个点$[1 : 0 : 0]$、$[0 : 1 : 0]$和$[0 : 0 : 1]$。
:::

::: proof
若$xyz \ne 0$，则$\kappa([x : y : z]) = [\tfrac1x : \tfrac1y : \tfrac1z]$。因此$\kappa$在这个集合上是自身的逆。三个形式$yz, xz, xy$只在三个角点处有公共零点，所以$\kappa$在其余所有点处有定义。

假设$\kappa$在$[0 : 0 : 1]$处有定义。在这点附近，它由三个同次形式$F_0, F_1, F_2$给出，且在该点不全为$0$。两个公式给出同一个映射，所以作为形式有$F_0 \cdot xz = F_1 \cdot yz$和$F_0 \cdot xy = F_2 \cdot yz$。因此$xF_0 = yF_1$和$xF_0 = zF_2$。所以$F_0$可被$y$和$z$整除，$F_1$可被$x$整除，$F_2$可被$x$整除。三者在$[0 : 0 : 1]$处都为$0$，矛盾。其余角点由对称性得到。
:::

映射$\kappa$是**二次克雷莫纳变换**。它把三角形$xyz = 0$的每条边（去掉顶点）送到相对的顶点。满足$abc \ne 0$的直线$ax + by + cz = 0$映到经过三个顶点的圆锥曲线$ayz + bxz + cxy = 0$（@fig:mrat-cremona）。对于过某个顶点的直线，这条圆锥曲线会分裂，只有其中一部分是像（@exr:mrat-cremona-line）。

::: figure fig:mrat-cremona {fig=g7-mrat-cremona width=0.95}
左：三条直线，都不经过三角形$xyz = 0$的顶点。右：它们在$\kappa$下的像，即经过三个顶点的三条圆锥曲线。每条圆锥曲线的颜色与其直线相同。两条直线交于一点，它们的像交于该点的像和三个顶点。
:::

由形式给出的映射的复合通常会有公因子。对于$\kappa \circ \kappa$，代入得到$[x^2yz : xy^2z : xyz^2]$，公因子是$xyz$。只要这个因子还在，公式就隐藏了定义域的一部分。

::: algorithm alg:mrat-compose (有理映射的复合)
输入：$n + 1$个变量中的同次形式$F_0, \dots, F_m$，以及$m + 1$个变量中的同次形式$G_0, \dots, G_l$。输出：无公因子且给出$G \circ F$的形式，或者说明所有$G_i(F_0, \dots, F_m)$都为$0$。

1. 代入：$H_i = G_i(F_0, \dots, F_m)$。如果所有$H_i$都是$0$，停止。
2. 计算所有 $H_i$ 的最大公约数 $D$。返回 $H_0/D, \dots, H_l/D$。
:::

```go file=examples/G7/maps/maps.go region=compose
h := make(Map, len(g))
var d Poly
for i := range g {
    h[i] = g[i].Subst(f)
    d = Gcd(d, h[i])
}
if d.IsZero() {
    return nil, false // the image of f lies where g is not defined
}
for i := range h {
    h[i], _ = h[i].Div(d)
}
return h, true
```

对于$\mathbb{P}^n$，答案决定了定义域：由于$S$具有唯一分解，映射的定义域是没有公因子的形式不全为零的点集。论证与我们对$\kappa$（@exr:mrat-pgln）所用的相同。

## 被一条直线覆盖的曲线

代数簇$X$若存在某个$n$下的支配有理映射$\mathbb{P}^n \dashrightarrow X$，就称为*单有理的*。当$n = 1$时，这并不比有理更一般。

::: corollary cor:mrat-luroth (一条直线可映到的曲线) {lean="none: Mathlib has Luroth's theorem only for fields, not for rational maps from P^1 to a variety"}
设$X$是不可约拟射影代数簇，且不是一个点。若存在支配有理映射$\mathbb{P}^1 \dashrightarrow X$，则$X$与$\mathbb{P}^1$双有理。
:::

::: proof
由@thm:mrat-function-fields可知，存在一个$k$-代数同态$k(X) \to k(\mathbb{P}^1) = k(t)$。因此$k(X)$同构于一个域$M$，且$k \subseteq M \subseteq k(t)$。若$M = k$，则所有坐标在$X$的一个仿射开集上都是常数，$X$是一个点。因此$M \ne k$，由吕罗特定理（A5，@thm:aclo-luroth）得$M = k(u) \cong k(t)$。
:::

## 一条不是有理的三次曲线

结点三次曲线$y^2 = x^3 + x^2$有参数化$(t^2 - 1, t^3 - t)$（@prop:avar-node-points）。曲线$y^2 = x^3 - x$看起来很相似，却没有参数化。

::: proposition prop:mrat-cubic-not-rational (一条不是有理的三次曲线) {lean="none: Mathlib has no rational maps to a curve, and the proof needs the four squares lemma for polynomials, which is not there either"}
设 $\operatorname{char} k \ne 2$。曲线 $X = V(y^2 - x^3 + x) \subseteq \mathbb{A}^2$不可约，且不是有理曲线。
:::

证明采用费马下降法。它从较大的解产生较小的解，其中多项式代替了整数。次数衡量规模。

::: lemma lem:mrat-four-squares (直线束中的四个平方) {lean="none: the descent argument with square roots in k[t] and the degrees of p and q is a long proof that Mathlib does not give"}
设$\operatorname{char} k \ne 2$，且$p, q \in k[t]$互素。假设对于四个不同的点$[\lambda : \mu] \in \mathbb{P}^1$，$\lambda p + \mu q$在$k[t]$中都是平方。则$p$和$q$是常数。
:::

::: proof
假设存在这样的数对，其中$p$和$q$不都是常数。从中选出一个使$m = \max(\deg p, \deg q)$尽可能小的数对。我们可以用$p$和$q$的两个线性无关的线性组合来代替它们。这保持了假设条件和数$m$。乘以常数后，我们可以假设四个平方中的三个分别为$p$、$q$和$p - q$，因为$k$中每一个常数都是平方。同样地，我们可以把第四个写成$p - c^2q$，其中$c \in k$，$c^2 \ne 0, 1$，只差一个常数因子。

写出$p = a^2$和$q = b^2$。然后$a$和$b$互素，且
$$ p - q = (a - b)(a + b) , \qquad p - c^2q = (a - cb)(a + cb) $$
都是平方数。因子$a - b$和$a + b$互素，因为它们的和是$2a$，差是$2b$（相差符号）。所以每个因子都是平方数。同样地，$a - cb$和$a + cb$也是平方数，因为$c \ne 0$。四种组合$a \pm b$、$a \pm cb$属于$\mathbb{P}^1$上的四个不同点，因为$c \ne 0$、$c \ne \pm 1$和$1 \ne -1$。因此$a, b$是一对同类型的数，且$\max(\deg a, \deg b) = m/2$。它比$m$小，并且不是$0$，矛盾。
:::

::: proof (@prop:mrat-cubic-not-rational的证明)
多项式$x^3 - x = x(x - 1)(x + 1)$在$k(x)$中不是平方。因此$y^2 - (x^3 - x)$在$k(x)[y]$中不可约，且由高斯引理可知其在$k[x, y]$中不可约。故$X$不可约。$x$中的非零多项式在$X$上无零点，所以$x$关于$k$在$k(X)$中是超越的，且$k(X)$是$k(x)$的有限扩张。

假设$X$是有理数。$k(X)$的超越度为$1$，所以$k(X) \cong k(t)$。$x$和$y$的像分别是$p/q$和$r/s$，它们是$k[t]$中多项式的最简有理分式，满足$r^2/s^2 = (p/q)^3 - p/q$，且$p/q$不是常数。我们乘以分母：
$$ r^2q^3 = s^2\,p\,(p - q)(p + q) . $$ {#eq:mrat-descent}
由于$p$和$q$互素，$q^3$与$p(p - q)(p + q)$互素。$r^2$也与$s^2$互素。所以$q^3 = cs^2$和$c\,r^2 = p(p - q)(p + q)$，其中$c \ne 0$是常数。在$q^3$中，每个素因子的指数都是偶数，因此在$q$中它的指数也是偶数。故$q$是平方数。因子$p$、$p - q$和$p + q$两两互素，因为$\operatorname{char} k \ne 2$。它们的乘积是平方数，所以每个因子都是平方数。现在$p$、$q$、$p - q$和$p + q$都是平方数，而@lem:mrat-four-squares说明$p$和$q$是常数。但$p/q$不是常数，矛盾。
:::

::: pitfall pit:mrat-char-two (特征为 2)
在特征$2$下，该曲线是$y^2 = x(x + 1)^2$。此时$u = y/(x + 1)$满足$u^2 = x$，所以$k(X) = k(u)$，且$X$是有理的。
:::

$X$的闭子集除了$X$外都是有限集（@prop:avar-plane-closed），因此从$\mathbb{P}^1$到$X$的非常值有理映射将是支配的。由@cor:mrat-luroth可知这样的映射不存在。对于曲面，也有类似结论，此处不予证明：若$\operatorname{char} k = 0$，则每个单有理曲面都是有理的。在维数$3$时该结论不成立：$\mathbb{P}^4$中的光滑三次超曲面在$\operatorname{char} k \ne 2$时是单有理的（@exr:mrat-cubic-threefold），而在$\mathbb{C}$上它永远不是有理的，这是克莱门斯和格里菲斯的一个定理[@clemensgriffiths1972]。

::: check chk:mrat-rational-varieties
1. 找出从$\mathbb{P}^3$中的二次锥面$xz = y^2$（坐标为$x, y, z, w$）到$\mathbb{P}^2$的双有理映射。
2. 计算 $\kappa([1 : 2 : 3])$ 和 $\kappa([0 : 1 : 1])$。
3. @prop:mrat-cubic-not-rational的证明在$y^2 = x^3 + x^2$的情形下在哪里失效？
:::
