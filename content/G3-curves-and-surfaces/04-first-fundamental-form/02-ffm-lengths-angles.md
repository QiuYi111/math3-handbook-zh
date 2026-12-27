---
title: 长度与角度
---

曲面上的曲线长度和两条曲线之间的夹角都在$\mathbb{R}^3$中度量。在坐标图中，两者都由$E$、$F$和$G$得到，不需要关于该坐标图的其他知识。

## 曲线的长度

设$\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$，其中$a \le t \le b$，是坐标图像中的一条曲线。由@eq:rsf-velocity，其速度为$\boldsymbol{\alpha}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$，因此@eq:ffm-efg给出其速率。

::: definition def:ffm-length (曲面上的曲线长度)
曲线$\boldsymbol{\alpha}$在$S$上的长度就是它在$\mathbb{R}^3$中的弧长，
$$ L(\boldsymbol{\alpha}) = \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert \, dt = \int_a^b \sqrt{E\,u'^2 + 2F\,u'v' + G\,v'^2} \, dt , $$ {#eq:ffm-length}
以$E$、$F$、$G$在$(u(t), v(t))$处取值。
:::

::: lean def:ffm-length
:::

第一个积分不提及坐标图，因此第二个积分在包含该曲线的每一坐标图中给出相同的数值。当曲线离开某一坐标图的像时，会被分割成若干段，各段长度相加。对于从纬度$\varphi_0$到$\varphi_1$的球面上的经线$\theta = \theta_0$，@eq:ffm-sphere给出$\int_{\varphi_0}^{\varphi_1} \sqrt{G}\,d\varphi = \varphi_1 - \varphi_0$。对于纬线$\varphi = \varphi_0$，其长度是$\cos\varphi_0$倍的经度变化。

## 角度

两个切向量的内积为 $\mathbf{w}_i = a_i\,\mathbf{x}_u + b_i\,\mathbf{x}_v$
$$ \langle \mathbf{w}_1, \mathbf{w}_2 \rangle = E\,a_1 a_2 + F\,(a_1 b_2 + a_2 b_1) + G\,b_1 b_2 . $$ {#eq:ffm-inner}
两条经过$\mathbf{p}$的正则曲线，在$S$上的速度分别为$\mathbf{w}_1$和$\mathbf{w}_2$，它们的夹角为$\vartheta \in [0, \pi]$，其中
$$ \cos\vartheta = \frac{\langle \mathbf{w}_1, \mathbf{w}_2 \rangle}{\lVert \mathbf{w}_1 \rVert \, \lVert \mathbf{w}_2 \rVert} . $$ {#eq:ffm-angle}
@fig:ffm-angles显示了切平面中的这个角。坐标曲线$v = \text{const}$和$u = \text{const}$的速度为$\mathbf{x}_u$和$\mathbf{x}_v$。所以它们相交的角满足$\cos\vartheta = F/\sqrt{EG}$，并且它们每一点都正交当且仅当$F = 0$。@sec:ffm-definition的所有坐标图都有$F = 0$。在旋转曲面上，经线和纬线相交成直角。

::: figure fig:ffm-angles {fig=g3-ffm-angles width=0.75}
曲面上过点$\mathbf{p}$的两条曲线、它们在切平面$T_{\mathbf{p}}S$中的速度$\mathbf{w}_1$、$\mathbf{w}_2$，以及它们之间的夹角$\vartheta$。
:::

## 斜驶线

保持固定罗盘航向的船以相同的角度穿过每条经线。它在球面上的路径是一条**斜航线**，即与所有经线成固定角$\beta$的曲线。情形$\beta = 0$和$\beta = \pi/2$分别给出经线和纬线，我们取$0 < \beta < \pi/2$。

::: proposition prop:ffm-loxodrome (斜航线的方程)
在坐标图@eq:rsf-spherical中，角度为$\beta$的斜航线是一条曲线
$$ \theta = \theta_0 + \tan\beta \, \psi(\varphi) , \qquad \psi(\varphi) = \ln\tan\Big( \frac{\pi}{4} + \frac{\varphi}{2} \Big) , \qquad -\frac{\pi}{2} < \varphi < \frac{\pi}{2} , $$ {#eq:ffm-loxodrome}
或者其镜像 $\theta = \theta_0 - \tan\beta\,\psi(\varphi)$。
:::

::: proof
这条曲线不是纬线，所以可以用纬度作为它的参数，$\varphi \mapsto (\theta(\varphi), \varphi)$。它的速度是$\theta'\,\mathbf{x}_\theta + \mathbf{x}_\varphi$，经过该点的经线的速度是$\mathbf{x}_\varphi$。由@eq:ffm-sphere和@eq:ffm-angle，
$$ \cos\beta = \frac{1}{\sqrt{\cos^2\varphi\,\theta'^2 + 1}} , \qquad \text{so} \qquad \cos\varphi \, \lvert \theta' \rvert = \tan\beta . $$
函数$\theta'$连续且永不为$0$，所以它有恒定的符号。取符号$+$可得$\theta' = \tan\beta / \cos\varphi$。$\psi$的导数是
$$ \psi'(\varphi) = \frac{1}{2\sin(\pi/4 + \varphi/2)\cos(\pi/4 + \varphi/2)} = \frac{1}{\sin(\pi/2 + \varphi)} = \frac{1}{\cos\varphi} , $$
所以$\theta - \tan\beta\,\psi$是常数。符号$-$表示镜像。
:::

当$\varphi \to \pi/2$函数$\psi(\varphi)$趋于$\infty$。因此，等角航线绕北极无限次盘旋，如@fig:ffm-loxodrome所示，南极周围也是如此。尽管如此，它的长度是有限的：@exr:ffm-loxodrome-length表明从一极到另一极的长度为$\pi/\cos\beta$。函数$\psi$是墨卡托海图上的高度，@sec:ffm-conformal说明该海图把每条等角航线都变成一条直线。

::: figure fig:ffm-loxodrome {fig=g3-ffm-loxodrome width=1.0}
左图：球面上的等角航线，带有$\beta = 75^\circ$，以固定角度穿越经线，并环绕两个极点。右图：从北极上方的视角看。
:::

## 电脑计算长度

当$E$、$F$、$G$没有闭式表达时，程序由海图计算它们，然后计算积分@eq:ffm-length。

::: algorithm alg:ffm-coefficients (系数与长度)
输入：一个海图$\mathbf{x}$，一条$[a, b]$上的曲线$t \mapsto (u(t), v(t))$，步数$n$和步长$h$。

1. 在点$(u, v)$处，按@alg:rsf-surface的方法用中心差分计算$\mathbf{x}_u$和$\mathbf{x}_v$，并返回$E = \mathbf{x}_u \cdot \mathbf{x}_u$、$F = \mathbf{x}_u \cdot \mathbf{x}_v$、$G = \mathbf{x}_v \cdot \mathbf{x}_v$。
2. 对$[a, b]$的$n$个等步长的中点$t_i$，用中心差分计算$u'(t_i)$、$v'(t_i)$，以及速度$\sqrt{E u'^2 + 2F u'v' + G v'^2}$。
3. 返回各速度之和乘以$(b - a)/n$的结果。
:::

::: lean alg:ffm-coefficients
:::

```go file=examples/G3/surface/form.go region=coefficients
// FirstForm returns the coefficients E = x_u.x_u, F = x_u.x_v and G = x_v.x_v at (u, v), from the central
// differences of Partials with the step h.
func FirstForm(x Patch, u, v, h float64) (e, f, g float64) {
    xu, xv := Partials(x, u, v, h)
    return xu.Dot(xu), xu.Dot(xv), xv.Dot(xv)
}
```

```go file=examples/G3/surface/form.go region=length
// CurveLength returns the length of the curve t -> x(u(t), v(t)) for a <= t <= b by the midpoint rule with n
// steps, with the integrand sqrt(E u'^2 + 2F u'v' + G v'^2) and u', v' by central differences.
func CurveLength(x Patch, c func(t float64) (u, v float64), a, b float64, n int, h float64) float64 {
    dt := (b - a) / float64(n)
    sum := 0.0
    for i := 0; i < n; i++ {
        t := a + (float64(i)+0.5)*dt
        u, v := c(t)
        u1, v1 := c(t + h)
        u0, v0 := c(t - h)
        du, dv := (u1-u0)/(2*h), (v1-v0)/(2*h)
        e, f, g := FirstForm(x, u, v, h)
        sum += math.Sqrt(e*du*du + 2*f*du*dv + g*dv*dv)
    }
    return sum * dt
}
```

包中的测试将系数与球面上的@eq:ffm-sphere以及环面上的@prop:ffm-revolution进行比较，精度达到$10^{-8}$。纬度在$\pm 1.4$之间、满足$\beta = \pi/3$的等角航线，长度为$2.8/\cos\beta = 5.6$，用$4000$步计算的结果精度为$10^{-5}$。

::: check chk:ffm-lengths-angles
1. 在@prop:ffm-revolution所示的环面中，求纬线$v = v_0$的长度和经线$u = u_0$的长度。
2. 曲线$\theta = \varphi$在球面上与赤道相交的角度是多少？
:::
