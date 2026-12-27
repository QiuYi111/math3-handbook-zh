---
title: 电脑绘制的曲面
---

一个程序通过一个图来观察一个曲面：一个返回点$\mathbf{x}(u, v)$的函数。基于这样的函数，它可以求出偏导数、单位法向量和面积元素，检验该图是否规则，并用三角形覆盖曲面的一部分。本节完成这四项工作。第4至8章以及第11章扩展了它所构建的Go包`surface`。

## 法线与正则性

用步长$h$的中心差分得到$\mathbf{x}_u$和$\mathbf{x}_v$，误差为阶$h^2$，与第一章中曲线的情况相同。

::: algorithm alg:rsf-surface (正常、面积元与坐标图的正则性)
输入一个图表$\mathbf{x}$、一个点$(u, v)$、一个步长$h$和一个容差$\epsilon$。

1. 同样方式计算$\mathbf{x}_u \approx (\mathbf{x}(u + h, v) - \mathbf{x}(u - h, v))/2h$和$\mathbf{x}_v$。
2. 计算 $\mathbf{c} = \mathbf{x}_u \times \mathbf{x}_v$ 和面积元 $a = \lVert \mathbf{c} \rVert$。
3. 若$a \le \epsilon$，则报告该图表在$(u, v)$处对此公差不规则。否则返回$\mathbf{c}/a$和$a$。
4. 要检验一个矩形，可在点阵上执行步骤1和步骤2，返回最小的$a$及其出现的点。
:::

::: lean alg:rsf-surface
:::

```go file=examples/G3/surface/surface.go region=normal
// Partials returns central difference approximations of x_u and x_v at (u, v) with the step h. The errors are
// of order h^2.
func Partials(x Patch, u, v, h float64) (xu, xv Vec) {
    xu = x(u+h, v).Sub(x(u-h, v)).Scale(1 / (2 * h))
    xv = x(u, v+h).Sub(x(u, v-h)).Scale(1 / (2 * h))
    return xu, xv
}

// Normal returns the unit normal x_u x x_v / |x_u x x_v| at (u, v) and the area element |x_u x x_v|. The third
// result is false when the area element is at most eps, so that x is not regular there to this tolerance.
func Normal(x Patch, u, v, h, eps float64) (Vec, float64, bool) {
    xu, xv := Partials(x, u, v, h)
    c := xu.Cross(xv)
    a := c.Norm()
    if a <= eps {
        return Vec{}, a, false
    }
    return c.Scale(1 / a), a, true
}
```

网格测试无法证明正则性，因为$a$可能在网格点之间消失。它找出图表接近奇点的位置，并检验本章中的公式。对于由经度和纬度构成的球面图，测试得到$\mathbf{N} = \mathbf{p}$和$a = \cos v$趋于$10^{-8}$，第三个结果在两极处为假。对于具有$A = 2$和$R = 0.8$的环面，在$60 \times 60$网格上最小的面积元是$R(A - R) = 0.96$，在内圆上为$v = \pi$，正如@prop:rsf-revolution所述。

正则性并不保证存在一一对应的坐标图。[恩奈珀曲面]{.idx}
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) $$ {#eq:rsf-enneper}
面积元为$(1 + u^2 + v^2)^2 \ge 1$，测试发现最小值$1$出现在原点。但在大正方形上会出现自交现象。包的函数`MinSeparation`求两个网格点像之间的最短距离，这些网格点的参数至少相差$0.5$。它在$[-1, 1]^2$上为$0.49$，在$[-2.5, 2.5]^2$上为$0.005$。@exr:rsf-enneper找出自交开始的位置。

## 网格与面积

一个图表的三角网格在其网格上取样，沿对角线切割每个单元格并保留三角形。其面积近似于该曲面部分的面积。

::: algorithm alg:rsf-mesh (三角网格及其面积)
一张图表 $\mathbf{x}$，一个矩形 $[u_0, u_1] \times [v_0, v_1]$ 和一些数字 $n_u$、$n_v$。

1. 在$(n_u + 1)(n_v + 1)$个等间距点构成的网格上画出$\mathbf{p}_{ij} = \mathbf{x}(u_i, v_j)$。
2. 将每个格子剪裁成三角形$\mathbf{p}_{ij}\mathbf{p}_{i+1,j}\mathbf{p}_{i+1,j+1}$和$\mathbf{p}_{ij}\mathbf{p}_{i+1,j+1}\mathbf{p}_{i,j+1}$。
3. 求三角形面积之和 $\tfrac12 \lVert (\mathbf{b} - \mathbf{a}) \times (\mathbf{c} - \mathbf{a}) \rVert$。
:::

::: lean alg:rsf-mesh
:::

```go file=examples/G3/surface/surface.go region=mesh
// Mesh is a grid of points of a patch: P[i][j] = x(u_i, v_j) with u_i and v_j equally spaced.
type Mesh struct {
    P [][]Vec
}

// Grid samples x on the grid of (nu+1)(nv+1) points of the rectangle [u0, u1] x [v0, v1].
func Grid(x Patch, u0, u1, v0, v1 float64, nu, nv int) Mesh {
    p := make([][]Vec, nu+1)
    for i := range p {
        u := u0 + (u1-u0)*float64(i)/float64(nu)
        p[i] = make([]Vec, nv+1)
        for j := range p[i] {
            p[i][j] = x(u, v0+(v1-v0)*float64(j)/float64(nv))
        }
    }
    return Mesh{P: p}
}

// triangle returns the area of the triangle a, b, c.
func triangle(a, b, c Vec) float64 {
    return b.Sub(a).Cross(c.Sub(a)).Norm() / 2
}

// Area returns the area of the mesh: each cell of the grid is cut along a diagonal into two triangles, and the
// areas of the triangles are added.
func (m Mesh) Area() float64 {
    s := 0.0
    for i := 0; i+1 < len(m.P); i++ {
        for j := 0; j+1 < len(m.P[i]); j++ {
            a, b, c, d := m.P[i][j], m.P[i+1][j], m.P[i+1][j+1], m.P[i][j+1]
            s += triangle(a, b, c) + triangle(a, c, d)
        }
    }
    return s
}
```

@fig:rsf-mesh显示了球面上这样的网格。经纬方向各有$2n \times n$个单元时，球面面积$4\pi$的误差在$n = 25, 50, 100, 200$时分别为$4.13 \cdot 10^{-2}$、$1.03 \cdot 10^{-2}$、$2.58 \cdot 10^{-3}$和$6.46 \cdot 10^{-4}$。网格每加密一倍，误差就除以$4$，所以误差是$1/n^2$阶的。在$200 \times 100$网格上取$A = 2$、$R = 0.8$的环面给出$63.1486$，而精确值为$4\pi^2AR = 63.1655$。

::: figure fig:rsf-mesh {fig=g3-rsf-mesh width=1.0}
左：球面被划分为三角形的网格，包含$16 \times 8$个单元。右：网格面积误差相对于$n$的对数坐标图，虚线斜率为$-2$。
:::

网格必须保持为好的网格。N2中的施瓦茨灯笼（@prop:schwarz-lantern）把它的顶点放在一个圆柱面上。当圆周彼此靠近的速度比每条圆周上各点的靠近速度快得多时，例如$L(m, m^3)$，三角形会折叠，面积趋于无穷大。在@alg:rsf-mesh中，每个三角形有两条边沿坐标曲线，长度均为$1/n$阶，它们之间的夹角趋于$\mathbf{x}_u$与$\mathbf{x}_v$之间的夹角。这使三角形接近切平面。

::: check chk:rsf-numeric
1. 为何在每个网格点上使用$a > 0$的网格测试不能证明图表是正则的？
2. 球面面积的误差是阶数为$1/n^2$的。多少个单元格能使误差低于$10^{-6}$？
:::
