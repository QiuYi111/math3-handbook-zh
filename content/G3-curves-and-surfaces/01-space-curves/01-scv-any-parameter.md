---
title: 任意参数下的曲率与挠率
---

N2用弧长定义了曲线的Frenet标架、曲率和挠率（@def:frenet-frame和@def:torsion）。大多数曲线不是由弧长给出的。螺旋线是个例外，即使是扭转三次曲线$(t, t^2, t^3)$，其弧长也是没有封闭形式的积分。所以我们需要用曲线自带的参数表示的公式。N2给出了任意参数下的曲率公式（@prop:curvature-plane-formula），把挠率留给了一个习题。本节连同标架一起证明这两个公式。

## 设定

在本书中，曲线是开区间$I$上的映射$\boldsymbol{\gamma} : I \to \mathbb{R}^3$，除非另有说明，它属于$C^3$类且是正则的：对所有$t$都有$\boldsymbol{\gamma}'(t) \ne \mathbf{0}$成立。记$v = \lVert \boldsymbol{\gamma}' \rVert$为它的速率。由@thm:arc-length-parametrization可知，弧长$s(t) = \int_{t_0}^t v(u)\,du$的导数为$v > 0$，所以它有反函数，而$\boldsymbol{\beta}(s) = \boldsymbol{\gamma}(t(s))$是一条与它像相同的单位速度曲线。$\boldsymbol{\gamma}$在$t$处的标架、曲率和挠率，就是$\boldsymbol{\beta}$在$s(t)$处的标架、曲率和挠率。$\boldsymbol{\gamma}$上以及关于$t$的函数上的撇号，表示对$t$求导。

链式法则给出$d/dt = v\,d/ds$。因此，以$t$表示的弗雷涅方程@eq:cur-frenet带有一个因子$v$：
$$ \mathbf{T}' = v\kappa\mathbf{N} , \qquad \mathbf{N}' = -v\kappa\mathbf{T} + v\tau\mathbf{B} , \qquad \mathbf{B}' = -v\tau\mathbf{N} . $$ {#eq:scv-frenet-t}

## 公式

::: theorem thm:scv-any-parameter (任意参数下的标架、曲率与挠率)
设$\boldsymbol{\gamma}$为一类$C^3$的正则曲线，其速度为$v$。当且仅当$\boldsymbol{\gamma}'(t) \times \boldsymbol{\gamma}''(t) \ne \mathbf{0}$成立时，其曲率在$t$处为正。在这样的点处
$$ \mathbf{T} = \frac{\boldsymbol{\gamma}'}{v} , \qquad \mathbf{B} = \frac{\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert} , \qquad \mathbf{N} = \mathbf{B} \times \mathbf{T} , $$ {#eq:scv-frame-any}
$$ \kappa = \frac{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert}{v^3} , \qquad \tau = \frac{\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')}{\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2} . $$ {#eq:scv-kappa-tau-any}
:::

::: proof
由于$\boldsymbol{\gamma}' = v\mathbf{T}$，乘积法则与@eq:scv-frenet-t得出
$$ \boldsymbol{\gamma}'' = v'\mathbf{T} + v\mathbf{T}' = v'\mathbf{T} + v^2\kappa\mathbf{N} . $$
所以$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = vv'\,\mathbf{T} \times \mathbf{T} + v^3\kappa\,\mathbf{T} \times \mathbf{N} = v^3\kappa\mathbf{B}$，因为$\mathbf{T} \times \mathbf{T} = \mathbf{0}$。当且仅当$\kappa = 0$时，这个向量是$\mathbf{0}$；否则它的长度为$v^3\kappa$，方向为$\mathbf{B}$。由此得到$\kappa$、$\mathbf{B}$和$\mathbf{N} = \mathbf{B} \times \mathbf{T}$，因为$\mathbf{T}, \mathbf{N}, \mathbf{B}$是正定向的标准正交基。我们再求一次导，并再次使用@eq:scv-frenet-t：
$$ \boldsymbol{\gamma}''' = (v'' - v^3\kappa^2)\mathbf{T} + \big(v v'\kappa + (v^2\kappa)'\big)\mathbf{N} + v^3\kappa\tau\,\mathbf{B} . $$
列向量为$\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}'''$的行列式是三重积$(\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}'''$（@prop:triple-product）。仅$\boldsymbol{\gamma}'''$的$\mathbf{B}$部分有贡献，其乘积为$v^3\kappa \cdot v^3\kappa\tau = v^6\kappa^2\tau$。除以$\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = v^6\kappa^2$得$\tau$。
:::

::: lean thm:scv-any-parameter
:::

证明也解释了这些公式的样子。速度沿$\mathbf{T}$方向。加速度$\boldsymbol{\gamma}''$有一个切向分量$v'\mathbf{T}$，它只改变速率；还有一个法向分量$v^2\kappa\mathbf{N}$，也就是汽车以速度$v$通过半径为$1/\kappa$的弯道时的向心加速度。$\boldsymbol{\gamma}'$与$\boldsymbol{\gamma}''$所张成的平面是曲线弯曲时所在的平面，只有三阶导数能离开这个平面。

## 例题

::: example ex:scv-twisted-cubic (扭三次曲线)
对于$\boldsymbol{\gamma}(t) = (t, t^2, t^3)$，
$$ \boldsymbol{\gamma}' = (1, 2t, 3t^2) , \qquad \boldsymbol{\gamma}'' = (0, 2, 6t) , \qquad \boldsymbol{\gamma}''' = (0, 0, 6) , \qquad \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (6t^2, -6t, 2) . $$
所以 $\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = 4(9t^4 + 9t^2 + 1)$ 和 $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 12$。由 @thm:scv-any-parameter，
$$ \kappa(t) = \frac{2\sqrt{9t^4 + 9t^2 + 1}}{(1 + 4t^2 + 9t^4)^{3/2}} , \qquad \tau(t) = \frac{3}{9t^4 + 9t^2 + 1} . $$
在$t = 0$处，标架是标准基，$\kappa = 2$，$\tau = 3$。挠率处处为正，在$t = 0$处最大；当$|t| \to \infty$时，挠率趋于$0$，此时曲线变得几乎平坦。@fig:scv-twisted-cubic展示了这条曲线及其在坐标平面上的投影。
:::

::: figure fig:scv-twisted-cubic {fig=g3-scv-twisted-cubic width=0.6}
扭三次曲线$(t, t^2, t^3)$（$|t| \le 1.1$）及其三个投影：底面上的抛物线$y = x^2$、后墙面上的三次曲线$z = x^3$和侧墙面上的尖点曲线$z^2 = y^3$。@sec:scv-canonical表明，每条满足$\kappa > 0$和$\tau \ne 0$的曲线，在每个点附近都有这三个投影。
:::

::: example ex:scv-viviani (维维亚尼曲线)
曲线$\boldsymbol{\gamma}(t) = (1 + \cos t, \sin t, 2\sin(t/2))$、$0 \le t \le 4\pi$、@fig:scv-opening位于球面$x^2 + y^2 + z^2 = 4$上，因为$(1 + \cos t)^2 + \sin^2 t = 2 + 2\cos t = 4 - 4\sin^2(t/2)$。它也位于圆柱面$(x - 1)^2 + y^2 = 1$上，因此是球面与一个从内部相切的圆柱面的交线。其导数为
$$ \boldsymbol{\gamma}' = (-\sin t, \cos t, \cos\tfrac{t}{2}) , \qquad \boldsymbol{\gamma}'' = (-\cos t, -\sin t, -\tfrac12\sin\tfrac{t}{2}) , \qquad \boldsymbol{\gamma}''' = (\sin t, -\cos t, -\tfrac14\cos\tfrac{t}{2}) . $$
经计算可得$v^2 = 1 + \cos^2(t/2) = (3 + \cos t)/2$、$\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2 = (13 + 3\cos t)/8$和$\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = \frac34\cos(t/2)$。所以
$$ \kappa(t) = \frac{\sqrt{13 + 3\cos t}}{(3 + \cos t)^{3/2}} , \qquad \tau(t) = \frac{6\cos(t/2)}{13 + 3\cos t} . $$
在$t = 0$处，$\kappa = 1/2$，$\tau = 3/8$。曲率从不小于$1/2$，即球面上大圆的曲率。@sec:scv-special表明，这对半径为2的球面上的任何曲线都成立。
:::

这些例子中的数字，正是@sec:scv-numeric中的程序首先检查的内容。@alg:scv-frame就是把@thm:scv-any-parameter写成步骤。

::: algorithm alg:scv-frame (由三个导数求弗雷涅标架)
输入：导数$\mathbf{d}_1 = \boldsymbol{\gamma}'(t)$、$\mathbf{d}_2 = \boldsymbol{\gamma}''(t)$、$\mathbf{d}_3 = \boldsymbol{\gamma}'''(t)$，以及容差$\varepsilon > 0$。

1. 令$v = \lVert \mathbf{d}_1 \rVert$，$\mathbf{c} = \mathbf{d}_1 \times \mathbf{d}_2$。如果$v \le \varepsilon$或$\lVert \mathbf{c} \rVert \le \varepsilon v^2$，就停止：标架在$t$处没有定义。
2. 令$\mathbf{T} = \mathbf{d}_1/v$，$\mathbf{B} = \mathbf{c}/\lVert \mathbf{c} \rVert$，$\mathbf{N} = \mathbf{B} \times \mathbf{T}$。
3. 令$\kappa = \lVert \mathbf{c} \rVert/v^3$，$\tau = (\mathbf{c} \cdot \mathbf{d}_3)/\lVert \mathbf{c} \rVert^2$，并返回$\mathbf{T}, \mathbf{N}, \mathbf{B}, \kappa, \tau$。
:::

::: lean alg:scv-frame
:::

```go file=examples/G3/frenet/frenet.go region=frame
// FrameOf returns the Frenet frame, the curvature and the torsion at a point where the curve has the derivatives
// d1, d2 and d3. The second result is false when d1 x d2 is 0 (to the tolerance eps), so that the frame is not
// defined there.
func FrameOf(d1, d2, d3 Vec, eps float64) (Frame, bool) {
    v := d1.Norm()
    c := d1.Cross(d2)
    cn := c.Norm()
    if v <= eps || cn <= eps*v*v {
        return Frame{}, false
    }
    t := d1.Scale(1 / v)
    b := c.Scale(1 / cn)
    n := b.Cross(t)
    kappa := cn / (v * v * v)
    tau := c.Dot(d3) / (cn * cn)
    return Frame{T: t, N: n, B: b, Kappa: kappa, Tau: tau}, true
}
```

如果只给出曲线本身的函数表达式，导数可以用中心差分求得：$\boldsymbol{\gamma}'(t) \approx (\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t - h))/(2h)$，二阶和三阶导数则用类似的差商，误差都是$h^2$阶。`Derivatives`包中的函数就能做到这一点。取$h = 10^{-3}$时，它能算出扭三次曲线和维瓦尼曲线的$\kappa$与$\tau$，精确到小数点后五位。

## 挠率为零，以及一点注意

当$\boldsymbol{\gamma}'$、$\boldsymbol{\gamma}''$、$\boldsymbol{\gamma}'''$共面时，$\tau$的分子为$0$。由@prop:cur-torsion-zero-planar可知，如果一条曲线处处满足$\kappa > 0$和$\tau = 0$，它就位于一个平面内；@exr:scv-planar-det要求用行列式表达同样的结论。条件$\kappa > 0$不能去掉。

::: example ex:scv-flat-pieces (挠率为零，但不在一个平面内)
对$t > 0$定义$\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$，对$t < 0$定义$\boldsymbol{\gamma}(0) = \mathbf{0}$和$\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$。函数$e^{-1/t^2}$在$t = 0$处补充定义为$0$，在$0$处的各阶导数均为$0$。因此$\boldsymbol{\gamma}$属于$C^\infty$类且为正则，并且$\boldsymbol{\gamma}'' (0) = \mathbf{0}$。当$t > 0$时，曲线位于平面$z = 0$内；当$t < 0$时，曲线位于平面$y = 0$内。所以它在每个$t \ne 0$处的扭率都是$0$，但整条曲线不在任何平面内。坐标系在$t = 0$处发生跳变：$\mathbf{N}$在一侧为$(0, 1, 0)$，在另一侧为$(0, 0, 1)$。
:::

因此本章中每个关于坐标系的定理都假设$\kappa > 0$。满足$\kappa = 0$的点是曲线的拐点，在该点处坐标系可能无法连续延伸。

::: check chk:scv-any-parameter
1. 求螺旋线$(2\cos t, 2\sin t, t)$从@thm:scv-any-parameter出发的$\kappa$和$\tau$，并与@ex:cur-helix-frenet比较。
2. 当曲线以两倍速度运行，即$t \mapsto \boldsymbol{\gamma}(2t)$时，为什么$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$的方向不变，但长度会变化？
3. 曲线$(\cos t, \sin t, \cos 2t)$位于柱面$x^2 + y^2 = 1$上。求它在$t = \pi/4$处的扭率。
:::
