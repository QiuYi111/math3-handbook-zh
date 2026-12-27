---
title: 流
---

N2 把速度为给定向量场的曲线称为流线（@def:flow-line）。对于不依赖时间的场，本章的定理说明每个点恰好位于一条最大流线上。将空间中每个点沿其流线移动相同的时间，会得到一个将空间映射到自身的变换。本节研究这些变换。

## 自治系统

设$W \subseteq \mathbb{R}^n$为开集，且$\mathbf{f} \colon W \to \mathbb{R}^n$局部利普希茨连续。该系统
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:exu-autonomous}
是自治的，如同第一章所述：右端不依赖于时间 $t$。它是区域$U = \mathbb{R} \times W$上的一个系统，右端在该区域上局部利普希茨。与单个方程一样，时间平移把解变为解：若 $\mathbf{x}$ 在 $J$ 上满足 @eq:exu-autonomous，则 $t \mapsto \mathbf{x}(t + s)$ 在 $J - s$ 上满足它。最大解的平移仍是最大解。因此，满足 $\mathbf{x}(t_0) = \boldsymbol{\xi}$ 的最大解是满足 $\mathbf{x}(0) = \boldsymbol{\xi}$ 的最大解平移 $t_0$ 得到的，所以只需从时间 $0$ 开始。

::: definition def:exu-flow (流)
对$\boldsymbol{\xi} \in W$，设$J(\boldsymbol{\xi})$是方程@eq:exu-autonomous满足$\mathbf{x}(0) = \boldsymbol{\xi}$的解的最大存在区间，并设$\varphi_t(\boldsymbol{\xi})$是该解在时刻$t \in J(\boldsymbol{\xi})$的值。映射$(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$定义在满足$\boldsymbol{\xi} \in W$和$t \in J(\boldsymbol{\xi})$的$\Omega$中的点对(t, ξ)上，它是@eq:exu-autonomous的**流**。映射$\varphi_t$称为时间$t$映射。
:::

::: lean def:exu-flow
:::

因此$t \mapsto \varphi_t(\boldsymbol{\xi})$是经过$\boldsymbol{\xi}$的最大解，而$\boldsymbol{\xi} \mapsto \varphi_t(\boldsymbol{\xi})$把所有点移动时间$t$。时间$t$映射定义在满足$t \in J(\boldsymbol{\xi})$的点$\boldsymbol{\xi}$上。当所有解对所有时间都存在时，$\Omega = \mathbb{R} \times W$，且每个$\varphi_t$都在整个$W$上有定义。

::: example ex:exu-flow-quadratic ($x' = x^2$的流)
对于$x' = x^2$在$W = \mathbb{R}$上，@ex:exu-quadratic-maximal给出
$$ \varphi_t(\xi) = \frac{\xi}{1 - t\xi} , \qquad J(\xi) = \begin{cases} (-\infty, 1/\xi) & \xi > 0 , \\ \mathbb{R} & \xi = 0 , \\ (1/\xi, \infty) & \xi < 0 . \end{cases} $$
对于$t > 0$，时间-$t$映射定义在$(-\infty, 1/t)$上，并将该区间映射到$(-1/t, \infty)$。直接计算可得$\varphi_s(\varphi_t(\xi)) = \xi/(1 - (s + t)\xi) = \varphi_{s + t}(\xi)$，只要两边均有定义。
:::

## 群性质

::: theorem thm:exu-flow (流性质)
设$\mathbf{f} \colon W \to \mathbb{R}^n$局部利普希茨连续，其流为$\varphi$。则：

1. $\varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$ 对所有 $\boldsymbol{\xi} \in W$。
2. 设$\boldsymbol{\xi} \in W$和$s \in J(\boldsymbol{\xi})$。则$J(\varphi_s(\boldsymbol{\xi})) = J(\boldsymbol{\xi}) - s$，且
$$ \varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi}) \qquad \text{for all } t \in J(\boldsymbol{\xi}) - s . $$ {#eq:exu-group}
3. 若$J(\boldsymbol{\xi}) = \mathbb{R}$对所有$\boldsymbol{\xi} \in W$成立，则每个$\varphi_t$都是$W$到自身的双射，其逆为$\varphi_{-t}$。
:::

::: proof
第一部分是初值条件。对于第二部分，设 $\boldsymbol{\eta} = \varphi_s(\boldsymbol{\xi})$。映射 $\mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$是最大解沿 $\boldsymbol{\xi}$的平移，因此它在区间 $J(\boldsymbol{\xi}) - s$上是一个最大解。其在 $t = 0$处的取值为 $\boldsymbol{\eta}$。由 @thm:exu-maximal可知，满足 $\mathbf{x}(0) = \boldsymbol{\eta}$的最大解唯一，所以 $\mathbf{y}$就是它。因此它的定义区间 $J(\boldsymbol{\xi}) - s$为 $J(\boldsymbol{\eta})$，且 $\varphi_t(\boldsymbol{\eta}) = \mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$。

第3部分中，第2部分代入$t = -s$得$\varphi_{-s}(\varphi_s(\boldsymbol{\xi})) = \varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$，对所有$s$和$\boldsymbol{\xi}$成立。将$-s$代入$s$也得到$\varphi_s(\varphi_{-s}(\boldsymbol{\xi})) = \boldsymbol{\xi}$。因此，$\varphi_s$和$\varphi_{-s}$是$W$的逆映射。
:::

当所有解在所有时间上都存在时，映射$\varphi_t$在复合运算下构成一个群，且$t \mapsto \varphi_t$把时间相加转化为映射复合。对于第2章的线性系统$\mathbf{x}' = A\mathbf{x}$，其流为$\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$，而@eq:exu-group是@eq:lsys-group中的规则$e^{(t + s)A} = e^{tA}e^{sA}$。

反向场的流是时间反向的流。如果$\mathbf{x}$满足$\mathbf{x}' = \mathbf{f}(\mathbf{x})$，那么$\mathbf{y}(t) = \mathbf{x}(-t)$满足$\mathbf{y}' = -\mathbf{f}(\mathbf{y})$。因此，$-\mathbf{f}$的流$\psi$在关于原点对称的区间上为$\psi_t = \varphi_{-t}$。关于场$-\mathbf{f}$在$t \to \omega_+$时的陈述，就是关于$\mathbf{f}$在$t \to \omega_-$时的陈述，我们通常只需证明两者之一。

第 4 章证明集合 $\Omega$ 是开的，$\varphi$ 在其上连续，且当 $\mathbf{f}$ 时属于类 $C^1$。对于具有全局 Lipschitz 常数 $L$ 的向量场，连续性由 @thm:cmap-dependence 推出：从 $\boldsymbol{\xi}$ 和 $\boldsymbol{\eta}$ 出发的两个解满足 $\lVert \varphi_t(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\eta}) \rVert \le e^{L|t|} \lVert \boldsymbol{\xi} - \boldsymbol{\eta} \rVert$。@fig:exu-flow-map 展示了摆的时间 $t$ 映射：它移动初始状态圆盘并将其形变，但保持其面积。

::: figure fig:exu-flow-map {fig=n4-exu-flow-map width=0.85}
单摆的流$x_1' = x_2$、$x_2' = -\sin x_1$把以$(0, 1.5)$为圆心、半径为$0.3$的圆盘（灰色）带到它在时刻$1$、$2$和$3$的像（蓝色、橙色、绿色）。细曲线是圆心和边上两点的轨道。靠近过$(\pm\pi, 0)$的分界线的点比别的点移动得慢，所以圆盘沿轨道被拉长。第4章用刘维尔公式证明了这四个区域面积相等。
:::

该图形是通过以下算法计算得出的，后文各章在绘制相图时均会使用此算法。该算法采用经典龙格-库塔法（@alg:foe-rk4），对初始点网格或曲线上的点应用时间$t$映射。

::: algorithm alg:exu-flow-grid (网格上的时间$t$映射)
1. 给定平面场 $\mathbf{f}$，时间 $t$，步数 $n$，半径 $R$，以及网格点 $\mathbf{p}_{ij} = (x_0 + i\,\Delta x, \, y_0 + j\,\Delta y)$
2. 令 $h = t/n$
3. 每个网格点 $\mathbf{p}_{ij}$
4. | 令 $\mathbf{q} = \mathbf{p}_{ij}$
5. | 重复 $n$ 次：将$\mathbf{q}$按$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的@alg:foe-rk4走一步（步长为$h$）来替换它，若$\lVert \mathbf{q} \rVert > R$，则停止并输出“已逃逸”。
6. | 记录$\mathbf{q}$，作为$\varphi_t(\mathbf{p}_{ij})$的近似值
7. 返回记录的点
:::

一个负的$t$会产生负的步长和反向流动。步骤5中的检验很重要，因为$\varphi_t(\mathbf{p})$不一定存在：由@cor:exu-blowup-strip可知，具有$\omega_+ < t$的解的范数会无界增长，而半径$R$会捕捉到这种增长。该检验无法证明发生爆炸，仅是很大的解也会被报告为逃逸。

```go file=examples/N4/flow/flow.go region=map
h := t / float64(n)
q = append([]float64(nil), p...)
for k := 0; k < n; k++ {
    q = rk.RK4(f, float64(k)*h, q, h)
    if norm(q) > r || math.IsNaN(norm(q)) {
        return q, false
    }
}
return q, true
```

程序的测试检查了旋转$x' = -y$、$y' = x$，其时间$t$映射为角度$t$的旋转。它们还检验了单摆的群性质@eq:exu-group，以及轨道在爆发时间前的逃逸情况$x' = x^2$。

## 轨道

::: definition def:exu-orbit (轨道)
**轨道**是点$\boldsymbol{\xi} \in W$的最大解所对应的点的集合$\{ \varphi_t(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) \}$。具有$t \ge 0$的部分和具有$t \le 0$的部分分别是正向轨道和反向轨道。
:::

::: lean def:exu-orbit
:::

轨道忘却了时间：它是解的图像，而非其图形。图形位于$\mathbb{R} \times W$，轨道位于$W$。在平面中，第二章的相图显示了轨道，并用箭头表示时间的方向。一个平衡点，即具有$\mathbf{f}(\boldsymbol{\xi}) = \mathbf{0}$的点，对应常数解，其轨道是单点$\boldsymbol{\xi}$。

::: proposition prop:exu-orbits-disjoint (轨道不会相交)
两个@eq:exu-autonomous的轨道要么相等，要么不相交。特别地，非平衡点的轨道永远不会在有限时间内达到平衡点。
:::

::: proof
设$\boldsymbol{\xi}$和$\boldsymbol{\eta}$的轨道有一个公共点：$\varphi_s(\boldsymbol{\xi}) = \varphi_r(\boldsymbol{\eta})$。由@thm:exu-flow可知，点$\boldsymbol{\zeta} = \varphi_s(\boldsymbol{\xi})$的轨道是$\{ \varphi_{t + s}(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) - s \}$，即$\boldsymbol{\xi}$的轨道。同样，它也是$\boldsymbol{\eta}$的轨道。若$\boldsymbol{\xi}$的轨道包含一个平衡点$\mathbf{p}$，则它是$\mathbf{p}$的轨道，即$\{\mathbf{p}\}$，因此$\boldsymbol{\xi} = \mathbf{p}$。
:::

该命题说明了相图中轨道永不相交的原因。一个解可以像稳定节点的解一样趋近于平衡点（$t \to \infty$），但无法到达该点。对于非自治系统，两个解在 $\mathbb{R}^n$ 中的图像可以相交，因为两个解可以在不同时间以不同速度经过同一点。只有它们在 $\mathbb{R} \times \mathbb{R}^n$ 中的图像保持分离。

## 不变集

::: definition def:exu-invariant (不变集)
一个集合$S \subseteq W$是@eq:exu-autonomous的**不变集**，如果$S$中每个点的轨道都包含在$S$内：$\varphi_t(\boldsymbol{\xi}) \in S$对所有$\boldsymbol{\xi} \in S$和$t \in J(\boldsymbol{\xi})$成立。若此性质对$t \ge 0$成立，则称为正不变集。
:::

::: lean def:exu-invariant
:::

每个轨道都是不变的，每个轨道的并集也是不变的。平衡点是不变的，所有解趋向于它的点的集合也是不变的（$t \to \infty$）。一个不变集的补集也是不变的，因为轨道要么相等，要么互不相交。对于第二章中的线性鞍点，两个特征直线都是不变的，它们之间的四个开象限也是不变的。在第九章和第十一章中关于两个种群模型的情形，开象限$x > 0$、$y > 0$是不变的，这说明种群保持正值。正不变性较弱。一个场在边界上指向内部的闭圆盘是正不变的（@exr:exu-sublevel）：解可以进入该区域，但不会离开它。

::: check chk:exu-flow
1. 求$x' = 1 + x^2$在$\mathbb{R}$上的流，并验证@eq:exu-group。
2. 两个解$\mathbf{x}' = \mathbf{f}(\mathbf{x})$经过同一点，第一个解在时刻$0$时经过，第二个解在时刻$5$时经过。这两个解之间有什么关系？
3. 对于$x' = x(1 - x)$在$\mathbb{R}$上，列出轨道，并说明哪些区间是不变的。
:::
