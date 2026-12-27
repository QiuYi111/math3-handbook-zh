---
title: 稳定与不稳定流形
---

哈特曼-格罗布曼定理指出，其解趋于双曲平衡点的点构成$E^s$的一个拓扑副本。本节进一步证明：这些点构成一个光滑曲面，即在$E^s$上的一条光滑函数的图像，并且在平衡点处与$E^s$相切。这些稳定流形和不稳定流形组织相图。在竞争模型的例子中，它们分隔两种结果，且可以用第一章的龙格-库塔方法计算。

## 稳定集合

::: definition def:lzn-stable-set (稳定集与不稳定集)
设 $\mathbf{p}$ 是 @eq:lzn-system 的平衡点。$\mathbf{p}$ 的**稳定集**是所有满足以下条件的点 $\boldsymbol{\xi} \in W$ 的集合 $W^s(\mathbf{p})$：其解对所有 $t \ge 0$ 存在，且当 $t \to \infty$ 时满足 $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$。**不稳定集** $W^u(\mathbf{p})$ 的定义相同，只是把 $t \le 0$ 换成 $t \to -\infty$。对于 $\mathbf{p}$ 的一个邻域 $U$，局部稳定集 $W^s_U(\mathbf{p})$ 是所有满足以下条件的点 $\boldsymbol{\xi} \in U$ 的集合：对所有 $t \ge 0$ 都有 $\varphi_t(\boldsymbol{\xi}) \in U$。
:::

::: lean def:lzn-stable-set
:::

两个集合都是不变的：如果$\boldsymbol{\xi}$属于集合，那么它的整个轨道都包含在集合中。对于具有双曲矩阵$A$的线性系统$\mathbf{y}' = A\mathbf{y}$，$\mathbf{0}$的稳定集是$E^s$，不稳定集是$E^u$。对于汇点，$W^s(\mathbf{p})$是吸引域，由@thm:lzn-attracting可知它是开集。对于鞍点，它很细。对于@eq:lzn-quadratic-saddle，它是抛物线$y = -x^2/3$，不稳定集是$y$轴。

::: theorem thm:lzn-stable-manifold (稳定流形定理)
设$\mathbf{f}$在开集$W \subseteq \mathbb{R}^n$上属于$C^k$类，$k \ge 1$，并设$\mathbf{p}$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的双曲平衡点，其稳定子空间和不稳定子空间分别为$A = D\mathbf{f}(\mathbf{p})$的$E^s$和$E^u$。存在$\mathbf{p}$的邻域$U$，$E^s$中$\mathbf{0}$的邻域$B$，以及$C^k$类映射$\boldsymbol{\psi} \colon B \to E^u$，满足$\boldsymbol{\psi}(\mathbf{0}) = \mathbf{0}$和$D\boldsymbol{\psi}(\mathbf{0}) = 0$，使得
$$ W^s_U(\mathbf{p}) = \{ \mathbf{p} + \mathbf{u} + \boldsymbol{\psi}(\mathbf{u}) : \mathbf{u} \in B \} . $$
所有从该集合出发的解都以指数速度趋于$\mathbf{p}$，并且$W^s(\mathbf{p})$是集合$\varphi_{-t}\big(W^s_U(\mathbf{p})\big)$的并集，其中$t \ge 0$。对于$W^u_U(\mathbf{p})$也同样成立，此时映射是从$\mathbf{0}$在$E^u$中的邻域到$E^s$。
:::

集合$W^s_U(\mathbf{p})$是$\mathbf{p}$的**局部稳定流形**，而$W^s(\mathbf{p})$是它的**稳定流形**。同样，$W^u(\mathbf{p})$是它的**不稳定流形**。局部稳定流形是$E^s$上的图像，其维数与$E^s$相同，并且在$\mathbf{p}$处与$E^s$相切，因为$D\boldsymbol{\psi}(\mathbf{0}) = 0$。整体稳定流形可以在相空间中折叠和缠绕，如图所示@fig:lzn-stable-manifold。定理的最后一句成立，是因为趋于$\mathbf{p}$的解会进入$U$，并从某一时刻起一直留在其中。

## 平面鞍点

我们对平面中的鞍点证明该定理，所用坐标中线性部分为对角矩阵，非线性部分具有较小的全局利普希茨常数。一般情形遵循相同思路，用$E^s$和$E^u$代替两条坐标轴，用@lem:lzn-adapted的适配范数代替绝对值[@teschl2012，第9.2节]。在平面中，我们对$\mathbf{z} = (x, y)$使用最大范数$|\mathbf{z}| = \max(|x|, |y|)$。

::: proposition prop:lzn-planar-saddle (平面鞍点的稳定流形)
设 $\lambda, \mu > 0$，并考虑
$$ x' = -\lambda x + g(x, y) , \qquad y' = \mu y + h(x, y) , $$ {#eq:lzn-planar-saddle}
其中$g$和$h$在$\mathbf{0}$处为零，并且对所有$\mathbf{z}, \mathbf{w} \in \mathbb{R}^2$满足$|g(\mathbf{z}) - g(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$和$|h(\mathbf{z}) - h(\mathbf{w})| \le L |\mathbf{z} - \mathbf{w}|$，其中$4L \le \min(\lambda, \mu)$。则存在函数$\psi \colon \mathbb{R} \to \mathbb{R}$，满足$\psi(0) = 0$和$|\psi(\xi) - \psi(\eta)| \le \frac13 |\xi - \eta|$，使得：

1. 经过$(\xi, \zeta)$的解在$t \ge 0$上有界，当且仅当$\zeta = \psi(\xi)$。
2. 这些解对所有$t \ge 0$满足$|\mathbf{z}(t)| \le 2 |\xi| e^{-\lambda t / 2}$。
3. 如果$h$在$Dh(\mathbf{0}) = 0$下属于$C^1$类，则$\psi$在$0$处可微，且$\psi'(0) = 0$。

所以$\mathbf{0}$的稳定集是$\psi$的图像。
:::

::: proof
@eq:lzn-planar-saddle的右端是全局利普希茨的，所以它至多线性增长，并且由@prop:exu-linear-growth可知所有解对所有$t$都存在。设$X$是从$\mathbf{z} \colon [0, \infty) \to \mathbb{R}^2$到ℝ²的有界连续映射空间，范数为$\lVert \mathbf{z} \rVert = \sup_{t \ge 0} |\mathbf{z}(t)|$。它是完备的：由@thm:cmpl-bounded-functions可知，有界函数构成完备空间，并且连续函数的一致极限仍是连续的。

*有界解是不动点。* 设$\mathbf{z} = (x, y)$是$t \ge 0$上有界的解，满足$x(0) = \xi$，并记$g(s)$和$h(s)$分别为$g(\mathbf{z}(s))$和$h(\mathbf{z}(s))$。它们有界，因为$|h(\mathbf{z})| \le L|\mathbf{z}|$。由变易常数法（@thm:lsys-variation-constants）可得
$$ x(t) = e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(s) \, ds , \qquad y(t) = e^{\mu t} \Big( y(0) + \int_0^t e^{-\mu s} h(s) \, ds \Big) . $$
积分$\int_0^\infty e^{-\mu s} h(s) \, ds$收敛。由于$y$有界且$e^{\mu t} \to \infty$，括号趋于$0$，所以$y(0) = -\int_0^\infty e^{-\mu s} h(s) \, ds$。
$$ y(t) = -\int_t^\infty e^{-\mu(s - t)} h(s) \, ds . $$
所以$\mathbf{z}$是作用于$X$上的算子$T_\xi$的一个不动点。
$$ T_\xi(\mathbf{z})(t) = \Big( e^{-\lambda t} \xi + \int_0^t e^{-\lambda(t - s)} g(\mathbf{z}(s)) \, ds , \; -\int_t^\infty e^{-\mu(s - t)} h(\mathbf{z}(s)) \, ds \Big) . $$ {#eq:lzn-saddle-operator}
反之，$T_\xi$的不动点是可微的，满足@eq:lzn-planar-saddle，因为对两个积分进行求导可以证明，且它是有界的，因为它位于$X$中。

*$T_\xi$是压缩映射。* 对于$\mathbf{z} \in X$，$T_\xi(\mathbf{z})$的两个分量连续，且分别以$|\xi| + \frac{L}{\lambda} \lVert \mathbf{z} \rVert$和$\frac{L}{\mu} \lVert \mathbf{z} \rVert$为界，所以$T_\xi$将$X$映射到$X$。对于$\mathbf{z}, \mathbf{w} \in X$，
$$ \Big| \int_0^t e^{-\lambda(t - s)} \big( g(\mathbf{z}(s)) - g(\mathbf{w}(s)) \big) ds \Big| \le L \lVert \mathbf{z} - \mathbf{w} \rVert \int_0^t e^{-\lambda(t - s)} ds \le \frac{L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert , $$
并且同样地，第二个分量至多相差$\frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert$。所以$\lVert T_\xi(\mathbf{z}) - T_\xi(\mathbf{w}) \rVert \le \frac14 \lVert \mathbf{z} - \mathbf{w} \rVert$。由@thm:cmap-banach可知，$T_\xi$恰好有一个不动点$\mathbf{z}_\xi$。因此，满足$x(0) = \xi$的有界解恰好有一个，它从$(\xi, \psi(\xi))$开始，
$$ \psi(\xi) = -\int_0^\infty e^{-\mu s} h(\mathbf{z}_\xi(s)) \, ds . $$
这证明了1。由于$T_0(\mathbf{0}) = \mathbf{0}$，$\mathbf{z}_0 = \mathbf{0}$且$\psi(0) = 0$。

*利普希茨界。* 算子$T_\xi$和$T_\eta$只在项$e^{-\lambda t} \xi$上不同，所以
$$ \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \lVert T_\xi(\mathbf{z}_\xi) - T_\xi(\mathbf{z}_\eta) \rVert + \lVert T_\xi(\mathbf{z}_\eta) - T_\eta(\mathbf{z}_\eta) \rVert \le \tfrac14 \lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert + |\xi - \eta| , $$
并且 $\lVert \mathbf{z}_\xi - \mathbf{z}_\eta \rVert \le \frac43 |\xi - \eta|$。然后 $|\psi(\xi) - \psi(\eta)| \le \frac{L}{\mu} \cdot \frac43 |\xi - \eta| \le \frac13 |\xi - \eta|$。

*衰减。* 设$\alpha = \lambda / 2$，设$X_\alpha$是满足$\lVert \mathbf{z} \rVert_\alpha = \sup_{t \ge 0} e^{\alpha t} |\mathbf{z}(t)| < \infty$的连续映射$\mathbf{z}$的空间，带有如@def:cmap-weighted-norm中那样的加权上确界范数，但权重随变量增长。该空间完备，理由与$X$相同，并且$X_\alpha \subseteq X$。对于$\mathbf{z}, \mathbf{w} \in X_\alpha$，
$$ e^{\alpha t} \int_0^t e^{-\lambda(t - s)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_0^t e^{-(\lambda - \alpha)(t - s)} ds \le \frac{2L}{\lambda} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
$$ e^{\alpha t} \int_t^\infty e^{-\mu(s - t)} L |\mathbf{z}(s) - \mathbf{w}(s)| \, ds \le L \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha \int_t^\infty e^{-(\mu + \alpha)(s - t)} ds \le \frac{L}{\mu} \lVert \mathbf{z} - \mathbf{w} \rVert_\alpha , $$
并且$e^{\alpha t} e^{-\lambda t} |\xi| \le |\xi|$。所以$T_\xi$将$X_\alpha$映射到自身，并且在该空间上是压缩映射，压缩常数为$\frac12$。它在$X_\alpha$中的不动点也是$X$中的不动点，所以它就是$\mathbf{z}_\xi$。由$\lVert \mathbf{z}_\xi \rVert_\alpha \le |\xi| + \frac12 \lVert \mathbf{z}_\xi \rVert_\alpha$得到$\lVert \mathbf{z}_\xi \rVert_\alpha \le 2|\xi|$，这就是2。

*相切。* 设$\eta(r)$是$Dh(\mathbf{w})$在$|\mathbf{w}| \le r$下的最大范数。则当$r \to 0$时$\eta(r) \to 0$，并且由中值不等式，当$|\mathbf{w}| \le r$时$|h(\mathbf{w})| \le \eta(r) |\mathbf{w}|$。由2，对所有$s \ge 0$都有$|\mathbf{z}_\xi(s)| \le 2|\xi|$，所以
$$ |\psi(\xi)| \le \int_0^\infty e^{-\mu s} \eta(2|\xi|) \, 2|\xi| \, ds = \frac{2 \eta(2|\xi|)}{\mu} |\xi| , $$
这就是$o(|\xi|)$。这是3。
:::

对于平面鞍点处@thm:lzn-stable-manifold的局部结论，在特征向量的坐标中写出$\mathbf{p}$附近的系统。它具有形式@eq:lzn-planar-saddle，其中$g$和$h$属于$C^1$类。它们在$\mathbf{0}$处的导数为零，因此$g$和$h$在小正方形$|\mathbf{z}| \le r$上的利普希茨常数很小。将$g$替换为$g \circ \boldsymbol{\pi}$，将$h$替换为$h \circ \boldsymbol{\pi}$。这里$\boldsymbol{\pi}$是到正方形上的径向投影：当$|\mathbf{z}| \le r$时$\boldsymbol{\pi}(\mathbf{z}) = \mathbf{z}$，否则$\boldsymbol{\pi}(\mathbf{z}) = r\mathbf{z}/|\mathbf{z}|$。该投影的利普希茨常数为$2$，因此当$r$很小时，新系统满足命题的假设，并且在正方形上与原系统一致。一个在开正方形内停留$t \ge 0$的解是新系统的有界解，因此它从$\psi$的图像上出发。反之，由 2，一个从图像上$|\xi| < r/2$处出发的解将留在正方形内，并趋近于$\mathbf{0}$。

## 稳定流形作为极限

证明中的收缩过程可以画出来。从直线$E^s$开始，这是对$W^s$的第一个猜测，然后沿流向后移动它。在时间$t$之后到达$E^s$的点接近稳定流形，因为在$\mathbf{p}$附近$E^s$接近该流形，而且反向流将点拉向$W^s$、推离$W^u$。所以在$\mathbf{p}$附近，当$t \to \infty$时曲线$\varphi_{-t}(E^s)$趋近于$W^s$。对于@eq:lzn-quadratic-saddle，@sec:lzn-hartman-grobman的解公式给出了它们的显式表达式：$x$轴上的点就是具有$\varphi_t(x, y)$的点
$$ y = -\frac{x^2}{3} \big( 1 - e^{-3t} \big) , $$
这些曲线趋近于抛物线$y = -x^2/3$，如@fig:lzn-graph-transform所示。

::: figure fig:lzn-graph-transform {fig=n4-lzn-graph-transform width=0.62}
曲线$\Gamma_k = \varphi_{-kT}(E^s)$对于@eq:lzn-quadratic-saddle，其中$T = 0.3$和$k = 0, \dots, 4$，从$x$轴$\Gamma_0 = E^s$开始。它们趋近于稳定流形$y = -x^2/3$（实线）。
:::

## 计算流形

对于不稳定流形，情形还要简单。对于$E^u$上靠近$\mathbf{p}$的点，它们接近$W^u$，而且正向流将点拉向$W^u$。因此，从$\mathbf{p} + \varepsilon \mathbf{v}$出发的解（其中$\mathbf{v}$是正特征值的单位特征向量，$\varepsilon$很小）会沿着$W^u$的一支走。它的初始误差约为$\varepsilon^2$，这源于相切，并且误差不会增长，因为附近的解趋近于$W^u$。稳定流形是反向系统$\mathbf{x}' = -\mathbf{f}(\mathbf{x})$的不稳定流形，因此在反向时间中使用同样的方法就能得到它。

::: algorithm alg:lzn-unstable-manifold (平面鞍点流形的分支)
1. 输入：场$\mathbf{f}$，鞍点$\mathbf{p}$，一个小的$\varepsilon > 0$，步长$h$，步数$n$，以及半径$r$
2. 用中心差分法计算函数$\mathbf{f}$在点$\mathbf{p}$处的雅可比矩阵$A$，除非$\det A < 0$，否则终止并报错。
3. 计算$A$的特征值$\lambda_s < 0 < \lambda_u$以及单位特征向量$\mathbf{v}_s$和$\mathbf{v}_u$
4. 对每一个$\mathbf{v} = \pm \mathbf{v}_u$（其中$\sigma = 1$），以及$\mathbf{v} = \pm \mathbf{v}_s$（其中$\sigma = -1$）：
5. $\quad$令$\mathbf{z}_0 = \mathbf{p} + \varepsilon \mathbf{v}$
6. $\quad$对$i = 0, \dots, n - 1$：用步长$h$对场$\sigma \mathbf{f}$做一步@alg:foe-rk4，算出$\mathbf{z}_{i+1}$，并在$|\mathbf{z}_{i+1} - \mathbf{p}| > r$时停止该分支
7. $\quad$ 返回 $\mathbf{z}_0, \mathbf{z}_1, \dots$ 作为一条分支
:::

本卷的兰兰包`manifold`包含作为函数`Manifolds`的方法，该方法在第2步和第3步调用`Jacobian`和`Saddle`，在每个分支中调用`Branch`。第5至第7步是这些`Branch`的代码行，其中包含第一章的龙格-库塔步`rk.RK4`。

```go file=examples/N4/manifold/manifold.go region=unstable-manifold
s := 1.0
if backward {
    s = -1
}
field := func(_ float64, z []float64) []float64 {
    u, w := f(z[0], z[1])
    return []float64{s * u, s * w}
}
z := []float64{p[0] + eps*v[0], p[1] + eps*v[1]}
pts := [][2]float64{{z[0], z[1]}}
for i := 0; i < n; i++ {
    z = rk.RK4(field, 0, z, h)
    pts = append(pts, [2]float64{z[0], z[1]})
    if math.Hypot(z[0]-p[0], z[1]-p[1]) > r {
        break
    }
}
return pts
```

包的测试在两个已知答案的系统中检验该方法。对于@eq:lzn-quadratic-saddle，计算出的不稳定分支位于$y$轴上，稳定的分支位于抛物线$y = -x^2/3$上，误差在$10^{-8}$以内。对于$x' = y$，$y' = x - x^3$，函数$H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$沿解是常数，鞍点$\mathbf{0}$的右不稳定分支是曲线$H = 0$。它延伸至$x = \sqrt 2$，再返回鞍点。测试确认了$H = 0$沿该分支，误差在$10^{-9}$以内，最大$x$在$10^{-4}$以内，返回也在$10^{-3}$以内。这种轨道，离开鞍点又返回鞍点，称为同宿轨道。它在系统发生微小变化时会破裂，下一个例子将展示这一点。

加上一点阻尼，它就真的断裂了。@fig:lzn-stable-manifold展示了阻尼杜芬方程鞍点的流形
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:lzn-duffing}
现在 $H' = -\frac14 y^2 \le 0$。不稳定流形的两条分支螺旋进入汇点 $(\pm 1, 0)$。稳定流形的两条分支从远处而来，在它们之间盘旋。它们将平面分为两个汇点的吸引盆地，这两个盆地相互缠绕。

::: figure fig:lzn-stable-manifold {fig=n4-lzn-stable-manifold width=0.7}
方框$[-2, 2] \times [-1.5, 1.5]$中阻尼杜芬方程@eq:lzn-duffing的流形，用@alg:lzn-unstable-manifold计算。鞍点$\mathbf{0}$的稳定流形（实线强调）和不稳定流形（虚线强调）在鞍点处与特征向量直线（浅色虚线）相切。不稳定分支螺旋进入汇点$(\pm 1, 0)$。从方框边缘出发的黑色轨道最终到达一个或另一个汇点，分别位于稳定流形的两侧。
:::

在竞赛例子中，鞍点$(1, 1)$的稳定流形是@fig:lzn-competition中的曲线，它将趋向于$(3, 0)$的轨道与趋向于$(0, 2)$的轨道分隔开。其不稳定流形由两条轨道组成，分别指向两个节点。

::: check chk:lzn-stable-manifold
1. 对于$x' = -x$、$y' = -2y$，原点的稳定集和不稳定集是什么？
2. 对于$x' = -x$、$y' = y + x^2$，哪些解在$t \ge 0$中是有界的？
3. 在@alg:lzn-unstable-manifold中，为什么稳定分支使用向量场$-\mathbf{f}$？
:::
