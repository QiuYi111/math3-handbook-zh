---
title: 高次形式
---

1次形式测量一个向量。2次形式测量一对向量$\mathbf{u}$、$\mathbf{v}$，或它们所张成的小平行四边形。在平面上，自然的度量是A1的有向面积：
$$ (dx \wedge dy)(\mathbf{u}, \mathbf{v}) = \det \begin{pmatrix} u_1 & v_1 \\ u_2 & v_2 \end{pmatrix} = u_1 v_2 - u_2 v_1 . $$ {#eq:df-dx-dy}
由@thm:det-volume可知，它的绝对值是平行四边形的面积。当从$\mathbf{u}$到$\mathbf{v}$是逆时针转向时，符号为$+$；是顺时针转向时，符号为$-$（@fig:df-wedge-area）。因此$(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -(dx \wedge dy)(\mathbf{u}, \mathbf{v})$，并且$(dx \wedge dy)(\mathbf{u}, \mathbf{u}) = 0$。

::: figure fig:df-wedge-area {fig=n2-wedge-area width=0.85}
(a) 向量 $\mathbf{u} = (2, 0.5)$ 和 $\mathbf{v} = (0.7, 1.5)$ 张成一个面积为 $2.65$ 的平行四边形。从 $\mathbf{u}$ 到 $\mathbf{v}$ 是逆时针转向，$(dx \wedge dy)(\mathbf{u}, \mathbf{v}) = 2.65$。(b) 换一种顺序，转向是顺时针，$(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -2.65$。
:::

## k次形式

对于一组指标$I = (i_1, \dots, i_k)$，其中$1 \le i_1 < i_2 < \dots < i_k \le n$，以及$\mathbb{R}^n$中的向量$\mathbf{v}_1, \dots, \mathbf{v}_k$，令
$$ dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \begin{pmatrix} (\mathbf{v}_1)_{i_1} & \cdots & (\mathbf{v}_k)_{i_1} \\ \vdots & & \vdots \\ (\mathbf{v}_1)_{i_k} & \cdots & (\mathbf{v}_k)_{i_k} \end{pmatrix} . $$ {#eq:df-dx-list}
这个矩阵保留$n \times k$矩阵的列$\mathbf{v}_1, \dots, \mathbf{v}_k$，以及与它们对应的行$i_1, \dots, i_k$。因此，$dx_I$测量的是平行六面体在$x_{i_1}, \dots, x_{i_k}$的坐标空间中于$\mathbf{v}_1, \dots, \mathbf{v}_k$上的投影的有向体积。

::: definition def:k-form (k次微分形式)
设$k \ge 1$。定义在$U$上的$k$次**微分形式**（或称$k$次形式）是一个表达式
$$ \omega = \sum_{I} a_I \, dx_I , $$
其中求和遍历长度为$k$的递增列表$I$，系数$a_I$是定义在$U$上的函数。在点$\mathbf{x}$处，它将$k$个向量映射到数值$\omega(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \sum_I a_I(\mathbf{x}) \, dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k)$。一个$0$-形式是定义在$U$上的函数。
:::

::: lean def:k-form
:::

有$\binom{n}{k}$个长度为$k$的递增指标组，因此$\mathbb{R}^n$上的$k$次形式有$\binom{n}{k}$个系数；当$k > n$时，唯一的$k$次形式是0。根据行列式的规则（@def:determinant），$\omega(\mathbf{x})$对每个向量都是线性的，两个向量交换位置时符号改变，两个向量相等时取值为0。$dx_1 \wedge \dots \wedge dx_n$这个$n$次形式给出$n$个向量的行列式，即它们所张成平行六面体的有向体积。

## 楔积

$dx \wedge dy$中的符号$\wedge$表示形式的一种乘积。对于任意顺序的指标$j_1, \dots, j_k$，令$dx_{j_1} \wedge \dots \wedge dx_{j_k}$由@eq:df-dx-list给出，其中矩阵的行按$j_1, \dots, j_k$的顺序排列。若两个指标相等，矩阵有两行相同，该形式为0。若不相等，就把行按递增顺序排列；每交换两行，符号就改变一次。因此$dx_{j_1} \wedge \dots \wedge dx_{j_k} = \pm dx_I$，其中$I$是排序后的指标组。

::: definition def:wedge-product (楔积) {lean="none: Mathlib has the wedge product only for alternating maps without a topology, not for continuous alternating maps"}
设$\alpha = \sum_I a_I \, dx_I$为$k$-形式，$\beta = \sum_J b_J \, dx_J$为$l$-形式，定义在$U$上。它们的**楔积**是$(k + l)$-形式。
$$ \alpha \wedge \beta = \sum_{I} \sum_{J} a_I b_J \; dx_{i_1} \wedge \dots \wedge dx_{i_k} \wedge dx_{j_1} \wedge \dots \wedge dx_{j_l} . $$ {#eq:df-wedge}
对于函数$f$，$f \wedge \beta = f \beta$。
:::

::: proposition prop:df-wedge-rules (楔积的运算律) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
设$\alpha$为一个$k$-形式，$\beta$为一个$l$-形式，$\gamma$为一个$m$-形式，定义在$U$上。

1. 它对每个因子都是线性的，并且$(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$。
2. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$。特别地，对于1次形式，$\beta \wedge \alpha = -\alpha \wedge \beta$，且$\alpha \wedge \alpha = 0$。
3. 对于点处的1-形式$\alpha_1, \dots, \alpha_k$和向量$\mathbf{v}_1, \dots, \mathbf{v}_k$，$(\alpha_1 \wedge \dots \wedge \alpha_k)(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \big( \alpha_l(\mathbf{v}_m) \big)_{l, m = 1}^{k}$。
:::

::: proof
1. 线性性由@eq:df-wedge得出。结合律两边都是若干项 $a_I b_J c_K$ 乘以同一行中三个$dx$指标组的乘积，再求和。
2. 由线性性可知，只需考虑$\alpha = dx_I$和$\beta = dx_J$。要把$dx_J$的$l$个因子移到$dx_I$的$k$个因子前面，需让每个这样的因子越过$k$个因子。这是一个个相邻因子对换，共$kl$次，每次对换都会改变符号。对于$k = l = 1$，我们得到$\alpha \wedge \alpha = -\alpha \wedge \alpha$，所以$\alpha \wedge \alpha = 0$。
3. 两边关于每个$\alpha_l$都是线性的：左边由第1部分得出，右边是因为行列式对每一行都是线性的。每个$\alpha_l$都是$dx_1, \dots, dx_n$的倍数之和。所以只需考虑$\alpha_l = dx_{j_l}$，此时$\alpha_l(\mathbf{v}_m) = (\mathbf{v}_m)_{j_l}$，两边@eq:df-dx-list中的行列式相同，行依次为$j_1, \dots, j_k$。
:::

## 空间中的形式

在$\mathbb{R}^3$中，我们按循环顺序写出2-形式$dy \wedge dz$、$dz \wedge dx$、$dx \wedge dy$。对于场$\mathbf{F} = (P, Q, R)$和向量$\mathbf{u}$，$\mathbf{v}$，@eq:df-dx-list给出
$$ \big( P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy \big)(\mathbf{u}, \mathbf{v}) = \mathbf{F} \cdot (\mathbf{u} \times \mathbf{v}) , $$ {#eq:df-two-form-flux}
因为三个$2 \times 2$行列式是叉积的坐标。因此这个2-形式，即$\mathbf{F}$的通量形式，测量了$\mathbf{F}$通过$\mathbf{u}$和$\mathbf{v}$上的小平行四边形的通量。同样地，$f \, dx \wedge dy \wedge dz$给出$f \det(\mathbf{u}, \mathbf{v}, \mathbf{w})$，即$f$乘以有符号体积。在空间中，函数对应于0-形式和3-形式，向量场对应于1-形式和2-形式。

::: example ex:df-wedge-3d (空间中的楔积)
设$\alpha = a_1 \, dx + a_2 \, dy + a_3 \, dz$和$\beta = b_1 \, dx + b_2 \, dy + b_3 \, dz$的系数都是常数。用@prop:df-wedge-rules展开：项$dx \wedge dx$、$dy \wedge dy$和$dz \wedge dz$都是0，而$dy \wedge dx = -dx \wedge dy$。于是
$$ \alpha \wedge \beta = (a_2 b_3 - a_3 b_2) \, dy \wedge dz + (a_3 b_1 - a_1 b_3) \, dz \wedge dx + (a_1 b_2 - a_2 b_1) \, dx \wedge dy . $$
这些系数是$\mathbf{a} \times \mathbf{b}$的坐标。再乘一个因子$\gamma = c_1 \, dx + c_2 \, dy + c_3 \, dz$，就得到$\alpha \wedge \beta \wedge \gamma = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{c} \; dx \wedge dy \wedge dz = \det(\mathbf{a}, \mathbf{b}, \mathbf{c}) \, dx \wedge dy \wedge dz$。
:::

::: check chk:df-k-forms
1. 计算$(dx \wedge dz)(\mathbf{u}, \mathbf{v})$，其中$\mathbf{u} = (1, 2, 3)$，$\mathbf{v} = (0, 1, -1)$。
2. 将$(dx + 2 \, dy) \wedge (3 \, dx - dy)$表示为$dx \wedge dy$的倍数。
3. $\mathbb{R}^5$上的3-形式有多少个系数？
:::
