---
title: 答案与解法
---

## 自我检测

::: answer chk:green-rectangle
1. $\operatorname{curl} \mathbf{F} = 2x - x = x$，所以积分是 $\int_0^3 \int_0^1 x \, dx \, dy = 3 \cdot \tfrac{1}{2} = \tfrac{3}{2}$。
2. 从$(-1, 0)$到$(1, 0)$，从$(1, 0)$到$(1, 2)$，从$(1, 2)$到$(-1, 2)$，以及从$(-1, 2)$到$(-1, 0)$。
:::

::: answer chk:green-elementary
1. 看作关于$x$轴的区域：$-2 \le x \le 2$且$-\sqrt{4 - x^2} \le y \le \sqrt{4 - x^2}$。看作关于$y$轴的区域：$-2 \le y \le 2$且$-\sqrt{4 - y^2} \le x \le \sqrt{4 - y^2}$。
2. $\operatorname{curl} \mathbf{F} = -3x^2 - 3y^2$。在极坐标下，二重积分是$\int_0^{2\pi} \int_0^1 (-3r^2) \, r \, dr \, d\theta = -\tfrac{3}{4} \cdot 2\pi = -\tfrac{3\pi}{2}$。
:::

::: answer chk:green-pieces
1. 矩形$[-2, 2] \times [1, 2]$、$[-2, 2] \times [-2, -1]$、$[-2, -1] \times [-1, 1]$和$[1, 2] \times [-1, 1]$。外正方形按逆时针方向，内正方形按顺时针方向。
2. 向量场在包含环形区域$1 \le \lVert \mathbf{x} \rVert \le 5$的一个开集上属于$C^1$类，该环形区域可以像@sec:green-pieces那样分成四个基本区域。由@prop:green-pieces得$\int_{C_5} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint 0 \, dA = 0$。
:::

::: answer chk:green-general
1. 原点位于第一个正方形之外，因此积分为0。原点位于$[-1, 1]^2$之内，因此由@prop:green-angle-field得积分是$2\pi$。
2. 原点位于椭圆内部。逆时针积分的结果是$2\pi$，因此顺时针积分的结果是$-2\pi$。
:::

::: answer chk:green-area
1. 项是 $1 \cdot 2 - 4 \cdot 1 = -2$、$4 \cdot 5 - 2 \cdot 2 = 16$ 和 $2 \cdot 1 - 1 \cdot 5 = -3$。它们的和是 11，所以面积是 $11/2$。
2. 在$t = 0$处，曲线位于$(1, 0)$，并且向上移动，所以沿逆时针方向。用$\int x \, dy$和$dy = 2\cos 2t \, dt$，面积是$\int_{-\pi/2}^{\pi/2} 2 \cos t \cos 2t \, dt = \int_{-\pi/2}^{\pi/2} (\cos 3t + \cos t) \, dt = -\tfrac{2}{3} + 2 = \tfrac{4}{3}$。
:::

::: answer chk:green-flux
1. $\operatorname{div} \mathbf{F} = 2x + x = 3x$ 和 $\operatorname{curl} \mathbf{F} = y - (-1) = y + 1$。
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$，和 $\int_0^1 \int_0^1 (3x^2 + 3y^2) \, dx \, dy = 1 + 1 = 2$。
:::

## 练习题

::: solution exr:green-verify-rectangle
在底边上$y = 0$，所以$P = 0$且$dy = 0$，这一边给出0。右边是$(1, t)$，其中$0 \le t \le 2$，它给出$\int_0^2 t^2 \, dt = 8/3$。顶边从$(1, 2)$到$(0, 2)$，且$P(x, 2) = 2x^2$，所以它给出$\int_1^0 2x^2 \, dx = -2/3$。在左边$x = 0$，所以$Q = 0$且$dx = 0$。线积分是$8/3 - 2/3 = 2$。

标量旋度是 $y^2 - x^2$，且 $\int_0^1 \int_0^2 (y^2 - x^2) \, dy \, dx = \int_0^1 (8/3 - 2x^2) \, dx = 8/3 - 2/3 = 2$。
:::

::: solution exr:green-compute
1. $\operatorname{curl} = 2 - 1 = 1$，因此积分是三角形的面积$1/2$。
2. $\operatorname{curl} = 7 - 3 = 4$，因此积分是 $4 \cdot 4\pi = 16\pi$。项 $e^{\sin x}$ 和 $\sqrt{y^4 + 1}$ 没有影响。
3. $\operatorname{curl} = 2x - x = x$，和 $\int_0^2 \int_0^2 x \, dx \, dy = 2 \cdot 2 = 4$。
:::

::: solution exr:green-curl-div
1. $\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$ 和 $\operatorname{div} \mathbf{F} = 1 + 1 = 2$。
2. $\operatorname{curl} \mathbf{F} = -e^x \sin y - (-e^x \sin y) = 0$ 和 $\operatorname{div} \mathbf{F} = e^x \cos y - e^x \cos y = 0$。
3. $\nabla f = (2xy, \ x^2 - y^2)$。那么$\operatorname{curl} \mathbf{F} = 2x - 2x = 0$，和每个梯度场一样，并且$\operatorname{div} \mathbf{F} = 2y - 2y = 0$。
:::

::: solution exr:green-orientation
1. 正方形边界按逆时针方向，单位圆按顺时针方向。
2. 半径为4的圆按逆时针方向，两个小圆按顺时针方向。
3. 一条闭合曲线：从$(-1, 0)$到$(1, 0)$的线段，再沿单位圆的上半部分从$(1, 0)$到$(-1, 0)$。
:::

::: solution exr:green-cycloid-area
1. 由$x = 3\cos t$和$dy = 2\cos t \, dt$得$\int_0^{2\pi} 6\cos^2 t \, dt = 6\pi$。由$y = 2\sin t$和$dx = -3\sin t \, dt$得$-\int_0^{2\pi} (-6\sin^2 t) \, dt = 6\pi$。
2. 正定向的边界先沿$x$轴从$(0, 0)$到$(2\pi, 0)$，然后沿拱形返回，从$t = 2\pi$到$t = 0$。我们用$-\int y \, dx$。在轴上$y = 0$，所以这一部分给出0。在拱形上$dx = (1 - \cos t) \, dt$，而且拱形是反向走的，所以
$$ \operatorname{area} = -\int_{2\pi}^{0} (1 - \cos t)^2 \, dt = \int_0^{2\pi} \big( 1 - 2\cos t + \cos^2 t \big) \, dt = 2\pi + \pi = 3\pi . $$
:::

::: solution exr:green-astroid
我们有$dx = -3\cos^2 t \sin t \, dt$和$dy = 3\sin^2 t \cos t \, dt$，所以
$$ x \, dy - y \, dx = 3\cos^4 t \sin^2 t + 3\sin^4 t \cos^2 t = 3\sin^2 t \cos^2 t = \tfrac{3}{4} \sin^2 2t $$
乘以 $dt$。根据 @eq:green-area，面积是 $\tfrac{1}{2} \int_0^{2\pi} \tfrac{3}{4} \sin^2 2t \, dt = \tfrac{3}{8} \pi$。
:::

::: solution exr:green-shoelace-practice
1. 项是 $1 \cdot 1 - 5 \cdot 0 = 1$、$5 \cdot 4 - 4 \cdot 1 = 16$、$4 \cdot 3 - 0 \cdot 4 = 12$ 和 $0 \cdot 0 - 1 \cdot 3 = -3$。它们的和是 26，所以面积是 13。
2. 从$(1, 0)$到$(4, 4)$的对角线把它分成两个三角形。第一个三角形从$(1, 0)$出发的边向量是$(4, 1)$和$(3, 4)$，行列式为$16 - 3 = 13$。第二个的边向量是$(3, 4)$和$(-1, 3)$，行列式为$9 + 4 = 13$。每个三角形的面积是$13/2$，所以总面积是13。
3. 各项为$4$、$-16$、$15$和$-3$，和为0。这个多边形是蝴蝶结形，从$(1, 0)$到$(4, 4)$的边和从$(5, 1)$到$(0, 3)$的边在$(2.5, 2)$处相交。它的两个环都是面积为$3.25$的三角形。一个环逆时针方向，另一个顺时针方向，所以公式给出$3.25 - 3.25 = 0$。
:::

::: solution exr:green-flux-practice
1. 在圆上$\mathbf{F} = (\cos^3 t, \sin^3 t)$，且$ds = dt$，所以通量是$\int_0^{2\pi} (\cos^4 t + \sin^4 t) \, dt = \tfrac{3\pi}{4} + \tfrac{3\pi}{4} = \tfrac{3\pi}{2}$。
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$，和 $\int_0^{2\pi} \int_0^1 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \tfrac{3}{4} = \tfrac{3\pi}{2}$。
:::

::: solution exr:green-annulus-zero
1. $\operatorname{curl} \mathbf{F} = 0 - \partial_y \ln(x^2 + y^2) = -2y/(x^2 + y^2)$。这个函数关于$y$是奇函数，且环形区域关于$(x, y) \mapsto (x, -y)$对称，所以二重积分为0。
2. 在圆周上$(r\cos t, r\sin t)$，场是$(\ln r^2, 0)$，是一个常向量，且$dx = -r\sin t \, dt$。所以对每个$r$，线积分都是$-r \ln r^2 \int_0^{2\pi} \sin t \, dt = 0$。@eq:green-annulus的左边是$0 - 0$，两者一致。
:::

::: solution exr:green-shoelace-compute
1. 该程序对$m = 8, 16, 32, 64$给出了面积$5.6568542495$、$6.1229349178$、$6.2428903045$和$6.2730969811$，误差分别为$6.3 \cdot 10^{-1}$、$1.6 \cdot 10^{-1}$、$4.0 \cdot 10^{-2}$和$1.0 \cdot 10^{-2}$。
2. 映射$(x, y) \mapsto (2x, y)$把单位圆内接的正$m$边形映到这个多边形，并把所有面积加倍。所以面积是$2 \cdot \tfrac{m}{2}\sin(2\pi/m) = m \sin(2\pi/m)$。由正弦的泰勒级数，$m\sin(2\pi/m) = 2\pi - \tfrac{4\pi^3}{3m^2} + \dots$，所以误差约为$4\pi^3/(3m^2)$，当$m$加倍时，误差约缩小为原来的四分之一。
:::

::: solution exr:green-angle-field
1. 旋转四分之一圈把正方形映到自身，把每条边映到下一条边，并把$\mathbf{A}$映到自身。所以四条边给出相同的积分。右边是$(1, t)$，$-1 \le t \le 1$，其中$\mathbf{A} \cdot d\mathbf{r} = \tfrac{1}{1 + t^2} \, dt$。它给出$\int_{-1}^{1} \tfrac{dt}{1 + t^2} = 2\arctan 1 = \tfrac{\pi}{2}$。总和是$4 \cdot \tfrac{\pi}{2} = 2\pi$。
2. 格林定理需要一个在包含整个正方形的开集上属于$C^1$类的场。场$\mathbf{A}$在原点处未定义，而原点位于正方形内，因此该定理不适用。
3. 正方形$[1, 2] \times [-1, 1]$不含原点，且$\mathbf{A}$在包含它的开半平面$x > 0$上属于$C^1$类。由格林定理，积分是$\iint 0 \, dA = 0$。
:::

::: hint exr:green-curl-limit
由格林定理，线积分是$\iint_{R_h} \operatorname{curl} \mathbf{F} \, dA$，并且$\operatorname{curl} \mathbf{F}(\mathbf{p}) = \tfrac{1}{h^2} \iint_{R_h} \operatorname{curl} \mathbf{F}(\mathbf{p}) \, dA$。相减，并对差的被积函数作估计。对于极限，利用$\operatorname{curl} \mathbf{F}$在$\mathbf{p}$处连续，且$R_h$的每一点到$\mathbf{p}$的距离都在$h/\sqrt{2}$之内。
:::

::: hint exr:green-identities
1. 由乘积法则得，$\operatorname{div}(u \nabla v) = \nabla u \cdot \nabla v + u \, \Delta v$，和$(u \nabla v) \cdot \mathbf{n} = u \, \partial v / \partial n$。
2. 将$u$和$v$互换后写出第一个恒等式，并相减。
3. 在第一个恒等式中取$v = u$。它给出$\iint_D \lVert \nabla u \rVert^2 \, dA = 0$。一个非负连续函数若积分等于0，它必为0，所以在$D$的内部$\nabla u = \mathbf{0}$。于是$u$在内部为常数，而内部是路径连通的，再由边界上的$u = 0$可得该常数为0。
:::

::: hint exr:green-zero-curl
1. 两条路径共同构成具有顶点$(0, 0)$和$(x, y)$的矩形的边界，方向可忽略。应用@thm:green-rectangle；具有$x < 0$或$y < 0$的矩形处理方式相同。
2. 沿第一条路径，$f(x, y) = \int_0^x P(t, 0) \, dt + \int_0^y Q(x, t) \, dt$，沿第二条路径 $f(x, y) = \int_0^y Q(0, t) \, dt + \int_0^x P(t, y) \, dt$。对$x$中的第二形式和$y$中的第一形式，应用微积分基本定理求导。
3. 在角度域中，一个顶点为$(0, 0)$和$(x, y)$的矩形包含原点，而在该点处场未定义。从另一个点出发，如$(1, 0)$，该矩形仍可能包含原点。
:::

::: hint exr:green-planimeter
1. 一个每边有2000步的多边形，其结果落在$L$倍的$10^{-6}$以内。
2. 只要正方形始终位于带状区域 $|y| < L$ 内，结果就不会改变，因为格林公式对带状区域内每个区域都给出 $\operatorname{area}/L$。
3. 每一步增加一个线积分，顺时针转动相当于逆时针转动的相反数。仪器显示的面积是$2 - 1 = 1$倍。
:::

::: hint exr:green-rectangle-lean
该定理给出$\int \int (\partial_x f + \partial_y g)$作为四个边的积分$\int g(x, b_2) - \int g(x, a_2) + \int f(b_1, y) - \int f(a_1, y)$。利用$f = Q$和$g = -P$，被积函数为$Q_x - P_y$，边项是@thm:green-rectangle在证明中的四条边的形式。对于前提，取`f' x`和`g' x`为`fderiv ℝ Q x`和`-fderiv ℝ P x`。这些函数连续，因为它们可导。被积函数在紧致矩形上连续，因此在该区域上可积。
:::

::: hint exr:green-pick
取一个没有除顶点外其他格点的格点三角形$T$。首先证明：以该三角形两条边为邻边构成的平行四边形，可通过格点平移铺满平面，其面积为1，即格点平面中一个单元格的面积。然后$\operatorname{area}(T) = 1/2$，它与$I = 0$和$B = 3$一致。

接下来，证明右边的$I + B/2 - 1$是可加的：如果沿一条格点线段路径将一个格点多边形切成两个格点多边形，那么$I + B/2 - 1$的值会相加。统计切割过程中位于边界上的点如何变为内部点。最后，将每个格点多边形分割成格点三角形，再将每个格点三角形分割成不含其他格点的三角形。
:::
