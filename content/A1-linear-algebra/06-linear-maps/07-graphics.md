---
title: 计算机图形学中的线性映射
---

一个绘制三维场景的程序会先把每个物体移到它的位置，再转动场景使其面向摄像机，最后把它投影到屏幕上。旋转和尺寸变化是线性映射。移动是平移，不是线性映射；投影要除以深度，也不是线性映射。然而，每张图形卡都把这些步骤表示成$4 \times 4$矩阵的乘积。本节介绍使这成为可能的思想：多用一维坐标。第3章已在@exr:translation-trick中见过这一思想。

## 齐次坐标

::: definition def:homogeneous-coordinates (齐次坐标)
点$\mathbf{x} = (x_1, \dots, x_n)$∈$\mathbb{R}^n$的**齐次坐标**是这$n + 1$个数$(x_1, \dots, x_n, 1)$。更一般地，向量$(y_1, \dots, y_n, w)$∈$\mathbb{R}^{n+1}$在满足$w \neq 0$时，给出$\mathbb{R}^n$中的点$(y_1/w, \dots, y_n/w)$。
:::

所以一个点可以写成许多组齐次坐标：$(1, 2, 1)$、$(2, 4, 2)$和$(-3, -6, -3)$都表示平面上的点$(1, 2)$。用最后一个分量去除前面的分量，就能得到这个点。下面的透视投影正是利用了这一自由选择。在平面上，我们把这一额外观测分量写成第三个坐标；在空间中，写成第四个坐标$w$。

把平面平移$(a, b)$，现在可以写成一个矩阵乘积：
$$ \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} x \\ y \\ 1 \end{bmatrix} = \begin{bmatrix} x + a \\ y + b \\ 1 \end{bmatrix} . $$
这个矩阵是$\mathbb{R}^3$上的线性映射。它是一个剪切变换：每个水平面$z = c$保持不变，并被沿$c(a, b)$平移。在$z = 1$平面上，平面上的点沿$(a, b)$平移，如@fig:homogeneous-translation所示。在$\mathbb{R}^2$中不是线性的映射，变成了$\mathbb{R}^3$上线性映射的“影子”。

::: figure fig:homogeneous-translation {fig=a1-homogeneous-translation width=0.7}
用线性映射表示平移。平面$z = 1$上放着一个$\mathbb{R}^2$的副本，其中点$(x, y)$对应$(x, y, 1)$。$\mathbb{R}^3$按上面的矩阵作剪切，使原点和平面$z = 0$保持不动，并把平面$z = 1$平移$(a, b)$。平面$z = 1$上的正方形移动到了平移后的正方形。
:::

满足$w = 0$的向量也有了意义。平移矩阵把$(x, y, 0)$送到$(x, y, 0)$：平移移动的是点，但不改变方向。所以图形程序用$w = 1$表示点，用$w = 0$表示方向，比如光线的方向或表面法线的方向。

## 仿射映射

先作线性映射，再作平移，$\mathbf{v} \mapsto A\mathbf{v} + \mathbf{t}$，叫做仿射映射。绕原点以外的点旋转、关于不过原点的直线反射，以及刚体的所有运动，都是仿射映射。在齐次坐标下，它们都是矩阵。

::: proposition prop:affine-matrix (仿射映射的矩阵)
设$A$是$n \times n$矩阵，$\mathbf{t}$是$\mathbb{R}^n$中的向量，再设$M$是$(n + 1) \times (n + 1)$矩阵
$$ M = \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} . $$
那么$M$把$\mathbf{v}$的齐次坐标送到$A\mathbf{v} + \mathbf{t}$的齐次坐标。对于第二个仿射映射$\mathbf{v} \mapsto B\mathbf{v} + \mathbf{s}$，其矩阵为$N$，乘积$MN$就是复合映射的矩阵，即$\mathbf{v} \mapsto A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$。
:::

::: proof
我们分块相乘，如@sec:blocks所示。首先，
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} \mathbf{v} \\ 1 \end{bmatrix} = \begin{bmatrix} A\mathbf{v} + \mathbf{t} \\ 1 \end{bmatrix} . $$
其次，
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} B & \mathbf{s} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} = \begin{bmatrix} AB & A\mathbf{s} + \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} , $$
它就是$\mathbf{v} \mapsto AB\mathbf{v} + (A\mathbf{s} + \mathbf{t}) = A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$的矩阵。
:::

::: example ex:rotation-about-point (绕一点旋转)
求平面绕点$\mathbf{c} = (2, 1)$逆时针旋转$90^\circ$的矩阵。先把$\mathbf{c}$移到原点，再旋转，最后移回去。取$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$，这个映射是$\mathbf{v} \mapsto R(\mathbf{v} - \mathbf{c}) + \mathbf{c} = R\mathbf{v} + (\mathbf{c} - R\mathbf{c})$。因为$R\mathbf{c} = (-1, 2)$，所以平移部分是$(3, -1)$，从而
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
作为检验，$M(2, 1, 1) = (2, 1, 1)$：中心没有移动。
:::

乘积从右往左写，与操作顺序相反。每个映射的复合都是这样。第一步在最右边。

## 渲染器的管线

在空间中，这些矩阵是$4 \times 4$。渲染器是程序中负责绘制场景的部分。它把每个物体经过三个步骤，如@fig:graphics-pipeline所示。模型矩阵{.idx}通过缩放、旋转和平移，把物体放到世界中。视图矩阵{.idx}移动整个世界，使摄像机位于原点，并沿负$z$轴方向观察。投影矩阵{.idx}把视图映射到屏幕上。

::: figure fig:graphics-pipeline {fig=a1-graphics-pipeline width=0.95}
渲染器的步骤。（a）一个立方体位于它自己的模型坐标系中，其中一个角在原点。（b）模型矩阵把它放到世界中；摄像机用视图坐标系原点处的一个点表示，它正看着这个立方体；从各个角向摄像机连出光线。（c）投影把立方体画到屏幕上，远处的面看起来比近处的面小。
:::

一个场景可以有数百万个角，这些角叫顶点。由@prop:affine-matrix和下面的透视规则，每一步都是一个$4 \times 4$矩阵，整个流程就是一个乘积。渲染器为每个物体计算一次$M = P\,V\,M_{\text{model}}$，然后对每个顶点只做一次矩阵-向量乘法。

## 透视

把眼睛放在原点，沿负$z$轴方向看，把屏幕放在平面$z = -d$上，位于眼睛前方距离$d$处。从眼睛到点$(x, y, z)$（满足$z < 0$）的光线，在屏幕上的交点是
$$ \left( \frac{d\,x}{-z},\ \frac{d\,y}{-z} \right) , $$ {#eq:perspective}
由相似三角形可得：该点在深度$-z$处，屏幕在深度$d$处，所以所有距离都按$d/(-z)$缩小。@fig:perspective从侧面画出了这一点。这个映射要除以$z$，所以它不是线性的，也不是仿射的：远处的物体看起来小。但在齐次坐标中，除法不费力。矩阵
$$ P = \begin{bmatrix} d & 0 & 0 & 0 \\ 0 & d & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & -1 & 0 \end{bmatrix} $$
把$(x, y, z, 1)$送到$(d\,x,\ d\,y,\ 1,\ -z)$。这个向量满足$w = -z$，除以$w$就得到点$\bigl(d\,x/(-z),\ d\,y/(-z),\ 1/(-z)\bigr)$。它的前两个分量是@eq:perspective。第三个分量$1/(-z)$对越靠近眼睛的点越大，所以渲染器可以用它判断哪个表面遮住哪个表面。

::: figure fig:perspective {fig=a1-perspective width=0.95}
透视投影。（a）侧视图：眼睛在原点，屏幕在深度$d$处。深度为2和4、高度相同的两个点，投影后的高度之比为$2 : 1$。（b）眼睛下方的一块地板网格。在空间中远离眼睛的线彼此平行，但它们的图像在屏幕上交于一点，即灭点。
:::

例如，取$d = 2$，点$(1, 2, -4)$送到$(2, 4, 1, 4)$，也就是屏幕上的点$(0.5, 1)$。更远的点$(1, 2, -4 - t)$送到$\bigl(2/(4 + t),\ 4/(4 + t)\bigr)$，当$t$增大时，它趋于$(0, 0)$。

这解释了绘图中灭点的由来。空间中的直线$\mathbf{p} + t\mathbf{u}$有齐次坐标$(\mathbf{p} + t\mathbf{u}, 1)$，同一点也可写成$(\mathbf{p}/t + \mathbf{u},\ 1/t)$。当$t$增大时，它趋于$(\mathbf{u}, 0)$，即直线的方向。所以所有方向为$\mathbf{u}$的直线，其图像都趋于一个点，即$(\mathbf{u}, 0)$的投影。当$\mathbf{u} = (0, 0, -1)$时，这个点就是屏幕中心，如@fig:perspective所示。

## 算法

::: algorithm alg:graphics-pipeline (投影一个场景)
1. 对每个物体，把它的模型矩阵$M_{\text{model}}$写成缩放、旋转和平移的乘积
2. 求出相机的视图矩阵$V$和投影矩阵$P$
3. 求出乘积$M = P\,V\,M_{\text{model}}$
4. 对物体的每个顶点$\mathbf{p}$，令$\mathbf{q} = M(\mathbf{p}, 1)$
5. | 若$q_w \le 0$，跳过$\mathbf{p}$：它在眼睛后面
6. | 画出屏幕上的点$(q_x/q_w,\ q_y/q_w)$
:::

在 Go 中，一个点最后一个坐标取 1，平移和线性映射就变成$4 \times 4$矩阵：

```go file=examples/A1/graphics/transform.go region=homogeneous
// Point returns the homogeneous coordinates (x, y, z, 1) of a point.
func Point(x, y, z float64) Vec4 { return Vec4{x, y, z, 1} }

// Translate returns the matrix of the translation by (a, b, c): the
// identity with the vector of the translation in its last column.
func Translate(a, b, c float64) Mat4 {
    m := Identity()
    m[0][3], m[1][3], m[2][3] = a, b, c
    return m
}

// Linear returns the matrix that applies the 3 by 3 matrix l to the
// first three coordinates and keeps w.
func Linear(l [3][3]float64) Mat4 {
    m := Identity()
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            m[i][j] = l[i][j]
        }
    }
    return m
}

// Apply returns the product m p.
func (m Mat4) Apply(p Vec4) Vec4 {
    var q Vec4
    for i := 0; i < 4; i++ {
        for j := 0; j < 4; j++ {
            q[i] += m[i][j] * p[j]
        }
    }
    return q
}

```

函数`Compose`按各步骤起作用的顺序处理，并把每个新步骤乘在左边：

```go file=examples/A1/graphics/transform.go region=compose
// Mul returns the product ab, the matrix of the map "first b, then a".
func Mul(a, b Mat4) Mat4 {
    var c Mat4
    for i := 0; i < 4; i++ {
        for k := 0; k < 4; k++ {
            for j := 0; j < 4; j++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Compose returns one matrix for the steps in the order in which they
// act: Compose(model, view, proj) is the product proj view model.
func Compose(steps ...Mat4) Mat4 {
    c := Identity()
    for _, s := range steps {
        c = Mul(s, c) // the new step acts after the steps before it
    }
    return c
}

```

相机矩阵，以及第5、6步中除以$w$：

```go file=examples/A1/graphics/transform.go region=project
// Perspective returns the matrix of a camera at the origin that looks
// along the negative z-axis at the screen z = -d. It sends (x, y, z, 1)
// to (d x, d y, 1, -z), so the division by w = -z gives the point
// (d x / (-z), d y / (-z)) of the screen, and 1/(-z) for the depth.
func Perspective(d float64) Mat4 {
    return Mat4{{d, 0, 0, 0}, {0, d, 0, 0}, {0, 0, 0, 1}, {0, 0, -1, 0}}
}

// Project divides by w and returns the point (x/w, y/w) of the screen.
// It returns false for w <= 0: such a point lies behind the camera, or it
// is a direction, which has no place on the screen.
func Project(p Vec4) (x, y float64, ok bool) {
    if p[3] <= 0 {
        return 0, 0, false
    }
    return p[0] / p[3], p[1] / p[3], true
}

```

实际渲染器用的投影矩阵还多两个数：它要画出的最近和最远深度。它把深度缩放到一个固定范围。它的形状和这里的$P$一样：最后一行把$-z$复制到$w$。该文件的测试检查了上面的例子、灭点和步骤顺序。

::: pitfall pit:transform-order
各因子的顺序很重要。绕原点旋转再平移，和先平移再旋转不一样：后一种情况中，物体会绕原点作圆周运动。把乘积写成第一步在右边，或者使用像`Compose`这样的函数，它按步骤顺序处理。
:::

::: pitfall pit:w-zero
除以$w$不是矩阵乘法，所以要放在最后，在所有乘积之后进行。满足$w = 0$的点是一个方向，在屏幕上没有位置。投影后满足$w < 0$的点在眼睛后面。除以$w$会得到屏幕上的一个点，但这是错的，所以渲染器必须先把它去掉。
:::

本书的 Lean 库用索引类型`Fin n ⊕ Unit`表示齐次坐标，所以多出的那个坐标有自己的索引；它用 Mathlib 的`Matrix.fromBlocks`把@prop:affine-matrix的矩阵写成四个块。该命题的两个陈述随后由分块乘法的规则推出。

::: lean prop:affine-matrix
:::

::: check chk:graphics
1. 写出把平面平移$(-1, 3)$的$3 \times 3$矩阵，并用它作用在点$(2, 2)$上。
2. 求以点$(1, 1)$为中心、将平面旋转$180^\circ$的变换矩阵。
3. 用$d = 1$，点$(3, 0, -6)$在屏幕上出现在哪里？点$(3, 0, -12)$呢？
:::
