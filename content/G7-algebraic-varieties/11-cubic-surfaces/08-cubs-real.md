---
title: 实直线与特殊曲面
---

## 实数域上的曲面

设$F$是一个次数为$3$、系数为实数、在$\mathbb{C}$上光滑的形式。该曲面有$27$条复直线。其中有多少条具有实方程？

::: theorem thm:cubs-real (实直线) {lean="none: Mathlib has no real lines on real cubic surfaces with the topology of the space of these surfaces, so this count has no statement there"}
系数为实数的光滑三次曲面有$27$、$15$、$7$或$3$条实直线。这四个数都会出现。
:::

兰兰详细研究了这些曲面@segre1942。@exr:cubs-real-lines给出了不存在其他数的证明。本文表明这四个数是存在的。取六个处于一般位置的三次曲线上的点，使得$r$对点被复共轭交换，其余$6 - 2r$个点是实数点。这样的点存在，因为一般位置的条件仅排除了除$0$外有限个多项式的零点。经过这些点的三次曲线的空间$W$具有实系数基。因此该曲面有实方程。共轭作用在施莱夫利记号上的方式如同六点的置换。实直线是$6 - 2r$条$a_i$，共有$b_i$条，以及具有两个实点或一对被交换的点的$c_{ij}$。在所有这些中是
$$ 2(6 - 2r) + \binom{6 - 2r}{2} + r = 27, \ 15, \ 7, \ 3 \qquad \text{for } r = 0, 1, 2, 3 . $$ {#eq:cubs-real-count}

::: example ex:cubs-real-family (四个数的同一族)
设$\alpha, \gamma \ne 0$为实数，考虑曲面
$$ \alpha(x^3 + y^3) + \gamma(z^3 + w^3) = (x + y + z + w)^3 . $$ {#eq:cubs-real-family}
它包含直线$x + y = z + w = 0$。程序借助@sec:cubs-planes中的五个平面找出其余直线。配对$(\alpha, \gamma) = (1, 1)$、$(\frac{1}{2}, 3)$、$(2, 5)$、$(5, 5)$分别给出$27$、$15$、$7$和$3$条实直线（@fig:cubs-real）。
:::

::: figure fig:cubs-real {fig=g7-cubs-real width=0.85}
@eq:cubs-real-family族中的四个实三次曲面及其所有实直线：$27$、$15$、$7$和$3$。图中只画了球内的部分。
:::

## Clebsch曲面

当$(\alpha, \gamma) = (1, 1)$时，曲面有一个更对称的形式，用了五个坐标。

::: definition def:cubs-clebsch (Clebsch对角曲面)
设$\operatorname{char} k \ne 3, 5$。**Clebsch对角曲面**是所有满足下列条件的点$[x_0 : \dots : x_4] \in \mathbb{P}^4$构成的集合：
$$ x_0 + x_1 + x_2 + x_3 + x_4 = 0 , \qquad x_0^3 + x_1^3 + x_2^3 + x_3^3 + x_4^3 = 0 . $$ {#eq:cubs-clebsch}
:::

::: lean def:cubs-clebsch
:::

第一个方程描述$\mathbb{P}^3$，所以这是一个三次曲面。它是光滑的：在奇点处，第二个方程的导数$3x_i^2$都相等，所以经缩放后$x_i = \pm 1$。五个符号之和是$\pm 1$、$\pm 3$或$\pm 5$，而它在$k$中不为$0$。在特征$5$时，点$[1 : 1 : 1 : 1 : 1]$是奇点；在特征$3$时，第二个方程是第一个方程的立方。

::: proposition prop:cubs-clebsch (Clebsch曲面的直线) {lean="none: the 27 lines of the Clebsch surface need the solution of the equations of a line in the surface, a computation that Mathlib does not give as a short proof"}
设$\rho \in k$满足$\rho^2 + \rho = 1$。Clebsch对角曲面的$27$条直线是

- $15$条直线$x_i + x_j = x_k + x_l = x_m = 0$，其中$i, j, k, l, m$是五个下标按某种次序的排列；
- 把满足$x_{i - 1} + x_{i + 1} = \rho x_i$（对所有$i$，下标模$5$）的直线，经坐标置换得到$12$条直线。

在$\mathbb{R}$上，所有$27$条直线都是实的。
:::

::: proof
在第一类直线上，坐标及其立方两两抵消。这样的直线有$5 \cdot 3 = 15$条。设$\zeta \ne 1$是$1$的一个五次单位根。则$\zeta + \zeta^{-1}$是$\rho^2 + \rho = 1$的根，我们选取$\zeta$，使它等于$\rho$。满足$x_i = s\zeta^i + t\zeta^{-i}$的点构成一条直线，它满足$x_{i - 1} + x_{i + 1} = \rho x_i$。当$5$不整除$n$时，有$\sum_i \zeta^{ni} = 0$。第一个方程需要这一条件，其中$n = \pm 1$。立方$(s\zeta^i + t\zeta^{-i})^3$中只含幂次$\zeta^{\pm 3i}$和$\zeta^{\pm i}$，所以第二个方程也成立。

一次置换把五个下标按另一种顺序排在一个圆上。在旋转和反射下，这样的圆有$5!/10 = 12$个。在这样的直线上，任意两个坐标都不成比例，所以它不属于第一类。这条直线决定了这个圆：与$i$相邻的下标是唯一一对满足$x_j + x_k = \rho x_i$的$j, k$。对其余两个下标，坐标之和为$-(1 + \rho)x_i$，且$-(1 + \rho) \ne \rho$，因为$\operatorname{char} k \ne 5$。如果只有$j$与$i$相邻，那么$x_j + x_k = \rho x_i$会使$x_k$等于另一个相邻点的坐标，但任意两个坐标都不成比例。所以我们有$15 + 12 = 27$条直线。根$\rho = (-1 + \sqrt{5})/2$是实数。
:::

## Eckardt点

::: proposition prop:cubs-eckardt (两个曲面的Eckardt点) {lean="none: the Eckardt points of the Fermat and the Clebsch surfaces need all lines of these surfaces, a computation that Mathlib does not give as a short proof"}
费马曲面在$\operatorname{char} k \ne 2, 3$时有$18$个Eckardt点，在$\operatorname{char} k = 2$时有$45$个。Clebsch对角曲面在$\operatorname{char} k \ne 2, 3, 5$时有$10$个：这些点的坐标是$1, -1, 0, 0, 0$按某种次序的排列。
:::

::: proof
*费马曲面。* 坐标的置换，以及把坐标乘以$1$的三次单位根，把所有$27$条直线（@exr:cubs-fermat-group）联系在一起。所以只需考察@ex:cubs-fermat-planes中的直线$l$。由@eq:cubs-fermat-conic，余下的圆锥曲线与$l$相交于满足$\lambda x^2 + \mu z^2 = 0$的点。一个三切平面的三条直线恰好共点，当且仅当这个交点只有一个。若$\operatorname{char} k \ne 2$，则只有当$\lambda = 0$或$\mu = 0$时才成立。所以$l$上有两个Eckardt点，其数量为$27 \cdot 2/3 = 18$。在特征$2$时，五个平面中每个平面上都有一个这样的点。属于$l$的这五个点互不相同，所以数量是$27 \cdot 5/3 = 45$。

*Clebsch曲面。* 设直线$l$由$u = v = 0$给出，且$u = x_0 + x_1$、$v = x_2 + x_3$。则$x_4 = -u - v$，立方和为
$$ u(u^2 - 3x_0x_1) + v(v^2 - 3x_2x_3) - (u + v)^3 . $$
在$l$上，有$x_1 = -x_0$和$x_3 = -x_2$。所以同前面一样，平面$\mu u = \lambda v$的余下圆锥曲线与$l$相交于满足$\lambda x_0^2 + \mu x_2^2 = 0$的点。因此$l$恰好有两个Eckardt点，分别在$x_0 = 0$和$x_2 = 0$处。它们都在列表中。对所有$15$条第一类直线，情况都是如此。

还需验证每条三切平面都包含一条第一类直线。经过$l$的平面$u = 0$、$v = 0$和$x_4 = 0$除$l$外，还包含六条第一类直线。其余八条第一类直线都不经过$l$，因为公共点的坐标只能是$0$。经过$l$的有三个平面各包含一条第一类直线，另有两个平面各包含一条。这样共有$15 \cdot 3/3 + 15 \cdot 2 = 45$个平面。由@prop:cubs-numbers可知，这些就是全部。
:::

## 奇异曲面

::: example ex:cubs-cayley (凯利曲面)
考虑曲面
$$ xyz + xyw + xzw + yzw = 0 $$ {#eq:cubs-cayley}
在任意特征下均可。在奇点处，四个导数$yz + yw + zw$以及类似项都是$0$。若没有任何坐标是$0$，令$e$为四个数$1/x$、$1/y$、$1/z$、$1/w$之和。方程给出$e = 0$，而一阶导数给出$e - 1/x = 0$。这是矛盾的。若$x = 0$，则由其余三个导数得$zw = yw = yz = 0$，因此又有两个坐标是$0$。所以奇点就是四个坐标点。在$[0 : 0 : 0 : 1]$附近，方程为$xy + xz + yz + xyz = 0$，由@lem:cubs-conic可知其二次部分不是乘积形式。所以曲面在那里看起来像光滑二次曲线的锥面。两点之间的六条直线在曲面上，直线$x + y = z + w = 0$和另外两对配对线也在曲面上。没有其他直线（@exr:cubs-cayley-lines），因此是$9$条而不是$27$条（@fig:cubs-cayley）。
:::

::: figure fig:cubs-cayley {fig=g7-cubs-cayley width=0.72}
卡利曲面以及它的四个奇点和九条直线。六条直线是以这些点为顶点的四面体的棱。其余三条直线共面。
:::

::: check chk:cubs-real
1. @prop:cubs-clebsch中哪些直线的方程具有有理数系数？
2. 费马曲面有多少个艾卡特点具有实坐标？
3. 卡利曲面上不属于四面体棱的那三条直线在哪个平面内？
:::
