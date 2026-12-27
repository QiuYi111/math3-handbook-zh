---
title: 内部和外部
---

一个点在闭曲线内部吗？在平面上，你沿一条射线走到无穷远，数一数穿过曲线的次数。同样的计数对$\mathbb{R}^{n+1}$中的超曲面也有效。在一般的流形中没有无穷远可走，但一条与超曲面相交一次的环路就能判定这个问题。

## 模2的绕数

::: definition def:mint-winding-number (绕数模 2) {lean="none: Mathlib has no degree of a smooth map"}
设$X$是$n \geq 1$维的紧流形，无边界，设$f \colon X \to \mathbb{R}^{n+1}$连续，设$\mathbf{y} \notin f(X)$。$f$在$\mathbf{y}$附近的**模 2 绕数**是
$$ W_2(f, \mathbf{y}) = \deg_2 u , \qquad u \colon X \to S^n , \quad u(x) = \frac{f(x) - \mathbf{y}}{|f(x) - \mathbf{y}|} . $$ {#eq:mint-winding}
:::

对于嵌入的紧致超曲面，这个数是 G4 的个数，@eq:stk-winding。

::: proposition prop:mint-winding (三种计数方法) {lean="none: Mathlib has no degree of a smooth map"}
设$f$和$\mathbf{y}$如@def:mint-winding-number所述。

1. $W_2(f, \mathbf{y})$在$\mathbb{R}^{n+1} \setminus f(X)$的每个分支上关于$\mathbf{y}$是常数。在无界分支上，它的值是$0$。
2. 设$f$是光滑的。对几乎所有$\mathbf{v} \in S^n$，射线$R = \{\mathbf{y} + s\mathbf{v} : s > 0\}$与$f$横截相交，且$W_2(f, \mathbf{y}) \equiv \# f^{-1}(R)$。
3. 设$X = \partial W$，其中$W$是紧的；设$F \colon W \to \mathbb{R}^{n+1}$光滑，且$F|_X = f$；设$\mathbf{y}$是$F$的正则值。则$W_2(f, \mathbf{y}) \equiv \# F^{-1}(\mathbf{y})$。
:::

::: proof
1. 补集中点的路径$\mathbf{y}$给出$u$的同伦。如果$|\mathbf{y}| > \max |f|$，那么$f(x) - \mathbf{y}$与$\mathbf{y}$的乘积为负。所以$u$不是满射，它的度数为$0$。

2. 由萨德定理，几乎每个$\mathbf{v}$都是$u$的正则值。$u(x) = \mathbf{v}$当且仅当$f(x) \in R$。映射$\mathbf{z} \mapsto (\mathbf{z} - \mathbf{y})/|\mathbf{z} - \mathbf{y}|$在$R$上的导数的核是$\mathbb{R}\mathbf{v}$。所以$u$在$x$处是正则的，当且仅当$df_x$和$\mathbb{R}\mathbf{v}$的像张成$\mathbb{R}^{n+1}$。

3. 集合$F^{-1}(\mathbf{y})$是有限的，并且不包含$X$。对于围绕$\mathbf{y}$的小闭球$D$，其原像由位于$W$内部的互不相交的集合$D_1, \dots, D_k$构成，每个点对应一个集合，且$F$将每个$D_j$微分同胚地映射到$D$。设$W'$为$W$去掉所有$D_j$的内部。在$W'$上，方向$(F - \mathbf{y})/|F - \mathbf{y}|$有定义，因此其在$\partial W'$上的限制具有度数$0$（由@thm:mint-boundary可知）。边界由$X$组成，其度数为$W_2(f, \mathbf{y})$，以及$k$个球面$\partial D_j$组成。在每个球面上，方向是一个微分同胚到$S^n$，且具有度数$1$。所以$W_2(f, \mathbf{y}) + k$是偶数。
:::

当点穿过$f(X)$的一个光滑面、且$f$在该处是单射时，数值会改变$1$，因为射线在路上少穿过一次。在@fig:mint-winding中，这就给出区域的两色染色，使有公共边的区域颜色不同。

::: figure fig:mint-winding {fig=g9-mint-winding width=0.7}
一条有自交点的闭曲线。数$W_2$在阴影区域中为$1$，在其他区域中为$0$。从$\mathbf{y}$出发的射线与曲线相交三次，$\mathbf{y}$位于阴影区域中。从$\mathbf{z}$出发的射线与曲线相交两次。
:::

## 单连通流形中的超曲面

::: theorem thm:mint-separation (超曲面的分离定理) {lean="none: Mathlib has no separation theorem for hypersurfaces"}
设$N$是不带边界的单连通流形。设$S \subset N$是$N$的无边界非空连通余维$1$子流形，且是闭子集。那么：

1. $N \setminus S$恰好有两个组成部分，且$S$是它们各自的边界；
2. 法丛$\nu_S$是平凡的，且$S$可定向。
:::

这是**超曲面的分离定理**。空间$S$不必是紧致的。证明思路如下：$S$的坐标图表明至多有两个分支。若只有一个分支，则一个闭路可能穿过$S$一次，这与@lem:mint-constant矛盾。

::: proof
*至多两个。* 由@thm:sie-slice-chart，每个点$p \in S$在$N$中都有一个邻域$U$，使得$U \setminus S$由两个连通的一半组成。$U \cap S$的每个点都同时位于这两半的闭包中。设$C$是$N \setminus S$的一个分支，$\overline{C}$是它在$N$中的闭包。若$\overline{C} \cap S$为空，则$C$在连通的$N$中既开又闭，与$S \neq \emptyset$矛盾。集合$\overline{C} \cap S$在$S$中是闭的。它也是$S$中的开集：在它的一点$p$附近，$C$包含$U$的一半，所以$U \cap S \subset \overline{C}$。由于$S$连通，故$S \subset \overline{C}$，从而$\overline{C} \setminus C = S$。现在固定一个$p \in S$。每个分支都包含其$U$两半中的一半，因此至多有两个分支。

*至少两个。* 假设$N \setminus S$连通。取一条穿过$p$的短弧，它横截于$S$，且与$S$只交于$p$。用$N \setminus S$中的一条路径连接它的两端。这样得到闭路$f \colon S^1 \to N$，它经过$S$中的一点。在该点附近，$f$光滑且横截于$S$。所以$I_2(f, S) = 1$。但$N$单连通，因此$f$同伦于常值映射，由@lem:mint-constant得$I_2(f, S) = 0$。矛盾。

*第2部分。* 设$N_+$是其中一个分支。由第1部分，每个$U$的一半在$N_+$中，另一半不在。在$N$上取一个度量，设$\mathbf{n}(p)$是$S$在点$p$处指向$N_+$内部的单位法向量。在切片坐标图中它光滑地依赖于$p$，所以它是线丛$\nu_S$的无零截面。流形$N$可定向，因为它单连通（@prop:pdual-orientation-cover）。取$N$的一个定向，若$\mathbf{n}(p)$与此基构成$T_pN$的正基，则称$T_pS$的一组基为正。这就给$S$定了向。
:::

每个条件都是必需的。子午线不能把环面分开。开线段$(0, 1) \times \{0\}$在平面中不是闭集，它的补集是连通的。两条平行线不连通，并把平面分成三部分。

@thm:stk-jordan-brouwer是紧致$S$在$\mathbb{R}^n$中的情形。该定理对平面上的连续简单闭曲线也成立，正如乔丹所指出（@jordan1887），但此时横截性解决不了问题。由第2部分，紧致连通且不可定向的曲面不是$\mathbb{R}^3$或$S^3$的子流形。特别地，这对$\mathbb{R}P^2$和克莱因瓶成立。

::: check chk:mint-separation
1. 平面中的闭曲线绕$\mathbf{0}$转两圈，例如$z \mapsto z^2$在$S^1$上。那么$W_2$在$\mathbf{0}$处是什么？$\mathbf{0}$在补集的无界分支中吗？
2. $S^3$中是否存在一条闭路，恰好横截地穿过环面$T \subset S^3$一次？
3. 哪一步证明对直线$L$在$\mathbb{R}P^2$中不成立？
:::
