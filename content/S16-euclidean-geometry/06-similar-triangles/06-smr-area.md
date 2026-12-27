---
title: 长度之比与面积之比
---

一张照片的宽度和高度都扩大到原来的两倍，就需要四倍的纸张。本节证明了相似三角形也遵循相同的规则：长度按比例$k$变化，面积按比例$k^2$变化。

## 高度与周长

相似三角形的边长成$k$比例。属于这些三角形的其他长度也遵循边长的比例。

::: proposition prop:smr-lengths (对应的长度)
若$\triangle ABC \sim \triangle DEF$，相似比为$k$，即$DEF$与$ABC$之比，则：

（a）$DEF$中从$D$引出的高是$ABC$中从$A$引出的高的$k$倍；

（b）$DEF$的周长是$ABC$的周长的$k$倍。
:::

::: proof
（a）设$H$为从$A$向直线$BC$作的高垂足，$H'$为从$D$向直线$EF$作的高垂足。若$H = B$，则角$B$是直角，角$E$也是直角，且$H' = E$；此时两条高是$AB$和$DE$，并且$DE = k \cdot AB$。否则，三角形$ABH$和$DEH'$分别在$H$和$H'$处有直角。它们在$B$和$E$处的角相等：当$H$和$H'$在射线$BC$和$EF$上时，这两个角分别是三角形的角$B$和$E$；当角$B$和$E$为钝角时，这两个角是它们的补角。由@thm:smr-aa得$\triangle ABH \sim \triangle DEH'$，所以$DH' / AH = DE / AB = k$。

（b）$DEF$的周长是$DE + EF + FD = k \cdot AB + k \cdot BC + k \cdot CA = k (AB + BC + CA)$。
:::

对三角形的中线和高平分线也成立（@exr:smr-medians）：三角形确定的每条长度都按因子$k$变化。

## 面积

::: theorem thm:smr-area-ratio (相似三角形的面积)
若$\triangle ABC \sim \triangle DEF$，相似比为$k$，即$DEF$与$ABC$之比，则
$$ \frac{\operatorname{area}(DEF)}{\operatorname{area}(ABC)} = k^2 . $$
:::

::: proof
设$h$为$ABC$中从$A$引出的高。由@prop:smr-lengths可知，$DEF$中从$D$引出的高是$kh$，且$EF = k \cdot BC$。用面积公式，
$$ \operatorname{area}(DEF) = \tfrac{1}{2} \cdot EF \cdot kh = \tfrac{1}{2} \cdot k \cdot BC \cdot kh = k^2 \cdot \tfrac{1}{2} \cdot BC \cdot h = k^2 \operatorname{area}(ABC) . $$
:::

@fig:smr-area(a) 展示了没有公式时$k = 2$的情况。三角形的三条中位线长度等于各自平行边的一半（中点定理，@thm:pgm-midpoint）。所以，它们把三角形分成4个三角形，每个三角形的边都是大三角形对应边的一半。这4个三角形根据SSS准则全等，所以大三角形的面积是每个小三角形面积的4倍。

::: figure fig:smr-area {fig=s16-smr-area width=0.75}
(a) 三条中位线把一个三角形分成4个三角形，每个都与大三角形相似，相似比为$\tfrac{1}{2}$。(b) 两个相似三角形：底和高都扩大到原来的$k$倍。
:::

::: example ex:smr-map
在一张比例为$1 : 50\,000$的地图上，一块三角形田地的面积为$2\ \text{cm}^2$。实际田地与地图的面积比是$k = 50\,000$，所以实际面积是$50\,000^2 \cdot 2\ \text{cm}^2 = 5 \cdot 10^9\ \text{cm}^2$。1平方米等于$10^4\ \text{cm}^2$，因此这是$500\,000\ \text{m}^2$，即50公顷。更快的算法：地图上1厘米代表500米，所以地图上的$1\ \text{cm}^2$对应实际的$500 \cdot 500 = 250\,000\ \text{m}^2$，而$2\ \text{cm}^2$是$500\,000\ \text{m}^2$。
:::

::: example ex:smr-half-area
一条平行于$BC$的直线把三角形$ABC$分成三角形$ADE$和一个面积相等的梯形。$D$在哪里？三角形$ADE$与三角形$ABC$相似（@lem:smr-parallel-similar），面积是它的一半，所以$k^2 = \tfrac{1}{2}$和$k = AD / AB = 1/\sqrt{2} \approx 0.707$。若$AB = 10$厘米，则$AD \approx 7.07$厘米。这里比例$AD : AB$不是分数，属于@rem:smr-not-fractions的情况，截线定理仍然适用。
:::

::: pitfall pit:smr-area-not-k (面积不会随k而改变。)
边长是原来两倍的三角形，面积不是原来的两倍。底和高都变为原来的两倍，所以面积变为$2 \cdot 2 = 4$倍。反过来，面积是原来两倍的三角形，边长是原来的$\sqrt{2} \approx 1.41$倍，而不是两倍。
:::

::: remark rem:smr-polygons-area (其他相似图形)
每个多边形都可以从同一个顶点引对角线，分割成三角形。如果两个多边形相似，相似比为$k$，那么对应的三角形也相似，相似比也是$k$。所以每个三角形的面积都变为原来的$k^2$倍，总面积也一样。对于立体图形，同样的想法给出$k^3$：棱长为原来两倍的立方体，由$2^3 = 8$个与原立方体一样大的立方体组成。
:::

::: check chk:smr-area
1. 两个相似三角形的相似比为3。较小的三角形周长为12厘米，面积为$6\ \text{cm}^2$。求较大三角形的周长和面积。
2. 两个相似三角形的面积分别是$8\ \text{cm}^2$和$50\ \text{cm}^2$。它们的边长比是多少？
3. 在@fig:smr-intercept(a)中，$AD : DB = 1 : 2$。三角形$ADE$的面积占图形$ABC$面积的几分之几？梯形$DBCE$呢？
4. 为什么@fig:smr-area(a) 只能证明$k = 2$这一情况？
:::
