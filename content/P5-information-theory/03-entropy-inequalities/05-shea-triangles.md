---
title: 数图中的副本
---

一个图有$m$条边。它最多能有几个三角形？完全图$K_5$有10条边和10个三角形。$K_{10}$有45条边和120个三角形。

一个三角形由它的三个顶点确定，三对顶点都是边。因此三角形就是有三个坐标的点，而投影是边的集合，如@fig:shea-triangle所示。

::: figure fig:shea-triangle {fig=p5-shea-triangle width=0.85}
顶点带顺序的三角形是点$(x, y, z)$。它的三个投影$(x, y)$、$(x, z)$、$(y, z)$是三条边，每条边都带方向。一个有$m$条边的图有$2m$个这样的点对，所以每个投影最多有$2m$个点。
:::

::: proposition prop:shea-triangles (三角形与边) {lean="none: not in Mathlib"}
一个有$m$条边的图最多有$\frac{\sqrt2}3 m^{3/2}$个三角形。
:::

::: proof
设$T$是三角形的个数，并设$T \ge 1$。设$A$是所有顶点三元组$(x, y, z)$的集合，其中$xy$、$xz$、$yz$都是边。三角形的三个顶点有6种顺序，所以$|A| = 6T$。$A$的三个投影中的每个，都落在数对$(x, y)$的集合里，其中$xy$是边。这个集合有$2m$个元素，每条边对应两个。@cor:shea-projections给出$(6T)^2 \le (2m)^3$。所以$T \le \frac{\sqrt8}6 m^{3/2} = \frac{\sqrt2}3 m^{3/2}$。
:::

对于$K_5$，上界是$14.9$，而三角形数是$10$；对于$K_{10}$，上界是$142.3$，而三角形数是$120$。对于$K_n$，三角形数除以上界为
$$ \frac{n (n - 1)(n - 2)}{(n (n - 1))^{3/2}} = \frac{n - 2}{\sqrt{n (n - 1)}} , $$
这趋近于 1。因此指数 $\frac32$ 或因子 $\frac{\sqrt2}3$ 都不能更小。

## 三种计数方法

对于代替三角形的另一种图$F$，我们必须说明我们要数的是什么。设$F$和$G$是图。

::: definition def:shea-homomorphism (同态与副本) {lean="none: Mathlib has homomorphisms as SimpleGraph.Hom and labeled copies as SimpleGraph.Copy"}
从$F$到$G$的一个*同态*是映射$\varphi : V(F) \to V(G)$，使得$F$的每条边$uv$对应$G$中的一条边$\varphi(u) \varphi(v)$。同态的个数记为$\hom(F, G)$。$F$在$G$中的一个*带标号副本*是一个单射同态。$F$在$G$中的一个*副本*是$G$的子图，且与$F$同构。
:::

如果$F$的两个顶点不相邻，它们在同一个同态下可以有相同的像。每个带标号副本的像是一个副本。每个副本恰好是$\operatorname{aut}(F)$个带标号副本的像，其中$\operatorname{aut}(F)$是从$F$到自身的同构数。因此
$$ \operatorname{aut}(F) \cdot (\text{number of copies}) = (\text{number of labeled copies}) \le \hom(F, G) . $$ {#eq:shea-copies}
对于三角形，所有顶点两两相邻，所以三种计数只相差因子6。对于圈$C_4$，该因子是8，而且到稀疏图的大多数同态不是单射。闭游走$x, y, x, z, x$就是其中之一。

## 带权重的覆盖

对于三角形，每条边在Shearer不等式中的权重都是$\frac12$。对于$F$，我们需要给边赋权重，使每个顶点得到的权重之和至少为1。

::: definition def:shea-cover (分数边覆盖) {lean="none: not in Mathlib"}
设$F$是一个图，其中每个顶点都在某条边上。$F$的一个**分数边覆盖**是函数$w$，给每条边赋一个数$w(e) \ge 0$，使得对每个顶点$v$都有$\sum_{e \ni v} w(e) \ge 1$。记$\rho(F)$为分数边覆盖的最小总权重$\sum_e w(e)$。
:::

最小总权重可以达到。如果覆盖$w$中某条边的权重大于1，可以把它降到1：这条边的两个端点处的权重和仍至少为1，而总权重会减小。所以只需考虑$[0, 1]^{E(F)}$中的覆盖。它们构成一个有界闭集，因为每个条件都是连续函数之间的弱不等式。该集合非空：每条边赋权重1就是一个覆盖，因为每个顶点都在某条边上。总权重是连续函数，所以它在这个集合上取到最小值（@thm:cpt-heine-borel，@thm:mcont-extreme-value）。

::: example ex:shea-covers (一些数值)
对所有顶点求和覆盖条件。每条边被计算两次，所以$2 \sum_e w(e) \ge |V(F)|$，从而$\rho(F) \ge \frac12 |V(F)|$。如果$F$的每个顶点度数相同，为$r \ge 1$，那么权重$\frac1r$使等号成立。所以由圈构成的图有$\rho(C_k) = \frac k2$，而顶点数满足$k \ge 2$的完全图有$\rho(K_k) = \frac k2$。

有$r$条射线的星形图有不同的值。每个外顶点只在一条边上，所以每条边权重至少为1，于是$\rho = r$。对于三条边的路径，两条外侧的边需要权重1，中间的边可以取权重0。所以$\rho = 2$。
:::

::: theorem thm:shea-friedgut-kahn (同态与边) {lean="none: not in Mathlib"}
设$F$是一个图，其中每个顶点都在某条边上，设$G$是一个有$m \ge 1$条边的图。则
$$ \hom(F, G) \le (2m)^{\rho(F)} . $$
所以$G$最多有$(2m)^{\rho(F)}/\operatorname{aut}(F)$个$F$的副本。
:::

::: proof
设$V(F) = [n]$，把同态$\varphi$写成向量$(\varphi(1), \ldots, \varphi(n))$。设$A$是这些向量的集合，则$|A| = \hom(F, G)$。如果$A$是空集，就没有什么可证的。设$w$是$F$的一个分数边覆盖，总权重为$\rho(F)$。

把$F$的边$e = \{i, j\}$看作集合$S_e$。投影$A_{S_e}$只包含$G$中相邻顶点对$(\varphi(i), \varphi(j))$，所以它最多有$2m$个元素。覆盖条件正是@cor:shea-projections第2部分的条件。因此
$$ \hom(F, G) \le \prod_{e} |A_{S_e}|^{w(e)} \le (2m)^{\sum_e w(e)} = (2m)^{\rho(F)} . $$
最后一个结论由@eq:shea-copies得出。
:::

::: example ex:shea-five-cycle (完全图中的圈)
从$C_5$到$K_5$的同态就是用5种颜色给5-圈着色，使相邻顶点颜色不同。这样的同态有$4^5 - 4 = 1020$个，而上界是$20^{5/2} = 1789$。程序试遍所有$5^5$个映射，得到1020个。对于4-圈，上界是$\hom(C_4, G) \le (2m)^2$。
:::

对每个$F$，指数$\rho(F)$都是最好的吗？Friedgut和Kahn证明了是的[@friedgutkahn1998]。对每个$F$，存在$c > 0$和$m_0$，使得对每个$m \ge m_0$，都有某个边数不超过$m$的图，它至少含$c \, m^{\rho(F)}$个$F$的副本。证明见Galvin的讲义[@galvin2014，第4节]。对于正则$F$，完全图$K_n$说明了这一点：它有$m \approx \frac{n^2}2$条边，约有$n^k = n^{2 \rho(F)}$个带标号副本，其中$k = |V(F)|$。对于有$r$条射线的星形图，取一个大的星形图：它约有$m^r$个带标号副本。

::: check chk:shea-triangles
1. 求在三角形的一个顶点处再加一条边所成的图，并求它的$\rho$及其上界@thm:shea-friedgut-kahn。
2. 为何该定理要求$F$的每个顶点都位于一条边上？
3. 从$C_4$到具有一条边的图的同态有多少个？与上界比较。
:::
