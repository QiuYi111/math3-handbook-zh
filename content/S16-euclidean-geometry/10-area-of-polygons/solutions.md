---
title: 答案与解法
---

## 自我检测

::: answer chk:ara-axioms
1. 公理7(d)给出面积为16平方厘米和12平方厘米，而(c)将它们相加，因为这些部分不重叠：28平方厘米。
2. 是的。每个三角形都是一个三角形区域，且两个区域至多共享一个公共顶点。
3. 全等是针对三角形定义的，这已在第2章讲过。由此可以推出两个全等多边形的面积相等：把其中一个多边形切成三角形的那种切法，对另一个同样适用，(b)和(c)完成其余部分。
:::

::: answer chk:ara-formulas
1. 面积是 $10 \cdot 4 = 40$ 平方厘米，对应边长为 6 厘米的高是 $40 / 6 \approx 6.67$ 厘米。
2. $\tfrac12 (7 + 13) h = 60$，所以 $h = 6$ 厘米。
3. $A$和$D$位于直线$BC$的两侧，由@lem:pgm-convex和@lem:pgm-diagonals可知。
:::

::: answer chk:ara-same-base
1. 三角形的底边是$AB$，其高是从$P$到直线$AB$的距离，也就是平行四边形的高$h$。因此，它的面积是$\tfrac12 \cdot AB \cdot h$。
2. $PQ \parallel AB$，或$P = Q$（@thm:ara-same-base-converse）。
3. 第(c)部分：对角线$BD$将凸四边形分成两个不重叠的三角形。
:::

::: answer chk:ara-proofs
1. 每块15平方厘米（@prop:ara-median）。
2. $\tfrac13 \cdot \tfrac12 = \tfrac16$，由@prop:ara-common-angle得出。
3. $9 - 2 - 3 = 4$厘米，由@prop:ara-viviani得出。
:::

::: answer chk:ara-polygons
1. $8 - 2 = 6$个三角形。
2. $\tfrac12 \cdot 30 \cdot 4 = 60$ 平方厘米（@prop:ara-inradius）。
3. 顶点为$(0, 0)$和$(4, 4)$的正方形面积为16。去掉位于$(0, 4)$处直角边分别为1和4的三角形，以及位于$(4, 4)$处直角边分别为3和1的三角形：$16 - 2 - 1.5 = 12.5$。
:::

::: answer chk:ara-bolyai
1. 沿着长边剪开，得到两个边长分别为4厘米和2厘米的矩形，再把其中一个放在另一个上面。这个正方形的边长是4厘米。
2. 10 厘米和 3 厘米。
3. 4 cm²和5 cm²这两个面积不同，而可以互相剪拼的区域面积相等（@prop:ara-equal-area）。
:::

## 练习题

::: solution exr:ara-numbers
(a) $12 \cdot 5 = 60$ cm²。(b) $\tfrac12 \cdot 9 \cdot 4 = 18$ cm²。(c) $\tfrac12 (8 + 14) \cdot 6 = 66$ cm²。(d) 由@prop:ara-diagonals，面积为$\tfrac12 \cdot 10 \cdot 24 = 120$ cm²。菱形的对角线互相垂直平分，所以边长是$\sqrt{5^2 + 12^2} = 13$ cm，高是$120 / 13 \approx 9.23$ cm。
:::

::: solution exr:ara-which-part
(a) 公理7(b)。(b) 公理7(d)。(c) 公理7(c)，各拼块用到(d)。(d) @thm:ara-triangle。(e) @thm:ara-same-base。
:::

::: solution exr:ara-heights
面积是 $\tfrac12 \cdot 14 \cdot 12 = 84$ cm²。根据 @cor:ara-heights，13 cm边上的高是 $168 / 13 \approx 12.92$ cm，15 cm边上的高是 $168 / 15 = 11.2$ cm。
:::

::: solution exr:ara-grid
顶点为$(1, 1)$和$(7, 6)$的矩形面积为30。这个四边形外面有四个三角形，还有位于$(1, 5)$处的单位正方形。四个三角形的直角边长分别是：下方6和1，右侧4和1，上方4和1，左侧1和4。它们的面积和为$3 + 2 + 2 + 2 + 1 = 10$，所以四边形的面积是20。检验：从$(1, 1)$到$(6, 6)$的对角线把它分成两个三角形，面积分别是12.5和7.5，例如可以用@exr:ara-shoelace求出。
:::

::: solution exr:ara-perimeter
（a）例如$1 \times 11$、$3 \times 9$和$5 \times 7$，面积分别为 11 cm²、27 cm² 和 35 cm²。边长分别为$x$和$12 - x$，以及$x (12 - x) = 36 - (x - 6)^2$，所以边长为 6 cm 的正方形面积最大，为 36 cm²。

（b）例如 $0.24 \times 100$：面积是 24 平方厘米，周长是 200.48 厘米。
:::

::: solution exr:ara-parallelogram-point
设$h$为平行四边形以$AB$为底的高。过$P$作直线$AB$的垂线，它与直线$AB$和$DC$相交，且$P$位于这两条直线之间，所以$P$到这两条直线的距离$x$和$y$满足$x + y = h$。三角形$PAB$和$PCD$的底都是$AB = CD$，高分别为$x$和$y$。所以它们的面积之和为$\tfrac12 \cdot AB \cdot (x + y) = \tfrac12 \cdot AB \cdot h$，是平行四边形面积的一半。
:::

::: solution exr:ara-butterfly
三角形$ABD$和$ABC$有相同的底$AB$，且$D$和$C$位于平行于$AB$的直线上。由@thm:ara-same-base可知，它们的面积相等。第一个三角形由$ABO$和$AOD$组成，第二个由$ABO$和$BOC$组成。再减去看作$ABO$的面积（@prop:ara-parts）。
:::

::: solution exr:ara-varignon
在三角形$ABD$中，线段$DP$是中线，所以$\operatorname{area}(APD) = \tfrac12 \operatorname{area}(ABD)$。在三角形$APD$中，线段$PS$是中线，所以$\operatorname{area}(APS) = \tfrac12 \operatorname{area}(APD) = \tfrac14 \operatorname{area}(ABD)$。同理，$\operatorname{area}(CRQ) = \tfrac14 \operatorname{area}(CDB)$，并且$A$和$C$处的两个角合起来占$\operatorname{area}(ABCD)$的四分之一，因为对角线$BD$把$ABCD$分成$ABD$和$CDB$。对角线$AC$对$B$和$D$处的两个角也得出同样的结论。四个角合起来占面积的一半，所以$PQRS$占另一半。
:::

::: solution exr:ara-midpoint-triangle
中线$CF$给出$\operatorname{area}(AFC) = \tfrac12 \operatorname{area}(ABC)$。在三角形$AFC$中，线段$FE$是一条中线，因此$\operatorname{area}(AFE) = \tfrac14 \operatorname{area}(ABC)$。同样地，三角形$BDF$和$CED$的面积各为四分之一。四个三角形无重叠地拼满$ABC$，所以$DEF$占其余的四分之一面积。
:::

::: solution exr:ara-dart
设直线$BD$与$AC$相交于$O$。由于在$D$处有凹口，点$D$位于三角形$ABC$内部，且在$B$与$O$之间。该四边形是从三角形$ABC$中去掉三角形$ADC$得到的，因此由@prop:ara-parts可知其面积为$\tfrac12 \cdot AC \cdot BO - \tfrac12 \cdot AC \cdot DO = \tfrac12 \cdot AC \cdot BD$。
:::

::: solution exr:ara-divide
（a）这两个三角形从$A$出发的高相同，所以它们的面积之比为$2 : 3$（@lem:smr-same-height）。

（b）小三角形的面积是原来的二分之一，所以由@thm:smr-area-ratio得$(AD / AB)^2 = \tfrac12$，进而$AD = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$cm。

（c）$(AD / AB)^2 = \tfrac13$，所以$AD = AB / \sqrt3 \approx 0.577 \cdot AB$。
:::

::: solution exr:ara-pentagon
过$D$作平行于对角线$CE$的直线，交直线$BC$于$F$，且在$C$之外。三角形$CDE$与$CFE$有相同的底边$CE$，且顶点位于同一条平行线上，因此面积相等（@thm:ara-same-base）。所以五边形的面积等于四边形$ABFE$的面积。现在将@ex:ara-quad-to-triangle应用于$ABFE$：过$F$作平行于$BE$的直线，交直线$AB$于$G$。三角形$AGE$的面积等于五边形的面积。
:::

::: solution exr:ara-hexagon
每个边长为 6 cm 的等边三角形，高为$\sqrt{36 - 9} = 3\sqrt3$cm，面积为$\tfrac12 \cdot 6 \cdot 3\sqrt3 = 9\sqrt3$cm²。六边形的面积为$54\sqrt3 \approx 93.5$cm²。$O$到每条边的距离都是高$3\sqrt3$cm，由@prop:ara-inradius得$\tfrac12 \cdot 36 \cdot 3\sqrt3 = 54\sqrt3$cm²。
:::

::: solution exr:ara-opposite-sides
以$AB$为底面积相等，则高相等：$PP' = QQ'$，其中$P'$和$Q'$是直线$AB$上的垂足。线段$PQ$与直线$AB$交于点$K$（公理3）。如果$P' = K$，那么$PK$垂直于$AB$，所以$Q' = K$也一样，于是$PK = QK$。否则，直角三角形$PP'K$和$QQ'K$在$K$和$PP' = QQ'$处的对顶角相等，所以由AAS（@thm:pll-aas）全等，于是$PK = QK$。
:::

::: hint exr:ara-equal-thirds
三角形$PCA$和$PCB$有公共边$CP$。以$CP$为底，运用@exr:ara-opposite-sides。
:::

::: solution exr:ara-equal-thirds
直线$CP$经过三角形内的点$P$，因此把$A$和$B$分在直线两侧。三角形$CPA$和$CPB$有相同的底$CP$且面积相等，所以由@exr:ara-opposite-sides可知，直线$CP$平分$AB$：它经过$AB$的中点。因此$P$在中线$C$上。同样地，它也在$A$和$B$的中线上。
:::

::: hint exr:ara-fractions
把两边的分母都写成 12，并把单位正方形分成边长为$\tfrac1{12}$的小正方形。
:::

::: solution exr:ara-fractions
单位正方形由 144 个全等的正方形组成，边长为$\tfrac1{12}$。由（b）和（c）可知，它们的面积相等，面积之和为 1，所以每个的面积为$\tfrac1{144}$。边长为$\tfrac8{12}$和$\tfrac{15}{12}$的矩形由其中$8 \cdot 15 = 120$个组成，所以由（c）可知其面积为$\tfrac{120}{144} = \tfrac56$。
:::

::: hint exr:ara-heron
设$c = AB$，$H$为从$C$向$h$所作高的垂足，设$x = AH$；若$H$在$A$的另一侧，则取负值。在两个直角三角形中应用勾股定理，得$b^2 - x^2 = h^2 = a^2 - (c - x)^2$。解出$x$，再把$4c^2h^2$写成两个平方之差；这一步要做两次。
:::

::: solution exr:ara-heron
由$b^2 - x^2 = a^2 - (c - x)^2$得$x = \frac{b^2 + c^2 - a^2}{2c}$。然后
$$ 4c^2 h^2 = 4b^2c^2 - (b^2 + c^2 - a^2)^2 = (2bc - b^2 - c^2 + a^2)(2bc + b^2 + c^2 - a^2) = \bigl(a^2 - (b - c)^2\bigr)\bigl((b + c)^2 - a^2\bigr) , $$
它等于$(a - b + c)(a + b - c)(b + c - a)(a + b + c) = 16 (s - b)(s - c)(s - a) s$。面积的平方为$\tfrac14 c^2 h^2 = s(s - a)(s - b)(s - c)$。对于 13、14、15：$s = 21$，且$\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$，如@exr:ara-heights所示。
:::

::: hint exr:ara-cut-parallelogram
上边每一步向左移动 2。
:::

::: solution exr:ara-cut-parallelogram
（a）上边依次从$(5, 1)$到$(7, 1)$，从$(3, 1)$到$(5, 1)$，再从$(1, 1)$到$(3, 1)$。最后一条上边与矩形的上边有公共部分，即从$(1, 1)$到$(2, 1)$以及从$(0, 1)$到$(2, 1)$。所以这条链上有三个平行四边形，经过三次情况1的步骤，得到这个矩形。

（b）上边从$(1, 1)$到$(3, 1)$的平行四边形，右端缺去顶点为$B$、$(2, 1)$、$(3, 1)$的三角形。把这个三角形向左移动 2，它恰好填满顶点为$A$、$(0, 1)$、$(1, 1)$的三角形，两块拼成矩形。
:::

::: hint exr:ara-two-squares
把角点放在$(0, 0)$、$(4, 0)$、$(7, 0)$，使得$P = (3, 0)$。把每个剪下的直角三角形绕其上方顶点旋转四分之一圈。
:::

::: solution exr:ara-two-squares
（a）总面积是$9 + 16 = 25$cm²，因此由@thm:ara-bolyai可知，两个正方形与边长为 5 cm 的正方形等积可分解。

（b）大正方形的顶点为$(0, 0)$和$(4, 4)$，小正方形的顶点为$(4, 0)$和$(7, 3)$。从$P = (3, 0)$分别剪到$G = (0, 4)$和$K = (7, 3)$，由勾股定理知两段长都是 5。它们剪出两条直角边为 3 和 4 的直角三角形$(0, 0)$、$P$、$G$，以及两条直角边为 4 和 3 的直角三角形$P$、$(7, 0)$、$K$。绕$G$旋转四分之一圈，第一个三角形变成三角形$G$、$(4, 4)$、$(4, 7)$；绕$K$旋转四分之一圈，第二个变成三角形$K$、$(4, 3)$、$(4, 7)$。它们和中间一块一起拼成四边形$P K (4, 7) G$。它的四条边都是 5，从$P$到$(4, 7)$的对角线长为$\sqrt{50}$，所以由勾股定理的逆定理（@thm:pyt-converse），它在$K$和$G$处的角是直角。有一个直角的菱形是正方形。
:::

::: hint exr:ara-shoelace
三角形位于顶点为$(0, 0)$和$(x_1, y_2)$的矩形内。去掉三个直角三角形。对第二部分，先把三角形平移，使一个顶点在原点。
:::

::: solution exr:ara-shoelace
$OPQ$外的三个直角三角形面积分别为$\tfrac12 x_1 y_1$、$\tfrac12 x_2 y_2$和$\tfrac12 (x_1 - x_2)(y_2 - y_1)$。所以
$$ \operatorname{area}(OPQ) = x_1 y_2 - \tfrac12 x_1 y_1 - \tfrac12 x_2 y_2 - \tfrac12 (x_1 y_2 - x_1 y_1 - x_2 y_2 + x_2 y_1) = \tfrac12 (x_1 y_2 - x_2 y_1) . $$
将三角形平移$(-2, -1)$得到一个全等的三角形（SSS），其顶点为$(0, 0)$、$(5, 2)$和$(2, 7)$，满足条件。它的面积是$\tfrac12 (35 - 4) = 15.5$。
:::
