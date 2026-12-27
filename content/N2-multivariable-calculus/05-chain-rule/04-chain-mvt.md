---
title: 中值不等式
---

N1 的中值定理（@thm:mean-value）指出，对 $a$ 和 $b$ 之间的某个 $c$，有 $f(b) - f(a) = f'(c)(b - a)$。在多元情形下，从 $\mathbf{a}$ 到 $\mathbf{b}$ 的路径是线段
$$ [\mathbf{a}, \mathbf{b}] = \{ \mathbf{a} + t(\mathbf{b} - \mathbf{a}) : 0 \le t \le 1 \} . $$
沿这条线段，多元函数就变成了一元函数 $t$，N1 可以应用于它。

::: proposition prop:chain-mvt-scalar (多元函数的中值定理)
设 $f \colon U \to \mathbb{R}$ 在开集 $U \subseteq \mathbb{R}^n$ 上可微，且 $\mathbf{a}, \mathbf{b} \in U$ 满足 $[\mathbf{a}, \mathbf{b}] \subseteq U$。则存在一点 $\mathbf{c} \in [\mathbf{a}, \mathbf{b}]$，使得
$$ f(\mathbf{b}) - f(\mathbf{a}) = \nabla f(\mathbf{c}) \cdot (\mathbf{b} - \mathbf{a}) . $$
:::

::: proof
设 $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$，其中 $t \in [0, 1]$。映射 $t \mapsto \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ 是仿射的，速度为 $\mathbf{b} - \mathbf{a}$，所以由 @eq:chain-along-curve，$\varphi$ 可微，且 $\varphi'(t) = \nabla f(\mathbf{a} + t(\mathbf{b} - \mathbf{a})) \cdot (\mathbf{b} - \mathbf{a})$。由 @thm:mean-value，存在 $\tau \in (0, 1)$ 满足 $\varphi(1) - \varphi(0) = \varphi'(\tau)$。取 $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$。
:::

::: lean prop:chain-mvt-scalar
:::

@fig:chain-mvt-segment 展示了凸集中的线段。对于取值于 $\mathbb{R}^m$ 的映射 $\mathbf{f}$，我们可以对每个分量应用该命题，但每个分量会得到各自的点 $\mathbf{c}_i$。一般说来，并不存在一个对所有分量都适用的点。

::: figure fig:chain-mvt-segment {fig=n2-mvt-segment width=0.55}
凸开集 $U$，它的两个点 $\mathbf{a}$ 和 $\mathbf{b}$，以及 $U$ 内的线段 $[\mathbf{a}, \mathbf{b}]$。点 $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$ 在这条线段上，函数 $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$ 把问题转到区间 $[0, 1]$。
:::

::: example ex:chain-circle-no-mvt (曲线上的中值等式不成立)
设$\mathbf{f}(t) = (\cos t, \sin t)$定义在$[0, 2\pi]$上。则$\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{0}$，但对每个$c$，$\mathbf{f}'(c)(2\pi - 0) = 2\pi(-\sin c, \cos c)$的长度都是$2\pi$。因此没有$c$能使$\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{f}'(c)(2\pi - 0)$成立。
:::

不等式仍然成立。对于映射到$\mathbb{R}^m$的情形，中值定理的有用形式是**中值不等式**。

::: theorem thm:mean-value-inequality (中值不等式)
设$\mathbf{f} \colon U \to \mathbb{R}^m$在开集$U \subseteq \mathbb{R}^n$上可导，设$[\mathbf{a}, \mathbf{b}] \subseteq U$，且假设对所有$\mathbf{x} \in [\mathbf{a}, \mathbf{b}]$有$\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$。则
$$ \lVert \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a}) \rVert \le M \lVert \mathbf{b} - \mathbf{a} \rVert . $$
:::

::: proof
设 $\mathbf{v} = \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$。若 $\mathbf{v} = \mathbf{0}$，则无需证明。否则设
$$ \varphi(t) = \mathbf{v} \cdot \mathbf{f}(\mathbf{a} + t(\mathbf{b} - \mathbf{a})), \qquad 0 \le t \le 1 . $$
这是仿射路径的复合，即映射$\mathbf{f}$与线性函数$\mathbf{y} \mapsto \mathbf{v} \cdot \mathbf{y}$的组合。由@thm:chain-rule-rn知其可微，且导数为$\varphi'(t) = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_t)(\mathbf{b} - \mathbf{a})$，其中$\mathbf{x}_t = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$。由@thm:mean-value可知存在一个$\tau \in (0, 1)$，满足$\varphi(1) - \varphi(0) = \varphi'(\tau)$。左边是$\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$。右边由柯西-施瓦茨不等式和@eq:rn-operator-inequality可得。
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_\tau)(\mathbf{b} - \mathbf{a}) \le \lVert \mathbf{v} \rVert \, \lVert D\mathbf{f}(\mathbf{x}_\tau) \rVert \, \lVert \mathbf{b} - \mathbf{a} \rVert \le \lVert \mathbf{v} \rVert \, M \, \lVert \mathbf{b} - \mathbf{a} \rVert . $$
除以$\lVert \mathbf{v} \rVert > 0$。
:::

::: lean thm:mean-value-inequality
:::

$\mathbf{v}$的选择是证明的思路。在$\mathbf{f}$沿各个方向的分量中，沿$\mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$方向的分量承载了全部变化，对这个实函数应用 N1。对于@ex:chain-circle-no-mvt中的圆，$\lVert \mathbf{f}'(t) \rVert = 1$，该定理给出$\lVert \mathbf{f}(t) - \mathbf{f}(s) \rVert \le |t - s|$：弦不长于其弧。

若$U$是凸的，连接$U$中任意两点的线段位于$U$内，且该定理对所有点对成立。

::: corollary cor:chain-convex-lipschitz (凸集上导数的界)
设$U \subseteq \mathbb{R}^n$为开集且凸集，且$\mathbf{f} \colon U \to \mathbb{R}^m$可微，且对所有$\mathbf{x} \in U$有$\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$。则对所有$\mathbf{x}, \mathbf{y} \in U$有$\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le M \lVert \mathbf{x} - \mathbf{y} \rVert$。
:::

::: lean cor:chain-convex-lipschitz
:::

凸性很重要。@fig:chain-mvt-failure展示了一个非凸的开集以及定义在该集上的函数，其导数很小但存在较大的跳跃。

::: example ex:chain-angle-jump (割缝圆环上的角度)
设$U$为去掉正$x$轴上点的圆环$1 < x^2 + y^2 < 4$，设$\theta(x, y) \in (0, 2\pi)$为$(x, y)$的极角。在割缝之外，$\theta$是可微函数。其梯度为$\nabla \theta = (-y, x) / (x^2 + y^2)$，在$U$上满足$\lVert \nabla \theta \rVert = 1/r < 1$。设$\mathbf{a} = (1.5, 0.05)$和$\mathbf{b} = (1.5, -0.05)$。则$\lVert \mathbf{b} - \mathbf{a} \rVert = 0.1$，但$\theta(\mathbf{a}) \approx 0.033$和$\theta(\mathbf{b}) \approx 2\pi - 0.033$，因此跃变约为$6.22$。线段$[\mathbf{a}, \mathbf{b}]$穿过割缝，所以@thm:mean-value-inequality不适用。在$U$内，从$\mathbf{a}$到$\mathbf{b}$的每条路径都要绕过孔洞，其长度大于$2\pi$。
:::

::: figure fig:chain-mvt-failure {fig=n2-mvt-failure width=0.55}
圆环区域$1 < r < 2$，沿正$x$轴割开，其上定义极角$\theta \in (0, 2\pi)$。点$\mathbf{a}$和$\mathbf{b}$位于割缝两侧，相距$0.1$，其中$|\nabla \theta| < 1$，但$\theta(\mathbf{b}) - \theta(\mathbf{a}) \approx 6.22$。连接这两点的线段离开了该集合；集合内的路径必须绕过孔洞。
:::

## 导数为零

在N1中，若一个函数在一个区间上导数为零，则该函数是常数（@prop:zero-derivative-constant）。在$\mathbb{R}^n$中，区间变为路径连通的开集（@def:path-connected）。

::: proposition prop:zero-derivative-constant-rn (在路径连通的开集上导数为零)
设$U \subseteq \mathbb{R}^n$是开集且路径连通，设$\mathbf{f} \colon U \to \mathbb{R}^m$可微，且对所有$\mathbf{x} \in U$有$D\mathbf{f}(\mathbf{x}) = 0$。则$\mathbf{f}$在$U$上为常数。
:::

::: proof
首先，$\mathbf{f}$在每个球$B \subseteq U$上是常数：球是凸的，将@cor:chain-convex-lipschitz与$M = 0$代入$\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{y})$可得$\mathbf{x}, \mathbf{y} \in B$。

现在设$\mathbf{a}, \mathbf{b} \in U$，设$\boldsymbol{\gamma} \colon [0, 1] \to U$为从$\boldsymbol{\gamma}(0) = \mathbf{a}$到$\boldsymbol{\gamma}(1) = \mathbf{b}$的连续路径。设$T$为所有满足“对一切$u \in [0, t]$都有$\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$”的$t \in [0, 1]$组成的集合，令$s = \sup T$；集合$T$含 0。取一个球$B = B(\boldsymbol{\gamma}(s), r) \subseteq U$。因为$\boldsymbol{\gamma}$在$s$处连续，所以存在$\delta > 0$，使得对所有满足$|u - s| < \delta$的$u \in [0, 1]$，都有$\boldsymbol{\gamma}(u) \in B$。由$s$的定义，存在$t \in T$使$t > s - \delta$且$\boldsymbol{\gamma}(t) \in B$。在$B$上，映射$\mathbf{f}$取值相同，在$\boldsymbol{\gamma}(t)$处这个值就是$\mathbf{f}(\mathbf{a})$。因此对所有满足$u < s + \delta$的$u \in [0, 1]$，都有$\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$。于是$\min(s + \delta/2, 1) \in T$。$T$中每个数都不超过$s$，所以这个最小值不是$s + \delta/2$。故它为 1，于是$1 \in T$，从而$\mathbf{f}(\mathbf{b}) = \mathbf{f}(\mathbf{a})$。
:::

::: lean prop:zero-derivative-constant-rn
:::

这个集合必须是路径连通的。在两个不相交的开圆盘的并集上，若一个圆盘上函数值为0，另一个圆盘上为1，则该函数处处导数为零，却不是常数函数。

::: check chk:chain-mvt
1. 设 $\mathbf{f}(x, y) = (\sin x, \ \tfrac12 \cos y)$。证明 $\lVert D\mathbf{f}(x, y) \rVert \le 1$，并推导出 $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert$的一个上界。
2. 在@ex:chain-angle-jump中，给出一条从$\mathbf{a}$到$\mathbf{b}$的$U$中的路径，并估计其长度。
:::
