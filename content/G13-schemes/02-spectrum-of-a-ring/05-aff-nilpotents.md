---
title: 闭子方案与幂零元
---

## 一个理想给出一个闭部分

$\operatorname{Spec} A$的闭集形如$V(I)$，其中$I$是某个理想，而不同的理想可以给出同一个闭集。对直线$k$上的点$0$，可以取$(x)$、$(x^2)$或$(x^3)$。作为环，$k[x]/(x)$、$k[x]/(x^2)$和$k[x]/(x^3)$互不相同。所以$\operatorname{Spec} A/I$是比闭集更精细的对象。由@cor:aff-duality，商映射$A \to A/I$给出态射$i : \operatorname{Spec} A/I \to \operatorname{Spec} A$。我们把$\operatorname{Spec} A/I$连同这个态射称为*$\operatorname{Spec} A$中对应于理想$I$的闭子方案*。第4章给出所有方案的定义。

::: proposition prop:aff-closed (理想对应的闭子方案) {lean="none: this library has the closed set of part 1, but not the sheaf map and the universal property"}
设$I$是$A$的理想，令$X = \operatorname{Spec} A$、$Z = \operatorname{Spec} A/I$，并令$i : Z \to X$是$A \to A/I$给出的态射。

1. $i$是从$Z$到闭集$V(I)$的同胚。
2. 态射$i^\flat : \mathcal{O}_X \to i_\ast\mathcal{O}_Z$是层同态的消去态射。在$D(a)$上，它是对应于满射映射$A_a \to A_a/IA_a$的态射。
3. 设$T$为局部环空间，设$g : T \to X$为$\varphi : A \to \Gamma(T, \mathcal{O}_T)$的态射。则$g$可分解为$i \circ h$当且仅当$\varphi(I) = 0$，且此时$h$唯一。
4. 对于理想$I$和$J$，态射$\operatorname{Spec} A/J \to X$经由$\operatorname{Spec} A/I$分解，当且仅当$I \subseteq J$。
:::

::: proof
第一部分是@prop:prsp-functorial的第2部分。对于第二部分，$D(a)$上的同态由@cor:aff-duality是$A_a \to (A/I)_{\bar a}$，且由@prop:lclz-operations是$(A/I)_{\bar a} = A_a/IA_a$。它是满射。层同态若在基的所有集合上都是满射，则在茎上也是满射。对于第三部分，我们用到关于$X$和$Z$的@thm:aff-adjunction。$g$经由$i$的分解，就是$\varphi$经由$A \to A/I$的分解。当$\varphi(I) = 0$时存在一个，否则不存在。第四部分是第三部分对$T = \operatorname{Spec} A/J$的应用，此时$\varphi : A \to A/J$的核是$J$。
:::

所以，$\operatorname{Spec} A$的闭子方案保留的是理想本身，而不只是它的根。理想越大，子方案越小。在所有以$V(I)$为底空间的闭子方案中，有一个最小的。它对应于理想$\operatorname{rad}(I)$，并且是唯一一个其环除$0$外不含幂零元的闭子方案。

## 有方向的点

::: definition def:aff-thickening (双数与无穷小增厚)
环$R$上的**双数环**是$R[\varepsilon] = R[x]/(x^2)$，其中$\varepsilon$是$x$的类。所以$\varepsilon^2 = 0$，每个元素都可唯一写成$a + b\varepsilon$，其中$a, b \in R$。

设$I$是环$A$的一个幂零理想，即$I^n = 0$对某个$n \ge 1$成立。则$\operatorname{Spec} A$是其闭子方案$\operatorname{Spec} A/I$的**无穷小增厚**。若$I^2 = 0$，则称为一阶增厚。
:::

::: lean def:aff-thickening
:::

幂零理想包含在每个素理想中，所以$V(I) = \operatorname{Spec} A$。一个闭子方案和它的增厚有相同的点和相同的开集，只是函数不同。方案$\operatorname{Spec} k[\varepsilon]$和$\operatorname{Spec}\mathbb{Z}/9$分别是$\operatorname{Spec} k$和$\operatorname{Spec}\mathbb{F}_3$的一阶增厚，对应的理想是$(\varepsilon)$和$(3)$。环$\mathbb{Z}/9$不具有$k[\varepsilon]$的形式。若它成立，域$k$就是剩余域$\mathbb{F}_3$，那么在$k[\varepsilon]$中$3 = 0$。但在$\mathbb{Z}/9$中$3 \ne 0$。

::: example ex:aff-thickenings (点的增厚)
1. *在直线上。* 直线上的闭子方案$\operatorname{Spec} k[x]/(x^n)$只有一个点。多项式$c_0 + c_1x + c_2x^2 + \dots$在它上的限制是$c_0 + \dots + c_{n - 1}x^{n - 1}$。这是次数不超过$n - 1$的泰勒多项式。
2. *在平面中。* 设$\mathfrak{m} = (x, y) \subseteq k[x, y]$。环$k[x, y]/\mathfrak{m}^2$以$1, x, y$为一组基，$F$在其谱上的限制是
$$ F(0, 0) + F_x(0, 0) \, x + F_y(0, 0) \, y . $$
这种增厚记住了原点处的值和所有一阶导数。
3. *一个方向。* 设$(u, v) \ne (0, 0)$在$k^2$中。同态$k[x, y] \to k[\varepsilon]$满足$x \mapsto u\varepsilon$、$y \mapsto v\varepsilon$，且是满射的。它的核包含$\mathfrak{m}^2$和线性形式$vx - uy$。所以它给出一个闭子方案$\operatorname{Spec} k[\varepsilon]$，位于第2部分的增厚中。$F$在它上的限制是$F(0, 0) + (uF_x(0, 0) + vF_y(0, 0)) \varepsilon$，即一个值和沿方向$(u, v)$的一个导数。第2部分的增厚对过原点的每条直线（@fig:aff-thickening）都包含一个这样的子方案。
:::

::: figure fig:aff-thickening {fig=g13-aff-thickening width=0.95}
左图：直线上的点$0$以及它的两个增厚，并标出它们的环。右图：平面上的一个点、它的一阶增厚，以及其中的三个闭子方案$\operatorname{Spec} k[\varepsilon]$。左边所有方案的空间相同，因此条的长度表示环。
:::

从$\operatorname{Spec} k[\varepsilon]$到一个方案的态射应是一个点及其切向量。对于代数闭域上的仿射直线$k$，@ex:lrs-tangent表明了$k$-线性态射的情况。

## 一条含嵌入点的直线

幂零函数只能存在于空间的一部分上。

::: example ex:aff-embedded (三个理想有一个零点集)
在$k$上的平面中，考察理想
$$ (x^2) \subseteq (x^2, xy) \subseteq (x) . $$
一个包含$x^2$的素理想包含$x$，因此这三个闭集都是直线$x = 0$。这些闭子方案不同（@fig:aff-embedded）。

1. $k[x, y]/(x) = k[y]$是直线的环。
2. $k[x, y]/(x^2)$有基$y^j, xy^j$，其中$j \ge 0$。函数$F$限制到$F(0, y) + F_x(0, y) \, x$。这是一条在每个点都有一个方向的直线。
3. $A = k[x, y]/(x^2, xy)$具有基$x, 1, y, y^2, \dots$。一个函数限制在$F(0, y) + F_x(0, 0) \, x$上。因此，方向仅在原点处可见。

在$A$中，函数$x$不是$0$，而是$xy = 0$。在$D(y)$中，元素$y$是单位，因此$x$在$A_y$中是$0$。故$x$在去掉原点的直线上是$0$。函数$x$（@prop:lrs-support）的支撑是原点，且$\operatorname{Spec} A$是带一个增厚点的直线。远离该点，环中没有非零幂零函数：$A_y = k[y]_y$。
:::

::: figure fig:aff-embedded {fig=g13-aff-embedded width=0.95}
平面上三个闭子方案具有相同的点，即直线 $x = 0$。左图：直线。中图：理想 $(x^2, xy)$ 给出一条带有一个增厚点的直线。右图：理想 $(x^2)$ 在每个点上都对直线进行增厚。箭头表示函数在子方案上所记忆的导数。
:::

## 交点记得接触

对于两个闭集，我们有 $V(I) \cap V(J) = V(I + J)$。因此，理想 $I + J$ 是两个闭子方案交集的自然候选。@prop:aff-closed的第3部分证实了这一点：一个到 $X$ 的态射恰好当且仅当 $\varphi(I) = 0$ 和 $\varphi(J) = 0$，即当且仅当 $\varphi(I + J) = 0$ 时，会通过这两个子方案。我们称 $\operatorname{Spec} A/(I + J)$ 为两个子方案的 *方案论交集*。

::: example ex:aff-tangent-line (一条抛物线及其直线)
设$k$为一个域，设$I = (y - x^2)$，且设$J = (y - mx)$为过原点且斜率为$m \in k$的直线的理想。则
$$ k[x, y]/(I + J) = k[x]/(x^2 - mx) = k[x]/\big( x(x - m) \big) . $$
若$m \ne 0$，则由@thm:rcrt-crt可知该环为$k \times k$，交集由两个点$(0, 0)$和$(m, m^2)$组成。若$m = 0$，则该环为$k[\varepsilon]$，即一个带有方向的点。作为集合，两种交集不同。作为方案，它们构成一个族：对每个$m$，其在$k$上的维数都是$2$。

函数$F$在$m = 0$的交集上的限制是$F(0, 0) + F_x(0, 0)\varepsilon$。因此该方案记住了公共切线的方向$(1, 0)$。
:::

同样的结论适用于$\mathbb{Z}$。在$\mathbb{Z}$上的仿射线上，曲线$x^2 + 1 = 0$与$2x - 1 = 0$的交点对应的环是$\mathbb{Z}[x]/(x^2 + 1, 2x - 1)$。其中$5 = 4(x^2 + 1) - (2x + 1)(2x - 1) = 0$，然后$x = 6x = 3 \cdot 2x = 3$。因此该环是$\mathbb{Z}/5$，曲线在一点$(5, x - 3)$相交，且无切触。

::: check chk:aff-nilpotents
1. 按包含关系排列属于$\operatorname{Spec}\mathbb{Z}$的闭子方案，且属于$(4)$、$(6)$、$(12)$和$(2)$的那些。
2. 哪些多项式$F \in k[x, y]$限制到$\operatorname{Spec} k[x, y]/(x^2, xy)$上为$0$？
3. 求圆 $x^2 + y^2 = 1$ 与直线 $y = 1$ 在域 $k$ 上的交点方案。
4. $\operatorname{Spec}\mathbb{Z}/12$是$\operatorname{Spec}\mathbb{Z}/6$的无穷小增厚吗？它是$\operatorname{Spec}\mathbb{Z}/4$的无穷小增厚吗？
:::
