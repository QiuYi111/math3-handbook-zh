---
title: 二阶偏导数与海森矩阵
---

设$U \subseteq \mathbb{R}^n$为开集且$f \colon U \to \mathbb{R}$。若偏导数$\partial_i f = \partial f / \partial x_i$（@def:partial-derivative）在$U$上存在，则它又是一个定义在$U$上的函数，该函数本身也可能有偏导数。我们记作
$$ \partial_j \partial_i f = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial}{\partial x_j} \Big( \frac{\partial f}{\partial x_i} \Big) $$ {#eq:hder-second-partial}
表示先对$x_i$求偏导，再对$x_j$求偏导。记号中顺序很重要：最靠近$f$的算子先作用。在二元情形，我们也写作$f_x = \partial f / \partial x$和$f_{xy} = (f_x)_y = \partial^2 f / \partial y \, \partial x$。$\partial_j \partial_i f$中满足$i \ne j$的偏导数称为$f$的**混合偏导数**。

::: example ex:hder-first-hessian (手算二阶偏导数)
设 $f(x, y) = x^3 y + y^2$。则 $f_x = 3x^2 y$ 和 $f_y = x^3 + 2y$，且
$$ f_{xx} = 6xy, \qquad f_{xy} = 3x^2, \qquad f_{yx} = 3x^2, \qquad f_{yy} = 2 . $$
两个混合偏导数相等。在$(1, 2)$处，四个数值分别是$12$、$3$、$3$和$2$。
:::

在一点处的$n^2$个二阶偏导数排成一个方阵。

::: definition def:hessian (海森矩阵)
设$U \subseteq \mathbb{R}^n$为开集，$f \colon U \to \mathbb{R}$，且$\mathbf{a} \in U$。假设在$\mathbf{a}$附近偏导数$\partial_i f$存在，且所有二阶偏导数$\partial_j \partial_i f(\mathbf{a})$都存在。函数$f$在$\mathbf{a}$处的**海森矩阵**是$n \times n$矩阵
$$ H_f(\mathbf{a}) = \begin{bmatrix} \partial_1 \partial_1 f(\mathbf{a}) & \cdots & \partial_n \partial_1 f(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 \partial_n f(\mathbf{a}) & \cdots & \partial_n \partial_n f(\mathbf{a}) \end{bmatrix} , $$
第$i$行第$j$列的元素是$\partial_j \partial_i f(\mathbf{a})$。
:::

::: lean def:hessian
:::

$H_f(\mathbf{a})$的第$i$行是函数$\partial_i f$的偏导数，所以它是$\partial_i f$在$\mathbf{a}$处的梯度写成的一行。因此，海森矩阵是梯度的雅可比矩阵（@def:jacobian-matrix）：
$$ H_f(\mathbf{a}) = J_{\nabla f}(\mathbf{a}) . $$ {#eq:hder-hessian-jacobian}
当$\nabla f$在$\mathbf{a}$处可微时，它的导数是矩阵为$H_f(\mathbf{a})$的线性映射（@thm:jacobian-represents-derivative）。梯度告诉你$f$如何变化，海森矩阵告诉你梯度如何变化。

::: example ex:hder-hessian-three (三变量的海森矩阵)
设 $f(x, y, z) = xyz + x^2$。则 $\nabla f = (yz + 2x, \ xz, \ xy)$，且海森矩阵为
$$ H_f(x, y, z) = \begin{bmatrix} 2 & z & y \\ z & 0 & x \\ y & x & 0 \end{bmatrix} . $$
在$(1, 1, 1)$处，矩阵的所有元素都是1，只有对角线上的元素$2, 0, 0$不同。它是对称的，如@ex:hder-first-hessian所示。
:::

::: example ex:hder-quadratic-hessian (二次函数的海森矩阵)
设$A$为对称的$n \times n$矩阵，$\mathbf{b} \in \mathbb{R}^n$，且$f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$。在坐标下，$f(\mathbf{x}) = \tfrac12 \sum_{k, l} a_{kl} x_k x_l + \sum_k b_k x_k$。项$a_{kl} x_k x_l$当$k = i$时对$\partial_i f$的贡献为$a_{il} x_l$，当$l = i$时为$a_{ki} x_k$。由$a_{ki} = a_{ik}$可得
$$ \partial_i f(\mathbf{x}) = \sum_{l} a_{il} x_l + b_i , \qquad \nabla f(\mathbf{x}) = A\mathbf{x} + \mathbf{b} , \qquad H_f(\mathbf{x}) = A . $$
所以二次函数的海森矩阵是常数矩阵，它就是二次型的矩阵（@def:quadratic-form）。二次函数$\tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$是碗状、帽状还是鞍状，取决于$A$的特征值的符号，如@fig:hder-hessian-shapes所示。@sec:hder-taylor表明，每个$C^2$类函数在一点附近都像二次函数，只是用它的海森矩阵代替$A$。
:::

在所有三个例子中，海森矩阵都是对称的：$\partial_j \partial_i f = \partial_i \partial_j f$。这并非偶然，下一节在连续性条件下证明了这一点。没有该条件则不成立。

::: check chk:hder-hessian
1. 求$f(x, y) = e^{x} \sin y$在$(0, \pi/2)$处的海森矩阵。
2. 设 $f(x, y) = x^2 y^3$。计算 $f_{xy}$ 和 $f_{yx}$，并验证它们一致。
:::
