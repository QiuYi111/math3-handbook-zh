---
title: 在细长矩形上取平均值
---

## 同时处理所有方向

第1.7节中的极大函数$M_a f(x)$是所有包含$x$的开矩形的$|f|$平均值的上确界，这些矩形的边可取任意方向。由@prop:hmx-all-directions可知，当$p \le 2$时，它在$L^p$上无界。那里的原因是$M_a f$在远处的取值很大。树则给出了一个局部原因，它对所有$p < \infty$都适用。

::: theorem thm:hkk-rectangles (各个方向上的矩形) {lean="none: new; Mathlib has no maximal function over rectangles"}
对于$1 \le p < \infty$，不存在常数$C$使得$\lVert M_a f \rVert_p \le C \lVert f \rVert_p$对所有$f \in L^p(\mathbb{R}^2)$成立。即使我们仅允许一个固定圆盘内紧子集的指示函数，也不存在这样的常数。
:::

设$f$为树的指示函数。围绕$T_j$及其反射$R_j$的一个细长矩形在$T_j$中占据大部分。因此$M_a f$在$R_j$上较大，且集合$R_j$互不相交。

::: proof
设$T$的顶点为$(-\frac12, 0)$、$(\frac12, 0)$和$(0, 1)$。对于$\varepsilon > 0$，设$T_1, \dots, T_N$满足$N = 2^k$，是关于$T$的一棵树，其并集$E$的面积小于$\varepsilon$。$T_j$的底边长度为$w = \frac1N \le \frac12$。设$u$是从$T_j$的底边中点到顶点$V_j$的向量，并设$h = (1, 0)$。则$|u| \le \frac{\sqrt5}{2}$，且
$$ T_j \cup R_j \subset \big\{ V_j + \tau u + s h : |\tau| \le 1 , \ |s| \le \tfrac w2 \big\} . $$ {#eq:hkk-parallelogram}
这个平行四边形位于一个矩形内，且该矩形有一边与$u$平行。矩形的另一边至多为$w$，与$u$平行的边至多为$\sqrt5 + w < 2.8$。因此，该平行四边形位于一个面积至多为$3w$的开矩形内。对于$x \in R_j$，这个矩形包含$x$和$T_j$，且$|T_j| = \frac w2$。所以
$$ M_a 1_E(x) \ge \frac{w/2}{3w} = \frac16 \qquad \Big( x \in \bigcup_j R_j \Big) . $$ {#eq:hkk-one-sixth}
由@lem:hkk-reach可知，$R_j$互不相交，因此它们的并集面积为$|T| = \frac12$。故$\lVert M_a 1_E \rVert_p^p \ge \frac12 \, 6^{-p}$，而$\lVert 1_E \rVert_p^p < \varepsilon$。所有集合均位于一个圆盘内，且$\varepsilon$是任意的。
:::

::: example ex:hkk-growth (范数增长的速度)
取具有比值@exr:hkk-best-ratio的树。它的面积最多为$\frac{2}{k+2} |T|$，而$R_j$共同拥有面积$|T|$。因此@eq:hkk-one-sixth给出
$$ \frac{\lVert M_a 1_E \rVert_p}{\lVert 1_E \rVert_p} \ge \frac16 \Big( \frac{k+2}{2} \Big)^{1/p} . $$ {#eq:hkk-growth}
对于$p = 2$和$k = 10$，右边为$\frac{\sqrt6}{6} = 0.408$。这不能说明什么，因为在$E$的内部有$M_a 1_E = 1$，所以商至少为$1$。只有当$k > 70$时，右边才大于$1$，也就是说，细三角形多于$2^{70}$时才会如此。因此，计算机上的小规模实验无法表明$M_a$是无界的。就方向数$N = 2^k$而言，这个界具有量级$(\log N)^{1/p}$。
:::

@thm:hmx-strong的强最大函数在$p > 1$上是有界的。差异在于方向的数量。对于仅包含$N$个细长三角形的树，仅使用了$N$个方向，且界必须随$N$增长。下一节对平面上一个相关的最大函数进行界定，在那里$p = 2$的增长仅是对数的幂。

## 尼科迪姆集

也有一个类似的集合用于求导。

::: definition def:hkk-nikodym (尼科迪姆集) {lean="none: Mathlib has no Nikodym sets"}
若一个集合$N \subseteq [0, 1]^2$的面积为$1$，且具有下面的性质，就称它为**尼科迪姆集**：对每一个$x \in N$，都存在一条直线$\ell_x$，使得$\ell_x \cap N = \{x\}$。
:::

尼科迪姆于1927年证明了这样的集合存在@nikodym1927。我们不加证明地陈述这一点。这有一个奇特的推论。取一个面积大于$\frac12$的紧集$F \subset N$，并令$x \in F$。围绕$x$的$\ell_x$线段长度为$r$，它与$F$只相交于$x$。以该线段为中心、宽度趋于$0$的矩形，包含的$F$越来越少：对每一个$\eta > 0$，这些细长矩形只在距$x$不超过$\eta$的范围内与$F$相交。因此，这些矩形上$1_F$的平均值趋于$0$，尽管$1_F(x) = 1$。对于任意方向上的细长矩形，勒贝格定理在$F$的每一点都失效。由@cor:hmx-strong-differentiation可知，这种情况在两个方向上不会发生。

::: check chk:hkk-rectangles
1. $M_a$在$L^\infty(\mathbb{R}^2)$上的范数是多少？
2. 证明：对于$p < \infty$，也不存在界$|\{M_a f > \beta\}| \le C \beta^{-p} \lVert f \rVert_p^p$。
3. 证明中为何使用三角形$T_j$是细的这一性质？
:::
