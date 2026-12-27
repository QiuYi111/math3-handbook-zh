---
title: 相图
---

在本章中，$W$是$\mathbb{R}^2$中的开集，$\mathbf{f} = (f, g) \colon W \to \mathbb{R}^2$属于$C^1$类。我们研究自治系统
$$ x' = f(x, y) , \qquad y' = g(x, y) . $$ {#eq:phpl-system}
$W$的每个点都恰好经过一条轨道（@def:exu-orbit），两条轨道要么重合，要么不相交（@prop:exu-orbits-disjoint）。该系统的相图就是把$W$按轨道分割后得到的图形。

## 三种轨道类型

设$\mathbf{x}$是@eq:phpl-system的一个最大解。若$\mathbf{x}$为常数，其轨道就是平衡点，即满足$\mathbf{f}(\mathbf{p}) = \mathbf{0}$的点$\mathbf{p}$。若对某个$t_1 < t_2$有$\mathbf{x}(t_1) = \mathbf{x}(t_2)$，且$\mathbf{x}$不是常数，则由@exr:exu-periodic可知该解是周期的，其轨道是一条闭曲线。否则$\mathbf{x}$是单射，其轨道是一条永不回到已过之点的曲线。因此轨道有三种：点、闭曲线和单射曲线。闭轨道既不能缩成一点，也不能与自身相交，因为在它上面向量场不为零。

在平面上，闭轨受到很强的限制。它是一条简单闭曲线，因此由若尔当曲线定理（@thm:jordan-curve），它把平面分成内部和外部两部分。从内部出发的轨道始终留在内部，因为它不能穿过闭轨。

## 手绘相图

手绘相图分五步进行。

1. 求平衡点，即$f(x, y) = 0$和$g(x, y) = 0$的解。
2. 利用雅可比矩阵$D\mathbf{f}(\mathbf{p})$，由@thm:lsys-classification确定每个平衡点$\mathbf{p}$的类型。在第9章将证明：在鞍点、结点或焦点附近，相图与线性系统$\mathbf{u}' = D\mathbf{f}(\mathbf{p}) \mathbf{u}$的相图相似。线性系统的中心可能变成螺线（焦点），所以对中心来说，线性类型不能决定什么。
3. 画出零线，即向量场竖直的曲线$f = 0$，以及向量场水平的曲线$g = 0$。@sec:phpl-nullclines对零线做了讨论。
4. 在零线之间的每个区域内，确定$f$和$g$的符号，并标出向量场的方向。
5. 找出特殊轨道：不变直线、由一阶积分得到的闭合轨道，以及进入或离开每个鞍点的轨道。

最后一步中的轨道有一个名称。若一条轨道不等于鞍点本身，且当$t \to \infty$或$t \to -\infty$时趋于该鞍点，就称它为**分界轨线**。一个鞍点有四条分界轨线：两条沿负特征值的特征向量方向进入，两条沿正特征值的特征向量方向离开。第9章用稳定流形定理证明这一点。分界轨线把行为不同的轨道分隔开，正如@fig:phpl-opening中的分界线把摆动与旋转分开。

::: example ex:phpl-duffing (阻尼双阱)
考虑杜芬方程$x'' + \frac14 x' = x - x^3$，它描述一个球在有摩擦的双谷中运动。写成方程组为
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:phpl-duffing}
第 1 步：$y = 0$ 与 $x - x^3 = 0$ 给出平衡点 $(0, 0)$ 与 $(\pm 1, 0)$。第 2 步：Jacobian 矩阵为 $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & -\frac14 \end{pmatrix}$。在 $(0, 0)$ 处其行列式为 $-1$，故原点是鞍点，特征值为 $0.883$ 与 $-1.133$。在 $(\pm 1, 0)$ 处，迹为 $-\frac14$，行列式为 $2$，故二者都是稳定焦点，特征值为 $-0.125 \pm 1.409 i$。第 3 步：$x'$ 的零斜线是轴 $y = 0$，$y'$ 的零斜线是三次曲线 $y = 4(x - x^3)$。第 4 步：在轴 $x$ 上方 $x$ 递增，下方递减；在三次曲线 $y$ 上方递减，下方 $y$ 递增。第 5 步：能量 $E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ 满足 $\frac{d}{dt} E = -\frac14 y^2 \le 0$，故它沿每条轨道递减。进入鞍点的两条分界线将平面划分为终止于 $(1, 0)$ 的轨道和终止于 $(-1, 0)$ 的轨道。
:::

手绘草图只能大致画出分界轨线。@fig:phpl-duffing显示的是由下面的程序绘制的相图。

## 用程序绘制相图

程序从许多初始点出发追踪轨道来绘制相图。每条轨道都必须在某个时刻停止。离开窗口的轨道已不重要；趋近平衡点的轨道会变慢，继续追踪会浪费计算步数。

::: algorithm alg:phpl-portrait (由网格绘制相图)
1. 输入：向量场$\mathbf{f}$，窗口$[x_0, x_1] \times [y_0, y_1]$，网格尺寸$n_x$、$n_y$，步长$h > 0$，步数$N$，以及速度阈值$\varepsilon > 0$
2. 对窗口中$n_x$×$n_y$网格的每个单元格的中心$\mathbf{p}$：
3. $\quad$从$\mathbf{p}$出发，用$N$步@alg:foe-rk4、步长为$-h$追踪解；若某步的起点处$\lVert \mathbf{f} \rVert < \varepsilon$，则在该步之前停止；若某步离开窗口，则在该步之后停止
4. $\quad$用步长$h$做同样的事
5. $\quad$将两段合并为一条折线，其中向后追踪的那段要倒过来
6. 返回这些折线
:::

本卷的 Go 包`phase`中有方法`Portrait`。第3步是函数`Orbit`，代码如下。

```go file=examples/N4/phase/phase.go region=orbit
pts := [][2]float64{p}
y := []float64{p[0], p[1]}
for k := 0; k < n; k++ {
    v := f(0, y)
    if math.Hypot(v[0], v[1]) < eps {
        break // near an equilibrium
    }
    y = rk.RK4(f, 0, y, h)
    if !b.Contains(y) {
        break // left the frame
    }
    pts = append(pts, [2]float64{y[0], y[1]})
}
return pts
```

速度检验只能说明轨道运动得慢，不能说明它趋于平衡点。

::: figure fig:phpl-duffing {fig=n4-phpl-duffing width=1.0}
阻尼杜芬系统@eq:phpl-duffing在$[-2, 2] \times [-1.6, 1.6]$上的相图。从网格点（灰色）出发的轨道盘旋进入焦点$(\pm 1, 0)$（圆点）。进入鞍点$(0, 0)$（强调色）的两条分界轨线，在最终到达$(1, 0)$和$(-1, 0)$的轨道之间穿行。离开鞍点的两条分界轨线（虚线）分别以两个焦点为终点。
:::

::: pitfall pit:phpl-grid-misses (网格遗漏分界轨线)
从网格点出发的轨道几乎从不在分界轨线上，因为分界轨线是一条曲线，网格点会错过它。于是图中出现两族轨道，中间隔着空隙，读者只能自行猜测边界在哪里。分界轨线要单独计算：设鞍点为$\mathbf{p}$，取很小的$\delta$以及$D\mathbf{f}(\mathbf{p})$的一个特征向量$\mathbf{v}$，从$\mathbf{p} \pm \delta \mathbf{v}$出发。沿正特征值的特征向量向前追踪轨道，沿负特征值的特征向量向后追踪轨道。
:::

::: check chk:phpl-portraits
1. 求$x' = y$和$y' = -x + x^2$的平衡点及其类型。
2. 平面系统的轨道能否是一个8字形，它两次经过某一点，而该点处$\mathbf{f} \ne \mathbf{0}$？
3. 在@ex:phpl-duffing中，点在$(\frac12, 1)$处时，向量场指向什么方向？
:::
