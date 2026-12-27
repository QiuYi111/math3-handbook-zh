---
title: 答案与解法
---

## 自我检测

::: answer chk:cns-rules
1. 这里$|r - s| = 3$且$r + s = 11$。对于$d = 2$，两圆没有公共点，因为$2 < 3$：小圆在大圆内部。对于$d = 12$，也没有公共点，因为$12 > 11$。对于$d = 5$，有两个公共点，由@prop:cns-two-circles可知。
2. 同侧的两个公共点$P$和$Q$由SSS得全等三角形$ABP$和$ABQ$。于是同侧有$\angle BAP = \angle BAQ$，所以射线$AP$和$AQ$重合，由$AP = AQ$得$P = Q$。
3. 不能：$3 + 4 = 7 < 8$。能：$5 + 5 = 10 > 9$，且9是最长边。
:::

::: answer chk:cns-basic
1. 由SSS（@thm:cgr-sss）得三角形$BPQ$与$EXY$。
2. 用3厘米不行：此时$d = 6 = r + s$，两圆只在中点相切，画不出直线。用4厘米可以：$0 < 6 < 8$。
3. 截线$m$与两条直线都成直角，所以内错角相等，由@thm:pll-alternate-parallel得$n \parallel \ell$。平行公设规定过$P$的平行线只有一条。
:::

::: answer chk:cns-triangles-tangents
1. 两角之和为$185^\circ \ge 180^\circ$。两条射线在画出的这一侧不相交，由内角和可知不能构成三角形。
2. 一个。以$B$为圆心、10为半径的圆与直线$AF$交于$A$本身和另一点$C$，且$AC = 2 \cdot 5\sqrt3 = 10\sqrt3$。只有$C$能构成三角形，它是等腰三角形。
3. $\sqrt{13^2 - 5^2} = 12$厘米。
:::

::: answer chk:cns-lengths
1. 用@prop:cns-divide把单位三等分，取其中两份；或者用@prop:cns-fourth，取$a = 3$、$b = 2$、$c = 1$。
2. $HC = \sqrt{9 \cdot 1} = 3$.
3. 能：$2 = 1 + 1$，于是$\sqrt2$，再$1 + \sqrt2$，最后由@thm:cns-field开平方。不能：如果能得到$\sqrt\pi$，就能得到$\pi = \sqrt\pi \cdot \sqrt\pi$，于是$\pi$是整系数多项式的根，这与@thm:cns-lindemann矛盾。
:::

::: answer chk:cns-impossible
1. 边长为$3\sqrt[3]{2}$，因为$(3\sqrt[3]{2})^3 = 2 \cdot 27$。
2. 是。它的三分之一是$15^\circ$，即$30^\circ$的一半；而$30^\circ$是等边三角形一个角的一半。
3. 正十二边形（$12 = 4 \cdot 3$）、正二十边形（$20 = 4 \cdot 5$）和正五十一边形（$51 = 3 \cdot 17$）能作出。正十四边形不能：$14 = 2 \cdot 7$，而7不是$2^{2^k} + 1$的形式。
:::

## 习题解答

::: solution exr:cns-which-meet
根据@prop:cns-two-circles和@exr:cns-touching。(a) $2 < 7 < 8$：两个交点。(b) $9 > 8$：没有交点。(c) $1 < 2$：没有交点，小圆在大圆内部。(d) $d = 2 = |r - s|$：一个交点，两圆在此相切。(e) $0 < 0.5 < 8$：两个交点。
:::

::: solution exr:cns-words
(a) 错误。半径为$r$的两个圆，当圆心相距$d$时，仅在满足$d \le 2r$的情况下相交。

(b) 正确。半径$r > \frac12 AB$时，公理8的条件$0 < AB < 2r$成立，@prop:cns-perp-bisector的证明成立。

(c) 正确，由@prop:cns-angle-bisector可知。

(d) 错误。有些角可以三等分，例如$90^\circ$。但不存在对每个角都适用的作图方法。

(e) 正确。分数$\frac{m}{n}$是两个单位分数之和的商，所以它可以由@thm:cns-field作出。

(f) 错误。直尺和圆规不能精确作出$\sqrt[3]{2}$。其他工具可以：带刻度的直尺，或梅纳赫缪斯曲线。要造一个体积接近两倍的立方体很容易。
:::

::: solution exr:cns-steps
(a) 一个直角三角形，两条直角边分别为 1 和 2（在长为 2 的线段末端作垂线），其斜边为$\sqrt5$。或由@prop:cns-root取$a = 5$。

(b) 由$a = 6$得@prop:cns-root。

(c) 把单位分成四等份（@prop:cns-divide，或连续两次二等分），取其中三份。

(d) 单位正方形的对角线是$\sqrt2$；沿它的延长线复制一个单位长度。

(e) 由$a = 3$得@prop:cns-root，即得$\sqrt3$；再由$a = \sqrt3$得@prop:cns-root，即得$\sqrt{\sqrt3} = \sqrt[4]{3}$。
:::

::: solution exr:cns-angles
(a) 由@prop:cns-equilateral得等边三角形，取其中一个角。(b) 平分$60^\circ$（@prop:cns-angle-bisector）。(c) 平分$30^\circ$。(d) 作垂线（@prop:cns-perpendiculars），再平分直角。(e) 把$45^\circ$和$30^\circ$并排放在一起，由@prop:cns-copy-angle确定位置；或取垂线与距它$15^\circ$的射线之间的角。(f) 平分$45^\circ$。
:::

::: solution exr:cns-touching
设$d = r + s$，并设$X$为公共点。如果$X$不在直线$AB$上，则三角形$ABX$中的三角不等式会给出$d < r + s$。所以$X$在直线上。把直尺放在这条直线上，让$A$对应 0，$B$对应$d$，并设$X$对应数$x$。于是$|x| = r$且$|x - d| = s$。如果$x = -r$，则$s = r + d > d$，与$d = r + s$矛盾。所以$x = r$，确实有$|r - d| = d - r = s$。因此恰好有一个公共点，即编号为$r$的点；它位于$A$和$B$之间，因为$0 < r < d$。

如果$d = |r - s|$，比如$r > s$，同样的论证给出恰好一个公共点，即编号为$r$的点。此时$r > d$，所以该点在射线$AB$上，位于$B$之外。小圆在大圆内部，并在该点与大圆相切。
:::

::: solution exr:cns-same-side
我们有$D'B = D'C$和$AB = AC$。如果$D' \ne A$，那么由@cor:iso-two-points可知，直线$AD'$是$BC$的垂直平分线。它经过$BC$的中点$M$，射线$AM$平分该角（@cor:cgr-isosceles-half）。所以直线$AD'$包含角平分线。只有在$AB = BC$时才会出现$D' = A$，也就是$ABC$是等边三角形且该角为$60^\circ$时。
:::

::: solution exr:cns-square
作$AB$在$A$和$B$处的垂线（@prop:cns-perpendiculars(a)）。在$AB$的一侧，在第一条垂线上取$D$，在第二条垂线上取$C$，使$AD = BC = AB$。直线$AD$和$BC$都垂直于$AB$，所以它们平行（@cor:pll-corresponding-parallel）。因此边$AD$和$BC$相等且平行，而$C$、$D$在$AB$的同侧，所以$ABCD$是平行四边形（@thm:pgm-tests）。它的对边相等，所以四条边都等于$AB$。它在$A$和$B$处的角是直角，而对角相等（@thm:pgm-properties），所以四个角都是直角。因此$ABCD$是正方形。
:::

::: solution exr:cns-hexagon
以$A_k$为圆心、$r$为半径的圆与第一个圆交于两点（公理8，此处$0 < r < 2r$），取其中不是$A_{k-1}$的那一点。每个三角形$O A_k A_{k+1}$的三条边都等于$r$，所以是等边三角形，且$\angle A_k O A_{k+1} = 60^\circ$。在$O$处的六个角依次绕$O$排列，方向相同，且$6 \cdot 60^\circ = 360^\circ$。所以射线$O A_7$就是射线$O A_1$，且$A_7 = A_1$。六条边都等于$r$，六边形的每个角为$60^\circ + 60^\circ = 120^\circ$，即两个等边三角形内角之和。所以这个六边形是正六边形。
:::

::: solution exr:cns-perp-end
点$E$在射线$DC$上，位于$C$之外，且$CE = CD$。点$A$在以$DE$为直径的圆上，且$A \ne D$。又$A \ne E$：否则$AD$就是直径，其中点$C$会在直线$AB$上。由@cor:cir-semicircle(a)可知$\angle DAE = 90^\circ$，所以$AE$垂直于直线$AD$，而这就是直线$AB$。

如果圆与直线$AB$只在$A$处相交，那么该直线在$A$处与圆相切。于是由@thm:cir-tangent-radius(b)得$CA \perp AB$，直线$AC$就是所求的垂线。
:::

::: solution exr:cns-ssa-count
设$F$为从$B$向另一条边所作垂线的垂足。三角形$ABF$的角为$45^\circ$、$45^\circ$、$90^\circ$，斜边为 8，所以$BF = AF = \frac{8}{\sqrt2} = 4\sqrt2 \approx 5.66$（@prop:pyt-special）。以$B$为圆心、$a$为半径的圆与直线$AF$交于两点，它们到$F$的距离为$\sqrt{a^2 - 32}$。

- $a < 4\sqrt2$：无三角形。
- $a = 4\sqrt2$：一个三角形，在$C = F$处为直角。
- $4\sqrt2 < a < 8$：两个三角形，因为$AF - \sqrt{a^2 - 32} > 0$当且仅当$a^2 - 32 < 32$。
- $a = 8$：一个三角形；第二个点就是$A$本身。
- $a > 8$：一个三角形；第二个点在该边反向的射线上。
:::

::: solution exr:cns-mean
(a) 与@prop:cns-root类似，但用$AH = a$和$HB = b$。由@thm:pyt-altitude得$HC^2 = AH \cdot HB = ab$。

(b) 设$M$为斜边的中点，则$MC = \frac{a + b}{2}$。如果$a \ne b$，那么$H \ne M$，且三角形$MHC$在$H$处为直角。它的斜边$MC$是最长的边，所以$\sqrt{ab} = HC < MC = \frac{a + b}{2}$。如果$a = b$，那么$H = M$，两者相等。
:::

::: solution exr:cns-ratio
(a) 用@prop:cns-divide把$AB$分成五等份，取$P = B_2$。于是$AP = \frac25 AB$且$PB = \frac35 AB$。

(b) 把长为 5 的线段分成七等份，或用@prop:cns-fourth，取$a = 7$、$b = 5$、$c = 1$。

(c) 用@prop:cns-fourth和长度$b$、$a$、$a$得$\frac{a \cdot a}{b}$。
:::

::: solution exr:cns-tangent-numbers
三角形$O T_1 P$在$T_1$处为直角，所以$PT_1 = \sqrt{100 - 36} = 8$厘米。由@thm:cir-equal-tangents(c)可知，直线$OP$是$T_1 T_2$的垂直平分线；设它与弦交于$H$。则$T_1 H$是直角三角形$O T_1 P$的高，由@thm:pyt-altitude得$O T_1^2 = OH \cdot OP$，所以$OH = \frac{36}{10} = 3.6$厘米。又$T_1 H^2 = OH \cdot HP = 3.6 \cdot 6.4 = 23.04$，所以$T_1 H = 4.8$厘米，弦长为$9.6$厘米。
:::

::: solution exr:cns-no-fraction
(a) 乘以$n^3$得$m^3 - 3mn^2 - n^3 = 0$。所以$m^3 = n^2(3m + n)$，且$n$整除$m^3$。又有$n^3 = m(m^2 - 3n^2)$，且$m$整除$n^3$。若素数整除$n$，则它整除$m^3$，从而整除$m$；这与分数已约分矛盾。所以$n = 1$；同样，$m$没有素因子，所以$m = \pm 1$。但$1 - 3 - 1 = -3$且$-1 + 3 - 1 = 1$，所以$1$和$-1$都不是根。

(b) 由$m^3 = 2n^3$可知，$n$整除$m^3$，所以如（a）中那样得$n = 1$。于是$m^3 = 2$，但没有整数的立方等于 2。
:::

::: hint exr:cns-common-tangents
点$O_2$在圆心为$O_1$、半径为$r_1 - r_2$的圆外，因为$O_1 O_2 > r_1 + r_2$。从$O_2$向这个圆作一条切线，切点为$T'$（@thm:cns-tangents）。射线$O_1 T'$与第一个圆交于$T_1$，且$T' T_1 = r_2$。设点$T_2$使$O_2 T_2$与$T' T_1$相等、平行且方向相同。则$T' T_1 T_2 O_2$是矩形，所以直线$T_1 T_2$垂直于$O_1 T_1$和$O_2 T_2$，由@thm:cir-tangent-radius(a)可知它与两圆都相切。从$O_2$引的另一条切线给出另一条这样的直线。
:::

::: solution exr:cns-wrong-trisection
三角形$ABD$和$ACE$满足$AB = AC$、$\angle B = \angle C$（@thm:cgr-base-angles）和$BD = CE$，所以由 SAS 全等，且$\angle BAD = \angle EAC$。

设$F$为射线$AD$上位于$D$之外的点，且$DF = AD$。三角形$ADB$和$FDE$满足$AD = FD$、$DB = DE$，且在$D$处的对顶角相等。由 SAS 可知它们全等，所以$EF = AB$且$\angle DFE = \angle DAB$。

点$E$在$B$和$C$之间，且$B$、$C$在以$A$为圆心、$AB$为半径的圆上，所以由@lem:cir-inside得$AE < AB$。于是在三角形$AEF$中，边$EF = AB$比边$AE$长。由@thm:iso-larger-side可知，与$EF$相对的角大于与$AE$相对的角：$\angle EAF > \angle AFE$。这里$\angle EAF = \angle DAE$，且$\angle AFE = \angle DFE = \angle BAD$。所以$\angle DAE > \angle BAD$。
:::

::: solution exr:cns-neusis-proof
设$x = \angle ODC$。三角形$DCO$有$CD = CO$，所以底角相等：$\angle COD = x$。角$\angle OCB$是三角形$DCO$的外角，因为$C$在$D$和$B$之间。由@cor:pll-exterior-angle得$\angle OCB = x + x = 2x$。三角形$OCB$有$OC = OB$，所以$\angle OBC = \angle OCB = 2x$。最后，角$\angle AOB$是三角形$DOB$的外角，因为$O$在$D$和$A$之间。所以$\angle AOB = \angle ODB + \angle OBD = x + 2x = 3x$。
:::

::: hint exr:cns-pentagon
(a) 五边形的每个角是$108^\circ$（@cor:pll-regular）。三角形$ABC$是等腰三角形，顶角为$108^\circ$，所以$\angle BCA = 36^\circ$，且$\angle ACD = 108^\circ - 36^\circ = 72^\circ$。同样，$\angle ADC = 72^\circ$，然后$\angle CAD = 36^\circ$。

（b）三角形$CDY$在$C$处有$36^\circ$，在$D$处有$72^\circ$，所以$72^\circ$在$Y$处，且$CY = CD = 1$由@thm:iso-converse得出。三角形$ACY$在$A$处和$C$处有$36^\circ$，所以$AY = CY = 1$。三角形$ACD$和$CDY$具有相同的角，因此它们相似（AA），且$\frac{CD}{AC} = \frac{DY}{CD}$，即$\frac1d = \frac{d - 1}{1}$。

（c）按照@ex:cns-golden的方法作$d$。以边$d$、$d$和 1（@prop:cns-sss-exists）作三角形$ACD$。然后在$AC$的远离$D$的一侧，作满足$BA = BC = 1$的$B$；在$AD$的远离$C$的一侧，作满足$EA = ED = 1$的$E$。
:::

::: solution exr:cns-quadrature
（a）边长为$\sqrt{ab}$的正方形面积是$ab$，在@exr:cns-mean中构造了$\sqrt{ab}$。

（b）一个底边为$b$、高为$h$的三角形，其面积为$\frac12 bh$，等于一个边长为$b$和$\frac12 h$的矩形的面积。作一条垂线构造高，将其平分，然后使用（a）。

（c）正方形的边长由给定长度通过乘积和平方根构造得出。对于半径为1的圆，其边长为$\sqrt\pi$，而$\pi$无法以这种方式由1构造得出。
:::

::: solution exr:cns-compass-double
以$B$为圆心、过$A$作圆。以$A$为圆心、$AB$为半径的圆与它交于点$P_1$。以$P_1$为圆心、$AB$为半径的圆再与它交于$P_2 \ne A$，以$P_2$为圆心、$AB$为半径的圆再与它交于$P_3 \ne P_1$。如@exr:cns-hexagon一样，三角形$B A P_1$、$B P_1 P_2$、$B P_2 P_3$都是等边三角形，且$B$处$60^\circ$的三个角之和为$180^\circ$。因此$P_3$在$BA$的反向射线上，满足$B P_3 = BA$。所以$C = P_3$在直线$AB$上、在$B$之外，且$AC = 2AB$。
:::

::: hint exr:cns-two-lines
这样的圆的圆心到两条直线的距离都是$r$（@prop:cir-line-distance）。到一条直线距离为$r$的点组成两条与该直线平行的直线，分别在该直线两侧，距离为$r$；用垂线和@prop:cns-parallel作出它们。一条直线的两条平行线，分别与另一条直线的两条平行线相交于四点。每个交点都是一个半径为$r$的圆的圆心，由@prop:cir-line-distance（b），这个圆与两条直线都相切。因此有四个圆，它们的圆心在$O$处角的两条平分线上。
:::

::: solution exr:cns-prove-axiom
（a）不等式$|x| < r$表示$-2dr < d^2 + r^2 - s^2 < 2dr$。右半部分是$(d - r)^2 < s^2$，即$|d - r| < s$。左半部分是$s^2 < (d + r)^2$，即$s < d + r$。这两部分都源于$|r - s| < d < r + s$：这得出$r < s + d$、$d < r + s$和$s < r + d$，前两个合起来是$|d - r| < s$。

（b）由（a），$h$是正数。若$H \ne A$，则三角形$AHP$在$H$处是直角，$AH = |x|$，$HP = h$，因此由勾股定理得$PA^2 = x^2 + h^2 = r^2$。若$H = A$，则$x = 0$，$PA = h = r$。同样，当$HB = |d - x|$时，
$$ PB^2 = (d - x)^2 + h^2 = d^2 - 2dx + r^2 = d^2 - (d^2 + r^2 - s^2) + r^2 = s^2 , $$
并且当$H = B$成立时也成立。因此$P$在两个圆上。在$H$处的垂线，在每侧都有一个点$P$，距离$AB$为$h$，所以每侧都有一个公共点。
:::

::: solution exr:cns-degree
（a）如果$x = \sqrt2 + \sqrt3$，那么$x^2 = 5 + 2\sqrt6$，所以$(x^2 - 5)^2 = 24$，且$x^4 - 10x^2 + 1 = 0$。

（b）如果$x = \sqrt{1 + \sqrt[4]{2}}$，那么$x^2 - 1 = \sqrt[4]{2}$，因此$(x^2 - 1)^4 = 2$。展开后，这是一个八次方程。

（c）4 和 8 是 2 的幂，正如定理所述。$\sqrt[3]{2}$满足次数最低的方程$x^3 - 2 = 0$，次数为 3，而 3 不是 2 的幂，所以它不可构造。
:::
