---
title: 答案与解法
---

## 自我检测

::: answer chk:prf-why
1. 是的，16，只要没有三条线经过同一点。
2. $41^2 + 41 + 41 = 41 \cdot 43 = 1763$不是质数。
3. 否：测量不在理由列表中。是：定义是一种理由。
:::

::: answer chk:prf-terms
1. 点、线、距离和角的度数。
2. 太宽了。一个四边形，一条边的两端都是直角，另外两个角是$60^\circ$和$120^\circ$，它有两个直角，但不是矩形。
3. 10，每对点一个。
:::

::: answer chk:prf-ruler
1. $PQ = |-3 - 5| = 8$，中点的坐标是$\frac{-3 + 5}{2} = 1$。
2. $A$，因为 $BA + AC = 4 + 3 = 7 = BC$。
3. 是：$A$是射线$AB$的起点。是：$B$是射线$BA$的起点。
4. 是的。$P$在直线$Q$的一侧，$R$不在，所以$P$和$R$在两侧，线段$PR$与$\ell$相交（公理3(b)）。
:::

::: answer chk:prf-angles
1. 不对。角的两边不在同一条直线上，而这里$A$、$O$、$B$三点共线。
2. $180^\circ - 47^\circ = 133^\circ$.
3. 由公理4(c)可知，$2\angle DOB + \angle DOB = 81^\circ$，因此$\angle DOB = 27^\circ$。
4. 两对。
:::

::: answer chk:prf-first-theorems
1. $\angle 1 + 3\angle 1 = 180^\circ$，所以$\angle 1 = 45^\circ$和$\angle 2 = 135^\circ$。由@thm:prf-vertical-angles可知，$\angle 3 = \angle 1 = 45^\circ$和$\angle AOD = \angle 2 = 135^\circ$。
2. 已知：不同的两条直线$\ell$和$m$。求证：它们没有两个公共点。

| 命题 | 原因 |
| --- | --- |
| 1. 假设 $P \ne Q$ 在 $\ell$ 上且在 $m$ 上 | 反证法假设 |
| 2. $\ell$ 和 $m$ 都包含 $P$ 和 $Q$ | 1 |
| 3. $\ell = m$ | 2 和公理 1 (a) |
| 4. 这与数据矛盾，因此假设是错误的 | 3，且$\ell \ne m$已知 |

3. 直角的两个邻角与它互为邻补角，所以每个邻角都是$180^\circ - 90^\circ = 90^\circ$。第四个角与直角是对顶角，所以由@thm:prf-vertical-angles可知它是$90^\circ$。
:::

::: answer chk:prf-converse
1. 假设：一个点在过$P$且垂直于$\ell$的直线上。结论：这个点到$A$和$B$的距离相等。
2. “如果两条直线相交，那么它们垂直。”这是错的：两条直线可以相交成$30^\circ$角。
3. 如果$n$不是偶数，那么$n^2$也不是偶数，即如果$n$是奇数，那么$n^2$是奇数。
:::

## 练习题

::: solution exr:prf-name-reason
(a) 一个定理，@thm:prf-lines-meet-once。(b) 一个公理，公理1(a)。(c) 一个定义，@def:prf-between。(d) 一个公理，公理4(d)。(e) 一个定理，@prop:prf-midpoint。
:::

::: solution exr:prf-six-points-lines
根据公理1(a)，每一对点恰好确定一条直线。没有两对点确定同一条直线，否则就会有三个点共线，如@ex:prf-four-points所示。共有$\frac{6 \cdot 5}{2} = 15$对点，所以有15条直线。如果其中三个点共线，这三对点只确定1条直线而不是3条，所以一共有$15 - 3 + 1 = 13$条直线。
:::

::: solution exr:prf-ruler-numbers
（a）$PQ = |-4 - 3| = 7$、$QR = |3 - 1| = 2$和$PR = |-4 - 1| = 5$。

(b) $R$，因为它的数字1位于$-4$和$3$之间。验证：$PR + RQ = 5 + 2 = 7 = PQ$。

(c) $\frac{-4 + 3}{2} = -\frac{1}{2}$.
:::

::: solution exr:prf-three-lines
$B$在$\angle AOC$的内部，所以由公理4(c)得$\angle AOC = 40^\circ + 75^\circ = 115^\circ$。射线$OA$和$OD$互为反向射线，因此$\angle AOC$与$\angle COD$构成一个平角，且$\angle COD = 180^\circ - 115^\circ = 65^\circ$。接下来，$\angle DOE = \angle AOB = 40^\circ$、$\angle EOF = \angle BOC = 75^\circ$和$\angle FOA = \angle COD = 65^\circ$，它们都由@thm:prf-vertical-angles得证，因为$OD$、$OE$和$OF$分别与$OA$、$OB$和$OC$互为反向。验证：六个角的和为$360^\circ$。
:::

::: solution exr:prf-linear-pair-x
$(4x - 12) + (x + 7) = 180$，所以$5x - 5 = 180$，且$x = 37$。这两个角分别是$136^\circ$和$44^\circ$。
:::

::: solution exr:prf-converses
四个陈述都为真，四个逆命题都为假。

（a）“如果一个三角形是等腰三角形，那么它就是等边三角形。” 边长为 5、5 和 3 的三角形是等腰三角形，但不是等边三角形。

(b) “如果两个角相等，那么它们都是直角。”例如$40^\circ$的两个角。

(c) 「如果一个数能被3整除，那么它也能被6整除。」这个数是9。

(d) “如果$M$位于$A$与$B$之间，那么$M$是$AB$的中点。”在一把尺子上，$A$在0处，$B$在4处，点$M$在1处。
:::

::: solution exr:prf-definitions
(a) 「图形」范围太广。两条互相垂直的直线形成四个直角，但它们并不构成一个矩形。更好的说法是：矩形是具有四个直角的四边形。

(b) 直线无限延伸，因此“在图中”取决于画图。更好的说法是：如果两条直线在平面内没有公共点，则它们平行。

（c）太宽了。过$AB$的垂线上的每一个点都有$AM = MB$。更好：$AB$的中点是位于$A$和$B$之间的点$M$，且满足$AM = MB$。
:::

::: solution exr:prf-vertical-x
对顶角相等，所以$5x - 20 = 3x + 30$，得$x = 25$。这两个角都是$105^\circ$。另外两个角与它们都构成平角（线性对），所以每个都是$75^\circ$。
:::

::: solution exr:prf-midpoint-formula
由@prop:prf-between-numbers可知，带有数字$m$的点位于$A$与$B$之间，当且仅当$a < m < b$。对于这样的$m$，有$AM = m - a$和$MB = b - m$。因此$AM = MB$表示$m - a = b - m$，也就是$m = \frac{a + b}{2}$。这个数位于$a$与$b$之间，所以它就是中点的数。
:::

::: solution exr:prf-collinear-test
(a) 假设这三点共线，推出矛盾。由@cor:prf-one-between可知，其中一点位于另两点之间，所以有一段距离等于另外两段距离之和。但$3 + 5 = 8 \ne 7$，$3 + 7 = 10 \ne 5$，且$5 + 7 = 12 \ne 3$。所以这三点不共线。

（b）$PQ + QR = 2 + 6 = 8 = PR$，所以$Q$位于$P$和$R$之间。
:::

::: solution exr:prf-right-angle-four
| 命题 | 原因 |
| --- | --- |
| 1. $\angle AOC = 90^\circ$ | 已知 |
| 2. $OA$和$OB$是相反射线；$OC$和$OD$是相反射线 | 已知，@def:prf-segment-ray |
| 3. $\angle AOC + \angle COB = 180^\circ$ | 2, 公理 4 (d) |
| 4. $\angle COB = 90^\circ$ | 1 和 3 |
| 5. $\angle BOD = \angle AOC = 90^\circ$ | 2, @thm:prf-vertical-angles, 和 1 |
| 6. $\angle DOA = \angle COB = 90^\circ$ | 由2、@thm:prf-vertical-angles和4 |图
:::

::: solution exr:prf-bisectors-perpendicular
$P$在$\angle AOC$的内部，所以由公理4(c)得$\angle AOC = \angle AOP + \angle POC = 2\angle POC$。同样地，$\angle COB = 2\angle COQ$。角$\angle AOC$和$\angle COB$构成平角（线性对），所以$2\angle POC + 2\angle COQ = 180^\circ$且$\angle POC + \angle COQ = 90^\circ$。因为$C$在$\angle POQ$的内部，由公理4(c)得$\angle POQ = \angle POC + \angle COQ = 90^\circ$。
:::

::: solution exr:prf-find-error
第一步有错。它陈述了定理的结论，理由也错了：由$N$是中点，只能得$AN = \frac{1}{2}AM$，而不是$\frac{1}{4}AB$。这是循环论证，如@pit:prf-circular所示。删去第一步后，第2至第4步构成正确的证明。
:::

::: solution exr:prf-pattern-fails
$2^{11} - 1 = 2047 = 23 \cdot 89$不是质数，尽管11是质数。四个例子不能证明一个关于所有质数的命题。
:::

::: solution exr:prf-sides-same-opposite
只有两个半平面。点$C$不在$B$所在的一侧，点$A$在$B$所在的一侧，所以$A$和$C$位于不同侧。由公理3(b)，线段$AC$与$\ell$相交。
:::

::: hint exr:prf-regions-formula
一条条地画出直线。一条新直线穿过已画出的$k$条直线时，会被分成$k + 1$段。每一段如何影响区域？
:::

::: solution exr:prf-regions-formula
从圆和没有直线开始：1个区域。一条一条地画直线。一条新直线与已画出的$k$条直线相交于$k$个不同的点，被分成$k + 1$段，每一段把一个区域分成两个。因此这条直线增加$k + 1$个区域：直线本身增加1个，每个交点再增加1个。最后，每条直线各贡献1个区域，每个交点也各贡献1个区域。圆内的一个交点由两条直线产生，这两条直线有四个不同的端点。任取$n$个点中的4个，恰好给出一个交点：即这4个点所成四边形的两条对角线的交点。因此共有$\binom{n}{4}$个交点，区域数为$1 + \binom{n}{2} + \binom{n}{4}$。当$n = 1, \dots, 6$时，得到$1$、$1 + 1 = 2$、$1 + 3 = 4$、$1 + 6 + 1 = 8$、$1 + 10 + 5 = 16$和$1 + 15 + 15 = 31$。当$n = 7$时，得到$1 + 21 + 35 = 57$。
:::

::: hint exr:prf-segment-in-ray
在直线上放一把尺子，使$A$对齐0，$B$对齐$b > 0$，并找出每条射线上各点的数值。
:::

::: solution exr:prf-segment-in-ray
在直线$AB$上放一把尺子，使$A$对齐0，$B$对齐$b > 0$（公理2(c)）。由@prop:prf-between-numbers可知，线段$AB$就是数值在$[0, b]$中的点的集合。点$C$满足$B$位于$A$与$C$之间，当且仅当$c > b$，所以射线$AB$就是数值满足$\ge 0$的点的集合。点$C$满足$A$位于$B$与$C$之间，当且仅当$c < 0$，所以射线$BA$就是数值满足$\le b$的点的集合。同时在两条射线上的点，其数值满足$\ge 0$和$\le b$：这些点就是线段$AB$上的点。
:::

::: hint exr:prf-four-point-model
在(b)中，列出经过该点的直线。一条经过该点的直线，如果它的第二个点不在给定直线上，它就不与给定直线相交。
:::

::: solution exr:prf-four-point-model
每一对点确定一条直线，因此过两个不同的点有且仅有一条直线。每条直线有2个点。没有一条直线有3个点，所以$A$、$B$和$C$不在同一条直线上。

(b) 取一点，比如$A$，再取一条不经过它的直线，比如$\{B, C\}$。经过$A$的直线有$\{A, B\}$、$\{A, C\}$和$\{A, D\}$。前两条与$\{B, C\}$相交，而$\{A, D\}$不相交。所以恰好有一条经过$A$的直线不与给定直线相交。对任意选法都一样：给定直线包含其余三个点中的两个，而第三个点给出唯一一条不与它相交的直线。这个小世界甚至具有第三章平行公理的性质，虽然它只有4个点。公理2排除了它。
:::

::: hint exr:prf-bisector-unique
存在性：对数字$\frac{1}{2}\angle AOB$使用公理4(b)。唯一性：证明任何平分线都与$OA$构成角$\frac{1}{2}\angle AOB$。
:::

::: solution exr:prf-bisector-unique
存在一条平分线。由公理4(b)，存在射线$OD$，使$D$在$OA$含$B$的一侧，且$\angle AOD = \frac{1}{2}\angle AOB$。因为$\angle AOD < \angle AOB$，由已给的事实，点$D$在$\angle AOB$的内部。由公理4(c)，$\angle DOB = \angle AOB - \angle AOD = \frac{1}{2}\angle AOB = \angle AOD$。

平分线只有一条。设$OE$是一条平分线。则$E$在内部，所以由公理4(c)得$\angle AOE + \angle EOB = \angle AOB$；两部分相等，所以$\angle AOE = \frac{1}{2}\angle AOB$。又$E$位于$OA$含$B$的一侧。由公理4(b)的唯一性，射线$OE$与$OD$是同一条射线。
:::

::: hint exr:prf-pasch
$A$和$B$相对于$\ell$在哪里？再看$\ell$含$C$的那一侧。
:::

::: solution exr:prf-pasch
直线$\ell$与线段$AB$交于一点，这个点既不是$A$也不是$B$。如果$A$和$B$在$\ell$的同侧，那么由公理3(a)，$AB$不与$\ell$相交。所以$A$和$B$位于不同侧。点$C$不在$\ell$上，所以它在两侧之一。如果$C$在$A$含$C$的一侧，那么$B$在另一侧，由公理3(b)，线段$BC$与$\ell$相交。如果$C$在$B$含$A$的一侧，那么$C$在另一侧，由公理3(b)，线段$AC$与$\ell$相交。
:::
