---
title: 面积
---

N2 将一块曲面的面积定义为$\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$的积分（@def:surface-area）。由@eq:ffm-gram，这个被积函数是$\sqrt{EG - F^2}$。因此，曲面上一个区域的面积是第一基本形式的函数，与所用的坐标图无关。

## 一个区域的面积

参数的一个小矩形$[u, u + \Delta u] \times [v, v + \Delta v]$映射到$S$上靠近由$\Delta u\,\mathbf{x}_u$和$\Delta v\,\mathbf{x}_v$张成的平行四边形的一小块，如图@fig:ffm-area所示。其面积为$\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, \Delta u \, \Delta v = \sqrt{EG - F^2}\,\Delta u\,\Delta v$。

::: figure fig:ffm-area {fig=g3-ffm-area width=0.8}
环面上的一个区域$R$，是参数矩形$Q$的像。一个小单元$Q$映射到$R$上靠近由$\Delta u\,\mathbf{x}_u$和$\Delta v\,\mathbf{x}_v$张成的平行四边形的一小块。
:::

::: definition def:ffm-area (区域的面积)
设$\mathbf{x} \colon U \to S$为坐标图，$Q \subseteq U$为二重积分有定义的闭合有界区域。区域$R = \mathbf{x}(Q)$的面积为
$$ A(R) = \iint_Q \sqrt{EG - F^2} \, du \, dv . $$ {#eq:ffm-area}
:::

::: lean def:ffm-area
:::

::: theorem thm:ffm-area-invariant (面积不依赖于坐标系。)
设$\bar{\mathbf{x}} \colon \bar U \to S$为另一个坐标图，$\bar Q \subseteq \bar U$为满足$\bar{\mathbf{x}}(\bar Q) = R$的区域。那么@eq:ffm-area对$\bar{\mathbf{x}}$和$\bar Q$给出的数值，与对$\mathbf{x}$和$Q$给出的数值相同。
:::

::: proof
参数的变化 $\boldsymbol{\phi} = \mathbf{x}^{-1} \circ \bar{\mathbf{x}}$是将包含 $\bar Q$的开集映射到包含 $Q$的开集的一个微分同胚，依据 @thm:rsf-change-of-parameters，且 $\boldsymbol{\phi}(\bar Q) = Q$。依据 @eq:ffm-change，
$$ \sqrt{\bar E \bar G - \bar F^2} = \big( \sqrt{EG - F^2} \circ \boldsymbol{\phi} \big) \, \lvert \det D\boldsymbol{\phi} \rvert . $$
变量替换定理（@thm:change-of-variables）把右边对$\bar Q$的积分化为$\sqrt{EG - F^2}$在$Q$上的积分。
:::

这是用本章的语言表述的 N2 的@thm:surface-area-reparametrization。不包含在一个坐标图内的区域可被分割成一个个包含在某个坐标图内的部分，它们的公共边是曲线。这些边面积为$0$，所以各部分面积之和不依赖于分割方式。

::: example ex:ffm-torus-area (环面与悬链面)
1. @prop:ffm-revolution的环面有$EG - F^2 = R^2 (A + R\cos v)^2$。一个坐标图可以覆盖它，至多相差两个圆，这两个圆的面积为$0$。因此它的面积是$\int_0^{2\pi}\!\int_0^{2\pi} R(A + R\cos v)\,du\,dv = 4\pi^2 AR$。
2. @ex:ffm-catenoid的悬链面中满足$\lvert v \rvert \le c$的部分有$\sqrt{EG - F^2} = \cosh^2 v$。由于$\cosh^2 v = (1 + \cosh 2v)/2$，其面积为
$$ 2\pi \int_{-c}^{c} \cosh^2 v \, dv = 2\pi \big( c + \sinh c \cosh c \big) . $$
与$\mathbf{y}$具有相同系数的螺面中，满足$0 \le u \le 2\pi$、$\lvert v \rvert \le c$的部分，面积也相同。
:::

::: example ex:ffm-cap (一个球冠)
单位球面上纬度$\varphi_0$以上的球冠，除面积为$0$的半条经线外，是$[0, 2\pi] \times [\varphi_0, \pi/2]$在坐标图@eq:rsf-spherical中的像。由@eq:ffm-sphere、$\sqrt{EG - F^2} = \cos\varphi$以及
$$ A = \int_0^{2\pi} \!\! \int_{\varphi_0}^{\pi/2} \cos\varphi \, d\varphi \, d\theta = 2\pi \, (1 - \sin\varphi_0) . $$
球冠的高为$h = 1 - \sin\varphi_0$，所以它的面积是$2\pi h$。N2 遇到过这条阿基米德规则，@thm:ffm-archimedes对此作了解释。
:::

## 用计算机求面积

除@alg:rsf-mesh的网格方法外，对@eq:ffm-area应用中点法则给出了计算面积的第二种方法。

```go file=examples/G3/surface/form.go region=area
// Area returns the area of x on [u0, u1] x [v0, v1] by the midpoint rule on an nu x nv grid, with the integrand
// sqrt(EG - F^2).
func Area(x Patch, u0, u1, v0, v1 float64, nu, nv int, h float64) float64 {
    du, dv := (u1-u0)/float64(nu), (v1-v0)/float64(nv)
    sum := 0.0
    for i := 0; i < nu; i++ {
        for j := 0; j < nv; j++ {
            e, f, g := FirstForm(x, u0+(float64(i)+0.5)*du, v0+(float64(j)+0.5)*dv, h)
            sum += math.Sqrt(math.Max(e*g-f*f, 0))
        }
    }
    return sum * du * dv
}
```

在球面上，用$2n \times n$个单元时，中点法则对$n = 25$给出$4\pi + 8.27 \cdot 10^{-3}$，对$n = 200$给出$4\pi + 1.29 \cdot 10^{-4}$。误差接近$\pi^3/(6n^2)$，约为网格误差的五分之一，符号也与网格误差相反（@exr:ffm-mesh-area）。在环面上，被积函数是关于$v$的三角多项式，用$60 \times 30$的网格计算$4\pi^2 AR$，精度为$10^{-7}$。

::: check chk:ffm-area
1. 求曲面图$\mathbf{x}(u, v) = (u, v, uv)$上满足$0 < u < 1$、$0 < v < 1$的部分的面积（用积分表示），并说明它为什么大于$1$。
2. 单位球面上纬度在$-30^\circ$与$30^\circ$之间的部分占球面的几分之几？
:::
