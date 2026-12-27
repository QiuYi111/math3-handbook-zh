---
title: 为什么偏导数不够
---

在N1中，函数在某点可导，则它在该点连续（@thm:differentiable-continuous），且其图像在该点有切线。我们希望$\mathbb{R}^n$中的导数也有同样的性质。但偏导数不满足这一点。

::: example ex:tot-bad-function (没有连续性的偏导数)
设
$$ f(x, y) = \frac{xy}{x^2 + y^2} \quad \text{for } (x, y) \ne (0, 0) , \qquad f(0, 0) = 0 . $$ {#eq:tot-bad-function}
在两个坐标轴上，$f$均为零，因此@eq:tot-partial在原点处的所有差商都为零。于是$f_x(0, 0) = f_y(0, 0) = 0$。

现在把原点以外的一点写成 $(r\cos\theta, r\sin\theta)$，其中 $r > 0$。于是
$$ f(r\cos\theta, r\sin\theta) = \cos\theta \sin\theta = \tfrac{1}{2}\sin 2\theta . $$
$f$ 在从原点出发的每条射线上都是常数，其值取决于射线的角度。在直线 $y = x$ 上，它的值为 $1/2$，所以当 $t \to 0$ 时 $f(t, t) \to 1/2 \ne f(0, 0)$，从而 $f$ 在原点处不连续。@fig:tot-bad-function 展示了它的图形。

对于单位向量 $\mathbf{u} = (\cos\theta, \sin\theta)$ 和 $t \ne 0$，差商为 $f(t\mathbf{u})/t = \sin(2\theta)/(2t)$。当 $\sin 2\theta \ne 0$ 时，它没有极限。因此，$f$ 在原点仅沿坐标轴方向有方向导数。
:::

::: figure fig:tot-bad-function {fig=n2-bad-function width=0.75}
在半径为1的圆盘上画出$f(x, y) = xy/(x^2 + y^2)$的图像，沿从原点出发的32条射线用线段表示，单位圆上用曲线表示。在每条从原点出发的射线上，图像是一条高度为$\tfrac{1}{2}\sin 2\theta$的水平线段。这些高度从$-1/2$到$1/2$，所以在原点附近，$f$取遍$[-1/2, 1/2]$中的所有值。沿坐标轴时高度为0，由此得到偏导数等于0。
:::

偏导数只沿过原点的两条直线考察$f$。在这些直线之外，$f$可以任意变化。因此，自然会想到考察沿所有方向的方向导数。下一个例子表明，这仍然不够。

::: example ex:tot-all-directions (各方向导数都存在但仍不连续)
设
$$ g(x, y) = \frac{x^2 y}{x^4 + y^2} \quad \text{for } (x, y) \ne (0, 0) , \qquad g(0, 0) = 0 . $$ {#eq:tot-all-directions}
设$\mathbf{u} = (u_1, u_2)$为一个向量。若$u_2 = 0$，则对每个$t$有$g(t\mathbf{u}) = 0$，因此$D_{\mathbf{u}} g(0, 0) = 0$。若$u_2 \ne 0$，则对$t \ne 0$
$$ \frac{g(t\mathbf{u}) - g(0, 0)}{t} = \frac{t^3 u_1^2 u_2}{t \, (t^4 u_1^4 + t^2 u_2^2)} = \frac{u_1^2 u_2}{t^2 u_1^4 + u_2^2} \to \frac{u_1^2}{u_2} \quad (t \to 0) . $$
所以$g$在原点沿每个向量都有方向导数。在每条通过原点的直线上，$g$是单变量可微函数。

但在抛物线 $y = x^2$ 上，当 $x \ne 0$ 时，得到 $g(x, x^2) = x^4/(2x^4) = 1/2$。这条抛物线经过原点，所以 $g$ 在原点处不连续。抛物线与每条过原点的直线只相交于原点，至多再相交于一点，因此没有一条直线能察觉到这种跳跃。
:::

映射 $\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$ 也有缺陷。它对 $u_1^2/u_2$ 是 $u_2 \ne 0$ 的，而这不是 $\mathbf{u}$ 的线性函数。例如，$D_{(1, 1)} g = 1$ 和 $D_{(0, 1)} g = 0$，而 $D_{(1, 2)} g = 1/2$。在 @sec:tot-derivative 中我们看到，好的导数会给出方向的线性函数。

::: pitfall pit:tot-partials-not-enough (偏导数并不保证连续性)
不要由$\mathbf{a}$处的偏导数存在，就推出$f$在$\mathbf{a}$处连续。也不要由此推出：对小的$\mathbf{h}$有$f(\mathbf{a} + \mathbf{h}) \approx f(\mathbf{a}) + \sum_i \partial_i f(\mathbf{a}) h_i$。对于函数$f$（见@ex:tot-bad-function），右边对每个$\mathbf{h}$都为 0，而$f(t, t) = 1/2$对每个$t \ne 0$都成立。
:::

缺少的是什么？每个方向导数只给出一条直线上的近似，而且换一条直线，近似可能就更差。我们需要一个近似，对所有小的$\mathbf{h}$同时都很好，不论方向如何。这就是下一节的全导数。

::: check chk:tot-not-enough
对于函数 $g$（见@ex:tot-all-directions），计算 $D_{\mathbf{u}} g(0, 0)$ 在 $\mathbf{u} = (1, -1)$ 和 $\mathbf{u} = (2, 1)$ 处的值。函数 $g$ 在直线 $y = 0$ 上连续吗？
:::
