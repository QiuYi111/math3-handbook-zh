---
title: 有限速度
---

一盏灯在$300$米之外闪烁。在一微秒的时间里，这里的任何人都不会知道。基尔霍夫公式在$\mathbb{R}^3$中表明了这一点，能量则在任何维数中都表明了这一点。思路是测量一个球内的能量，这个球以速度$1$收缩。没有任何波快得足以从外面进入这个球。

## 锥体中的能量

设$x_0 \in \mathbb{R}^n$和$t_0 > 0$。以$(x_0, t_0)$为顶点的*后向锥*，是所有满足$(x, t)$且满足$0 \le t \le t_0$和$|x - x_0| \le t_0 - t$的点组成的集合。我们用$B_r$表示以$x_0$为中心、半径为$r$的开球。在时间为$t$的切片上，$u$的能量为
$$ e(t) = \frac12 \int_{B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 \big) \, dx , \qquad 0 \le t \le t_0 . $$ {#eq:pne-cone-energy}

::: theorem thm:pne-cone (由能量推出有限速度) {lean="none: needs the divergence theorem on a truncated cone for the energy identity, which Mathlib does not have"}
设$n \ge 1$，设$\Omega \subseteq \mathbb{R}^n$是开集，且$\bar B_{t_0} \subset \Omega$。设$u$在$\Omega \times [0, t_0]$上属于$C^2$类。设在后向锥内$u_{tt} = \Delta u$成立。

1. 函数$e$不增加。对于$0 < t < t_0$
$$ e'(t) = -\frac12 \int_{\partial B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 - 2 u_t \, \partial_\nu u \big) \, dS \le 0 . $$ {#eq:pne-cone-rate}
2. 若在$t = 0$时在$\bar B_{t_0}$上有$u = u_t = 0$，则在整个锥内有$u = 0$。
:::

::: proof
思路是这样：球在收缩，把能量从它的边缘带走；能量也会从边缘流进来，但流进来的不会比带走的更多。

*第一部分.* 设 $q = \frac12 (u_t^2 + |\nabla u|^2)$，对于 $0 < t < t_0$ 和 $0 < r \le t_0$，设 $\Phi(r, t) = \int_{B_r} q(x, t) \, dx$。由极坐标（@thm:cvar-polar）可知，$\Phi(r, t)$是$0 < s < r$上的积分，被积函数为$\int_{\partial B_s} q \, dS$，在$s$中连续。因此 $\partial_r \Phi = \int_{\partial B_r} q \, dS$。由 @thm:mct-parameter-derivative得 $\partial_t \Phi = \int_{B_r} q_t \, dx$。两者在$(r, t)$中均连续。在锥体中
$$ q_t = u_t \, u_{tt} + \nabla u \cdot \nabla u_t = u_t \, \Delta u + \nabla u \cdot \nabla u_t = \operatorname{div} ( u_t \nabla u ) . $$ {#eq:pne-local-balance}
由于$e(t) = \Phi(t_0 - t, t)$，链式法则及球体中的散度定理给出
$$ e'(t) = -\int_{\partial B_{t_0 - t}} q \, dS + \int_{\partial B_{t_0 - t}} u_t \, \partial_\nu u \, dS , $$
那就是@eq:pne-cone-rate。被积函数不为负，因为
$$ 2 |u_t \, \partial_\nu u| \le 2 |u_t| \, |\nabla u| \le u_t^2 + |\nabla u|^2 . $$ {#eq:pne-flux}
所以$e' \le 0$在$(0, t_0)$上成立。函数$u$的导数在$t = 0$和$t = t_0$处连续，所以$e$在$[0, t_0]$上连续，且在此区间内不增加。

*第二部分.* 这里在$t = 0$时在$B_{t_0}$上有$\nabla u = 0$和$u_t = 0$，所以$e(0) = 0$。由于$0 \le e(t) \le e(0)$，我们在锥中得到$u_t = 0$。如果$(x, t)$在锥中，那么对$0 \le s \le t$，$(x, s)$也在锥中。因此$u(x, t) = u(x, 0) + \int_0^t u_t(x, s) \, ds = 0$。
:::

@fig:pne-cone表明了这个平衡关系。向量$-u_t \nabla u$是能量的流动。它的大小不超过密度$q$，所以能量的传播速度不超过$1$。离开球的能量并没有丢失：它只是在球外。在图中所示的例子里，$e$分两步下降，因为$g'^2$有两个峰，一个在$x = 0$的左边，一个在右边。它们先后越过边界；到$t = \frac12$时，一半的能量已经流出。

::: figure fig:pne-cone {fig=n9-pne-cone width=0.95}
(a) $n = 1$的后向锥，顶点为$(0, 1)$。切片以速度$1$收缩；能量可以从边缘流出，但不能从边缘流入。(b) 对满足$g(x) = e^{-10x^2}$的$u = \frac12 (g(x + t) + g(x - t))$，切片中的能量$e(t)$，除以$e(0)$。作为对比，同一比例下，固定区间$(-1, 1)$中的能量。
:::

::: definition def:pne-finite-speed (有限传播速度) {lean="none: an informal name for the property that waves move with at most a speed, not a definition to state"}
若存在一个数$c$具有以下性质，则称一个演化方程具有**有限传播速度**：对任意的$x_0$和$t_0 > 0$，若两个解在球$|x - x_0| \le c \, t_0$上数据相同，则它们在$(x_0, t_0)$处的值相同。
:::

两个$C^2$解之差满足定理$u_{tt} = \Delta u$的第2部分，所以波动方程具有有限传播速度，在本题的单位下，$c = 1$（@fig:pne-influence）。对热方程不存在这样的$c$，即使在有界解中也是如此（@def:pht-infinite-speed）。对于上述在球内不同的数据，第1部分比较两个解：差在$B_{t_0 - t}$中的能量，不超过它开始时在$B_{t_0}$中的能量。

::: figure fig:pne-influence {fig=n9-pne-influence width=0.95}
两个$u_{tt} = u_{xx}$的解，都从静止出发，起始时刻分别为$t = 0$、$0.4$和$0.8$。第一个的初始数据为$g(x) = e^{-8x^2}$，第二个的初始数据为$g(x) + 0.7 \, \beta(x)$。这里$\beta(x) = \big( 1 - 4 (x - \frac32)^2 \big)^3$，在$1 < x < 2$时成立，在其他地方$\beta = 0$。在$|x| \le 1$上数据相同，在$|x| \le 1 - t$（阴影部分）上两个解相同。
:::

::: corollary cor:pne-support (具有紧支集的波) {lean="none: needs the energy inequality on cones for the wave equation, which Mathlib does not have"}
设$u$是$u_{tt} = \Delta u$在$\mathbb{R}^n \times [0, T]$上的$C^2$解，且对$|x| > R$上的点，在$t = 0$时$u = u_t = 0$。则对$|x| > R + t$，$u(x, t) = 0$，并且$E(t)$在$\mathbb{R}^n$上的能量有限且恒定。
:::

::: proof
若$|x| > R + t$，则以$x$为中心、半径为$t$的闭球内没有点满足$|y| \le R$。所以定理的第2部分给出$u(x, t) = 0$。设$U$是球$|x| < R + T + 1$。在$\partial U$附近，对所有的$t$都有$u = 0$，所以由@eq:pne-wave-energy得$E' = 0$。
:::

## 三维的柯西问题

::: corollary cor:pne-wave-r3 ($\mathbb{R}^3$中波动方程的柯西问题) {lean="none: needs Kirchhoff's formula and the energy inequality on cones, which Mathlib does not have"}
设$T > 0$。设$X$是所有满足$g \in C^3(\mathbb{R}^3)$和$h \in C^2(\mathbb{R}^3)$的数对$(g, h)$组成的集合，其中$g$、$\nabla g$、$h$有界，距离为
$$ \sup |g - \tilde g| + \sup |\nabla g - \nabla\tilde g| + \sup |h - \tilde h| . $$ {#eq:pne-distance}
设$Y$是$\mathbb{R}^3 \times [0, T]$上$C^2$类的有界函数的集合，距离为$\sup |u - \tilde u|$。那么问题$u_{tt} = \Delta u$、$u(\cdot, 0) = g$、$u_t(\cdot, 0) = h$在@def:pcl-well-posed的意义下是适定的。它的解就是基尔霍夫公式，且两个解在$Y$中的距离至多是它们数据距离的$\max(1, T)$倍。
:::

::: proof
*存在性。* 由@thm:pwv-kirchhoff，公式@eq:pwv-kirchhoff给出一个$C^2$类的解。并由@eq:pwv-kirchhoff-bound有界：$|u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h|$。

*唯一性。* 两个解的差具有数据 $0$。对于 $0 < t_0 \le T$ 的第 2 部分，@thm:pne-cone 给出它在 $(x_0, t_0)$ 处是 $0$，对每个 $x_0$。

*对数据的依赖。* 方程是线性的。所以$u - \tilde u$是数据为$(g - \tilde g, h - \tilde h)$时的解，并且当$t \le T$时上述估计对它成立。
:::

这是本书的第三个里程碑，在“球”和“热方程的柯西问题”之后。这里的唯一性不需要对$u$在无穷远处施加界。对热方程，这样的界是必要的（@thm:pht-tychonoff）。区别在于锥：远处发生的事来不及到达。

::: check chk:pne-cone
1. 设$u_{tt} = 4 \Delta u$，其中$\mathbb{R}^2$。两组数据必须在哪个集合上相同，两个解才会在$((0, 0), 3)$处相同？
2. 设 $n = 1$。证明 $e' = 0$ 对所有 $t$ 在 @eq:pne-cone-rate 中成立，当且仅当 $u$ 在锥内为常数。
3. 一个$C^2$波在$\mathbb{R}^n$中，对$|x| \le 2$有$h = 0$和$g = 5$。问对$t \le 2$，$u(0, t)$等于多少？
:::
