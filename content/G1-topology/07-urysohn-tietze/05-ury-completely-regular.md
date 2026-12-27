---
title: 完全正则空间
---

乌尔索恩引理在正规空间中用函数分离两个闭集。正规性是很强的条件；正如第六章所示，它对子空间和乘积不成立。较弱的条件只要求在一个点和一个闭集之间有函数。它对子空间和乘积保持成立，下一章使用的正是这个条件。

::: definition def:ury-completely-regular (完全正则空间)
$T_1$空间$X$称为**完全正则**的，如果对每个闭集$F$和每个点$x \notin F$，存在连续函数$f \colon X \to [0, 1]$，满足$f(x) = 0$，且在$F$上有$f = 1$。
:::

::: lean def:ury-completely-regular
:::

完全正则空间也叫 Tychonoff 空间，以 1930 年研究这类空间的 Tychonoff 命名 [@tychonoff1930]；也叫$T_{3\frac12}$空间，因为它们介于正则空间和正规空间之间。

::: proposition prop:ury-hierarchy (完全正则空间)
1. 正规空间是完全正则的。
2. 完全正则空间是正则的。
3. 一个完全正则空间的子空间是完全正则的，完全正则空间的积空间也是完全正则的。
:::

::: proof
1. 在$T_1$空间中，点集$\{ x \}$是闭集，所以@thm:ury-urysohn可应用于$\{ x \}$和$F$。

2. 这是@exr:ury-cr-regular。

3. $T_1$性质经@prop:sax-products传递到子空间和乘积。设$A$是$X$的子空间，设$F$在$A$中为闭集，且$x \in A \setminus F$。则$F = C \cap A$，其中$C$在$X$中为闭集，且$x \notin C$。定义在$X$上、关于$x$和$C$的函数，限制在$A$上后，是关于$x$和$F$的函数。

对于乘积$X = \prod_i X_i$，设$F$为闭集，且$x \notin F$。开集$X \setminus F$包含一个基本开集$\prod_i U_i$，它包含$x$，且对除有限集$K$外的所有$i$都有$U_i = X_i$。若$K$为空，则$F$为空，取$f = 0$即可。否则，对每个$k \in K$，选取一个连续函数$f_k \colon X_k \to [0, 1]$，满足$f_k(x_k) = 0$，且在$X_k \setminus U_k$上$f_k = 1$，并令$f(y) = \max_{k \in K} f_k(y_k)$。由@exr:tmap-subbasis-order可知它是连续的，且$f(x) = 0$。点$y \in F$不在$\prod_i U_i$中，因此对某个$k \in K$有$y_k \notin U_k$，且$f(y) = 1$。
:::

::: lean prop:ury-hierarchy
:::

因此，正规空间的子空间是完全正则的，即使它不是正规的。@fig:ury-hierarchy中的四个包含关系都是严格的。

- 兰兰线$\mathbb{R}_{\ell}$是正常的，因此其平方$\mathbb{R}_{\ell}^2$根据第3点是完全正则的。但它不正常，由@prop:sax-sorgenfrey-plane可知。@exr:ury-sorgenfrey-cr给出了$\mathbb{R}_{\ell}$完全正则的直接证明。
- 由@exr:ury-moore-cr可知摩尔平面是完全正则的，由@prop:sax-moore-plane可知它不是正规的。
- 存在正则但并不完全正则的空间。1946年，休伊特给出了一个含有多于一个点的正则空间，其中到$\mathbb{R}$的每个连续函数都是常值函数[@hewitt1946]。这样的空间缺少足够的函数，无法把点与闭集分开。构造过程较长，此处不予给出。

::: figure fig:ury-hierarchy {fig=g1-ury-hierarchy width=0.85}
各类空间像嵌套的盒子，从最外层的豪斯多夫空间到最内层的可度量化空间。每一层包含属于外层类、但不在内层类中的空间。从外向内依次是：$\mathbb{R}$带有@ex:sax-k-line的$K$-拓扑，休伊特空间，索根弗雷平面和摩尔平面，空间$[0, \omega_1)$和索根弗雷直线，以及直线$\mathbb{R}$。
:::

完全正则空间有一种不使用函数的描述。立方体$[0, 1]^J$是由集合$J$索引的若干份$[0, 1]$的乘积，由@prop:ury-hierarchy可知它是完全正则的，它的每个子空间也是完全正则的。反之亦然。

::: theorem thm:ury-cube-embedding (立方体中的嵌入)
一个空间$X$完全正则，当且仅当它与某个集合$J$的立方$[0, 1]^J$的某个子空间同胚。
:::

难的方向这样证明：设$J$为所有连续函数$f \colon X \to [0, 1]$的集合，并定义$X$到$[0, 1]^J$的映射$e(x) = (f(x))_{f \in J}$。由@thm:spq-product-universal可知映射$e$是连续的，因为每个坐标都是连续的。完全正则性使$e$成为单射，并且是一个嵌入。@exr:ury-cube-proof要求给出细节。

第九章证明了$[0, 1]^J$是紧致的。于是定理表明，完全正则空间正是紧致豪斯多夫空间的子空间。第十章用同一个映射、可数族函数以及立方体$[0, 1]^{\mathbb{N}}$，即希尔伯特立方体（它是一个度量空间）。这就是乌雷松度量化定理的思想。

::: check chk:ury-completely-regular
1. 为什么@prop:ury-hierarchy的第1部分需要$T_1$性质？
2. $\mathbb{R}$在@ex:sax-k-line的$K$-拓扑下是完全正则的吗？
3. 在@thm:ury-cube-embedding的映射$e$中，当$x \ne y$时，$e(x)$的哪个坐标与$e(y)$的不同？
:::
