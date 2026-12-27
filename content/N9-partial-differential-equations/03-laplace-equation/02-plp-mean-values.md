---
title: 平均值
---

## $\mathbb{R}^n$中的散度定理

设$V$是$\mathbb{R}^n$中的有界开集，其边界光滑，$\nu$为其外法向单位向量。设$F$是定义在包含闭集$\bar V$的开集上的$C^1$类向量场。则
$$ \int_V \operatorname{div} F \, dx = \int_{\partial V} F \cdot \nu \, dS . $$ {#eq:plp-divergence}
这里$dS$是边界的表面测度，其维数为$n - 1$。这就是散度定理。N2 对$\mathbb{R}^3$中的立体在@thm:gauss-general中陈述了该定理，并说明它在$\mathbb{R}^n$中成立。我们采用一般形式，不予证明。本书从此开始使用该定理，但本章的证明只把它用于球。取$F = \nabla u$时，有$\operatorname{div} F = \Delta u$和$F \cdot \nu = \partial_\nu u$，后者是沿法向方向的导数。

在球面$\partial B(x, r)$上，测度$dS$等于单位球面$S^{n-1}$的测度$\sigma$的$r^{n-1}$倍（@def:cvar-surface-measure）。对于连续函数$f$，
$$ \int_{\partial B(x, r)} f \, dS = r^{n-1} \int_{S^{n-1}} f(x + r\xi) \, d\sigma(\xi) . $$ {#eq:plp-sphere-scaling}
取$f = 1$，面积是$n \omega_n r^{n-1}$。

## 球面上的平均值

::: definition def:plp-spherical-mean (球面平均)
设$u$在球面$\partial B(x, r)$上连续，且满足$r > 0$。$u$在其上的**球面平均值**为
$$ M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} u(x + r\xi) \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} u \, dS . $$ {#eq:plp-spherical-mean}
若$u$在$x$处有定义，则设$M_u(x, 0) = u(x)$。
:::

::: lean def:plp-spherical-mean
:::

若$u$在$\bar B(x, R)$上连续，则$M_u(x, r)$是$r \in [0, R]$的连续函数。事实上，$u$在这个紧致球上一致连续。因此，当$r$的变化小于某个$\delta$时，$u(x + r\xi)$对所有$\xi$的变化都小于$\varepsilon$。

::: lemma lem:plp-mean-derivative (均值的导数) {lean="none: Mathlib has no derivative of the spherical mean in the radius and no Gauss divergence theorem on a ball"}
设$u$在包含$\bar B(x, R)$的开集上属于类$C^2$。对于$0 < r < R$，
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n r^{n-1}} \int_{B(x, r)} \Delta u \, dy . $$ {#eq:plp-mean-derivative}
:::

::: proof
$u(x + r\xi)$对$r$的导数是$\nabla u(x + r\xi) \cdot \xi$。它在紧集$[0, R] \times S^{n-1}$上连续，所以有常数界住它。测度$\sigma$是有限的。因此@thm:mct-parameter-derivative允许在积分号下求导，且
$$ \frac{\partial}{\partial r} M_u(x, r) = \frac{1}{n \omega_n} \int_{S^{n-1}} \nabla u(x + r\xi) \cdot \xi \, d\sigma(\xi) = \frac{1}{n \omega_n r^{n-1}} \int_{\partial B(x, r)} \nabla u \cdot \nu \, dS , $$
因为$\nu = \xi$在点$x + r\xi$。散度定理@eq:plp-divergence用于球，再取$F = \nabla u$，即得结论。
:::

::: theorem thm:plp-mean-value (平均值性质) {lean="none: this library has only the circle mean in the plane, not the case of `ℝⁿ` or the converse"}
设$u$在开集$U \subseteq \mathbb{R}^n$上属于类$C^2$。

1. 若$u$在$U$上是调和的，则对每个闭球$\bar B(x, r) \subseteq U$
$$ u(x) = M_u(x, r) = \frac{1}{\omega_n r^n} \int_{B(x, r)} u \, dy . $$ {#eq:plp-mean-value}
2. 若对每个闭球$\bar B(x, r) \subseteq U$有$u(x) = M_u(x, r)$，则$u$在$U$上是调和的。

若$u$在$\bar B(x, r)$上连续，在$B(x, r)$上调和，则公式@eq:plp-mean-value也成立。
:::

::: proof
*第1部分。* 闭球是紧的，所以有更大的球$\bar B(x, R)$满足$R > r$，且它包含于$U$。由@lem:plp-mean-derivative，$s \mapsto M_u(x, s)$的导数在$(0, R)$上为$0$。因此平均值在那里是常数。当$s \to 0$时，它趋于$u(x)$，所以$M_u(x, s) = u(x)$对$0 < s < R$成立。对于闭球，以$x$为中心的极坐标（@thm:cvar-polar）给出
$$ \int_{B(x, r)} u \, dy = \int_0^r n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) \int_0^r n \omega_n s^{n-1} \, ds = \omega_n r^n u(x) . $$ {#eq:plp-ball-from-spheres}

*最后一个结论。* 对$0 < s < r$，在开集$B(x, r)$中应用第1部分，得到$M_u(x, s) = u(x)$。令$s \to r$。平均值作为$s \in [0, r]$的函数连续，所以$M_u(x, r) = u(x)$。于是和前面一样，@eq:plp-ball-from-spheres成立。

*第2部分。* 假设对某个$x \in U$有$\Delta u(x) > 0$。由连续性，在某球$B(x, R)$上有$\Delta u > 0$，其中$\bar B(x, R) \subseteq U$。由@lem:plp-mean-derivative，平均值$M_u(x, r)$在$0 < r < R$上严格递增。但由假设，它恒为$u(x)$。这是矛盾。若$\Delta u(x) < 0$，就用$-u$。
:::

在平面中，第一个公式是@thm:harm-mean-value。@fig:plp-mean-value展示了一个例子。

::: figure fig:plp-mean-value {fig=n9-plp-mean-value width=0.95}
调和函数 $u = e^x \cos y$。（a）等值线，以及以 $(0.3, 0.4)$ 为圆心、$1$ 为半径的圆。（b）沿该圆上$u$ 的值随角度的变化情况，其平均值是圆心处的值$1.2433$。
:::

函数$|x|^2$不是调和的，它在$\partial B(x, r)$上的平均值为$|x|^2 + r^2$。差值$r^2$与@lem:plp-mean-derivative相符，因为$\Delta |x|^2 = 2n$，且$\int_0^r \frac{2n \omega_n s^n}{n \omega_n s^{n-1}} \, ds = r^2$。

::: example ex:plp-shell (牛顿壳层定理)
设$a \in \mathbb{R}^3$，$a \ne 0$，且$u(x) = \frac{1}{|x - a|}$。$u$在球面$|x| = r$上的平均值是多少？由@prop:plp-radial，$u$在点$a$外是调和的。对$r < |a|$，球不包含$a$，所以平均值是$u(0) = \frac{1}{|a|}$。

对$r > |a|$，内部有一个奇点，我们来计算。旋转坐标轴，使$a$在第三轴上。对$x = r\xi$，令$t = \xi_3$，于是$|x - a|^2 = r^2 + |a|^2 - 2r|a|t$。在球坐标系（@thm:spherical-integral）中，$t = \cos \theta$，而一个依赖于$t$的函数的平均值为$\frac12 \int_{-1}^1 \dots \, dt$。所以
$$ M_u(0, r) = \frac12 \int_{-1}^1 \frac{dt}{\sqrt{r^2 + |a|^2 - 2r|a|t}} = \frac{(r + |a|) - \big| r - |a| \big|}{2r|a|} = \frac{1}{\max(r, |a|)} . $$ {#eq:plp-newton}
该积分对$r = |a|$也收敛，且公式成立。

平均值对两种角色是对称的。所以@eq:plp-newton也是：半径为$r$、总质量为$1$的均匀壳在点$a$处的势。在壳外，它如同一团集中在中心的质量。在壳内，势是常数，所以壳不产生力（@fig:plp-shell）。牛顿用几何方法证明了这一点[@newton1687]。
:::

::: figure fig:plp-shell {fig=n9-plp-shell width=0.7}
$1/|x - a|$在$|x| = r$球面上关于$\mathbb{R}^3$的平均值，对于$a = (0, 0.6, 0.8)$，因此得到$|a| = 1$。之后对$r \le 1$和$1/r$而言，它是$1$。这些点表示@alg:plp-means的乘积法则所计算的结果。
:::

## 连续函数的逆命题

定理第2部分假设$u$有二阶导数。现在去掉这个假设。

::: theorem thm:plp-converse (平均值性质的逆) {lean="none: Mathlib has no converse of the mean value property in R^n"}
设$u$在$U$上连续，且对每个闭球$\bar B(x, r) \subseteq U$有$u(x) = M_u(x, r)$。则$u$在$U$上有任意阶连续导数，且$u$是调和函数。
:::

::: proof
该方案有三个步骤。用径向平滑算子平滑 $u$。证明这不会改变 $u$。然后使用 @thm:plp-mean-value的第二部分。

*第 1 步。* 设$\varphi$是$\mathbb{R}^n$上的磨光函数，且只依赖于$|x|$，例如@def:lsp-mollifier之后的标准例子。记$\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x/\varepsilon) = \psi_\varepsilon(|x|)$。当$|x| \ge \varepsilon$时它为零。设$x_0 \in U$，并选取$\varepsilon > 0$使$\bar B(x_0, 3\varepsilon) \subseteq U$。在$\bar B(x_0, 3\varepsilon)$上令$g = u$，在其他处令$g = 0$。于是$g$在$\mathbb{R}^n$上可积。因此，如@sec:lsp-convolution中@prop:lsp-mollify之后的正文所示，$g * \varphi_\varepsilon$具有各阶连续导数。

*第2步。* 设$|x - x_0| < \varepsilon$。则$\bar B(x, \varepsilon) \subseteq \bar B(x_0, 3\varepsilon)$。以$x$为中心用极坐标，再由假设得
$$ (g * \varphi_\varepsilon)(x) = \int_{B(x, \varepsilon)} u(y) \varphi_\varepsilon(x - y) \, dy = \int_0^\varepsilon \psi_\varepsilon(s) \, n \omega_n s^{n-1} M_u(x, s) \, ds = u(x) . $$ {#eq:plp-mollified}
最后一步用到$M_u(x, s) = u(x)$，以及$\int_0^\varepsilon \psi_\varepsilon(s) n \omega_n s^{n-1} \, ds = \int \varphi_\varepsilon = 1$。

*第3步。* 所以$u = g * \varphi_\varepsilon$在$B(x_0, \varepsilon)$上成立，且$u$在那里有任意阶连续导数。点$x_0$是任意的。特别地，$u$属于$C^2$类，而@thm:plp-mean-value的第2部分表明$u$是调和的。
:::

::: corollary cor:plp-smooth (调和函数是光滑的) {lean="none: this library has only the case of the plane, not that of `ℝⁿ`"}
在 $U$ 上的调和函数在 $U$ 上具有所有阶的连续导数，且每个偏导数仍然是调和的。
:::

::: proof
根据@thm:plp-mean-value的第一部分，调和函数满足@thm:plp-converse的条件。偏导数可交换（@thm:schwarz），所以$\Delta (D^\alpha u) = D^\alpha (\Delta u) = 0$。
:::

对波动方程，这是不对的：$u(x, t) = F(x - ct)$并不比$F$更光滑。

## 计算机上的平均值

在$\mathbb{R}^3$中，球面平均是对高度$t = \xi_3$和绕轴角度$\phi$的积分。

::: algorithm alg:plp-means (用乘积法则计算球面平均)
输入：函数$u$、中心$c \in \mathbb{R}^3$、半径$r$和数$m \ge 1$。输出：$M_u(c, r)$的近似值。

1. 计算在$[-1, 1]$上、具有$\sum w_i = 2$的高斯-勒让德求积公式中的$m$个节点$t_i$和权重$w_i$。
2. 对每个$t_i$，把$u$在$2m$个点处的值相加，这些点的高度为$t_i$，角度为$\phi_j = \pi j/m$，$0 \le j < 2m$。
3. 每个和乘以$w_i$，相加，再除以$4m$。
:::

```go file=examples/N9/laplace/laplace.go region=mean
// Mean returns the mean of u over the sphere with center c and radius r,
// by a product rule with m heights and 2m angles.
func Mean(u func(Point) float64, c Point, r float64, m int) float64 {
    heights, weights := gauss(m)
    sum := 0.0
    for i, t := range heights {
        s := math.Sqrt(1 - t*t)
        for j := range 2 * m {
            a := math.Pi * float64(j) / float64(m)
            x := Point{c[0] + r*s*math.Cos(a), c[1] + r*s*math.Sin(a), c[2] + r*t}
            sum += weights[i] * u(x)
        }
    }
    return sum / float64(4*m) // the weights have the sum 2
}
```

除舍入误差外，该公式对次数不超过$2m - 1$的多项式精确。在$2m$个等角上的和，对$i + j < 2m$时精确积分$\cos^i \phi \sin^j \phi$。若$i$或$j$为奇数，和为$0$。否则剩下一个关于$t$、次数不超过$2m - 1$的多项式，$m$个节点的高斯公式对它精确。测试程序用$m = 5$计算了次数不超过$7$的$20$个调和多项式的平均值。它们与中心处的值之差小于$10^{-12}$。

对于$u = 1/|x - a|$，$a = (0, 0.6, 0.8)$，所以$|a| = 1$。当$m = 8$时，程序在$r = \frac12$处给出$1.0000008$，在$r = 2$处给出$0.5000004$。由@eq:plp-newton，精确的平均值是$1$和$\frac12$。

::: check chk:plp-mean-values
1. 不用积分，求$x_1^2$在$\mathbb{R}^n$中球面$|x| = r$上的平均值。由此得到$3x_1^2 - x_2$的平均值是多少？
2. 设$u$在$\mathbb{R}^2 \setminus \{0\}$上调和。$u(x) = M_u(x, r)$对$r > |x|$是否一定成立？
3. @thm:plp-converse的证明中，哪里用到了光滑化函数是径向的？
:::
