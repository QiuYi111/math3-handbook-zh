---
title: 二次曲面与二阶导数判别法
---

## 圆锥曲线与二次曲面

$\mathbb{R}^n$中的二次曲面是方程$x^{\mathsf T}Ax + 2b^{\mathsf T}x + c = 0$的解集，其中$A$是对称且非零的。若$Ax_0 = -b$有解，则作平移$x = x_0 + y$可消去线性部分，得到$y^{\mathsf T}Ay = k$，其中$k = -c - b^{\mathsf T}x_0$。这样的二次曲面有中心$x_0$。再对$y$作线性变换，就使该型成为$y_1^2 + \dots + y_p^2 - y_{p+1}^2 - \dots - y_{p+q}^2$。因此，符号$(p, q)$和$k$的正负决定了其在线性变换下的形状。

| 符号 | $Q = 1$ | $Q = 0$ | $Q = -1$ |
| --- | --- | --- | --- |
| $(2, 0)$ | 椭圆 | 一个点 | 空集 |
| $(1, 1)$ | 双曲线 | 两条相交直线 | 双曲线 |
| $(1, 0)$ | 两条平行线 | 一条直线 | 空集 |
| $(3, 0)$ | 椭球 | 一个点 | 空集 |
| $(2, 1)$ | 单叶双曲面 | 锥面 | 双叶双曲面 |

符号$(0, 2)$与符号$(2, 0)$给出相同的形状，只是$k$换成了$-k$；$(1, 2)$与$(2, 1)$也是如此。当$Ax_0 = -b$无解时，$A$是奇异的，二次曲面是抛物面（@exr:form-parabola）。@fig:form-quadrics展示了符号为$(2, 1)$的三个曲面。

::: figure fig:form-quadrics {fig=a2-form-quadrics width=0.95}
符号为$(2, 1)$的二次曲面$x^2 + y^2 - z^2 = k$。左：$k = 1$，单叶双曲面。中：$k = 0$，各向同性向量构成的锥面。右：$k = -1$，双叶双曲面。每个曲面用水平圆（彩色）和平面$y = 0$内的曲线（黑色）绘出。
:::

中间的锥面把另外两个曲面分开。锥内$Q < 0$，锥外$Q > 0$。在物理学中，用型$x^2 + y^2 - t^2$，这个锥面就是光锥，锥内的向量是类时的。

## 二阶导数判别法

设$f : \mathbb{R}^n \to \mathbb{R}$具有连续的二阶偏导数，$a$是临界点，且$\nabla f(a) = 0$。Hessian 矩阵$H$是偏导数$\partial^2f/\partial x_i\partial x_j$在$a$处的对称矩阵。泰勒定理给出
$$ f(a + h) = f(a) + \tfrac12h^{\mathsf T}Hh + r(h), \qquad r(h)/\lVert h \rVert^2 \to 0 \text{ as } h \to 0 . $$ {#eq:form-taylor}
所以在$a$附近，函数看来就像它的二次型，而$H$的符号决定该点的类型。

- 如果签名是$(n, 0)$，则$a$是一个严格局部最小值。
- 如果它为$(0, n)$，那么$a$是一个严格局部最大值。
- 若$n_+ > 0$和$n_- > 0$，则$a$是鞍点：在$a$的每一个邻域内，$f$的值既高于又低于$f(a)$。
- 若$H$为退化情形，且其他情况不成立，则该检验无结果。

第一种情形：设$\lambda > 0$是$H$的最小特征值。则$h^{\mathsf T}Hh \ge \lambda\lVert h \rVert^2$；对小的$h \neq 0$有$|r(h)| < \frac{\lambda}{4}\lVert h \rVert^2$，所以$f(a + h) > f(a)$。鞍点情形：取满足$u^{\mathsf T}Hu > 0$的$u$，以及满足$w^{\mathsf T}Hw < 0$的$w$。沿直线$a + tu$和$a + tw$，当$t \neq 0$很小时，函数分别上升和下降。最后一种情形中，$x^4 + y^2$和$-x^4 + y^2$在原点处的 Hessian 矩阵都是$\operatorname{diag}(0, 2)$，但前者在原点有极小值，后者没有。

::: example ex:form-double-well (一个双阱)
设$f(x, y) = x^4 - 2x^2 + y^2$。则$\nabla f = (4x^3 - 4x, 2y)$，它在$(0, 0)$和$(\pm1, 0)$处为零，且$H = \operatorname{diag}(12x^2 - 4, 2)$。在$(\pm1, 0)$处，Hessian 矩阵为$\operatorname{diag}(8, 2)$，符号为$(2, 0)$，所以这两点都是极小值点，且$f = -1$。在原点处，Hessian 矩阵为$\operatorname{diag}(-4, 2)$，符号为$(1, 1)$，是鞍点。@fig:form-hessian给出了等值线。
:::

::: figure fig:form-hessian {fig=a2-form-hessian width=0.8}
$f(x, y) = x^4 - 2x^2 + y^2$的等高线，取自@ex:form-double-well。两个极小值点（彩色点）附近的曲线接近椭圆，即正定型的等高线。鞍点（黑点）附近的曲线接近符号差为$(1, 1)$的型的双曲线，而且等高线$f = 0$在这里自交。
:::

含$n$个变量时，该判别法需要一个$n \times n$矩阵的符号，而@alg:form-inertia用精确的主元给出它，不需特征值。混合偏导数给出非对角元素，这时单看对角元素的符号不能决定任何事（@exr:form-mixed-hessian）。

::: check chk:form-quadrics
写出圆锥曲线$3x^2 + 2xy + 3y^2 = 1$和二次曲面$x^2 - y^2 - z^2 = 1$的名称。
:::
