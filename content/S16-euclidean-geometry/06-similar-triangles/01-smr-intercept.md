---
title: 截距定理
---

画一个三角形$ABC$，再画一条与$BC$平行的直线，这条直线与边$AB$相交于点$D$，与边$AC$相交于点$E$（@fig:smr-intercept(a)）。量出这四段。你会发现$AD : DB$和$AE : EC$相等，误差不超过尺子的刻度误差。本节来证明这一点。

::: figure fig:smr-intercept {fig=s16-smr-intercept width=0.79}
(a) 直线$DE$平行于$BC$。(b) 三角形$BDE$和$CDE$有同一条底边$DE$，而$B$和$C$在与底边平行的直线上，所以它们的面积相等。
:::

## 用分数情形做的第一个证明

假设$AD : DB = 2 : 3$。把$AB$分成5等份，使$D$在第二份的末端，再过每个分点画一条平行于$BC$的直线。由等截距定理（@thm:pgm-equal-intercepts），这些平行线也把$AC$分成5等份。过$D$的平行线就是直线$DE$，因为过$D$只有一条直线平行于$BC$（@def:pll-axiom-parallel）。所以$E$是$AC$上第二份的末端，且$AE : EC = 2 : 3$。

对任意非负整数$m$和$n$，当$AD : DB = m : n$时，同样的论证也成立：把$AB$分成$m + n$等份。但比值$AD : DB$不一定是分数。如果$AD$是正方形的对角线，$DB$是它的边长，那么$AD : DB = \sqrt{2} : 1$，而$\sqrt{2}$不是分数。这时，不可能有一段同时整分量取$AD$和$DB$，这个论证就没有可用的分点。我们需要一个对所有比值都成立的证明。欧几里得用面积给出了这样的证明。

## 三角形的面积

我们用 $\operatorname{area}(ABC)$ 表示三角形 $ABC$ 的面积。根据 S7 第七章，我们使用两个关于面积的事实：三角形的面积等于其底边乘以高再除以二，以及一个图形被分成两部分时，其面积等于这两部分面积之和。第10章将第二个事实作为面积的公理，并从公理中证明了第一个事实。但该证明不依赖本章内容，因此在此处我们可以直接使用这个公式，无需附加说明。

第一个推论比较两个高相等的三角形。

::: lemma lem:smr-same-height (高相同的三角形)
如果三角形$PQR$和$PQ'R'$的底边$QR$和$Q'R'$在一条直线$\ell$上，且$P$不在$\ell$上，则
$$ \frac{\operatorname{area}(PQR)}{\operatorname{area}(PQ'R')} = \frac{QR}{Q'R'} . $$
:::

::: proof
设$h$为$P$到$\ell$的距离。这是两个三角形共同的高，所以$\operatorname{area}(PQR) = \tfrac{1}{2} \cdot QR \cdot h$，$\operatorname{area}(PQ'R') = \tfrac{1}{2} \cdot Q'R' \cdot h$。用第一个等式除以第二个等式，因子$\tfrac{1}{2} h$就约去了。
:::

第二个结论是S7用三个倾斜的三角形展示的：以同一底边为底、顶点位于平行于底边的直线上的三角形，面积相等。因为从顶点向底边作的两条垂线以及这两条平行线构成一个矩形，而矩形的对边相等（@thm:pgm-properties）。

## 定理

::: theorem thm:smr-intercept (截距定理)
设$ABC$是三角形，$D$是边$AB$上的点，$E$是边$AC$上的点，且都不是顶点。如果$DE$平行于$BC$，那么
$$ \frac{AD}{AB} = \frac{AE}{AC} \quad \text{and} \quad \frac{AD}{DB} = \frac{AE}{EC} . $$
:::

::: proof
看三角形$ADE$和$ABE$。它们的底$AD$和$AB$都在直线$AB$上，且有公共顶点$E$，所以由@lem:smr-same-height得
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} . $$
同理，三角形$ADE$和$ACD$的底$AE$和$AC$都在直线$AC$上，且有公共顶点$D$，所以
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ACD)} = \frac{AE}{AC} . $$
下面证明两个分母相等。线段$DE$把三角形$ABE$分成三角形$ADE$和$BDE$，又把三角形$ACD$分成三角形$ADE$和$CDE$。在@fig:smr-intercept(b)中，三角形$BDE$和$CDE$有同一条底$DE$，而它们的顶点$B$和$C$在直线$BC$上，这条直线平行于$DE$。所以它们的高相等，面积也相等。于是
$$ \operatorname{area}(ABE) = \operatorname{area}(ADE) + \operatorname{area}(BDE) = \operatorname{area}(ADE) + \operatorname{area}(CDE) = \operatorname{area}(ACD) . $$
这两个分数的分子相同，分母也相同，所以$AD / AB = AE / AC$。

对于第二个方程，写出$AB = AD + DB$和$AC = AE + EC$；这利用了$D$在$A$与$B$之间，且$E$在$A$与$C$之间。对第一个方程取倒数：$(AD + DB)/AD = (AE + EC)/AE$，即$1 + DB/AD = 1 + EC/AE$。减去1，再取倒数一次。
:::

这个证明并不需要判断比值是不是分数。面积是数，我们只是用一个数除以另一个数。

::: remark rem:smr-not-fractions (并非分数的比值)
为什么我们要关心像$\sqrt{2}$这样的比值，而没有尺子能分辨$\sqrt{2}$和$1.4142$呢？因为这条定理说的是所有三角形，证明必须涵盖所有三角形。第一个证明涵盖比值是分数的情况。可以用夹逼法把它补完。如果$AD : DB$介于两个分数之间，那么$AE : EC$也介于同样这两个分数之间。当这两个分数越来越接近时，这两个比值必定相等。古希腊数学家欧多克索斯把这个想法精确化了，它就是欧几里得《几何原本》第五卷（@joyce1996v）中的理论。用面积的证明把夹逼法隐藏在面积公式里。对于边长不是单位长度的分数倍的三角形，公式$\tfrac{1}{2} \cdot \text{base} \cdot \text{height}$本身就需要实数，第10章从面积公理出发证明了它。
:::

## 第三边

该定理涉及平行线所截得的两边。平行线$DE$本身与第三边成相同的比例。

::: corollary cor:smr-intercept-third (第三边)
由此也得到@thm:smr-intercept中的比例关系
$$ \frac{DE}{BC} = \frac{AD}{AB} . $$
:::

::: proof
过点$E$作一条平行于$AB$的直线，交$BC$于点$F$（@fig:smr-third-ratio）。四边形$BDEF$的两组对边都平行，所以它是平行四边形，由@thm:pgm-properties得$BF = DE$。在三角形$CAB$中，$EF$平行于边$AB$，所以由@thm:smr-intercept得$CE / CA = CF / CB$，其中$C$是公共角。两边同时用1减去：$(CA - CE)/CA = (CB - CF)/CB$，即$AE / AC = BF / BC$。又由@thm:smr-intercept得$AE / AC = AD / AB$，且$BF = DE$，所以$DE / BC = AD / AB$。
:::

::: figure fig:smr-third-ratio {fig=s16-smr-third-ratio width=0.49}
直线$EF$平行于$AB$。那么$BDEF$是平行四边形，且$BF = DE$。
:::

::: example ex:smr-intercept-lengths
在@fig:smr-intercept(a)中，令$AD = 4$厘米，$DB = 6$厘米，$AE = 5$厘米，$BC = 15$厘米。由@thm:smr-intercept，$AE / EC = AD / DB = 4/6$，得$EC = 5 \cdot 6 / 4 = 7.5$厘米。由@cor:smr-intercept-third，$DE / 15 = AD / AB = 4 / 10$，得$DE = 6$厘米。
:::

::: example ex:smr-intercept-equation
在三角形$ABC$中，$DE$平行于$BC$，各线段长（单位：厘米）为$AD = x$、$DB = 3$、$AE = x + 2$、$EC = 5$。于是$x / 3 = (x + 2)/5$，所以$5x = 3x + 6$，$x = 3$。检验：$AD : DB = 3 : 3$，$AE : EC = 5 : 5$，都等于$1 : 1$。事实上，$D$和$E$是中点，$DE$是第5章中的中位线。
:::

::: pitfall pit:smr-wrong-ratio (第三边的比例错误)
设$AD = 4$、$DB = 6$、$BC = 15$，常见错误是写成$DE / BC = AD / DB$，从而得到$DE = 10$。第三边与整条边对应：$DE / BC = AD / AB = 4 / 10$，所以$DE = 6$。$AD$和$DB$这两段只与$AE$和$EC$这两段成比例。快速检验：$DE$必须比$BC$短，因为小三角形在大三角形里面。
:::

当平行线在$B$和$C$的外侧截直线$AB$和$AC$时，定理也成立。此时$BC$平行于三角形$ADE$的边$DE$，我们对这个三角形应用定理。@exr:smr-x-shape处理的是平行线在$A$另一侧的情况。

::: check chk:smr-intercept
1. 在三角形$ABC$中，$DE$平行于$BC$，点$D$在$AB$上，点$E$在$AC$上。若$AD = 2$、$AB = 8$及$AC = 12$，求$AE$和$EC$。
2. 在同一个三角形中，若$BC = 10$，求$DE$。
3. 证明@thm:smr-intercept的过程中，哪一步用了$DE$平行于$BC$？
4. 为什么在$AD : DB = \sqrt{2} : 1$时，把$AB$分成相等的几段不能证明定理？
:::
