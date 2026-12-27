---
title: 答案与解法
---

## 自我检测

::: answer chk:spa-values
1. 见第1节的表格。在直角等腰三角形中，两条直角边都是1，斜边是$\sqrt2$。在等边三角形的一半中，两条直角边分别是1和$\sqrt3$，斜边是2。
2. $\sin A = \frac{1}{\sqrt2} = \frac{\sqrt2}{2}$，所以 $A = 45^\circ$。$\tan B = \frac{\sqrt3}{3} = \tan 30^\circ$，所以 $B = 30^\circ$。
3. $\cos 30^\circ = \frac{\sqrt3}{2} \approx 0.866$大于$\sin 30^\circ = \frac12$。在@prop:rtt-increasing中：$\cos 30^\circ = \sin 60^\circ$，和$\sin 60^\circ > \sin 30^\circ$。
:::

::: answer chk:spa-exact
1. $\frac34 + \frac12 - 1 = \frac14$.
2. $\dfrac{2(\sqrt3 + 1)}{(\sqrt3 - 1)(\sqrt3 + 1)} = \dfrac{2(\sqrt3 + 1)}{2} = \sqrt3 + 1$.
3. 两条直角边都是 $8 \cdot \frac{\sqrt2}{2} = 4\sqrt2$，面积是 $\frac12 (4\sqrt2)^2 = 16$。
4. 左边是 $\cos 60^\circ = \frac12$。右边是 $\sqrt3 - 1 \approx 0.732$。两者不同，因此该公式为假。
:::

::: answer chk:spa-half
1. 对边为3的角$A$满足$\sin A = \frac35$和$\cos A = \frac45$。所以$\tan \frac{A}{2} = \frac{3/5}{1 + 4/5} = \frac{3}{9} = \frac13$。
2. 是 $(2 + \sqrt3)(2 - \sqrt3) = 4 - 3 = 1$。它一定等于 1，因为 $\tan(90^\circ - A) = \frac{1}{\tan A}$（@prop:rtt-complement）。
3. 不能。$\sin 15^\circ \approx 0.2588$，而$\sin 30^\circ$的一半是$0.25$。它们很接近，但不相等。正弦与角度不成正比。
:::

::: answer chk:spa-golden
1. 底角相等（@thm:cgr-base-angles），三个角的和为$180^\circ$。因此每个底角是$\frac{180^\circ - 36^\circ}{2} = 72^\circ$。
2. $\cos^2 36^\circ = \frac{(\sqrt5 + 1)^2}{16} = \frac{6 + 2\sqrt5}{16} = \frac{3 + \sqrt5}{8}$。另外，$\frac{1 + \cos 72^\circ}{2} = \frac12 \left(1 + \frac{\sqrt5 - 1}{4}\right) = \frac{3 + \sqrt5}{8}$。两者一致。
3. $10 \cdot \frac{1 + \sqrt5}{2} \approx 16.18$ 厘米，因此约为 16.2 厘米。
:::

## 练习题

::: solution exr:spa-evaluate
(a) $2 \cdot \frac12 + 1 = 2$. (b) $\frac34 - \frac14 = \frac12$. (c) $\sqrt3 \cdot \frac{\sqrt3}{3} = 1$. (d) $\frac{\sqrt2}{2} \cdot \frac{\sqrt2}{2} = \frac12$.
:::

::: solution exr:spa-find-angle
(a) $\sin A = \frac{\sqrt3}{2}$，所以 $A = 60^\circ$。(b) $A = 45^\circ$。(c) $\cos A = \frac12$，所以 $A = 60^\circ$。(d) $\tan^2 A = \frac13$ 且 $\tan A > 0$，所以 $\tan A = \frac{1}{\sqrt3}$ 且 $A = 30^\circ$。根据 @cor:rtt-one-angle，每个答案都是唯一的。
:::

::: solution exr:spa-sides
（a）两条直角边是$12 \sin 30^\circ = 6$和$12 \cos 30^\circ = 6\sqrt3$。

（b）对边是$5 \tan 60^\circ = 5\sqrt3$，斜边是$\frac{5}{\cos 60^\circ} = 10$。

（c）另一条直角边也是7，因为这个三角形是正方形的一半。斜边是$7\sqrt2$。
:::

::: solution exr:spa-rationalize
(a) $\frac{1}{\sqrt3} = \frac{\sqrt3}{3}$. (b) $\frac{2}{\sqrt2} = \sqrt2$. (c) $1 - \frac{\sqrt3}{3} = \frac{3 - \sqrt3}{3}$，所以这个数是 $\frac{3}{3 - \sqrt3} = \frac{3(3 + \sqrt3)}{9 - 3} = \frac{3 + \sqrt3}{2}$。
:::

::: solution exr:spa-equilateral
高将三角形分成两个直角三角形，斜边为$a$，底角为$60^\circ$。高是角$60^\circ$的对边，因此高为$a \sin 60^\circ = \frac{\sqrt3}{2} a$。面积为$\frac12 \cdot a \cdot \frac{\sqrt3}{2} a = \frac{\sqrt3}{4} a^2$。对于$a = 6$：高为$3\sqrt3 \approx 5.20$，面积为$9\sqrt3 \approx 15.59$。
:::

::: solution exr:spa-check-table
对于$30^\circ$：$\frac14 + \frac34 = 1$，且$\frac{1/2}{\sqrt3/2} = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$。对于$45^\circ$：$\frac24 + \frac24 = 1$，且$\frac{\sqrt2/2}{\sqrt2/2} = 1$。对于$60^\circ$：$\frac34 + \frac14 = 1$，且$\frac{\sqrt3/2}{1/2} = \sqrt3$。
:::

::: solution exr:spa-ladder
兰兰离墙脚$6 \cos 60^\circ = 3$米。梯子伸到$6 \sin 60^\circ = 3\sqrt3 \approx 5.20$米。
:::

::: solution exr:spa-rhombus
短对角线将菱形分成两个三角形，这两个三角形有两条边长为4，夹角为$60^\circ$。它们的其他角也是$60^\circ$，因此是等边三角形，短对角线长度为4。长对角线是这些三角形的两个高，即$2 \cdot 4 \sin 60^\circ = 4\sqrt3$。面积等于两个边长为4的等边三角形的面积。根据@exr:spa-equilateral，面积为$2 \cdot \frac{\sqrt3}{4} \cdot 16 = 8\sqrt3$。
:::

::: solution exr:spa-trapezoid
从短边的两端向下作高。它们截出两个直角三角形，每个三角形在长边上有直角边$\frac{10 - 4}{2} = 3$，有一个角$60^\circ$。斜边是$\frac{3}{\cos 60^\circ} = 6$，高是$3 \tan 60^\circ = 3\sqrt3$。面积是$\frac{10 + 4}{2} \cdot 3\sqrt3 = 21\sqrt3$。
:::

::: solution exr:spa-test-formula
（a）对于$A = 30^\circ$：$\cos 60^\circ = \frac12$和$\cos^2 30^\circ - \sin^2 30^\circ = \frac34 - \frac14 = \frac12$。该公式通过了检验，第10章证明了它。

（b）对于$A = 30^\circ$：$\tan 60^\circ = \sqrt3 \approx 1.732$，但$2 \tan 30^\circ \approx 1.155$。错误。

（c）对于$A = 45^\circ$：$\frac{\sqrt2}{2} + \frac{\sqrt2}{2} = \sqrt2 \ne 1$。错误。
:::

::: solution exr:spa-seventy-five
由@prop:spa-fifteen，$\sin 75^\circ = \cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$和$\cos 75^\circ = \sin 15^\circ = \frac{\sqrt6 - \sqrt2}{4}$。因此该表达式为
$$ \frac{(\sqrt6 + \sqrt2)^2 + (\sqrt6 - \sqrt2)^2}{16} = \frac{(8 + 4\sqrt3) + (8 - 4\sqrt3)}{16} = 1 . $$
第九章说明了这就是$\sin(75^\circ + 15^\circ)$。
:::

::: solution exr:spa-octagon
八边形由8个腰长为1、中心角为$45^\circ$的等腰三角形组成。由@exr:rtt-chord得边长为$2 \sin 22.5^\circ = \sqrt{2 - \sqrt2} \approx 0.765$，其中@eq:spa-sin-22。取一条腰作为三角形的底边。它的高是$\sin 45^\circ = \frac{\sqrt2}{2}$，所以一个三角形的面积是$\frac{\sqrt2}{4}$。八边形的面积是$8 \cdot \frac{\sqrt2}{4} = 2\sqrt2 \approx 2.828$。这小于$\pi \approx 3.142$，也小于12边形面积3。
:::

::: solution exr:spa-order
$\cos 15^\circ$在0和1之间，且$\tan 15^\circ = \frac{\sin 15^\circ}{\cos 15^\circ}$。除以小于1的数，正数会变大，所以$\sin 15^\circ < \tan 15^\circ$。接着，$\tan 15^\circ = 2 - \sqrt3 < 2 - 1.7 = 0.3$，由@prop:rtt-increasing得$\cos 15^\circ > \cos 30^\circ = \frac{\sqrt3}{2} > 0.8$。最后，$\cos 15^\circ < 1 < 2 + \sqrt3 = \tan 75^\circ$。
:::

::: solution exr:spa-product
$\sin 18^\circ \cdot \cos 36^\circ = \frac{\sqrt5 - 1}{4} \cdot \frac{\sqrt5 + 1}{4} = \frac{5 - 1}{16} = \frac14$，由@cor:spa-golden-values得出。
:::

::: hint exr:spa-twenty-two
从@fig:spa-fifteen（b）中的三角形$DCB$求出$\sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2}$，再分母有理化。然后用$\cos^2 = 1 - \sin^2$。
:::

::: solution exr:spa-twenty-two
在@fig:spa-fifteen(b)的三角形$DCB$中，与$22.5^\circ$相对的边是1，斜边是$\sqrt{4 + 2\sqrt2}$。所以
$$ \sin^2 22.5^\circ = \frac{1}{4 + 2\sqrt2} = \frac{4 - 2\sqrt2}{16 - 8} = \frac{2 - \sqrt2}{4} . $$
然后 $\cos^2 22.5^\circ = 1 - \frac{2 - \sqrt2}{4} = \frac{2 + \sqrt2}{4}$。两个比值均为正数，因此取正根：$\sin 22.5^\circ = \frac{\sqrt{2 - \sqrt2}}{2}$ 和 $\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$。
:::

::: hint exr:spa-half-cos
用$AB = 1$，两条直角边是$BC = \sin A$和$AC = \cos A$，且$DC = 1 + \cos A$。使用$\sin^2 A = 1 - \cos^2 A = (1 - \cos A)(1 + \cos A)$。
:::

::: solution exr:spa-half-cos
(a) $DB^2 = BC^2 + DC^2 = \sin^2 A + (1 + \cos A)^2 = \sin^2 A + \cos^2 A + 1 + 2 \cos A = 2 + 2 \cos A$.

（b）在三角形$DCB$中，$\cos \frac{A}{2} = \frac{DC}{DB}$，所以
$$ \cos^2 \frac{A}{2} = \frac{(1 + \cos A)^2}{2(1 + \cos A)} = \frac{1 + \cos A}{2} . $$
同样地，$\sin^2 \frac{A}{2} = \frac{BC^2}{DB^2} = \frac{(1 - \cos A)(1 + \cos A)}{2(1 + \cos A)} = \frac{1 - \cos A}{2}$。这些比值为正，因此我们取正根。

（c）已知$A = 22.5^\circ$和@eq:spa-sin-22，
$$ \cos 11.25^\circ = \sqrt{\frac{1 + \frac12\sqrt{2 + \sqrt2}}{2}} = \frac{\sqrt{2 + \sqrt{2 + \sqrt2}}}{2} . $$
若$\cos A = \frac{\sqrt{u}}{2}$，则（b）得$\cos \frac{A}{2} = \sqrt{\frac{2 + \sqrt u}{4}} = \frac{\sqrt{2 + \sqrt u}}{2}$。因此每次取半都将旧根置于新根之内。
:::

::: hint exr:spa-star
五边形的每个角是$108^\circ$，且$\angle ABE = \angle BCA = 36^\circ$，如@ex:spa-pentagon。求三角形$BCP$的各角。
:::

::: solution exr:spa-star
（a）三角形$ABE$是以$A$为顶点、顶角为$108^\circ$的等腰三角形，因此$\angle ABE = 36^\circ$。接着$\angle PBC = 108^\circ - 36^\circ = 72^\circ$。同样地，$\angle BCP = \angle BCA = 36^\circ$。所以$\angle BPC = 180^\circ - 72^\circ - 36^\circ = 72^\circ$。$B$与$P$处的角相等，因此$CP = CB = 1$（@thm:iso-converse）。

（b）由@ex:spa-pentagon，得$AC = \frac{1 + \sqrt5}{2}$。所以$AP = AC - CP = \frac{\sqrt5 - 1}{2} \approx 0.618$。

（c）对角线$BD$与$AC$交于点$Q$。关于过$B$和五边形中心的直线的对称，交换了$A$和$C$，也交换了对角线$BE$和$BD$。所以$AQ = CP = 1$，且$Q$在$P$和$C$之间。小五边形的边长是
$$ PQ = AC - AP - QC = \frac{1 + \sqrt5}{2} - 2 \cdot \frac{\sqrt5 - 1}{2} = \frac{3 - \sqrt5}{2} \approx 0.382 . $$
:::

::: hint exr:spa-double
将$c = \frac{\sqrt5 + 1}{4}$代入方程并展开。对于（b），使用@chk:spa-golden中的$c^2$的值。
:::

::: solution exr:spa-double
（a）$c^2 = \frac{6 + 2\sqrt5}{16}$，所以$4c^2 = \frac{3 + \sqrt5}{2}$和$2c = \frac{\sqrt5 + 1}{2}$。然后$4c^2 - 2c - 1 = \frac{3 + \sqrt5 - \sqrt5 - 1}{2} - 1 = 0$。

（b）$2c^2 - 1 = \frac{3 + \sqrt5}{4} - 1 = \frac{\sqrt5 - 1}{4} = \cos 72^\circ$，由@cor:spa-golden-values得出。
:::

::: hint exr:spa-irrational
假设$\sin 15^\circ = r$，其中$r$是有理数。两边同乘4，再平方。
:::

::: solution exr:spa-irrational
假设$\sin 15^\circ = r$是有理数。则$\sqrt6 - \sqrt2 = 4r$。两边平方：$8 - 2\sqrt{12} = 16r^2$，即$8 - 4\sqrt3 = 16r^2$。所以$\sqrt3 = \frac{8 - 16r^2}{4} = 2 - 4r^2$，这是有理数。这与事实矛盾，因此$\sin 15^\circ$是无理数。
:::

::: hint exr:spa-euclid
连接中心点到每个多边形的两个相邻顶点。中心处的角分别为$72^\circ$、$60^\circ$和$36^\circ$。使用@exr:rtt-chord和@thm:spa-golden。
:::

::: solution exr:spa-euclid
（a）对于六边形，中心角是$60^\circ$。两条边长为1、夹角为$60^\circ$的三角形是等边三角形，如@ex:spa-hexagon，所以$h = 1$。对于十边形，中心角是$36^\circ$。该三角形是腰长为1的黄金三角形，所以由@thm:spa-golden得$t = \frac{\sqrt5 - 1}{2}$。

（b）对于五边形，中心角是$72^\circ$。由@exr:rtt-chord得，$p = 2 \sin 36^\circ$。由第4节的$\sin^2 36^\circ = \frac{10 - 2\sqrt5}{16}$得，$p^2 = \frac{10 - 2\sqrt5}{4}$。

（c）$h^2 + t^2 = 1 + \frac{6 - 2\sqrt5}{4} = \frac{10 - 2\sqrt5}{4} = p^2$。由勾股定理的逆定理（@thm:pyt-converse），边长为$h$、$t$和$p$的三角形中，$p$所对的角是直角。这是欧几里得《几何原本》第十三卷第十命题，用来构造正二十面体。
:::
