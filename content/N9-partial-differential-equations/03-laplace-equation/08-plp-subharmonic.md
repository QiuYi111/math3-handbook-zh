---
title: 次调和函数
---

## 低于平均值

最大值原理只用到了平均值性质的一半，即不等式$u(x) \le M_u(x, r)$。满足这个不等式的函数比调和函数更有弹性：我们可以取两个函数中的较大者，或者在球内改动一个函数。

::: definition def:plp-subharmonic (次调和函数)
连续函数$v \colon U \to \mathbb{R}$称为**次调和函数**，如果对每个$x \in U$，存在半径$r_x > 0$，使得$\bar B(x, r_x) \subseteq U$且
$$ v(x) \le M_v(x, r) \qquad \text{for } 0 < r \le r_x . $$ {#eq:plp-subharmonic}
函数$v$是超调和函数，如果$-v$是次调和函数。
:::

::: lean def:plp-subharmonic
:::

调和函数既是次调和函数，也是超调和函数。在一维情形，这个不等式描述的是凸函数，它们位于自己的弦下方。在$\mathbb{R}^n$中，次调和函数位于调和函数下方，下面就来证明。

::: proposition prop:plp-subharmonic-rules (次调和函数的基本性质) {lean="none: needs the spherical mean of a subharmonic function in R^n and the maximum principle, which Mathlib does not have"}
设$v$和$w$在$U$上次调和。

1. 函数$\max(v, w)$和$av + bw$在$a, b \ge 0$时于$U$上次调和。
2. 属于$C^2$类的函数$v$在$U$上次调和，当且仅当$\Delta v \ge 0$在$U$上成立。
3. 如果$U$连通，且$v$在$U$中某点取得最大值，那么$v$是常数。
4. （比较）设$U$有界且非空。设$v$和$h$在$\bar U$上连续，$h$在$U$上调和，且$v \le h$在$\partial U$上成立。则在$U$上$v \le h$。
:::

::: proof
*第一部分.* 设$r$不超过$x$处的两个半径中较小的那个。于是$v(x) \le M_v(x, r) \le M_{\max(v, w)}(x, r)$，对$w$同样成立。所以$v(x)$和$w(x)$中较大的也不超过这个平均值。对于$av + bw$，把两个不等式相加即可。

*第二部分.* 如果$\Delta v \ge 0$，那么由@lem:plp-mean-derivative，$M_v(x, r)$在$r$中不会减小。当$r \to 0$时，它的极限是$v(x)$，所以$v(x) \le M_v(x, r)$。如果在某个$x$处$\Delta v(x) < 0$，那么在一个以$x$为中心的球上$\Delta v < 0$。所以平均值在$r$较小时严格减小，$M_v(x, r) < v(x)$。这样$v$就不是次调和的。

*第三部分.* 设$M$为最大值，并设$W = \{ v = M \}$，它在$U$中是闭集。对于$x \in W$和$0 < r \le r_x$，$M - v \ge 0$在$\partial B(x, r)$上的平均值至多等于$M - v(x) = 0$。由于$M - v$连续，在每个球面上$v = M$，从而在$\bar B(x, r_x)$上也成立。因此$W$是开集，并且$W = U$。

*第四部分.* 由第一部分，函数$v - h$是次调和的，因为$-h$是调和的。@thm:plp-strong-maximum的第二部分的证明只用到第三部分的结论。所以$v - h$在$\bar U$上的最大值在$\partial U$上取得，且不超过$0$。
:::

第四部分说明了名字的由来：次调和函数位于具有相同边界值的调和函数之下。

::: example ex:plp-subharmonic (次调和函数)
- $|x|^2$是次调和的，因为它的拉普拉斯算子是$2n$。
- 如果$u$是调和的，则$|u| = \max(u, -u)$是亚调和的。$u^2$也是亚调和的，因为$\Delta (u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$。
- $\max(-1, -1/|x|)$在$\mathbb{R}^3 \setminus \{0\}$上是次调和的。当$|x| \le 1$时它等于$-1$，所以在$0$处取值为$-1$时，它在$\mathbb{R}^3$上是次调和的。由@eq:plp-newton，它等于半径为$1$的球壳势能的相反数。
- 两个调和函数中较小的那个不一定是次调和的。对于$-|x_1| = \min(x_1, -x_1)$，在以$0$为中心的球面上平均值是负的，而在$0$处的值是$0$。
:::

## 球上的提升

设$v$是次调和的，并在球内用球面上取值相同的调和函数替换$v$。新函数不小于原函数，仍是次调和的，且在球内是调和的。

::: proposition prop:plp-lift (调和提升) {lean="none: needs the Poisson integral for a ball in R^n, which Mathlib does not have"}
设$v$在$U$上是次调和的，设$B$是开球，且$\bar B \subset U$。假设存在函数$h$，它在$\bar B$上连续，在$B$上是调和的，且在$\partial B$上满足$h = v$。设
$$ V = h \ \text{ on } B , \qquad V = v \ \text{ on } U \setminus B . $$ {#eq:plp-lift}

1. 函数$V$在$U$上连续且次调和，在$B$上是调和的，并且$v \le V$。
2. 如果$w$在$U$上次调和且满足$v \le w$，而$w$在$B$上有提升$W$，那么$V \le W$。
3. 对于$x$和半径$r$的$B$，$v(x) \le M_v(x, r)$。
:::

::: proof
*第一部分.* 两个定义在$\partial B$处一致，所以$V$是连续的。由@prop:plp-subharmonic-rules的第4条在$B$上，得$v \le h$在$B$上成立。因此$v \le V$在$U$上成立。若$x \in B$，则$V$在$x$附近是调和的，且@eq:plp-subharmonic对$V$在小半径下成立。若$x \in U \setminus B$，则对$r \le r_x$
$$ V(x) = v(x) \le M_v(x, r) \le M_V(x, r) . $$

*第二部分.* 在$U \setminus B$上$V = v \le w = W$。在$\partial B$上由此得$V \le W$。两者在$B$上都调和，而@prop:plp-subharmonic-rules的第四部分给出$B$上$V \le W$。

*第三部分.* 我们有 $v(x) \le h(x)$。由 @thm:plp-mean-value的最后一条结论，得 $h(x) = M_h(x, r) = M_v(x, r)$。
:::

函数$V$是$v$在$B$上的**调和提升**。题目要求在球域上对连续数据求解狄利克雷问题。在平面中，N5证明了其存在性（@thm:harm-dirichlet-disc）。在$\mathbb{R}^n$第4章中，利用球域的泊松公式证明了该结果。该证明使用了本章的平均值性质和最大值原理，未使用本节内容，因此无需另行说明。

一旦这一点成立，第3部分对$U$中的每一个闭球都成立。因此，@def:plp-subharmonic中的小半径可以替换为所有满足$\bar B(x, r) \subset U$的半径。定义中采用小半径，是因为对这些半径，第1部分的证明较短。

::: example ex:plp-lift (平面中的提升)
设$v(x) = |x_1|$在$\mathbb{R}^2$上，且设$B$为单位圆盘。边界值为$|\cos \theta|$，其傅里叶级数为$\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k+1}}{4k^2 - 1} \cos 2k\theta$。因此在$B$中的提升为
$$ h(r \cos\theta, r \sin\theta) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k=1}^\infty \frac{(-1)^{k+1}}{4k^2 - 1} \, r^{2k} \cos 2k\theta . $$ {#eq:plp-lift-example}
该级数在$\bar B$上一致收敛，且每一项都是调和的。在中心处，值从$0$上升到$\frac{2}{\pi} = 0.637$，即$|\cos \theta|$的平均值。@fig:plp-lift展示了$v$和$V$在一条直线上的情况。
:::

::: figure fig:plp-lift {fig=n9-plp-lift width=0.8}
亚调和函数$v = |x_1|$（虚线）及其调和提升$V$（实线），画在图$x_2 = 0$所示的直线上。在圆盘外，两者重合。提升消除了$0$处的折角，并在$x_1 = \pm 1$处产生新的、更小的折角。
:::

## 提升的用途

设$g$在有界集合$U$的边界上连续。考虑所有在$\bar U$上连续且在$U$上亚调和、在$\partial U$上满足$v \le g$的函数$v$。由比较原理可知，若Dirichlet问题有解，则每个这样的函数都位于该解之下。佩龙（Perron）的想法是在每一点取所有这些$v$[@perron1923]的上确界。两个函数中较大的一个以及提升后仍属于该函数族，而哈纳克原理表明该上确界是调和的。第四章对此进行了详细阐述。

::: check chk:plp-subharmonic
1. 对于哪些实数 $a$，函数 $x_1^2 + a x_2^2$ 在区域 $\mathbb{R}^2$ 上是亚调和的？
2. 设$v$在连通区域上为亚调和函数，且$v = 0$在一个小球上成立。$v$是否处处为$0$？
3. 求$|x|^2$在单位球上的调和提升。
:::
