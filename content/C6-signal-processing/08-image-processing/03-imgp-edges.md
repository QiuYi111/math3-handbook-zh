---
title: 边缘
---

边缘是灰度值快速变化所越过的线。我们用梯度来度量这种变化。

::: definition def:imgp-gradient (图像的梯度)
图像$f$在像素$(i, j)$处的梯度是中心差分构成的数对$\nabla f[i,j] = (d_x, d_y)$
$$ d_x = \tfrac12 \big( f[i, j+1] - f[i, j-1] \big) , \qquad d_y = \tfrac12 \big( f[i+1, j] - f[i-1, j] \big) , $$ {#eq:imgp-gradient}
对于超出图像范围的索引，采用最近邻像素。其大小为 $|\nabla f[i,j]| = \sqrt{d_x^2 + d_y^2}$。
:::

::: lean def:imgp-gradient
:::

## 导数需先进行平滑处理

设图像含标准差为$\sigma$的白噪声。中心差分的标准差为$\frac{\sigma}{\sqrt 2}$。由@eq:ltis-noise-gain，滤波器将方差乘以权重的平方和。我们先以宽度$s$的高斯滤波器平滑。平滑后噪声的差分近似于用$\frac{\partial G_s}{\partial x}$滤波后的噪声，且
$$ \int_{\mathbb{R}^2} \Big( \frac{\partial G_s}{\partial x} \Big)^2 dx \, dy = \int_{\mathbb{R}^2} \frac{x^2}{s^4} \, G_s^2 \, dx \, dy = \frac{1}{8\pi s^4} . $$ {#eq:imgp-derivative-noise}
因此噪声降到约$\frac{\sigma}{s^2 \sqrt{8\pi}}$。当$s = 2$时约为$0.0499 \, \sigma$，而网格上的滤波器给出$0.0470 \, \sigma$。边缘的斜率也下降，但较慢。

::: proposition prop:imgp-edge (平滑后的阶跃) {lean="none: the gradient of a smoothed step needs the convolution of a half plane indicator with the Gaussian and its derivative, which has no short proof from Mathlib"}
设$\nu \in \mathbb{R}^2$为单位向量，$d \in \mathbb{R}$和$A > 0$。设$f(x) = b + A$其中$\langle x, \nu \rangle > d$，其余情况为$f(x) = b$。则$u = G_s * f$有
$$ \nabla u(x) = \frac{A}{s \sqrt{2\pi}} \, e^{-r^2/(2s^2)} \, \nu , \qquad \Delta u(x) = -\frac{A \, r}{s^3 \sqrt{2\pi}} \, e^{-r^2/(2s^2)} , \qquad r = \langle x, \nu \rangle - d . $$ {#eq:imgp-edge}
所以$|\nabla u|$恰在边缘直线$r = 0$处取最大值，梯度指向亮的一侧，拉普拉斯算子在直线上变号。
:::

::: proof
高斯函数在旋转下不变，因此可选坐标使$\nu = (1, 0)$。此时$f$只依赖$x_1$，对第二个变量的积分为$1$。所以
$$ u(x) = b + A \int_{-\infty}^{x_1 - d} \frac{1}{s \sqrt{2\pi}} \, e^{-z^2/(2s^2)} \, dz . $$
对$x_1$求一次导得$\nabla u$，再求一次导得$\Delta u$。
:::

边缘处的斜率是$\frac{A}{s\sqrt{2\pi}}$。除以@eq:imgp-derivative-noise的噪声得$\frac{2sA}{\sigma}$，它随$s$增大。在图$A = 1$中，$\sigma = 0.2$、$s = 2$，比值为$20$。若不作平滑，直接对边缘作单次差分，斜率为$\frac12$，噪声为$0.141$，比值为$3.5$。

宽度大也有代价：它会让弯曲的边缘移动，并把靠得近的边缘连在一起。对平面中半径为$20$、且$s = 2$的圆盘，沿半径的斜率在离中心$19.90$处最大，拉普拉斯算子在$20.10$处变号。

## 索贝尔算子的掩模

*索贝尔掩模*沿差分的垂直方向进行平滑，权重为$\frac14 (1, 2, 1)$：
$$ \frac18 \begin{pmatrix} 1 & 0 & -1 \\ 2 & 0 & -2 \\ 1 & 0 & -1 \end{pmatrix} , \qquad \frac18 \begin{pmatrix} 1 & 2 & 1 \\ 0 & 0 & 0 \\ -1 & -2 & -1 \end{pmatrix} . $$ {#eq:imgp-sobel}
在@eq:imgp-filter中，第一个给出沿行方向的差分。其右侧的$-1$与左侧的像素对应。

::: example ex:imgp-sobel (条形)
一幅$6 \times 6$像素的图像在从1开始计数的第1至4行、第3和第4列为$8$，其余位置为$0$。因此一条条带从上边界垂下。第一个掩模逐行给出
$$ \begin{pmatrix} 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 4 & 4 & -4 & -4 & 0 \\ 0 & 3 & 3 & -3 & -3 & 0 \\ 0 & 1 & 1 & -1 & -1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 \end{pmatrix} . $$
例如在第4行，权重$\frac14 (1, 2, 1)$与条带的值$8, 8, 0$相乘得$6$，取其一半为$3$。第二个掩模在第4、5行为$(0, -1, -3, -3, -1, 0)$，其余行为$0$。在第1至3行，两条长边上的梯度大小为$4$。角点处（第4行第3列）为$\sqrt{3^2 + 3^2} = 4.24$，方向沿对角线。

条带顶端处无贡献：图像之外的最近像素延续条带。
:::

## 坎尼检测器

**边缘检测**标出边缘上的像素。仅对$|\nabla f|$设阈值还不够，因为每条边缘会变成一条粗带。@prop:imgp-edge给出了更好的规则：仅当梯度大小沿边缘方向最大时才保留该像素。坎尼又加了第二条规则：弱边缘像素只有与强边缘像素相连时才计入。

::: algorithm alg:imgp-canny (坎尼边缘检测器)
输入：图像$f$，宽度$s$，以及两个阈值`low`和`high`，其中`low`不超过`high`。

```go file=examples/C6/imaging/edges.go region=canny
dx, dy := Gradient(Smooth(f, s))
size := New(m, n, func(i, j int) float64 { return math.Hypot(dx[i][j], dy[i][j]) })
for i := range weak {
    for j := range weak[i] {
        // the step (a, b) to the neighbor nearest to the direction of the gradient
        t := math.Round(math.Atan2(dy[i][j], dx[i][j])*4/math.Pi) * math.Pi / 4
        a, b := int(math.Round(math.Sin(t))), int(math.Round(math.Cos(t)))
        z := size[i][j]
        weak[i][j] = z >= low && z > size.At(i+a, j+b) && z >= size.At(i-a, j-b)
    }
}
var follow func(i, j int)
follow = func(i, j int) {
    if !inside(i, j) || edge[i][j] || !weak[i][j] {
        return
    }
    edge[i][j] = true
    for k := 0; k < 9; k++ {
        follow(i+k/3-1, j+k%3-1)
    }
}
for i := range weak {
    for j := range weak[i] {
        if size[i][j] >= high {
            follow(i, j)
        }
    }
}
```
:::

每个像素将梯度大小与最接近梯度方向的两个邻居比较。若它大于前方的值、不小于后方的值且不小于`low`，则该像素为候选点。最后一个循环从大小至少为`high`的候选点开始，并沿八个邻居追踪链条。

在@fig:imgp-edges中，$s = 2$，`low`$= 0.05$，`high`$= 0.1$。无噪声时程序找到$148$个像素，每个距圆心至多$0.70$；有噪声时找到$149$个，每个至多$0.80$，角度上最大间隙小于$5$度。阈值介于约$0.01$的噪声与$0.20$的边缘斜率之间。

::: check chk:imgp-edges
1. 为什么平滑阶跃函数的梯度垂直于边缘，而不是沿边缘？
2. 给图像加上一个常数，@alg:imgp-canny找到的边缘会怎样变化？如果把图像乘以$2$呢？
3. 如果`high`大于所有梯度大小，算法返回哪些像素？
:::
