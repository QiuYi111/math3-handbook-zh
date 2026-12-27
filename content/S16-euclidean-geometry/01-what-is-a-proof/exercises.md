---
title: 练习
---

::: exercise exr:prf-name-reason {level=1}
对下列每个命题，说明它是本章的公理、定义还是定理，并写出它的名称。

两条不同的直线至多有一个公共点。

对于两个不同的点，有且只有一条直线经过这两点。

（c）当三个点互不相同且共线，并且$AB + BC = AC$成立时，$B$位于$A$与$C$之间。

( d ) 若$OA$和$OB$是反向射线，且$C$不在直线$AB$上，则$\angle AOC + \angle COB = 180^\circ$。

每条线段都有且仅有一个中点。
:::

::: exercise exr:prf-six-points-lines {level=1}
给出六个点，其中没有三点共线。有多少条直线经过其中两点？你用了哪条公理？如果这六个点中有三点共线，其他三点不共线，结果有什么变化？
:::

::: exercise exr:prf-ruler-numbers {level=1}
在一条直线上的一把尺子上，点$P$、$Q$和$R$对应的数值分别是$-4$、$3$和$1$。

（a）求$PQ$、$QR$和$PR$。

哪个点位于另外两个点之间？用“在……之间”的定义检验一下。

（c）求$PQ$的中点的数值。
:::

::: exercise exr:prf-three-lines {level=1}
在@fig:prf-three-lines中，直线$AD$、$BE$和$CF$经过$O$，且$\angle AOB = 40^\circ$与$\angle BOC = 75^\circ$。求$\angle COD$、$\angle DOE$、$\angle EOF$和$\angle FOA$，并为每一项给出理由。
:::

::: figure fig:prf-three-lines {fig=s16-prf-three-lines width=0.45}
三条过$O$的直线，对应@exr:prf-three-lines。
:::

::: exercise exr:prf-linear-pair-x {level=1}
角$\angle AOC = (4x - 12)^\circ$和角$\angle COB = (x + 7)^\circ$组成平角。求$x$和这两个角。
:::

::: exercise exr:prf-converses {level=1}
写出每个命题的逆命题，并说明该命题与其逆命题是否为真。对每一个为假的命题，给出一个反例。

如果一个三角形是等边三角形，那么它是等腰三角形。

如果两个角是直角，那么它们相等。

如果一个数能被6整除，那么它也能被3整除。

（d）如果$M$是$AB$的中点，那么$M$在$A$与$B$之间。
:::

::: exercise exr:prf-definitions {level=1}
每个定义有什么错误？写出一个更好的定义。

(a) 矩形是一个有四个直角的图形。

（b）平行线是指在图中不相交的直线。

（c）线段$AB$的中点是一个点$M$，具有$AM = MB$。
:::

::: exercise exr:prf-vertical-x {level=2}
两条直线相交于$O$。两个对顶角分别是$(5x - 20)^\circ$和$(3x + 30)^\circ$。求$O$处的四个角。
:::

::: exercise exr:prf-midpoint-formula {level=2}
在尺子上，$A$的数值是$a$，$B$的数值是$b$，且$a < b$。证明$AB$的中点的数值是$\frac{a + b}{2}$。
:::

::: exercise exr:prf-collinear-test {level=2}
（a）$AB = 3$、$BC = 5$和$AC = 7$。证明$A$、$B$和$C$不共线。

（b）$PQ = 2$、$QR = 6$和$PR = 8$，这三个点共线。哪个点位于另外两个点之间？
:::

::: exercise exr:prf-right-angle-four {level=2}
两条直线$AB$和$CD$相交于$O$，其中$O$在$A$和$B$之间，也在$C$和$D$之间，并且$\angle AOC = 90^\circ$。用两栏证明法证明$O$处其余三个角都是直角。
:::

::: exercise exr:prf-bisectors-perpendicular {level=2}
角$\angle AOC$和角$\angle COB$组成平角。射线$OP$在角$\angle AOC$的内部，且$\angle AOP = \angle POC$；射线$OQ$在角$\angle COB$的内部，且$\angle COQ = \angle QOB$。假设$C$在角$\angle POQ$的内部。证明$\angle POQ = 90^\circ$。
:::

::: exercise exr:prf-find-error {level=2}
找出这个证明中的错误步骤，并说明是什么类型的错误。

“定理：如果$M$是$AB$的中点，$N$是$AM$的中点，那么$AN = \frac{1}{4}AB$。

证明。1. $AN = \frac{1}{4}AB$，因为$N$是中点。2. $AM = \frac{1}{2}AB$，因为$M$是中点。3. $AN = \frac{1}{2}AM$，因为$N$是$AM$的中点。4. 由2和3得$AN = \frac{1}{2} \cdot \frac{1}{2}AB = \frac{1}{4}AB$，这与1一致。”
:::

::: exercise exr:prf-pattern-fails {level=2}
这些数$2^2 - 1 = 3$、$2^3 - 1 = 7$、$2^5 - 1 = 31$和$2^7 - 1 = 127$都是质数。这里2、3、5和7是前四个质数。对于每一个质数$p$，$2^p - 1$都是质数吗？用$23 \cdot 89$检验$p = 11$。
:::

::: exercise exr:prf-sides-same-opposite {level=2}
$A$和$B$位于直线$\ell$的同一侧，$B$和$C$位于不同侧。证明$A$和$C$位于$\ell$的两侧，且线段$AC$与$\ell$相交。
:::

::: exercise exr:prf-regions-formula {level=3}
在圆上标出$n$个点，使得任意三条连线都不经过同一个点，再把每一对点连接起来。证明区域的数量是
$$ 1 + \binom{n}{2} + \binom{n}{4}, $$
其中$\binom{n}{2} = \frac{n(n - 1)}{2}$是线条的数量，$\binom{n}{4}$是从中选择4个点的方法数。检查公式$n = 1$至$6$，并找出$n = 7$的数值。
:::

::: exercise exr:prf-segment-in-ray {level=3}
设$A$和$B$是不同的点。证明线段$AB$是同时位于射线$AB$和射线$BA$上的所有点的集合。
:::

::: exercise exr:prf-four-point-model {level=3}
一个小型的“几何”有4个点$A$、$B$、$C$、$D$和6条直线：每两个点构成一条直线，例如$\{A, B\}$。

（a）验证公理1的三个部分。

（b）取一个点和一条不经过这个点的直线。有多少条过这个点的直线，与这条直线不相交？任意取一个点和一条这样的直线，答案都一样吗？
:::

::: exercise exr:prf-bisector-unique {level=3}
$\angle AOB$的角平分线是一条射线$OD$，满足$D$在$\angle AOB$内部且$\angle AOD = \angle DOB$。证明每个角都恰有一条角平分线。你可以不加证明地使用以下事实：在直线$OA$与$B$同侧、满足$\angle AOD < \angle AOB$的点$D$位于$\angle AOB$内部。
:::

::: exercise exr:prf-pasch {level=4 source=hilbert1902}
设$ABC$是一个三角形，设$\ell$是一条直线，它不经过点$A$、$B$、$C$中的任何一个。证明：若$\ell$与边$AB$相交，则$\ell$与边$AC$或边$BC$相交。这是希尔伯特体系中的帕施公理；在这里，它是一个定理。
:::

## 讨论一下

1. 朋友说：“我画了十次，每次都成功了，所以它是对的。” 你会怎么回答？有没有一种情况，画十次就能证明某件事？
2. 向别人解释命题、它的逆命题和它的逆否命题有什么不同，并举一个生活中的例子，比如“如果下雨，街道就是湿的”。
3. 项目：在另一本书中找到一个几何定理，列出其证明所使用的每一个公理和定理。从该定理回溯到公理的链条有多长？
