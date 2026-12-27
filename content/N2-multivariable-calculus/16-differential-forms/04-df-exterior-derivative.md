---
title: 外微分
---

@eq:df-differential的微分$df$把一个函数变成一个1-形式。外导数把$d$推广到每一阶的形式上。它使阶数增加1。

::: definition def:exterior-derivative (外导数)
设$\omega = \sum_I a_I \, dx_I$是定义在$U$上的一个$C^1$类$k$-形式。它的**外导数**是$(k + 1)$-形式
$$ d\omega = \sum_I da_I \wedge dx_I = \sum_I \sum_{j=1}^{n} \frac{\partial a_I}{\partial x_j} \, dx_j \wedge dx_I . $$ {#eq:df-d}
当$k = 0$时，它就是微分$df$。
:::

::: lean def:exterior-derivative
:::

所以我们对系数求导，而每个$dx_I$保持不变。当$dx_I$的因子不按升序排列时，该规则依然成立，因为排序时$dx_I$和$d(a_I \, dx_I)$改变的是同一个符号。为使叙述简洁，从现在起，本章中的形式和映射若未说明类别，均指光滑的，即属于$C^\infty$类。

## 梯度、旋度和散度

在$\mathbb{R}^3$中，设$f$为函数，$\mathbf{F} = (P, Q, R)$为向量场。对一个1-形式，@eq:df-d给出
$$ d(P \, dx + Q \, dy + R \, dz) = (P_y \, dy + P_z \, dz) \wedge dx + (Q_x \, dx + Q_z \, dz) \wedge dy + (R_x \, dx + R_y \, dy) \wedge dz , $$
因为项$P_x \, dx \wedge dx$、$Q_y \, dy \wedge dy$和$R_z \, dz \wedge dz$都是0。再用@prop:df-wedge-rules合并各项。借助@eq:df-two-form-flux中$\mathbf{F} \cdot (\mathbf{u} \times \mathbf{v})$的2-形式，得到三个公式：
$$ \begin{aligned} df &= f_x \, dx + f_y \, dy + f_z \, dz , \\ d(P \, dx + Q \, dy + R \, dz) &= (R_y - Q_z) \, dy \wedge dz + (P_z - R_x) \, dz \wedge dx + (Q_x - P_y) \, dx \wedge dy , \\ d(P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy) &= (P_x + Q_y + R_z) \, dx \wedge dy \wedge dz . \end{aligned} $$ {#eq:df-grad-curl-div}
在最后一行，$dy \wedge dz \wedge dx$和$dz \wedge dx \wedge dy$都等于$dx \wedge dy \wedge dz$，因为三个因子的循环移位相当于两次交换。因此，函数的外导数是其梯度的功形式。$\mathbf{F}$的功形式的外导数是$\operatorname{curl} \mathbf{F}$的通量形式。$\mathbf{F}$的通量形式的外导数是$\operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$。@fig:df-forms-table展示了这些对应关系。在平面中，$d(P \, dx + Q \, dy) = (Q_x - P_y) \, dx \wedge dy$是@def:scalar-curl的标量旋度。

::: figure fig:df-forms-table {fig=n2-forms-table width=1.0}
$\mathbb{R}^3$上每一阶的形式（上行），以及与之对应的函数和向量场（下行）。上行的外导数$d$在下行变成梯度、旋度和散度。1-形式通过功形式对应其系数构成的向量场，2-形式通过通量形式对应其向量场。
:::

## 两条规则

::: proposition prop:df-d-product (乘积法则) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
设$\alpha$是$k$-形式，$\beta$是$l$-形式，二者都是$U$上的$C^1$类形式。则
$$ d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta . $$ {#eq:df-d-product}
:::

::: proof
两边关于$\alpha$和关于$\beta$都是线性的，所以只需考虑$\alpha = f \, dx_I$和$\beta = g \, dx_J$。此时$\alpha \wedge \beta = fg \, dx_I \wedge dx_J$，再由$d(fg) = g \, df + f \, dg$得
$$ d(\alpha \wedge \beta) = g \, df \wedge dx_I \wedge dx_J + f \, dg \wedge dx_I \wedge dx_J . $$
第一项是$(df \wedge dx_I) \wedge (g \, dx_J) = d\alpha \wedge \beta$。在第二项中，把1-形式$dg$移过$dx_I$的$k$个因子；由@prop:df-wedge-rules，这会带来符号$(-1)^k$，这一项变为$(-1)^k (f \, dx_I) \wedge (dg \wedge dx_J) = (-1)^k \alpha \wedge d\beta$。
:::

::: theorem thm:d-squared-zero ($d \circ d = 0$)
设$\omega$是定义在$U$上的一个$C^2$类$k$-形式。则$d(d\omega) = 0$。
:::

::: proof
由线性性，只需考虑$\omega = f \, dx_I$。记$f_j = \partial f / \partial x_j$，$f_{jl} = \partial f_j / \partial x_l$。则$d\omega = \sum_j f_j \, dx_j \wedge dx_I$，且
$$ d(d\omega) = \sum_{j=1}^{n} \sum_{l=1}^{n} f_{jl} \, dx_l \wedge dx_j \wedge dx_I . $$
含$l = j$的项都是0，因为$dx_j \wedge dx_j = 0$。当$l \ne j$时，$(j, l)$和$(l, j)$中的项相互抵消：由施瓦茨定理（@thm:schwarz），$f_{jl} = f_{lj}$，并且$dx_j \wedge dx_l = -dx_l \wedge dx_j$。
:::

::: lean thm:d-squared-zero
:::

由@eq:df-grad-curl-div，关于$\mathbb{R}^3$中函数的定理给出$\operatorname{curl} \nabla f = \mathbf{0}$，关于1-形式的定理给出$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。这就是@prop:curl-grad-zero和@prop:div-curl-zero，是同一个定理的两种情形，只有一种证明。

## 闭形式与恰当形式

::: definition def:closed-form (闭形式)
$U$上的$k$-形式$\omega$是**闭形式**，如果$d\omega = 0$。
:::

::: lean def:closed-form
:::

::: definition def:exact-form (恰当形式)
设 $k \ge 1$。一个 $k$-形式 $\omega$ 在 $U$ 上是 **恰当形式**，如果存在一个 $(k - 1)$-形式 $\eta$ 在 $U$ 上，使得 $d\eta = \omega$。
:::

::: lean def:exact-form
:::

由@thm:d-squared-zero可知，每个恰当形式都是闭形式：若$\omega = d\eta$，则$d\omega = d(d\eta) = 0$。对于1-形式$\omega = \sum_i a_i \, dx_i$，@eq:df-d给出
$$ d\omega = \sum_{i < j} \Big( \frac{\partial a_j}{\partial x_i} - \frac{\partial a_i}{\partial x_j} \Big) \, dx_i \wedge dx_j . $$
所以，$\omega$是闭形式，当且仅当它的场$(a_1, \dots, a_n)$是闭场（@def:closed-field）；$\omega$是恰当形式，当且仅当该场是保守场（@def:conservative-field）。在空间中，$\mathbf{F}$的通量形式在$\operatorname{div} \mathbf{F} = 0$时是闭形式，在$\mathbf{F}$存在向量势时是恰当形式。第12章的问题——闭合场何时是保守场——就变成了：闭形式何时是恰当形式？@sec:df-poincare回答了这个问题。

::: check chk:df-d
1. 计算 $d(xy \, dz + z \, dx)$ 在 $\mathbb{R}^3$ 上的值。
2. 计算 $d(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$。
3. $\omega = yz \, dx + xz \, dy + xy \, dz$是否闭合？是否恰当？
:::
