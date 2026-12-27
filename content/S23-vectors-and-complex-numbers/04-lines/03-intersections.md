---
title: 两条线相交之处
---

两条道路在交叉口相交，地图制作者需要确定这个交叉点的位置。两条铁路轨道并列运行，彼此永不相交。一条道路和一条人行道可能在一段路途中共用同一路段。在平面上，两条直线仅表现出这三种情况：一个公共点、没有公共点，或所有点都相同。本节利用向量证明这三种情况，并求出公共点。

## 三种情况

当一点同时位于两条直线$\mathbf{r} = \mathbf{a} + t\mathbf{d}$和$\mathbf{r} = \mathbf{b} + s\mathbf{e}$上时，其位置向量为$\mathbf{a} + t\mathbf{d}$，对应某个$t$，同时也等于$\mathbf{b} + s\mathbf{e}$，对应某个$s$。因此我们必须求解
$$ \mathbf{a} + t\mathbf{d} = \mathbf{b} + s\mathbf{e} $$ {#eq:lines-meet}
对于两个数$t$和$s$。每个解对应一个公共点。

::: theorem thm:lines-meet-plane (平面上的两条直线)
设$\ell$为平面内的直线$\mathbf{r} = \mathbf{a} + t\mathbf{d}$，$m$为直线$\mathbf{r} = \mathbf{b} + s\mathbf{e}$。

(a) 若$\mathbf{d}$与$\mathbf{e}$不平行，则这两条直线恰好相交于一个点。

(b) 如果$\mathbf{d}$和$\mathbf{e}$平行，这两条直线要么是同一条直线，要么没有公共点。
:::

::: proof
（a）将@eq:lines-meet写成$t\mathbf{d} + (-s)\mathbf{e} = \mathbf{b} - \mathbf{a}$。由@thm:two-directions可知，存在唯一的数$t$和$-s$具有这一性质，因为$\mathbf{d}$与$\mathbf{e}$不平行。因此解是唯一的$(t, s)$，两条直线有且仅有一个公共点。

(b) 若$B$在$\ell$上，则两直线重合（由@prop:line-same-line）。假设$B$不在$\ell$上，且$\mathbf{e} = k\mathbf{d}$。若@eq:lines-meet存在解$(t, s)$，则$\mathbf{b} = \mathbf{a} + t\mathbf{d} - sk\mathbf{d} = \mathbf{a} + (t - sk)\mathbf{d}$，于是$B$在$\ell$上。因此不存在解，两直线无公共点。
:::

::: lean thm:lines-meet-plane
:::

上方的框中展示了该定理，正如本书中计算机已验证的证明助手Lean所表述的那样。你无需参考它继续阅读。

@fig:line-three-cases展示了三种情况。在情况（b）中，我们称这些直线为平行线，无论它们是否是同一条直线。

::: figure fig:line-three-cases {fig=s23-line-three-cases width=0.95}
平面内的两条直线。(a) 方向不平行，两直线交于一点。(b) 方向平行，两直线没有公共点。(c) 方向平行，两个方程表示同一条直线。
:::

## 寻找相遇点

分量形式下，@eq:lines-meet是两个方程，一个关于$x$，一个关于$y$，未知数为$t$和$s$。按代数卷中的方法求解它们。然后将$t$代入第一行，并用$s$在第二行进行验证。

::: example ex:line-meet
求直线 $\ell_1$: $\mathbf{r} = (1, 1) + t(2, 1)$ 与直线 $\ell_2$: $\mathbf{r} = (7, 1) + s(-1, 1)$ 的交点。

方向$(2, 1)$与方向$(-1, 1)$不平行，因此这两条直线相交于一点。方程@eq:lines-meet的分量形式是
$$ 1 + 2t = 7 - s, \qquad 1 + t = 1 + s. $$
第二个方程得到$s = t$。然后第一个方程得到$1 + 2t = 7 - t$，所以$t = 2$和$s = 2$。重点是$(1, 1) + 2(2, 1) = (5, 3)$。验证：$(7, 1) + 2(-1, 1) = (5, 3)$。@fig:line-meet显示了两条直线；两条直线都在参数值为2时到达交点。
:::

::: figure fig:line-meet {fig=s23-line-meet width=0.55}
直线$\ell_1$和$\ell_2$相交于$(5, 3)$。每条直线在此点对应的参数值为$t = s = 2$。
:::

当一条直线用向量方程表示，另一条用方程$n_1 x + n_2 y = c$表示时，计算会更简便。将第一条直线的参数方程代入第二条方程。你会得到一个关于一个未知数的方程。

::: example ex:line-meet-normal
兰兰的船的路径$\mathbf{r} = (1, 1) + t(2, 1)$与直线$3x + 4y = 12$在何处相交？将$x = 1 + 2t$和$y = 1 + t$代入方程：
$$ 3(1 + 2t) + 4(1 + t) = 12, \qquad 7 + 10t = 12, \qquad t = \tfrac{1}{2}. $$
会合点是$(1, 1) + \tfrac{1}{2}(2, 1) = (2, 1.5)$，即@fig:line-normal-equation点。如果船在12:00出发，它会在12:05穿过这条线。

如果方程$t$无解，则两条直线不相交。例如，相同的路径与直线$x - 2y = 3$得到$(1 + 2t) - 2(1 + t) = 3$，即$-1 = 3$。不存在$t$的值使其成立，因此这两条直线平行且不重合。如果该方程对每一个$t$都成立，则路径位于直线上。
:::

::: pitfall pit:line-same-parameter (用两个字母表示两条直线)
两条直线需要两个名称不同的参数。对于@ex:line-meet所示的直线，若你用$t$来表示两条直线，就必须解$1 + 2t = 7 - t$和$1 + t = 1 + t$。第一个方程给出$t = 2$，这里你恰好幸运了。对于$\mathbf{r} = (7, 1) + t(-1, 2)$所示的直线，同样的错误会得到$1 + 2t = 7 - t$和$1 + t = 1 + 2t$，从而得出$t = 2$和$t = 0$，于是错误地判断这两条直线不相交。两个参数属于两条不同的直线，它们在交点处可能具有不同的值。
:::

对于两艘船来说，相同的字母是有意义的：两者都有$t$这个时间。两条路径可以相交，尽管两艘船从未相遇，因为它们在不同时间经过交点。@exr:line-two-ships要求一个这样的例子。

::: check chk:intersections
1. 求$\mathbf{r} = (0, 0) + t(1, 1)$与$\mathbf{r} = (4, 0) + s(-1, 1)$的交点。
2. 直线$\mathbf{r} = (1, 0) + t(2, -1)$和直线$\mathbf{r} = (0, 3) + s(-4, 2)$会相交吗？
3. 直线$\mathbf{r} = (0, 2) + t(1, 1)$与直线$x + 3y = 10$在何处相交？
:::
