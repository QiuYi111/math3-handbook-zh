---
title: 子空间与积空间
---

本章的大多数性质适用于子空间和乘积空间，但需注意因数的个数。正常性是例外：即使是对索恩弗里线的两个副本的乘积，它也会失效。

::: proposition prop:sax-products (子空间与积空间)
1. 性质$T_0$、$T_1$、Hausdorff、正则、一可数及二可数均传递到每个子空间。正常性及Lindelöf性质传递到每个闭子空间。
2. 性质$T_0$、$T_1$、Hausdorff 及正则性适用于每一个积空间。第一可数性、第二可数性及可分性适用于每一个可数积空间。
:::

::: proof
我们证明其中几部分，其余部分类似，@exr:sax-subspace-regular和@exr:sax-closed-subspace-normal处理了其中两个。设$X = \prod_i X_i$是正则空间的乘积，$x \in U$且$U$是开集。那么$U$包含一个关于$x$的基本集$\prod_i U_i$，使得对某个有限集$J$以外的所有$i$都有$U_i = X_i$。对$i \in J$，取开集$V_i$使$x_i \in V_i \subseteq \overline{V_i} \subseteq U_i$，并令$V_i = X_i$（对$i \notin J$）。由@prop:spq-product-closure，$\prod_i V_i$的闭包是$\prod_i \overline{V_i}$，它包含在$U$中。所以由@prop:sax-regular-nbhd可知$X$是正则的。对于基本系为$\mathcal{B}_i$的第二可数空间的可数乘积，满足以下条件的乘积$\prod_i B_i$构成一个可数基本系：对有限多个$i$有$B_i \in \mathcal{B}_i$，对所有其他$i$有$B_i = X_i$。
:::

::: lean prop:sax-products
:::

分离性不传递到子空间，正常性和 Lindelöf 性也不传递到乘积空间。一个计数论证可同时说明这三种性质。它将闭离散集的子集与可数稠密集的子集进行比较。

::: theorem thm:sax-jones (琼斯引理)
设$X$是可分的正规空间，设$D$是$X$的一个闭子集，且其子空间拓扑是离散的。则$2^{|D|} \le 2^{\aleph_0}$。特别地，$|D| < \mathfrak{c}$。
:::

::: proof
设$Q$为可数稠密子集。设$A \subseteq D$。$D$的每个子集在$D$中都是闭集，因为$D$是离散的，故在$X$中也是闭集，因为$D$是闭集。所以$A$与$D \setminus A$是互不相交的闭集，并存在互不相交的开集$U_A \supseteq A$与$V_A \supseteq D \setminus A$。我们证明映射$A \mapsto U_A \cap Q$是单射的。设$A \ne B$，不妨设其包含点$a \in A \setminus B$。则$a \in U_A$，且$a \in D \setminus B \subseteq V_B$。因此$U_A \cap V_B$是非空开集，且包含一点$q \in Q$。则$q \in U_A$，且$q \notin U_B$，因为$U_B$不包含$V_B$。所以$U_A \cap Q \ne U_B \cap Q$。这给出了从$D$的子集到$Q$的子集的单射映射，且$|\mathcal{P}(Q)| = 2^{\aleph_0}$。若$|D| = \mathfrak{c}$，则由@thm:cantor-power-set和@prop:crd-continuum得$2^{|D|} = 2^{\mathfrak{c}} > \mathfrak{c} = 2^{\aleph_0}$，这不可能成立。
:::

@fig:sax-jones展示了下面摩尔平面中的证明。索伦费尔德平面$\mathbb{R}_{\ell}^2$是索伦费尔德直线的两个副本的乘积。它的基本开集是方格$[a, b) \times [c, d)$。

::: proposition prop:sax-sorgenfrey-plane (苏尔根弗里平面)
Sorgenfrey 平面可分且正则，但不是正规的。所以两个正规空间的乘积未必正规，两个 Lindelöf 空间的乘积也未必是 Lindelöf 空间。
:::

::: proof
兰兰线是可分且正则的，因此其平方也是可分且正则的，由@prop:sax-products可知。设$L = \{ (x, -x) : x \in \mathbb{R} \}$为反对角线。它在通常平面上是闭集，而$\mathbb{R}_{\ell}^2$的拓扑更细，所以$L$是闭集。平方$[x, x + 1) \times [-x, -x + 1)$仅与$L$在$(x, -x)$处相交：点$(y, -y)$在其上，具有$y \ge x$和$-y \ge -x$，因此$y = x$（@fig:sax-sorgenfrey-plane）。所以$L$是离散的，且$|L| = |\mathbb{R}| = \mathfrak{c}$。由@thm:sax-jones可知该空间不是正常空间。兰兰线是正常且林德罗夫的，由@sec:sax-normal可知。若平面是林德罗夫空间，则@thm:sax-lindelof-normal将使其成为正常空间。
:::

::: figure fig:sax-sorgenfrey-plane {fig=g1-sax-sorgenfrey-plane width=0.7}
Sorgenfrey 平面的反对角线$L$。每个点$(x, -x)$都有一个以该点为角点的基本正方形$[x, x + 1) \times [-x, -x + 1)$，这里画得很小。这个正方形位于该点的上方和右方，并且与$L$只在一个角点处相交。
:::

对角线也表明可数性不传递到子空间：$L$是可分离空间的一个不可数离散子空间。第二个非正规的正则空间存在于闭上半平面中。

::: definition def:sax-moore-plane (莫尔平面)
设$\Gamma = \{ (x, y) \in \mathbb{R}^2 : y \ge 0 \}$。若一个点满足$y > 0$，则它的基本邻域是包含在该点所在区域$y > 0$内的开圆盘。若一点为$(x, 0)$，则它的基本邻域是形如$\{ (x, 0) \} \cup D$的集合，其中$D$是以$(x, r)$为圆心、半径为$r > 0$的开圆盘。这些集合构成$\Gamma$上一个拓扑的基本系。空间$\Gamma$称为**Moore 平面**，也叫 Niemytzki 平面。
:::

圆盘$D$仅在点$(x, 0)$处接触轴$y = 0$。因此，点$(x, 0)$的一个基本邻域内不含轴的其他点。@fig:sax-moore-plane展示了这些集合。

::: figure fig:sax-moore-plane {fig=g1-sax-moore-plane width=0.9}
摩尔平面。轴上方的点有小的开圆盘围绕它。轴上的点则有以该点为切点、并包含该点的开圆盘。在点$a$画出两个这样的圆盘，半径分别为$r$和$r/2$，在点$b$画一个。
:::

::: proposition prop:sax-moore-plane (摩尔平面)
摩尔平面是可分的、第一可数的且正则的。它不是正常空间，也不是林德罗夫空间。
:::

::: proof
每组基本集都包含$y > 0$中的一个开圆盘，因此具有有理坐标的点与$y > 0$构成一个可数稠密集。半径为$1/n$的基本集构成可数邻域基。正则性是@exr:sax-moore-regular。轴$L = \mathbb{R} \times \{ 0 \}$是闭集，因为半平面$y > 0$是开集，且它是离散的，因为$(x, 0)$的一个基本邻域仅与$L$在$(x, 0)$处相交。所以$|L| = \mathfrak{c}$，而@thm:sax-jones表明$\Gamma$不是正常空间。由@thm:sax-lindelof-normal可知，$\Gamma$不是一个 Lindelöf 空间。
:::

::: figure fig:sax-jones {fig=g1-sax-jones width=0.9}
兰兰在摩尔平面中的琼斯引理。坐标轴上的点被分成一个集合$A$及其补集。开集$U_A$是位于集合$A$上各点的切盘的并集，而$V_A$是位于其余各点的切盘的并集。有理点$q$在$U_A$中记录了这种划分。
:::

巴列依类定理（@thm:baire-category）还表明：坐标轴上的有理点和其他点都是闭集，且不存在互不相交的开集同时包含它们 [@steen1978]。琼斯在研究这类空间时证明了他的引理，这类空间具有可数个开覆盖族，并且这些覆盖族收敛到各个点 [@jones1937]。

::: check chk:sax-products
1. 证明 Moore 平面中子空间 $\mathbb{Z} \times \{ 0 \}$是闭且离散的。琼斯引理是否排除了关于 $\{ (n, 0) : n \text{ even} \}$ 和 $\{ (n, 0) : n \text{ odd} \}$ 的不相交开集？
2. Sorgenfrey 平面是第一可数的吗？是第二可数的吗？
3. 证明闭集$L$为@prop:sax-sorgenfrey-plane中的集合不是Lindelöf空间。
:::
