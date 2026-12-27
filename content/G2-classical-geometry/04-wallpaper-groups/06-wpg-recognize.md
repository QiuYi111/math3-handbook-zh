---
title: 识别图案
---

给定墙上的一种图案，它是十七个群中的哪一个？@thm:wpg-seventeen的证明给出一组问题，我们可以通过观察来回答：旋转的最大阶数、是否有镜线、滑动轴和旋转中心在哪里。我们把它们整理成@fig:wpg-flowchart中的图表，然后会遇到每个群的第二个名称，它也说明图案如何能切成块。

::: figure fig:wpg-flowchart {fig=g2-wpg-flowchart width=1}
一张用来确定墙纸图案所属群的图表。从旋转的最大阶数$n$开始，最多回答三个问题。每个叶节点给出国际符号和轨道符号。
:::

如@thm:wpg-seventeen的证明所示，对仿射等价的群，@fig:wpg-flowchart的每个问题的答案相同，而叶节点就是十七行。所以图表是正确的。使用时，先找旋转中心。$n$阶旋转中心是一个点，图案的$n$个副本绕它转过不同角度在此相接。镜线是一条直线，图案沿它翻转后在两侧看起来相同。滑动轴是一条直线，图案沿它滑动后才看起来相同。

::: example ex:wpg-chessboard-chart (棋盘)
取@ex:wpg-chessboard中的方格。棋盘的方格中心是四分之一转的中心，而角点只是半转的中心，因为绕角点转四分之一圈会交换颜色。所以$n = 4$。经过方格中心、平行于边或对角线的直线是镜线。边所在的直线不是，因为关于它们的反射会交换颜色。每个四分之一转的中心都在一条镜线上，图表给出 p4m。与@fig:wpg-opening比较：那里的四分之一转中心不在任何镜线上，图表给出 p4g。
:::

接下来，我们把图案切成最小的几块。

::: definition def:wpg-fundamental-domain (基本域) {lean="none: Mathlib has fundamental domains for a measure, but not domains bounded by finitely many arcs"}
墙纸群$G$的一个**基本域**是一个闭集$D$，边界由有限多条弧组成，使得带有$g \in G$的集合$g(D)$覆盖平面。并且，对于$g \ne g'$，$g(D)$和$g'(D)$的内部不相交。
:::

晶胞是只含平移的群——即群 p1——的基本域。对于棋盘，一个基本域是以$(1/2, 1/2)$、$(3/2, 1/2)$和$(1, 1)$为顶点的三角形，它们分别是两个相邻方格的中心和它们共有的一个角点。它的三边位于三条镜线上。@fig:wpg-domains展示了另外四个例子。

::: figure fig:wpg-domains {fig=g2-wpg-domains width=1}
p1、p2、p4m 和 p6m 的基本域，用阴影标出。它们的面积分别是晶胞面积除以$1$、$2$、$8$和$12$。
:::

::: proposition prop:wpg-domain-area (一个基本域的面积) {lean="none: the statement uses fundamental domains bounded by finitely many arcs, which this library has not defined yet"}
设$D$是墙纸群$G$的一个基本域。则$D$的面积是$\Lambda$的面积除以$\lvert G_0 \rvert$。
:::

::: proof
设$k = \lvert G_0 \rvert$，并设$g_1, \ldots, g_k$是$G$中的元素，与$G_0$的每个矩阵对应一个。每个$G$中的元素都可写成$\tau g_i$，其中$i$和$\tau \in T$唯一确定。所以集合$g_i(D)$的并集$D'$的面积是$D$面积的$k$倍，且$D'$在$T$下的像覆盖平面，内部互不相交。沿$\Lambda$的晶胞网格线切开$D'$，并用$\Lambda$中的一个向量把每一块移到位于$O$的晶胞$Q$中。移后的各块覆盖$Q$，因为$D'$的像覆盖平面；它们不重叠，因为这些像的内部不相交。所以$D'$的面积等于$Q$的面积。
:::

基本域不必是多边形。@fig:wpg-tiling从一个菱形出发，它是 p3 的一个基本域；它弯曲一条边，并把绕$O$的旋转映到该边上的那条边作同样的弯曲。对另外两条边也这样做。结果仍是一个基本域，它的副本铺满平面。这就是埃舍尔镶嵌的方法。

::: figure fig:wpg-tiling {fig=g2-wpg-tiling width=0.95}
一种 p3 图案。 (a) 菱形$OC_1C_2C_1'$是一个基本域。边$OC_1$弯成曲线$f$，绕$O$旋转$120^\circ$把$f$复制到边$OC_1'$上。边$C_2C_1'$弯成$g$，绕$C_2$旋转把$g$复制到$C_2C_1$上。 (b) 图案的复制铺满平面。每种颜色属于点群的一个矩阵。
:::

把基本域的边按群粘合起来，就得到一个带有某些特殊点的曲面。康威用一个短词[@conway2008]来描述这个曲面。

::: definition def:wpg-orbifold-signature (轨形符号) {lean="none: the definition uses classes of rotation centres and of mirror lines, which this library has not defined yet"}
**轨道签名**是墙纸群的一个词，包含以下部分，顺序如下：对于不在镜像上的旋转中心类，列出旋转的阶数；然后，对于每一条边界有一块的镜像线类，写一个星号$*$，后接镜像线交点处旋转的阶数；接着，对于每一个将域翻转且不穿过镜像的滑动反射类，写一个十字$\times$；如果没有旋转、没有镜像、也没有滑动反射，则写$\mathrm{o}$。如果群中的某个元素能将一点或一条线映射到另一点或另一条线上，则这两点或这两条线属于同一类。
:::

对于@fig:wpg-seventeen-a群，签名分别是 o (p1)，2222 (p2)，${*}{*}$(pm)，$\times\times$(pg)，${*}\times$(cm)，${*}2222$(pmm)，$22{*}$(pmg)，$22\times$(pgg)，$2{*}22$(cmm)。有阶数至少为$3$的旋转时，签名分别是 442 (p4)，${*}442$(p4m)，$4{*}2$(p4g)，333 (p3)，${*}333$(p3m1)，$3{*}3$(p31m)，632 (p6) 和 ${*}632$(p6m)。对于 p4g，四分之一转不在镜面上，这给出 4。半转在镜面的角点处，这给出${*}2$。

::: theorem thm:wpg-cost (签名的费用) {lean="none: the statement uses orbifold signatures, which this library has not defined yet"}
给签名的每一部分规定一个代价：$2$对应$\mathrm{o}$，$1$对应$*$和$\times$，第一个星号前的数字$n$代价为$(n - 1)/n$，星号后的数字$n$代价为$(n - 1)/(2n)$。这样，每个墙纸群的签名总代价都是$2$。反过来，每个代价为$2$的这种词，都是某个墙纸群的签名。
:::

我们在这里不证明这个定理。它来自曲面的欧拉示性数，证明见@conway2008。我们用列表来核对：对于 p4g，$\frac{3}{4} + 1 + \frac{1}{4} = 2$；对于 p6，$\frac{5}{6} + \frac{2}{3} + \frac{1}{2} = 2$。

::: pitfall pit:wpg-domain-cell
只有 p1 的格胞才是基本域。对于其他群，一个格胞包含$\lvert G_0 \rvert$个基本域。不要通过数格胞中图案的复制数来找格点，而要数那些互为平移的复制。
:::

::: check chk:wpg-recognize
1. 一个图案有阶数为$3$的旋转，没有镜面，但有滑移反射轴。这可能吗？
2. 格为$\Lambda_6$的 p6m 图案，一个基本域的面积是多少？
3. 用$2{*}22$检验@thm:wpg-cost。
:::
