---
title: 模型平面中的铰链
---

## 模型平面

对于$k \in \mathbb{R}$，设$M_k^2$为半径为$\frac{1}{\sqrt{k}}$的球面，若$k > 0$，则为平面$\mathbb{R}^2$；若$k = 0$，则为乘以$\frac{1}{|k|}$的双曲平面的度量；若$k < 0$，则为双曲平面。它完备且单连通，具有常数曲率$k$。在每一点附近，其度量为$dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$，其中$\mathrm{sn}_k$来自@eq:rmet-sn。设$D_k = \frac{\pi}{\sqrt{k}}$当$k > 0$成立时，否则为$D_k = \infty$。这是$M_k^2$的直径。我们再引入两个函数：
$$ \mathrm{cs}_k = \mathrm{sn}_k' , \qquad \mathrm{md}_k(r) = \int_0^r \mathrm{sn}_k(s) \, ds . $$ {#eq:rtop-md}
所以$\mathrm{cs}_1 = \cos$，$\mathrm{cs}_0 = 1$，$\mathrm{cs}_{-1} = \cosh$。进一步，$\mathrm{md}_1(r) = 1 - \cos r$，$\mathrm{md}_0(r) = \frac{r^2}{2}$，$\mathrm{md}_{-1}(r) = \cosh r - 1$。积分$\mathrm{sn}_k'' = -k \, \mathrm{sn}_k$。结果为
$$ \mathrm{cs}_k' = -k \, \mathrm{sn}_k , \qquad \mathrm{cs}_k + k \, \mathrm{md}_k = 1 . $$ {#eq:rtop-cs}
因为$\mathrm{sn}_k > 0$在$(0, D_k)$上成立，所以函数$\mathrm{md}_k$在$[0, D_k]$上严格递增。

::: definition def:rtop-hinge (铰链)
黎曼流形中的**测地铰链**是从同一点$q$出发的两条单位速测地线$\gamma \colon [0, a] \to M$和$c \colon [0, b] \to M$。它的角是$\gamma'(0)$与$c'(0)$之间的夹角$\alpha \in [0, \pi]$，它的端点距离是$d(\gamma(a), c(b))$。对$0 \le a, b \le D_k$，设$\operatorname{side}_k(a, b, \alpha)$为$M_k^2$中边长为$a$、$b$、夹角为$\alpha$的铰链的端点距离。
:::

数$\operatorname{side}_k(a, b, \alpha)$与铰链无关：$M_k^2$绕一点的旋转在该点的方向上作用是传递的，等距变换在点上也是传递的（@prop:rmet-models-symmetric）。

::: proposition prop:rtop-cosines (余弦定理)
设$0 \le a, b \le D_k$和$\alpha \in [0, \pi]$。则$c = \operatorname{side}_k(a, b, \alpha)$满足
$$ \mathrm{md}_k(c) = \mathrm{md}_k(a - b) + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \, (1 - \cos\alpha) . $$ {#eq:rtop-cosines}
设$0 < a, b < D_k$。当$\alpha$从$0$变到$\pi$时，$c$从$|a - b|$严格增加到$\min(a + b, 2D_k - a - b)$。
:::

::: proof
设$k = 1$，并设$q$为单位向量。由@prop:rgeo-model-geodesics，端点为$x = \cos a \, q + \sin a \, u$和$y = \cos b \, q + \sin b \, w$，单位向量分别为$u, w \perp q$和$\langle u, w \rangle = \cos\alpha$。所以
$$ \cos c = \langle x, y \rangle = \cos a \cos b + \sin a \sin b \cos\alpha = \cos(a - b) - \sin a \sin b \, (1 - \cos\alpha) . $$
这就是要证的命题。当$k = -1$时，在$\mathbb{R}^{n,1}$中使用$\cosh c = -\langle x, y \rangle$，计算相同。当$k = 0$时，它是平面的余弦定理除以$2$。如果把度量乘以$\frac{1}{|k|}$，长度就乘以$|k|^{-1/2}$，而@eq:rtop-cosines的两边乘以$\frac{1}{|k|}$。这就给出另外的$k$。

右边随$\alpha$严格增加，$c$也随其严格增加。当$\alpha = 0$时，得到$c = |a - b|$。当$\alpha = \pi$时，由加法公式，右边是$\mathrm{md}_k(a + b)$。若$a + b \le D_k$，则$c = a + b$；否则$c = 2D_k - a - b$，因为对$k > 0$，$\mathrm{md}_k$关于$D_k$对称。
:::

所以对给定的边$a, b \in (0, D_k)$，每个满足$|a - b| \le c \le \min(a + b, 2D_k - a - b)$的数$c$对应一个角，我们称之为$\angle_k(a, b, c)$。它是在$M_k^2$中边长为$a, b, c$的三角形里，边$c$所对的角。

现在让边$b$的末端移动。对固定的$a$和$\alpha$，函数$\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$是
$$ \hat{y}(t) = \mathrm{md}_k(a - t) + \mathrm{sn}_k(a) (1 - \cos\alpha) \, \mathrm{sn}_k(t) . $$ {#eq:rtop-model-side}
由@eq:rtop-cs，它是如下方程的解：
$$ \hat{y}'' + k \hat{y} = 1 , \qquad \hat{y}(0) = \mathrm{md}_k(a) , \qquad \hat{y}'(0) = -\mathrm{sn}_k(a) \cos\alpha . $$ {#eq:rtop-model-ode}
所以在模型平面中，从一点沿测地线测得的距离（用$\mathrm{md}_k$测量）满足常系数线性方程。

## 适用于所有$k$的程序

对于小边，@eq:rtop-cosines是两个几乎相等的数之差。方程$\mathrm{md}_k(r) = 2 \, \mathrm{sn}_k(\frac{r}{2})^2$消除了这个问题：它给出
$$ \mathrm{sn}_k(\tfrac{c}{2})^2 = \mathrm{sn}_k(\tfrac{a - b}{2})^2 + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \sin^2 \tfrac{\alpha}{2} . $$ {#eq:rtop-half}
我们用它解出角$\mathrm{sn}_k(x)^2 - \mathrm{sn}_k(y)^2 = \mathrm{sn}_k(x + y) \, \mathrm{sn}_k(x - y)$。

::: algorithm alg:rtop-model (模型平面中的铰链与三角形)
输入：$k$，以及两边$a$、$b$与夹角$\alpha$，或三边$a$、$b$、$c$。

1. 求第三边时，由@eq:rtop-half计算$s = \mathrm{sn}_k(\frac{c}{2})$，再在$[0, \frac{D_k}{2}]$上反解$\mathrm{sn}_k$。
2. 求边$c$所对的角时，计算$\sin^2 \frac{\alpha}{2} = \dfrac{\mathrm{sn}_k(\frac{c + a - b}{2}) \, \mathrm{sn}_k(\frac{c - a + b}{2})}{\mathrm{sn}_k(a) \, \mathrm{sn}_k(b)}$。
:::

```go file=examples/G8/comparison/model.go region=model

// Sn returns sn_k(t).
func Sn(k, t float64) float64 {
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return math.Sin(r*t) / r
    case k < 0:
        return math.Sinh(r*t) / r
    }
    return t
}

// Side returns side_k(a, b, g) for sides a, b of at most D_k.
func Side(k, a, b, g float64) float64 {
    u, v := Sn(k, (a-b)/2), math.Sin(g/2)
    s := math.Sqrt(u*u + Sn(k, a)*Sn(k, b)*v*v) // s = Sn(k, c/2)
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return 2 / r * math.Asin(min(1, r*s))
    case k < 0:
        return 2 / r * math.Asinh(r*s)
    }
    return 2 * s
}

// Angle returns the angle opposite c in the model triangle with the sides a, b, c.
func Angle(k, a, b, c float64) float64 {
    q := Sn(k, (c+a-b)/2) * Sn(k, (c-a+b)/2) / (Sn(k, a) * Sn(k, b))
    return 2 * math.Asin(math.Sqrt(max(0, min(1, q))))
}
```

::: example ex:rtop-hinges (具有两边$1$、$1$和夹角$60°$的铰链)
该程序给出当$k = 1, 0, -1$时边长为$0.86851$、$1$、夹角为 60° 的铰链的端点距离$1.11633$，如@fig:rtop-opening所示。对于三边为$1$的三角形，它给出角$69.465°$、$60°$、$52.643°$。所以正曲率使铰链的两端靠近，也使三角形的角变大。
:::

现在设流形上只知道$K \ge k$。每个铰链的端点距离是否至多等于$M_k^2$中的端点距离？雅可比场不知道割点，所以对长边来说这一点不清楚。我们从近测地线开始。

::: check chk:rtop-opening
1. 求$\operatorname{side}_1(\frac{\pi}{2}, \frac{\pi}{2}, \alpha)$和$\operatorname{side}_1(\pi, t, \alpha)$。
2. 计算$\angle_0(3, 4, 5)$。边长为$\angle_1$、$0.3$、$0.4$的三角形，其角比$0.5$对应的小还是大？
3. 当$k = 0$时，用余弦定理验证@eq:rtop-model-ode。
:::
