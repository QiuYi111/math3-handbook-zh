---
title: 和乐
---

站在北极处，手持一根指向经线$0^\circ$的箭。沿这条经线向赤道行走，始终保持箭的方向平行，使其始终指向南方。再沿赤道向东走到经度$90^\circ$处：箭仍指向南方，与你的行进方向垂直。然后返回北极：箭仍指向南方，此时正好位于你身后。在北极处，箭指向经线$90^\circ$，因此已转过直角，尽管你从未转动它。@fig:lgb-holonomy展示了这次行走路径。角度$\pi/2$是行走所绕三角形的面积，这一部分证明这并非偶然。

::: figure fig:lgb-holonomy {fig=g3-lgb-holonomy width=0.7}
一个向量沿着以北极及赤道上经度$0^\circ$和$90^\circ$为顶点的测地三角形进行平行移动（暗箭头所示）。它从极点出发，沿第一条子午线（彩色箭头）前进，再沿第二条子午线返回（彩色箭头），最终旋转了$\pi/2$，即该三角形的面积。
:::

## 和乐角

第八章定义了沿曲线的平行移动：对于起点处的每一个切向量$\mathbf{w}_0$，都存在唯一一个沿曲线的平行场$\mathbf{w}$，且满足$\mathbf{w}(0) = \mathbf{w}_0$。沿折线多边形时，我们依次沿每一边进行平行移动，并以前一边结束时的向量作为该边的起始向量。最终得到一个沿整个曲线连续的场$\mathbf{w}$，该场在每一边上都是平行的。

平行场保持其长度，因为$(\mathbf{w} \cdot \mathbf{w})' = 2\,\mathbf{w}' \cdot \mathbf{w} = 2\,\frac{D\mathbf{w}}{dt} \cdot \mathbf{w} = 0$，其中$\mathbf{w}' - D\mathbf{w}/dt$垂直于曲面。它也保持角度：如果$\mathbf{v}$和$\mathbf{w}$是沿一条边的单位平行场，且$\varphi$是从$\mathbf{v}$到$\mathbf{w}$的角度，则由@thm:lgb-angle-derivative得$\varphi' = 0$。在折线多边形上，由@thm:gpc-lifting知$\varphi$连续，且在每条边上为常数，因此它是常数。

现在设$\boldsymbol{\alpha} \colon [0, \ell] \to S$是定向曲面上的一条闭合折线多边形，且$\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$。设$\mathbf{v}$是沿它的平行场，其中$\mathbf{v}(0)$是单位向量。设$\Delta$是切平面$T_{\mathbf{p}}S$中从$\mathbf{v}(0)$到$\mathbf{v}(\ell)$的角度，因此$\mathbf{v}(\ell)$是$\mathbf{v}(0)$转过$\Delta$得到的。设$\mathbf{w}$是另一个单位平行场。从$\mathbf{v}$到$\mathbf{w}$的角度在$0$处和在$\ell$处相同。因此，$\mathbf{w}(\ell)$是$\mathbf{w}(0)$转过相同的$\Delta$得到的。由于平行移动保持长度，这对$\mathbf{p}$处的每个切向量都成立，无论其长度如何。

::: definition def:lgb-holonomy (和乐角)
设$\boldsymbol{\alpha}$是定向曲面上的一条闭合折线多边形，且$\boldsymbol{\alpha}(0) = \boldsymbol{\alpha}(\ell) = \mathbf{p}$。$\boldsymbol{\alpha}$的**和乐角**是数$\Delta$，使得沿$\boldsymbol{\alpha}$的平行移动将$\mathbf{p}$处的每个切向量都映为在$T_{\mathbf{p}}S$中转过了$\Delta$的同一个向量。它在相差$2\pi$的整数倍的意义下确定。
:::

::: lean def:lgb-holonomy
:::

在平面中，平行场是常向量，所以每条闭曲线的和乐角都是$0$。在曲面上，和乐角衡量曲线内部的曲面偏离平面的程度。

## 和乐定理

::: theorem thm:lgb-holonomy (和乐角与曲率)
设$R$是定向曲面上的一个单连通区域，$\boldsymbol{\alpha}$是它的正向边界。那么$\boldsymbol{\alpha}$的和乐角是
$$ \Delta = \iint_R K\,dA \pmod{2\pi} . $$ {#eq:lgb-holonomy}
:::

::: proof
设$\mathbf{x} \colon U \to S$是正向坐标图，$D \subseteq U$是@def:lgb-simple-region的区域。设@sec:lgb-angles中的标架为$\mathbf{e}_1$、$\mathbf{e}_2$，函数为$a$和$b$。设$\mathbf{w}$是沿$\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$的单位平行场。映射$s \mapsto (\mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2)$在$[0, \ell]$上连续，所以由@thm:gpc-lifting，它有连续的角度函数$\psi$。在每条边上，$\psi$可微，且由@eq:lgb-parallel得$\psi' = -(au' + bv')$。所以
$$ \psi(\ell) - \psi(0) = -\oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_R K\,dA , $$
其中第二步用@eq:lgb-frame-curvature应用了格林公式，正如@thm:lgb-gauss-bonnet的证明中那样。在$s = 0$和$s = \ell$处，曲线在同一点$\mathbf{p}$，那里的标架相同。所以$\mathbf{w}(\ell)$是$\mathbf{w}(0)$转过$\psi(\ell) - \psi(0)$得到的。
:::

这个证明比@thm:lgb-gauss-bonnet的证明更短：它不需要切线转角定理，因为平行场与边界切线不同，不会在顶点处转向。和乐角完全不依赖于曲线的拐角。

在本节开头的行走中，三角形是单位球的八分之一，面积为$\pi/2$，所以$\Delta = \pi/2$。对单位球的纬度$v = v_0$，沿纬度向东行走，左侧的区域是它北边的球冠，面积为$2\pi(1 - \sin v_0)$。所以$\Delta = 2\pi(1 - \sin v_0) = -2\pi\sin v_0 \pmod{2\pi}$，这就是@ex:lgb-latitude从标架得出的转角。当$v_0$接近$\pi/2$时，球冠很小，$\Delta$也很小。在赤道上转角为$0$，半球面积为$2\pi$。

## 傅科摆

1851年，莱昂·傅科在巴黎把一只重球挂在长线上，让它摆动［@foucault1851］。这种摆叫**傅科摆**。几个小时后，摆动平面相对于地面缓慢转动，从上方看是顺时针方向。地球在摆的下方转动，沿纬线的平行移动解释了转动的速率。

::: proposition prop:lgb-foucault (沿纬线移动)
设$\mathbf{w}$是沿单位球面上纬度$v = v_0$的平行场，向东走一圈。它与正东方向$\mathbf{e}_1$的夹角以恒定速率$\sin v_0$每弧度经度减小，转一圈后减小了$2\pi\sin v_0$。
:::

::: proof
这就是@eq:lgb-parallel在$a = \sin v_0$、$b = 0$和$v' = 0$时的情形，如@ex:lgb-latitude所示：$\psi' = -\sin v_0 \, u'$。
:::

在模型中，悬挂点随地球沿当地纬线运动，每个恒星日走一圈，即$23.93$小时。摆摆动的方向是水平向量，与球面相切。球受到的力——重力和线的拉力——都在摆动的竖直平面内，所以没有力使这个平面绕竖直方向转动。这个平面的方向只在竖直方向变化时才变化。这意味着它的导数是球面的法向量：它是平行场。地面连同它的东、北方向随地球转动。所以由@prop:lgb-foucault，在北半球，摆动平面相对于地面顺时针转动，每个恒星日转过$360^\circ\sin v_0$。在北极，一天转一整圈：地球在那里从摆的下方转过去。在赤道上，该平面不转。在两者之间，转一整圈需要$23.93/\sin v_0$小时。@fig:lgb-foucault给出了每个纬度一天内转过的角度，@exr:lgb-paris要求算出巴黎的数值。

::: figure fig:lgb-foucault {fig=g3-lgb-foucault width=1.0}
傅科摆。(a) 一个恒星日内摆动平面转过的角度$360^\circ \sin v_0$随纬度$v_0$的变化；圆点标出巴黎，位于北纬$48.85^\circ$。负值表示南半球逆时针转动。(b) 转一整圈所需的小时数$23.93/\lvert \sin v_0 \rvert$。
:::

## 用计算机计算和乐

和乐定理可以用程序检验：程序把一个向量沿曲线移动，再把转角与$K$的积分比较。沿曲线$\boldsymbol{\alpha}(t)$的切向量场$\mathbf{w}$是平行的，当且仅当$\mathbf{w}'$是曲面的法向量。因为$\mathbf{w} \cdot \mathbf{N} = 0$，$\mathbf{w}'$的法向部分是$(\mathbf{w}' \cdot \mathbf{N})\mathbf{N} = -(\mathbf{w} \cdot \mathbf{N}')\mathbf{N}$，所以平行场满足线性方程
$$ \mathbf{w}' = -(\mathbf{w} \cdot \mathbf{N}')\,\mathbf{N} , $$ {#eq:lgb-transport-ode}
其中$\mathbf{N}(t)$是$\boldsymbol{\alpha}(t)$处的单位法向量。

::: algorithm alg:lgb-holonomy (闭曲线的和乐)
输入：坐标图$\mathbf{x}$，一条以分段形式给出的闭曲线，各段为$t \mapsto (u(t), v(t))$、$0 \le t \le 1$，每段上取$n$步。

1. 从第一点开始$\mathbf{w} = \mathbf{x}_u/\lVert \mathbf{x}_u \rVert$。
2. 在每一段上，用经典龙格-库塔方法对@eq:lgb-transport-ode走$n$步，其中$\mathbf{N}'$用中心差分计算。每走一步后，去掉$\mathbf{w}$在新点处的法向分量，并恢复它的长度。
3. 返回从第一个向量$\mathbf{w}_0$到最后一个向量$\mathbf{w}_1$的角度，即$\operatorname{atan2}(\mathbf{N} \cdot (\mathbf{w}_0 \times \mathbf{w}_1), \ \mathbf{w}_0 \cdot \mathbf{w}_1)$。
:::

::: lean alg:lgb-holonomy
:::

```go file=examples/G3/holonomy/holonomy.go region=transport
// normal returns the unit normal x_u x x_v / |x_u x x_v| of x at the point c(t) of the piece c.
func normal(x surface.Patch, c Piece, t, h float64) Vec {
    u, v := c(t)
    n, _, _ := surface.Normal(x, u, v, h, 0)
    return n
}

// rate returns w' = -<w, N'> N at the parameter t of the piece c, the equation of a parallel field along a curve
// on a surface: the derivative of a parallel field is normal to the surface. N' comes from central differences
// with the step h.
func rate(x surface.Patch, c Piece, t float64, w Vec, h float64) Vec {
    n := normal(x, c, t, h)
    dn := normal(x, c, t+h, h).Sub(normal(x, c, t-h, h)).Scale(1 / (2 * h))
    return n.Scale(-w.Dot(dn))
}

// Transport moves the tangent vector w along the pieces of a closed curve on x, with n steps of the classical
// Runge-Kutta method on each piece. After each step it takes away the normal part of w and restores the length,
// which the exact solution keeps. It returns the vector at the end of the last piece.
func Transport(x surface.Patch, pieces []Piece, w Vec, n int, h float64) Vec {
    length := w.Norm()
    dt := 1 / float64(n)
    for _, c := range pieces {
        for i := 0; i < n; i++ {
            t := float64(i) * dt
            k1 := rate(x, c, t, w, h)
            k2 := rate(x, c, t+dt/2, w.Add(k1.Scale(dt/2)), h)
            k3 := rate(x, c, t+dt/2, w.Add(k2.Scale(dt/2)), h)
            k4 := rate(x, c, t+dt, w.Add(k3.Scale(dt)), h)
            w = w.Add(k1.Add(k2.Scale(2)).Add(k3.Scale(2)).Add(k4).Scale(dt / 6))
            nn := normal(x, c, t+dt, h)
            w = w.Sub(nn.Scale(w.Dot(nn)))
            w = w.Scale(length / w.Norm())
        }
    }
    return w
}

// Holonomy returns the angle in (-pi, pi] by which parallel transport along the closed curve turns the unit
// vector x_u/|x_u| at its start, measured in the tangent plane with the orientation of x_u x x_v.
func Holonomy(x surface.Patch, pieces []Piece, n int, h float64) float64 {
    u, v := pieces[0](0)
    xu, _ := surface.Partials(x, u, v, h)
    w0 := xu.Scale(1 / xu.Norm())
    w1 := Transport(x, pieces, w0, n, h)
    nn := normal(x, pieces[0], 0, h)
    return math.Atan2(nn.Dot(w0.Cross(w1)), w0.Dot(w1))
}
```

测试用该算法计算单位球面上各纬线上的和乐，以及环面的坐标图$\mathbf{x}(u, v) = ((2 + \cos v)\cos u, \ (2 + \cos v)\sin u, \ \sin v)$中的矩形$[u_0, u_1] \times [v_0, v_1]$上的和乐。在那里，$K\,dA = \cos v\,du\,dv$，所以$K$在矩形像上的积分是$(u_1 - u_0)(\sin v_1 - \sin v_0)$。每边取$300$步时：

| 矩形 | 和乐角 | $\iint K\,dA$ |
|:--|--:|--:|
| $[0, 1] \times [-0.5, 0.7]$ | $1.123643$ | $1.123643$ |
| $[0.3, 2.5] \times [1, 2.8]$ | $-1.114262$ | $-1.114262$ |
| $[1, 1.8] \times [2, 4]$ | $-1.332880$ | $-1.332880$ |
| $[0, 0.6] \times [-2, 2]$ | $1.091157$ | $1.091157$ |

两列在前九位数字上一致。第三个矩形位于环面的内半部分，其中$K < 0$，且向量顺时针旋转。第二个矩形略微延伸至外半部分，第四个矩形则跨越了两个半部分。

::: check chk:lgb-holonomy
1. 求单位球面上球冠$z \ge \frac12$的边界的和乐角。
2. 在圆柱上，把一个向量沿圆$v = \text{const}$移动一周。它转了多少？为什么@thm:lgb-holonomy不适用？
3. 在地球上的哪个位置，傅科摆要两天才转一整圈？
:::
