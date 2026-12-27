---
title: 参数系
---

由维数定理，维数为$d$的诺特局部环有一个由$d$个生成元生成的定义理想，且不存在由更少生成元生成的定义理想。这样的生成元起着坐标的作用。

::: definition def:hsam-parameters (参数系)
设$(A, \mathfrak{m}, k)$是维数为$d$的诺特局部环。$A$的一个**参数系**是由$d$个元素构成的序列$x_1, \dots, x_d \in \mathfrak{m}$，这些元素生成$A$的定义理想。
:::

::: lean def:hsam-parameters
:::

这些元素不必生成$\mathfrak{m}$。它们必须截出闭点，所以$A/(x_1, \dots, x_d)$必须具有有限长度。若$d = 0$，则空序列是唯一的参数系。在$k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$中，变量构成一个参数系，任意幂$x_1^{a_1}, \dots, x_r^{a_r}$（其中$a_i \ge 1$）也构成一个参数系。

::: proposition prop:hsam-parameters-exist (参数的存在性与延拓)
设$(A, \mathfrak{m}, k)$是一个维数为$d$的诺特局部环。

1. $A$有一个参数系。
2. 对于所有 $x_1, \dots, x_i \in \mathfrak{m}$，我们有 $\dim A/(x_1, \dots, x_i) \ge d - i$。
3. 元素$x_1, \dots, x_i \in \mathfrak{m}$（其中$i \le d$）是某个参数系的开头，当且仅当$\dim A/(x_1, \dots, x_i) = d - i$。
:::

::: proof
1. 这是@thm:hsam-dimension的等式$\delta(A) = \dim A$。
2. 应用@prop:hsam-hypersurface的第1部分，共$i$次。
3. 记$B = A/(x_1, \dots, x_i)$。设$x_1, \dots, x_d$是一个参数系。将$B$除以$d - i$个元素，得到一个维数为$0$的环，因此由$B$的第2部分得$0 \ge \dim B - (d - i)$。再由$A$的第2部分得$\dim B = d - i$。反之，设$\dim B = d - i$。由$B$的第1部分，存在$x_{i + 1}, \dots, x_d \in \mathfrak{m}$，它们的像构成$B$的一个参数系。于是$A/(x_1, \dots, x_d)$具有有限长度，所以$x_1, \dots, x_d$是$A$的一个参数系。
:::

::: lean prop:hsam-parameters-exist
:::

由第3部分及@prop:hsam-hypersurface可知，非零因子$f \in \mathfrak{m}$是某个参数系的第一个元素。

## 锥面上的两对元素

设$A$为锥$xz = y^2$在原点处的局部环，因此$\dim A = 2$。

$(x, z)$是一个参数系。商环$A/(x, z)$为$k[y]/(y^2)$，长度为$2$。换句话说，$y^2 = xz$给出$\mathfrak{m}^2 \subseteq (x, z)$。

$(x, y)$不是参数系。商环$A/(x, y)$为$k[z]_{(z)}$，维数为$1$。从几何上看，平面$x = 0$沿直线$x = y = 0$与锥面相切，而在这条直线上$y$已经为零，所以第二个方程没有截去任何东西。平面$z = 0$与该直线只交于顶点（@fig:hsam-parameters）。

::: figure fig:hsam-parameters {fig=a7-hsam-parameters width=0.55}
锥面$xz = y^2$以及平面$x = 0$和$z = 0$从它上面截出的两条直线。这两条直线交于顶点。方程$x = z = 0$留下的环是$k[y]/(y^2)$，长度为$2$，它是一个粗点，顶点处的圆圈标出了它。
:::

::: check chk:hsam-parameters
1. 对于哪些$a, b \ge 1$，$(x^a, z^b)$是锥面在原点处的一个参数系？
2. $x$、$y$和$y - x$中，哪些是原点处节点的一个参数系？
3. 求$k[x, y, z]/(xy, xz)$在原点处局部环的一个参数系。
:::
