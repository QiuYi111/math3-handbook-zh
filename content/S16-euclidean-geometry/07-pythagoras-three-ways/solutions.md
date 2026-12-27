---
title: 答案与解法
---

## 自我检测

::: answer chk:pyt-similar
1. 斜边是$\sqrt{36 + 64} = 10$厘米。高是$6 \cdot 8 / 10 = 4.8$厘米，因为$ab = ch$。两部分中，靠直角边6的一段是$36 / 10 = 3.6$厘米，靠直角边8的一段是$64 / 10 = 6.4$厘米。
2. $h^2 = 1 \cdot 4 = 4$，所以$h = 2$厘米。
3. 由@lem:pyt-foot-between可知：斜边两端所对的角是锐角。若垂足落在外部，就会得到一个既有直角又有钝角的三角形。
:::

::: answer chk:pyt-euclid
1. $\triangle NBA$。绕点$B$旋转四分之一周，把$C$变到$N$的旋转，也把$D$变到$A$。
2. $AB = 13$厘米。与$A$相邻的矩形$AHLE$的面积等于以$CA$为边的正方形面积，即144平方厘米；而$HBDL$的面积为25平方厘米。因为$AE = 13$，所以$AH = 144 / 13 \approx 11.08$厘米。
3. 事实4：底边为$AG$、高为$AC$的三角形的面积，高由@cor:pgm-parallel-segments给出。事实3给出正方形$b^2$的面积。
:::

::: answer chk:pyt-garfield
1. 作为梯形：$\tfrac12 (3 + 4) \cdot 7 = 24.5$。作为三个三角形：$6 + 6 + \tfrac12 \cdot 25 = 24.5$。
2. $PU$和$QV$都垂直于$PQ$，所以它们平行（@thm:pll-alternate-parallel）。
3. 梯形的面积。
:::

::: answer chk:pyt-converse
1. $64 + 225 = 289 = 17^2$：是直角三角形。$36 + 81 = 117 \ne 121$：不是直角三角形。$2.25 + 4 = 6.25 = 2.5^2$：是直角三角形。$1 + 1 = 2$：是直角三角形。
2. $36 < 16 + 25 = 41$：锐角。$49 > 41$：钝角。
3. 在第二行，从$DE^2 = a^2 + b^2$变为$DE^2 = c^2$。
:::

::: answer chk:pyt-special
1. $s\sqrt2 = 10$，所以$s = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$厘米。
2. 斜边是14厘米，另一条直角边是$7\sqrt3 \approx 12.12$厘米。
3. $(35, 12, 37)$它是本原的：37 是质数，且不能整除 35 或 12。
:::

::: answer chk:pyt-distance
1. $\sqrt{6^2 + 8^2} = 10$.
2. 三边的平方分别是 $25$、$1 + 4 = 5$ 和 $16 + 4 = 20$。由于 $5 + 20 = 25$，该三角形是直角三角形，直角位于 $(1, 2)$。
3. $\sqrt{1 + 1 + 1} = \sqrt3 \approx 1.73$ m.
:::

## 练习题

::: solution exr:pyt-missing-side
(a) $c = \sqrt{81 + 144} = 15$. (b) $b = \sqrt{289 - 64} = 15$. (c) $c = \sqrt5 \approx 2.24$. (d) $a = \sqrt{100 - 36} = 8$. (e) $c = \sqrt{50} = 5\sqrt2 \approx 7.07$.
:::

::: solution exr:pyt-altitude-numbers
$AB = 20$. 由@thm:pyt-altitude，$CH^2 = 4 \cdot 16 = 64$，所以$CH = 8$。$AC^2 = AH \cdot AB = 80$，所以$AC = 4\sqrt5 \approx 8.94$。$BC^2 = HB \cdot AB = 320$，所以$BC = 8\sqrt5 \approx 17.89$。验证：$80 + 320 = 400 = 20^2$。
:::

::: solution exr:pyt-euclid-rectangles
$AB = \sqrt{64 + 225} = 17$厘米。根据@thm:pyt-euclid，与$A$相邻的矩形$AHLE$的面积等于以$CA$为边的正方形面积，即225平方厘米；$HBDL$的面积等于以$BC$为边的正方形面积，即64平方厘米。这两个矩形的相邻边长都是17厘米，所以$AH = 225 / 17 \approx 13.24$厘米，$HB = 64 / 17 \approx 3.76$厘米。它们的和是$289 / 17 = 17$厘米。
:::

::: solution exr:pyt-classify
每种情况下，我们把最长边的平方与另外两边的平方和进行比较（@thm:pyt-acute-obtuse）。

(a) $81 + 144 = 225$：直角。(b) $36 + 49 = 85 < 100$：钝角。(c) $100 + 576 = 676$：直角。(d) $25 + 36 = 61 > 49$：锐角。(e) $4 + 5 = 9$：直角。(f) $0.49 + 5.76 = 6.25$：直角。
:::

::: solution exr:pyt-special-numbers
每条直角边是 $10 / \sqrt2 = 5\sqrt2 \approx 7.07$ 厘米。

（b）按@prop:pyt-special中的记号，$s\sqrt3 = 6$，所以$s = 6 / \sqrt3 = 2\sqrt3 \approx 3.46$厘米。斜边是$2s = 4\sqrt3 \approx 6.93$厘米。

高度是 $\tfrac{\sqrt3}{2} \cdot 8 = 4\sqrt3 \approx 6.93$ 厘米，面积是 $\tfrac12 \cdot 8 \cdot 4\sqrt3 = 16\sqrt3 \approx 27.7$ 平方厘米。
:::

::: solution exr:pyt-distance-points
（a）$\sqrt{5^2 + 12^2} = 13$和$\sqrt{3^2 + 4^2} = 5$。

（b）第$(1, 0)$点到第$(3, 4)$点的边长平方为$2^2 + 4^2 = 20$，第$(1, 0)$点到第$(-3, 2)$点的边长平方为$4^2 + 2^2 = 20$，第$(3, 4)$点到第$(-3, 2)$点的边长平方为$6^2 + 2^2 = 40$。由于$20 + 20 = 40$，根据@thm:pyt-converse，这个三角形在$(1, 0)$处有直角。它也是等腰三角形。

（c）点$(x, y)$在圆上当且仅当$x^2 + y^2 = 25$。这对$(5, 0)$、$(3, 4)$和$(-3, -4)$成立，但对$(4, 4)$不成立，因为此时$x^2 + y^2 = 32$。
:::

::: solution exr:pyt-triples-table
$(5, 1)$得到$(24, 10, 26)$，$(5, 3)$得到$(16, 30, 34)$，$(6, 5)$得到$(11, 60, 61)$，$(7, 2)$得到$(45, 28, 53)$。验证：$45^2 + 28^2 = 2025 + 784 = 2809 = 53^2$。前两个有公因数2，因为$m$和$n$都是奇数。后两个是本原的：61和53是质数，且都不整除另外两个数。
:::

::: solution exr:pyt-screen
设两直角边分别为$16k$和$9k$。则$(256 + 81) k^2 = 140^2$，所以$k = 140 / \sqrt{337} \approx 7.626$厘米。宽约为122.0厘米，高约为68.6厘米。第二个屏幕与第一个屏幕相似，面积是前者的两倍，因此相似比为$\sqrt2$（@thm:smr-area-ratio）。它的尺寸为$140\sqrt2 \approx 198$厘米。
:::

::: solution exr:pyt-ladder
(a) $\sqrt{5^2 - 1.4^2} = \sqrt{25 - 1.96} = \sqrt{23.04} = 4.8$ m.

现在底端离墙2米，顶端在$\sqrt{25 - 4} = \sqrt{21} \approx 4.58$米处。顶端下滑了约0.22米，远小于0.6米。两条直角边的变化不相等，因为保持不变的是它们的平方和，而不是它们的和。
:::

::: solution exr:pyt-rhombus
菱形是平行四边形，因此它的对角线互相平分（@thm:pgm-properties），且互相垂直（@thm:pgm-rectangle-rhombus）。它们将菱形分成四个直角三角形，两条直角边分别为 5 厘米和 12 厘米。所以边长为 $\sqrt{25 + 144} = 13$厘米，面积为 $4 \cdot \tfrac12 \cdot 5 \cdot 12 = 120$平方厘米，等于对角线乘积的一半。
:::

::: solution exr:pyt-isosceles-height
（a）从顶点到底边的高交底边于中点（@prop:iso-apex-line）。它把三角形分成两个直角三角形，斜边为13，一条直角边为5，所以高为12，面积为$\tfrac12 \cdot 10 \cdot 12 = 60$。

面积也等于一条直角边乘以它对应的高的一半：$\tfrac12 \cdot 13 \cdot h = 60$，所以$h = 120 / 13 \approx 9.23$。

（c）最大的角对着边13：$169 < 169 + 100$，所以最大角是锐角。顶角对着边10：$100 < 169 + 169$，所以顶角也是锐角。因此这个三角形是锐角三角形。
:::

::: solution exr:pyt-rhs-again
设$ABC$和$DEF$在$C$和$F$处有直角，且$AB = DE$、$AC = DF$。由勾股定理，$BC^2 = AB^2 - AC^2 = DE^2 - DF^2 = EF^2$，所以$BC = EF$。于是由SSS（@thm:cgr-sss）得$\triangle ABC \cong \triangle DEF$。这个证明不是循环论证，因为证明@thm:pyt-similar时没有用到RHS。它用的是内角和、AA判定和截线定理，而第3、5、6章中对这些的证明也没有用到RHS。
:::

::: solution exr:pyt-thirty-converse
设$ABC$在$C$处有直角，且$BC = \tfrac12 AB$。像证明@prop:pyt-special时一样，在$CB$的反向射线上取点$D$，使$CD = CB$。由SAS，$\triangle ACB \cong \triangle ACD$，所以$AD = AB$。又$BD = 2BC = AB$。因此三角形$ABD$是等边三角形，且$\angle B = 60^\circ$（@cor:pll-angle-facts）。$ABC$的两个锐角之和为$90^\circ$，所以$\angle A = 30^\circ$，而这是$BC$所对的角。
:::

::: solution exr:pyt-rearrange
在两个图中，四个三角形都放在边长为$a + b$的正方形内，互不重叠。所以未被覆盖的部分面积相等，都是$(a + b)^2 - 2ab$。在@fig:pyt-garfield(b)中，未被覆盖的部分是边长为$c$的正方形；在新图形中，它是边长分别为$a$和$b$的两个正方形。所以$c^2 = a^2 + b^2$。图本身不能说明@fig:pyt-garfield(b)中未被覆盖的部分是正方形：它的四个角都是直角，因为三角形的两个锐角之和为$90^\circ$（@pit:pyt-picture-proof）。
:::

::: solution exr:pyt-midpoint-hypotenuse
中点是 $M = (\tfrac{b}{2}, \tfrac{a}{2})$。由 @cor:pyt-distance，
$$ MA^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MB^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2, \quad MC^2 = \left(\tfrac{b}{2}\right)^2 + \left(\tfrac{a}{2}\right)^2 . $$
所以 $MA = MB = MC = \tfrac12 \sqrt{a^2 + b^2} = \tfrac{c}{2}$。以 $AB$ 为直径的圆，其圆心是 $M$，半径是 $\tfrac{c}{2}$，因此它经过 $C$：直角的顶点位于以斜边为直径的圆上。
:::

::: solution exr:pyt-acute-range
（a）由三角不等式（@thm:iso-triangle-inequality），$12 - 5 < x < 12 + 5$，所以$x$可以是$8, 9, \ldots, 16$中的任何一个。

（b）若$x \le 12$，最长边是12，它所对的角是锐角当且仅当$144 < 25 + x^2$，即$x^2 > 119$，所以当$x = 11$和$x = 12$时成立。这个角永远不会是直角，因为119不是平方数。若$x \ge 13$，最长边是$x$，我们比较$x^2$与$169$：当$x = 13$时为直角，当$x = 14$时为钝角（即15和16）。所以当$x = 13$时三角形是直角三角形；当$x = 11$和12时是锐角三角形；当$x = 8$、9、10、14、15和16时是钝角三角形。
:::

::: hint exr:pyt-bhaskara
小正方形的每条边是长直角边$b$的一部分，其余部分被切去了下一个三角形的短直角边$a$。小正方形的角要用三角形的直角来说明。
:::

::: solution exr:pyt-bhaskara
（a）沿着每个三角形的长直角边，紧挨着的是下一个三角形的短直角边，两者从大正方形的同一个顶点出发，因为该顶点处的角之和为$90^\circ$。长直角边剩下的部分长为$b - a$，是小正方形的一条边。小正方形的角都是直角，因为每个角要么是三角形直角的对顶角，要么是三角形直角的补角。

(b) $c^2 = 2ab + b^2 - 2ab + a^2 = a^2 + b^2$.

（c）小正方形缩小成一个点，四个三角形正好填满大正方形。于是$c^2 = 2a^2$，即@prop:pyt-special（a）。
:::

::: hint exr:pyt-parallelogram-law
对于（a），填入$A = (0, 0)$、$B = (p, 0)$和$D = (q, r)$。对于（b），将中线从中点向外延长一倍。
:::

::: solution exr:pyt-parallelogram-law
（a）取$A = (0, 0)$、$B = (p, 0)$和$D = (q, r)$，第四个顶点是$C = (p + q, r)$。由@cor:pyt-distance，
$$ AC^2 + BD^2 = (p + q)^2 + r^2 + (q - p)^2 + r^2 = 2p^2 + 2q^2 + 2r^2 . $$
这里 $AB^2 = p^2$ 和 $BC^2 = AD^2 = q^2 + r^2$，所以和是 $2AB^2 + 2BC^2$。

（b）设三角形为$PQR$，其中$PQ = c$、$QR = a$、$RP = b$，设$M$为$PQ$的中点，因此$RM = m$。在与$MR$相反的射线上取点$S$，使$MS = MR$。四边形$PRQS$的对角线$PQ$和$RS$互相平分，所以它是平行四边形（@thm:pgm-tests），其边为$a$和$b$，对角线为$c$和$2m$。由（a）得$c^2 + 4m^2 = 2a^2 + 2b^2$。
:::

::: hint exr:pyt-flag
把矩形放在坐标轴上：$A = (0, 0)$，$B = (w, 0)$，$C = (w, h)$，$D = (0, h)$，以及$P = (x, y)$。
:::

::: solution exr:pyt-flag
由@cor:pyt-distance，
$$ PA^2 + PC^2 = x^2 + y^2 + (x - w)^2 + (y - h)^2, \qquad PB^2 + PD^2 = (x - w)^2 + y^2 + x^2 + (y - h)^2 . $$
两个和具有相同的四项。
:::

::: hint exr:pyt-perp-diagonals
两条对角线把四边形分成四个直角三角形，它们有公共顶点$O$。
:::

::: solution exr:pyt-perp-diagonals
三角形$AOB$、$BOC$、$COD$和$DOA$分别在$O$处是直角。由勾股定理，$AB^2 = OA^2 + OB^2$，$BC^2 = OB^2 + OC^2$，$CD^2 = OC^2 + OD^2$和$DA^2 = OD^2 + OA^2$。所以
$$ AB^2 + CD^2 = OA^2 + OB^2 + OC^2 + OD^2 = BC^2 + DA^2 . $$
:::

::: hint exr:pyt-lunes
以长度为$s$的线段为直径的半圆面积为$\tfrac{\pi}{8} s^2$。对于（b），通过两种方法计算由三角形和两个小半圆组成的图形的面积。
:::

::: solution exr:pyt-lunes
（a）这些半圆的面积分别是$\tfrac{\pi}{8} a^2$、$\tfrac{\pi}{8} b^2$和$\tfrac{\pi}{8} c^2$，由勾股定理，$\tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2$。

（b）设$T$为三角形的面积，$L$为两个月牙的面积。由三角形和两个小半圆组成的图形，与由大半圆和两个月牙组成的图形相同。所以$T + \tfrac{\pi}{8} a^2 + \tfrac{\pi}{8} b^2 = \tfrac{\pi}{8} c^2 + L$，由（a）得$L = T$。公元前五世纪，希俄斯的希波克拉底（Hippocrates of Chios）求出了等腰直角三角形中一个这样的月牙的面积，这是第一个求出由圆弧围成区域的面积的精确结果[@oconnor1999hc]。约公元1000年，伊本·海赛姆（Ibn al-Haytham）写文章讨论过这类月牙的面积，关于任意直角三角形的这一结论通常归功于他[@oconnor1999ah]。
:::

::: hint exr:pyt-even-leg
对于（b），如果$x$和$y$都是奇数，那么$x^2 + y^2$除以4的余数是多少？
:::

::: solution exr:pyt-even-leg
（a）$(2k + 1)^2 = 4(k^2 + k) + 1$和$(2k)^2 = 4k^2$。

（b）若$x$和$y$都是奇数，则$x^2 + y^2$除以4余2。由（a）知，任何平方数除以4都不余2。所以$x$或$y$是偶数。

（c）若$x$和$y$都是偶数，则$z^2$是偶数，所以$z$是偶数，2是公因数。在本原三元组中这不可能发生，所以由（b）知，$x$和$y$中恰有一个是偶数。于是$z^2 = x^2 + y^2$除以4余1，所以$z$是奇数。
:::

::: hint exr:pyt-spider
按路径穿过哪条棱，把两个面展开成一个矩形有三种方式。每种方式中，路径都是这个矩形的对角线。
:::

::: solution exr:pyt-spider
路径从一个面穿过一条棱到相邻的面。把这两个面展开成一个矩形，最短路径就是它的对角线。三个可能的矩形是$6 \times (4 + 3)$、$4 \times (6 + 3)$和$3 \times (6 + 4)$，对角线的长度分别是$\sqrt{36 + 49} = \sqrt{85} \approx 9.22$米、$\sqrt{16 + 81} = \sqrt{97} \approx 9.85$米和$\sqrt{9 + 100} = \sqrt{109} \approx 10.44$米。最短路径约为9.22米：穿过地面，再沿长墙向上。空间对角线的长度是$\sqrt{36 + 16 + 9} = \sqrt{61} \approx 7.81$米。
:::

::: hint exr:pyt-all-triples
写出$y^2 = (z - x)(z + x)$。证明$z - x$和$z + x$是偶数，而$\tfrac{z + x}{2}$和$\tfrac{z - x}{2}$没有公因数。它们的乘积是平方数$(\tfrac{y}{2})^2$，因此每一个都是平方数：$\tfrac{z + x}{2} = m^2$和$\tfrac{z - x}{2} = n^2$。
:::
