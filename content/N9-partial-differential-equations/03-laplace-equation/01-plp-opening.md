---
title: 稳态
---

## 从热传导到拉普拉斯方程

物体的温度$u$满足热方程$u_t = k \Delta u$。当温度不再随时间变化时，$u_t = 0$，因此
$$ \Delta u = \sum_{j=1}^n \frac{\partial^2 u}{\partial x_j^2} = 0 . $$ {#eq:plp-laplace}
设实值函数$u$在$U$上属于$C^2$类且满足$\Delta u = 0$，则称它在$U$上是调和函数。当物体内部有热源时，定常方程为$-\Delta u = f$。同一个方程也适用于电荷产生的电势，以及小挠度薄膜的高度。

定常温度能否有热点，即内部某点比它附近的所有点都热？热量会从该点流出，它就会冷却。所以这种状态不可能是定常的。本章把这个论证变成证明。

在$U$内部的最大值点，每个二阶导数$u_{x_j x_j}$至多为$0$。若$\Delta u > 0$，则不存在局部最大值（@prop:hder-no-interior-max）。对$\Delta u = 0$，这个论证略差一点：在该点处，所有二阶导数都可以是$0$。@sec:plp-mean-values的平均值性质补上了这个缺口。

## 调和多项式

每一个仿射函数都是调和的。在平面中，$(x + iy)^k$的实部和虚部都是调和的。在$\mathbb{R}^3$中，有更多这样的函数。

::: example ex:plp-degree-two (空间中次数为$2$的调和多项式)
设 $p = a x^2 + b y^2 + c z^2 + d xy + e yz + f zx$。则 $\Delta p = 2(a + b + c)$。因此 $p$ 是调和的，当且仅当 $a + b + c = 0$。这些多项式构成的空间维数为 $6 - 1 = 5$，一组基为
$$ x^2 - y^2 , \quad 2z^2 - x^2 - y^2 , \quad xy , \quad yz , \quad zx . $$
例如，$x^2 + y^2 + z^2$不是调和的：它的拉普拉斯算子是$6$。
:::

多项式$p$若满足$p(tx) = t^k p(x)$，则称为$k$次齐次多项式。这样的多项式在单位球面上的取值唯一确定它。@fig:plp-polynomials显示了三个调和多项式在球面上的零点位置。在每个球面上，它们都取正值和负值，且在球面上的平均值为$0$。这是平均值性质的第一个例子。

::: figure fig:plp-polynomials {fig=n9-plp-polynomials width=0.95}
三个调和多项式在单位球面上的零点集。（a）$x^2 - y^2$：两条过两极的大圆。（b）$2z^2 - x^2 - y^2$：两条纬线。（c）$xyz$：三条大圆。球背面的线用虚线表示。
:::

## 径向调和函数

哪些调和函数仅依赖于到原点的距离？设$u(x) = \varphi(r)$满足$r = |x|$和$\varphi$，且属于类$C^2$。由$r^2 = \sum x_j^2$得$\partial r/\partial x_j = x_j/r$，两次应用链式法则可得
$$ \Delta u = \varphi''(r) + \frac{n - 1}{r} \, \varphi'(r) , \qquad r > 0 . $$ {#eq:plp-radial-laplacian}

::: proposition prop:plp-radial (径向调和函数) {lean="none: Mathlib has no Laplacian of a radial function in R^n in terms of r"}
设$0 \le a < b \le \infty$，且设$\varphi$在$(a, b)$上属于$C^2$类。函数$u(x) = \varphi(|x|)$在球壳$a < |x| < b$上是调和的，当且仅当存在常数$A$和$B$，使得
$$ \varphi(r) = A \log r + B \ \ (n = 2) , \qquad \varphi(r) = A r^{2 - n} + B \ \ (n \ge 3) . $$ {#eq:plp-radial}
:::

由@eq:plp-radial-laplacian，该命题化归为关于$\varphi'$的、阶数为$1$的常微分方程。@exr:plp-radial要求给出证明。在$\mathbb{R}^3$中，函数$1/|x|$是点电荷的势。在原点附近也调和的径向函数满足$A = 0$，因为它在原点附近有界。所以它是常数。

## 运动

拉普拉斯算子与坐标轴的选取无关。这就是为什么球面是取平均值的天然集合。

::: proposition prop:plp-rotation (在刚体运动与伸缩下的不变性) {lean="none: this library has it only for a function on the whole space, not on an open set"}
设矩阵$R$为$n \times n$阶正交矩阵，$b \in \mathbb{R}^n$，$\lambda > 0$，且设$u$在$U$上属于$C^2$类。在满足$\lambda R x + b \in U$的$x$的开集上定义$v(x) = u(\lambda R x + b)$。则
$$ \Delta v(x) = \lambda^2 (\Delta u)(\lambda R x + b) . $$ {#eq:plp-rotation}
特别地，如果$u$是调和的，则$v$是调和的。
:::

::: proof
设矩阵$H$为函数$u$在点$\lambda R x + b$处的二阶导数矩阵。由链式法则（@thm:chain-rule-rn）连续运用两次可知，函数$v$在$x$处的二阶导数矩阵为$\lambda^2 R^{\mathsf T} H R$。其迹为$\Delta v(x)$。矩阵$R^{\mathsf T} H R$的迹等于矩阵$H R R^{\mathsf T} = H$的迹，即$(\Delta u)(\lambda R x + b)$。
:::

因此我们可以把一点移到原点，并把一个方向转到第一坐标轴。但并非每个线性变量变换都可以。对$u = x^2 - y^2$，函数$u(2x, y) = 4x^2 - y^2$的拉普拉斯算子为$6$。

::: check chk:plp-opening
1. 当$c$取何值时，$x^2 + cxy - y^2 + z$在$\mathbb{R}^3$中是调和的？
2. 求关于$|x|$的函数，使其在$\mathbb{R}^3$中满足$1 < |x| < 2$，在$|x| = 1$处取$1$，在$|x| = 2$处取$0$。它在$|x| = \frac32$处的值是多少？
3. 设$u$在$\mathbb{R}^n$上调和的。$x \mapsto u(-x)$调和吗？$x \mapsto u(x)^2$调和吗？
:::
