---
title: 练习
---

::: exercise exr:afg-centroid-incentre {level=1}
设 $A = (0, 0)$, $B = (4, 0)$, $C = (0, 3)$。求 $ABC$ 重心的重心坐标。内心为 $(a A + b B + c C)/(a + b + c)$，三边长分别为 $a$, $b$, $c$。求内心，并验证它到每条边所在直线的距离为 $1$。
:::

::: exercise exr:afg-triangle-map {level=1}
求$\mathbb{R}^2$的仿射变换，它把$(1, 0)$、$(0, 1)$、$(1, 1)$分别映到$(0, 0)$、$(2, 0)$、$(0, 2)$，形式为$x \mapsto Mx + t$。它把$(0, 0)$映到何处？
:::

::: exercise exr:afg-span-three {level=1}
求点$(1, 0, 0)$、$(0, 1, 1)$、$(2, 1, 0)$在$\mathbb{R}^3$中的仿射包，并把它表示为一个线性方程的解集。
:::

::: exercise exr:afg-medians {level=2}
证明$\mathbb{R}^2$中三角形的@prop:afg-centroid，方法见@sec:afg-ceva-menelaus：先对三角形$(0, 0)$、$(2, 0)$、$(1, \sqrt3)$验证，再用仿射变换。
:::

::: exercise exr:afg-varignon-area {level=2}
设$ABCD$是$\mathbb{R}^2$中的凸四边形。证明@prop:afg-varignon的瓦里尼翁平行四边形$KLMN$的面积是$ABCD$面积的一半。
:::

::: exercise exr:afg-area-ratio {level=2}
设$f(x) = Mx + t$是$\mathbb{R}^2$的仿射变换。证明$f$将面积乘以$|\det M|$。由此可得，三条中线将三角形分割成六个面积相等的三角形。
:::

::: exercise exr:afg-agl-line {level=2}
证明：对素数$p$，$|\mathrm{AGL}_1(\mathbb{F}_p)| = p(p - 1)$成立。求$|\mathrm{AGL}_2(\mathbb{F}_q)|$。
:::

::: exercise exr:afg-helly-nonconvex {level=2}
在$\mathbb{R}^2$中找出三个集合，每个都是两个圆盘的并，使每两个集合相交，但三个集合没有公共点。再在$\mathbb{R}^2$中找出四个连通集合，使每三个相交，但四个集合没有公共点。@thm:afg-helly的证明中哪一步失效？
:::

::: exercise exr:afg-fundamental-rationals {level=3}
证明：把每条直线映到一条直线的$\mathbb{Q}^2$双射是仿射的。仿照@thm:afg-fundamental的证明。
:::

::: exercise exr:afg-caratheodory {level=3}
证明@thm:afg-caratheodory。设$X = \sum_{i=1}^{k} \lambda_i X_i$是一个凸组合，其中所有$\lambda_i > 0$且$k \ge n + 2$。取一个线性关系$\sum_i c_i X_i = 0$，其中$\sum_i c_i = 0$，并证明：对合适的$t > 0$，$\lambda_i - t c_i$给出点数更少的凸组合。
:::

::: exercise exr:afg-helly-infinite {level=3}
1. 直接证明@thm:afg-helly在$\mathbb{R}$的闭区间上成立。
2. 设$\mathcal{F}$是$\mathbb{R}^n$中一族无穷多个紧凸集，其中任意$n + 1$个都相交。证明$\mathcal{F}$中所有集合有公共点。
3. 说明第 2 部分对$\mathbb{R}$中的闭集$[k, \infty)$、$k = 1, 2, 3, \dots$不成立。
:::

::: exercise exr:afg-f2-bijections {level=3}
在$\mathbb{F}_2^n$中，每条直线恰好有两个点，因此每个双射将直线映射到直线。

1. 证明每个$\mathbb{F}_2^2$的双射都是仿射的。
2. 证明：$\mathbb{F}_2^3$中将$(0, 0, 0)$与$(1, 0, 0)$互换、其余六个点不动的双射不是仿射的。
3. @thm:afg-fundamental的证明中哪一步在$\mathbb{F}_2$上失效？证明第 2 部分的双射不把每个平面映到一个平面。
:::

::: exercise exr:afg-helly-discs {level=3 compute=true}
编写一个程序，画出$m$个随机圆盘，并判断其中任意三个以及全部$m$个是否都有公共点。多次运行，并检验@thm:afg-helly。
:::

::: exercise exr:afg-mobius-areas {level=4 source=mobius1827}
设$X_1$、$X_2$、$X_3$关于三角形$ABC$的重心坐标为$(x_i, y_i, z_i)$。

1. 证明$X_1 X_2 X_3$的有向面积是$\det [x_i \ y_i \ z_i]$倍的$ABC$的有向面积。
2. 设$P$、$Q$、$R$分别是边$BC$、$CA$、$AB$上的点，满足$\overline{BP}/\overline{PC} = \overline{CQ}/\overline{QA} = \overline{AR}/\overline{RB} = 2$。证明塞瓦线$AP$、$BQ$、$CR$围成的三角形面积是$ABC$面积的七分之一。
:::

::: exercise exr:afg-helly-sharp {level=4 source=helly1923}
证明@thm:afg-helly中的数$n + 1$不能再减小：在$\mathbb{R}^n$中找出$n + 1$个凸集，使其中任意$n$个相交，但全体没有公共点。
:::

::: exercise exr:afg-radon-sharp {level=4 source=radon1921}
证明数$n + 2$是最小的：$\mathbb{R}^n$中$n + 1$个仿射无关的点没有拉东划分。再证明：平面中无三点共线的四点恰有一种拉东划分，且其形式为@fig:afg-radon的 (a) 或 (b)。
:::

## 谈谈它

- 学校几何中的哪些事实在仿射几何中仍然成立？哪些需要距离？
- 基本定理在$\mathbb{R}$、$\mathbb{Q}$上成立，在$\mathbb{C}$、$\mathbb{F}_2$上不成立，在其他域上几乎成立。每种失效说明该域有什么特点？
- 项目：绘制正六边形在随机仿射变换下的像。哪些性质会保持不变？
