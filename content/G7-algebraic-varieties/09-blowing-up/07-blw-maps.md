---
title: 有理映射与吹胀
---

## 克雷莫纳变换

有理映射$\mathbb{A}^2 \dashrightarrow \mathbb{P}^1$、$(x, y) \mapsto [x : y]$在原点处没有定义。在吹胀$B$上，它成为一个态射，即第二个投影$B \to \mathbb{P}^1$。吹胀也能对其他曲面的有理映射起到类似作用。回忆@prop:mrat-cremona中的二次克雷莫纳变换$\kappa([x : y : z]) = [yz : xz : xy]$。它在坐标点$p_1 = [1 : 0 : 0]$、$p_2 = [0 : 1 : 0]$、$p_3 = [0 : 0 : 1]$处没有定义，并将每条坐标线映射到一个点。

我们可以依次吹胀曲面的若干个点。每次吹胀仅改变曲面在其自身点附近的局部结构，因此吹胀的顺序无关紧要。

::: proposition prop:blw-cremona (用吹胀描述克雷莫纳变换) {lean="none: Mathlib has no blow-up of P^2 at points, so the Cremona transformation by blow-ups has no statement there"}
设
$$ G = \{ ([x : y : z], [x' : y' : z']) \in \mathbb{P}^2 \times \mathbb{P}^2 : xx' = yy' = zz' \} , $$ {#eq:blw-cremona}
有两个投影 $\sigma, \tau : G \to \mathbb{P}^2$。

1. $\sigma$是$\mathbb{P}^2$在$p_1, p_2, p_3$处的吹胀，$\tau$也是。
2. $G$是$\kappa$的图像的闭包。在$\kappa \circ \sigma$有定义的地方，我们有$\tau = \kappa \circ \sigma$。
3. 设$E_i = \sigma^{-1}(p_i)$，设$L_1, L_2, L_3$为直线$x = 0$、$y = 0$、$z = 0$在$\sigma$下的严格变换。则$\tau$将$L_i$映射到点$p_i$，并将$E_1, E_2, E_3$映射到直线$x' = 0$、$y' = 0$、$z' = 0$。曲线$E_i$与$L_j$在一点相交，当且仅当$i \ne j$。
:::

::: proof
*第一部分.* 在平面$z = 1$上，方程是$xx' = yy'$和$z' = xx'$。因此$x'$和$y'$不会同时为$0$，而$[x' : y' : z']$由$x, y$和$[x' : y']$决定。令$[u : v] = [y' : x']$，则方程$xx' = yy'$变为$xv = yu$。这就是@eq:blw-plane，所以$G$在这个平面上是$p_3$的吹胀。同样，$G$在平面$x = 1$和$y = 1$上分别是$p_1$和$p_2$的吹胀。这三个平面覆盖了$\mathbb{P}^2$。交换两个因子时，方程不变，所以对$\tau$也一样。

*第二部分.* 由第一部分可知，$G$是不可约的。它的非空开子集$xyz \ne 0$由满足$[x' : y' : z'] = [1/x : 1/y : 1/z] = [yz : xz : xy]$的数对组成，因此是$\kappa$的图像的一部分。

*第三部分.* 在$p_3$上，方程表示$z' = 0$和$E_3 = \{ p_3 \} \times \{ z' = 0 \}$。直线$x = 0$上满足$yz \ne 0$的点满足$y' = z' = 0$，所以$\tau$把它，从而把整个$L_1$，映到$p_1$。其他下标的情形类似。直线$x = 0$经过$p_2$和$p_3$，但不经过$p_1$，它的严格变换与$E_2$和$E_3$都交于它方向上的点。
:::

所以$\kappa$吹胀三个点，然后收缩三条曲线为点（@fig:blw-cremona）。

::: figure fig:blw-cremona {fig=g7-blw-cremona width=0.95}
坐标线构成的三角形、吹胀平面上的六边形，以及另一边的三角形。左侧，这些点变成六边形的边$E_i$。右侧，边$L_i$变成点。六边形每条边上的数字序列称为它的类，我们在@sec:blw-classes中定义。每条边的自交数为$-1$。
:::

## 二次曲面与平面

从一个光滑二次曲面的一点作投影，得到到平面的双有理映射。我们使用@prop:mrat-segre的模型$\mathbb{P}^1 \times \mathbb{P}^1$，坐标为$[a : b]$和$[c : d]$。

::: proposition prop:blw-quadric (一个二次曲面和一个平面) {lean="none: Mathlib has no blow-ups of P^2 and of P^1 x P^1 at points, so this statement is not there"}
设
$$ B_2 = \{ ([X : Y : Z], [a : b], [c : d]) \in \mathbb{P}^2 \times \mathbb{P}^1 \times \mathbb{P}^1 : Xb = Za , \ Xd = Yc \} . $$ {#eq:blw-quadric}
到第一个因子的投影是$\mathbb{P}^2$在点$p_2 = [0 : 1 : 0]$和$p_3 = [0 : 0 : 1]$处的爆破。到另外两个因子的投影是$\mathbb{P}^1 \times \mathbb{P}^1$在点$o = ([0 : 1], [0 : 1])$处的爆破。它的例外曲线是过$p_2$和$p_3$的直线$X = 0$的严格变换。二次曲面中过$o$的两条直线$a = 0$和$c = 0$的严格变换是$p_3$和$p_2$上的例外曲线。
:::

证明见@exr:blw-quadric。从二次曲面到平面的映射是$[ac : ad : bc]$，即从点$o$对塞格雷二次曲面作投影（@fig:blw-quadric）。

::: figure fig:blw-quadric {fig=g7-blw-quadric width=0.95}
从点$o$向平面作二次曲面的投影。经过$o$的两条二次曲面上的直线被收缩为点$p_2$和$p_3$。点$o$被吹胀，它的方向变成直线$p_2$$p_3$上的点。
:::

::: check chk:blw-maps
1. 六条曲线$E_i, L_i$中，哪些被$\sigma$收缩为一个点？哪些被$\tau$收缩？给出一条位于$G$上的曲线，使两个映射都把它映成一条直线。
2. 映射$\mathbb{P}^2 \dashrightarrow \mathbb{P}^1$、$[x : y : z] \mapsto [x : y]$在$p_3$处没有定义。描述它在$\mathbb{P}^2$于$p_3$处的吹胀上所定义的态射的纤维。
:::
