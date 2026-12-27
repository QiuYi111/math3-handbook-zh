---
title: 三角不等式
---

在 S12 第 3 章中，你曾用三根小棒搭三角形，并发现长 3 厘米、4 厘米和 8 厘米的小棒不能围成三角形。规则是：每条边都必须比另外两条边长度的和短。S12 把这条规则叫做三角不等式，并用直尺和圆规做了检验。现在我们从公理出发证明它。

::: theorem thm:iso-triangle-inequality (三角不等式)
在每个三角形$ABC$中，
$$ AB + BC > AC. $$ {#eq:iso-triangle-inequality}
每条边都同样适用：任意两边之和大于第三边。
:::

证明把边$AB$延长到$B$之外，如图@fig:iso-triangle-inequality所示。

::: figure fig:iso-triangle-inequality {fig=s16-iso-triangle-inequality width=0.6}
将$AB$延伸至$B$，再延伸至$D$，借助$BD = BC$。然后$AD = AB + BC$，三角形$BCD$是等腰三角形，而在$\triangle ACD$中，$C$处的角大于$D$处的角。
:::

::: proof
在$BA$的反向射线上取点$D$，使$BD = BC$（公理 2），如图@fig:iso-triangle-inequality所示。于是$B$在$A$和$D$之间，所以$AD = AB + BD = AB + BC$。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle BCD = \angle BDC$ | $BC = BD$、@thm:cgr-base-angles在$\triangle BCD$中 |
| 2. $B$位于$\angle ACD$内部 | $B$在$A$与$D$之间 |
| 3. $\angle ACD = \angle ACB + \angle BCD > \angle BCD$ | 2，以及公理 4 (c) |
| 4. $\angle ACD > \angle ADC$ | 3 和 1，因为 $\angle ADC = \angle BDC$ |
| 5. $AD > AC$ | 4，以及 @thm:iso-larger-side(b) 在 $\triangle ACD$中 |
| 6. $AB + BC > AC$ | 5，因为 $AD = AB + BC$ |

顶点的名称是任意的，因此该证明对每条边都成立。
:::

这个不等式是严格的，因为$A$、$B$和$C$三点不共线。对于共线的三点，当$B$位于$A$和$C$之间时，有$AB + BC = AC$，如第一章所述。因此，对于任意三点，
$$ AB + BC \ge AC, $$
当且仅当$B$在线段$AC$上时等号成立。从$A$到$C$途经点$B$的最短路线，是$B$落在线段上的那条路线。

::: corollary cor:iso-difference (一条边大于其他两边之差。)
在每个三角形中，$|AB - BC| < AC < AB + BC$。
:::

::: proof
右边的不等式是@eq:iso-triangle-inequality。对于左边的不等式，把该定理用于另外两条边：$AC + BC > AB$得到$AB - BC < AC$，$AC + AB > BC$得到$BC - AB < AC$。这两个式子说明$|AB - BC| < AC$。
:::

::: example ex:iso-which-triangles (哪三条长度可以构成一个三角形？)
只需比较最长边与另外两边之和。

(a) 3、4 和 8：$3 + 4 = 7 < 8$，因此不存在这样的三角形。

(b) 5、5 和 9：$5 + 5 = 10 > 9$，因此三角形存在。它是等腰三角形，而且很窄。

(c) 2、3 和 5：$2 + 3 = 5$，不超过 5。三点将共线，因此不存在这样的三角形。
:::

为什么只需检验最长的边？如果$c$是$a$、$b$、$c$中最长的，那么$a + c > b$和$b + c > a$自动成立，所以只有$a + b > c$可能不成立。这种检验也是充分的：当$a$、$b$、$c$为三边时，若$a + b > c$成立，则这样的三角形存在；但要证明这一点，需要第 11 章中“两圆相交”的公理。

::: example ex:iso-third-side (可能的第三边)
三角形的两条边分别是 4 厘米和 9 厘米。由@cor:iso-difference可知，第三边$x$满足$9 - 4 < x < 9 + 4$，即$5 < x < 13$。如果这个三角形还是等腰三角形，则$x$是 4 或 9，而只有$x = 9$在 5 到 13 之间。因此，第三边是 9 厘米。
:::

::: example ex:iso-road-crossing (一条横穿马路的路径)
两座村庄$A$和$B$位于一条笔直公路$\ell$的两侧。一条小路从$A$出发，到达公路上的点$X$，再通到$B$。取哪个$X$才能使小路$AX + XB$最短？由公理 3 (b)，线段$AB$与$\ell$相交于点$X_0$，且$AX_0 + X_0B = AB$。设$X$是$\ell$上的任意其他点，则点$A$、$X$、$B$不共线，因为直线$AB$与$\ell$只在$X_0$处相交。所以由三角不等式，$AX + XB > AB$。最佳的点是$X_0$，即直线段$AB$与公路相交之处。当$A$和$B$位于$\ell$的同一侧时，问题更难；@exr:iso-heron-reflection给出了解答。
:::

::: pitfall pit:iso-straight-line-proof (直线段是最短路的证明)
线段$AC$是从$A$到$C$的最短路径，因此$AB + BC > AC$。这个论证使用了必须证明的内容。一条直线段比有拐点的路径更短这一说法，就是三角不等式。必须从上述公理出发推导出它。
:::

::: check chk:iso-triangle-inequality
1. 能构成三边为 6、7 和 12 的三角形吗？三边为 6、7 和 13 呢？
2. 一个三角形的两边分别是 7 和 3。第三边可以是哪些整数？
3. 点$A$、$B$、$C$满足$AB = 4$、$BC = 6$和$AC = 10$。你能得出什么结论？
:::
