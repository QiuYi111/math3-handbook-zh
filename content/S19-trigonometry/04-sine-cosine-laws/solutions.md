---
title: 答案与解法
---

## 自我检测

::: answer chk:law-obtuse
1. $\sin 135^\circ = \sin 45^\circ = \frac{\sqrt2}{2}$ 和 $\cos 150^\circ = -\cos 30^\circ = -\frac{\sqrt3}{2}$。
2. $\sin 155^\circ = \sin 25^\circ \approx 0.4226$ 和 $\cos 155^\circ = -\cos 25^\circ \approx -0.9063$。
3. $\sin \theta = \frac{\sqrt2}{2}$用于$\theta = 45^\circ$和$\theta = 135^\circ$。$\cos \theta = -\frac12$仅用于$\theta = 120^\circ$。
:::

::: answer chk:law-sines
1. 面积是$\frac12 \cdot 6 \cdot 9 \sin 150^\circ = 27 \cdot \frac12 = 13.5$。
2. $B = 180^\circ - 35^\circ - 100^\circ = 45^\circ$，所以 $b = \frac{10 \sin 45^\circ}{\sin 35^\circ} \approx 12.33$。
3. 根据@thm:law-sines-circle，三边分别为$2R \sin 30^\circ = 5$、$2R \sin 60^\circ = 5\sqrt3$和$2R \sin 90^\circ = 10$。
:::

::: answer chk:law-cosines
1. $a^2 = 25 + 64 - 80 \cos 60^\circ = 49$，所以 $a = 7$。
2. 最大的角对着边13：$\cos C = \frac{49 + 64 - 169}{112} = -\frac12$，所以$C = 120^\circ$。
3. $11^2 = 121 > 6^2 + 9^2 = 117$，所以对边为11的角的余弦为负，该三角形是钝角三角形。
:::

::: answer chk:law-solving
1. $h = 10 \sin 50^\circ \approx 7.66$。当$a = 8$时，$h < a < b$，所以有两个三角形。当$a = 7$时，$a < h$，所以没有三角形。
2. $\cos A = \frac{64 + 81 - 49}{144} = \frac23$，所以 $A \approx 48.19^\circ$。$\cos B = \frac{81 + 49 - 64}{126} = \frac{11}{21}$，所以 $B \approx 58.41^\circ$。然后 $C \approx 73.40^\circ$。
3. 这里$A$是钝角且$a > b$，所以有一个三角形。$\sin B = \frac{10 \sin 120^\circ}{14} \approx 0.6186$，而$B$是锐角，因此$B \approx 38.21^\circ$。接着$C \approx 21.79^\circ$和$c = \frac{14 \sin C}{\sin 120^\circ} \approx 6.00$。余弦定理验证了$c = 6$：$196 = 100 + 36 + 60$。
:::

## 练习题

::: solution exr:law-supplement
（a）$\sin 160^\circ = \sin 20^\circ \approx 0.3420$，$\cos 160^\circ = -\cos 20^\circ \approx -0.9397$，和$\tan 160^\circ \approx \frac{0.3420}{-0.9397} \approx -0.3640$。

（b）正弦为$\frac{\sqrt3}{2}$的角是$60^\circ$和$120^\circ$。余弦为$-\frac{\sqrt2}{2}$的角只有$135^\circ$。
:::

::: solution exr:law-area-one
面积是$\frac12 \cdot 8 \cdot 11 \sin 140^\circ = 44 \sin 40^\circ \approx 28.28$。
:::

::: solution exr:law-aas
$C = 180^\circ - 48^\circ - 75^\circ = 57^\circ$。于是$b = \frac{9 \sin 75^\circ}{\sin 48^\circ} \approx 11.70$，$c = \frac{9 \sin 57^\circ}{\sin 48^\circ} \approx 10.16$。
:::

::: solution exr:law-sas-exact
$a^2 = 9 + 64 - 48 \cos 60^\circ = 73 - 24 = 49$，所以$a = 7$。在@chk:law-cosines的边长为5、7、8的三角形中，边7所对的角同样是$60^\circ$。
:::

::: solution exr:law-sss-exact
最大的角对着边 7：$\cos C = \frac{9 + 25 - 49}{30} = -\frac12$，所以 $C = 120^\circ$。
:::

::: solution exr:law-type
把最长边的平方与另外两边的平方和作比较。(a)$81 < 36 + 49 = 85$：锐角三角形。(b)$169 = 25 + 144$：直角三角形。(c)$64 > 16 + 36 = 52$：钝角三角形。
:::

::: solution exr:law-tree
$T$处的角是$180^\circ - 62^\circ - 48^\circ = 70^\circ$。边$AT$对着角$B$，所以$AT = \frac{150 \sin 48^\circ}{\sin 70^\circ} \approx 118.63$米。宽度是$AT \sin 62^\circ \approx 104.74$米。
:::

::: solution exr:law-across
$AB^2 = 420^2 + 380^2 - 2 \cdot 420 \cdot 380 \cos 65^\circ \approx 185900$，所以 $AB \approx 431.2$ 米。
:::

::: solution exr:law-circumradius
设 $c = 9$。则 $\cos C = \frac{49 + 64 - 81}{112} = \frac27$，且 $\sin C = \sqrt{1 - \frac{4}{49}} = \frac{3\sqrt5}{7}$。由 @thm:law-sines-circle，
$$ R = \frac{c}{2 \sin C} = \frac{9 \cdot 7}{6\sqrt5} = \frac{21}{2\sqrt5} = \frac{21\sqrt5}{10} \approx 4.70 . $$
:::

::: solution exr:law-count
这里$h = 12 \sin 40^\circ \approx 7.71$。（a）$a = 7 < h$：没有三角形。（b）$h < 9 < 12$：有两个三角形。（c）$15 \ge 12$：有一个三角形。（d）$A$是钝角，且$a = 4 \le 5 = b$：没有三角形。
:::

::: solution exr:law-parallelogram
平行四边形的两个角分别是$60^\circ$和$120^\circ$。每条对角线都是两边为6和10的三角形的第三边。所以两条对角线分别是$\sqrt{36 + 100 - 120 \cos 60^\circ} = \sqrt{76} \approx 8.72$和$\sqrt{36 + 100 - 120 \cos 120^\circ} = \sqrt{196} = 14$。
:::

::: solution exr:law-ships
2小时后，两船分别距离港口36公里和48公里。它们航向之间的夹角是$155^\circ - 40^\circ = 115^\circ$。因此，它们之间的距离是$\sqrt{36^2 + 48^2 - 2 \cdot 36 \cdot 48 \cos 115^\circ} \approx 71.14$公里。
:::

::: solution exr:law-area-angles
根据正弦定理，$b = \frac{a \sin B}{\sin A}$。将此式代入面积$\frac12 ab \sin C$中：@prop:law-area
$$ \frac12 a \cdot \frac{a \sin B}{\sin A} \cdot \sin C = \frac{a^2 \sin B \sin C}{2 \sin A} . $$
:::

::: solution exr:law-projection
由@cor:law-cos-angle，
$$ b \cos C + c \cos B = \frac{a^2 + b^2 - c^2}{2a} + \frac{c^2 + a^2 - b^2}{2a} = \frac{2a^2}{2a} = a . $$
当$B$和$C$为锐角时，从$A$向$H$所作的高线垂足位于$B$与$C$之间。则有$CH = b \cos C$和$HB = c \cos B$，它们的和为$a$。
:::

::: hint exr:law-heron
写出$1 - \cos C = \frac{2ab - a^2 - b^2 + c^2}{2ab} = \frac{c^2 - (a - b)^2}{2ab}$，再用同样的方法求出$1 + \cos C$。然后把每个平方差因式分解。
:::

::: solution exr:law-heron
（a）由@cor:law-cos-angle，
$$ 1 - \cos C = \frac{c^2 - (a - b)^2}{2ab} = \frac{(c - a + b)(c + a - b)}{2ab}, \qquad 1 + \cos C = \frac{(a + b)^2 - c^2}{2ab} = \frac{(a + b - c)(a + b + c)}{2ab} . $$
面积是$\frac12 ab \sin C$，所以$16 \cdot (\text{area})^2 = 4a^2b^2 \sin^2 C = 4a^2b^2 (1 - \cos C)(1 + \cos C)$。因式$2ab$约去，剩下四个括号的乘积。

（b）把四个括号都除以2：它们变成$s$、$s - a$、$s - b$和$s - c$，于是$16 \cdot (\text{area})^2 = 16 s(s - a)(s - b)(s - c)$。对于13、14和15，$s = 21$，面积是$\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$。
:::

::: hint exr:law-median
角$AMB$和角$AMC$互为补角，因此它们的余弦值互为相反数（@prop:law-supplement）。将余弦定理的两个方程相加。
:::

::: solution exr:law-median
设 $\theta = \angle AMB$，因此 $\angle AMC = 180^\circ - \theta$，且 $BM = MC = \frac{a}{2}$。由余弦定理，
$$ c^2 = m^2 + \frac{a^2}{4} - am \cos \theta, \qquad b^2 = m^2 + \frac{a^2}{4} + am \cos \theta . $$
相加：$b^2 + c^2 = 2m^2 + \frac{a^2}{2}$。所以 $m^2 = \frac{2b^2 + 2c^2 - a^2}{4}$。
:::

::: hint exr:law-ssa-solve
首先将$a$与$h = b \sin A$比较，并与$b$比较，如@prop:law-ssa所示。
:::

::: solution exr:law-ssa-solve
$h = 12 \sin 35^\circ \approx 6.88$，且$h < 8 < 12$，所以有两个三角形。由正弦定理得$\sin B = \frac{12 \sin 35^\circ}{8} \approx 0.8604$，所以$B \approx 59.36^\circ$或$B \approx 120.64^\circ$。在第一个三角形中，$C \approx 85.64^\circ$，$c = \frac{8 \sin C}{\sin 35^\circ} \approx 13.91$。在第二个三角形中，$C \approx 24.36^\circ$，$c \approx 5.75$。
:::

::: hint exr:law-two-points
用正弦定理求三角形$ABP$中的$AP$和三角形$ABQ$中的$AQ$。然后在三角形$APQ$中用余弦定理。
:::

::: solution exr:law-two-points
在三角形$ABP$中，$P$处的角是$180^\circ - 100^\circ - 45^\circ = 35^\circ$，所以$AP = \frac{\sin 45^\circ}{\sin 35^\circ} \approx 1.2328$千米。在三角形$ABQ$中，$Q$处的角是$30^\circ$，所以$AQ = \frac{\sin 110^\circ}{\sin 30^\circ} \approx 1.8794$千米。角$PAQ$是$100^\circ - 40^\circ = 60^\circ$。所以
$$ PQ^2 = AP^2 + AQ^2 - 2 \cdot AP \cdot AQ \cos 60^\circ \approx 1.5198 + 3.5321 - 2.3169 = 2.7350 , $$
且$PQ \approx 1.654$千米。
:::

::: hint exr:law-isosceles-right
将$\cos A$和$\cos B$替换为@cor:law-cos-angle，乘以$2abc$，并分解$a^2 - b^2$。
:::

::: solution exr:law-isosceles-right
由@cor:law-cos-angle可知，该方程为$a \cdot \frac{b^2 + c^2 - a^2}{2bc} = b \cdot \frac{c^2 + a^2 - b^2}{2ca}$。两边同乘以$2abc$：
$$ a^2(b^2 + c^2 - a^2) = b^2(c^2 + a^2 - b^2) . $$
$a^2b^2$项约去，得$a^2c^2 - a^4 = b^2c^2 - b^4$。所以$c^2(a^2 - b^2) = a^4 - b^4 = (a^2 - b^2)(a^2 + b^2)$，即$(a^2 - b^2)(c^2 - a^2 - b^2) = 0$。要么$a = b$，这时三角形是等腰三角形；要么$c^2 = a^2 + b^2$，这时由@thm:pyt-converse得$C = 90^\circ$。
:::

::: hint exr:law-double
(a) 角$BCD$等于$A$。另外，三角形$ADC$中有两个角都等于$A$。(b) 三角形$ACE$是等腰三角形。证明$\frac{BA}{BC} = \frac{BE}{BA}$。
:::

::: solution exr:law-double
（a）角平分线给出 $\angle BCD = \angle DCA = \frac{C}{2} = A$。三角形 $CBD$ 和 $ABC$ 具有公共角 $B$ 和相等的角 $\angle BCD = \angle BAC$。因此它们相似，比例为 $C \to A$、$B \to B$、$D \to C$。于是得 $\frac{BD}{BC} = \frac{BC}{BA}$ 和 $\frac{CD}{AC} = \frac{BC}{BA}$，所以 $BD = \frac{a^2}{c}$ 和 $CD = \frac{ab}{c}$。三角形 $ADC$ 中，$A$ 和 $C$ 处的角相等，故 $AD = CD = \frac{ab}{c}$（@thm:iso-converse）。由于 $AD + DB = c$，得到 $\frac{ab + a^2}{c} = c$，即 $c^2 = a(a + b)$。

(b) $6^2 = 36 = 4 \cdot 9$。现在设$c^2 = a(a + b)$，且设$E$在$BC$的延长线上，位于$C$之外，满足$CE = b$。则$BE = a + b$，且$\frac{BA}{BC} = \frac{c}{a} = \frac{a + b}{c} = \frac{BE}{BA}$。三角形$ABC$与$EBA$有公共角$B$，因此根据SAS相似判定（@thm:smr-sas），它们相似，其中$A \to E$，$B \to B$，$C \to A$。所以$\angle BEA = \angle BAC = A$。三角形$ACE$是等腰三角形，具有$CA = CE$，因此$\angle CAE = \angle CEA = A$。角$ACB$是三角形$ACE$的外角，所以$C = \angle CAE + \angle CEA = 2A$（@cor:pll-exterior-angle）。
:::
