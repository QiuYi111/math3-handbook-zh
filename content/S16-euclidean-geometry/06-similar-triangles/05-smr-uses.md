---
title: 利用相似三角形测量
---

相似三角形测量的是我们无法直接用卷尺触及的长度：树的高度、河流的宽度、船只的距离。在每种情况下，我们都找到一个可以测量的小三角形和一个角度相同的大型三角形。

## 利用影子测高度

回到泰勒斯和@fig:smr-opening。关于现实世界，我们假设三件事：太阳光线平行，地面是平的，金字塔和竹竿都竖直地立在地面上。那么两个三角形在地面处都有一个直角。金字塔顶端处的光线与竹竿顶端处的光线平行，地面同时与这两条光线相交，所以它们与地面的同位角相等（@thm:pll-parallel-alternate）。由@thm:smr-aa可知，这两个三角形相似，对应边给出
$$ \frac{H}{L} = \frac{h}{\ell} , \qquad H = \frac{h}{\ell} \cdot L . $$

::: example ex:smr-tree
一把米尺的影长是1.25米。同时，一棵树的影长是14米。它的高度是$H = \tfrac{1}{1.25} \cdot 14 = 11.2$米。
:::

::: example ex:smr-pyramid
大金字塔的底面是边长约230米的正方形。假设一根1米长的竿子投下1.5米长的影子。同一时刻，金字塔的影子越过底面一边的中点，向背离太阳的方向延伸104米。公式中的影子长度$L$从高的垂足，即底面中心量起，所以$L = 115 + 104 = 219$米。于是$H = \tfrac{1}{1.5} \cdot 219 = 146$米，接近历史学家给出的金字塔刚建成时的高度。
:::

金字塔的例子说明了对应的重要性：我们看到的影子从底面边缘开始，但三角形的边从高的垂足开始。

## 一条河的宽度

你站在河岸上，想测量从你这一岸的木桩$A$到正对岸的树$T$的宽度。图@fig:smr-river给出一种方法，只需卷尺和作出直角的方法。

::: figure fig:smr-river {fig=s16-smr-river width=0.68}
木桩$A$与树$T$相对。你沿着河岸从$A$走到$B$，再走到$C$，然后垂直离开河流，一直走到$D$、$B$和$T$在同一直线上。三角形$TAB$和$DCB$相似。
:::

1. 从$A$出发，沿与$AT$成直角的方向沿河岸走到$B$，在那里插一根木桩，再继续走到$C$。
2. 在$C$处，转个直角并离开河流，一直走到木桩$B$挡住树为止。把这个点记作$D$。
3. 测量$AB$、$BC$和$CD$。

三角形$TAB$和$DCB$分别在$A$和$C$处有直角，$B$处的角是对顶角，所以相等（@thm:prf-vertical-angles）。由@thm:smr-aa可知$\triangle TAB \sim \triangle DCB$，并且
$$ \frac{AT}{CD} = \frac{AB}{CB} , \qquad AT = \frac{AB}{CB} \cdot CD . $$

::: example ex:smr-river-numbers
已知$AB = 24$米、$BC = 12$米和$CD = 11$米，河的宽度是$AT = \tfrac{24}{12} \cdot 11 = 22$米。如果你从$B$处向前走到某个点，使这段距离等于$A$到$B$的距离，即$BC = AB$，那么两个三角形全等，且$AT = CD$：你在陆地上测出了河的宽度。
:::

## 角平分线定理

三角形一个角的平分线交对边于一点。截得的两段与夹这个角的两边成比例。

::: theorem thm:smr-angle-bisector (角平分线定理)
在三角形$ABC$中，角$A$的平分线交$BC$于$D$。则
$$ \frac{BD}{DC} = \frac{AB}{AC} . $$
:::

::: proof
过$C$作$AD$的平行线（@fig:smr-bisector）。这条直线与直线$BA$相交：如果它不相交，那么$AB$和$AD$就是过$A$的两条与它平行的直线，这违反平行公理（@def:pll-axiom-parallel）。设交点为$E$。点$A$在$B$和$E$之间。事实上，直线$CE$与直线$AD$不相交，因此它的所有点，包括$E$，都在直线$AD$的与$C$同一侧。点$B$在另一侧，因为线段$BC$与直线$AD$相交于$D$。所以线段$BE$与直线$AD$相交（@def:prf-axiom-plane），而直线$BE$与$AD$唯一的公共点是$A$。

角$\angle AEC$和$\angle BAD$是平行线$EC$和$AD$被直线$BE$截得的同位角，所以相等。角$\angle ACE$和$\angle DAC$是同一组平行线被$AC$截得的内错角，所以也相等（@thm:pll-parallel-alternate）。由$\angle BAD = \angle DAC$得$\angle AEC = \angle ACE$。有两个角相等的三角形，等角所对的边相等（@thm:iso-converse），所以$AE = AC$。

在三角形$BEC$中，线段$AD$平行于边$EC$，$A$在$BE$上，$D$在$BC$上。由@thm:smr-intercept得$BD / DC = BA / AE$；再由$AE = AC$得$BD / DC = AB / AC$。
:::

::: figure fig:smr-bisector {fig=s16-smr-bisector width=0.57}
$AD$平分角$A$，$CE$平行于$AD$，$E$在直线$BA$上，位于$A$之外。三角形$ACE$是等腰三角形，$AE = AC$。
:::

$B$、$A$和$E$的顺序很重要：截线定理需要$A$在三角形$BEC$的边$BE$上。@exr:smr-bisector-converse要求的是该定理的逆命题，@exr:smr-external-bisector要求的是三角形外角的平分线。

::: example ex:smr-bisector-numbers
在三角形中，已知$AB = 6$、$AC = 9$和$BC = 10$，从$A$引出的平分线把$BC$分成$6 : 9 = 2 : 3$。所以$BD = \tfrac{2}{5} \cdot 10 = 4$和$DC = 6$。较长的一段$DC$挨着较长的边$AC$。
:::

::: check chk:smr-uses
1. 一根2米高的柱子投下3.2米长的影子。同一时刻，一座楼投下40米长的影子。这座楼有多高？
2. 在@fig:smr-river中，$AB = 30$米，$BC = 10$米，$CD = 8$米。这条河有多宽？
3. 在三角形中，已知$AB = 5$、$AC = 7$和$BC = 9$，从$A$引出的平分线交$BC$于$D$。求$BD$。
4. 影子法假定了现实世界中的哪三个事实？
:::
