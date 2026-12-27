---
title: 答案与解法
---

::: answer chk:apl-pairs
1. 补角是$180^\circ - 34^\circ = 146^\circ$，余角是$90^\circ - 34^\circ = 56^\circ$。
2. 是的，因为$95 + 85 = 180$。它们不需要共用一条边：定义只要求两角的和为180°。
3. 这两个角互补：$x + (3x - 20) = 180$。由此$4x = 200$和$x = 50$。这两个角是$50^\circ$和$130^\circ$。
4. 设这个角为$x$度。则$x = (180 - x) + 30$，所以$2x = 210$，$x = 105$。这个角是$105^\circ$。
:::

::: answer chk:apl-crossing
1. 对顶角是$38^\circ$。另外两个角是它的补角：$142^\circ$和$142^\circ$。
2. $2x + 25 = 4x - 15$，所以$40 = 2x$和$x = 20$。两个角是$65^\circ$，另外两个是$115^\circ$。
3. 两条直线相交时，共有一条边的两个角互补：$(x + 40) + (2x + 20) = 180$。由此$3x = 120$和$x = 40$。这两个角是$80^\circ$和$100^\circ$。
:::

::: answer chk:apl-transversal
1. 角$2$与角$6$是对应角。角$6$与角$4$是内错角。
2. 角$3$和角$6$是同旁内角。角$5$和角$1$是同位角。角$5$和角$7$是对顶角。
3. 不对。名称是对的，但@fig:apl-eight中的$l$和$m$不平行。
:::

::: answer chk:apl-parallel-angles
1. 另外三个角是$112^\circ$，四个角都是$180^\circ - 112^\circ = 68^\circ$。
2. 平行线上的内错角相等：$5x - 12 = 3x + 20$。由此$2x = 32$和$x = 16$。这个角是$5 \cdot 16 - 12 = 68$度。
3. 同旁内角之和为$180^\circ$：$x + (x + 30) = 180$，所以$x = 75$。这两个角是$75^\circ$和$105^\circ$。
4. 两个对应角中，一个在两条直线外。它的对顶角与另一个对应角是内错角。所以这两个对应角相等，依据是@thm:apl-vertically-opposite和@thm:apl-alternate。
:::

::: answer chk:apl-parallel-test
1. 是的，根据平行线的判定，@thm:apl-parallel-test。
2. 不对。如果这两条直线平行，那么根据@thm:apl-co-interior，同旁内角之和应为$180^\circ$。但$88 + 93 = 181$。
3. “如果一个图形有四个直角，那么它是正方形。”它的逆命题是错的：一个长$2$厘米、宽$5$厘米的长方形有四个直角，但不是正方形。
4. $\angle CPE = 55^\circ + 25^\circ = 80^\circ$。作辅助线$k$，得到两组内错角。
:::

::: solution exr:apl-three-lines
角$50^\circ$、角$70^\circ$和角$x$并排落在三条直线中的一条上，所以它们的和是$180^\circ$。由此$x = 180 - 50 - 70 = 60$，所以该角是$60^\circ$。
:::

::: solution exr:apl-opposite-eq
这两个角是对顶角，所以 $4x = x + 60$。然后 $3x = 60$ 和 $x = 20$。两个角是 $80^\circ$，另外两个是 $100^\circ$。
:::

::: solution exr:apl-alternate-eq
角$(2y + 10)^\circ$和角$70^\circ$是内错角，所以它们相等，依据是@thm:apl-alternate。由此$2y + 10 = 70$，$2y = 60$，$y = 30$。
:::

::: solution exr:apl-name-pairs
1. 同位角。
2. 内错角。
3. 同旁内角。
4. 对顶角，都等于角$A$。
5. 同位角。
6. 以上都不是。
:::

::: solution exr:apl-test-yes-no
是的，角$75^\circ$和角$105^\circ$位于两条直线之间，且在截线的同一侧，因此它们是同旁内角。它们的和为$180^\circ$，所以这两条直线平行，依据是@cor:apl-test-forms。
:::

::: solution exr:apl-ratio-line
设这两个角分别为$2k$度和$7k$度。它们互为补角，所以$9k = 180$和$k = 20$。这两个角是$40^\circ$和$140^\circ$。检验：$40 + 140 = 180$，$40 : 140 = 2 : 7$。
:::

::: solution exr:apl-zigzag-x
过点$P$作平行于$l$的直线$k$。根据@cor:apl-parallel-transitive，它也平行于$m$。直线$k$在点$P$处把角$80^\circ$分成两部分。上面那部分与点$C$处的$45^\circ$是内错角，所以它是$45^\circ$。下面那部分与点$E$处的$x$是内错角，所以它是$x$。所以$45 + x = 80$，$x = 35$。
:::

::: solution exr:apl-parallelogram
点$A$和点$B$处的角，是直线$AD \parallel BC$被截线$AB$所截得的同旁内角，所以$\angle B = 180^\circ - 70^\circ = 110^\circ$。同样，直线$AB \parallel DC$被截线$BC$所截，得到$\angle C = 70^\circ$；直线$AB \parallel DC$被截线$AD$所截，得到$\angle D = 110^\circ$。
:::

::: solution exr:apl-which-parallel
点$l$处的角$72^\circ$与点$m$处的角$72^\circ$是同位角，它们相等。所以据@cor:apl-test-forms得$l \parallel m$。如果$n$平行于$m$，那么根据基本事实，点$m$和点$n$处的同位角应该相等，但$70 \ne 72$。所以$n$与$m$不平行，它们相交。
:::

::: solution exr:apl-co-interior-eq
同旁内角之和为$180^\circ$：$(4x - 10) + (2x + 10) = 180$，所以$6x = 180$和$x = 30$。这两个角是$110^\circ$和$70^\circ$。学生得出$x = 10$，两个角都是$30^\circ$。它们的和是$60^\circ$，不是$180^\circ$。学生把平行线上内错角相等的性质，用在了同旁内角上。
:::

::: solution exr:apl-perp-parallel
直线$t$与$l$相交，所以根据@prop:apl-one-perpendicular-through后面的普遍事实，它也与$m$相交。所以$t$是$l$和$m$的截线。直线$t$与$l$的夹角是$90^\circ$，所以根据基本事实，它与$m$的对应角是$90^\circ$。所以$t \perp m$。
:::

::: solution exr:apl-converse
1. “如果两个角相等，那么它们互为对顶角。”错误：图@fig:apl-not-parallel(a)中的两个$60^\circ$角相等，但它们不在同一个点。
2. “如果一条截线与两条直线相交，且同位角相等，那么这两条直线平行。”正确：这就是@cor:apl-test-forms。
3. “如果两个角互补，那么它们在一条直线上并且共用一条边。”错误：图@fig:apl-pairs(b)中的$120^\circ$和$60^\circ$互补，但它们不共用一条边。
:::

::: hint exr:apl-bisector-right-angle
先证明这两部分的和是$90^\circ$。然后过$C$作平行于$l$的直线，如@ex:apl-zigzag所示。
:::

::: solution exr:apl-bisector-right-angle
设点$A$和点$B$处的同旁内角为$2\alpha$和$2\beta$。根据@thm:apl-co-interior，$2\alpha + 2\beta = 180^\circ$，所以$\alpha + \beta = 90^\circ$。过点$C$作平行于$l$的直线$k$，因此它也平行于$m$（@cor:apl-parallel-transitive）。点$C$处$CA$与$k$的夹角，与点$A$处的角$\alpha$是内错角，所以根据@thm:apl-alternate，它是$\alpha$。同样，点$C$处$k$与$CB$的夹角是$\beta$。直线$k$把$\angle ACB$分成这两个角，所以$\angle ACB = \alpha + \beta = 90^\circ$。
:::

::: hint exr:apl-circular-proof
对每条证明问一问：这条证明用了哪些事实？它有没有用到自己需要证明的那句话？
:::

::: solution exr:apl-circular-proof
1. 证明从“直线平行”开始，而这一点正是该题需要证明的内容。一个使用自身结论的证明毫无意义。
2. @thm:apl-alternate说的是平行线上的情形，对相交的直线没有说明。因此，由“这两条直线不平行”不能推出“内错角不相等”。这一步用的是定理的逆命题，也就是该定理的判定方法。
:::

::: hint exr:apl-perp-square
两次使用@exr:apl-perp-parallel：先用$c$以及平行线$a$和$b$，再用$b$以及平行线$c$和$d$。
:::

::: solution exr:apl-perp-square
直线$c$垂直于$a$，也垂直于$a \parallel b$。由@exr:apl-perp-parallel得$c \perp b$。现在$b$垂直于$c$，也垂直于$c \parallel d$。再次由@exr:apl-perp-parallel得$b \perp d$。同样，还有$a \perp d$。因此，$a$和$b$中的每一条都垂直于$c$和$d$中的每一条。四条直线两两相交于四点，每个交点处都有一个直角。这四个点是一个矩形的四个顶点。
:::
