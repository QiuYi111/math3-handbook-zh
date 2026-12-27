---
title: 答案与解法
---

::: answer chk:asum-measure
1. 每次读数可能有约一摄氏度的误差，因此真实值可能在$179^\circ$到$185^\circ$之间。她的测量结果与$180^\circ$相符。一个测量无法证明三角形是例外，而@thm:asum-triangle-sum表明没有任何三角形是例外。
2. 五十次试验得到五十个三角形，而非每一个三角形，人眼无法看见细微的间隙。
3. 不对。第三个角大于$0^\circ$。在@fig:asum-ball中是$90^\circ$。如果$B$沿着赤道向$A$移动，那么$N$处的角变小，但三角形仍为三角形。
:::

::: answer chk:asum-proof
1. $180^\circ - 38^\circ - 97^\circ = 45^\circ$.
2. 有两个角等于或大于$90^\circ$，这@cor:asum-one-large是被禁止的。等于$-1^\circ$的角也不是三角形的角。
3. $90^\circ - 27^\circ = 63^\circ$，由@cor:asum-right-triangle得出。
4. $3x + (x + 20) + (2x - 20) = 180$，所以 $6x = 180$ 和 $x = 30$。这些角分别是 $90^\circ$、$50^\circ$ 和 $40^\circ$。
5. $\angle ECB$在$C$和$\angle CBA$在$B$。
:::

::: answer chk:asum-exterior
1. 由$48^\circ + 67^\circ = 115^\circ$，外角是$65^\circ$。
2. 它旁边的角是$180^\circ - 90^\circ = 90^\circ$。所以这是一个直角三角形。
3. 不对。根据@cor:asum-exterior-larger，外角大于$35^\circ$。
4. $180^\circ - 40^\circ - 32^\circ - 28^\circ - 45^\circ = 35^\circ$，由@prop:asum-star得出。
:::

::: answer chk:asum-polygons
1. $(7 - 2) \times 180^\circ = 900^\circ$.
2. 角的和是 $540^\circ$，且 $100 + 110 + 95 + 125 = 430$。第五个角是 $110^\circ$。
3. $13 \times 180^\circ \div 15 = 156^\circ$.
4. $180n - 360 = 165n$给出$15n = 360$和$n = 24$。是的，是正24边形。
:::

::: answer chk:asum-walk
1. 外角是 $360^\circ \div 12 = 30^\circ$，内角是 $150^\circ$。
2. $360 \div 24 = 15$条边。
3. 一个正八边形，因为 $360 \div 45 = 8$。
4. 是的：$120^\circ + 90^\circ + 90^\circ + 60^\circ = 360^\circ$。
:::

::: solution exr:asum-third
1. $60^\circ$. 2. $48^\circ$. 3. $30^\circ$.
:::

::: solution exr:asum-ex-figure
由@thm:asum-exterior，$x + 48^\circ = 115^\circ$，故$x = 67^\circ$。$C$处的角为$180^\circ - 115^\circ = 65^\circ$。验证：$67 + 48 + 65 = 180$。
:::

::: solution exr:asum-three-x
$3x + 45 = 180$，所以 $x = 45$。这些角是 $45^\circ$、$60^\circ$ 和 $75^\circ$。
:::

::: solution exr:asum-ratio
设角为$2k$、$3k$和$4k$。则$9k = 180$和$k = 20$。这些角是$40^\circ$、$60^\circ$和$80^\circ$。
:::

::: solution exr:asum-sums
$7 \times 180^\circ = 1260^\circ$ 和 $9 \times 180^\circ = 1620^\circ$。
:::

::: solution exr:asum-regular-table
根据$40^\circ$，$140^\circ$，所以$36^\circ$。在$144^\circ$处的角是$20^\circ$。验算：$160^\circ$。
:::

::: solution exr:asum-parallel-triangle
$Q$处的角与$P$处的$50^\circ$角是内错角，它们位于$l$和$PQ$之间，因此由@thm:apl-alternate可知该角为$50^\circ$。同理，$R$处的角为$65^\circ$。$50^\circ$、$\angle QPR$和$65^\circ$这三个角在$l$上的$P$处构成平角，所以$\angle QPR = 65^\circ$。用@thm:asum-triangle-sum验算：$50 + 65 + 65 = 180$。
:::

::: solution exr:asum-isosceles
1. 一个角为$100^\circ$不可能是底角，因为两个这样的角之和超过$180^\circ$。所以底角相等，且它们的和为$80^\circ$：每个角是$40^\circ$。
2. 如果$50^\circ$是底角，那么角度分别是$50^\circ$、$50^\circ$和$80^\circ$。如果$50^\circ$是两腰之间的夹角，那么底角是$65^\circ$和$65^\circ$。
:::

::: solution exr:asum-how-many
$(n - 2) \times 180 = 2340$给出$n - 2 = 13$和$n = 15$。
:::

::: solution exr:asum-exterior-ratio
设这两个角为$k$和$3k$。则$4k = 120$和$k = 30$。这些角是$30^\circ$、$90^\circ$，以及外角顶点处的角$180^\circ - 120^\circ = 60^\circ$。这是一个直角三角形。
:::

::: solution exr:asum-three-exterior
设角为$a$、$b$和$c$。由@thm:asum-exterior，在$A$、$B$和$C$处的外角分别为$b + c$、$a + c$和$a + b$。它们的和为$2(a + b + c) = 2 \times 180^\circ = 360^\circ$。
:::

::: solution exr:asum-centre
$n$个三角形的角的和为$n \times 180^\circ$。它们在$O$处的角填满了$O$周围的空间，所以加起来是$360^\circ$（@prop:prot-around-point）。三角形的其余角构成了多边形的内角。所以多边形的内角和为$n \times 180^\circ - 360^\circ = (n - 2) \times 180^\circ$。
:::

::: solution exr:asum-regular-star
$B$处的角是$108^\circ$，且$BA = BC$。因此这个三角形是等腰三角形，其底角为$(180^\circ - 108^\circ) \div 2 = 36^\circ$。在顶点$A$，对角线$AC$和$AD$将角$108^\circ$分成三部分。两个外侧的部分各为$36^\circ$，如同在三角形$ABC$和三角形$AED$中所示。因此星形尖端$A$的角是$108^\circ - 36^\circ - 36^\circ = 36^\circ$。验证：$5 \times 36^\circ = 180^\circ$，正如@prop:asum-star所述。
:::

::: hint exr:asum-bisectors
写出$\angle B = 2y$和$\angle C = 2z$。使用三角形$BIC$和三角形$ABC$中的角和性质。
:::

::: solution exr:asum-bisectors
在三角形$BIC$中，$B$和$C$处的角分别是$y$和$z$。所以$\angle BIC = 180^\circ - y - z$。在三角形$ABC$中，$\angle A + 2y + 2z = 180^\circ$，所以$y + z = 90^\circ - \tfrac{1}{2}\angle A$。然后$\angle BIC = 180^\circ - 90^\circ + \tfrac{1}{2}\angle A = 90^\circ + \tfrac{1}{2}\angle A$。
:::

::: hint exr:asum-half-circle
称三角形$AMC$中的底角为$x$，称三角形$BMC$中的底角为$y$。$C$处的角用$x$和$y$如何表示？
:::

::: solution exr:asum-half-circle
三角形$AMC$中$MA = MC$，所以$A$处的角和$C$处的角相等，都设为$x$（根据@prop:shp-iso-base）。三角形$BMC$中$MB = MC$，所以$B$处的角和$C$处的角相等，都设为$y$。线段$CM$把$C$处的角分成$x$和$y$，所以$\angle ACB = x + y$。三角形$ABC$的三个角是$x$、$y$和$x + y$。所以$2x + 2y = 180^\circ$，从而$\angle ACB = x + y = 90^\circ$。
:::

::: hint exr:asum-any-quadrilateral
将@thm:asum-polygon-sum与$n = 4$结合使用。要将两个图形并排放置，可对其中一个图形绕边的中点旋转半圈。
:::

::: solution exr:asum-any-quadrilateral
四角$a$、$b$、$c$和$d$的和为$360^\circ$。因此，四个不同的角共同填满一个点周围的空间。将第一个图形以角$a$置于该点。将第二个图形绕连接角$a$与角$b$之间边的中点旋转半圈。它会沿着这条边贴合，且其角$b$会到达该点。对接下来的每条边重复此操作，分别对应角$c$和角$d$。四个角正好填满一圈，无空隙也无重叠。
:::
