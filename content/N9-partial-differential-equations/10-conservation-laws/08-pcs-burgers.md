---
title: 黏度
---

在@sec:pcs-entropy中我们假设黏性较小的解会收敛。对于伯格斯方程，我们可以证明这一点，因为
$$ u_t + uu_x = \varepsilon u_{xx} \quad (t > 0) , \qquad u(x, 0) = g(x) $$ {#eq:pcs-viscous-burgers}
对每个$\varepsilon > 0$都有显式解。

## 有一定宽度的冲击波

首先我们寻找一个具有固定形状、速度为$s$的波，它从左侧的$1$到右侧的$0$：$u(x, t) = w(x - st)$。方程为$-sw' + ww' = \varepsilon w''$。积分一次得$\varepsilon w' = \frac12 w^2 - sw$，其中常数为$0$，因为当在右侧时，$w$和$w'$趋于$0$。在左侧$w \to 1$且$w' \to 0$，所以$s = \frac12$，即冲击波的速度。方程$w' = -\frac{1}{2\varepsilon} w(1 - w)$的解为$w(\xi) = \frac{1}{1 + e^{\xi/(2\varepsilon)}}$，相差一个平移$\xi$。所以
$$ u(x, t) = \tfrac12 \Big( 1 - \tanh \frac{x - t/2}{4\varepsilon} \Big) . $$ {#eq:pcs-traveling}
过渡区的宽度与$\varepsilon$成正比（@fig:pcs-viscous）。当$\varepsilon \to 0$时，波在每一点$x \ne \frac t2$处趋于冲击波。从$0$上升到$1$的波不存在：用$w(-\infty) = 0$和$w(\infty) = 1$做同样的计算得到$\varepsilon w' = -\frac12 w(1 - w) < 0$，矛盾。黏性知道熵条件。

::: figure fig:pcs-viscous {fig=n9-pcs-viscous width=0.8}
在时间$t = 0$时，当$\varepsilon = 0.2$、$0.1$和$0.03$时的行波@eq:pcs-traveling，以及冲击波（细线）。从值$0.9$到值$0.1$，波需要长度$4\varepsilon \log 9 = 8.8\varepsilon$。
:::

## 柯尔-霍夫变换

我们像前几节那样积分该方程。若$U_x = u$且$U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$，则$u$满足@eq:pcs-viscous-burgers。现在令$\phi = e^{-U/(2\varepsilon)}$。则$\phi_t = -\frac{\phi}{2\varepsilon} U_t$且$\varepsilon\phi_{xx} = -\frac{\phi}{2\varepsilon} (\varepsilon U_{xx} - \frac12 (U_x)^2)$，因此$U$的方程变为$\phi_t = \varepsilon\phi_{xx}$，即热方程。用$u$表示时，代换为
$$ u = -2\varepsilon \frac{\phi_x}{\phi} . $$ {#eq:pcs-cole-hopf}
这就是**科尔-霍普夫变换**，由 Hopf [@hopf1950] 和 Cole [@cole1951] 发现。

::: proposition prop:pcs-cole-hopf (带黏性的 Burgers 方程) {lean="none: Mathlib has no Cole-Hopf transform and no differentiation under the integral for this heat convolution"}
设$\varepsilon > 0$，设$g$可测且满足$|g| \le B$，设$G(x) = \int_0^x g(y) \, dy$。设$A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$和
$$ u^\varepsilon(x, t) = \frac{\int_{-\infty}^\infty \frac{x - y}{t} \, e^{-A(y; x, t)/(2\varepsilon)} \, dy}{\int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy} \qquad (t > 0) . $$ {#eq:pcs-cole-hopf-solution}
于是$u^\varepsilon$在$t > 0$上具有任意阶的连续导数，在这些点满足@eq:pcs-viscous-burgers，且满足$|u^\varepsilon| \le B$。若$g$在$x_0$处连续，则当$(x, t) \to (x_0, 0)$时$u^\varepsilon(x, t) \to g(x_0)$。
:::

证明时取热方程的解$\phi$，其初始数据为$e^{-G/(2\varepsilon)}$。这些数据至多是$e^{B|x|/(2\varepsilon)}$，因此在对时间单位进行变换后，@thm:pht-cauchy适用于所有时刻。@exr:pcs-cole-hopf-proof包含了相关步骤。

## 极限

指数中的函数$A$是 Lax–Oleinik 公式中的函数@eq:pcs-action，因为$L(q) = \frac12 q^2$。这正是下一个定理的由来。数$u^\varepsilon(x, t)$是$\frac{x - y}{t}$的加权平均，权重在$A$最小时最大。当$\varepsilon$很小时，大部分权重都集中在最小点附近。

::: theorem thm:pcs-vanishing (小黏度) {lean="none: needs the Laplace method for the integrals of the Cole-Hopf formula and the Lax-Oleinik formula, which Mathlib does not have"}
设$g$有界且可测，设$u^\varepsilon$为函数@eq:pcs-cole-hopf-solution，设$u$为 Burgers 方程@eq:pcs-burgers在数据$g$下的熵解，由@eq:pcs-lax-oleinik给出。则
$$ u^\varepsilon(x, t) \to u(x, t) \qquad \text{as } \varepsilon \to 0 $$ {#eq:pcs-vanishing}
在每个点$(x, t)$处，若$t > 0$且$x \notin N_t$——即$A(\cdot; x, t)$恰好有一个极小值点——则有：对每个$t$，除可数多个$x$外都是这样的点，所以几乎所有点都是这样的点。此外，对所有的$t > 0$和$R > 0$，都有$\int_{-R}^R |u^\varepsilon(x, t) - u(x, t)| \, dx \to 0$。
:::

::: proof
固定$t > 0$和$x \notin N_t$。设$y_0 = y(x, t)$为最小点，且$A_0 = A(y_0; x, t)$。设$r > 0$。我们证明：满足$|y - y_0| \ge r$的权重变得可以忽略。

商$\frac{A(y; x, t) - A_0}{(y - y_0)^2}$在$|y - y_0| \ge r$上连续且为正。当$|y| \to \infty$时，它趋近于$\frac{1}{2t}$，因为$|G(y)| \le B|y|$。所以它有下界$\kappa > 0$，且
$$ A(y; x, t) - A_0 \ge \kappa(y - y_0)^2 \qquad \text{for } |y - y_0| \ge r . $$ {#eq:pcs-laplace-lower}
由于$A$连续，存在$r' > 0$，使得当$|y - y_0| \le r'$时有$A(y; x, t) - A_0 \le \frac12 \kappa r^2$。

我们将@eq:pcs-cole-hopf-solution的分子和分母同时除以$e^{-A_0/(2\varepsilon)}$。权重变为$\rho(y) = e^{-(A(y; x, t) - A_0)/(2\varepsilon)}$，并由@eq:pcs-lax-oleinik得$u(x, t) = \frac{x - y_0}{t}$。所以
$$ |u^\varepsilon(x, t) - u(x, t)| \le \frac1t \cdot \frac{\int |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \le \frac1t \Big( r + \frac{\int_{|y - y_0| \ge r} |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \Big) . $$
由@eq:pcs-laplace-lower，最后一个分子至多为$2\int_r^\infty ze^{-\kappa z^2/(2\varepsilon)} \, dz = \frac{2\varepsilon}{\kappa} e^{-\kappa r^2/(2\varepsilon)}$。按$r'$的选取，分母至少为$2r'e^{-\kappa r^2/(4\varepsilon)}$。因此商至多为$\frac{\varepsilon}{\kappa r'} e^{-\kappa r^2/(4\varepsilon)}$，且当$\varepsilon \to 0$时它趋于$0$。故$|u^\varepsilon - u|$的上极限至多为$\frac rt$。这对每个$r > 0$都成立，所以它是$0$。

集合$N_t$由@thm:pcs-lax-oleinik可知是可数的。由于$|u^\varepsilon - u| \le 2B$，最后的结论由控制收敛定理得出。
:::

因此，Kruzkov 不等式、Lax–Oleinik 极小值和低黏性极限给出同一个函数。在激波的点上，至少有两个最小点，定理什么也没说。对@ex:pcs-speeds中的数据$1$和$0$，由对称性，对每个$\varepsilon$都有激波上的$u^\varepsilon = \frac12$。

::: check chk:pcs-burgers
1. 求从$u_- = 2$到$u_+ = -2$的行波。它的速度是多少？
2. 由@eq:pcs-cole-hopf计算$u^\varepsilon$，其中$\phi = 1 + e^{(t/4 - x/2)/\varepsilon}$是$\phi_t = \varepsilon\phi_{xx}$的解。
3. 设$x_0$是$A(\cdot; x_0, t)$有两个极小值点的点。为何该证明在此处失效？
:::
