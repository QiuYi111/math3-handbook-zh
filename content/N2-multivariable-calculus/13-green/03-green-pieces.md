---
title: 分割成若干块儿的区域
---

许多区域不是初等区域，但可以切成有限多个初等区域。L 形区域是两个矩形的并集，环形区域是四个四分之一圆环的并集。

::: proposition prop:green-pieces (格林公式对被分割成若干部分的区域适用) {lean="none: the proof needs Green's theorem for an elementary region, which this library has not stated yet"}
设$D$为一个闭且有界的集合，其边界是由有限条分段$C^1$的闭曲线构成的，并且这些曲线互不相交。假设$D = D_1 \cup \dots \cup D_k$，其中每个$D_i$均为基本区域，且任意两条曲线的边界最多在有限条分段$C^1$的曲线上相交。设$\mathbf{F} = (P, Q)$在包含$D$的某个开集上属于类$C^1$。则
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
对每一块应用@thm:green-elementary，再相加，
$$ \sum_{i=1}^k \int_{\partial D_i} P \, dx + Q \, dy = \sum_{i=1}^k \iint_{D_i} \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
两块只在零容积集上相交，所以由@prop:volume-additive，右边是$D$上的二重积分。

现在看左边。每一块$D_i$的边界由两类弧组成。外弧在$D$的边界上，内弧与另一块$D_j$共用。在内弧上的一点附近，$D_i$在一侧，$D_j$在另一侧。每一块都在自身边界的左侧，所以$\partial D_i$和$\partial D_j$沿这条弧的方向相反，如@fig:green-cancellation所示。由@thm:line-integral-reparametrization，沿这条弧的两个线积分相消。剩下的是外弧，每条外弧的左侧都是$D$。合起来，它们构成$\partial D$，方向为正向，所以左边是$\int_{\partial D} P \, dx + Q \, dy$。
:::

::: figure fig:green-cancellation {fig=n2-green-cancellation width=0.85}
L 形区域$D$被一条虚线段分成两个矩形$D_1$和$D_2$。$D_1$的边界沿虚线段向上，$D_2$的边界沿虚线段向下。沿虚线段的两个线积分相消，外侧的箭头构成$D$的边界。
:::

## 环形区域

设$A = \{ \mathbf{x} \in \mathbb{R}^2 : 1 \le \lVert \mathbf{x} \rVert \le 2 \}$。两条坐标轴把$A$分成四个四分之一圆环，每个都是初等区域。例如，第一象限中的四分之一圆环是$\varphi_1$与$\varphi_2(x) = \sqrt{4 - x^2}$的图像之间$0 \le x \le 2$上的区域，其中$\varphi_1(x) = \sqrt{1 - x^2}$当$x \le 1$，$\varphi_1(x) = 0$当$x \ge 1$。

由于该区域在其边界左侧且在内圆外侧，所以内圆沿顺时针方向，外圆沿逆时针方向，如@fig:green-annulus所示。记$C_r$为以原点为圆心、半径为$r$的圆，方向为逆时针。那么，对包含$A$的开集上的$C^1$类场$\mathbf{F}$，
$$ \int_{C_2} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint_A \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-annulus}

::: figure fig:green-annulus {fig=n2-green-annulus width=0.6}
环形区域$1 \le \lVert \mathbf{x} \rVert \le 2$被坐标轴上的虚线段分成四个四分之一圆环。外圆沿逆时针方向，内圆沿顺时针方向，所以环形区域在这两者各自的左侧。每条虚线段上，两个四分之一圆环的边界方向相反。
:::

::: example ex:green-annulus-field (环形区域上的场)
设$\mathbf{F} = (-y^3, x^3)$，因此$\operatorname{curl} \mathbf{F} = 3x^2 + 3y^2$。在极坐标下，@eq:green-annulus的右边是
$$ \int_0^{2\pi} \int_1^2 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \frac{3}{4} (2^4 - 1) = \frac{45\pi}{2} . $$
在由$(r\cos t, r\sin t)$参数化的$C_r$上，线积分是
$$ \int_0^{2\pi} \big( r^4 \sin^4 t + r^4 \cos^4 t \big) \, dt = r^4 \cdot \frac{3\pi}{2} , $$
因为$\int_0^{2\pi} \cos^4 t \, dt = \int_0^{2\pi} \sin^4 t \, dt = 3\pi/4$。所以左边是$16 \cdot 3\pi/2 - 3\pi/2 = 45\pi/2$。
:::

由@eq:green-annulus可知，若$\operatorname{curl} \mathbf{F} = 0$在环域上成立，则两个圆周上的线积分相等。该场在内圆内部不必有定义。下一节中我们将把它用于角度场，该场在原点处无定义。

::: pitfall pit:green-hole-orientation (内边界沿顺时针方向运行)
对于有孔洞的区域，一个常见的错误是让所有边界曲线都沿逆时针方向运行。此时环域的公式会写成$\int_{C_2} + \int_{C_1}$，但即使在$\mathbf{F} = (-y, x)$处就已经失效：二重积分是$2 \operatorname{area}(A) = 6\pi$，而$\int_{C_2} + \int_{C_1} = 8\pi + 2\pi = 10\pi$。当内圆沿顺时针方向运行时，我们得到$8\pi - 2\pi = 6\pi$。
:::

::: check chk:green-pieces
1. 将正方形$[-2, 2]^2$去掉开正方形$(-1, 1)^2$后，分成四个矩形，并指出两个边界正方形的方向。
2. 设$\mathbf{F}$在$\mathbb{R}^2$上（不含原点）属于类$C^1$，且满足$\operatorname{curl} \mathbf{F} = 0$。为何$\int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \int_{C_5} \mathbf{F} \cdot d\mathbf{r}$？
:::
