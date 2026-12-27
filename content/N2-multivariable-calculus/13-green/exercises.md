---
title: 练习
---

::: exercise exr:green-verify-rectangle {level=1}
设 $R = [0, 1] \times [0, 2]$ 和 $\mathbf{F} = (x^2 y, \ x y^2)$。并列计算 $\int_{\partial R} \mathbf{F} \cdot d\mathbf{r}$，计算 $\iint_R \operatorname{curl} \mathbf{F} \, dA$，并验证二者一致。
:::

::: exercise exr:green-compute {level=1}
使用格林公式计算线积分。每条曲线均按逆时针方向运行。

1. $\int_C (x + y) \, dx + (2x - y) \, dy$，其中$C$是顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$的三角形的边界。
2. $\int_C (3y - e^{\sin x}) \, dx + (7x + \sqrt{y^4 + 1}) \, dy$，其中 $C$ 是圆 $x^2 + y^2 = 4$。
3. $\int_C xy \, dx + (x^2 + y^2) \, dy$，其中 $C$ 是正方形 $[0, 2]^2$ 的边界。
:::

::: exercise exr:green-curl-div {level=1}
计算 $\operatorname{curl} \mathbf{F}$ 和 $\operatorname{div} \mathbf{F}$。

1. $\mathbf{F} = (x - y, \ x + y)$.
2. $\mathbf{F} = (e^x \cos y, \ -e^x \sin y)$.
3. 求$f(x, y) = x^2 y - y^3/3$的$\mathbf{F} = \nabla f$。
:::

::: exercise exr:green-orientation {level=1}
对每个区域，描述它的正向边界：包括哪些曲线，以及每条曲线的方向。

1. 不含原点周围半径为1的开圆盘的正方形 $[-3, 3]^2$。
2. 以原点为圆心、半径为4的圆盘，去掉以$(2, 0)$和$(-2, 0)$为圆心、半径为1的开圆盘。
3. 半圆盘$\{ (x, y) : x^2 + y^2 \le 1, \ y \ge 0 \}$。
:::

::: exercise exr:green-cycloid-area {level=2}
1. 使用@prop:area-line-integral求椭圆$(3\cos t, 2\sin t)$内部的面积，有两种方法：用$\int x \, dy$和用$-\int y \, dx$。
2. 一条摆线的拱形为$(t - \sin t, \ 1 - \cos t)$，对应$0 \le t \le 2\pi$。求该拱与$x$轴之间的区域面积。注意边界的方向。
:::

::: exercise exr:green-astroid {level=2}
星形线是曲线$(\cos^3 t, \ \sin^3 t)$，其中$0 \le t \le 2\pi$。证明它内部的面积是$3\pi/8$。
:::

::: exercise exr:green-shoelace-practice {level=2}
1. 用鞋带公式计算顶点为$(1, 0)$、$(5, 1)$、$(4, 4)$和$(0, 3)$（按此顺序）的四边形的面积。
2. 验证结果：通过一条对角线将四边形分成两个三角形，并使用行列式计算它们的面积。
3. 当按照$(1, 0)$、$(4, 4)$、$(5, 1)$、$(0, 3)$的顺序取顶点时，这个公式会给出什么结果？画出这个多边形。
:::

::: exercise exr:green-flux-practice {level=2}
设$\mathbf{F} = (x^3, y^3)$，设$C$为单位圆，按逆时针方向绕行。

1. 直接用向外法向量$\mathbf{n} = (\cos t, \sin t)$计算通量$\int_C \mathbf{F} \cdot \mathbf{n} \, ds$。
2. 再用@prop:green-flux-form计算一次。
:::

::: exercise exr:green-annulus-zero {level=2}
设$\mathbf{F} = \big( \ln(x^2 + y^2), \ 0 \big)$在$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上，设$A$为环形区域$1 \le \lVert \mathbf{x} \rVert \le 2$。

1. 计算 $\operatorname{curl} \mathbf{F}$ 和 $\iint_A \operatorname{curl} \mathbf{F} \, dA$。
2. 计算$\mathbf{F}$沿半径为1和2的两个圆周的线积分，方向均为逆时针，并验证@eq:green-annulus。
:::

::: exercise exr:green-shoelace-compute {level=2 compute=true}
编写@alg:shoelace的程序，或使用示例中的`Area`函数。

1. 计算内接于椭圆 $(2\cos t, \sin t)$ 的多边形的面积，其顶点位于 $t_k = 2\pi k/m$ 处，对应于 $m = 8, 16, 32, 64$，并求其与 $2\pi$ 的误差。
2. 证明这个面积为$m \sin(2\pi/m)$，并解释当$m$加倍时，误差约减少为原来的四分之一。
:::

::: exercise exr:green-angle-field {level=3}
设$\mathbf{A}$为@eq:green-angle-field的角度场。

1. 直接计算 $\int_C \mathbf{A} \cdot d\mathbf{r}$，其中 $C$是正方形 $[-1, 1]^2$的边界，方向为逆时针。利用正方形的对称性。
2. 格林定理对正方形而言并不给出 0，尽管$\operatorname{curl} \mathbf{A} = 0$在$\mathbf{A}$有定义的每一点上成立。
3. 设$C'$为正方形$[1, 2] \times [-1, 1]$的边界。求$\int_{C'} \mathbf{A} \cdot d\mathbf{r}$，无需计算。
:::

::: exercise exr:green-curl-limit {level=3}
设$\mathbf{F}$在开集$U$上属于类$C^1$，设$\mathbf{p} \in U$，且设$R_h$为边长为$h$、中心为$\mathbf{p}$的正方形。证明@eq:green-curl-limit：说明
$$ \Big| \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot d\mathbf{r} - \operatorname{curl} \mathbf{F}(\mathbf{p}) \Big| \le \max_{\mathbf{q} \in R_h} \big| \operatorname{curl} \mathbf{F}(\mathbf{q}) - \operatorname{curl} \mathbf{F}(\mathbf{p}) \big| $$
且右边当$h \to 0$时趋于 0。
:::

::: exercise exr:green-identities {level=3}
设$D$为满足格林定理的区域，其边界$\partial D$上的向外单位法向量为$\mathbf{n}$。设$u$和$v$在包含$D$的开集上属于类$C^2$，设$\Delta v = v_{xx} + v_{yy}$，且$\partial v / \partial n = \nabla v \cdot \mathbf{n}$。

1. 将@prop:green-flux-form应用于场$u \nabla v$，以证明格林第一恒等式
$$ \iint_D \big( u \, \Delta v + \nabla u \cdot \nabla v \big) \, dA = \int_{\partial D} u \, \frac{\partial v}{\partial n} \, ds . $$
2. 推导格林第二恒等式 $\iint_D (u \, \Delta v - v \, \Delta u) \, dA = \int_{\partial D} \big( u \, \partial v / \partial n - v \, \partial u / \partial n \big) \, ds$。
3. 假设$\Delta u = 0$在$D$上，且$u = 0$在$\partial D$上。证明$u = 0$在$D$上。
:::

::: exercise exr:green-zero-curl {level=3}
设$\mathbf{F} = (P, Q)$在$\mathbb{R}^2$上属于$C^1$类，且满足$\operatorname{curl} \mathbf{F} = 0$。定义$f(x, y)$为$\mathbf{F}$沿路径先从$(0, 0)$到$(x, 0)$、再到$(x, y)$的线积分，该路径由两条平行于坐标轴的线段组成。

1. 利用矩形上的格林定理，证明$f(x, y)$也等于沿路径先从$(0, 0)$到$(0, y)$、再到$(x, y)$的线积分。
2. 证明 $\nabla f = \mathbf{F}$。
3. 对于$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$上的角度场，这个论证在哪里不成立？
:::

::: exercise exr:green-planimeter {level=3 compute=true}
模拟一个线性平面仪，如同@sec:green-area所示，或使用示例中的函数`Planimeter`。

1. 让示踪器绕正方形$[1, 2] \times [-1, 0]$走一圈，臂长为$L = 3$。验证$L$乘以滚动量接近 1。
2. 将同一个正方形移到$[1, 2] \times [1, 2]$并重复操作。结果是否依赖于正方形的位置？
3. 让示踪器绕正方形转两圈，再顺时针转一圈。仪器显示什么？为什么？
:::

::: exercise exr:green-rectangle-lean {level=3 lean=true}
Mathlib 证明了矩形上格林定理的通量形式为`MeasureTheory.integral2_divergence_prod_of_hasFDerivAt`[@mathlib2026]。在这个陈述中，平面是`ℝ × ℝ`，场是一对函数`f g : ℝ × ℝ → E`。二重积分是迭代积分`∫ x in a₁..b₁, ∫ y in a₂..b₂, _`，边界项是四条边上的积分之和。将其应用于$f = Q$和$g = -P$，以便在 Lean 中陈述并证明@thm:green-rectangle，其中实函数$P$和$Q$在$\mathbb{R}^2$的每一点都可微，且导数连续。
:::

::: lean exr:green-rectangle-lean
:::

::: exercise exr:green-pick {level=4 source=pick1899}
一个格点多边形是指其顶点具有整数坐标的多边形。设$P$为一个格点多边形，其边界是一条简单闭合曲线，内部有$I$个格点，边界上有$B$个格点。证明皮克定理：
$$ \operatorname{area}(P) = I + \frac{B}{2} - 1 . $$
先证明顶点（角点）外没有其他格点的格点三角形的情形，并说明这种三角形的面积是$1/2$。再把一般的格点多边形分割成这样的三角形，然后计数。皮克于 1899 年发表了这一定理[@pick1899]。
:::
