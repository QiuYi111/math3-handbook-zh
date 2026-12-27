---
title: 该定理禁止什么以及允许什么
---

等距映射保持$K$。因此，在对应点处曲率不同的两个曲面无法通过弯曲相互转化，而一张平面薄片只能取具有$K = 0$的形状。本节将这些结论应用于映射、纸张和比萨。它还表明逆命题不成立：曲率相等并不意味着两个曲面是等距的。

## 没有地图能保持长度。

::: proposition prop:egr-no-map (地球的地图无法保持长度。)
球面的任何开集都不与平面的任何开集局部等距。因此，对从球面的一个开集到平面的任意映射$\boldsymbol{\varphi}$，总存在一点，使得$\boldsymbol{\varphi}$会改变某个切向量的长度。
:::

::: proof
半径为$r$的球面上，所有点处都有$K = 1/r^2$，而平面有$K = 0$。由@thm:egr-theorema-egregium，局部等距会保持$K$。如果$\boldsymbol{\varphi}$保持每一点处每个切向量的长度，那么由极化恒等式，它就是局部等距。
:::

用@prop:ffm-tissot的话说，球面的地图不可能在一个开集的所有点处都有$\sigma_1 = \sigma_2 = 1$。它可以在每点都有$\sigma_1 = \sigma_2$，这时它是共形的；也可以有$\sigma_1\sigma_2 = 1$，这时它保持面积。它还可以只保持一族曲线的长度。@fig:egr-maps展示了极冠的三种地图，每种一张。做地球仪的人必须先把球面切成经线瓣，纸才能贴合，就像剥橙子时那样（@fig:egr-orange）。

::: figure fig:egr-maps {fig=g3-egr-maps width=1.0}
单位球面上纬度高于$15^\circ$的球冠的三张地图，北极在下。每张地图把球面上大小相等的小圆（在五个纬度处画出）映成图中所示的椭圆。左：球极投影保持角度，圆越靠近边缘越大。中：兰伯特投影保持面积，椭圆的面积都相同。右：方位等距投影保持经线方向上的长度，椭圆沿纬线方向拉伸。
:::

::: figure fig:egr-orange {fig=g3-egr-orange width=1.0}
左：一个球面沿八条经线切开，分成在赤道处会合的瓣。右：把各瓣铺平，使每一瓣沿中央经线的长度和沿每条纬线的长度都保持不变。各瓣只在赤道处相接，越靠近两极，它们之间的空隙越大。如果一块剥下的皮没有空隙，它就是一张保持长度的平面地图。
:::

## 弯曲一张平的薄板

局部等距于平面的曲面在所有点处都有$K = 0$。因此，在每一点处都有一个主曲率为零。柱面、锥面以及曲线的切面都具有这一性质，反之亦然：第八章证明，每一个具有$K = 0$的曲面都局部等距于平面。

::: example ex:egr-pizza (拿着一片披萨)
一片披萨是平的，我们提起它时，它几乎不会被拉伸。所以它只能变成具有$K = 0$的形状。捏住饼边时，它沿长度方向弯曲，尖端下垂。现在把饼边稍微弯一下，切片就沿宽度方向弯曲，一个主曲率变为$k_1 \ne 0$。由于$k_1k_2 = K = 0$，另一个主曲率$k_2$为零，切片就不能沿长度方向弯曲。@fig:egr-pizza展示了这两种形状。
:::

::: figure fig:egr-pizza {fig=g3-egr-pizza width=1.0}
扁平切片的两种等距弯曲，其中切片是圆心角为$40^\circ$的扇形，捏住其饼边。左图：切片沿长度方向弯曲，尖端下垂。右图：切片沿宽度方向弯曲，$K = 0$使它沿长度方向保持笔直。
:::

## 平均曲率不是内蕴的

平面与半径为$r$的圆柱局部等距（@sec:ffm-isometries）。平面的平均曲率为$H = 0$，而圆柱在取外法向量时的平均曲率为$H = -1/(2r)$。因此，$\lvert H \rvert$在局部等距下会改变，而$H$不是$E$、$F$、$G$及其导数的函数。对$k_1$和$k_2$也是如此。形状算子的两个不变量中，只有行列式是内蕴的。

## 曲率相同，但不等距

@thm:egr-theorema-egregium的逆命题不成立。保持$K$不变的映射未必保持长度，两个曲面在对应点可以有相同的曲率却不等距。

::: proposition prop:egr-same-k-not-isometric (曲率相同但不等距)
设$S_1$为曲面$z = \log r$，参数表示为$\mathbf{x}(u, v) = (u\cos v, u\sin v, \log u)$；设$S_2$为螺旋面，参数表示为$\mathbf{y}(u, v) = (u\cos v, u\sin v, v)$；两者都取$u > 0$。则$K(\mathbf{x}(u, v)) = K(\mathbf{y}(u, v)) = -1/(1 + u^2)^2$。但$S_1$的任何开集都不局部等距于$S_2$的任何开集。
:::

::: proof
对于$\mathbf{x}$，有$\mathbf{x}_u = (\cos v, \sin v, 1/u)$和$\mathbf{x}_v = (-u\sin v, u\cos v, 0)$，所以$E_1 = 1 + 1/u^2$，$F_1 = 0$，$G_1 = u^2$。对于$\mathbf{y}$，有$\mathbf{y}_u = (\cos v, \sin v, 0)$和$\mathbf{y}_v = (-u\sin v, u\cos v, 1)$，所以$E_2 = 1$，$F_2 = 0$，$G_2 = 1 + u^2$。在两个参数表示中都有$\sqrt{EG} = \sqrt{1 + u^2}$，$G_u = 2u$和$E_v = 0$。因此@eq:egr-orthogonal在这两种情形下都给出
$$ K = -\frac{1}{2\sqrt{1 + u^2}} \left( \frac{2u}{\sqrt{1 + u^2}} \right)_u = -\frac{1}{2\sqrt{1 + u^2}} \cdot \frac{2}{(1 + u^2)^{3/2}} = -\frac{1}{(1 + u^2)^2} . $$
现在假设$\boldsymbol{\varphi}$是定义在开集$V \subseteq S_1$上的局部等距映射到$S_2$。在$V$上某点附近，我们可以将$\boldsymbol{\varphi}(\mathbf{x}(u, v)) = \mathbf{y}(a(u, v), b(u, v))$表示为光滑函数$a > 0$和$b$。由@eq:egr-keeps-k，得$(1 + a^2)^{-2} = (1 + u^2)^{-2}$，因此$a(u, v) = u$成立。链式法则给出$d\boldsymbol{\varphi}(\mathbf{x}_u) = \mathbf{y}_u + b_u\,\mathbf{y}_v$和$d\boldsymbol{\varphi}(\mathbf{x}_v) = b_v\,\mathbf{y}_v$。由于$\boldsymbol{\varphi}$保持内积，
$$ 0 = F_1 = \langle \mathbf{y}_u + b_u\mathbf{y}_v, \ b_v\mathbf{y}_v \rangle = b_u b_v G_2 . $$
这里$b_v \ne 0$，因为$d\boldsymbol{\varphi}(\mathbf{x}_v) \ne \mathbf{0}$，所以$b_u = 0$。于是$\lvert d\boldsymbol{\varphi}(\mathbf{x}_u) \rvert^2 = E_2 = 1$，但$\lvert \mathbf{x}_u \rvert^2 = E_1 = 1 + 1/u^2$。这就产生了矛盾。
:::

证明用到了$K$的等值线。在两个曲面上，它们都是曲线$u = c$，局部等距必须把它们彼此对应。与它们正交的曲线也必须对应到正交的曲线，而这些曲线在两个曲面上的长度不同。@fig:egr-same-k展示了这两个曲面。

::: figure fig:egr-same-k {fig=g3-egr-same-k width=1.0}
曲面$z = \log r$（左）与螺旋面（右），其中$0.3 \le u \le 2$，按$K = -1/(1 + u^2)^2$着色。颜色在圆周$u = c$上一致。曲线$v = 0$从$u = 0.3$到$u = 2$，在螺旋面上的长度为$1.7$，在左曲面上约为$2.63$。
:::

::: check chk:egr-consequences
1. 环面的一片能否不拉伸地弯到圆柱面的一片上？利用@eq:gcv-torus。
2. 某曲面在一点处有$K = 0$和$H \ne 0$。该点处的主曲率是多少？
:::
