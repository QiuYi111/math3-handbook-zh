---
title: 灯笼关系
---

设$L$是一个有三个洞的圆盘。它的边界由外圈$d_0$和三个洞的圆圈$d_1, d_2, d_3$组成。我们用$T_{d_j}$表示沿与$d_j$平行的曲线的扭转。三个洞位于一个三角形的顶点上，顺时针顺序为$1, 2, 3$。设$x$是环绕洞$1$和$2$的圆滑曲线，$y$环绕$2$和$3$，$z$环绕$3$和$1$（@fig:mcgs-lantern）。

::: figure fig:mcgs-lantern {fig=g17-mcgs-lantern width=1.0}
(a) 有三个洞的圆盘，以及每条都环绕两个洞的曲线$x, y, z$。(b) 从点$*$到各洞的弧$e_1, e_2, e_3$。(c) $e_1$在$T_xT_yT_z$作用下的像。它绕所有洞一圈，并绕洞$1$一圈。
:::

::: proposition prop:mcgs-lantern (灯笼关系) {lean="none: not in Mathlib"}
在$\operatorname{Mod}(L)$中，以及在每个包含$L$的曲面$S$的$\operatorname{Mod}(S)$中，
$$ T_xT_yT_z = T_{d_0}T_{d_1}T_{d_2}T_{d_3} . $$ {#eq:mcgs-lantern}
:::

这是**灯笼关系**。顺序很重要：$T_z$在前。

::: proof
如图选取从$d_0$上一点$*$到各$d_j$的弧$e_j$。它们把$L$割成一个圆盘。由@lem:mcgs-arcs可知，只需比较$e_j$在端点固定时的同伦像。

设$u_j$为从$*$出发，沿$e_j$绕$d_j$逆时针一圈再返回的闭路。设$X = u_1u_2$、$Y = u_2u_3$，以及$U = u_1u_2u_3$，它绕所有洞一圈。曲线$x$是闭路$X$去掉基点后的部分，$y$是$Y$。曲线$z$从洞$2$下方经过。若沿$e_1$走到$z$，再绕一圈，就得到$Z_1 = Uu_2^{-1}$；沿$e_3$走，则得到$Z_3 = u_2^{-1}U$。进入某条曲线的弧会向左转，所以它先顺时针绕一圈。这就给出下表。未提到的弧保持不动。

| 映射 | 弧的像 | 闭路的像 |
| --- | --- | --- |
| $T_x$ | 当$j = 1, 2$时，$e_j \mapsto X^{-1}e_j$ | $u_j \mapsto X^{-1}u_jX$ |
| $T_y$ | 当$j = 2, 3$时，$e_j \mapsto Y^{-1}e_j$ | $u_j \mapsto Y^{-1}u_jY$ |
| $T_z$ | 当$j = 1, 3$时，$e_j \mapsto Z_j^{-1}e_j$ | $u_j \mapsto Z_j^{-1}u_jZ_j$ |

现在我们来计算。$T_y$固定$Y$和$u_1$，所以它把$Z_1 = u_1Yu_2^{-1}$映到$u_1u_2^{-1}Y = u_1u_3$。因此
$$ T_xT_yT_z(e_1) = T_x(u_3^{-1}u_1^{-1}e_1) = u_3^{-1} \cdot X^{-1}u_1^{-1}X \cdot X^{-1}e_1 = U^{-1}u_1^{-1}e_1 . $$
同理，$T_xT_yT_z(e_2) = T_x(u_3^{-1}u_2^{-1}e_2) = U^{-1}u_2^{-1}e_2$。对于第三条弧$T_y$，它把$Z_3 = u_2^{-1}u_1Y$映到$Y^{-1}u_2^{-1}Yu_1Y$，所以$T_yT_z(e_3) = Y^{-1}u_1^{-1}Y^{-1}u_2 \cdot e_3 = Y^{-1}u_1^{-1}u_3^{-1}e_3$，而$T_x$又把它映到$u_3^{-1}X^{-1}u_2^{-1}X \cdot X^{-1}u_1^{-1}X \cdot u_3^{-1}e_3 = U^{-1}u_3^{-1}e_3$。等式右边，$T_{d_j}(e_j) = u_j^{-1}e_j$和$T_{d_0}(e_j) = U^{-1}e_j$，因为每条弧在$d_0$和$d_j$处都向左转。所以右边也把$e_j$映到$U^{-1}u_j^{-1}e_j$。

$L$中的映射按恒等扩充到$S$，所以该关系在$\operatorname{Mod}(S)$中成立。
:::

德恩知道这个关系，约翰逊重新发现了它@johnson1979。它一边有三个扭转，另一边有四个扭转，由此可以推出一个重要结论。

::: theorem thm:mcgs-perfect (阿贝尔化) {lean="none: not in Mathlib"}
1. 当$g \geq 3$时，从$\operatorname{Mod}(S_g)$到任意阿贝尔群的同态都是平凡的。
2. $\operatorname{Mod}(S_1) = \mathrm{SL}(2, \mathbb{Z})$的阿贝尔化是$\mathbb{Z}/12$。
:::

::: proof
1. 设$C$是一个亏格为$g - 3$、有四个边界圆圈的连通曲面。沿这些圆圈把$L$和$C$粘合起来。结果是一个闭曲面，亏格为$(g - 3) + 3 = g$，因此它是$S_g$。@eq:mcgs-lantern中的七条曲线都不把它分离。对$d_j$来说这是成立的，因为仍有三个圆圈连接$C$和$L$。曲线$x$、$y$和$z$把$L$割成两块，而且两块都与$C$接触。由@prop:mcgs-change和@eq:mcgs-conjugation可知，沿非分离曲线的所有扭转都是共轭的。所以它们在阿贝尔群中的像$t$相同，群运算用加法表示。灯笼关系给出$3t = 4t$，所以$t = 0$。由@thm:mcgs-dehn-lickorish可知，这些扭转生成$\operatorname{Mod}(S_g)$。
2. 设$h$是到一个阿贝尔群的同态。由辫子关系$h(T_a) = h(T_b) = t$，且$t$生成像。由$(T_aT_b)^6 = 1$得$12t = 0$。因此阿贝尔化是循环群，其阶整除$12$。由@thm:bsth-sl2可知存在到$\mathbb{Z}/12$的同态，满足$S \mapsto 3$和$U \mapsto 2$，因为$4 \cdot 3 = 6 \cdot 2 = 0$和$2 \cdot 3 = 3 \cdot 2$。它是满射，因为$3 - 2 = 1$。
:::

对于$g = 2$，阿贝尔化是$\mathbb{Z}/10$。这可由群的一个表示得出，但我们这里没有给出这个表示@korkmaz2002。Powell 是第一个证明第1部分的人@powell1978，而利用灯笼的简短证明归功于 Harer@farbmargalit2012。

::: check chk:mcgs-lantern
1. 为什么第1部分的证明对$g = 2$不成立？
2. 设$g \geq 3$。证明$\operatorname{Mod}(S_g)$没有指数为$2$的子群。
:::
