---
title: 雅可比矩阵
---

全导数$D\mathbf{f}(\mathbf{a})$是从$\mathbb{R}^n$到$\mathbb{R}^m$的线性映射。由@thm:matrix-of-map可知，它有一个$m \times n$矩阵，其列是标准基向量的像$D\mathbf{f}(\mathbf{a})\mathbf{e}_j$。由@prop:tot-directional-linear可知，这些列就是偏导数$\partial_j \mathbf{f}(\mathbf{a})$。因此，偏导数给出了导数的矩阵。

::: definition def:jacobian-matrix (雅可比矩阵)
设$\mathbf{f} = (f_1, \dots, f_m) \colon U \to \mathbb{R}^m$在$\mathbf{a} \in U$处所有偏导数都存在。函数$\mathbf{f}$在$\mathbf{a}$处的**雅可比矩阵**是$m \times n$矩阵
$$ J_{\mathbf{f}}(\mathbf{a}) = \begin{pmatrix} \partial_1 f_1(\mathbf{a}) & \cdots & \partial_n f_1(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 f_m(\mathbf{a}) & \cdots & \partial_n f_m(\mathbf{a}) \end{pmatrix} . $$ {#eq:tot-jacobian}
:::

::: lean def:jacobian-matrix
:::

第$i$行第$j$列的元素是$\partial_j f_i(\mathbf{a})$。第$i$行是坐标$f_i$的偏导数，第$j$列是向量$\partial_j \mathbf{f}(\mathbf{a})$。当$m = n$时，矩阵$J_{\mathbf{f}}(\mathbf{a})$的行列式叫做雅可比行列式，它衡量$\mathbf{f}$在$\mathbf{a}$附近如何改变面积和体积。第 11 章用它来作积分换元。

::: theorem thm:jacobian-represents-derivative (雅可比矩阵表示导数)
设$\mathbf{f} \colon U \to \mathbb{R}^m$在$\mathbf{a}$处可导。则$\mathbf{f}$的所有偏导数在$\mathbf{a}$处存在，且
$$ D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h} \qquad \text{for each } \mathbf{h} \in \mathbb{R}^n . $$ {#eq:tot-jacobian-derivative}
:::

::: proof
由@prop:tot-directional-linear可知，偏导数$\partial_j \mathbf{f}(\mathbf{a})$存在且等于$D\mathbf{f}(\mathbf{a})\mathbf{e}_j$。它的坐标是数$\partial_j f_i(\mathbf{a})$，因此它是矩阵$J_{\mathbf{f}}(\mathbf{a})$的第$j$列。由@thm:matrix-of-map可知，以$D\mathbf{f}(\mathbf{a})\mathbf{e}_j$为各列的矩阵是$D\mathbf{f}(\mathbf{a})$的矩阵。
:::

::: lean thm:jacobian-represents-derivative
:::

因此，对于可微映射，我们用偏导数来求导数，而偏导数就是单变量函数的导数。在坐标中，@eq:tot-jacobian-derivative表示
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) \approx \mathbf{f}(\mathbf{a}) + J_{\mathbf{f}}(\mathbf{a})\mathbf{h} , \qquad f_i(\mathbf{a} + \mathbf{h}) \approx f_i(\mathbf{a}) + \sum_{j=1}^n \partial_j f_i(\mathbf{a}) \, h_j , $$
误差与$\lVert \mathbf{h} \rVert$相比很小。

::: pitfall pit:tot-jacobian-exists (雅可比矩阵并不能使映射可微。)
@thm:jacobian-represents-derivative只有单向成立。函数$f$在@ex:tot-bad-function处的雅可比矩阵为$(0 \;\; 0)$，但它在该点不可微。在用$J_{\mathbf{f}}(\mathbf{a})$作为导数之前，先检验$\mathbf{f}$在$\mathbf{a}$处是否可微。@sec:tot-c1给出了检验的常规方法。
:::

::: example ex:tot-jacobian-examples (雅可比矩阵)
1. 对于$\mathbf{f}(x, y, z) = (xyz, \; x^2 + z)$我们得到$2 \times 3$矩阵
$$ J_{\mathbf{f}}(x, y, z) = \begin{pmatrix} yz & xz & xy \\ 2x & 0 & 1 \end{pmatrix} . $$
2. 对于函数$f \colon U \to \mathbb{R}$，雅可比矩阵是一行，$J_f(\mathbf{a}) = \big(\partial_1 f(\mathbf{a}) \;\; \cdots \;\; \partial_n f(\mathbf{a})\big)$。对于$f(x, y) = xy$，它是$(y \;\; x)$，与@ex:tot-derivative-examples一致。
3. 对于曲线$\boldsymbol{\gamma} \colon I \to \mathbb{R}^m$，有$n = 1$，它的雅可比矩阵是第3章的列$\boldsymbol{\gamma}'(t)$。对于$n = m = 1$，它是N1中的$1 \times 1$矩阵$(f'(a))$。
4. 对于映射$\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$，其雅可比矩阵在每一点处为$A$。
:::

::: example ex:tot-polar-jacobian (极坐标)
映射 $\mathbf{P}(r, \theta) = (r\cos\theta, \; r\sin\theta)$ 将极坐标转换为平面内的点。其雅可比矩阵是
$$ J_{\mathbf{P}}(r, \theta) = \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix} , \qquad \det J_{\mathbf{P}}(r, \theta) = r . $$
第一列是从原点向外指的单位向量，第二列是$r$倍的、逆时针方向的单位向量。@thm:c1-implies-differentiable表明$\mathbf{P}$可微，因此$D\mathbf{P}(r, \theta)$就是这个矩阵。

@fig:tot-jacobian-grid说明了这一点。$(r, \theta)$平面上的一个小正方形$[r, r + \delta] \times [\theta, \theta + \delta]$，映为圆环的一部分。这部分与平行四边形$J_{\mathbf{P}}(r, \theta)$（由该正方形得出）很接近，它的面积接近$r\delta^2$。
:::

::: figure fig:tot-jacobian-grid {fig=n2-jacobian-grid width=0.9}
(a) $(r, \theta)$平面中由边长为$\delta = 0.15$的正方形组成的网格，标出了位于$(r, \theta) = (1, 0.6)$处的正方形。(b) 在$\mathbf{P}$下网格线的像，它们分别是圆和射线。标出的正方形映为圆环中的阴影部分。虚线平行四边形是$\mathbf{P}(1, 0.6) + J_{\mathbf{P}}(1, 0.6)\,[0, \delta]^2$。阴影部分的面积是$0.0242$，平行四边形的面积是$r\delta^2 = 0.0225$。
:::

::: check chk:tot-jacobian
求函数$\mathbf{f}(x, y) = (x + y, \; xy, \; e^x)$在点$(0, 1)$处的雅可比矩阵。
:::
