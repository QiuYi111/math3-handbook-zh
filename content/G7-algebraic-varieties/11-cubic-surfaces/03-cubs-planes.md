---
title: 五个平面
---

## 过一条直线的平面

设$S = V(F)$为光滑三次曲面。由@thm:grsm-lines-surfaces可知，它包含一条直线$l$。由@prop:cubs-plane-sections可知，过$l$的平面$H$与$S$相交于$l$和一条二次曲线。当我们将$H$绕$l$旋转时，这条二次曲线随之改变。对哪些平面，它是一对直线？

我们选择坐标$x, y, z, w$，使得$l$为$z = w = 0$。由于$F = 0$在$l$上，$F$的每一项都包含$z$或$w$。我们按$x$和$y$的幂次排序：
$$ F = ax^2 + bxy + cy^2 + dx + ey + f . $$ {#eq:cubs-sorted}
这里$a, \dots, f \in k[z, w]$是$0$或形式，其中$a, b, c$为$1$次，$d, e$为$2$次，$f$为$3$次。过$l$的平面是如下集合
$$ H_{[\lambda : \mu]} = \{ [x : y : \lambda s : \mu s] \} , \qquad [\lambda : \mu] \in \mathbb{P}^1 , $$ {#eq:cubs-pencil}
而$[x : y : s]$是$H_{[\lambda : \mu]}$中的坐标，其中$l$为直线$s = 0$。截线为
$$ F(x, y, \lambda s, \mu s) = s \, (ax^2 + bxy + cy^2 + dxs + eys + fs^2) , $$ {#eq:cubs-section}
其中$a, \dots, f$现在表示在$(\lambda, \mu)$处的取值。括号内的因子是$H_{[\lambda : \mu]}$的*剩余二次曲线*。

::: lemma lem:cubs-conic (当圆锥曲线是一对直线时) {lean="none: Mathlib does not have the criterion that a ternary quadratic form is a product of two linear forms exactly when this determinant vanishes, in every characteristic"}
设$q = ax^2 + bxy + cy^2 + dxs + eys + fs^2$为系数在$k$中的形式，且
$$ \Delta(q) = 4acf + bde - ae^2 - cd^2 - fb^2 . $$ {#eq:cubs-delta}
则$\Delta(q) = 0$当且仅当$q$是两个一次形式的乘积。这在任意特征下均成立。
:::

::: proof
*坐标变换。* 设$q'$由$q$通过矩阵为$M$的线性代换得到。则$\Delta(q') = (\det M)^2\Delta(q)$。这是关于$a, \dots, f$和$M$的各元素、系数为整数的多项式恒等式。它在$\mathbb{Q}$上成立，因为$2\Delta(q)$是对称矩阵的行列式。
$$ \begin{pmatrix} 2a & b & d \\ b & 2c & e \\ d & e & 2f \end{pmatrix} . $$ {#eq:cubs-hessian}
因此它对每个域都成立。

*乘积。* 如果$q$是两个一次形式的乘积，那么在适当的坐标下，$q = xy$或$q = ax^2$。在这两种情形下都有$\Delta(q) = 0$。

*逆命题。* 设 $\Delta(q) = 0$。只需找到一点 $p$，使得 $q$及其前三阶导数均为 $0$。然后将 $p$移动到 $[0 : 0 : 1]$。在 $d = e = f = 0$处，因此 $q$是仅关于 $x$和 $y$的式子，且它为 $0$或两个一次形式的乘积（@prop:pvar-line-hypersurface）。

矩阵@eq:cubs-hessian将$(x, y, s)$映射为$q$的三个导数。若$\operatorname{char} k \ne 2$，其行列式为$0$，因此存在一点$p$，使得导数为$0$。欧拉公式$2q = xq_x + yq_y + sq_s$给出$q(p) = 0$。

设 $\operatorname{char} k = 2$。若 $b = d = e = 0$，则 $q = ax^2 + cy^2 + fs^2$是线性式的平方，因为 $k$中含有平方根。否则设 $p = [e : d : b]$。三个导数 $by + ds$、$bx + es$、$dx + ey$在 $p$处为 $0$。且 $q(e, d, b) = ae^2 + cd^2 + fb^2 + 3bde = \Delta(q) = 0$。
:::

对于剩余二次曲线，$\Delta$是所在平面的函数。由$a, \dots, f$的次数可知，它的五个项中，每一项或者是$0$，或者是关于$\lambda$和$\mu$的$5$次形式。例如，$acf$的次数为$1 + 1 + 3$，$bde$的次数为$1 + 2 + 2$。因此，若$\Delta \ne 0$，则至多有五个平面满足$\Delta = 0$。由@lem:cubs-conic的证明可知，含有同一条直线$l$的其他坐标只会使$\Delta$发生$\lambda, \mu$的线性代换和一个常数倍的变化。

@fig:cubs-five-planes展示了我们将要证明的内容。

::: definition def:cubs-tritangent (三切平面)
光滑三次曲面$S$的**三切平面**是指与$S$相交于三条直线的平面。
:::

::: lean def:cubs-tritangent
:::

如果这三条直线不共点，那么该平面就是两两交点这三个点的切平面。这就是这个名称的由来。

::: theorem thm:cubs-five-planes (过一条直线的五个平面) {lean="none: Mathlib has no tritangent planes of a smooth cubic surface with their parameters as zeros of a quintic, so this theorem has no statement there"}
设$l$是光滑三次曲面$S$上的一条直线。

1. 恰好有五个三切平面$H_1, \dots, H_5$包含$l$。它们的参数是$\Delta$的零点，且每个零点都是单根。
2. 设$l_i$和$l_i'$为$S$在$H_i$内的另外两条直线。这十条直线$l_1, l_1', \dots, l_5, l_5'$互不相同，它们都经过$l$，并且$S$中任何经过$l$且不等于$l$的直线都是其中之一。
3. 若$i \ne j$，则$l_i$和$l_i'$都不与$l_j$或$l_j'$相交。
:::

::: proof
*第一部分.* 由@lem:cubs-conic和@prop:cubs-plane-sections可知，过$l$的三切平面就是满足$\Delta = 0$的平面。形式$\Delta$或者为$0$，或者在$\mathbb{P}^1$上有零点。因此存在满足$\Delta = 0$的平面$H$。我们选取坐标，使得$H$为$w = 0$，即$[\lambda : \mu] = [1 : 0]$。我们断言，$\Delta$中$\lambda^4\mu$的系数不为$0$。于是$\Delta \ne 0$，该零点是单零点。由于这对每个零点都成立，所以共有五个。

平面$H$包含$l$以及$S$的另外两条直线$m$和$n$。在$H$中，直线$l$为$z = 0$。我们记 $F = F_H(x, y, z) + wQ$。我们对$\lambda = 1$按模$\mu^2$计数，即取$z = 1$，并按模$w^2$计数。

*第一种情形：$l$、$m$、$n$不共点。*那么我们可以选取$x$和$y$，使得$m$为$x = 0$且在$H$中$n$为$y = 0$。除以一个常数后，$F = xyz + wQ$。所以$b = z + b_1w$，其中$b_1$是常数，并且$w$整除$a$、$c$、$d$、$e$和$f$。$\Delta$中除$fb^2$以外的每一项都有两个因子，而$w$整除它们。所以
$$ \Delta \equiv -f_1\lambda^4\mu \pmod{\mu^2} , $$
其中$f_1$是$z^2w$在$F$中的系数。点$[0 : 0 : 1 : 0]$位于$S$上。$F$关于$x$、$y$、$z$的导数在该点均为$0$，关于$w$的导数为$f_1$。由于$F$是光滑的，$f_1 \ne 0$。

*第二种情形：$l$、$m$、$n$经过同一点$p$。* 我们选取$x$和$y$，使得$p = [0 : 1 : 0 : 0]$，并且使得$m$为$x = 0$、$n$为$x = z$，其中$H$。于是$F = xz(x - z) + wQ$。因此$a = z + a_1w$和$d = -z^2 + w(\cdots)$，而$w$将$b$分为$c$、$e$和$f$。在$\Delta$中，唯一不含因子$w^2$的项是$cd^2$。所以
$$ \Delta \equiv -c_1\lambda^4\mu \pmod{\mu^2} , $$
其中$c_1$是$y^2w$在$F$中的系数。在$p$处，$F$对$x$、$y$、$z$的导数分别为$0$，对$w$的导数为$c_1$。因此$c_1 \ne 0$。

*第二部分.* 两个平面$H_i$和$H_j$仅有一个$l$公共。因此这十条直线互不相同，且每一条都与$l$相交，因为它位于包含$l$的平面内。设$m \ne l$是$S$上的一条与$l$相交的直线。平面$H$由$l$和$m$确定，它与$S$相交于$l$，与$m$相交，并与第三条直线相交。所以$H$是其中一条$H_i$，而$m$是$l_i$或$l_i'$。

*第三部分.* $l_i$和$l_j$的公共点位于$H_i \cap H_j = l$中。于是$l$、$l_i$和$l_j$是$S$中经过同一点的三条直线。由@prop:cubs-three-lines知，它们位于一个平面内，但$H_i \ne H_j$。其他两对情形相同。
:::

::: figure fig:cubs-five-planes {fig=g7-cubs-five-planes width=0.85}
图中央画的是光滑三次曲面的一条直线$l$及其五个三切平面。每个平面还包含曲面的另外两条直线。曲面本身未画出。不同平面中的直线互不相交。
:::

所以每条$S$恰好与另外十条线相交。

::: example ex:cubs-fermat-planes (费马曲面的一条直线)
设$\operatorname{char} k \ne 3$，并设$l$为费马曲面上由$x + y = z + w = 0$给出的直线。我们用$u = x + y$和$v = z + w$代替$y$和$w$。由于$x^3 + y^3 = u(3x^2 - 3ux + u^2)$，平面$u = \lambda s$、$v = \mu s$的剩余圆锥曲线为
$$ \lambda(3x^2 - 3\lambda xs + \lambda^2s^2) + \mu(3z^2 - 3\mu zs + \mu^2s^2) = 0 $$ {#eq:cubs-fermat-conic}
坐标为$x$、$z$、$s$。利用$a = 3\lambda$、$b = 0$、$c = 3\mu$、$d = -3\lambda^2$、$e = -3\mu^2$和$f = \lambda^3 + \mu^3$可得
$$ \Delta = 36\lambda\mu(\lambda^3 + \mu^3) - 27\lambda\mu^4 - 27\lambda^4\mu = 9\lambda\mu(\lambda^3 + \mu^3) . $$
这个形式有五个单零点：$\lambda = 0$、$\mu = 0$和$\lambda = -\omega\mu$，其中$\omega^3 = 1$。平面$\mu = 0$为$z + w = 0$。它包含$l$以及另外两个立方根$\omega \ne 1$所对应的直线$x + \omega y = z + w = 0$。
:::

只要知道$H$与$S$交于三条不同的直线，证明中就只需用到$S$在一点处的一个导数。如果$S$在$l$之外有奇点，那么$\Delta$为$0$或有重零点（@exr:cubs-multiple-root）。

::: check chk:cubs-planes
1. 设$l$为@ex:cubs-fermat-planes中的直线。若$\operatorname{char} k \ne 2$，那么它的五个平面中，哪些平面内的三条直线共点？
2. 曲面$xyz = w^3$包含直线$x = w = 0$。计算这条直线的形式$\Delta$。这个结果说明了什么？
3. 在一个三切平面中，三条线中的两条可以相等吗？
:::
