---
title: 全纯映射
---

若一个映射在两个黎曼曲面的坐标图中都是全纯的，则它是全纯映射。本节证明，这样的映射在每一点附近都形如$z \mapsto z^k$，推出它对紧致曲面的结论，并求出$\mathbb{P}^1$和$\mathbb{C}$的自同构。

## 全纯映射与局部正规形

::: definition def:rsurf-holomorphic-map (全纯映射)
设$X$和$Y$为黎曼曲面。连续映射$F \colon X \to Y$称为**全纯映射**，如果对$X$的每个坐标图$\varphi \colon U \to V$和$Y$的每个坐标图$\psi \colon U' \to V'$，$\psi \circ F \circ \varphi^{-1}$在$\varphi(U \cap F^{-1}(U'))$上全纯。**双全纯映射**是双射的全纯映射，且其逆映射全纯。$X$的自同构是$X$到自身的双全纯映射；自同构在复合下构成群$\operatorname{Aut}(X)$。
:::

::: lean def:rsurf-holomorphic-map
:::

与函数的情形一样，只需检查$X$的一个图册和$Y$的一个图册即可。$X$上的全纯函数是到$\mathbb{C}$的全纯映射；全纯映射的复合仍是全纯的。$X$的坐标图是到$\mathbb{C}$中开集的双全纯映射。商映射$\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$是全纯的；@ex:rsurf-cylinder的映射$E$也是全纯的，而且是双全纯的。

若一个全纯映射$F$在$X$的一个非空开集上为常数，则它是常数映射。事实上，设$q$为该值，并设$A$是$F^{-1}(q)$的内部。若$x$位于$A$的闭包内，则由连续性，$F(x) = q$。在$x$和$q$处的局部坐标图中，函数$\psi \circ F \circ \varphi^{-1}$在一个圆盘的开子集上为常数，因而由@thm:cif-identity可知它在该圆盘上为常数。所以$A$既开又闭；又因$X$连通，所以$X$。

::: theorem thm:rsurf-local-normal-form (局部正规形)
设$F \colon X \to Y$是非恒定的全纯映射，且$p \in X$。存在唯一的整数$k \ge 1$，以及以$p$为中心的坐标图$z$和以$F(p)$为中心的坐标图$w$，使得$F$表示为
$$ w = z^k $$ {#eq:rsurf-normal-form}
在这些坐标图中，除$F(p)$外，$F(p)$附近的每个点在$p$附近恰好有$k$个原像。
:::

::: proof
取以$p$为中心的坐标图$\varphi$和以$F(p)$为中心的坐标图$w$，并设$g = w \circ F \circ \varphi^{-1}$在$0$附近。则$g(0) = 0$，且由上一段，$g$在$0$附近不是常数。因此$g$在$0$处有某个$k \ge 1$阶零点。由@thm:argp-local-form，在$0$附近的一个圆盘上$g = h^k$，且$h(0) = 0$、$h'(0) \ne 0$。所以$h$在更小的圆盘上是单叶的，由@thm:argp-inverse其逆全纯，而$z = h \circ \varphi$是以$p$为中心的坐标图。若$u = \varphi(x)$，且$z = h(u)$，则$w(F(x)) = g(u) = h(u)^k = z^k$，即@eq:rsurf-normal-form。在$0$附近的点$w_0 \neq 0$恰有$k$个原像$z$，满足$z^k = w_0$，且都在$0$附近。这个数与坐标图的选择无关，所以$k$唯一。
:::

::: lean thm:rsurf-local-normal-form
:::

@fig:rsurf-local-form展示了$k = 3$的情形。

::: figure fig:rsurf-local-form {fig=g6-rsurf-local-form width=0.9}
局部正规形$w = z^3$。(a) $z$圆盘的三个角为$2 \pi / 3$的扇形，每个都映到$w$圆盘去掉一条射线后的整个区域，以及点$w_0 = 0.5 i$的三个原像。(b) $w$圆盘上的$w_0$。以$0$为中心的小圆（位于$z$圆盘内）映为一个绕$0$转三圈的圆。
:::

形式@eq:rsurf-normal-form是$F$在$p$处的**局部正规形**，整数$k$是$F$在$p$处的重数。在坐标图中，它是$g$在$0$处的零点阶数，所以恰好在$g'(0) \neq 0$时它为$1$。第 2 章统计满足$k > 1$的点。单叶的全纯映射在每一点都有$k = 1$，因此是局部双全纯映射；由@thm:argp-inverse，其逆在坐标图中是全纯的。所以双射的全纯映射是双全纯的。

## 推论

::: theorem thm:rsurf-open-mapping (开映射定理)
一个非常数的全纯映射$F \colon X \to Y$是开映射。
:::

::: proof
设$W \subseteq X$是开集，且$p \in W$。在@thm:rsurf-local-normal-form的坐标卡中，盘$|z| < r$位于$W$内，这个盘的像是盘$|w| < r^k$。因此，$F(p)$的邻域包含于$F(W)$中。
:::

::: lean thm:rsurf-open-mapping
:::

::: proposition prop:rsurf-onto (从紧致曲面出发的映射)
设$X$为紧集，且$F \colon X \to Y$为全纯且非常数。则$F$是满射，且$Y$为紧集。
:::

::: proof
像$F(X)$由@thm:rsurf-open-mapping是开集。它有紧性，所以在豪斯多夫空间$Y$中是闭集。它非空，而$Y$连通，所以$F(X) = Y$；并且$Y$是$X$的连续像，所以是紧的。
:::

::: lean prop:rsurf-onto
:::

该命题再次给出@thm:rsurf-compact-constant，因为$\mathbb{C}$不是紧致的。它还表明，从$\mathbb{P}^1$或一个环面出发的非常数全纯映射只能映射到紧致曲面。

::: proposition prop:rsurf-meromorphic-maps (亚纯函数是映射到球面上的函数) {lean="none: the statement is about maps to the Riemann sphere, which Mathlib does not make a complex manifold"}
设$X$是一个黎曼曲面。在$f$的极点处令$F(p) = \infty$，就得到从$X$上的亚纯函数$f$到非恒等于常数$\infty$的全纯映射$F \colon X \to \mathbb{P}^1$的一个双射。
:::

::: proof
设$f$是亚纯函数，极点为$P$。映射$F$是连续的，因为在每个极点处$|f(x)| \to \infty$成立。在$P$之外，于@eq:rsurf-sphere-charts的坐标图$\varphi_0$中，$F$是$f$。在极点$p$附近，于坐标图$\varphi_1$中，它表现为$1/f$，这在$p$附近是全纯的，且在$p$处取值为$0$。因此$F$是全纯的。反之，设$F$是全纯函数且不为常数$\infty$。根据@thm:rsurf-local-normal-form段前文，$F$在任何开集上都不是$\infty$，且由局部正规型可知集合$P = F^{-1}(\infty)$无极限点。函数$f = F$在$X \setminus P$上是全纯的，在$p \in P$附近函数$1/f = \varphi_1 \circ F$是全纯的且在$p$处有零点。因此$f$在$p$处有一个极点。
:::

在紧致曲面上，一个亚纯函数$X$取遍$\mathbb{P}^1$中的每一个值，除非它是常数，依据@prop:rsurf-onto。一个有理函数$p/q$是全纯映射$\mathbb{P}^1 \to \mathbb{P}^1$，依据@prop:rsurf-sphere-functions。

## 自同构

::: theorem thm:rsurf-automorphisms (最简单曲面的自同构) {lean="none: part 1 needs the Riemann sphere as a complex manifold, which Mathlib does not have, and Mathlib does not describe all the automorphisms of the plane and of the disc"}
1. $\mathbb{P}^1$的自同构是莫比乌斯映射$z \mapsto (az + b)/(cz + d)$，其中$ad - bc \neq 0$。
2. $\mathbb{C}$的自同构是形式为$z \mapsto az + b$的映射，满足$a \neq 0$。
3. $\mathbb{D}$的自同构是形如$e^{i \theta} (z - a)/(1 - \bar{a} z)$的映射，其中$a \in \mathbb{D}$和$\theta \in \mathbb{R}$；$H$的自同构是形如$(az + b)/(cz + d)$的映射，其中$a, b, c, d$为实数，且$ad - bc = 1$。
:::

::: proof
部分2：设$F$是$\mathbb{C}$的一个自同构，即单射的整函数。假设$F$在$\infty$处有本性奇点。由@thm:rsurf-open-mapping，集合$F(\{ |z| < 1 \})$是开的且非空。把@thm:laur-casorati-weierstrass用于$F(1/w)$，可知集合$F(\{ |z| > 1 \})$是稠密的，所以它和$F(\{ |z| < 1 \})$相交。这与单射性矛盾。因此$\infty$是极点，因为$F$不是常数；再由@thm:laur-entire-polynomial，$F$是某个次数为$m \ge 1$的多项式。若$m \ge 2$，则$F'$有零点$z_0$，且$F$在$z_0$处的重数至少为$2$。由@thm:rsurf-local-normal-form，$F$便在$z_0$附近不是单射。所以$m = 1$。反之，每个满足$a \ne 0$的映射$az + b$都有逆$(w - b)/a$。

部分1：莫比乌斯映射$T$是有理函数，所以是到$\mathbb{P}^1 \to \mathbb{P}^1$的全纯映射。由@thm:conf-mobius-group，它的逆也是莫比乌斯映射，所以$T$是自同构。设$F$是$\mathbb{P}^1$的自同构，并选取莫比乌斯映射$T$，使$T(F(\infty)) = \infty$；当$F(\infty) \neq \infty$时，可按$T(z) = 1/(z - F(\infty))$选取。则$T \circ F$固定$\infty$，所以它把$\mathbb{C}$双全纯地映到$\mathbb{C}$。由部分2，$T \circ F(z) = az + b$，而$F = T^{-1} \circ (az + b)$是莫比乌斯映射。

部分3：$\mathbb{D}$和$H$各只有一个坐标图，所以它们的自同构就是N5中的双全纯映射。这些映射已在@thm:conf-disc-automorphisms和@prop:conf-half-plane-automorphisms中求出。
:::

所以由@thm:conf-mobius-group，$\operatorname{Aut}(\mathbb{P}^1)$是可逆的$2 \times 2$复矩阵构成的群对非零标量取商。它在三个不同点的三元组上传递地作用。群$\operatorname{Aut}(\mathbb{D})$和$\operatorname{Aut}(H)$由凯莱映射$z \mapsto (z - i)/(z + i)$共轭，该映射把$H$双全纯地映到$\mathbb{D}$。读过G2的读者知道，它们是双曲平面中保持定向的等距变换群。第9章将证明每个单连通黎曼面是$\mathbb{P}^1$、$\mathbb{C}$或$\mathbb{D}$，第10章研究$\mathbb{D}$对这些自同构群的商。

::: check chk:rsurf-maps
1. 找出坐标图，使得$F(z) = z^2 + z$在$p = -\frac{1}{2}$附近等于$w = z^2$；并求出$\mathbb{C}$上每一点处的$k$。
2. 找出将$0, 1, \infty$映射到$1, \infty, 0$的莫比乌斯变换，并验证它在$\operatorname{Aut}(\mathbb{P}^1)$中的阶为$3$。
3. 证明$z \mapsto e^z$是到$\mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$的全纯映射，且在每个非单射点处$k = 1$。
:::
