---
title: 希尔伯特定理
---

具有$K = -1$的@sec:ccs-revolution类曲面都有边界。希尔伯特于1901年证明了这一点[@hilbert1901]：双曲平面没有边界，因此不是空间中的曲面。这就是**希尔伯特定理**。本节定义了完备曲面，并说明：具有$K = -1$的曲面的渐近线构成一组菱形网格，其角度满足正弦-戈登方程。然后通过菱形面积的上界证明该定理。关于完备曲面有两个事实在此不加证明。

## 完备曲面

::: definition def:ccs-complete (完备曲面)
连通正则曲面$S$，或连通的抽象曲面，如果每条单位速度测地线$\gamma \colon (a, b) \to S$都是定义在整个$\mathbb{R}$上的测地线的限制，就称为**完备曲面**。
:::

::: lean def:ccs-complete
:::

由@thm:ccs-hyperbolic-geodesics，平面、球面和圆柱面都是完备的，双曲平面也是。去掉原点的平面不完备：测地线$t \mapsto (t, 0)$（$t < 0$）不能越过$t = 0$继续延伸。伪球面不完备，因为一条经线经过有限长度后就到达了边缘。连通曲面上两点之间的[内蕴距离]{.idx}$d(p, q)$，是$S$上从$p$到$q$的分段正则曲线长度的下确界。它使$S$成为度量空间。

::: theorem thm:ccs-hopf-rinow (霍普夫-里诺)
对于一个连通的正则或抽象表面 $S$，下列条件等价。

1. $S$是完备的。
2. $S$连同内在距离是完备度量空间。
3. 对某一点$p$，$\exp_p$在整个$T_pS$上有定义。
4. $(S, d)$中每个闭且有界的集合都是紧的。

当它们成立时，$S$中任意两点$p$和$q$都由一条长度为$d(p, q)$的测地线连接。
:::

我们不证明这个定理 [@docarmo2016, 第5-3节]。它给出了大量例子。作为$\mathbb{R}^3$的闭子集的正则曲面$S$是完备的。事实上，$\lVert p - q \rVert \le d(p, q)$，所以$d$的柯西列也是$\mathbb{R}^3$中的柯西列。它收敛到$S$中的一点，因为$S$是闭集，而在这点附近，$d$和$\mathbb{R}^3$的距离给出相同的收敛序列。所以每个紧致曲面、整个平面上的图以及正则值的每个等值集都是完备的。

第二个事实涉及$K \le 0$时的指数映射。在球面上，$\exp_p$把$T_pS$中半径为$\pi$的圆映到$p$的对跖点，所以它在该点不是局部微分同胚。当$K \le 0$时，从$p$出发的测地线不会这样汇聚。

::: theorem thm:ccs-hadamard ($K \le 0$的指数映射)
设$S$是满足$K \le 0$的完备曲面，并设$p \in S$。那么$\exp_p \colon T_pS \to S$在$T_pS$的每一点都是局部微分同胚。
:::

我们也不证明这一点 [@docarmo2016, 第5-6节]。证明表明，由@eq:ccs-jacobi和$K \le 0$，在极坐标下$\sqrt{G}$对$\rho > 0$永不为零。哈达玛证明了更多：$\exp_p$是覆盖映射，当$S$单连通时是微分同胚。

## 渐近线网

在具有$K < 0$的点处有两个渐近方向（@def:gmap-asymptotic），由@lem:ccs-special-charts知存在坐标曲线为渐近线的坐标图。在具有$K = -1$的曲面上，这张坐标图具有织布也有的性质。

::: definition def:ccs-chebyshev-net (切比雪夫网)
当$E_v = 0$和$G_u = 0$成立时，坐标图$\mathbf{x}$的坐标曲线构成一个**切比雪夫网**。
:::

::: lean def:ccs-chebyshev-net
:::

从$\mathbf{x}(u_1, v)$到$\mathbf{x}(u_2, v)$的坐标曲线长度为$\int_{u_1}^{u_2} \sqrt{E}\,du$，在切比雪夫网中它不依赖于$v$。所以每个坐标四边形的对边长度相等，就像渔网或不拉长的线织成的布。新的参数$\bar u = \int \sqrt{E}\,du$和$\bar v = \int \sqrt{G}\,dv$量的是坐标曲线上的弧长。用它们表示，
$$ E = G = 1 , \qquad F = \cos\theta , \qquad EG - F^2 = \sin^2\theta , $$ {#eq:ccs-chebyshev-metric}
其中$0 < \theta < \pi$是坐标曲线之间的夹角。曲面上的布料保持其丝线的长度，而改变它们之间的夹角。切比雪夫于1878年研究了这类网状结构，用于衣物裁剪[@chebyshev1878]。

::: theorem thm:ccs-chebyshev (渐近线构成一个切比雪夫网)
设$S$具有$K = -1$。那么$S$的每一点附近都有一张坐标图，其系数为@eq:ccs-chebyshev-metric，坐标曲线是渐近曲线，并且相对于两个单位法向量之一有$e = g = 0$和$f = \sin\theta$。
:::

::: proof
如@lem:ccs-special-charts那样，取系数满足$e = g = 0$的坐标图，并设$D = EG - F^2$。则$-1 = K = -f^2/D$，所以$f^2 = D$。在连通坐标图上$f$的符号不变，我们取满足$f = \sqrt{D}$的法向量。

首先，$(\log\sqrt{D})_u = \Gamma^1_{11} + \Gamma^2_{12}$和$(\log\sqrt{D})_v = \Gamma^1_{12} + \Gamma^2_{22}$。设$\mathbf{n} = \mathbf{x}_u \times \mathbf{x}_v$，所以$\lVert \mathbf{n} \rVert^2 = D$。在$\mathbf{n}_u = \mathbf{x}_{uu} \times \mathbf{x}_v + \mathbf{x}_u \times \mathbf{x}_{uv}$中，写出$\mathbf{x}_{uu} = \Gamma^1_{11}\mathbf{x}_u + \Gamma^2_{11}\mathbf{x}_v + e\mathbf{N}$和$\mathbf{x}_{uv} = \Gamma^1_{12}\mathbf{x}_u + \Gamma^2_{12}\mathbf{x}_v + f\mathbf{N}$。含$\mathbf{N}$的项与$S$相切，因此与$\mathbf{n}$垂直，并且$\mathbf{n}_u \cdot \mathbf{n} = (\Gamma^1_{11} + \Gamma^2_{12})D$。所以$D_u = 2(\Gamma^1_{11} + \Gamma^2_{12})D$，而$v$中的导数也相同。

Codazzi-Mainardi 方程（@thm:egr-codazzi）为
$$ e_v - f_u = e\Gamma^1_{12} + f(\Gamma^2_{12} - \Gamma^1_{11}) - g\Gamma^2_{11} , \qquad f_v - g_u = e\Gamma^1_{22} + f(\Gamma^2_{22} - \Gamma^1_{12}) - g\Gamma^2_{12} . $$
利用$e = g = 0$和$f = \sqrt{D} > 0$，它们变为
$$ -\frac{f_u}{f} = \Gamma^2_{12} - \Gamma^1_{11} , \qquad \frac{f_v}{f} = \Gamma^2_{22} - \Gamma^1_{12} . $$
由第一步，$f_u/f = \Gamma^1_{11} + \Gamma^2_{12}$和$f_v/f = \Gamma^1_{12} + \Gamma^2_{22}$。把第一组相加，把第二组相减。这给出$\Gamma^2_{12} = 0$和$\Gamma^1_{12} = 0$。因此$\mathbf{x}_{uv} = f\mathbf{N}$垂直于$S$，并且$E_v = 2\mathbf{x}_u \cdot \mathbf{x}_{uv} = 0$和$G_u = 2\mathbf{x}_v \cdot \mathbf{x}_{uv} = 0$。新的参数$\bar u$和$\bar v$给出@eq:ccs-chebyshev-metric。它们把$\mathbf{x}_u$和$\mathbf{x}_v$乘以正因子，所以坐标曲线仍是渐近曲线，$e = g = 0$，并且有$f^2 = D = \sin^2\theta$及$f > 0$。
:::

## 正弦-戈登方程

::: theorem thm:ccs-sine-gordon (正弦-戈登方程)
在一张系数为@eq:ccs-chebyshev-metric的坐标图中，
$$ K = -\frac{\theta_{uv}}{\sin\theta} . $$
所以@thm:ccs-chebyshev中的坐标图的角$\theta$满足**正弦-戈登方程**
$$ \theta_{uv} = \sin\theta . $$ {#eq:ccs-sine-gordon}
:::

::: proof
我们用布里奥希公式（@thm:egr-brioschi）。由于$E$和$G$是常数，它们的导数全为零。设$c = \cos\theta$，$s = \sin\theta$。则$F_u = -s\,\theta_u$，$F_v = -s\,\theta_v$，$F_{uv} = -c\,\theta_u\theta_v - s\,\theta_{uv}$。公式中的第二个行列式第一行是$(0, E_v/2, G_u/2) = (0, 0, 0)$，所以它等于$0$。第一个是
$$ \begin{vmatrix} F_{uv} & 0 & F_u \\ F_v & 1 & c \\ 0 & c & 1 \end{vmatrix} = F_{uv}(1 - c^2) + F_u\,c\,F_v = -s^3\theta_{uv} - c\,s^2\theta_u\theta_v + c\,s^2\theta_u\theta_v = -s^3\theta_{uv} . $$
除以$(EG - F^2)^2 = s^4$。
:::

::: lean thm:ccs-sine-gordon
:::

在变量$x = u + v$和$t = u - v$中，方程变为$\theta_{xx} - \theta_{tt} = \sin\theta$。以$\theta$代替$\sin\theta$时，它就成了物理学中的克莱因-戈登方程，这个名字是对这一点的玩笑。该方程例如描述了一串悬挂在扭曲导线上的单摆。

逆命题也成立。设$\theta$在单连通开集上满足方程@eq:ccs-sine-gordon，并且$0 < \theta < \pi$。取@eq:ccs-chebyshev-metric，满足$e = g = 0$和$f = \sin\theta$。高斯方程成立，因为两边都等于$-1$；科达齐-马伊纳尔迪方程成立，因为把@thm:ccs-chebyshev的证明中的计算倒过来即可。于是邦内定理（@thm:egr-bonnet）给出具有这些系数的一个曲面，其曲率为$-1$。所以，具有$K = -1$的曲面与满足$0 < \theta < \pi$的正弦-戈登方程的解一一对应，相差一个刚体运动。

::: example ex:ccs-kink (扭结与伪球面)
设$w = u + v$，$\theta = 4\arctan e^w$。由$t = \tan(\theta/4) = e^w$，半角公式给出$\sin(\theta/2) = 2t/(1 + t^2) = \operatorname{sech} w$和$\cos(\theta/2) = (1 - t^2)/(1 + t^2) = -\tanh w$。所以
$$ \sin\theta = 2\sin\frac{\theta}{2}\cos\frac{\theta}{2} = -2\operatorname{sech} w\tanh w = \frac{d}{dw}\big( 2\operatorname{sech} w \big) = \frac{d^2\theta}{dw^2} = \theta_{uv} . $$
所以$\theta$是@eq:ccs-sine-gordon的解，并且在半平面$w < 0$上满足$0 < \theta < \pi$。在直线$w = 0$上，它达到$\pi$。这个解对应的曲面是伪球面，而直线$w = 0$趋向它的边缘（@exr:ccs-pseudosphere-net）。
:::

@fig:ccs-chebyshev画出了伪球面上的渐近曲线。

::: figure fig:ccs-chebyshev {fig=g3-ccs-chebyshev width=1.0}
左图：伪球面上的两条渐近线族，其中一个四边形已用阴影标出。右图：同一网在@ex:ccs-pseudosphere-map所示的半平面模型中，其中曲线为$u = c \pm \operatorname{arcosh} v$。每个四边形的对边长度相等。
:::

## 一个四边形的面积

::: proposition prop:ccs-net-area (网中的四边形)
设$\mathbf{x}$是@thm:ccs-chebyshev中的坐标图，且$R = [u_1, u_2] \times [v_1, v_2]$在其定义域内。那么$\mathbf{x}(R)$的面积为
$$ A = \theta(u_2, v_2) - \theta(u_1, v_2) - \theta(u_2, v_1) + \theta(u_1, v_1) , $$
并且$A < 2\pi$。
:::

::: proof
面积元是 $\sqrt{EG - F^2} = \sin\theta = \theta_{uv}$，由 @eq:ccs-sine-gordon得出。所以
$$ A = \int_{v_1}^{v_2} \int_{u_1}^{u_2} \theta_{uv}\,du\,dv = \int_{v_1}^{v_2} \big( \theta_v(u_2, v) - \theta_v(u_1, v) \big)\,dv , $$
这就是给定的和。每个$\theta$的值都在$(0, \pi)$中，因此有$\theta(u_2, v_2) + \theta(u_1, v_1) < 2\pi$和$\theta(u_1, v_2) + \theta(u_2, v_1) > 0$。所以$A < 2\pi$。
:::

::: lean prop:ccs-net-area
:::

这个界与$R$的大小无关。网中一个大的正方形面积小于$2\pi$，而双曲平面上半径为$r$的圆盘面积为$2\pi(\cosh r - 1)$（由@eq:ccs-polar-metric）。@fig:ccs-net-area比较了这两者。希尔伯特的证明由此得到矛盾。

::: figure fig:ccs-net-area {fig=g3-ccs-net-area width=0.8}
扭结$\pi - 8\arctan e^{-L} + 4\arctan e^{-2L}$的网中正方形$[-L, 0]^2$的面积始终小于$\pi$，也小于@prop:ccs-net-area中的界$2\pi$。半径为$r$的双曲圆盘面积$2\pi(\cosh r - 1)$在$r = \operatorname{arcosh} 2 \approx 1.32$处超过$2\pi$。
:::

## 定理

证明还需要一个事实，我们把它陈述出来。它说：空间中具有$K = -1$的完备平面的渐近曲线构成一张全局坐标图。

::: lemma lem:ccs-global-net (全局渐近网)
设$S'$是平面$\mathbb{R}^2$，带有一个曲率为$-1$的完备度量；设$\boldsymbol{\psi} \colon S' \to \mathbb{R}^3$光滑，且在每一点附近到其像是局部等距映射。那么存在一个微分同胚$\mathbf{x} \colon \mathbb{R}^2 \to S'$，使得$\boldsymbol{\psi} \circ \mathbf{x}$的系数满足@eq:ccs-chebyshev-metric和$e = g = 0$。
:::

证明的思路是：从一个点出发，沿一条渐近曲线走长度$u$，再沿另一条渐近曲线走长度$v$。切比雪夫性质和完备性使它成为$\mathbb{R}^2$上一个定义明确的局部微分同胚，而覆盖论证表明它是一一的[@docarmo2016，第5-11节]。

::: theorem thm:ccs-hilbert (希尔伯特)
在$\mathbb{R}^3$中，不存在具有常曲率$K = -1$的完备正则曲面。
:::

::: proof
假设$S$是这样的一个曲面，且设$p \in S$。

*第一步.* 由@thm:ccs-hadamard，$\exp_p \colon T_pS \to S$是局部微分同胚。给切平面$T_pS$赋予第一基本形式$\langle \mathbf{a}, \mathbf{b} \rangle_q = \langle d(\exp_p)_q\mathbf{a}, d(\exp_p)_q\mathbf{b} \rangle$，并把这个抽象曲面记作$S'$。那么$\exp_p$是$S'$到$S$的局部等距映射，所以由绝妙定理，$S'$具有$K = -1$。过$\mathbf{0}$的直线$t \mapsto t\mathbf{w}$映射为$S$的测地线，因此它们也是$S'$的测地线，对所有$t$都有定义。由@thm:ccs-hopf-rinow第3部分，$S'$是完备的。

*第二步.* $S'$在$\mathbf{0}$处的指数映射是平面的恒等映射，所以$T_pS$上的极坐标，对所有$\rho > 0$，都是$S'$的测地极坐标。由@eq:ccs-polar-metric，$\sqrt{G} = \sinh\rho$，而圆盘$\rho < r$的面积为
$$ \int_0^{2\pi} \int_0^r \sinh\rho\,d\rho\,d\theta = 2\pi(\cosh r - 1) . $$
当$r > \operatorname{arcosh} 2$时，这大于$2\pi$。

*第三步.* 映射$\boldsymbol{\psi} = \exp_p \colon S' \to S \subseteq \mathbb{R}^3$满足@lem:ccs-global-net的假设。因此存在微分同胚$\mathbf{x} \colon \mathbb{R}^2 \to S'$，其角$\theta$在整个$\mathbb{R}^2$上满足@eq:ccs-sine-gordon，并且$0 < \theta < \pi$。

*第四步.* 设$r > \operatorname{arcosh} 2$。闭圆盘$\rho \le r$是紧的，所以它在$\mathbf{x}$下的原像是紧的，且包含于某个正方形$R = [-n, n]^2$中。那么$\mathbf{x}(R)$的面积大于$2\pi$，这与@prop:ccs-net-area矛盾。
:::

证明只在第3步用到映射$\boldsymbol{\psi}$时用到$S$。所以，把一个映射从整个双曲平面映入$\mathbb{R}^3$并保持第一基本形式是不可能的，只要这个映射足够光滑，使得曲率有定义。空间中每个具有$K = -1$的曲面都是不完备的，伪球面以及@fig:ccs-sine-gordon中的曲面展示了它在哪里失效。网的角在一条曲线上达到$0$或$\pi$，曲面在那里就出现了边缘。

## 计算机绘制的曲面

由@thm:ccs-sine-gordon的逆命题，@eq:ccs-sine-gordon的一个解给出一个具有$K = -1$的曲面。方程通过$\theta$在两条边上的值$\theta(u, v_0)$和$\theta(u_0, v)$，确定它在矩形上的值，这是一个古尔萨问题。步长为$h$的网格能从每个小格的三个角求出第四个角，从而补全该小格。

::: algorithm alg:ccs-goursat (格点上的正弦-戈登方程)
给$0 \le i, j \le n$代入值$a_i = \theta(u_0 + ih, v_0)$和$b_j = \theta(u_0, v_0 + jh)$，并结合$a_0 = b_0$。

1. 放$\theta_{i0} = a_i$和$\theta_{0j} = b_j$。
2. 对于$i$和$j$由$0$到$n - 1$得出的部分，求$\theta_{i+1, j+1}$由$\theta_{i+1, j+1} = \theta_{i+1, j} + \theta_{i, j+1} - \theta_{ij} + h^2\sin m$得到，其中$m$是四个角的平均值。通过三步固定点迭代法求解。
3. 返回网格 $\theta_{ij}$。
:::

::: lean alg:ccs-goursat
:::

左边减去右边，除以$h^2$，是$\theta_{uv} - \sin\theta$在单元中心处的差商，因此该格式的误差阶为$h^2$。

```go file=examples/G3/sinegordon/sinegordon.go region=goursat
// Goursat solves theta_uv = sin theta on the grid of (n+1) x (n+1) points (u0 + i h, v0 + j h), from the
// values a[i] = theta(u0 + i h, v0) and b[j] = theta(u0, v0 + j h), with a[0] = b[0]. Each cell is closed by
// t = theta(i+1, j) + theta(i, j+1) - theta(i, j) + h^2 sin m, where m is the mean of the four corners of the
// cell; three fixed-point steps solve this for the new corner t. The error is of order h^2.
func Goursat(a, b []float64, h float64) [][]float64 {
    n := len(a) - 1
    th := make([][]float64, n+1)
    for i := range th {
        th[i] = make([]float64, n+1)
        th[i][0] = a[i]
    }
    for j := 0; j <= n; j++ {
        th[0][j] = b[j]
    }
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            base := th[i+1][j] + th[i][j+1] - th[i][j]
            t := base
            for k := 0; k < 3; k++ {
                m := (th[i][j] + th[i+1][j] + th[i][j+1] + t) / 4
                t = base + h*h*math.Sin(m)
            }
            th[i+1][j+1] = t
        }
    }
    return th
}
```

这个曲面由网格上的框架$\mathbf{x}_u$、$\mathbf{x}_v$、$\mathbf{N}$生成。利用@eq:ccs-chebyshev-metric、$e = g = 0$和$f = \sin\theta$，克里斯托费尔符号为$\Gamma^1_{11} = \theta_u\cot\theta$、$\Gamma^2_{11} = -\theta_u/\sin\theta$、$\Gamma^1_{22} = -\theta_v/\sin\theta$、$\Gamma^2_{22} = \theta_v\cot\theta$和$\Gamma^1_{12} = \Gamma^2_{12} = 0$。高斯方程和魏因加滕方程变为
$$ \mathbf{x}_{uu} = \theta_u\Big( \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} \Big) , \quad \mathbf{x}_{uv} = \sin\theta\,\mathbf{N} , \quad \mathbf{N}_u = \cot\theta\,\mathbf{x}_u - \frac{\mathbf{x}_v}{\sin\theta} , $$ {#eq:ccs-frame}
同样的情况也适用于$u$和$v$，以及$\mathbf{x}_u$和$\mathbf{x}_v$互换的情形。

::: algorithm alg:ccs-surface (正弦–戈登方程的解对应的曲面)
输入：网格$\theta_{ij}$，步长为$h$，且$0 < \theta_{ij} < \pi$。

1. 在角点处，从$\mathbf{x} = \mathbf{0}$、$\mathbf{x}_u = \mathbf{e}_1$、$\mathbf{x}_v = (\cos\theta_{00}, \sin\theta_{00}, 0)$和$\mathbf{N} = \mathbf{e}_3$开始。
2. 沿第一行用@eq:ccs-frame和中点法积分标架，每步中点的$\theta$和$\theta_u$取自网格。
3. 从第一行的每个点出发，用同样的方法沿列向上对$v$积分标架。
4. 返回各点$\mathbf{x}_{ij}$。
:::

::: lean alg:ccs-surface
:::

```go file=examples/G3/sinegordon/sinegordon.go region=surface
// Surface builds the points x(u0 + i h, v0 + j h) of a surface whose coordinate curves are asymptotic curves
// parametrized by arc length at the angle th[i][j], with 0 < th < pi. It starts from the frame x = 0,
// x_u = e1, x_v = (cos t, sin t, 0), N = e3 at the corner, integrates the frame along the first row in u and
// then up each column in v, by the midpoint method with the angle and its derivative at the middle of each
// step taken from the grid.
func Surface(th [][]float64, h float64) [][]Vec {
    n := len(th) - 1
    t0 := th[0][0]
    start := frame{Vec{}, Vec{1, 0, 0}, Vec{math.Cos(t0), math.Sin(t0), 0}, Vec{0, 0, 1}}
    x := make([][]Vec, n+1)
    row := make([]frame, n+1)
    row[0] = start
    for i := 0; i < n; i++ {
        tm, tu := (th[i][0]+th[i+1][0])/2, (th[i+1][0]-th[i][0])/h
        half := row[i].add(alongU(row[i], th[i][0], tu), h/2)
        row[i+1] = row[i].add(alongU(half, tm, tu), h)
    }
    for i := 0; i <= n; i++ {
        x[i] = make([]Vec, n+1)
        f := row[i]
        x[i][0] = f.X
        for j := 0; j < n; j++ {
            tm, tv := (th[i][j]+th[i][j+1])/2, (th[i][j+1]-th[i][j])/h
            half := f.add(alongV(f, th[i][j], tv), h/2)
            f = f.add(alongV(half, tm, tv), h)
            x[i][j+1] = f.X
        }
    }
    return x
}
```

包内的测试在正方形$[-2.2, -0.2]^2$上以$n = 200$运行这两种算法，初值取扭结的值。$\theta$相对于扭结的最大误差为$3.7 \cdot 10^{-5}$。在算出的曲面上，中心差分给出$\lvert K + 1 \rvert \le 3.9 \cdot 10^{-4}$、$\lvert E - 1 \rvert$和$\lvert G - 1 \rvert$至多为$1.4 \cdot 10^{-4}$，且$\lvert F - \cos\theta \rvert \le 1.2 \cdot 10^{-4}$。沿每条线$u + v = \text{const}$相邻点之间的弦长一致到$2 \cdot 10^{-7}$，因此这些线是绕某一轴的圆，就像伪球面那样。@fig:ccs-sine-gordon展示了解、该曲面以及昆面，昆面来自一个有两个扭结的解。

::: figure fig:ccs-sine-gordon {fig=g3-ccs-sine-gordon width=1.0}
左：直线$v = 0$上的扭结$\theta = 4\arctan e^{u + v}$。中：@alg:ccs-surface在$[-2.2, -0.2]^2$上由它构造的曲面，即伪球面的一部分，带有渐近网。右：昆面，一个$K = -1$的曲面，来自一个有两个扭结的解。
:::

::: check chk:ccs-hilbert
1. @thm:ccs-hopf-rinow中的哪个条件对除去原点的平面不成立？
2. 为什么如@thm:ccs-chebyshev中那样的坐标图中的角$\theta$不能为常数？
3. 在@thm:ccs-hilbert的证明的第4步中，为什么圆盘的原像位于某个正方形$[-n, n]^2$内？
:::
