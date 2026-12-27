---
title: 函数的曲面积分
---

一个薄金属壳的形状为曲面$S$，它在点$\mathbf{x}$处的密度为$f(\mathbf{x})$，单位是克每平方厘米。壳上围绕$\mathbf{r}(u, v)$的一小块的面积接近$\lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$，质量接近$f(\mathbf{r}(u, v)) \, \lVert \mathbf{N}(u, v) \rVert \, \Delta u \, \Delta v$。对所有小块求和得到一个黎曼和，其极限就是壳的质量。

::: definition def:surface-integral-scalar (函数的曲面积分)
设$\mathbf{r}$是正则曲面片，参数域为$D$，设$S = \mathbf{r}(D)$，并设$f$是$S$上的连续函数。$f$在$S$上的**曲面积分**是
$$ \iint_S f \, dS = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-integral}
对于由有限多个曲面片拼成的曲面，如果各片的像只在边界处相交，那么它的积分就是各片积分之和。
:::

::: lean def:surface-integral-scalar
:::

右端的被积函数在$D$上连续，所以积分存在。取$f = 1$，我们得到@def:surface-area的面积。曲面积分具有第10章积分的规则。它关于$f$是线性的，当$f \ge 0$时非负，并且介于$\min f \cdot \operatorname{area}(S)$与$\max f \cdot \operatorname{area}(S)$之间。我们在@sec:surf-reparametrization中证明它与所取的参数化无关。

用曲面积分可以定义与平面区域相同的量。函数 $f$ 在 $S$ 上的平均值是 $\iint_S f \, dS / \operatorname{area}(S)$。密度为 $\rho$ 的壳体的质量为 $M = \iint_S \rho \, dS$，其质心的坐标为
$$ \bar{x} = \frac{1}{M} \iint_S x \, \rho \, dS , \qquad \bar{y} = \frac{1}{M} \iint_S y \, \rho \, dS , \qquad \bar{z} = \frac{1}{M} \iint_S z \, \rho \, dS . $$

## 例

::: example ex:surf-sphere-z2 (球面上的积分)
设$S$为以原点为中心、半径为$a$的球面。我们用两种方法计算$\iint_S z^2 \, dS$。用@ex:surf-sphere中的曲面片，有$z = a\cos\varphi$和$dS = a^2 \sin\varphi \, d\varphi \, d\theta$，所以
$$ \iint_S z^2 \, dS = \int_0^{2\pi} \int_0^\pi a^2 \cos^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \Big[ -\frac{\cos^3\varphi}{3} \Big]_0^\pi = \frac{4\pi a^4}{3} . $$
第二种方法利用对称性。交换坐标轴的空间旋转把球面映到自身，因此 $\iint_S x^2 \, dS = \iint_S y^2 \, dS = \iint_S z^2 \, dS$。三个积分之和为 $\iint_S a^2 \, dS = a^2 \cdot 4\pi a^2$，所以每个积分都是 $4\pi a^4 / 3$。
:::

第二种方法需要知道：曲面经过旋转后，积分不变。这由@sec:surf-reparametrization可得，也可以直接说明：若$Q$是正交矩阵，则曲面片$Q\mathbf{r}$的法向量长度为$\lVert Q\mathbf{r}_u \times Q\mathbf{r}_v \rVert = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$，这由@prop:cross-orthogonal可得，因为$Q$保持长度和点积不变。

::: example ex:surf-hemisphere-centroid (半球的质心)
设$H$为半径为$a$的球面的上半部分，密度恒为 1。它是@ex:surf-sphere在$[0, \pi/2] \times [0, 2\pi]$上的曲面片，面积为$2\pi a^2$。由对称性得$\bar{x} = \bar{y} = 0$。为求高度，
$$ \iint_H z \, dS = \int_0^{2\pi} \int_0^{\pi/2} a \cos\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^3 \cdot \frac{1}{2} = \pi a^3 , $$
所以$\bar{z} = \pi a^3 / (2\pi a^2) = a/2$。壳体的质心在中心与顶点连线的中点。半球体的质心更低，高度为$3a/8$。
:::

::: example ex:surf-plane-integral (平面片上的积分)
设$S$为平面$x + y + z = 1$被三个坐标面截出的三角形。它是$f(x, y) = 1 - x - y$在三角形$T$上的图像，该三角形的顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$。这里$\sqrt{1 + f_x^2 + f_y^2} = \sqrt{3}$，所以
$$ \iint_S x \, dS = \sqrt{3} \iint_T x \, dA = \sqrt{3} \int_0^1 x (1 - x) \, dx = \frac{\sqrt{3}}{6} . $$
$S$的面积是$\sqrt{3} \cdot \tfrac{1}{2}$，因此$x$在$S$上的平均值是$1/3$，即该三角形的$x$坐标。
:::

对于$D$上图像$z = g(x, y)$，由@prop:graph-surface-area可得一般公式
$$ \iint_S f \, dS = \iint_D f\big( x, y, g(x, y) \big) \sqrt{1 + g_x^2 + g_y^2} \, dA . $$ {#eq:surf-graph-integral}

::: check chk:surf-integral
1. 利用@ex:surf-sphere-z2中的对称性论证，计算半径为$a$的球面上的$\iint_S (x^2 + y^2) \, dS$。
2. 一个封闭的罐子由圆柱面$x^2 + y^2 = 1$、$0 \le z \le 2$和上下两个圆盘组成。计算$\iint z \, dS$在整个罐子上的值。
:::
