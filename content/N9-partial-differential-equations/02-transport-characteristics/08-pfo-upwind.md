---
title: 迎风格式
---

@alg:pfo-characteristics遵循曲线。本卷中大多数方程都没有这样的曲线，此时人们在网格上进行计算。传输方程是学习网格方法如何运作以及如何失效的最佳场所，因为我们知道精确解。

设 $n = 1$，且速度 $b > 0$为常数。在空间中迈出一步 $h > 0$，在时间中迈出一步 $\tau > 0$。设 $U_j^k$为在点 $x = jh$于时刻 $t_k = k\tau$处的计算值，满足 $U_j^0 = g(jh)$。风从左侧吹来。因此，在点 $jh$的新值应使用点 $jh$及其左侧邻居 $(j - 1)h$（即风吹来的方向一侧）的旧值。将 $u_t$和 $u_x$替换为差商：
$$ \frac{U_j^{k+1} - U_j^k}{\tau} + b \, \frac{U_j^k - U_{j-1}^k}{h} = 0 . $$

::: definition def:pfo-upwind (迎风格式)
$\lambda = \frac{b\tau}{h}$称为**柯朗数**。当$b > 0$时，$u_t + bu_x = 0$的**迎风格式**为
$$ U_j^{k+1} = (1 - \lambda) U_j^k + \lambda U_{j-1}^k , \qquad U_j^0 = g(jh) \qquad (j \in \mathbb{Z}, \; k \ge 0) . $$ {#eq:pfo-upwind}
:::

::: lean def:pfo-upwind
:::

柯朗数是一步时间内风走过的距离，以长度为$h$的网格为单位。当$0 \le \lambda \le 1$时，新值是两旧值的加权平均，权重为$1 - \lambda$和$\lambda$。这里有几何原因。精确解在$jh$处的值取自旧时刻的点$jh - b\tau = (j - \lambda)h$。当$0 \le \lambda \le 1$时，这个点落在两个网格点之间，格式用线性插值取该点的值。

::: theorem thm:pfo-upwind (迎风格式的收敛性) {lean="none: this library has only the bounds of the computed values, not the error bound"}
设$b > 0$、$h > 0$和$\tau > 0$，且$0 < \lambda \le 1$，其中$\lambda = \frac{b\tau}{h}$。设$g$是$\mathbb{R}$上的有界函数。

1. 所有计算出的值均满足 $\inf g \le U_j^k \le \sup g$。
2. 设$g \in C^2(\mathbb{R})$在$\mathbb{R}$上满足$|g''| \le M$，且设$u(x, t) = g(x - bt)$。则对所有$j \in \mathbb{Z}$和$k \ge 0$
$$ \big| U_j^k - u(jh, t_k) \big| \le \tfrac12 (1 - \lambda) \, b \, t_k M h . $$ {#eq:pfo-upwind-error}
因此，在时刻$t_k \le t_{\max}$处，误差至多为$C(\tau + h)$，其中$C = \frac12 b M t_{\max}$。当$\lambda = 1$时，格式是精确的。
:::

::: proof
思路：先用归纳法证明这些界，再求出每一步在精确解上造成的误差，最后把这些误差相加。

第一步，最大值原理。若$m \le U_j^k \le m'$对所有$j$成立，则这两个值的平均$U_j^{k+1}$仍落在$[m, m']$内。对$k$用归纳法，结合$m = \inf g$和$m' = \sup g$，即得第一部分。同样，若数$E_j^k$满足$E_j^{k+1} = (1 - \lambda)E_j^k + \lambda E_{j-1}^k + r_j^k$，且$|r_j^k| \le r$，则
$$ \sup_j |E_j^{k+1}| \le \sup_j |E_j^k| + r . $$ {#eq:pfo-stability}

第二步，一步的误差。设$u_j^k = u(jh, t_k)$，$y = jh - bt_k$。则$u_j^k = g(y)$，$u_{j-1}^k = g(y - h)$，$u_j^{k+1} = g(y - \lambda h)$。在点$z = y - \lambda h$处用泰勒公式，其中$y - z = \lambda h$，$(y - h) - z = -(1 - \lambda)h$，
$$ \begin{aligned} g(y) &= g(z) + \lambda h g'(z) + \tfrac12 \lambda^2 h^2 g''(z_1) , \\ g(y - h) &= g(z) - (1 - \lambda) h g'(z) + \tfrac12 (1 - \lambda)^2 h^2 g''(z_2) . \end{aligned} $$
乘以$1 - \lambda$和$\lambda$并相加。含有$g'(z)$的项相互抵消，且
$$ \big| (1 - \lambda) u_j^k + \lambda u_{j-1}^k - u_j^{k+1} \big| \le \tfrac12 \lambda (1 - \lambda) \big( \lambda + (1 - \lambda) \big) h^2 M = \tfrac12 \lambda (1 - \lambda) h^2 M . $$

第三步，求和。误差$E_j^k = U_j^k - u_j^k$满足第一步的递推关系，其中取$r = \frac12 \lambda(1 - \lambda)h^2 M$，且$E_j^0 = 0$。由@eq:pfo-stability得$\sup_j |E_j^k| \le kr$。由于$k\lambda h = kb\tau = bt_k$，此式即为@eq:pfo-upwind-error。因为$1 - \lambda \le 1$且$h \le \tau + h$，便得到以$C$为界的估计。
:::

证明分为两个部分，这两部分在网格方法的每一次收敛证明中都会出现。方案对精确解几乎成立（第二步），且不会放大误差（第一步）。第二部分是方案的稳定性，其中使用了$\lambda \le 1$。

当$\lambda > 1$时，稳定性不成立。取$U_j^0 = (-1)^j \varepsilon$。则$U_{j-1}^0 = -U_j^0$，每走一步都乘以$1 - 2\lambda < -1$。大小为$\varepsilon$的误差会按$(2\lambda - 1)^k \varepsilon$增长。当$\lambda = 1.5$且步数为$50$时，该因子为$2^{50} \approx 10^{15}$，所以舍入误差会毁掉结果。

## 中心差分格式

为什么不同时用两个邻点？中心差商$\frac{U_{j+1} - U_{j-1}}{2h}$比单侧差商更精确地逼近$u_x$，由此得到
$$ U_j^{k+1} = U_j^k - \frac{\lambda}{2} \big( U_{j+1}^k - U_{j-1}^k \big) . $$ {#eq:pfo-centered}

::: proposition prop:pfo-centered (中心差分格式逐渐增长)
设$\lambda > 0$，$\theta \in \mathbb{R}$。若$U_j^0 = e^{ij\theta}$，则由@eq:pfo-centered得$U_j^k = (1 - i\lambda \sin \theta)^k e^{ij\theta}$，并且
$$ |U_j^k| = \big( 1 + \lambda^2 \sin^2 \theta \big)^{k/2} . $$
对于有界数据$U_j^0 = \cos \frac{j\pi}{2}$，其值满足$\sup_j |U_j^k| \ge \frac{1}{\sqrt2} (1 + \lambda^2)^{k/2}$。
:::

::: proof
对于$U_j = e^{ij\theta}$我们有$U_{j+1} - U_{j-1} = (e^{i\theta} - e^{-i\theta}) U_j = 2i \sin \theta \, U_j$。因此一步乘以$1 - i\lambda \sin \theta$，其模为$(1 + \lambda^2 \sin^2 \theta)^{1/2}$。该方案具有实系数且为线性系统，所以对于实部中的$\theta = \frac\pi2$我们得到$U_j^k = \operatorname{Re} \big( (1 - i\lambda)^k i^j \big)$。对于$j = 0$和$j = 1$，这相当于（符号除外）$(1 - i\lambda)^k$的实部和虚部。两者中较大的至少为$\frac{1}{\sqrt2} |1 - i\lambda|^k$。
:::

::: lean prop:pfo-centered
:::

所以任何固定的柯朗数都不行：每个满足$\sin \theta \ne 0$的波都会增长；对于固定时刻，步数$k = \frac{t}{\tau}$随$h \to 0$趋于无穷。对导数更好的逼近，得到的格式却毫无用处。@fig:pfo-upwind展示了两种格式在一个台阶上的表现。

::: figure fig:pfo-upwind {fig=n9-pfo-upwind width=0.95}
一步向右移动，柯朗数为$0.8$，经过$10$个时间步后完成。这条线是精确解。（a）迎风格式保持在$0$与$1$之间，并将阶跃扩散到几个单元格中。（b）中心差分格式达到值$3.16$和$-1.18$。
:::

::: algorithm alg:pfo-upwind (有限网格上的迎风格式)
1. 一个初始值列表$U_0, \dots, U_m$，其中$U_0$是来自左侧的恒定流入值，柯朗数$\lambda \in [0, 1]$以及步数$K$
2. 重复 $K$ 次：对于 $j = m, m - 1, \dots, 1$ 设置 $U_j = (1 - \lambda) U_j + \lambda U_{j-1}$
3. 返回 $U_0, \dots, U_m$
:::

循环从右到左进行。当计算$U_j$时，$U_{j-1}$仍为旧值，仅需一个列表即可。

```go file=examples/N9/transport/transport.go region=upwind
for k := 0; k < steps; k++ {
    for j := len(v) - 1; j > 0; j-- {
        v[j] = (1-lambda)*v[j] + lambda*v[j-1]
    }
}
return v
```

对于突变$g(x) = e^{-4x^2}$，我们有$M = 8$。利用$b = 1$、$\lambda = 0.8$和$t = 1$，$h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}$的最大误差为$0.0377$、$0.0194$和$0.0099$。误差界@eq:pfo-upwind-error为$0.04$、$0.02$和$0.01$。误差在$h$下减半：该格式具有阶数$1$。

## 柯朗数以及一个值所观测到的数据

存在一个与格式公式无关的条件$\lambda \le 1$。计算值$U_j^k$仅使用数据$g(ih)$，其中$j - k \le i \le j$。精确值为$g(jh - bt_k)$，且$jh - bt_k = (j - k\lambda)h$。对于$\lambda > 1$，该点位于该格式所用全部数据的左侧。我们可以改变$g$在该点附近的值：精确解会变，计算值不变。因此，当$\lambda > 1$时，任何具有这些邻域的格式都不可能对所有光滑数据收敛。这就是柯朗、弗里德里希斯和勒维[@courant1928]的条件。它是必要的，但不是充分的，因为中心格式在$\lambda \le 1$时满足该条件，但仍然失败（@exr:pfo-courant1928）。

对于$b < 0$，风来自右侧，迎风格式使用$U_{j+1}^k$而非$U_{j-1}^k$。对于可正可负的速度$b(x)$，在每个网格点处选择相应一侧。

::: check chk:pfo-upwind
1. 设$b = 2$和$h = 0.1$。@thm:pfo-upwind允许哪些时间步？
2. 用$\lambda = \frac12$对阶跃数据$U_j^0 = 1$（当$j \le 0$时）和$U_j^0 = 0$（当$j > 0$时）做两次迎风步进。
3. 为什么迎风格式在$\lambda = 1$时是精确的？为什么当速度$b(x)$变化时，这没什么用？
:::
