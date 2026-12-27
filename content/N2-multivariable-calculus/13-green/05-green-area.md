---
title: 用线积分求面积
---

若一个场的标量旋度为1，格林公式将二重积分转化为区域的面积。具有这一性质的三个场给出三个计算面积的公式。

::: proposition prop:area-line-integral (面积作为线积分) {lean="none: this library has only the case of a rectangle, not of a general region"}
设$D$是一个使格林公式成立的区域，如@thm:green-general所示。则
$$ \operatorname{area}(D) = \int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \frac{1}{2} \int_{\partial D} x \, dy - y \, dx . $$ {#eq:green-area}
:::

::: proof
场$(0, x)$、$(-y, 0)$和$\tfrac{1}{2}(-y, x)$在$\mathbb{R}^2$上属于类$C^1$，且每个场的标量旋度都是1。由格林公式，每个线积分都是$\iint_D 1 \, dA = \operatorname{area}(D)$。
:::

::: example ex:green-ellipse-area (椭圆的面积)
椭圆$x^2/a^2 + y^2/b^2 = 1$是曲线$(a\cos t, b\sin t)$，其中$0 \le t \le 2\pi$，沿逆时针方向运行。用第三个公式，
$$ \operatorname{area} = \frac{1}{2} \int_0^{2\pi} \big( a\cos t \cdot b\cos t - b\sin t \cdot (-a\sin t) \big) \, dt = \frac{1}{2} \int_0^{2\pi} ab \, dt = \pi ab . $$
当$a = b = r$时，这就是圆盘的面积$\pi r^2$。
:::

## 鞋带公式

对于多边形，线积分变为一个有限和。设多边形的顶点为$\mathbf{p}_1 = (x_1, y_1), \dots, \mathbf{p}_n = (x_n, y_n)$，按逆时针顺序排列，并令$\mathbf{p}_{n+1} = \mathbf{p}_1$。

::: proposition prop:shoelace (鞋带公式) {lean="none: the proof needs Green's theorem in general for a polygon, which this library has not stated yet"}
如果多边形的边界是简单闭合曲线，那么
$$ \operatorname{area} = \frac{1}{2} \sum_{i=1}^{n} \big( x_i \, y_{i+1} - x_{i+1} \, y_i \big) . $$ {#eq:green-shoelace}
:::

::: proof
多边形可以分成三角形，这些是基本区域，所以@prop:area-line-integral适用。我们逐边计算$\tfrac{1}{2} \int x \, dy - y \, dx$。从$\mathbf{p}_i$到$\mathbf{p}_{i+1}$的边是$\mathbf{p}_i + t(\mathbf{p}_{i+1} - \mathbf{p}_i)$，其中$0 \le t \le 1$。令$\Delta x = x_{i+1} - x_i$，$\Delta y = y_{i+1} - y_i$。则$dx = \Delta x \, dt$，$dy = \Delta y \, dt$，并且
$$ x \, dy - y \, dx = \big( (x_i + t \Delta x) \Delta y - (y_i + t \Delta y) \Delta x \big) \, dt = (x_i \Delta y - y_i \Delta x) \, dt . $$
含$t$的项相消。所以这条边给出$\tfrac{1}{2}(x_i \Delta y - y_i \Delta x) = \tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$，对所有边求和得到@eq:green-shoelace。
:::

项$\tfrac{1}{2}(x_i y_{i+1} - x_{i+1} y_i)$是顶点为$\mathbf{0}$、$\mathbf{p}_i$和$\mathbf{p}_{i+1}$的三角形的有向面积。它等于以$\mathbf{p}_i$和$\mathbf{p}_{i+1}$为列向量的矩阵的行列式的一半；由@thm:det-volume，它的绝对值等于以这两个向量为邻边的平行四边形面积的一半。当$\mathbf{p}_{i+1}$在$\mathbf{p}_i$的逆时针方向时，符号为正。所以这个公式按符号把从原点看到的三角形相加。平移多边形不会改变其面积，因此可以用任意一点代替原点来取三角形。图@fig:green-shoelace说明负的三角形如何去掉多边形外面的部分。这个名称来自把坐标写成两列时乘积的排列方式：乘积$x_i y_{i+1}$和$x_{i+1} y_i$交叉，像鞋带一样。这个规则称为**鞋带公式**。

::: figure fig:green-shoelace {fig=n2-shoelace width=0.95}
五边形$(0, 0)$、$(4, 0)$、$(5, 3)$、$(2, 5)$和$(-1, 2)$的鞋带公式，从五边形外的点$\mathbf{o} = (8, 2)$代替原点计算。左边是以$\mathbf{o}$为顶点、连到三条远边的三角形，有向面积为正。右边是连到两条近边的三角形，有向面积为负。正的三角形覆盖了五边形及多出的一些部分，负的三角形正好去掉多出的部分。总和就是面积20。
:::

::: example ex:green-pentagon (一个五边形)
对于@fig:green-shoelace中的五边形，五项$x_i y_{i+1} - x_{i+1} y_i$分别为
$$ 0 \cdot 0 - 4 \cdot 0 = 0, \quad 4 \cdot 3 - 5 \cdot 0 = 12, \quad 5 \cdot 5 - 2 \cdot 3 = 19, \quad 2 \cdot 2 - (-1) \cdot 5 = 9, \quad (-1) \cdot 0 - 0 \cdot 2 = 0 . $$
它们的和是40，所以面积是20。
:::

::: algorithm alg:shoelace (鞋带公式)
1. 已知多边形的顶点$(x_1, y_1), \ldots, (x_n, y_n)$
2. 令$s = 0$
3. 对$i = 1, \ldots, n$
4. | 令$j = i + 1$，或当$i = n$时令$j = 1$
5. | 将$x_i y_j - x_j y_i$加到$s$上
6. 返回$s/2$
:::

结果是有符号面积：当顶点按逆时针方向排列时为正，按顺时针方向排列时为负。例子中的函数`Area`遵循该算法。

```go file=examples/N2/shoelace/shoelace.go region=shoelace
n := len(x)
s := 0.0
for i := 0; i < n; i++ {
    j := (i + 1) % n // the next corner; the last corner is followed by the first
    s += x[i]*y[j] - x[j]*y[i]
}
return s / 2
```

它的测试检查了五边形、一个面积为3的L形六边形以及一个有向面积为$-1$的顺时针正方形。它还检查了内接于单位圆的正$n$边形，其面积为$\tfrac{n}{2}\sin(2\pi/n)$：

```text
    n           area  pi - area
    6   2.5980762114   5.44e-01
   12   3.0000000000   1.42e-01
   96   3.1393502030   2.24e-03
 1000   3.1415719828   2.07e-05
```

误差呈$1/n^2$下降，因为根据正弦函数的泰勒级数有$\tfrac{n}{2}\sin(2\pi/n) = \pi - \tfrac{2\pi^3}{3n^2} + \dots$。

::: pitfall pit:green-shoelace-simple (一个自相交的多边形)
公式@eq:green-shoelace需要一个简单的闭合边界。对于八字形，它给出逆时针运行的环的面积减去顺时针运行的环的面积。一般而言，每个点的贡献等于多边形绕其的环绕数，因此当多边形包围较大区域时，结果可能为0。
:::

## 平面仪

平面仪是一种机械仪器，用于测量地图或图纸上某区域的面积。你将一个指针（追踪器）沿区域边界移动一圈，一个小轮子就会记录一个数值。格林公式解释了为什么这个数值与面积成正比。

@fig:green-planimeter展示了最简单的类型——线性平面仪。一根长度为$L$的臂将追踪器$T = (x, y)$与肘部$E = (e, 0)$连接起来，肘部沿$x$轴滑动。设$\theta$为臂的角度，因此有$x = e + L\cos\theta$和$y = L\sin\theta$。轮子安装在臂上，其轴线沿臂的方向。当臂横着移动时，轮子会滚动；当臂沿自身方向移动时，轮子只滑动不滚动。因此，当追踪器移动$d\mathbf{r} = (dx, dy)$时，位于追踪器处的轮子滚动的量等于$d\mathbf{r}$沿臂的单位法向量$\mathbf{n} = (-\sin\theta, \cos\theta)$方向的分量。

只要追踪器留在条带$|y| < L$内，转角$\theta$就位于$(-\pi/2, \pi/2)$内，且有$\sin\theta = y/L$和$\cos\theta = \sqrt{L^2 - y^2}/L$。轮子的总滚动量是线积分
$$ \int_{\partial D} \mathbf{n} \cdot d\mathbf{r} = \int_{\partial D} -\frac{y}{L} \, dx + \frac{\sqrt{L^2 - y^2}}{L} \, dy . $$
第二个系数只依赖于$y$，所以它对$x$的偏导数是0。该场的标量旋度为$0 - (-1/L) = 1/L$。由格林公式，滚动量为$\operatorname{area}(D)/L$。仪器将滚动量乘以$L$，并显示面积。

::: figure fig:green-planimeter {fig=n2-planimeter width=0.8}
一个线性平面仪。肘部$E$在水平导轨上滑动，长度为$L$的臂将它连接到椭圆边界上的追踪器$T$。位于$T$处的轮子沿着臂的法线$\mathbf{n}$随$T$的运动而滚动。绕椭圆一圈后，总滚动量等于面积除以$L$。
:::

臂上另一点处的轮子，与肘部的距离为$\ell$，滚动量为$\mathbf{n} \cdot d\mathbf{r} - (L - \ell) \, d\theta$。角度$\theta$绕一圈后回到初始值，所以额外项的积分为0，轮子的位置不影响结果。示例中的函数`Planimeter`在边很多且边很短的多边形上模拟这个仪器。它的测试使用半轴为2和1的椭圆，臂长为$L = 4$。它输出边数$m$、$L$与滚动量的乘积，以及与面积$2\pi$的误差：

```text
     m       L * roll      error
    16   6.1229349178   1.60e-01
    64   6.2730969811   1.01e-02
   256   6.2825545019   6.31e-04
  1024   6.2831458807   3.94e-05
```

::: check chk:green-area
1. 用鞋带公式计算顶点为$(1, 1)$、$(4, 2)$和$(2, 5)$的三角形的面积。
2. 使用@eq:green-area计算曲线$(\cos t, \sin 2t)$在$-\pi/2 \le t \le \pi/2$范围内的面积，即八字形曲线的右环。
:::
