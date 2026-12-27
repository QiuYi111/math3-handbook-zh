---
title: 由若干曲面片拼成的曲面
---

球面、带盖圆筒的侧面，或者一个罐子的表面，无法用一个正则曲面片表示。我们把这样的曲面切成若干曲面片，对每一片应用@thm:stokes-patch，然后相加。各片的通量相加，就是整个曲面的通量。各片的线积分相加，就是整个曲面边界上的线积分，因为每条内部边都经过两次，一次正方向，一次反方向，两次相互抵消。@fig:sg-stokes-cancellation将表面分成四片来说明这一点。

::: figure fig:sg-stokes-cancellation {fig=n2-stokes-cancellation width=0.75}
表面分成四个曲面片，每片画出边界曲线，曲线略微画在片内。四个曲面片的法向量都向上。沿每条内部边，相邻两片的曲线方向相反，所以它们的线积分相互抵消。剩下的只是外边界，从上方看为逆时针方向。
:::

## 边界的方向

要相互抵消，各曲面片的定向必须一致。这要求曲面有定向，并且曲面片上指定与定向相符的边界方向。

::: definition def:sg-induced-orientation (边界诱导的定向) {lean="none: the definition uses a vector that points into a curved surface, which this library has not defined yet"}
设$S$是定向为$\mathbf{n}$的曲面，其边界$\partial S$是有限条分段$C^1$闭合曲线的并集。如果在$\partial S$的每点$\mathbf{p}$处，曲线的速度$\mathbf{v} \ne \mathbf{0}$满足向量$\mathbf{n}(\mathbf{p}) \times \mathbf{v}$指向$S$，那么这些曲线上的方向就是**诱导定向**。用$\partial S$表示带此方向的边界。
:::

对于定向为$\mathbf{n} = \mathbf{e}_3$的$xy$平面，向量$\mathbf{e}_3 \times \mathbf{v} = (-v_2, v_1, 0)$就是$\mathbf{v}$逆时针旋转四分之一周，所以该定义与@def:positively-oriented-boundary一致。对于矩形上的曲面片，若定向为$\mathbf{n} = \mathbf{N}/\lVert \mathbf{N} \rVert$，诱导定向就是@sec:sg-stokes-patch的边界曲线方向。用一句话说：沿着$\partial S$前进时让头朝向$\mathbf{n}$，曲面就在你的左边。如果把$\mathbf{n}$改成$-\mathbf{n}$，$\partial S$的方向也改变，斯托克斯公式两边都改变符号。

::: theorem thm:stokes-surface (斯托克斯定理) {lean="none: the statement uses surfaces made of several patches and the induced orientation, which this library has not defined yet"}
设$S$为紧致有向曲面，由有限个$C^2$类正则曲面片组成，这些片只在边界上相交，定向为$\mathbf{n}$。其边界$\partial S$是有限条分段$C^1$闭合曲线的并集，带有诱导定向。设$\mathbf{F}$是含有$S$的开集上的$C^1$类函数。则
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$ {#eq:sg-stokes}
:::

我们不证明这个一般定理。假设各曲面片是矩形上的映射，如@thm:stokes-patch所示。还假设每条内部边都是两个矩形的边的像，且方向相反。那么证明就是各曲面片上@eq:sg-stokes-patch之和。通量积分由@def:flux-integral相加，内部边上的线积分相互抵消。完整的证明必须说明定理中的每个曲面都可以这样切，还需要"带边曲面"的精确概念。这些是第G4卷《流形》中的工具。本章的每个曲面，我们都手动给出切法。

这个定理需要定向。@prop:mobius-not-orientable的莫比乌斯带没有定向，所以通过它的旋度通量没有意义，@thm:stokes-surface也对此不作说明。

## 推论

两个曲面$S_1$和$S_2$若有相同的边界，且边界上的诱导方向相同，则
$$ \iint_{S_1} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_{S_2} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-same-boundary}
因为两边都等于同一个线积分。所以我们可以选择较简单的曲面，如@fig:sg-same-boundary所示。

::: example ex:sg-hemisphere-disc (一个半球和一个圆盘)
设$\mathbf{F} = (y z, \ x z + x, \ x y)$，而$S$为单位球面的上半部分，取向外法向量。场$(yz, xz, xy)$是$xyz$的梯度，所以由@chk:sg-curl-div可知它满足$\mathbf{0}$，并且$\operatorname{curl} \mathbf{F} = \operatorname{curl}(0, x, 0) = (0, 0, 1)$。$S$的边界是单位圆，从上方看为逆时针方向。在$xy$平面内的单位圆盘$D$，若取法向量$\mathbf{e}_3$，则有相同的边界和相同的方向。在$D$上被积函数是$\operatorname{curl} \mathbf{F} \cdot \mathbf{e}_3 = 1$，所以
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_D 1 \, dA = \pi . $$
在半球上的直接计算需要@eq:surf-sphere-normal的法向量，并得到相同的结果（@exr:sg-hemisphere）。
:::

一个封闭曲面，例如球面或环面，没有边界。那么@eq:sg-stokes的左边等于0：
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0 \quad \text{for each closed oriented surface } S . $$ {#eq:sg-closed-curl}
对球面来说，可以用两个曲面片看出这一点。上半球和下半球都取向外法向量，它们的边界都是赤道，但方向相反。从上方看，上半球边界的走向是逆时针，下半球是顺时针。所以两个通量相互抵消。

斯托克斯定理也可以反方向使用。它把难算的线积分转化为通过我们自选曲面的通量。

::: example ex:sg-stokes-ellipse (线积分的通量)
设$C$为平面$z = y$截圆柱$x^2 + y^2 = 1$所得的曲线，从上方看为逆时针方向，并设$\mathbf{F} = (-y^3, \ x^3, \ -z^3)$。这条曲线是椭圆，若直接参数化，可得含有$\sin^4$和$\cos^4$的积分。Instead, let$S$是平面在圆柱内的部分，即$f(x, y) = y$在单位圆盘上的图形，取向上法向量$(0, -1, 1)$。其边界按诱导定向即为$C$。这里$\operatorname{curl} \mathbf{F} = (0, 0, 3x^2 + 3y^2)$，由@eq:surf-graph-flux可得
$$ \oint_C \mathbf{F} \cdot d\mathbf{r} = \iint_{x^2 + y^2 \le 1} 3(x^2 + y^2) \, dA = \int_0^{2\pi} \int_0^1 3 s^3 \, ds \, d\theta = \frac{3\pi}{2} . $$
:::

::: pitfall pit:sg-stokes-orientation (匹配法线与边)
斯托克斯定理的正负号取决于$\mathbf{n}$与$\partial S$的方向是否配合。上半球取向外法向量时，赤道从上方看必须是逆时针，而不是顺时针。使用定理前，在边上的一点检查右手定则。
:::

::: check chk:sg-stokes-surface
1. 设$S$为闭合的@chk:surf-integral容器，取向外法向量，且$\mathbf{F} = (x^2 z, \ e^y, \ \sin(xz))$。无需计算说明为何$\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0$。
2. 设$S$为圆柱侧面$x^2 + y^2 = 1$、$0 \le z \le 1$，取向外法向量。它的边有两个圆，求它们的诱导方向。
:::
