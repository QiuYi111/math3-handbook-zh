---
title: 不含太阳花的大家族
---

## 积

设$\mathcal{F}$和$\mathcal{G}$是两个族，$\mathcal{F}$的任一成员都不与$\mathcal{G}$的任一成员相交。它们的*积*是族
$$ \mathcal{F} * \mathcal{G} = \{ A \cup B : A \in \mathcal{F}, \; B \in \mathcal{G} \} . $$
由$A \cup B$可以读出集合$A$和$B$，所以积有$\lvert \mathcal{F} \rvert \, \lvert \mathcal{G} \rvert$个成员。如果两个族的底层集合有重叠，我们先把其中一个族的点重新命名。

::: proposition prop:sunf-product (积中不会产生新的太阳花)
设$r \ge 2$。设$\mathcal{F}$是$w_1$-均匀的，$\mathcal{G}$是$w_2$-均匀的，两者都非空，且都不含$r$瓣太阳花，并设$\mathcal{F}$的任一成员都不与$\mathcal{G}$的任一成员相交。那么$\mathcal{F} * \mathcal{G}$是不含$r$瓣太阳花的$(w_1 + w_2)$-均匀族。所以对所有$w_1, w_2 \ge 0$，
$$ f_r(w_1 + w_2) \ge f_r(w_1) \, f_r(w_2) . $$ {#eq:sunf-product}
:::

::: proof
设不同的集合$A_1 \cup B_1, \dots, A_r \cup B_r$构成一个核为$K$的太阳花。设$K'$是$K$在$\mathcal{F}$的底层集合中的部分。那么对所有$i \ne j$，都有$A_i \cap A_j = K'$。

如果集合$A_1, \dots, A_r$互不相同，它们就是$\mathcal{F}$中的太阳花。所以存在$i \ne j$使得$A_i = A_j$，从而$K' = A_i$。每个$A_l$都包含$K' = A_i$，因为$K'$是$A_l$与列表中另一个集合的交。这些集合都有$w_1$个点，所以它们都相等。同样，所有$B_l$都相等。于是集合$A_l \cup B_l$并不互不相同，矛盾。
:::

::: example ex:sunf-thirty-six (36个4元集合)
设$\mathcal{F}$为两个三角形的六条边，设$\mathcal{G}$为它在六个新点上的第二个副本。@fig:sunf-product展示了该乘积的表格形式。它共有$6 \cdot 6 = 36$个成员，每个成员包含4个点，总共涉及12个点。其中任意三个成员都不构成一个太阳花。大小为2的块仅能产生$2^4 = 16$组，上界@eq:sunf-erdos-rado为$4! \cdot 2^4 = 384$。
:::

::: figure fig:sunf-product {fig=d7-sunf-product width=1}
两个族的积。行对应$1, \dots, 6$上两个三角形的六条边，列对应$a, \dots, f$上两个三角形的六条边。每个格子是一个含四个点的成员。在标记的行中，所有成员都包含$12$，它们在$a, \dots, f$中的部分仍是那六条边。
:::

由归纳法，一个$w_0$-均匀族，如果有$m$个成员且不含$r$瓣太阳花，那么对每个$q \ge 1$都有$f_r(q w_0) \ge m^q$。所以关键是量$m^{1/w_0}$，即每个点的增长倍数。对于三瓣，这些块给出2，两个三角形给出$\sqrt 6 = 2.449\ldots$。

::: pitfall pit:sunf-nonuniform (所有成员的大小必须相同)
@prop:sunf-product对成员大小不同的族不成立。设$\mathcal{F} = \{\emptyset, \{1\}\}$和$\mathcal{G} = \{\emptyset, \{2\}\}$。它们各有两个成员，所以都没有三瓣太阳花。但它们的积包含$\emptyset$、$\{1\}$和$\{2\}$，这三个集合构成空核太阳花。证明中“包含$A_i$且大小相同，所以相等”这一步不成立。
:::

## 副本

下一个构造适用于每两个成员都相交的族。第六章称这样的族为相交族。

::: proposition prop:sunf-copies (互不相交的副本)
设$r \ge 2$，$w \ge 1$，且设$\mathcal{F}$是不含$r$瓣太阳花的$w$-均匀族，其中任意两个成员都有公共点。那么在两两不相交的底层集合上取$r - 1$个$\mathcal{F}$的副本，其并集不含$r$瓣太阳花。所以$f_r(w) \ge (r-1) \lvert \mathcal{F} \rvert$。
:::

::: proof
假设并集中的$r$个成员构成太阳花。其中两个在同一副本中，它们有公共点。所以核含有这个副本中的一个点，全部$r$个成员都在这个副本中。但这个副本不含$r$瓣太阳花。
:::

两个三角形就是一个例子，取$r = 3$，以$\mathcal{F}$为一个三角形。对于更大的奇数$r$，改用$r$个点上的完全图代替三角形。

::: example ex:sunf-complete-graphs (奇数$r$的情形)
设$r \ge 3$为奇数，取两个不相交的完全图$K_r$。每个顶点的度为$r - 1$，因此没有$r$条边共享一个点。每个图至多有$\frac{r-1}{2}$组互不相交的边，因此不存在$r$组互不相交的边。这个族有$2 \binom r2 = r(r-1)$个成员。所以对奇数$r$有$f_r(2) \ge r(r-1)$。由@prop:sunf-product可知，每个点的增长至少为$\sqrt{r(r-1)}$，这超过了块的$r - 1$。
:::

## 三元集

对于三元集和三瓣，@eq:sunf-product取$w_1 = 2$和$w_2 = 1$得到$f_3(3) \ge 6 \cdot 2 = 12$。还可以更多。$[6]$中有十个三元集，任意两个都相交，且不含三瓣太阳花。@exr:sunf-six-points可以找出它们。由@prop:sunf-copies，在12个点上取它们的两份副本，得到含20个成员的族。

这个数就是准确值：$f_3(3) = 20$。H. Abbott 和 B. Gardner 证明了这一点[@abbottgardner1969]，我们不加证明地引用。增长倍数是$20^{1/3} = 2.714\ldots$，比$\sqrt 6$好。Abbott、Hanson 和 Sauer 找到了增长倍数更大的族[@abbott1972]：对于三瓣，当$w$很大时，$f_3(w)^{1/w}$可以任意接近$\sqrt{10} = 3.162\ldots$。

::: remark rem:sunf-growth (用数来表述的猜想)
固定$r \ge 2$和$w_0 \ge 1$。对于满足$0 \le s < w_0$的$w = q w_0 + s$，@eq:sunf-product给出$f_r(w)^{1/w} \ge f_r(w_0)^{q/w}$，且当$w \to \infty$时$\frac qw \to \frac{1}{w_0}$成立。所以$f_r(w)^{1/w}$趋于它的上确界，而这个上确界可能是无穷大。太阳花猜想说，对每个$r$，这个极限都是有限的；而不含太阳花的每个族，都给出它的一个下界。
:::

::: check chk:sunf-lower
1. 对于$w = 5$和三瓣，如果使用$f_3(1) = 2$、$f_3(2) = 6$和$f_3(3) = 20$，最好的积有多少个成员？
2. 为什么@prop:sunf-copies证明中的核必须有一个点？给出一个例子说明，如果$\mathcal{F}$中的两个成员不相交，则其副本可能失效。
3. 设$\mathcal{F}$是由对$12$、$13$、$23$组成的族。乘积$\mathcal{F} * \mathcal{F}'$，加上在新点上的一个副本$\mathcal{F}'$，是否是一个每两个成员都相交的族？它的两个副本给出$f_3(4)$的什么下界？
:::
