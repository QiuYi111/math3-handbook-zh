---
title: 平面中一点的吹胀
---

## 点与直线的组合

我们用$[u : v]$表示经过$\mathbb{A}^2$原点且通过点$(u, v)$的直线。点$(x, y)$在该直线上当且仅当$xv = yu$。

::: definition def:blw-plane (平面的吹胀)
**一点的吹胀**，这里是$\mathbb{A}^2$的原点$0$，是如下集合
$$ B = \{ ((x, y), [u : v]) \in \mathbb{A}^2 \times \mathbb{P}^1 : xv = yu \} $$ {#eq:blw-plane}
具有态射 $\sigma : B \to \mathbb{A}^2$, $((x, y), [u : v]) \mapsto (x, y)$。集合 $E = \sigma^{-1}(0) = \{ 0 \} \times \mathbb{P}^1$是吹胀的**例外曲线**。
:::

::: lean def:blw-plane
:::

由@prop:mrat-product可知，$B$在$\mathbb{A}^2 \times \mathbb{P}^1$中是闭集。开集$u \ne 0$和$v \ne 0$覆盖了它。在第一个开集中，可取$u = 1$。于是$y = xv$成立，且$x$与$v = y/x$是自由的。我们记为$y_1 = v$。在第二个开集中，有$v = 1$和$x = yu$，我们记为$x_1 = u$。因此，$B$是两个开集的并集，这两个开集同构于$\mathbb{A}^2$（@fig:blw-charts）。在那里，$\sigma$是
$$ (x, y_1) \mapsto (x, xy_1) \qquad \text{and} \qquad (x_1, y) \mapsto (x_1y, y) . $$ {#eq:blw-charts}
曲线$E$在第一个坐标图中是直线$x = 0$，在第二个坐标图中是直线$y = 0$。在公共部分上，$x_1 = 1/y_1$且$y = xy_1$。

::: figure fig:blw-charts {fig=g7-blw-charts width=0.95}
平面及其吹胀的两个坐标图。曲线$E$在第一个坐标图中是竖直的粗线，在第二个坐标图中是水平的粗线。另一条粗线在每幅图中都是$y = 2x$。经过平面原点的直线变为平行线，这些平行线在不同的点处与$E$相交。第一个坐标图遗漏了直线$x = 0$，第二个坐标图遗漏了直线$y = 0$。
:::

::: proposition prop:blw-plane (平面的吹胀) {lean="none: this library has only the bijection of points outside the origin, not the isomorphism, the smoothness and the closure"}
1. $B$是一个光滑不可约曲面。
2. $\sigma$是满射的，并且在$B \setminus E \to \mathbb{A}^2 \setminus \{ 0 \}$上限制为同构。
3. $E$同构于$\mathbb{P}^1$，且$B$是$B \setminus E$在$\mathbb{A}^2 \times \mathbb{P}^1$中的闭包。
:::

::: proof
两个图表都同构于$\mathbb{A}^2$，所以$B$是维数为$2$的光滑流形。它们都是不可约开集，且有公共点，因此它们的并集$B$也不可约。若$(x, y) \ne 0$，则$[x : y]$是唯一满足$xv = yu$的$[u : v]$。$\sigma$在$\mathbb{A}^2 \setminus \{ 0 \}$上的逆是态射$q \mapsto (q, [x(q) : y(q)])$。这给出了第2部分，因为$\sigma(E) = \{ 0 \}$。不可约空间$B$的非空开子集在其自身中稠密，且$B$是闭集。
:::

在$\mathbb{R}$上可以画出$B$。把一条直线绕水平面的原点旋转，同时向上提起它。这条直线扫出一个扭曲的曲面（@fig:blw-surface）。转过半圈后，直线又回到原来的位置，因此图中顶部边缘和底部边缘必须粘合。在$E$附近，我们得到一个莫比乌斯带。

::: figure fig:blw-surface {fig=g7-blw-surface width=0.62}
平面在一点处的实吹胀。每条过该点的直线都画在其方向所对应的高度上。竖直轴是$E$。最高的线和最低的线是吹胀中的同一条线。
:::

## 变种的一个点

$B$中满足$q \ne 0$的点对构成映射$q \mapsto [x(q) : y(q)]$的图像，该映射是从原点的投影。这对任意代数簇都成立。

::: definition def:blw-variety (在一点处吹胀代数簇) {lean="none: Mathlib has no projection from a point and no products of quasi-projective varieties, so the blow-up of a variety at a point has no statement there"}
设$X \subseteq \mathbb{P}^n$为一个拟射影簇，$p \in X$，$\pi_p$是$p$（@def:vdim-projection）的投影。$X$在$p$处的*吹胀*是图形的闭包$\widetilde{X}$。
$$ \{ (q, \pi_p(q)) : q \in X, \ q \ne p \} \subseteq X \times \mathbb{P}^{n - 1} $$
在$X \times \mathbb{P}^{n - 1}$中的闭包，并配以第一投影$\sigma : \widetilde{X} \to X$。集合$E = \sigma^{-1}(p)$称为*例外集*；如果它是曲线，就称为例外曲线。
:::

在$p$处为零的线性形式取另一组基，只会改变$\mathbb{P}^{n - 1}$的坐标。图像在$(X \setminus \{ p \}) \times \mathbb{P}^{n - 1}$中是闭的（@prop:mrat-graph）。因此它是$\widetilde{X} \setminus E$，并且
$$ \sigma : \widetilde{X} \setminus E \to X \setminus \{ p \} \quad \text{is an isomorphism.} $$ {#eq:blw-outside}
若$X$是射影的，则$\widetilde{X}$作为$X \times \mathbb{P}^{n - 1}$的闭子集也是射影的（@prop:mrat-segre）。若$X$不可约且不是一点，则$\widetilde{X}$不可约，且维数相同。对于开集$U \subseteq X$且$p \in U$，$U$的吹胀是$\sigma^{-1}(U)$。设$p$是仿射片$\mathbb{A}^n$的原点，坐标为$x_1, \dots, x_n$。则$\pi_p(q) = [x_1(q) : \dots : x_n(q)]$，且当$X = \mathbb{A}^2$时又得到$B$。

该定义使用了$X$的嵌入定义。在光滑曲面上只有两个函数起作用，而任何局部参数的选择都给出相同的结果。

::: proposition prop:blw-local (曲面的一个光滑点的吹胀) {lean="none: Mathlib has no local parameters at a point of a variety as regular functions, so the local form of the blow-up has no statement there"}
设$X$为拟射影簇，$p$是$X$的光滑点，且$\dim_p X = 2$。设$s, t$为$p$处的局部参数。则$p$有一个开邻域$U$，在其上$s$和$t$是正则函数，它们唯一的公共零点是$p$，并且在$U$上同构
$$ \sigma^{-1}(U) \;\cong\; U_{s, t} = \{ (q, [a : b]) \in U \times \mathbb{P}^1 : s(q)\,b = t(q)\,a \} . $$ {#eq:blw-local}
所以$E$同构于$\mathbb{P}^1$。$E$上的所有点在$\widetilde{X}$上都是光滑的。在点$(p, [1 : c])$处，函数$s$和$t/s - c$是局部参数，且$E$在该处的方程是$s = 0$。
:::

::: proof
设$x_1, \dots, x_n$为仿射坐标，以$p$为原点。$x_i$与$s, t$均生成理想$\mathfrak{m}_p$。因此存在函数满足
$$ x_i = a_is + b_it , \qquad s = \sum_i c_ix_i , \qquad t = \sum_i d_ix_i $$
在$p$的仿射开邻域$U$上。令$A$为以$(a_i, b_i)$为行的矩阵，令$D$为以$(c_i)$和$(d_i)$为行的矩阵。把前一组方程代入后两个方程。由于$s$和$t$在模$\mathfrak{m}_p^2$下线性无关，矩阵$D(p)A(p)$是单位矩阵。所以$A(p)$的秩为$2$。我们把$U$取得更小，使得对一切$q \in U$都有$A(q)$的秩为$2$，并且$U$不可约（@prop:tspc-one-component）。若$s(q) = t(q) = 0$，则所有$x_i(q) = 0$，从而$q = p$。

*闭包。* 集合$U_{s, t}$在$U \times \mathbb{P}^1$中是闭集。在$\mathbb{P}^1$的两个坐标图中，它由维数为$3$的不可约簇上的一个方程给出。因此它的所有分支维数至少为$2$（@cor:vdim-many-equations）。部分$\{ p \} \times \mathbb{P}^1$的维数为$1$，且不包含任何分支。因此$U_{s, t}$是它在$U \setminus \{ p \}$上的部分的闭包，其中$[a : b] = [s(q) : t(q)]$。

*同构。* 考虑映射
$$ (q, w) \mapsto (q, A(q)w) , \qquad (q, v) \mapsto (q, D(q)v) $$
其中$w$是长为$2$的列向量，$v$是长为$n$的列向量，且相差一个因子。第一个在$U_{s, t}$上是态射，因为$A(q)$的秩为$2$。在$q \ne p$上方，它把向量$(s, t)$映到$(x_1, \dots, x_n)$。由闭包部分可知，它把$U_{s, t}$映入$\sigma^{-1}(U)$。向量$v = (x_1, \dots, x_n)(q)$满足$v = A(q)D(q)v$。这是关于$(q, v)$的闭条件，因此它在$\sigma^{-1}(U)$上也成立。因此在那里$D(q)v \ne 0$，而第二个映射是从$\sigma^{-1}(U)$到$U_{s, t}$的态射，同样由闭包得出。这两个映射在$U \setminus \{ p \}$上互为逆，因此它们也互为逆（@prop:mrat-graph）。

*光滑点。* 设$e = (p, [1 : c])$。在坐标图$a = 1$中，集合$U_{s, t}$是$\{ (q, b) : t(q) = b\,s(q) \} \subseteq U \times \mathbb{A}^1$。函数$s$、$t$和$b - c$生成$e$处局部环的极大理想，并且$t = bs$。因此$s$和$b - c$生成它。经过$e$的每个分支维数至少为$2$，所以$e$是光滑点，以这些函数为局部参数。在$E$上，我们有$s = 0$。反过来，$s = 0$给出$t = 0$和$q = p$。对于$e = (p, [0 : 1])$，交换$s$和$t$。
:::

所以在$E$附近，吹胀看起来像平面的吹胀，其中$s$和$t$对应$x$和$y$。在$p$附近，曲面的同构会给出在$E$附近吹胀的同构。我们称$E$上的一个点为$p$处的*方向*。

::: corollary cor:blw-smooth-surface (吹胀可以重复进行) {lean="none: Mathlib has no blow-up of a variety and no smooth projective surfaces, so this corollary has no statement there"}
设$X$是光滑不可约的射影曲面，且$p \in X$。则$\widetilde{X}$是光滑不可约的射影曲面。若$X$上的每一点都有一个邻域同构于$\mathbb{A}^2$的开子集，则$\widetilde{X}$也具有这个性质。
:::

::: proof
第一个结论是@eq:blw-outside与@prop:blw-local结合所得。对于第二个结论，设$U$是$p$的一个邻域，它同构于$\mathbb{A}^2$的一个开子集，并把$p$映到$0$。则$\sigma^{-1}(U)$同构于$B$的一个开子集，而$B$的两个坐标图都是平面。在$E$之外，没有变化。
:::

$\mathbb{P}^2$上的每个点都位于一个仿射平面中。因此无论吹胀多少次，在每个点附近我们仍然可以用两个坐标和多项式来工作。

::: check chk:blw-point
1. $E$中哪个点不在$B$的第一个坐标图中？它属于平面中的哪条直线？
2. 设$p$是曲线$X$上的光滑点。证明$\sigma : \widetilde{X} \to X$是双射。
3. 设 $X = V(xy, xz) \subseteq \mathbb{A}^3$ 和 $p = 0$。集合 $E$ 是什么？
:::
