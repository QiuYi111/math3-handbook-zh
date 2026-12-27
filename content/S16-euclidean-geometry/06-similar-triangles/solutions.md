---
title: 答案与解法
---

## 自我检测

::: answer chk:smr-intercept
1. 由@thm:smr-intercept，$AE / AC = AD / AB = 2/8$，所以$AE = 12 \cdot \tfrac{1}{4} = 3$，且$EC = 12 - 3 = 9$。
2. 由@cor:smr-intercept-third，$DE / BC = AD / AB = \tfrac{1}{4}$，所以$DE = 2.5$。
3. 这一步说明$\operatorname{area}(BDE) = \operatorname{area}(CDE)$。点$B$和点$C$在平行于$DE$的直线上，所以以$DE$为底的两个三角形等高。
4. 如果$AD : DB = \sqrt{2} : 1$，那么就没有哪一段能同时恰好量尽$AD$和$DB$若干次，因为若是那样，$AD / DB$就会是分数。所以无法把$AB$分成相等的几段。
:::

::: answer chk:smr-converse
1. 是的。$AD / AB = 4/10 = 0.4$，$AE / AC = 6/15 = 0.4$，所以由@thm:smr-intercept-converse，$DE$平行于$BC$。
2. $AE / 15 = 3 / 10$，所以 $AE = 4.5$。
3. 取$4 + 3 = 7$个等距的分点，把第7个分点与$B$相连，再过第4个分点作这条直线的平行线。它交$AB$于点$X$，且$AX : XB = 4 : 3$。
4. 最后一步，由$AE' / AC = AE / AC$推出$E' = E$。
:::

::: answer chk:smr-similar
1. $\angle Y = \angle Q$，且$YZ = 3 \cdot QR = 15$。
2. 第一个三角形的角是$40^\circ$、$75^\circ$和$180^\circ - 40^\circ - 75^\circ = 65^\circ$。第二个三角形的角是$75^\circ$、$65^\circ$和$40^\circ$。所以由@thm:smr-aa它们相似，角$40^\circ$的顶点对角$75^\circ$的顶点，角$65^\circ$的顶点也与之对应。
3. 两个等边三角形总是相似的：它们的角都是$60^\circ$，所以可以用AA。两个等腰三角形不一定相似：一个顶角（等边之间的夹角）可能是$20^\circ$，另一个可能是$100^\circ$。
4. ASA（@thm:cgr-asa），用于三角形$AB'C'$和$DEF$。
:::

::: answer chk:smr-sas-sss
1. 边长15、21、30是5、7、10的3倍，所以该三角形由@thm:smr-sss相似。对于10、14、21，比值分别是$10/5 = 2$、$14/7 = 2$和$21/10 = 2.1$，所以不相似。
2. 是的。相等的角在$B$和$E$处，夹这些角的边之比为$DE / AB = 6/4 = 1.5$和$EF / BC = 9/6 = 1.5$。由@thm:smr-sas，$\triangle ABC \sim \triangle DEF$。
3. 边长3、5和6、10的矩形相似：所有角都是直角，对应边之比为2。边长3、5和5、7的矩形不相似：$5/3 \ne 7/5$，另一种对应方式得到$5/5 \ne 7/3$。
4. SSS（@thm:cgr-sss），用于三角形$AB'C'$和$DEF$。
:::

::: answer chk:smr-uses
1. $H = \tfrac{2}{3.2} \cdot 40 = 25$ m.
2. $AT = \tfrac{30}{10} \cdot 8 = 24$ m.
3. $BD / DC = 5/7$，所以 $BD = \tfrac{5}{12} \cdot 9 = 3.75$。
4. 太阳的光线是平行的，地面是平的，木棍和金字塔都垂直于地面。
:::

::: answer chk:smr-area
1. 周长是 $3 \cdot 12 = 36$ 厘米，面积是 $3^2 \cdot 6 = 54\ \text{cm}^2$。
2. $k^2 = 50 / 8 = 6.25$，所以 $k = 2.5$。
3. $AD / AB = 1/3$，所以三角形$ADE$的面积是$\tfrac{1}{9}$的$ABC$，梯形$DBCE$的面积是$\tfrac{8}{9}$。
4. 图形将三角形分割成4个半大小的副本，得到$k = 2$。对于$k = 3$，可以分割成9个相同副本，但对于$k = \sqrt{2}$，不存在等大小的副本分割。@thm:smr-area-ratio的证明涵盖了每一个$k$。
:::

## 练习题

::: solution exr:smr-intercept-numbers
由@thm:smr-intercept，$AE / EC = AD / DB = 3/5$，得$EC = 4.5 \cdot \tfrac{5}{3} = 7.5$厘米，$AC = 4.5 + 7.5 = 12$厘米。由@cor:smr-intercept-third，$DE / BC = AD / AB = 3/8$，得$DE = 12 \cdot \tfrac{3}{8} = 4.5$厘米。
:::

::: solution exr:smr-converse-numbers
（a）$AD / DB = 6/4 = 1.5$和$AE / EC = 9/6 = 1.5$。比例相等，所以由@thm:smr-intercept-converse可知，$DE$平行于$BC$。

（b）$AD / AB = 5/8 = 0.625$和$AE / AC = 7/11 \approx 0.636$。比例不相等，所以$DE$不平行于$BC$；如果它们平行，@thm:smr-intercept会使它们相等。
:::

::: solution exr:smr-divide-board
（a）从$A$出发，在射线上标出7个等距的点，连接第7个点和$B$，再经过第2个点作一条平行线。各段长应为$\tfrac{2}{7} \cdot 11 \approx 3.14$厘米和$\tfrac{5}{7} \cdot 11 \approx 7.86$厘米。

（b）标出3个等距的点，连接第3个点和$B$，并经过第1个和第2个点作平行线。每段长$10 / 3 \approx 3.33$厘米。带毫米刻度的直尺无法精确量出这个长度，但可以用尺规作出。
:::

::: solution exr:smr-matching
(a) $\angle P = \angle X$, $\angle Q = \angle Y$, $\angle R = \angle Z$.

（b）$XY = 2.5 \cdot PQ = 10$，$YZ = 2.5 \cdot QR = 15$和$PR = XZ / 2.5 = 8$。
:::

::: solution exr:smr-which-test
（a）第三个角分别是$\angle C = 180^\circ - 35^\circ - 85^\circ = 60^\circ$和$\angle F = 180^\circ - 60^\circ - 35^\circ = 85^\circ$。所以两个三角形的角都是$35^\circ$、$60^\circ$和$85^\circ$，由AA可知$\triangle ABC \sim \triangle EDF$，对应关系为$A \to E$、$B \to F$、$C \to D$。

（b）按从小到大排列，边长分别是3、5、7和4.5、7.5、10.5，比值为$1.5$。所以这两个三角形由SSS知相似。对应关系是$AB = 3$对应$EF = 4.5$，$BC = 5$对应$FD = 7.5$，$CA = 7$对应$DE = 10.5$。顶点$B$是$AB$和$BC$的公共顶点，所以它对应$EF$和$FD$的公共顶点$F$。同样地，$A \to E$和$C \to D$：$\triangle ABC \sim \triangle EFD$。

（c）相等的角在$A$和$E$处。$A$处的两边是4和6，$E$处的两边是$ED = 8$和$EF = 12$，比为2。由SAS知$\triangle ABC \sim \triangle EDF$，对应关系为$A \to E$、$B \to D$、$C \to F$。
:::

::: solution exr:smr-shadow
旗杆和女孩都竖直站立，光线平行，所以由AA知两个三角形相似。高度为$\tfrac{1.5}{1.8} \cdot 9.6 = 8$米。
:::

::: solution exr:smr-area-numbers
（a）周长是 $3 \cdot 14 = 42$ 厘米，由 @prop:smr-lengths 得出，面积是 $9 \cdot 9 = 81\ \text{cm}^2$，由 @thm:smr-area-ratio 得出。

（b）$k^2 = 2$，所以 $k = \sqrt{2} \approx 1.41$。
:::

::: solution exr:smr-x-shape
角$\angle AOB$与角$\angle COD$是对顶角，所以相等（@thm:prf-vertical-angles）。角$\angle OAB$与角$\angle OCD$是平行线$AB$和$CD$被直线$AC$所截得的内错角，所以相等（@thm:pll-parallel-alternate）。由@thm:smr-aa知$\triangle OAB \sim \triangle OCD$，对应关系为$O \to O$、$A \to C$、$B \to D$。对应边成比例，得$OA / OC = OB / OD = AB / CD$。代入数值得$AB = 5 \cdot \tfrac{6}{4} = 7.5$。
:::

::: solution exr:smr-altitude-mean
三角形$ABC$中，$A$与$B$处的角之和为$90^\circ$（@cor:pll-angle-facts(a)）。在直角三角形$ACH$中，$C$处的角是$90^\circ - \angle A$，因此等于$\angle B$。三角形$ACH$和$CBH$在$H$与$\angle ACH = \angle CBH$处都有直角。由AA准则可知，$\triangle ACH \sim \triangle CBH$与$A \to C$相似，$C \to B$，$H \to H$。所以$AH / CH = CH / BH$，即$CH^2 = AH \cdot HB$。

由$AH = 4$和$HB = 9$：$CH^2 = 36$和$CH = 6$。由@ex:smr-altitude得$AC^2 = AH \cdot AB = 4 \cdot 13 = 52$和$BC^2 = BH \cdot AB = 9 \cdot 13 = 117$，所以$AC = 2\sqrt{13} \approx 7.21$和$BC = 3\sqrt{13} \approx 10.82$。
:::

::: solution exr:smr-bisector-numbers
由@thm:smr-angle-bisector，$BD / DC = AB / AC = 8/12 = 2/3$，故$BD = \tfrac{2}{5} \cdot 15 = 6$和$DC = 9$。对于从顶点$B$引出的角平分线，$AE / EC = BA / BC = 8/15$，故$AE = \tfrac{8}{23} \cdot 12 = \tfrac{96}{23} \approx 4.17$和$EC = \tfrac{15}{23} \cdot 12 = \tfrac{180}{23} \approx 7.83$。
:::

::: solution exr:smr-trapezoid
（a）如同@exr:smr-x-shape，$\triangle OAB \sim \triangle OCD$，相似比为$AB / CD = 3$，即$OAB$与$OCD$之比，所以$AO : OC = 3 : 1$。

（b）由@thm:smr-area-ratio，得$\operatorname{area}(AOB) : \operatorname{area}(COD) = 9 : 1$。

（c）$AOB$的面积是27。三角形$AOD$和$COD$的底边$AO$和$OC$都在直线$AC$上，并且有公共顶点$D$，所以由@lem:smr-same-height知$\operatorname{area}(AOD) = 3 \cdot \operatorname{area}(COD) = 9$。同样地，$\operatorname{area}(BOC) = 9$。梯形的面积是$27 + 9 + 9 + 3 = 48$。
:::

::: solution exr:smr-equivalence
（a）对应关系$A \to A$、$B \to B$、$C \to C$下，每个角都等于它自身，每个比都是1。

（b）把等式从右往左读，相等的角仍然相等。各边的比是$AB / DE = 1/k$、$BC / EF = 1/k$和$CA / FD = 1/k$。

（c）各个角：$\angle A = \angle D = \angle G$，同样地，在其他顶点处也是如此。各边的比值：$GH / AB = (GH / DE) \cdot (DE / AB) = m k$，另外两组对应边的比值也相同。
:::

::: solution exr:smr-find-error
角$A$在边$AB$和边$AC$之间，但$ABC$中给出的边是$AB$和$BC$。边$AB$和$BC$之间的角是角$B$。所以相等的角不在成比例的边之间，这是SSA，不是SAS（@pit:smr-ssa）。如果把$\angle A = \angle D$换成$\angle B = \angle E$，结论就正确了：这时由SAS得$\triangle ABC \sim \triangle DEF$。
:::

::: solution exr:smr-mirror
设$T$为树底，$P$为树顶，$M$为镜子，$L$为兰兰眼睛正下方的地面点，$E$为该点。光线$PM$和$ME$与地面成相等的角，所以$\angle PMT = \angle EML$。树和兰兰都竖直站立，所以$T$和$L$处是直角。由AA知$\triangle PTM \sim \triangle ELM$，且$PT / EL = TM / LM$。所以$PT = 1.5 \cdot \tfrac{12}{1.6} = 11.25$米。
:::

::: solution exr:smr-half-area
（a）三角形$ADE$与$ABC$相似，相似比为$k = AD / AB$，它的面积是$ABC$面积的$k^2$倍。由$k^2 = \tfrac{1}{4}$得$k = \tfrac{1}{2}$，所以$AD = 6$厘米：$D$是$AB$的中点。

（b）现在$k^2 = \tfrac{1}{2}$，所以$k = 1 / \sqrt{2}$，且$AD = 12 / \sqrt{2} = 6\sqrt{2} \approx 8.49$厘米，即约84.9毫米。
:::

::: solution exr:smr-midsegment
设$D$和$E$分别为$AB$和$AC$的中点。则$AD / AB = \tfrac{1}{2} = AE / AC$，所以由@thm:smr-intercept-converse知$DE$平行于$BC$。由@cor:smr-intercept-third得$DE / BC = AD / AB = \tfrac{1}{2}$，所以$DE = \tfrac{1}{2} BC$。
:::

::: hint exr:smr-medians
比较三角形$ABM$和$DEN$：$B$和$E$处的角有什么关系？这些角的两边有什么关系？
:::

::: solution exr:smr-medians
$B$与$E$处的角相等，$DE = k \cdot AB$，且$EN = \tfrac{1}{2} EF = \tfrac{1}{2} k \cdot BC = k \cdot BM$。由SAS（@thm:smr-sas），得$\triangle ABM \sim \triangle DEN$，比例为$k$，因此$DN = k \cdot AM$。

对于角平分线，设角$A$的平分线交$BC$于$P$，角$D$的平分线交$EF$于$Q$。则$\angle BAP = \tfrac{1}{2} \angle A = \tfrac{1}{2} \angle D = \angle EDQ$和$\angle B = \angle E$。由AA准则，$\triangle ABP \sim \triangle DEQ$，比例为$DE / AB = k$，所以$DQ = k \cdot AP$。
:::

::: hint exr:smr-bisector-converse
设角$A$的平分线交$BC$于$D'$。利用@thm:smr-angle-bisector和@lem:smr-one-point证明$D' = D$。
:::

::: solution exr:smr-bisector-converse
设角$A$的平分线交$BC$于$D'$。由@thm:smr-angle-bisector知$BD' / D'C = AB / AC = BD / DC$。称这个数为$r$。由$BD' / D'C = r$得$BD' / BC = BD' / (BD' + D'C) = r / (r + 1)$，同样地得$BD / BC = r / (r + 1)$。由@lem:smr-one-point知，线段$BC$上仅有唯一一点具有此比例，所以$D' = D$，因此$AD$是角平分线。
:::

::: hint exr:smr-square-in-triangle
设正方形的边长为$s$。正方形的上边在$A$处截出一个小三角形。它与$ABC$的比是多少？它的高是多少？
:::

::: solution exr:smr-square-in-triangle
设正方形为$PQRS$，$P$和$Q$在$BC$上，$S$在$AB$上，$R$在$AC$上，设$s$为其边长。边$SR$与$PQ$在正方形中相对，因此平行于$BC$。由@lem:smr-parallel-similar知，$\triangle ASR \sim \triangle ABC$的比为$SR / BC = s / a$。$ASR$从$A$出发的高度等于$ABC$的高度减去平行线$SR$与$BC$之间的距离，即$h - s$。由@prop:smr-lengths得$(h - s) / h = s / a$。于是$ah - as = hs$，且$s = ah / (a + h)$。对于$a = h$，其边长为$s = a/2$。
:::

::: hint exr:smr-poles
设两根绳子在$X$处相交，设$Y$为$X$正下方的地面点。在两个以一根绳子和地面为边的三角形中，各用一次@cor:smr-intercept-third，再把两个等式相加。
:::

::: solution exr:smr-poles
设第一根杆为$AB$，其底端为$B$，第二根杆为$CD$，其底端为$D$。绳索$AD$和$CB$相交于$X$，$Y$是点$X$到地面的垂线的垂足，高度为$y = XY$。线段$AB$、$XY$和$CD$都垂直于地面，因此它们互相平行（@thm:pll-alternate-parallel）。在三角形$DBA$中，线段$XY$平行于$AB$，所以由@cor:smr-intercept-third得$y / a = DY / DB$。在三角形$BDC$中，线段$XY$平行于$CD$，所以$y / b = BY / BD$。相加得$y / a + y / b = (DY + BY) / BD = 1$。因此$y = ab / (a + b)$。当$a = 3$米且$b = 6$米时，$y = 18 / 9 = 2$米。
:::

::: hint exr:smr-external-bisector
给三角形命名，使得$AB > AC$。过$C$作$AD$的平行线，交$AB$于点$E$。证明$AE = AC$，再在三角形$BAD$中应用@thm:smr-intercept。若$AB = AC$，比较外角平分线与直线$BC$。
:::

::: hint exr:smr-golden
(a) 求所有角：三角形$BCD$的角是$36^\circ$、$72^\circ$和$72^\circ$。(b) 写出$DC = 1 - x$，并使用@def:smr-similar的比。(c) 在正五边形中，一条边和从对角顶点引出的两条对角线构成一个角为$36^\circ$、$72^\circ$和$72^\circ$的三角形。
:::
