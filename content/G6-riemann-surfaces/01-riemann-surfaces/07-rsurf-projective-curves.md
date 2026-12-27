---
title: 光滑射影平面曲线
---

仿射曲线从来不是紧的，因为它会延伸到无穷远。射影平面在$\mathbb{C}^2$上添加了一条无穷远线，曲线在射影平面中的闭包又补上了有限个点。本节说明，当曲线没有奇点时，所得结果是紧的，并且它的各连通分支都是紧黎曼曲面。第2章将证明它是连通的。我们用这种方法得到两个例题曲面，并通过第二个坐标图把$y^2 = x^5 - 1$封闭起来。

## 射影平面

射影平面$\mathbb{P}^2$是$\mathbb{C}P^2$，即 G5 中的复射影空间，也就是$\mathbb{C}^3$中过$0$的复直线的空间。过$(x, y, z) \neq 0$的直线记作$(x : y : z)$，因此对$\lambda \neq 0$有$(x : y : z) = (\lambda x : \lambda y : \lambda z)$。这些就是该点的齐次坐标。它是一个紧 Hausdorff 空间，具有可数基，是单位球面$S^5$的商。它被三个开集$U_x$、$U_y$、$U_z$覆盖，这三个开集分别由一个坐标不为$0$的点组成。在$U_z$上，映射$(x : y : z) \mapsto (x/z, y/z)$是同胚，映到仿射部分$\mathbb{C}^2$，直线$z = 0$是无穷远直线。同样地，$\mathbb{P}^1$是$\mathbb{C}^2$中的直线空间。它的点$(t : 1)$就是@ex:rsurf-sphere的$t$，而$(1 : 0)$是$\infty$。

次数为$d$的齐次多项式$F(x, y, z)$满足$F(\lambda x, \lambda y, \lambda z) = \lambda^d F(x, y, z)$。因此零集$C = \{ F = 0 \}$在$\mathbb{P}^2$中有明确定义。在$\lambda = 1$处对$\lambda$求导，得到欧拉恒等式 [@euler1755]，
$$ x F_x + y F_y + z F_z = d \, F . $$ {#eq:rsurf-euler}

::: definition def:rsurf-projective-curve (光滑射影平面曲线)
设$F(x, y, z)$为次数为$d \ge 1$的齐次多项式，其在$\mathbb{P}^2$中的零点集为$C$。若$F_x$、$F_y$和$F_z$在$\mathbb{C}^3 \setminus \{ 0 \}$中无公共零点，则集合$C$是一条**光滑射影平面曲线**。
:::

::: lean def:rsurf-projective-curve
:::

由@eq:rsurf-euler可知，三个偏导数的公共零点也是$F$的零点。因此该条件说明$C$没有奇点。

::: theorem thm:rsurf-projective-curve (光滑射影曲线的连通分支是紧黎曼曲面) {lean="none: Mathlib has no complex manifold structure on projective space or on a smooth curve in it"}
设$C$是由次数为$d$的$F$给出的光滑射影平面曲线。

1. 在$U_z$的仿射坐标$(x, y)$中，集合$C \cap U_z$是$f(x, y) = F(x, y, 1)$的零点集。它是光滑仿射平面曲线；若$f$是常数，则它是空集。对$U_x$和$U_y$也一样。
2. 这三条仿射曲线的坐标图构成$C$上的全纯图册，且$C$是紧的。由此，$C$的每个连通分支都是紧黎曼曲面。
:::

::: proof
第一部分：我们有$f_x(a, b) = F_x(a, b, 1)$和$f_y(a, b) = F_y(a, b, 1)$。如果$(a, b)$是$f$、$f_x$和$f_y$的公共零点，那么在$(a, b, 1)$处的@eq:rsurf-euler将得到$F_z(a, b, 1) = d F(a, b, 1) - a F_x - b F_y = 0$。因此，$(a : b : 1)$将成为三个偏导数的公共零点，这被排除了。所以$f$定义了一条光滑的仿射平面曲线，除非它是常数。

第二部分：由@thm:rsurf-affine-curve可知，每张图册都是六个比值$x/z$、$y/z$、$y/x$、$z/x$、$x/y$和$z/y$中某一个在$C$的一个开集上的限制。每个比值$u/v$在$C \cap \{ v \neq 0 \}$上是全纯的。例如，在$C \cap U_z$的一个图册中，比值$y/x$是两个全纯函数$y/z$和$x/z$的商，其中第二个函数不是$0$。在其他两个仿射部分的图册中也是如此。因此，过渡映射——即一个比值用另一个比值表示——都是全纯的。集合$C$在$\mathbb{P}^2$中是闭集，因为它在$\mathbb{C}^3 \setminus \{ 0 \}$中的原像也是闭集。所以它是一个紧致的、豪斯多夫空间，且具有可数基，其连通分支都是紧致的黎曼面。
:::

光滑射影平面曲线其实是连通的，因此它是紧黎曼曲面。这个证明超出了我们目前的内容。@exr:rsurf-irreducible表明$F$不可约，第2章构造不可约多项式对应的曲面并证明它连通。对费马曲线，@exr:rsurf-fermat给出了直接证明。

## 费马曲线与克莱因四次曲线

次数为$d \ge 1$的**费马曲线**是$x^d + y^d = z^d$，**克莱因四次曲线**是$x^3 y + y^3 z + z^3 x = 0$。克莱因在1879年研究过它，因为它有很大的对称群 [@klein1879]。

::: proposition prop:rsurf-fermat-klein-smooth (费马曲线与克莱因四次曲线是光滑的)
费马曲线和克莱因四次曲线是光滑的射影平面曲线。
:::

::: proof
对费马曲线，偏导数为$d x^{d-1}$、$d y^{d-1}$和$-d z^{d-1}$，它们唯一的公共零点是$0$。对克莱因四次曲线$F$，偏导数为
$$ F_x = 3 x^2 y + z^3 , \qquad F_y = x^3 + 3 y^2 z , \qquad F_z = y^3 + 3 z^2 x . $$
设$(x, y, z)$为公共零点。若$x = 0$，则由$F_x = z^3$得$z = 0$，再由$F_z = y^3$得$y = 0$。这些方程在循环移位$x \mapsto y \mapsto z \mapsto x$下不变，因此$y = 0$或$z = 0$以同样方式导出$0$。若$xyz \neq 0$，则$z^3 = -3 x^2 y$、$x^3 = -3 y^2 z$和$y^3 = -3 z^2 x$。三式相乘得$(xyz)^3 = -27 (xyz)^3$，故$28 (xyz)^3 = 0$，矛盾。
:::

::: lean prop:rsurf-fermat-klein-smooth
:::

在元素个数为$p$的域$\mathbb{F}_p$上，当$28 \neq 0$时，即对$p \neq 2, 7$，同样的证明成立。对$p = 7$则不成立，克莱因四次曲线在$\mathbb{F}_7$上有奇点$(1 : 2 : 4)$：那里$F = 98$、$F_x = 70$、$F_y = 49$和$F_z = 56$，都能被$7$整除。由于$\mathbb{P}^2(\mathbb{F}_p)$有$p^2 + p + 1$个点，计算机可以通过搜索找到这样的点。

::: algorithm alg:rsurf-singular (有限域上的点与奇点)
1. 一个具有整数系数的齐次多项式 $F(x, y, z)$ 和一个素数 $p$。
2. 列出$\mathbb{P}^2(\mathbb{F}_p)$中的各点一次，分别记为$(a : b : 1)$、$(a : 1 : 0)$和$(1 : 0 : 0)$，并附带$a, b \in \mathbb{F}_p$。
3. 对每个点计算 $F$、$F_x$、$F_y$ 和 $F_z$ 模 $p$。
4. 保留满足$F = 0$的点，并在其中找出三个偏导数都为零的点。
5. 返回$C$在$\mathbb{F}_p$上的点数，以及奇点列表。
:::

::: lean alg:rsurf-singular
:::

兰兰包`continuation`执行@alg:rsurf-singular。对于克莱因四次曲线，它找出$3$、$4$、$6$和$8$个点，分别在$\mathbb{F}_2$、$\mathbb{F}_3$、$\mathbb{F}_5$和$\mathbb{F}_7$上。它在$\mathbb{F}_2$、$\mathbb{F}_3$和$\mathbb{F}_5$上没有奇点，而在$\mathbb{F}_7$上有一个奇点$(1 : 2 : 4)$。@fig:rsurf-fermat和@fig:rsurf-klein展示了曲线在图表$z = 1$中的实点。

::: figure fig:rsurf-fermat {fig=g6-rsurf-fermat width=0.95}
费马曲线在坐标卡$z = 1$中的实点。(a) 三次曲线$x^3 + y^3 = 1$，它在两端趋于直线$x + y = 0$，方向指向它唯一的无穷远实点$(1 : -1 : 0)$。(b) 四次曲线$x^4 + y^4 = 1$，是没有无穷远实点的闭卵形线。
:::

::: figure fig:rsurf-klein {fig=g6-rsurf-klein width=0.6}
在$z = 1$所示的图表中，克莱因四次曲线的实点为$x^3 y + y^3 + x = 0$。该曲线有两个分支，其中一个经过$(0, 0)$。带有$y \to 0$的端点趋向于其无穷远点$(1 : 0 : 0)$，而带有$|y| \to \infty$的端点趋向于$(0 : 1 : 0)$。
:::

## 封闭 y² = x⁵ − 1

$y^2 = x^5 - 1$在$\mathbb{P}^2$中的闭包是$y^2 z^3 = x^5 - z^5$，包含一个无穷远的单点$(0 : 1 : 0)$。在图表$y = 1$中靠近该点处，方程为$z^3 = x^5 - z^5$，其所有偏导数在$(0, 0)$处都为零。因此该闭包在此处是奇异的，第八章会测量其奇异性。另一个图表可以避免这个问题。
$$ u = \frac{1}{x} , \qquad v = \frac{y}{x^3} , \qquad v^2 = \frac{x^5 - 1}{x^6} = u - u^6 . $$ {#eq:rsurf-second-chart}
曲线$v^2 = u - u^6$再次具有形式@prop:rsurf-hyperelliptic-chart，因为$u - u^6$有六个互异的根$0$以及五次单位根。将$y^2 = x^5 - 1$去掉满足$x = 0$的点，与$v^2 = u - u^6$去掉满足$u = 0$的点，通过双全纯映射$(x, y) \mapsto (1/x, y/x^3)$粘合。其反函数是$(u, v) \mapsto (1/u, v/u^3)$。结果得到$y^2 = x^5 - 1$，在其上添加了一个点$(u, v) = (0, 0)$覆盖$x = \infty$，这与第1.6节中沿大环路交换$y$两个值的情况一致。它是紧致的，因为它是两部分$|x| \le 1$和$|u| \le 1$的并集，这两部分都是闭且有界的。它满足@exr:rsurf-infinity，因此是豪斯多夫空间。两条曲线由@prop:rsurf-hyperelliptic-chart连接，而连通曲面在去掉有限多个点后仍保持连通。两部分有重叠，因此结果是连通的。它具有可数基，因为它是两个具有一个可数基的开集的并集。因此它是一个紧致黎曼面，我们继续称其为$y^2 = x^5 - 1$。

::: check chk:rsurf-projective-curves
1. 求费马曲线（次数为$d$）以及克莱因四次曲线在无穷远点的点。
2. 证明二次曲线$xy = z^2$是光滑的，并且$t \mapsto (t^2 : 1 : t)$与$\infty \mapsto (1 : 0 : 0)$构成从$\mathbb{P}^1$到该曲线的双射。
3. 计算费马三次曲面$x^3 + y^3 = z^3$在$\mathbb{F}_2$上的点的个数。
:::
