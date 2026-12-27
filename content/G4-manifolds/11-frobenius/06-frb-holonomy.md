---
title: 当弗罗贝尼乌斯失效时：停车问题
---

平地上的一辆汽车，其位置$(x, y)$是后轴的中点，航向为$\varphi$。它的所有位形构成$3$维流形$\mathbb{R}^2 \times S^1$。我们用一个简单模型：它可以前进，也可以原地转向，像轮椅或两轮机器人一样。前进对应向量场$V$，转向对应向量场$S$：
$$ V = \cos\varphi \, \frac{\partial}{\partial x} + \sin\varphi \, \frac{\partial}{\partial y} , \qquad S = \frac{\partial}{\partial \varphi} . $$ {#eq:frb-car}
车轮不会侧滑，因此汽车的速度位于由$V$和$S$张成的平面内。这个平面场是$\theta = \sin\varphi \, dx - \cos\varphi \, dy$的核。真实汽车在转向速率有界的条件下，沿$V$和$S$的组合运动，也在同一个平面场内。

## 侧向运动

由@eq:vff-bracket-coordinates，当$S$为常数时，
$$ [V, S] = -\frac{\partial V}{\partial \varphi} = \sin\varphi \, \frac{\partial}{\partial x} - \cos\varphi \, \frac{\partial}{\partial y} . $$ {#eq:frb-sideways}
这是与航向垂直、指向右侧的单位向量。这是车轮禁止的运动，因为$\theta([V, S]) = 1$。所以该平面场不是对合的。事实上$d\theta = \cos\varphi \, d\varphi \wedge dx + \sin\varphi \, d\varphi \wedge dy$且$\theta \wedge d\theta = -dx \wedge dy \wedge d\varphi$，因此$\theta$是接触形式。

::: proposition prop:frb-parking (平行停车) {lean="none: this library has not stated it yet"}
由$p = (x, y, \varphi)$，四个动作（前进$t$、转向$t$、前进$-t$、转向$-t$）最终到达$p + t^2 \, [V, S](p) + O(t^3)$。当$p = 0$时，它们恰好终止于$\big( t(1 - \cos t), \, -t\sin t, \, 0 \big)$。
:::

::: proof
这些流是精确的：前进时间$t$把$(x, y, \varphi)$移到$(x + t\cos\varphi, \, y + t\sin\varphi, \, \varphi)$，转向则给$\varphi$加上$t$。从$0$出发，这四个动作得到
$$ (t, 0, 0) , \quad (t, 0, t) , \quad (t - t\cos t, \, -t\sin t, \, t) , \quad (t - t\cos t, \, -t\sin t, \, 0) . $$
由于$t(1 - \cos t) = t^3/2 + O(t^5)$和$t \sin t = t^2 + O(t^4)$，差为$(0, -t^2, 0) + O(t^3) = t^2 [V, S](0) + O(t^3)$。在一般点处，第一个结论是@prop:vff-bracket-gap。
:::

所以，一个简短的移动循环会使汽车横向移动，位移量是$t$的二阶量。这就是在狭窄空间停车需要多次来回移动的原因：每个循环都会向侧面移动一点。@fig:frb-parking画出一个循环。

::: figure fig:frb-parking {fig=g4-frb-parking width=1.0}
用@prop:frb-parking的动作以时间$t = 0.8$平行停车。(a) 汽车在平面上处于起点及四个动作之后的位置，并画出后轴的路径。最终航向与起始航向相同，向右移动$t\sin t \approx 0.57$，向前移动$t(1 - \cos t) \approx 0.24$。(b) 同一路径在位形空间中的图像，坐标为$(x, y, \varphi)$，并在各角点处画出由$V$和$S$张成的平面。虚线箭头连接起点与终点。
:::

::: algorithm alg:frb-parking (停车动作的差)
输入：一个位形$p = (x, y, \varphi)$和一个时间$t$。

1. 依次应用$V$、$S$、$-V$、$-S$的精确流，时间均为$t$。
2. 减去$p$得到差，并把差除以$t^2$后与@eq:frb-sideways中的$[V, S](p)$比较。

输出：差，以及商的误差，该误差为$O(t)$。
:::

```go file=examples/G4/frobenius/frobenius.go region=parking
// Drive and Steer are the two motions of the car on R^2 x S^1 with the coordinates (x, y, phi):
// drive is V = cos phi d/dx + sin phi d/dy and steer is S = d/dphi.
func Drive(p []float64) []float64 { return []float64{math.Cos(p[2]), math.Sin(p[2]), 0} }

// Steer turns the car in place.
func Steer(p []float64) []float64 { return []float64{0, 0, 1} }

// DriveFlow and SteerFlow are the exact flows of the two fields.
func DriveFlow(p []float64, t float64) []float64 {
    return []float64{p[0] + t*math.Cos(p[2]), p[1] + t*math.Sin(p[2]), p[2]}
}

// SteerFlow turns the car by the angle t.
func SteerFlow(p []float64, t float64) []float64 { return []float64{p[0], p[1], p[2] + t} }

// Park returns the gap of the four moves drive t, steer t, drive -t, steer -t from p. By @prop:vff-bracket-gap it
// is t^2 [V, S](p) + O(t^3), and [V, S] = sin phi d/dx - cos phi d/dy is the sideways motion.
func Park(p []float64, t float64) []float64 {
    q := SteerFlow(DriveFlow(SteerFlow(DriveFlow(p, t), t), -t), -t)
    return []float64{q[0] - p[0], q[1] - p[1], q[2] - p[2]}
}

// Sideways returns [V, S](p) = (sin phi, -cos phi, 0).
func Sideways(p []float64) []float64 { return []float64{math.Sin(p[2]), -math.Cos(p[2]), 0} }
```

在$p = (0.3, -0.2, 0.7)$处，检验确认商的误差保持在$2t$以下，并随着$t$减半，从$t = 0.1$到$t = 0.025$。航向精确返回。从$0$出发，差与@prop:frb-parking的公式相符，精确到$10^{-15}$。

## Chow 定理

括号给汽车带来了第三个运动方向，超出了$V$和$S$。下面的定理说明，只要括号的阶数足够高，就总能找到一条与分布相切的曲线到达每一点。

::: theorem thm:frb-chow (Chow 定理) {lean="none: the proof is long and is left to a later pass"}
设$M$连通，$\mathcal{D}$是$M$上的分布，使得在每一点$p$处，$\mathcal{D}$中各向量场及其迭代括号在$p$处的值张成$T_pM$。那么$M$中任意两点都可由一条与$\mathcal{D}$相切的分段光滑曲线连接。
:::

这就是 **Chow 定理**，我们不加证明地给出[@chow1939]。Rashevsky 在一年前独立证明了它[@rashevsky1938]。该条件与对合性相反：对合时括号不会增加方向，与$\mathcal{D}$相切的曲线始终停留在同一叶上。对汽车而言，$V$、$S$和$[V, S]$在每一点张成切空间，所以任一配置都能到达其他任一配置。

在接触平面@sec:frb-plane-fields上，框架$X$、$Y$与括号$-\partial/\partial z$张成全空间，所以 Chow 定理在这里也适用。在这里我们可以直接看出这些曲线。与$\ker(dz - y \, dx)$相切的曲线满足$dz = y \, dx$，因此它由其在$(x, y)$平面上的投影和起始高度决定。若投影是闭合回路，高度的变化为$\oint y \, dx$；由格林定理，它等于逆时针回路所围面积的相反数。要从$(0, 0, 0)$上升$h$，沿一条面积为$h$的顺时针闭合回路走即可。

::: check chk:frb-holonomy
1. 从点$(x, y, z)$出发，计算由@eq:frb-contact-frame给出的四个流$X$和$Y$的差。
2. 把从$(1, 0)$出发、沿逆时针方向走一圈的单位圆提升为从$(1, 0, 0)$出发且与$\ker(dz - y \, dx)$相切的曲线。它在哪里结束？
3. 计算汽车的$[S, [V, S]]$和$[V, [V, S]]$。
:::
