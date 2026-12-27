---
title: 平行公理
---

由@cor:pll-parallel-exists，过直线$\ell$外一点$P$，至少有一条直线与$\ell$平行。这样的直线是否只有一条？画一画，答案似乎很清楚：过$P$的任何其他直线都倾斜了，会在某处与$\ell$相交，也许在很远的地方（@fig:pll-playfair）。但“很远的地方”超出了任何图的范围。19世纪的数学家证明，公理1到5无法判定这个问题。有一种几何，其中公理1到5全都成立，但过$P$的许多直线都不与$\ell$相交。本章的注释讲了这个故事。所以我们必须用一条新公理来作决定。

::: figure fig:pll-playfair {fig=s16-pll-playfair width=0.6}
一条直线$\ell$和它外的一点$P$。过$P$且平行于$\ell$的直线是$m$。公理6说，过$P$的任何其他直线，例如两条灰线，都会与$\ell$相交。
:::

::: definition def:pll-axiom-parallel (公理6：平行公理)
设$\ell$为一条直线，$P$为$\ell$外的一点。过$P$至多有一条直线与$\ell$平行。
:::

公理6就是约翰·普莱费尔1795年给出的**平行公设**形式。欧几里得以另一种形式表述它，我们在下面把它作为@thm:pll-euclid-fifth来证明。结合@cor:pll-parallel-exists，公理6说明：过$P$有且只有一条直线与$\ell$平行。

从现在起，用到公理6的定理会在证明中说明这一点。第一个是@thm:pll-alternate-parallel的逆定理。

::: theorem thm:pll-parallel-alternate (两直线平行，内错角相等)
如果一条截线与两条平行线相交，那么每一对内错角相等，每一对同位角相等，每一对同旁内角之和为$180^\circ$。
:::

::: proof
设$\ell$和$m$平行，直线$t$交$\ell$于$P$，交$m$于$Q$。设$\alpha$为$P$处、位于$\ell$与$m$之间的一个内错角。由@lem:pll-angle-pairs，只需证明它在$Q$处的内错角等于$\alpha$。

| 步骤 | 理由 |
| --- | --- |
| 1. 过$Q$有一条直线$m'$，它与$\alpha$成的一个内错角等于$\alpha$ | 在$t$的另一侧、于$Q$处复制角$\alpha$，@def:prf-axiom-protractor |
| 2. $m'$与$\ell$平行 | 1 和 @thm:pll-alternate-parallel |
| 3. $m$与$\ell$平行，且$Q$在$m$上，也在$m'$上 | 假设，以及 1 |
| 4. $m' = m$ | 2、3 和公理6，@def:pll-axiom-parallel |
| 5. 在$Q$处，与$\alpha$组成内错角的另一个角等于$\alpha$ | 1 和 4 |

所以内错角相等，其余由@lem:pll-angle-pairs可得。
:::

证明之所以简短，是因为困难的工作都在@thm:pll-alternate-parallel和公理里。这是我们常遇到的一种模式：要证明逆命题，就构造一个有该性质的对象，然后证明它就是最初的那个对象。

::: corollary cor:pll-transitive (平行于同一条直线的两条直线)
设$\ell$和$m$是两条不同的直线，都与直线$n$平行。那么$\ell$和$m$平行。
:::

::: proof
假设$\ell$和$m$交于点$P$。点$P$不在$n$上，因为$\ell$不与$n$相交。那么$\ell$和$m$是过$P$的两条不同直线，都与$n$平行。这与公理6矛盾。所以$\ell$和$m$不相交。
:::

::: corollary cor:pll-perp-to-parallel (垂直于一条，则垂直于两条)
设$\ell$和$m$为平行线，设$t$为垂直于$\ell$的直线。那么$t$与$m$相交，且$t$垂直于$m$。
:::

::: proof
设$t$交$\ell$于$P$。如果$t$不与$m$相交，那么$t$和$\ell$是过$P$的两条直线，都与$m$平行。由公理6，它们应是同一条直线，但这是错的，因为$t$垂直于$\ell$。所以$t$与$m$交于点$Q$，直线$t$是$\ell$和$m$的截线。由@thm:pll-parallel-alternate，$P$处和$Q$处的同位角相等，而$P$处的角是$90^\circ$。
:::

欧几里得没有把公理6作为公理列出。他的第五公设说明的是两条直线在什么情况下相交，以及在哪一侧相交［@heath1908］。在我们的书中，它是一个定理。

::: theorem thm:pll-euclid-fifth (欧几里得第五公设)
如果一条截线与两条直线相交，在某一侧形成的两个同旁内角之和小于$180^\circ$，那么这两条直线在截线的这一侧相交。
:::

::: proof
设$t$与$\ell$相交于$P$，与$m$相交于$Q$；在$t$的同一侧，$\angle 1$（在$P$处）和$\angle 2$（在$Q$处）是同旁内角，且$\angle 1 + \angle 2 < 180^\circ$。若$\ell$和$m$平行，则由@thm:pll-parallel-alternate，$\angle 1 + \angle 2 = 180^\circ$。所以它们在一点$R$相交。假设$R$在$t$的另一侧。那一侧的同旁内角是$180^\circ - \angle 1$和$180^\circ - \angle 2$，它们是三角形$PQR$的两个角。它们的和是$360^\circ - (\angle 1 + \angle 2) > 180^\circ$，这与@cor:pll-two-angles矛盾。所以$R$在给定的那一侧。
:::

将两个方向并列呈现会更有帮助。

| 命题 | 逆命题 | 需要公理6？ |
| --- | --- | --- |
| 内错角相等，所以两直线平行（@thm:pll-alternate-parallel） | 两直线平行，所以内错角相等（@thm:pll-parallel-alternate） | 命题：否；逆命题：是 |
| 垂直于同一条直线的两条直线互相平行（@cor:pll-corresponding-parallel） | 垂直于两条平行线中一条的直线，也垂直于另一条（@cor:pll-perp-to-parallel） | 命题：否；逆命题：是 |

::: example ex:pll-find-angles
直线$\ell$和$m$平行，横截线$t$与$\ell$相交于$P$，形成一个$58^\circ$角。我们求出横截线$t$与$m$相交于点$Q$处的四个角。由@thm:pll-parallel-alternate可知，点$m$处的对应角为$58^\circ$。它在$m$上的邻角为$180^\circ - 58^\circ = 122^\circ$（由邻补角性质），另外两个角由对顶角关系得到：$58^\circ$和$122^\circ$。每一步都有其理由，仅第一步需要$\ell$和$m$平行。
:::

::: pitfall pit:pll-not-parallel (只有在平行线上才存在相等的角)
在包含多条线的图形中，人们很容易写出“内错角相等”来说明两条看起来平行的直线。但@thm:pll-parallel-alternate要求这两条直线必须是平行的，且这一条件需事先已知或已证明。如果未确认两直线平行，内错角可能不相等，如@fig:pll-angle-names所示。使用该定理前，应明确指出哪两条直线平行，以及哪一条是截线。
:::

::: check chk:pll-postulate
1. 用自己的话说出公理6。它比@cor:pll-parallel-exists多了什么？
2. 直线$\ell$和$m$平行，一条截线与$\ell$形成角$73^\circ$。求同侧内角$m$的大小。
3. 一条截线形成的两个同旁内角是$85^\circ$和$92^\circ$。这两条直线相交吗？在哪一侧相交？
:::
