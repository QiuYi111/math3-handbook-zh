---
title: 应用
---

本节用这个方法解四个经典问题。每个问题的难点往往在第一步，即证明极值存在，而不在方程。

## 椭球体内最大的盒子

求内接于椭球内的、面与坐标平面平行的最大长方体。
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 , \qquad a, b, c > 0 . $$
由对称性，长方体的中心在原点，一个顶点$(x, y, z)$满足$x, y, z > 0$，且在椭球面上，体积为$V = 8xyz$。在椭球面的紧致部分$E_+$上，即$x, y, z \ge 0$的部分，$V$有最大值。在$E_+$的边界上有一个坐标为0，体积为0，所以最大值在满足$x, y, z > 0$的点处取得。该点是$V$在整个椭球面上的局部极大值点，因为$\nabla g = (2x/a^2, 2y/b^2, 2z/c^2) \ne \mathbf{0}$，定理在此适用。

这些方程是
$$ 8yz = \frac{2\lambda x}{a^2} , \qquad 8xz = \frac{2\lambda y}{b^2} , \qquad 8xy = \frac{2\lambda z}{c^2} . $$
把它们分别乘以$x$、$y$和$z$：每个等式左边都变成$8xyz$，所以
$$ \frac{x^2}{a^2} = \frac{y^2}{b^2} = \frac{z^2}{c^2} . $$
这三个相等的数之和为1，所以每个都是$\tfrac13$。顶点是$(a, b, c)/\sqrt3$，最大体积是
$$ V = \frac{8abc}{3\sqrt3} . $$
椭球的体积是$\tfrac43 \pi abc$（第11章证明这一点），所以最大长方体占其体积的$2/(\sqrt3 \, \pi) \approx 0.368$，无论$a$、$b$和$c$取什么值。@fig:lag-box是情形$a = 2$、$b = \tfrac32$、$c = 1$，其中$V = 8/\sqrt3 \approx 4.619$。

::: figure fig:lag-box {fig=n2-box-in-ellipsoid width=0.55}
内接于半轴分别为$2$、$\tfrac32$和$1$的椭球内的最大长方体。其一个顶点$(2, \tfrac32, 1)/\sqrt3$位于椭球上，体积为$8/\sqrt3 \approx 4.619$。
:::

## 一点到曲线的距离

求抛物线$y = x^2$上最接近$\mathbf{p} = (0, 2)$的点，如图@fig:lag-distance所示。在约束$g(x, y) = y - x^2 = 0$下，我们最小化平方距离$f(x, y) = x^2 + (y - 2)^2$。它的最小点与距离相同，但导数更简单。

抛物线无界，所以第一步需要一个论证。原点在抛物线上，到$\mathbf{p}$的距离为2。抛物线上到$\mathbf{p}$距离不超过2的点组成闭且有界的集合$K$，它非空。所以$f$在$K$上有最小值，而在$K$外$f > 4$，这就是整条抛物线上的最小值。

梯度$\nabla g = (-2x, 1)$永不为零。方程是
$$ 2x = -2\lambda x , \qquad 2(y - 2) = \lambda , \qquad y = x^2 . $$
如果$x = 0$，则$y = 0$和$\lambda = -4$。如果$x \ne 0$，则$\lambda = -1$，因此$y = \tfrac32$和$x = \pm \sqrt{3/2}$。数值为$f(0, 0) = 4$和$f(\pm\sqrt{3/2}, \tfrac32) = \tfrac32 + \tfrac14 = \tfrac74$。所以最近的点是$(\pm \sqrt{3/2}, \tfrac32)$，距离为$\sqrt7/2 \approx 1.323$。

原点也满足这些方程，但不是极小点。沿抛物线，$f(x, x^2) = x^4 - 3x^2 + 4$，它在$x = 0$处有局部最大值。拉格朗日方程找出$f$沿曲线的所有驻点，只有比较函数值才能分出哪些是极小点。

::: figure fig:lag-distance {fig=n2-distance-to-curve width=0.5}
抛物线 $y = x^2$ 和点 $\mathbf{p} = (0, 2)$。以 $\mathbf{p}$ 为圆心、半径为 $\sqrt7/2$ 的圆，与抛物线在两个最近点相切，从 $\mathbf{p}$ 到这两个点的线段垂直于抛物线。原点也满足这些方程，但在其附近，抛物线位于虚线所示半径为 2 的圆内部：它在此处是距离的局部最大值。
:::

图显示了其中的几何关系。在最近点$\mathbf{q}$处，方程$\nabla f = \lambda \nabla g$说明$\mathbf{q} - \mathbf{p}$与曲线正交。这对每条光滑曲线和不在其上的每一点$\mathbf{p}$都成立。这就是从一点到道路的最短路径与道路成直角的原因。

## 平均值不等式

正数$x_1, \dots, x_n$的算术平均值是$(x_1 + \dots + x_n)/n$，它们的几何平均值是$(x_1 x_2 \cdots x_n)^{1/n}$。

::: proposition prop:lag-am-gm (平均值不等式)
对于所有正数 $x_1, \dots, x_n$，
$$ (x_1 x_2 \cdots x_n)^{1/n} \le \frac{x_1 + \dots + x_n}{n} , $$
仅当$x_1 = x_2 = \dots = x_n$时取等。
:::

::: proof
固定 $s > 0$，设 $P(\mathbf{x}) = x_1 x_2 \cdots x_n$在所有满足 $x_i \ge 0$ 和 $x_1 + \dots + x_n = s$ 的点集 $T$ 上成立。点集 $T$ 是闭且有界的，因此 $P$ 在 $T$ 上取得最大值。该最大值为正，因为 $P(s/n, \dots, s/n) > 0$，所以它在点 $\mathbf{a}$ 处取得，该点满足所有 $a_i > 0$，否则 $P$ 将为零。于是 $\mathbf{a}$ 是 $P$ 在点集 $x_1 + \dots + x_n = s$ 上的一个局部极大值，且位于开集 $U = (0, \infty)^n$ 内。

约束$g(\mathbf{x}) = x_1 + \dots + x_n$的梯度是$\nabla g = (1, \dots, 1) \ne \mathbf{0}$。由于在$U$上$\partial_i P(\mathbf{x}) = P(\mathbf{x})/x_i$，拉格朗日定理给出对所有$i$都有$P(\mathbf{a})/a_i = \lambda$。所以所有$a_i$都等于$P(\mathbf{a})/\lambda$，因而等于$s/n$，且$\mathbf{a}$是$T$上使$P$最大的唯一点。由此在$T$上得到$x_1 \cdots x_n \le (s/n)^n$，仅在$\mathbf{a}$处取等。取$s = x_1 + \dots + x_n$的$n$次方根。
:::

::: lean prop:lag-am-gm
:::

证明显示了许多不等式的规律：要证明$F \le G$，固定$G$，通过乘子表明$F$的最大值至多为$G$。@exr:lag-weighted-am-gm以这种方式证明了加权形式。

## 特征值作为极值

设$A$是实对称$n \times n$矩阵，$Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x} = \sum_{j,k} a_{jk} x_j x_k$是它的二次型（@def:quadratic-form）。线性代数证明了$A$有实特征值，并且有标准正交的特征向量基（@thm:spectral-real），还证明了瑞利商$Q(\mathbf{x})/\mathbf{x} \cdot \mathbf{x}$介于最小和最大特征值之间（@thm:rayleigh）。乘子法用微积分给出第二个结论，以及第一个结论的一部分。

::: proposition prop:rayleigh-quotient-extremum (瑞利商的极值)
设$A$为一个实对称$n \times n$矩阵，且设$Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$。在单位球面$\lVert \mathbf{x} \rVert = 1$上，二次型$Q$的最大值为$\lambda_{\max}$，最小值为$\lambda_{\min}$。取到这些极值的每一个点都是$A$的特征向量，对应的特征值分别为$\lambda_{\max}$或$\lambda_{\min}$。$A$的每一个实特征值都位于$\lambda_{\min}$与$\lambda_{\max}$之间。
:::

::: proof
单位球是闭且有界的，且$Q$连续，因此两个极值都存在。取约束$g(\mathbf{x}) = \mathbf{x} \cdot \mathbf{x} = 1$，其中$\nabla g = 2\mathbf{x}$在球面上不为零。函数$Q$的偏导数为
$$ \partial_i Q(\mathbf{x}) = \sum_k a_{ik} x_k + \sum_j a_{ji} x_j = 2 (A\mathbf{x})_i , $$
因为$a_{ji} = a_{ij}$，所以$\nabla Q = 2A\mathbf{x}$。在球面上$Q$取极值的点$\mathbf{u}$处，拉格朗日定理给出$2A\mathbf{u} = 2\lambda \mathbf{u}$。因此$\mathbf{u}$是特征向量，其特征值为$\lambda = \lambda \, \mathbf{u} \cdot \mathbf{u} = \mathbf{u} \cdot A\mathbf{u} = Q(\mathbf{u})$，即极值。若$\mu$是实特征值，且对应单位特征向量为$\mathbf{w}$，则$\mu = Q(\mathbf{w})$介于$\lambda_{\min}$与$\lambda_{\max}$之间。
:::

::: lean prop:rayleigh-quotient-extremum
:::

所以，实对称矩阵有实特征值和实特征向量，我们不需要复数就能看出这一点。最大特征值的特征向量，是二次型取值最大的方向。@fig:lag-rayleigh说明了这一点。
$$ A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix} , \qquad Q(\cos t, \sin t) = \tfrac72 + \tfrac32 \cos 2t + 2 \sin 2t . $$
最后一个表达式的振幅是$\sqrt{9/4 + 4} = \tfrac52$，因此$Q$在圆上介于$\tfrac72 - \tfrac52 = 1$和$\tfrac72 + \tfrac52 = 6$之间，1 和 6 是$A$的特征值。@exr:lag-second-eigenvalue通过添加约束求出其余特征值。

::: figure fig:lag-rayleigh {fig=n2-rayleigh-sphere width=0.85}
(a) 单位圆，以及$Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$的等值线$Q = 6$和$Q = 1$。它们与圆在特征向量$\pm \mathbf{v}_1 = \pm(2, 1)/\sqrt5$和$\pm \mathbf{v}_2 = \pm(1, -2)/\sqrt5$处相切。(b) $Q$沿圆的取值，介于特征值 1 和 6 之间。
:::

::: check chk:lag-applications
1. 在$x, y, z \ge 0$且$x + y + z = 6$的条件下，求$xyz$的最大值。
2. 在单位圆上，求$2x^2 + 2xy + 2y^2$的最大值和最小值，以及取到这两个值的点。
:::
