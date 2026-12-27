---
title: 答案与解法
---

## 自我检测

::: answer chk:afg-spaces
1. $2P - Q$是一个点（权重和为$1$），$P + Q - 2R = (P - R) + (Q - R)$是一个向量（权重和为$0$），$P + Q$既不是点也不是向量（权重和为$2$）。
2. $(1 - 2 - 3, 2, 3) = (-4, 2, 3)$.
3. $AB$的中点。
:::

::: answer chk:afg-subspaces
1. 方向是平面 $x + y + z = 0$，维度是 $2$。
2. 全部四个点位于平面$x + y + z = 1$上。
3. 不，它们不相交，因为直线$\ell$满足$z = 0$，而直线$m$满足$z = 1$，且它们的方向不同。这两条直线是异面直线，且$\ell \vee m = \mathbb{R}^3$的维数是$3$。
:::

::: answer chk:afg-maps
1. $f(x, y) = (x + 2y, \ y)$，一个双射。
2. $(M, t)(N, s) = (2I, (1, 2))$和$(N, s)(M, t) = (2I, (1, 1))$。它们不交换。
3. $C - B = (C - A) - (B - A) = 2 (B - A)$，所以比值是$2$。
:::

::: answer chk:afg-fundamental
1. 不对。直线$y = x$被映成曲线$x = y^3$。
2. 像$f(S_0) \subset \dots \subset f(S_k)$都是仿射子空间，每一个都是下一个的真子集，所以从$0$开始每一步维数都增加。
3. $(x, y) \mapsto (x^3, y^3)$将直线$y = mx$映射到$y = m^3 x$。
:::

::: answer chk:afg-ceva-menelaus
1. $\overline{AR}/\overline{RB} = 1/2$，所以$R = \tfrac23 A + \tfrac13 B$。
2. $\overline{AR}/\overline{RB} = -1/2$，所以$R = 2A - B$。
3. 不对：$(1 : 1 : -2)$的权重之和为$0$。$(1 : 1 : -1)$是点$A + B - C$。
:::

::: answer chk:afg-convexity
1. 是的，它位于$1/x$的图像上方。不，它满足$(1, 1)$和$(-1, -1)$，但不满足$(0, 0)$。
2. $\{ (0, 0), (2, 2) \}$和$\{ (2, 0), (0, 2) \}$在$(1, 1)$相交。
3. 是的，由@thm:afg-helly可知。在空间中不行：取一个四面体的面。
:::

::: answer chk:afg-compute
1. $2 \cdot 3 - 1 \cdot 1 = 5 > 0$，所以它们逆时针旋转。
2. $(2/5, 2/5, 1/5)$.
3. $(0, 0)$，$(2, 0)$，$(1, 1)$。用$\le 0$检验时，会去掉位于边上的$(1, 0)$。
:::

## 练习题

::: solution exr:afg-centroid-incentre
重心是$(4/3, 1)$。边长为$a = 5$、$b = 3$、$c = 4$时，内心是$(3B + 4C)/12 = (1, 1)$，到三条边所在直线的距离为$1$。
:::

::: solution exr:afg-triangle-map
$f(x, y) = (-2x + 2, \ 2x + 2y - 2)$，且$f(0, 0) = (2, -2)$。
:::

::: solution exr:afg-span-three
与$P = (1, 0, 0)$的差分别是$(-1, 1, 1)$和$(1, 1, 0)$，二者线性无关。它们的张成空间是平面$x - y + 2z = 1$。
:::

::: solution exr:afg-medians
在等边三角形中，由对称性，点$G = (1, \sqrt3 / 3)$在三条中线上，从$A$出发的中线经过点$M = (3/2, \sqrt3/2)$，且$M - G = \tfrac12 (G - A)$。到另一个三角形的仿射双射把中线映成中线，并由@prop:afg-ratio-kept保持比值$2$。
:::

::: solution exr:afg-varignon-area
$ABCD$面积的两倍是
$$ (B - A) \times (C - A) + (C - A) \times (D - A) = (C - A) \times (D - A) - (C - A) \times (B - A) = (C - A) \times (D - B) . $$
由@prop:afg-varignon、$L - K = \tfrac12 (C - A)$和$N - K = \tfrac12 (D - B)$可知，平行四边形的面积为$\tfrac14 |(C - A) \times (D - B)|$，等于$ABCD$面积的一半。
:::

::: solution exr:afg-area-ratio
三角形的边向量$u$、$v$分别映为$Mu$、$Mv$，且$Mu \times Mv = \det M \, (u \times v)$。因此面积乘以$|\det M|$。对于中线，把三角形映到等边三角形上，在那里六个小三角形全等。
:::

::: solution exr:afg-agl-line
满足$a \ne 0$的映射$x \mapsto ax + b$共有$p(p - 1)$个。由@prop:afg-semidirect，$|\mathrm{AGL}_2(\mathbb{F}_q)| = q^2 (q^2 - 1)(q^2 - q)$，当$q = 2$时它是$24$。
:::

::: solution exr:afg-helly-nonconvex
取三个两两不相交的圆盘，以及由其中两个圆盘组成的三个并集。对于四个连通集，设$p_1, p_2, p_3, p_4$依次为正方形的四个顶点，设$S_i$是沿正方形中不经过$p_i$的两条边连成的路径。则$S_1 \cap S_3 = \{ p_2, p_4 \}$和$S_2 \cap S_4 = \{ p_1, p_3 \}$。证明中需要集合$C_k$是凸的，才能得出$\operatorname{conv} \{ X_i : i \in I \} \subseteq C_k$。
:::

::: hint exr:afg-fundamental-rationals
步骤1至3只用到域运算和$2 \ne 0$，所以它们在$\mathbb{Q}$上成立。步骤3给出$\mathbb{Q}$的一个自同构$\varphi$。于是$\varphi(1) = 1$，且$q \varphi(p/q) = \varphi(p) = p$，所以$\varphi$是恒等映射。
:::

::: hint exr:afg-caratheodory
$k \ge n + 2$个点之间存在依赖关系，其中某些系数满足$c_i > 0$。设$t$是使$c_i > 0$成立的最小$\lambda_i / c_i$。权重$\lambda_i - t c_i$给出$X$，其中有一个是$0$。
:::

::: hint exr:afg-helly-infinite
(1) 若区间$[a_i, b_i]$两两相交，则每个$a_i \le$都不超过每个$b_j$，所以$\max_i a_i$属于所有区间。(2) 固定族中的$K$。集合$K \cap C$是紧集$K$中的闭集，且由@thm:afg-helly，其中任意有限个都相交。(3) 没有任何数同时对每个$k$都不小于$k$。
:::

::: hint exr:afg-f2-bijections
(1) 双射有$4! = 24$个，仿射双射有$24$个。(2) 该映射固定仿射基$(0, 1, 0)$、$(0, 0, 1)$、$(1, 1, 0)$、$(0, 1, 1)$，并且不是恒等映射。(3) 在$\mathbb{F}_2$上，每个集合都包含经过其中任意两点的直线，并且步骤1中可以除以$2$。一个平面中的四个点之和为$0$。平面$x = 0$的像之和为$(1, 0, 0)$。
:::

::: hint exr:afg-helly-discs
如果这些圆盘相交，最左边的公共点要么是某个圆盘的最左点，要么是两个圆的交点。用一个小容差将这些点逐一与所有圆盘检验。
:::

::: hint exr:afg-mobius-areas
(1) 写出$X_i = A + y_i (B - A) + z_i (C - A)$，并展开$(X_2 - X_1) \times (X_3 - X_1)$。(2) 三条塞瓦线两两交于$(4 : 1 : 2)$、$(2 : 4 : 1)$和$(1 : 2 : 4)$，且行列式为$49 = 7^3 / 7$。
:::

::: hint exr:afg-helly-sharp
设$v_0, \dots, v_n$是$\mathbb{R}^n$的一个仿射基，设$F_i$是所有满足$j \ne i$的$v_j$的凸包，即与$v_i$相对的面。每$n$个面相交于一个顶点。属于所有面的点，其重心坐标全为$0$。
:::

::: hint exr:afg-radon-sharp
拉顿划分给出一个依赖关系$\sum_i c_i X_i = 0$，满足$\sum_i c_i = 0$。对于四个点且其中任意三点不共线的情形，这些依赖关系构成一条直线，并且没有$c_i$等于$0$，所以符号确定了划分。三个符号相同、一个符号不同，得到(a)；每类各两个，得到(b)。
:::
