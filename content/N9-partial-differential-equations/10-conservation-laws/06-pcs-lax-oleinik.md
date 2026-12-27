---
title: 拉克斯-奥利尼克公式
---

在第九章中，我们对方程$U_t + f(U_x) = 0$求导，并发现斜率$u = U_x$满足具有通量$f$的守恒律，见@eq:phj-slope。当时解是光滑的。现在我们对霍夫-拉克斯解$U$做同样的处理，该解可能有拐角。$U$的拐角是$u$的跃变。

设$f \in C^2(\mathbb{R})$一致凸，$f'' \ge \theta > 0$。则$f$是凸函数且超线性，因此@sec:phj-duality适用。它给出函数$L(q) = \max_p (pq - f(p))$。导数$f'$是$\mathbb{R}$上的双射，最大值在$p = (f')^{-1}(q)$处取得。所以$L(q) = pq - f(p)$在此$p$下成立，链式法则给出
$$ L'(q) = (f')^{-1}(q) . $$ {#eq:pcs-l-prime}
函数$L'$严格递增且利普希茨连续，常数为$\frac1\theta$。对于$f(u) = \frac12 u^2$，有$L(q) = \frac12 q^2$和$L'(q) = q$。

设$g$可测，且$|g| \le B$。其积分$G(x) = \int_0^x g(y) \, dy$是利普希茨连续的，利普希茨常数为$B$。设
$$ U(x, t) = \min_{y \in \mathbb{R}} A(y; x, t) , \qquad A(y; x, t) = tL\Big( \frac{x - y}{t} \Big) + G(y) , $$ {#eq:pcs-action}
令兰兰为$U_t + f(U_x) = 0$的霍普-拉克斯解，初始数据为$G$（@thm:phj-hopf-lax）。

::: theorem thm:pcs-lax-oleinik (Lax-Oleinik公式) {lean="none: needs the Hopf-Lax formula and the Legendre transform, which Mathlib does not have"}
设$f \in C^2(\mathbb{R})$，$f'' \ge \theta > 0$，且$g$有界且可测。

1. 对每一个$t > 0$，都存在可数集$N_t \subset \mathbb{R}$，使得对每一个$x \notin N_t$，函数$A(\cdot; x, t)$恰有一个极小值点$y(x, t)$。函数$y(\cdot, t)$在$N_t$之外不减。
2. 对于$x \notin N_t$，导数$U_x(x, t)$存在，且
$$ u(x, t) = U_x(x, t) = (f')^{-1}\Big( \frac{x - y(x, t)}{t} \Big) . $$ {#eq:pcs-lax-oleinik}
3. 如果$z > 0$和$x, x + z \notin N_t$，那么
$$ u(x + z, t) - u(x, t) \le \frac{z}{\theta t} . $$ {#eq:pcs-one-sided}
4. 函数$u$是方程@eq:pcs-law在数据$g$下的熵解。
:::

方程@eq:pcs-lax-oleinik是 **Lax-Oleinik 公式**。它说明，在$(x, t)$处的值沿一条直线从数据点$y(x, t)$传来，且该点由求最小值得到。在激波处至少有两个最小值点，首尾两个最小值点之间的所有数据都在激波中消失。@fig:pcs-lax-oleinik展示了数据$1$在$[0, 1]$上的情况。

::: figure fig:pcs-lax-oleinik {fig=n9-pcs-lax-oleinik width=0.95}
函数$A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$对于$f(u) = \frac12 u^2$，在$g = 1$上，在$[0, 1]$处及$g = 0$其他地方，于时刻$t = 4$。从左到右$x = 2.4$，$x = 2\sqrt2$和$x = 3.2$。最小值从$y = 0$跃变至$y = x$，且$u = \frac{x - y}{t}$从$\frac{x}{4}$跃变至$0$。
:::

::: proof
步骤1至3证明了由$L$的严格凸性得出的第1至第3部分。步骤4表明$u$是一个积分解。在步骤5中我们对$u$进行平滑处理，第3部分控制了误差。步骤6处理数据。

第1步。固定$t > 0$。由@thm:phj-hopf-lax，最小值点存在。设$x < x'$，设$y$是$x$的最小值点，$y'$是$x'$的最小值点。我们断言$y \le y'$。假设$y' < y$。数$x - y'$和$x' - y$严格介于$x - y$与$x' - y'$之间，且两数之和相同。由于$L$严格凸，
$$ L\Big( \frac{x - y'}{t} \Big) + L\Big( \frac{x' - y}{t} \Big) < L\Big( \frac{x - y}{t} \Big) + L\Big( \frac{x' - y'}{t} \Big) . $$
乘以$t$，再加上$G(y) + G(y')$。于是$A(y'; x, t) + A(y; x', t) < A(y; x, t) + A(y'; x', t)$，与$y$和$y'$的选取矛盾。

设$y_-(x)$和$y_+(x)$分别是$x$的极小值点中的最小者和最大者。由上述论断，不同$x$对应的开区间$(y_-(x), y_+(x))$互不相交。因此，非空的开区间至多可数。这些$x$构成$N_t$，第1部分得证。

第2步。设$x \notin N_t$，$y = y(x, t)$。对$x' \ne x$，设$y'$是$x'$的最小值点。对$x'$，我们用$y$；对$x$，用$y'$：
$$ t \Big( L\Big( \frac{x' - y'}{t} \Big) - L\Big( \frac{x - y'}{t} \Big) \Big) \le U(x', t) - U(x, t) \le t \Big( L\Big( \frac{x' - y}{t} \Big) - L\Big( \frac{x - y}{t} \Big) \Big) . $$
当$x' \to x$时，点$y'$保持有界；由于$A$连续，它们的每个极限都是$x$的极小值点。所以$y' \to y$。两边除以$x' - x$。由中值定理，两边都趋于$L'\big( \frac{x - y}{t} \big)$，由@eq:pcs-l-prime即得第2部分。

函数$U(\cdot, t)$的利普希茨常数为$B$，所以$|u| \le B$。对点$x \in N_t$，定义$u(x, t)$为$n\big( U(x + \frac1n, t) - U(x, t) \big)$当$n \to \infty$时的上极限；在导数存在处，它就是$U_x$。由于$U$连续，$u$在$\mathbb{R} \times (0, \infty)$上可测。

第3步。设$x < x + z$，其最小值点为$y \le y'$。由于$L'$递增，且利普希茨常数为$\frac1\theta$，
$$ u(x + z, t) - u(x, t) = L'\Big( \frac{x + z - y'}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le L'\Big( \frac{x + z - y}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le \frac{z}{\theta t} . $$

第4步。函数$U$在$\mathbb{R} \times [0, \infty)$上利普希茨连续，且在几乎所有点可微，满足$U_t = -f(U_x) = -f(u)$（@thm:phj-hopf-lax，@prop:phj-rademacher）。设$\psi \in C^2$是定义在$t > 0$上的检验函数。在每条直线上，利普希茨函数$U$等于其导数的积分（@thm:ldiff-ftc）。因此，可像证明@prop:pcs-fan时那样对$u\psi_t + f(u)\psi_x = U_x\psi_t - U_t\psi_x$分部积分，所得积分为$0$。

第5步。设$\zeta_\varepsilon$是平面上的光滑磨光核，在半径为$\varepsilon$的圆盘外为$0$。对$t > 0$上的函数$w$，令$w_\varepsilon = w * \zeta_\varepsilon$，它在$t > \varepsilon$上有定义且光滑。对$\psi(y, s) = \zeta_\varepsilon(x - y, t - s)$使用第4步。它在$y$和$s$方向的导数分别与在$x$和$t$处的导数互为相反数，所以$(u_\varepsilon)_t + (f(u)_\varepsilon)_x = 0$，即
$$ (u_\varepsilon)_t + f(u_\varepsilon)_x = -(r_\varepsilon)_x , \qquad r_\varepsilon = f(u)_\varepsilon - f(u_\varepsilon) . $$
现在，由詹森不等式得$r_\varepsilon \ge 0$：对所有$w$和$m$，有$f(w) \ge f(m) + f'(m)(w - m)$。取$m = u_\varepsilon(x, t)$，并以权重$\zeta_\varepsilon$，对$(x, t)$附近$u$的取值$w$求平均。线性项的平均值为$0$。

设$\eta \in C^2(\mathbb{R})$是凸函数，$q' = \eta'f'$，并设$\psi \ge 0$是支撑包含于$t \ge 2t_0 > 0$的检验函数。对$\varepsilon < t_0$，将方程乘以$\eta'(u_\varepsilon)\psi$并分部积分：
$$ \iint \big( \eta(u_\varepsilon)\psi_t + q(u_\varepsilon)\psi_x \big) = \iint (r_\varepsilon)_x \eta'(u_\varepsilon)\psi = -\iint r_\varepsilon \big( \eta''(u_\varepsilon)(u_\varepsilon)_x\psi + \eta'(u_\varepsilon)\psi_x \big) . $$ {#eq:pcs-error}
对时刻$t - s \ge t_0$，该界限@eq:pcs-one-sided对均值也成立。所以在$\psi$的支撑集上，$(u_\varepsilon)_x \le \frac{1}{\theta t_0}$。由于$r_\varepsilon$、$\eta''$和$\psi$均$\ge 0$，右边至少为$-C\iint_K r_\varepsilon$，其中$K$是$\psi$的支撑集，且$C$与$\varepsilon$无关。

在$K$上，有$u_\varepsilon \to u$和$f(u)_\varepsilon \to f(u)$在$L^1$中成立（@prop:lsp-mollify；令$u = 0$远离$K$后），且$|f(u_\varepsilon) - f(u)| \le M|u_\varepsilon - u|$。所以$\iint_K r_\varepsilon \to 0$。同理，$\eta(u_\varepsilon) \to \eta(u)$和$q(u_\varepsilon) \to q(u)$在$L^1$中成立，且在$K$上成立。因此$\iint (\eta(u)\psi_t + q(u)\psi_x) \ge 0$。对@sec:pcs-entropy的$\eta_\delta$和$q_\delta$使用这一结论，并令$\delta \to 0$。这就是@eq:pcs-entropy。

第6步。设$x$是$g$的勒贝格点，设$c = g(x)$，$q = f'(c)$。对满足$x \notin N_t$的$t > 0$，令$p = \frac{x - y(x, t)}{t}$。由@thm:phj-hopf-lax，存在不依赖于$t$的$R$，使得$|p| \le R$。可取$R \ge |q|$。点$y = x - tp$优于点$x - tq$，所以
$$ t\big( L(p) - L(q) \big) \le G(x - tq) - G(x - tp) = \int_{x - tp}^{x - tq} g(y) \, dy \le ct(p - q) + \int_{x - Rt}^{x + Rt} |g(y) - c| \, dy . $$
由于$x$是勒贝格点，当$t \to 0$时，最后的积分为$o(t)$。所以$L(p) - cp \le L(q) - cq + o(1)$。函数$L(p) - cp$连续且严格凸，由@eq:pcs-l-prime，它在$p = q$处的导数为$0$。其唯一极小值点是$q$，因此当$t \to 0$时$p \to q$。故$u(x, t) = L'(p) \to L'(q) = g(x)$。

现在设$t_j \to 0$是任意序列。除测度为$0$的集合外，$x$是勒贝格点，且不属于任何$N_{t_j}$，所以$u(x, t_j) \to g(x)$。由控制收敛定理，$\int_{-R}^R |u(x, t_j) - g(x)| \, dx \to 0$。该序列是任意的，所以极限在$t \to 0$时存在。连同第5步，$u$是熵解；由@cor:pcs-unique，它是唯一的。
:::

界限@eq:pcs-one-sided比熵条件更强。它说明$u$可以任意快地下降，但上升斜率至多为$\frac{1}{\theta t}$。对于 Burgers 方程的波扇，斜率正好是$\frac1t$。这就是$U$的半凹性（@prop:phj-semiconcave）。该界限与数据无关，且@exr:pcs-oleinik1957表明它可以替代不等式@eq:pcs-entropy。

## 作为程序的公式

对 Burgers 方程，得到$u(x, t) = \frac{x - y}{t}$，其中$y$使$\frac{(x - y)^2}{2t} + G(y)$取最小值。我们在网格上搜索$y$。定理的第1部分可节省计算。若$y$在$x$各点的中点处已知，则其左侧的点只需用到$y$为止的网格，右侧的点只需用其余部分。

::: algorithm alg:pcs-lax-oleinik (用最小值求解)
1. 输入：在网格点$y_j$处$G$的值$G_j$，时间$t$，以及点$x_0 < x_1 < \dots$
2. 对列表的中点$x$，在当前范围内找出使$\frac{(x - y_j)^2}{2t} + G_j$最小的$y_j$
3. 令$u(x, t) = \frac{x - y_j}{t}$
4. 对列表左半部分，范围到$y_j$为止，执行步骤2和3；对右半部分，从$y_j$起，执行步骤2和3
:::

```go file=examples/N9/conservation/conservation.go region=search
var solve func(lo, hi, first, last int)
solve = func(lo, hi, first, last int) {
    if lo > hi {
        return
    }
    mid, best, at := (lo+hi)/2, math.Inf(1), first
    for j := first; j <= last; j++ {
        d := x[mid] - (y0 + float64(j)*h)
        if a := d*d/(2*t) + G[j]; a < best {
            best, at = a, j
        }
    }
    u[mid] = (x[mid] - (y0 + float64(at)*h)) / t
    solve(lo, mid-1, first, at)
    solve(mid+1, hi, at, last)
}
solve(0, len(x)-1, 0, len(G)-1)
```

有$N$个网格点和$N$个点$x$时，每层递归至多需$3N$步，约有$\log_2 N$层。对于$[0, 1]$上的数据$1$，在时刻$t = 4$，程序将激波定位在$x = 2\sqrt2$附近两个单元格以内。远离激波处，$h = \frac{1}{100}$的误差为$0.00125 = \frac{h}{2t}$，因为最优的$y$可能偏离网格半个单元格。

::: check chk:pcs-lax-oleinik
1. 对$f(u) = \frac12 u^2$和$g(x) = x$，计算$y(x, t)$和$u$。$u_x$有多大？
2. 对$g = 1$，求$U$及其最小值点：对$x < 0$和$g = 0$，$x > 0$。何处有两个最小值点？
3. 第5步在哪里用到$f$是凸的？在哪里用到$u$上升不快？
:::
