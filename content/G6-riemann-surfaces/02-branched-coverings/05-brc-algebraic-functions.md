---
title: 代数函数的黎曼面
---

方程$F(x, y) = 0$使$y$成为$x$的多值函数。N5 沿路径延拓函数元素，并把结果描绘成平面上的曲面（@sec:gz-monodromy）。本节为代数函数构造这个曲面，并将它补全为紧黎曼面，使$x$和$y$在其上为亚纯函数。然后证明光滑平面曲线连通，并求其亏格。

## 良点上的覆盖

设
$$ F(x, y) = a_0(x) y^n + a_1(x) y^{n-1} + \dots + a_n(x) $$ {#eq:brc-algebraic}
在$\mathbb{C}[x, y]$中不可约，其中$n \ge 1$，$a_0 \ne 0$。那么$F$作为系数在$\mathbb{C}[x]$中、以$y$为变量的多项式是本原的，因此在$\mathbb{C}(x)[y]$中不可约（@prop:pring-irreducible-over-fraction-field）。导数$F_y$不为$0$，且关于$y$的次数更低，所以$F$和$F_y$在$\mathbb{C}(x)[y]$中无公因式。由$\mathbb{C}(x)[y]$中的欧几里得算法（@prop:ufd-pid-bezout），消去分母后，
$$ A F + B F_y = D(x) $$ {#eq:brc-discriminant}
其中$A, B \in \mathbb{C}[x, y]$，$D \in \mathbb{C}[x]$非零，它起判别式的作用。设$S$为多项式$a_0$的零点，以及满足$F(x_0, y)$和$F_y(x_0, y)$有公共根的$x_0$组成的集合。由@eq:brc-discriminant知，这样的$x_0$是$D$的零点，所以$S$是有限集。对$x_0 \notin S$，多项式$F(x_0, y)$的次数为$n$，且有$n$个单根。

设$X_0$为满足$F(x, y) = 0$且$x \notin S$的点$(x, y) \in \mathbb{C}^2$的集合。由于在$X_0$上有$F_y \ne 0$，如@thm:rsurf-affine-curve中那样，它是以$x$为每点附近坐标卡的黎曼面。在$F(x_0, y)$的每个根$y_j$附近，隐函数定理给出圆盘$\Delta$（以$x_0$为中心）上的全纯函数$y_j(x)$，满足$y_j(x_0) = y_j$。当$\Delta$很小时，对每个$x \in \Delta$，$n$个值$y_j(x)$是$F(x, y)$的互不相同的根，因此它们就是其全部根。于是$x^{-1}(\Delta)$是$y_j$的$n$个图像的不相交并，且$x \colon X_0 \to \mathbb{C} \setminus S$是$n$叶覆叠映射。

每一对$(y_j, \Delta)$是一个函数元素（@def:gz-function-element）。$X_0$中的路径投影为$\mathbb{C} \setminus S$中的路径，沿它得到的函数元素构成沿该路径的解析延拓（@def:gz-continuation-path）。因此，@cor:covr-path-lifting中路径的提升就是根$y$的解析延拓；单值性定理（@thm:gz-monodromy）说的是同伦路径有相同的提升。

## 填补穿孔

在$S$中某点附近的小穿孔圆盘上，或在$\infty$附近，覆盖是覆盖映射$t \mapsto t^k$的无交并，这是去心圆盘覆盖的一个事实。

去心圆盘$D^\ast = \{ 0 < |w| < \delta \}$的基本群是$\mathbb{Z}$，而$\mathbb{Z}$有一个指数为$k$的子群，即$k \mathbb{Z}$。映射$t \mapsto t^k$是从$\{ 0 < |t| < \delta^{1/k} \}$到$D^\ast$的$k$叶连通覆叠，见@ex:covr-sheets-examples。由@thm:covr-classification，$D^\ast$的每个$k$叶连通覆叠都与它同构。如果这个覆叠是全纯局部同胚，那么同构映射$t$是全纯的，因为局部上$t$是$w^{1/k}$的一个分支与覆叠映射的复合。

::: theorem thm:brc-algebraic-function (代数函数的曲面) {lean="none: Mathlib does not build a compact Riemann surface by gluing discs over the branch points and over infinity"}
设$F$如@eq:brc-algebraic所述，且不可约。存在一个紧黎曼面$X$，它包含$X_0$作为开集，且余集有限，使得$x$与$y$可以延拓为$X$上的亚纯函数，并满足$F(x, y) = 0$。函数$x \colon X \to \mathbb{P}^1$的度为$n$，它的分支点位于$S \cup \{ \infty \}$。
:::

::: proof
*连通性。* 设$X_1$是$X_0$的一个连通分支。它既开又闭，所以$x$限制为覆叠$X_1 \to \mathbb{C} \setminus S$，其叶数为某个数$k$（@lem:covr-sheets-constant）。设$c_1, \dots, c_k$是在$X_1$中$x$上方的$y$的$k$个取值的基本对称函数。它们在$\mathbb{C} \setminus S$上全纯，因为局部上它们是函数$y_j$的$k$的多项式。满足$|y| \ge 1$的$F(x, y)$的根满足$|y| \le \sum_{i \ge 1} |a_i(x) / a_0(x)|$，这是将@eq:brc-algebraic除以$a_0 y^{n-1}$得到的。所以每个根在$s \in S$附近至多像$|x - s|^{-1}$的幂那样增长，在$\infty$附近至多像$|x|$的幂那样增长，$c_j$也是如此。对$(x - s)^N c_j$应用@thm:laur-riemann-removable，可得$c_j$在$\mathbb{P}^1$上亚纯，因而是有理函数（@thm:laur-rational）。关于$\mathbb{C}(x)[y]$的多项式$P = y^k - c_1 y^{k-1} + \dots \pm c_k$对每个$x \notin S$都有$k$个不同的根，且这些根都是$F$的根。所以$F$除以$P$的余式为零，$P$在$\mathbb{C}(x)[y]$中整除$F$。由于$F$在那里不可约，故$k = n$且$X_1 = X_0$。

*新点处的坐标卡。* 设$s \in S \cup \{ \infty \}$，并设$w = x - s$，或当$s = \infty$时设$w = 1/x$；又设$D^\ast$是去心圆盘$0 < |w| < \delta$，其中不含$S$的任何点。$D^\ast$在$X_0$中的原像是$n$叶覆叠，所以它有有限多个连通分支，叶数分别为$k_1, \dots, k_r$，且满足$k_1 + \dots + k_r = n$。由这一事实，每个分支上都有全纯坐标$t$，满足$w = t^{k_i}$和$0 < |t| < \delta^{1/k_i}$。在每个分支上，于$t = 0$处添加一个点，并给它坐标卡$t$。对每个$s$都这样做。所得$X$具有全纯图册，因为新坐标卡在远离$t = 0$的地方与旧坐标卡一致。它是豪斯多夫空间：连续映射$x$能分开$x$取值不同的点，而同一$s$上方的两个新点位于不同的连通分支中。

*紧致性。* 从$\mathbb{P}^1$中去掉以$S \cup \{ \infty \}$中的点为中心的圆盘的开圆盘，其余部分记作$K$。则$K$可被有限多个闭圆盘覆盖，每个闭圆盘都在一个均匀覆叠的圆盘内，因此$x^{-1}(K)$是有限多个闭圆盘的并，是紧的。$X$的其余部分落在有限多个闭圆盘$|t| \le r$内。所以$X$是紧的，并且是连通的，因为$X_0$在它里面稠密。

*函数。* 在新点处的坐标卡$t$中，$x = s + t^{k_i}$，或当$s = \infty$时$x = t^{-k_i}$，所以$x$是亚纯的，且$e = k_i$。对根的界给出在$t = 0$附近$|y| \le C |t|^{-M}$，其中$C$和$M$适当，所以$t^M y$有界，且$y$在$t = 0$处至多有极点（@thm:laur-riemann-removable）。亚纯函数$F(x, y)$在稠密集$X_0$上为零，所以它恒等于$0$。在$\mathbb{C} \setminus S$上方，$x$的纤维有$n$个点，且$e = 1$，所以$\deg x = n$。
:::

::: definition def:brc-algebraic-function (代数函数的黎曼面) {lean="none: the definition uses the surface that the theorem on algebraic functions builds, which Mathlib does not have"}
@thm:brc-algebraic-function的曲面$X$，连同函数$x$和$y$，是由$F(x, y) = 0$定义的、关于$x$的**代数函数$y$的黎曼面**。
:::

它在保持$x$和$y$的双全纯映射下唯一。这就兑现了N5第12章的承诺。$y^2 = x^5 - 1$的曲面是第2.1节中的曲面，其中$S$是五个五次单位根，并且在$\infty$上方有一个点。

## Puiseux级数

在新点附近，坐标卡$t$满足$t^{k} = x - s$，且$y$是关于$t$的洛朗级数，只有有限个负幂项。记$t = (x - s)^{1/k}$，得到
$$ y = \sum_{j \ge -M} c_j \, (x - s)^{j/k} , $$ {#eq:brc-puiseux}
一个Puiseux级数。根$(x - s)^{1/k}$的$k$种选取给出该分支上$s$附近$y$的$k$个值，而绕$s$一圈的环路以$k$-循环置换它们，正如@prop:brc-monodromy-product的第1部分所述。

::: example ex:brc-cusp (曲线 $y^3 = x^2$)
对$F = y^3 - x^2$，系数$a_0$为$1$，且$F = F_y = 0$只在$(0, 0)$处成立，所以$S = \{ 0 \}$。绕$x = 0$一圈的环路将$x^{2/3}$乘以$e^{4 \pi i / 3}$，所以它以$3$-循环置换$y$的三个值（@fig:brc-puiseux），并且去心圆盘的原像是连通的。所以$X$在$0$上方有一个点，其坐标卡为$t = x^{1/3}$，且在该点$y = t^2$。同样，$X$在$\infty$上方有一个点，且$e = 3$。由@eq:brc-riemann-hurwitz，$2g - 2 = 3(-2) + 2 + 2$，所以$g = 0$。事实上，$t \mapsto (t^3, t^2)$将$\mathbb{P}^1$映到$X$上，并且是双全纯的。仿射曲线在原点奇异，而这个新点消解了尖点。
:::

::: figure fig:brc-puiseux {fig=g6-brc-puiseux width=0.7}
$y = x^{2/3}$在圆周$|x| = 1$上的三个分支：三个值的虚部，以$x$的角$\theta$从$0$到$2 \pi$画出。每个分支都在下一个分支开始的地方结束，所以$x$转一圈就循环置换它们。
:::

## 平面曲线

::: proposition prop:brc-plane-curve-genus (平面曲线的亏格) {lean="none: the proof needs the Riemann-Hurwitz formula and the genus of a compact surface, which Mathlib does not have"}
一条次数为$d \ge 1$的光滑平面曲线$C \subset \mathbb{P}^2$是连通的，其亏格为$(d - 1)(d - 2)/2$。
:::

::: proof
设$F$是$C$的齐次多项式。坐标的线性变换是$\mathbb{P}^2$的自同构，它把$C$双全纯地映到同次数的光滑平面曲线上。所以我们可以取点$O \notin C$为$(0 : 1 : 0)$，于是$y^d$的系数$F(0, 1, 0)$不为$0$。映射$\pi(x : y : z) = (x : z)$在$C$上有定义，因为$O \notin C$，并且如第2.1节所述是全纯的。

*连通性。* 由@exr:rsurf-irreducible，$F$不可约。由于$F(0, 1, 0) \ne 0$，$z$不整除$F$，所以$f(x, y) = F(x, y, 1)$不可约，关于$y$的次数为$d$，且首项系数为常数。由@thm:brc-algebraic-function证明中的连通性一步，$C$中位于$\mathbb{C} \setminus S$上方的点构成连通集$X_0$。$C$的其余部分是$\pi$的有限个有限纤维，且$C$没有孤立点。所以$X_0$稠密，$C$连通。

局部形式。在坐标图$z = 1$中，设$p = (x_0, y_0)$位于$C$上。当$f_y(p) \ne 0$时，$x$是坐标图且$e_p = 1$。当$f_y(p) = 0$时，光滑性给出$f_x(p) \ne 0$，因此$y$是坐标图，且$x = x_0 + \varphi(y)$与$e_p = \operatorname{ord}_{y_0} \varphi$。对$f(x_0 + \varphi(y), y) = 0$求导得
$$ f_y = -f_x \, \varphi'(y) \quad \text{on } C \text{ near } p . $$ {#eq:brc-polar}
所以两种情形下，$f_y$作为$C$上的函数，在$p$处有$e_p - 1$阶零点。特别地，$p$不是分支点，当且仅当$y_0$是$f(x_0, t)$的单根。坐标卡$x = 1$给出同样结论，只需把$x$换成$z$。

*计数。* 由于$\pi$只有有限个分支点，我们可以改变坐标$x, z$，使$(1 : 0)$不是分支点。于是$F(1, t, 0)$是关于$t$的$d$次多项式，有$d$个单根，所以$(1 : 0)$上方的纤维有$d$个点，且$\deg \pi = d$。在每个点上$F_y \ne 0$，而$z$是坐标卡，且其上有一个单零点。函数$G = F_y(x, y, z) / z^{d - 1}$在$C$上亚纯。在$z \ne 0$的地方它等于$f_y$，并且在$(1 : 0)$上方的$d$个点处各有$d - 1$阶极点。所以$G$有$d(d - 1)$个极点。当$d \ge 2$时它是非常值的，所以由第2.2节它有同样多的零点；当$d = 1$时它是非零常数，既无零点也无极点。所有分支点都在$z \ne 0$处，所以它们给出$\sum_p (e_p - 1) = d(d - 1)$。现在由@eq:brc-riemann-hurwitz得$2g - 2 = -2d + d(d - 1)$。@exr:brc-plane-curve要求写出细节。
:::

对于费马曲线$C_d$，第2.1节找到了$n = d$和$d$个分支点，具有$e = d$，因此$2g - 2 = d(-2) + d(d - 1)$，正如命题所述。三次曲线的亏格为$1$，四次曲线的亏格为$3$，克莱因四次曲线$x^3 y + y^3 z + z^3 x = 0$的亏格也是@prop:rsurf-fermat-klein-smooth。由于没有平面次数能给出亏格$2$，因此$y^2 = x^5 - 1$的曲面不是光滑的平面曲线。

::: check chk:brc-algebraic-functions
1. 求 $S$ 对 $F = y^2 - x(x - 1)$ 的值，以及该曲面在 $\infty$ 上的点。
2. 为什么排除$F = y^2 - x^2$？该构造对它给出什么结果？
3. 写出$y^2 = x^3$在$x = 0$附近的根的Puiseux级数，以及$y^2 = x^5 - 1$在$x = 1$附近的一个根的级数的前两项。
:::
