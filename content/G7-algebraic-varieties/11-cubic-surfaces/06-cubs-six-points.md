---
title: 平面上的六个点
---

## 四次曲面的五个点

我们保留两条斜线$l$和$m$的$S$，点@sec:cubs-rational的坐标以及形式$P$和$R$。映射$\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$将每一条连接$l$和$m$的横截线$n_i$映射到一个点$q_i$。除此之外，没有其他部分被收缩。

::: proposition prop:cubs-contraction (映射到二次曲面是一个吹胀。) {lean="none: Mathlib has no blow-up of P^1 x P^1 at points, so the map from the cubic surface to the quadric has no statement there"}
1. 点$q_1, \dots, q_5$是$P$和$R$的公共零点。其中两个点的首个分量永不相同，第二个分量也永不相同。
2. 在每个$q_i$附近，使用两个因子的仿射坐标$P$和$R$，是$q_i$处的局部参数。
3. $\varphi$是$\mathbb{P}^1 \times \mathbb{P}^1$在$q_1, \dots, q_5$处的吹胀，例外曲线为$n_1, \dots, n_5$。
:::

::: proof
*第一部分。* 设$q$为公共零点。由@eq:cubs-third-point可知，$q$的直线包含在$S$中。它与$l$和$m$相交，因此是$n_i$中的一条。反过来，在直线$n_i$上，$F$为$0$，所以$P$和$R$在$q_i$处为$0$。若$q_i$和$q_j$的第一个分量相同，则$n_i$和$n_j$与$l$相交于同一点。这与@prop:cubs-transversals矛盾。第二个分量的情形类似。

*第二部分.* 通过交换$x$与$y$，以及交换$z$与$w$，我们可以取$q_i = ([1 : y_0], [1 : w_0])$。设
$$ \hat{P}(y, w) = P(1, y, 1, w) = P_1(1, y) + wP_2(1, y) , \qquad \hat{R}(y, w) = R(1, y, 1, w) . $$
由于$P_1(1, y_0) + w_0P_2(1, y_0) = 0$和$P_1$，$P_2$没有公共零点，$\partial \hat{P}/\partial w = P_2(1, y_0) \ne 0$在$q_i$处成立。因此$\hat{P}$在$q_i$处的线性部分不是$0$。同样的结论也适用于$\hat{R}$。假设两个线性部分是相关的，则$\sigma\hat{P} + \tau\hat{R}$在$q_i$处对某些$\sigma, \tau \ne 0$没有线性部分。
$$ F(\sigma, \sigma y, \tau, \tau w) = \sigma\tau(\sigma\hat{P} + \tau\hat{R}) $$ {#eq:cubs-chart}
我们对$y$和$w$求导，再对$\sigma$和$\tau$求导。此时这四项都是$0$。因此$F$的所有导数在$[\sigma : \sigma y_0 : \tau : \tau w_0]$处都是$0$。但这不可能，因为$F$是光滑的。

*第三部分。* 设$U = \mathbb{A}^2$为坐标为$y, w$的仿射坐标图，并设
$$ T = \{ (q, [\sigma : \tau]) \in U \times \mathbb{P}^1 : \sigma\hat{P}(q) + \tau\hat{R}(q) = 0 \} . $$
我们断言$\varphi^{-1}(U)$在$U$上同构于$T$。由@eq:cubs-chart可知，存在态射$T \to S$，$(y, w, [\sigma : \tau]) \mapsto [\sigma : \sigma y : \tau : \tau w]$。反方向地，我们将$p = [x : y : z : w]$映到$(\varphi(p), [x : z])$。它在$\varphi^{-1}(U)$上有定义：在$l$上有$x \ne 0$，在$m$上有$z \ne 0$，其他地方二者都不为$0$。它映入$T$中，并且是第一个映射的右逆，因为这两项断言都是闭条件，且在$l$和$m$之外成立。剩下要说明：点$(q, [\sigma : \tau])$属于$T$，会被映回自身。对$\sigma, \tau \ne 0$，这由公式可直接看出。对$\tau = 0$，有$\hat{P}(q) = 0$，因此$P_1(1, y) = -wP_2(1, y)$和$P_2(1, y) \ne 0$。它的像是$l$中的点$[1 : y : 0 : 0]$，而$\varphi$将它映到$([1 : y], [-P_2 : P_1]) = ([1 : y], [1 : w])$。$\sigma = 0$的情形类似。

在除$q_i$以外的$q$处，映射$T \to U$是同构，逆映射为$q \mapsto (q, [\hat{R}(q) : -\hat{P}(q)])$。在$q_i$附近，我们使用@prop:blw-local，其局部参数为$s = \hat{P}$和$t = -\hat{R}$。集合$sb = ta$连同$[a : b] = [\tau : \sigma]$就是$T$。因此$T$在那里是$q_i$的吹胀。这类坐标图共有四个，它们覆盖$\mathbb{P}^1 \times \mathbb{P}^1$。
:::

## 从二次曲面到平面

::: definition def:cubs-general (六个处于一般位置的点)
我们说$\mathbb{P}^2$中六个不同的点是**三次曲线的一般位置六点**，如果其中没有三点共线，且六个点不全在一条圆锥曲线上。
:::

::: lean def:cubs-general
:::

@fig:cubs-six-points展示了一个例子。$u_0, u_1, u_2$中的三次形式具有$10$个系数。每个点给出一个线性条件。

::: lemma lem:cubs-dimension (过六个点的三次曲线) {lean="none: Mathlib does not count the conditions that six points in general position put on cubic forms, which needs the linear algebra of the space of cubic forms in three variables"}
设$p_1, \dots, p_6$是六个点，它们对三次曲线处于一般位置。在这六个点处都为零的三次型构成维数为$4$的向量空间$W$。
:::

::: proof
过五个点$p_i$且满足$i \ne j$的二次曲线不经过$p_j$（@prop:pvar-five-points）。将其方程乘以一个在$p_j$处不为$0$的线性形式。所得乘积是一个三次型，它在五个点处为零，但在$p_j$处不为零。因此，六个条件中没有一个能由其余条件推出，且$\dim W = 10 - 6 = 4$。
:::

$W$的一组基$G_0, \dots, G_3$给出有理映射$\mathbb{P}^2 \dashrightarrow \mathbb{P}^3$，$u \mapsto [G_0(u) : \dots : G_3(u)]$。换一组基，会使这个映射相差$\mathbb{P}^3$的一个射影变换。

::: theorem thm:cubs-six-points (三次曲面与六个点) {lean="none: Mathlib has no blow-up of P^2 at six points and no rational maps given by cubics, so this theorem has no statement there"}
1. 设$S$为光滑三次曲面。存在$\mathbb{P}^2$中的六个处于一般位置的点，使得$S$同构于在这些点处对$\mathbb{P}^2$的吹胀。有理映射$\mathbb{P}^2 \dashrightarrow S$由经过这些点的三次曲线所成空间$W$的一组基给出。
2. 反过来，设$p_1, \dots, p_6$是对三次曲线处于一般位置的六个点。则$W$的一组基定义了一个从$\mathbb{P}^2$在$p_1, \dots, p_6$处的吹胀到某个光滑三次曲面的同构，其方向为从该吹胀到该曲面。
3. $27$条直线是三类曲线的像。一类是$p_i$上方的$6$条例外曲线$a_i$，另一类是过$p_i$和$p_j$的$15$条直线的严格变换$c_{ij}$。还有过五个点$p_i$（$i \ne j$）的$6$条二次曲线的严格变换$b_j$。
:::

::: proof
*第一部分，六个点。* 我们选择坐标使得 $q_1 = ([0 : 1], [0 : 1])$。有理映射
$$ \chi : \mathbb{P}^2 \dashrightarrow \mathbb{P}^1 \times \mathbb{P}^1 , \qquad [u_0 : u_1 : u_2] \mapsto ([u_0 : u_1], [u_0 : u_2]) $$ {#eq:cubs-chi}
在$p_1 = [0 : 0 : 1]$和$p_2 = [0 : 1 : 0]$处没有定义。由@prop:blw-quadric与$[X : Y : Z] = [u_0 : u_2 : u_1]$可知，$\mathbb{P}^1 \times \mathbb{P}^1$在$q_1$处的吹胀是$\mathbb{P}^2$在$p_1$和$p_2$处的吹胀。映射$\chi$是这一部分的同构，即把$u_0 \ne 0$同构地映到$x \ne 0$，$z \ne 0$。由@prop:cubs-contraction的第一部分可知，这一部分包含$q_2, \dots, q_5$。设$p_3, \dots, p_6$为平面中对应的点。则由@prop:cubs-contraction可知，$S$是$\mathbb{P}^2$在$p_1, \dots, p_6$处的吹胀。

*第一部分，方程。* 由于$P$和$R$在$q_1$处为零，因此它们不含$y^2w$和$yw^2$项。而$P(u_0, u_1, u_0, u_2)$和$R(u_0, u_1, u_0, u_2)$的其他项包含$u_0$。所以
$$ P(u_0, u_1, u_0, u_2) = u_0C , \qquad R(u_0, u_1, u_0, u_2) = u_0D $$ {#eq:cubs-two-conics}
用次数为$2$的$C$和$D$式。我们将$\chi$代入@eq:cubs-psi，并除以公因式$u_0$。这得到
$$ \psi \circ \chi : \ [u_0 : u_1 : u_2] \mapsto [u_0D : u_1D : -u_0C : -u_2C] . $$ {#eq:cubs-four-cubics}
代入$\chi$后，$P$和$R$的各项按如下方式变化，再除以$u_0$：
$$ \begin{array}{c|ccccc} P & x^2z & xyz & y^2z & x^2w & xyw \\ \hline C & u_0^2 & u_0u_1 & u_1^2 & u_0u_2 & u_1u_2 \end{array} \qquad \begin{array}{c|ccccc} R & xz^2 & xzw & xw^2 & yz^2 & yzw \\ \hline D & u_0^2 & u_0u_2 & u_2^2 & u_0u_1 & u_1u_2 \end{array} $$ {#eq:cubs-table}
$u_2^2$不出现在$C$中，$u_1^2$也不出现在$D$中，因此$C(p_1) = 0$和$D(p_2) = 0$成立。并且$C$和$D$在$p_3, \dots, p_6$处为零。所以@eq:cubs-four-cubics中的四个三次曲线在六个点处都为零。它们线性无关，因为$S$不在一个平面内。

*第一部分，无公因式。* 假设一个不可约形式$g$整除四个三次多项式。则$g$整除$C$和$D$。根据@prop:cubs-contraction的第一部分，$C$和$D$与$u_0 \ne 0$仅有有限多个公共零点。因此$g = u_0$至多是一个常数。于是由@eq:cubs-table可知，$P$中没有项$xyw$和$y^2z$，$R$中也没有项$xw^2$和$yzw$。在$y = w = 1$条件下，形式$P$和$R$在$q_1$处没有线性部分。这与@prop:cubs-contraction的第二部分矛盾。

*第一部分，一般位置。* 设$V$为四次立方曲线的空间。假设$C'$是一条通过其中三个点的直线，或者没有三个点共线且$C'$是经过六个点的圆锥曲线。在第二种情况下，$C'$是不可约的。设$u \in C'$是一个不在六个点中的点，使得$V$的并非所有形式在$0$处都为零。这样的点有无穷多个。在$u$处消失的$V$的形式构成一个子空间$V_u$，其维数为$3$。每个这样的形式至少与$C'$有$3 \deg C' + 1$个公共零点。因此根据贝祖定理（@thm:bzt-bezout），它在$C'$上是$0$的。若$u'$是另一个这样的点，则$V_u \subseteq V_{u'}$，且两个子空间相等。所以$u$和$u'$在$S$中的像相同。但映射$S \to \mathbb{P}^2$将$u$的像映射回$u$。这产生矛盾。因此六个点对立方曲线而言处于一般位置。由@lem:cubs-dimension可知，$V$是空间$W$。

*第二部分，方程。* 我们选取坐标使$p_1 = [0 : 0 : 1]$和$p_2 = [0 : 1 : 0]$。于是$u_0 = 0$是经过$p_1$和$p_2$的直线，而在其余点处$u_0 \ne 0$。设$C$为经过除$p_2$外所有点的二次曲线，$D$为经过除$p_1$外所有点的二次曲线。由@prop:pvar-five-points知它们存在且不可约。我们有$C(p_2) \ne 0$和$D(p_1) \ne 0$，因为六个点不在一条二次曲线上。由于$C(p_1) = 0$和$D(p_2) = 0$，我们可以从下往上读出@eq:cubs-table。因此存在形式$P$和$R$满足@eq:cubs-two-conics。我们令$F = P + R$，并断言$F$是光滑的。

*第二部分，$P$和$R$的公共零点。* 我们证明：在$\mathbb{P}^1 \times \mathbb{P}^1$中的每个公共零点$q$处，$P$和$R$的线性部分线性无关。若$x \ne 0$和$z \ne 0$，则$q = \chi(u)$，其中$u_0 = 1$，并且在$q$附近，函数$P$和$R$分别是多项式$C(1, u_1, u_2)$和$D(1, u_1, u_2)$。二次曲线$C$和$D$有四个公共点$p_3, \dots, p_6$。由@thm:bzt-bezout可知没有其他公共点，且交数为$1$。所以切线不同（@prop:bzt-multiplicities）。现在设$x = 0$。则$P = \beta y^2z$，其中$\beta$是$C$中$u_1^2$的系数。它为$C(p_2) \ne 0$。所以$z = 0$。同样，由$z = 0$可得$x = 0$，因为$D(p_1) \ne 0$。所以唯一的另一个公共零点是$q_1 = ([0 : 1], [0 : 1])$。在$y = w = 1$处，线性部分为$\alpha x + \beta z$和$\gamma x + \delta z$，而由@eq:cubs-table可知
$$ C(0, u_1, u_2) = u_1(\beta u_1 + \alpha u_2) , \qquad D(0, u_1, u_2) = u_2(\gamma u_2 + \delta u_1) . $$
如果线性部分相关，则$\alpha\delta = \beta\gamma$，且$[0 : -\alpha : \beta]$是$C$与$D$的公共零点。这不可能，因为$p_3, \dots, p_6$不在直线$u_0 = 0$上。

*第二部分，$F$是光滑的。* 假设$F$及其导数在$p = [x : y : z : w]$处为$0$。先设$p$是$l$上的一点，即直线$z = w = 0$上的一点。则$P_1$和$P_2$在$[x : y]$处为$0$，因此$P = gB$，其中$g$是关于$x, y$的一次形式，$B$是关于$x, y$和$z, w$分别为次数$1$和$1$的形式。在$u_0C = g(u_0, u_1) \, B(u_0, u_1, u_0, u_2)$中，不可约形式$C$整除第二个因子。所以$C(p_2)$是$B(0, 1, 0, 0) = 0$的倍数，矛盾。直线$x = y = 0$的情形相同，只需换用$R$、$D$和$p_1$。现在设$p$不在这两条直线上。则
$$ 0 = xF_x + yF_y = 2P + R , \qquad 0 = zF_z + wF_w = P + 2R , \qquad 0 = F = P + R $$
在$p$处。所以$P = R = 0$在$p$处，且$q = ([x : y], [z : w])$是公共零点。我们用$x$和$y$中的一个非零坐标去除$p$，对另外两个坐标作缩放，并使用@eq:cubs-chart。$F$的导数都是$0$，所以存在某个满足$\sigma, \tau \ne 0$的$\sigma\hat{P} + \tau\hat{R}$，它在$q$处没有线性部分。这与前一步矛盾。

*第二部分，结束。* 所以$S = V(F)$是一个光滑三次曲面，且$F = P + R$如@eq:cubs-pr所示。点$q_1$是$P$和$R$的公共零点，其余的是$\chi(p_3), \dots, \chi(p_6)$。由第一部分的证明，$S$是$\mathbb{P}^2$沿$p_1, \dots, p_6$的吹胀，而到$S$的映射由$W$的一组基给出。

*第三部分。* 在这个构造中，$a_3, \dots, a_6$是截线$n_2, \dots, n_5$，而$c_{12}$是$u_0 = 0$的严格变换，即$n_1$。在二次曲线$C = 0$上不在$D = 0$上的点处，@eq:cubs-four-cubics的值落在$z = w = 0$上。所以$b_2 = l$，同样地$b_1 = m$。这些都是$S$上的直线。空间$W$与点的顺序无关，所以$S$在射影映射下与顺序无关。因此按另一种顺序，我们看到所有$a_i$、$b_j$和$c_{ij}$都是直线。这些是$6 + 6 + 15 = 27$条不同的曲线，所以它们都是$S$上的直线。
:::

::: figure fig:cubs-six-points {fig=g7-cubs-six-points width=0.85}
六个对三次多项式而言处于一般位置的点，这里是正五边形的顶点和它的中心。左图：连接其中两点的$15$条直线。右图：经过其中五点的$6$条二次曲线。在吹胀后的平面上，这些曲线和六条例外曲线成为三次曲面的$27$条直线。
:::

$S$的一个平面截线属于一条经过这六个点的三次曲线。对于三切平面，这条三次曲线由一条直线$c_{ij}$和一条二次曲线组成，或者由三条直线组成。

::: check chk:cubs-six-points
1. 六个点位于一条圆锥曲线上，其中没有三个点共线。由经过这些点的三次曲线所定义的映射，将哪条曲线映射到一个点？
2. 设$u$是六个点之外的一个点。$u$满足什么条件，才能使它在$S$上的像不在任何一条$27$线上？
3. 经过这六个点的哪条三次曲线由同一平面内的三条直线$a_1$、$b_2$和$c_{12}$组成？
:::
