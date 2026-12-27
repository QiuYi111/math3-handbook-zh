---
title: 答案与解法
---

## 自测

::: answer chk:li-fields
1. 箭头是水平的。在$x$轴上方，箭头指向右方；在下方指向左方；在轴上则为$\mathbf{0}$。箭头的长度是$|y|$。流线满足$x' = y$和$y' = 0$，因此$y = y_0$和$x = x_0 + y_0 t$。每条水平线以速度$|y_0|$运动，$x$轴上的每一个点都是一个恒定流线。
2. $\boldsymbol{\gamma}'(t) = (e^t, 2e^{2t}) = (x, 2y)$位于$\boldsymbol{\gamma}(t)$上。由于$e^{2t} = (e^t)^2$，轨迹在抛物线$y = x^2$上，并且是该抛物线上$x > 0$的那一半。
3. 常数场$(1, \frac12)$是$x + \frac{y}{2}$的梯度，径向场是$\frac12(x^2 + y^2)$的梯度。场$(x, -y)$是$\frac12(x^2 - y^2)$的梯度。旋涡场不是梯度（@ex:li-test）。
:::

::: answer chk:li-integrals
1. $\boldsymbol{\gamma}(t) = (3t, 4t)$的$0 \le t \le 1$速度为5，因此积分是$\int_0^1 3t \cdot 5 \, dt = \frac{15}{2}$。
2. 用$(\cos t, \sin t)$时，被积函数是$\sin t \cdot (-\sin t) - \cos t \cdot \cos t = -1$，因此积分是$-2\pi$。
3. $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (\cos t, \sin t, t) \cdot (-\sin t, \cos t, 1) = t$，所以工作是 $\int_0^{2\pi} t \, dt = 2\pi^2$。
:::

::: answer chk:li-reparametrization
1. 从$(1, 1)$到$(0, 0)$的线段是曲线的反向，所以积分是$-\frac56$。
2. 是的，关于弧长的线积分不依赖于方向（@thm:line-integral-reparametrization的第3部分）。两者都是$\int_0^1 (1 - t)^2 \sqrt2 \, dt = \frac{\sqrt2}{3}$。
3. 设$\boldsymbol{\gamma}$在$[a, b]$上有定义，并从$\boldsymbol{\gamma}(c)$重新开始。新曲线沿$\boldsymbol{\gamma}$在$[c, b]$上运行，然后沿$\boldsymbol{\gamma}$在$[a, c]$上运行。由@prop:li-rules可知，其积分等于这两段在另一顺序下的和。
:::

::: answer chk:li-gradient
1. $y \, dx + x \, dy$等于$\nabla(xy) \cdot d\mathbf{r}$，所以积分是$3 \cdot 4 - 1 \cdot 2 = 10$。
2. 圆是闭合的，所以功为0。
3. 由$\partial P / \partial y = c$和$\partial Q / \partial x = 1$可知，梯度场需要满足$c = 1$。当$c = 1$时，函数$\frac{x^3}{3} + xy$是一个势函数。
:::

::: answer chk:li-conservative
1. $\partial P / \partial y = e^y = \partial Q / \partial x$，因此该场是封闭的。平面是星形的，所以该场由@thm:poincare-lemma可知是保守场。将$e^y$在$x$中积分得到$x e^y + g(y)$，并将$\partial / \partial y$与$x e^y + 1$进行比较：$g' = 1$。所以$f(x, y) = x e^y + y$。
2. $\partial P / \partial y = x^2$与$\partial Q / \partial x = y^2$不同，因此该场不封闭，且由@prop:li-conservative-closed可知它不是保守场。
3. 它是凸的，因此是星形的。如果$y_1 > x_1^2$，$y_2 > x_2^2$和$0 \le t \le 1$，那么$(1 - t)y_1 + t y_2 > (1 - t)x_1^2 + t x_2^2 \ge \big( (1 - t)x_1 + t x_2 \big)^2$，因为$x^2$是一个凸函数。
:::

::: answer chk:li-winding
1. $\mathbf{A}(\boldsymbol{\gamma}(t)) = (\sin 3t, \cos 3t)$和$\boldsymbol{\gamma}'(t) = (-3\sin 3t, -3\cos 3t)$，因此被积函数是$-3$，环绕数是$\frac{-6\pi}{2\pi} = -3$。这条曲线顺时针绕原点三圈。
2. 由@prop:li-winding-rules第2部分可知，它等于0：正方形位于半平面$x > \frac12$内，该半平面不含原点。
3. 是的。右半平面是凸的，且不含原点，所以@thm:poincare-lemma适用。一个势函数是$\arctan(y / x)$，它就是该处的角$\theta$。
:::

## 练习题

::: solution exr:li-scalar-practice
1. $\boldsymbol{\gamma}(t) = (1 - t, t)$具有速度$\sqrt2$，并在$x + y = 1$上。积分是$\sqrt2$。
2. 速度是$\lVert (-\sin t, \cos t, 1) \rVert = \sqrt2$，因此积分是$\int_0^{2\pi} t \sqrt2 \, dt = 2\sqrt2\,\pi^2$。
3. $\boldsymbol{\gamma}(t) = (t, t^2)$的速度是$\sqrt{1 + 4t^2}$，因此积分是$\int_0^1 t\sqrt{1 + 4t^2} \, dt = \Big[ \frac{1}{12} (1 + 4t^2)^{3/2} \Big]_0^1 = \frac{5\sqrt5 - 1}{12} \approx 0.85$。
:::

::: solution exr:li-vector-practice
1. 在$(t, t)$上被积函数是$t^2 + t^2$，积分是$\frac23$。
2. 在$(t, t^2)$、$dx = dt$和$dy = 2t \, dt$上，被积函数是$t^2 + t^3 \cdot 2t$，积分值为$\frac13 + \frac25 = \frac{11}{15}$。
3. 在$x$轴上，$(t, 0)$，被积函数是$t^2$，得到$\frac13$。在竖直边上，$(1, t)$，它是$xy \cdot 1 = t$，得到$\frac12$。总和是$\frac56$。

这三个值互不相同，所以该场不是保守场。检验结果与此一致：$\partial P / \partial y = 0$，但$\partial Q / \partial x = y$。
:::

::: solution exr:li-work-helix
$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (-\sin t, \cos t, t) \cdot (-\sin t, \cos t, 1) = 1 + t$，所以功为$2\pi + 2\pi^2$。沿反向的螺旋线，功为$-(2\pi + 2\pi^2)$，依据是@thm:line-integral-reparametrization。
:::

::: solution exr:li-closed-practice
1. 是闭场，因为$\partial P / \partial y = 1 = \partial Q / \partial x$。一个势函数是$x^2 + xy + y^2$。
2. 是闭场，因为两个偏导数都是$2y$。一个势函数是$xy^2 + y$。
3. 不是闭场：$\partial P / \partial y = x$，而$\partial Q / \partial x = y$。
4. 是闭场，因为两个偏导数都是$-e^x \sin y$。一个势函数是$e^x \cos y$。

在每个闭合情形中，平面是星形的，因此由@thm:poincare-lemma可知存在势函数。
:::

::: solution exr:li-potential-space
1. $\partial P / \partial y = 1 = \partial Q / \partial x$，$\partial P / \partial z = 2x = \partial R / \partial x$，$\partial Q / \partial z = 0 = \partial R / \partial y$。对$P$关于$x$积分，得$f = x^2 z + xy + g(y, z)$。再由$\partial f / \partial y = x + \partial g / \partial y = x$，得$g = k(z)$。再由$\partial f / \partial z = x^2 + k'(z) = x^2 + 1$，得$k(z) = z$。一个势函数是$f(x, y, z) = x^2 z + xy + z$。
2. $\mathbf{F}(t\mathbf{x}) \cdot \mathbf{x} = (2t^2 xz + ty)x + tx \cdot y + (t^2 x^2 + 1)z = 3t^2 x^2 z + 2t xy + z$。在$0 \le t \le 1$上的积分是$x^2 z + xy + z$，也就是同一个势函数。
3. 曲线从$(0, 0, 0)$延伸到$(1, 2, 3)$，所以功为$f(1, 2, 3) - f(0, 0, 0) = 3 + 2 + 3 = 8$。
:::

::: solution exr:li-central-work
1. 这里 $g(r) = 1/r^2$，其原函数为 $h(r) = -1/r$。所以 $f(\mathbf{x}) = -1/\lVert \mathbf{x} \rVert$ 是一个势函数。
2. $\lVert (0, 3, 4) \rVert = 5$，所以功为 $-\frac15 - (-1) = \frac45$。
3. 功为 $1 - \frac1R$，其极限为 1。排斥力把电荷推开，即使路径无限长，给予它的能量也是有限的。
:::

::: solution exr:li-ellipse-circulation
1. $\oint x \, dy = \int_0^{2\pi} a\cos t \cdot b\cos t \, dt = \pi ab$，以及 $\oint -y \, dx = \int_0^{2\pi} (-b\sin t)(-a\sin t) \, dt = \pi ab$。
2. $\frac12 (\pi ab + \pi ab) = \pi ab$，这就是椭圆的面积。第 13 章说明 $\frac12 \oint x \, dy - y \, dx$ 是这类闭曲线内部区域的面积。
3. $x \, dx = \nabla \big( \frac{x^2}{2} \big) \cdot d\mathbf{r}$，且曲线是闭合的，所以积分为 0。
:::

::: solution exr:li-estimate
1. $\lVert \mathbf{F} \rVert^2 = \sin^2(xy) + \cos^2(x + y) \le 2$，所以 $M = \sqrt2$，圆的长度为 $2\pi$。
2. 常向量场 $(1, 0)$ 与从 $(0, 0)$ 到 $(1, 0)$ 的线段：积分为 1，即 $M = 1$，而 $L = 1$。一般地，当 $\mathbf{F}$ 的长度为 $M$，且在曲线上每一点都沿 $\boldsymbol{\gamma}'$ 的方向时，取等号。
3. $\mathbf{F}$ 在 $\mathbf{p}$ 附近的闭圆盘上连续，因此在该圆盘上有界，上界为某个 $M$（依据 @thm:extreme-value-rn）。当 $n$ 足够大时，圆周位于该圆盘内，于是由上界得 $|\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r}| \le M \cdot 2\pi / n \to 0$。角度场在 $\mathbf{0}$ 处没有定义，而在半径为 $1/n$ 的圆上，其长度为 $n$。于是上界为 $n \cdot 2\pi/n = 2\pi$，且对每个 $n$，积分值为 $2\pi$。
:::

::: solution exr:li-wire-helix
1. $\mathbf{B}(\boldsymbol{\gamma}(t)) = (-\sin t, \cos t, 0)$ 和 $\boldsymbol{\gamma}'(t) = (-\sin t, \cos t, 1)$，所以被积函数为 1，积分为 $4\pi$。
2. 点 $(x, y, z)$ 属于 $V$，当且仅当 $(x, y)$ 属于 @prop:li-angle-potential 的集合 $U$。所以 $V$ 是开集，$f(x, y, z) = \theta(x, y)$ 在 $V$ 上属于 $C^1$ 类，且 $\nabla f = (\partial\theta / \partial x, \partial\theta / \partial y, 0) = \mathbf{B}$。
3. 螺旋线与半平面相交于 $t = \pi$ 和 $t = 3\pi$，即点 $(-1, 0, \pi)$ 和 $(-1, 0, 3\pi)$。所以它不是 $V$ 中的曲线，定理不适用。沿螺旋线，角度增加 $4\pi$，但每次螺旋线穿过半平面时，$\theta$ 都会突变减小 $2\pi$。
:::

::: solution exr:li-compute
文件 `examples/N2/lineint/lineint_test.go` 包含三个部分：

```go file=examples/N2/lineint/lineint_test.go region=samples
rot := func(p Vec) Vec { return Vec{-p.Y, p.X} }
for _, m := range []int{10, 100, 1000} {
    s := Polyline(rot, circle(m))
    fmt.Printf("m=%-5d estimate %.8f  error %.1e\n", m, s, s-2*math.Pi)
}
// The limacon r = 1/2 + cos t and three points.
m := 2000
p := make([]Vec, m+1)
for k := range p {
    t := 2 * math.Pi * float64(k) / float64(m)
    r := 0.5 + math.Cos(t)
    p[k] = Vec{r * math.Cos(t), r * math.Sin(t)}
}
for _, c := range []Vec{{0.25, 0}, {1, 0}, {-0.6, 0}} {
    w := Winding(p, c)
    fmt.Printf("around (%5.2f, %4.2f): estimate %+.6f  rounded %d\n", c.X, c.Y, w, int(math.Round(w)))
}
```
输出如下：
```text
m=10    estimate 5.87785252  error -4.1e-01
m=100   estimate 6.27905195  error -4.1e-03
m=1000  estimate 6.28314397  error -4.1e-05
around ( 0.25, 0.00): estimate +2.000007  rounded 2
around ( 1.00, 0.00): estimate +1.000002  rounded 1
around (-0.60, 0.00): estimate -0.000000  rounded 0
```
1. 对于从 $\mathbf{p}_k$ 到 $\mathbf{p}_{k+1}$ 的弦，其中点为 $\mathbf{m}$，该项为 $(-m_2, m_1) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) = \det(\mathbf{m}, \mathbf{p}_{k+1} - \mathbf{p}_k)$。取 $\mathbf{m} = \frac12(\mathbf{p}_k + \mathbf{p}_{k+1})$ 时，它为 $\det(\mathbf{p}_k, \mathbf{p}_{k+1}) = \sin(2\pi/m)$，每条弦都一样。所以总和为 $m \sin(2\pi/m)$。取 $h = 2\pi/m$ 和 $\sin h = h - h^3/6 + \dots$ 时，它为 $2\pi - (2\pi)^3/(6m^2) + \dots$，且 $(2\pi)^3/600 \approx 0.41$，与输出一致。
2. 取整后的数值 2、1 和 0 分别是兰兰、本和小金在 @fig:li-winding-number 上的绕数。
3. 如果中点恰好是 $\mathbf{p}$，那么 `Angle` 计算 0 除以 0，得到浮点值 NaN（非数字）。Go 不会在此处停止，求和结果为 NaN。如果 $\mathbf{p}$ 在曲线上但不是中点，程序会返回一个数值。由 @pit:li-winding-on-curve 可知，这个数值没有意义，因为曲线上的点没有定义绕数。
:::

::: solution exr:li-flow-no-cycle
1. 由链式法则，$\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$，而 $\boldsymbol{\gamma}'(t) = \nabla f(\boldsymbol{\gamma}(t))$。
2. 这条曲线属于 $C^1$ 类，因为 $\boldsymbol{\gamma}' = \nabla f(\boldsymbol{\gamma})$ 连续。由 @thm:gradient-theorem 和第 1 部分，
$$ 0 = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) = \int_a^b \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \, dt . $$
被积函数连续且非负，所以在每个 $t \in [a, b]$ 处都等于 0：若它在某一点为正，则在某个小区间内都为正，积分也会为正。因此对所有 $t \in [a, b]$ 都有 $\boldsymbol{\gamma}'(t) = \mathbf{0}$，令 $\boldsymbol{\gamma}$ 在 $[a, b]$ 上为常数，这由在各坐标上应用均值定理得到。
3. 这些圆是闭合的流线，且不是常数。所以在包含此类圆的任何开集上，旋转场都不是梯度场。这与 @ex:li-test 一致。
:::

::: solution exr:li-winding-constant
1. 展开范数的平方：
$$ \Big\lVert \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} - \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert^2} \Big\rVert^2 = \frac{1}{\lVert \mathbf{u} \rVert^2} - \frac{2 \, \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} + \frac{1}{\lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{u} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{u} - \mathbf{v} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} . $$
角度场为 $\mathbf{A}(\mathbf{u}) = J(\mathbf{u} / \lVert \mathbf{u} \rVert^2)$，其中旋转为 $J(x, y) = (-y, x)$，它保持长度。所以同样的上界对 $\mathbf{A}$ 也成立。
2. 迹 $K$ 是闭集且有界，因为它是 $[a, b]$ 在连续映射下的像。到 $\mathbf{p}_0$ 的距离是连续函数，由 @thm:extreme-value-rn 它在 $K$ 上取得最小值 $d$，且 $d > 0$，因为 $\mathbf{p}_0 \notin K$。对 $\mathbf{x} \in K$ 和 $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$，有 $\lVert \mathbf{x} - \mathbf{p}_0 \rVert \ge d$ 和 $\lVert \mathbf{x} - \mathbf{p} \rVert > d/2$。由第 1 部分，取 $\mathbf{u} = \mathbf{x} - \mathbf{p}$ 和 $\mathbf{v} = \mathbf{x} - \mathbf{p}_0$，
$$ \lVert \mathbf{A}_{\mathbf{p}}(\mathbf{x}) - \mathbf{A}_{\mathbf{p}_0}(\mathbf{x}) \rVert \le \frac{\lVert \mathbf{p} - \mathbf{p}_0 \rVert}{(d/2) \, d} . $$
由 @prop:li-rules 的第 1 部分和第 3 部分，得 $2\pi |w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le 2 L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / d^2$。两边除以 $2\pi$。
3. 设 $\mathbf{p}$ 和 $\mathbf{q}$ 是这样一个集合 $S$ 中的两点，并设 $\boldsymbol{\sigma} \colon [0, 1] \to S$ 是从 $\mathbf{p}$ 到 $\mathbf{q}$ 的路径。由第 2 部分，函数 $s \mapsto w(\boldsymbol{\gamma}, \boldsymbol{\sigma}(s))$ 连续，且由 @thm:winding-integer，其值都是整数。如果它取两个不同的值，那么由介值定理（@thm:intermediate-value）可知它会取到它们之间的每个数，其中有些不是整数。所以它是常数，且 $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q})$。
4. 设 $\mathbf{q}$ 是一个位于圆盘外的点，一条位于外部的路径连接 $K$ 到 $\mathbf{p}$。根据 @prop:li-winding-rules、$w(\boldsymbol{\gamma}, \mathbf{q}) = 0$ 的第3部分，该路径的迹线是路径连通的且不经过 $K$，因此由第3部分可知 $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q}) = 0$。
:::

::: solution exr:li-dog-leash
对 $0 \le s \le 1$，取 $\boldsymbol{\gamma}_s = \boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$。每条 $\boldsymbol{\gamma}_s$ 都是闭合的分段光滑曲线，分段方式相同，且不经过原点：
$$ \lVert \boldsymbol{\gamma}_s(t) \rVert \ge \lVert \boldsymbol{\delta}(t) \rVert - s \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert > 0 . $$
记 $W(s) = w(\boldsymbol{\gamma}_s, \mathbf{0})$。在每一段 $[t_{i-1}, t_i]$ 上，被积函数
$$ \phi(s, t) = \mathbf{A}\big( \boldsymbol{\delta}(t) + s(\boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t)) \big) \cdot \big( \boldsymbol{\delta}'(t) + s(\boldsymbol{\gamma}'(t) - \boldsymbol{\delta}'(t)) \big) $$
在闭有界集合$[0, 1] \times [t_{i-1}, t_i]$上连续，因此由@thm:uniform-continuity-rn可知其在此集合上一致连续。对于$\varepsilon > 0$，存在$\eta > 0$，使得当$|s - s_0| < \eta$成立时，对所有$t$都有$|\phi(s, t) - \phi(s_0, t)| < \varepsilon$。则各部分积分之差至多为$\varepsilon (t_i - t_{i-1})$。所以$W$在$[0, 1]$上连续。其值为整数，由@thm:winding-integer可知，故$W$为常数，由@exr:li-winding-constant第3部分的论证可得。因此$w(\boldsymbol{\delta}, \mathbf{0}) = W(0) = W(1) = w(\boldsymbol{\gamma}, \mathbf{0})$。
:::

::: solution exr:li-punctured-plane
设 $\mathbf{G} = \mathbf{F} - c\mathbf{A}$。它是闭的，因为它是若干闭向量场之和，且由 @eq:li-angle-circle 得 $\oint_C \mathbf{G} \cdot d\mathbf{r} = 2\pi c - c \cdot 2\pi = 0$。

设 $U_1$ 是不含射线 $\{(x, 0) : x \le 0\}$ 的平面，$U_2$ 是不含射线 $\{(x, 0) : x \ge 0\}$ 的平面。它们是开集，且分别关于 $(1, 0)$ 和 $(-1, 0)$ 是星形的，所以由 @thm:poincare-lemma，存在 $\mathbf{G}$ 在 $U_1$ 上的势 $g_1$，以及 $g_2$ 在 $U_2$ 上的势。它们的交集是开上半平面 $H_+$ 与开下半平面 $H_-$ 的并集。在其上 $\nabla(g_1 - g_2) = \mathbf{0}$。每个半平面都是凸的，所以由 @thm:gradient-theorem 沿线段，$g_1 - g_2$ 在 $H_+$ 上是常数 $k_+$，在 $H_-$ 上是常数 $k_-$。

从 $(0, -1)$ 出发沿单位圆行走，从 @chk:li-reparametrization 的答案入手。右半圆 $C_r$ 从 $(0, -1)$ 经 $(1, 0)$ 到 $(0, 1)$，位于 $U_1$ 内。左半圆 $C_l$ 从 $(0, 1)$ 经 $(-1, 0)$ 到 $(0, -1)$，位于 $U_2$ 内。所以
$$ 0 = \oint_C \mathbf{G} \cdot d\mathbf{r} = \big( g_1(0, 1) - g_1(0, -1) \big) + \big( g_2(0, -1) - g_2(0, 1) \big) = k_+ - k_- . $$
现在在 $U_1$ 上取 $g = g_1$，在 $U_2$ 上取 $g = g_2 + k_+$。在交集上两个公式一致，因为 $k_+ = k_-$。$U_1$ 与 $U_2$ 的并集是 $\mathbb{R}^2 \setminus \{\mathbf{0}\}$。在每个点附近，$g$ 等于 $g_1$ 或 $g_2 + k_+$，所以它是 $C^1$ 类的，且 $\nabla g = \mathbf{G}$。
:::

::: solution exr:li-gradient-lean
证明就是 @thm:gradient-theorem 的证明。链式法则 `HasFDerivAt.comp_hasDerivAt` 给出 $t \mapsto f(\boldsymbol{\gamma}(t))$ 的导数，而 `integral_eq_sub_of_hasDerivAt` 是第二基本定理。还需要被积函数可积，这由它的连续性得到。在这个版本的 Mathlib 中，`ContDiff.differentiable` 和 `ContDiff.continuous_fderiv` 把事实 `1 ≠ 0` 作为参数。本文件可用 Mathlib 编译：
```lean
import Mathlib.Analysis.Calculus.FDeriv.Comp
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open intervalIntegral

/-- The gradient theorem: the line integral of the derivative of `f` along `γ`
is the change of `f` between the ends of the curve. -/
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a) := by
  apply integral_eq_sub_of_hasDerivAt
  · intro t _
    have h1 : HasFDerivAt f (fderiv ℝ f (γ t)) (γ t) :=
      (hf.differentiable one_ne_zero (γ t)).hasFDerivAt
    have h2 : HasDerivAt γ (deriv γ t) t := (hγ.differentiable one_ne_zero t).hasDerivAt
    exact h1.comp_hasDerivAt t h2
  · apply Continuous.intervalIntegrable
    have h1 : Continuous fun t => fderiv ℝ f (γ t) :=
      (hf.continuous_fderiv one_ne_zero).comp hγ.continuous
    have h2 : Continuous fun t => deriv γ t := hγ.continuous_deriv_one
    exact h1.clm_apply h2
```
:::

::: solution exr:li-fta
1. 对所有 $t$ 都有 $\boldsymbol{\gamma}_0(t) = p(0) = a_0$。它的速度是 $\mathbf{0}$，所以它的线积分为 0。
2. 设 $R > 0$。函数 $(\rho, t) \mapsto \mathbf{A}(p(\rho e^{it})) \cdot \frac{\partial}{\partial t} p(\rho e^{it})$ 在 $[0, R] \times [0, 2\pi]$ 上连续。这里 $\mathbf{A}$ 有定义，因为 $p$ 没有根，且 $\frac{\partial}{\partial t} p(\rho e^{it}) = p'(\rho e^{it}) \, i\rho e^{it}$ 连续。与 @exr:li-dog-leash 的解法一样，一致连续性表明 $\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$ 在 $[0, R]$ 上连续。它的值是整数，所以在 $[0, R]$ 上是常数（对每个 $R$ 都如此），因此在 $[0, \infty)$ 上也是常数。
3. 设$z = \rho e^{it}$和$S = |a_0| + \dots + |a_{n-1}|$。由于$\rho > 1$，$\rho^k \le \rho^{n-1}$适用于$k \le n - 1$，
$$ |p(z) - z^n| \le |a_{n-1}| \rho^{n-1} + \dots + |a_0| \le S \rho^{n-1} < \rho \cdot \rho^{n-1} = \rho^n = |z^n| . $$
所以$\boldsymbol{\gamma}_\rho$和$\boldsymbol{\delta}(t) = z^n = \rho^n e^{int}$满足@exr:li-dog-leash的条件。曲线$\boldsymbol{\delta}(t) = (\rho^n \cos nt, \rho^n \sin nt)$绕半径为$\rho^n$的圆逆时针转$n$圈：被积函数$\mathbf{A}(\boldsymbol{\delta}) \cdot \boldsymbol{\delta}'$等于$n$，且$w(\boldsymbol{\delta}, \mathbf{0}) = n$。因此$w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$。
4. 由第1部分和第2部分可知，对所有$\rho$，绕数都是0；由第3部分可知，当$\rho$很大时，绕数为$n \ge 1$。这个矛盾说明$p$有根。
:::

::: hint exr:li-flow-no-cycle
在第2部分中，用@thm:gradient-theorem作为闭合曲线，并利用这个事实：一个非负的连续函数，如果积分为0，那么它恒为0。
:::

::: hint exr:li-winding-constant
在第2部分中，求$\mathbf{p}$到$K$各点的距离，并使用@prop:li-rules的界$ML$。在第3部分中，在区间上取整数值的连续函数是常数。
:::

::: hint exr:li-dog-leash
把狗沿牵引绳移向人：观察曲线$\boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$，其中$0 \le s \le 1$。这些曲线都不经过树，并且它们的绕数连续依赖于$s$。
:::

::: hint exr:li-punctured-plane
场$\mathbf{F} - c\mathbf{A}$在去掉负$x$轴的平面上有势函数，在去掉正$x$轴的平面上也有势函数。比较上半平面和下半平面上的势函数，并使用沿圆周的积分。
:::

::: hint exr:li-gradient-lean
使用`intervalIntegral.integral_eq_sub_of_hasDerivAt`。对于导数，把适用于$f$的`HasFDerivAt`与适用于$\boldsymbol{\gamma}$的`HasDerivAt`结合。对于可积性，证明被积函数连续，并且满足`continuous_fderiv`和`continuous_deriv_one`。
:::

::: hint exr:li-fta
当$\rho$很大时，通过@exr:li-dog-leash比较$p(\rho e^{it})$和$\rho^n e^{int}$。对于关于$\rho$的连续性，利用被积函数在$[0, R] \times [0, 2\pi]$上的一致连续性。
:::
