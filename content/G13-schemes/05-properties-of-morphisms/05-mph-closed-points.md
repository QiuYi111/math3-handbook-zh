---
title: 闭点
---

## 小域上一条直线上的点

$\mathbb{A}^1_{\mathbb{F}_2} = \operatorname{Spec}\mathbb{F}_2[x]$的闭点是$\mathbb{F}_2[x]$的极大理想。每个极大理想由一个首一不可约多项式$g$生成，其剩余域$\mathbb{F}_2[x]/(g)$有$2^d$个元素，其中$d = \deg g$是次数。多项式$x$和$x + 1$给出坐标在$\mathbb{F}_2$中的两个点。点$(x^2 + x + 1)$在$\mathbb{F}_2$上看不见。它对应$\mathbb{F}_4$中$\mathbb{F}_2$之外的两个元素，这两个元素互为共轭。@fig:mph-closed-points展示了次数至多为$5$的点。

::: figure fig:mph-closed-points {fig=g13-mph-closed-points width=0.95}
$\mathbb{A}^1$在$\mathbb{F}_2$上的闭点，按剩余域的次数排序。次数为$d$的点画成同一帧中的$d$个$\mathbb{F}_{2^d}$中的共轭元素。
:::

一般概形的闭点可能很少。$\operatorname{Spec}\mathbb{Z}_{(p)}$有两个点，其中只有一个闭点。开集$\{(0)\}$不含该概形的任何闭点。甚至存在非空却没有闭点的概形（@exr:schm-no-closed-point）。对于定义在域上或$\mathbb{Z}$上的有限型概形，这种情况不会发生。

## 剩余域可以用来判断闭点。

::: proposition prop:mph-closed-points (闭点与剩余域) {lean="none: the proof is long and is left to a later pass"}
设$S$为$\operatorname{Spec} k$在域$k$上的情形，或$\operatorname{Spec}\mathbb{Z}$。设$X$是局部有限型地覆盖$S$的概形。

1. 对于$S = \operatorname{Spec} k$，一点$x \in X$是闭点当且仅当$\kappa(x)$是$k$的有限扩张。对于$S = \operatorname{Spec}\mathbb{Z}$，一点$x$是闭点当且仅当$\kappa(x)$是一个有限域。
2. 若$U \subseteq X$是开集，则$U$中在$U$中闭的点，在$X$中也是闭的。
3. $X$的闭点在$X$的每个闭子集中都是稠密的：若$Z$是闭集，$U$是开集且$Z \cap U \ne \varnothing$，则$Z \cap U$包含$X$的一个闭点。
4. 再设$Y$在$S$上也是局部有限型的。那么每个$S$-态射$X \to Y$都把闭点映为闭点。
:::

::: proof
我们说域$\kappa(x)$是*小域*，如果它在$k$上是有限扩张，或者它是有限域，这两种情况对应于$S$。

一个仿射开集的闭点具有较小的剩余域。设$U = \operatorname{Spec} A$为一个仿射开集。则$A$是$k$或$\mathbb{Z}$上的有限生成代数。$U$的闭点是$A$的一个极大理想$\mathfrak{m}$。域$A/\mathfrak{m}$是$k$上的有限扩张，由@prop:nlst-residue-fields可知，或是一个有限域，由@prop:nlst-z-residue可知。

*剩余域小的点在$X$中是闭点。* 设$\kappa(x)$是小域，$U = \operatorname{Spec} A$是包含$x$的任一仿射开集。设$x$是$A$的素理想$\mathfrak{p}$。若$S = \operatorname{Spec} k$，则$k \subseteq A/\mathfrak{p} \subseteq \kappa(x)$。整环$A/\mathfrak{p}$在域$k$上整，因此是域（@prop:intx-field）。若$S = \operatorname{Spec}\mathbb{Z}$，则$A/\mathfrak{p}$是有限整环，因此是域。两种情形下，$\mathfrak{p}$都是极大理想，且$x$在$U$中是闭的。不含$x$的仿射开集与集合$\{x\}$不相交。因此$\{x\}$在开覆盖的每个成员中都是闭的，从而$x$在$X$中是闭的。

现在第一部分和第二部分成立。如果$x$在开集$U$中是闭的，那么它在每个仿射开集$U' \subseteq U$中（满足$x \in U'$）也是闭的。因此$\kappa(x)$很小，而$x$在$X$中是闭的。

对于第3部分，取与$Z$相交的仿射开集$U' \subseteq U$。集合$Z \cap U'$是仿射概形的非空闭子集，因此包含其环的一个极大理想，即$U'$的一个闭点。由第2部分，它在$X$中是闭的。

第4部分中，设$x$为闭集，$y$为其像。则$\kappa(y)$是$\kappa(x)$的子域，且若$S = \operatorname{Spec} k$成立，则包含$k$。因此$\kappa(y)$很小。
:::

当$k$是代数闭域时，第1部分给出$\kappa(x) = k$，于是我们又回到了@lem:schm-closed-points。第4部分说明了为什么可以通过簇态射对闭点的作用来描述它。没有有限性时它不成立：态射$\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$把一个闭点映到一般点。

## 数闭点

设$k$是域，$X$是$k$上的局部有限型概形。闭点$x$的*次数*是$[\kappa(x) : k]$。当$k = \mathbb{F}_q$时，令$N_d$表示$X$中次数为$d$的闭点的个数。

::: proposition prop:mph-count (有值的点与闭点) {lean="none: the proof is long and is left to a later pass"}
设$X$是$\mathbb{F}_q$上的有限型方案。则每一个$N_d$都是有限的，且对于$\mathbb{F}_{q^n}$-值点的个数我们有
$$ |X(\mathbb{F}_{q^n})| = \sum_{d \mid n} d\,N_d . $$ {#eq:mph-count}
这里$X(\mathbb{F}_{q^n})$表示$\mathbb{F}_q$-态射$\operatorname{Spec}\mathbb{F}_{q^n} \to X$组成的集合。
:::

::: proof
由@prop:schm-points，$X(\mathbb{F}_{q^n})$的元素是点$x \in X$连同$\mathbb{F}_q$上同态$\kappa(x) \to \mathbb{F}_{q^n}$。所以$\kappa(x)$是有限域，由@prop:mph-closed-points知$x$是闭点。设$d$是它的次数。域$\mathbb{F}_{q^n}$包含$\mathbb{F}_{q^d}$当且仅当$d$整除$n$。这时有$d$个同态，因为映射$a \mapsto a^q$的幂给出$\mathbb{F}_{q^d}$在$\mathbb{F}_q$上的全部$d$个自同构。这就证明了公式。

集合$X(\mathbb{F}_{q^n})$是有限的。确实，$X$是有限个仿射开集的并，而对于由$m$个生成元生成的$A$中的$U = \operatorname{Spec} A$，至多有$q^{nm}$个同态$A \to \mathbb{F}_{q^n}$。因此由$n = d$的公式可知，$N_d$是有限的。
:::

::: example ex:mph-count-line (直线与平面)
1. 对于这条直线，$|X(\mathbb{F}_{2^n})| = 2^n$。因此
$$ 2 = N_1 , \quad 4 = N_1 + 2N_2 , \quad 8 = N_1 + 3N_3 , \quad 16 = N_1 + 2N_2 + 4N_4 , \quad 32 = N_1 + 5N_5 . $$ {#eq:mph-count-line}
这得到$N_1, \dots, N_5 = 2, 1, 2, 3, 6$。
2. 对于平面，$|X(\mathbb{F}_{2^n})| = 4^n$。因此$N_1 = 4$、$N_2 = (16 - 4)/2 = 6$和$N_3 = (64 - 4)/3 = 20$。这样的点没有单一的多项式表示。次数为$2$、满足$x = y = \omega$的点（其中$\omega^2 + \omega + 1 = 0$）的理想是$(x^2 + x + 1, y - x)$。
:::

::: example ex:mph-count-circle (七元素域上的圆圈)
设$X$为$\mathbb{F}_7$上的圆$x^2 + y^2 = 1$。由@sec:fpr-opening的计数可知，在$\mathbb{F}_7$中有$8$个解，因为$-1$在其中不是平方数。在$\mathbb{F}_{49}$中存在元素$i$，满足$i^2 = -1$。用经过$(-1, 0)$的直线按同样方法计数，得到$49 + 1 - 2 = 48$个解。因此$N_1 = 8$，$N_2 = (48 - 8)/2 = 20$。
:::

在$\mathbb{Z}$上，$\mathbb{A}^1_{\mathbb{Z}}$的闭点是理想$(p, g)$，其中$g$模$p$不可约。所有剩余域都是有限的。对$q$，只有有限多个闭点的剩余域含$q$个元素（@exr:mph-finitely-many-points）。因此可以对所有闭点取乘积，每个闭点对应一个因子。对于$\operatorname{Spec}\mathbb{Z}$，这导出了黎曼的 zeta 函数。

::: check chk:mph-closed-points
1. 求$\mathbb{F}_3$上直线的$N_1$、$N_2$和$N_3$。
2. $\operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2 + 1)$中哪些点是闭点？该概形是否有剩余域为$\mathbb{R}$的点？
3. $\mathbb{A}^1_{\mathbb{Z}}$中的点$(2x - 1)$的剩余域是$\mathbb{Q}$。直接证明它不是闭点。
4. 设$X = \operatorname{Spec}\mathbb{Z}_{(p)}[x]$。找出$X$中一个闭点，使其在$\operatorname{Spec}\mathbb{Z}_{(p)}$中的像是泛点。为什么这与@prop:mph-closed-points的第4部分不矛盾？
:::
