---
title: 障碍与中心路径
---

罚函数允许迭代点离开可行集，再把它们拉回来。障碍函数让迭代点留在可行集内：它加一项，在集合内有限，在边界处无界增长。考虑只有不等式约束的问题@eq:kkt-problem，
$$ \text{minimize } f(x) \quad \text{subject to} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , $$ {#eq:ipm-problem}
其中$f$和$g_i$是凸的且二次可微。假设Slater条件（@def:kkt-slater）成立：集合$D^\circ = \{ x : g_i(x) < 0 \text{ for all } i \}$非空。也可以加上等式约束$Ax = b$，它们作为每个子问题的约束保留。

::: definition def:ipm-log-barrier (对数障碍)
**约束@eq:ipm-problem的对数障碍**为
$$ \varphi(x) = - \sum_{i=1}^m \log \big( -g_i(x) \big) \quad \text{for } x \in D^\circ , $$
而对其他$x$，$\varphi(x) = +\infty$。对于多面体$Ax \le b$，若$A$的各行为$a_i^{\mathsf T}$，则它是$\varphi(x) = -\sum_i \log (b_i - a_i^{\mathsf T} x)$。
:::

::: lean def:ipm-log-barrier
:::

数$s_i = b_i - a_i^{\mathsf T} x$是约束$i$的松弛量。当$x$移向边界上的点时，某个松弛量趋于$0$，并且$\varphi(x) \to +\infty$。

::: proposition prop:ipm-barrier-convex (障碍函数是凸的) {lean="none: the Hessian formulas and the test for strict convexity need second derivatives in several variables, which Mathlib does not give in matrix form"}
1. 如果每个$g_i$是凸的，则$\varphi$在$D^\circ$上是凸的，且
$$ \nabla \varphi = \sum_{i=1}^m \frac{\nabla g_i}{-g_i} , \qquad \nabla^2 \varphi = \sum_{i=1}^m \frac{\nabla g_i \nabla g_i^{\mathsf T}}{g_i^2} + \sum_{i=1}^m \frac{\nabla^2 g_i}{-g_i} . $$
2. 对于多面体，$\nabla^2 \varphi(x) = A^{\mathsf T} S^{-2} A$，其中$S = \operatorname{diag}(s_1, \dots, s_m)$；并且$\varphi$严格凸当且仅当$A$的秩为$n$。
:::

::: proof
1. 函数$u \mapsto -\log(-u)$在$(-\infty, 0)$上是凸且递增的，所以根据复合规则（@prop:cvxf-composition），每一项都是凸的。公式由链式法则得到。2. 这里$\nabla g_i = a_i$且$\nabla^2 g_i = 0$，所以$v^{\mathsf T} \nabla^2 \varphi(x) v = \sum_i (a_i^{\mathsf T} v)^2 / s_i^2$。它恰好当$Av = 0$时为零。
:::

对于区间$[0, 1]$，写成$-x \le 0$和$x - 1 \le 0$后，障碍函数为$\varphi(x) = -\log x - \log(1 - x)$。它的极小点$\frac12$是对数意义下离两端最远的点。

## 中心路径

障碍法把@eq:ipm-problem替换成最小化$t f + \varphi$的问题，其中参数$t > 0$。较小的$t$使障碍项起主导作用，较大的$t$使目标函数起主导作用。

::: definition def:ipm-central-path (中心路径)
对$t > 0$，设$x^*(t)$为$t f + \varphi$的极小点（若存在且唯一）。曲线$t \mapsto x^*(t)$是@eq:ipm-problem的**中心路径**。$\varphi$的极小点若存在，就是$D^\circ$的解析中心。
:::

::: lean def:ipm-central-path
:::

对于“在$[0, 1]$上最小化$x$”，条件$t - 1/x + 1/(1 - x) = 0$即方程$t x^2 - (t + 2) x + 1 = 0$，它在$(0, 1)$中的根是
$$ x^*(t) = \frac{t + 2 - \sqrt{t^2 + 4}}{2t} . $$
所以$x^*(1) = (3 - \sqrt5)/2 \approx 0.382$，$x^*(4) \approx 0.191$，$x^*(16) \approx 0.0586$；当$t$较大时$x^*(t) \approx 1/t$（`TestBarrierInterval`）。@fig:ipm-barrier展示了函数$t x + \varphi(x)$。

::: figure fig:ipm-barrier {fig=c4-ipm-barrier width=0.8}
灰色曲线是$[0, 1]$的障碍函数$\varphi(x) = -\log x - \log(1 - x)$，以及$t x + \varphi(x)$对应$t = 1$、$4$和$16$时的函数。这些点标出它们的最小点$x^*(t) \approx 0.382$、$0.191$和$0.0586$；随着$t$增大，这些点移向解$0$。
:::

::: proposition prop:ipm-central-path-exists (有界多面体的中心路径) {lean="none: the existence of the minimizer needs a long argument on the growth of the barrier near the boundary"}
设$P = \{ x : Ax \le b \}$有界，且存在一点满足$Ax < b$。则对任意$c \in \mathbb{R}^n$和$t > 0$，函数$t \langle c, x \rangle + \varphi(x)$恰有一个最小点。因此，“在$P$上最小化$\langle c, x \rangle$”的中心路径存在，解析中心也存在。
:::

::: proof
若$Ad = 0$成立且$d \ne 0$，则$P$包含过$P$中一点、方向为$d$的直线，于是$P$无界。因此$A$的秩为$n$，且$F = t \langle c, \cdot \rangle + \varphi$由@prop:ipm-barrier-convex严格凸，所以它至多有一个最小点。设$x_0$是满足$Ax_0 < b$的一点。线性项在紧集$P$上有界，且在$P$的边界上$\varphi \to +\infty$。因此集合$\{ x : F(x) \le F(x_0) \}$远离边界；它闭且有界，$F$在其上取得最小值。
:::

当可行集有界且$t f + \varphi$严格凸时，同样的证明适用于凸函数$f$和$g_i$。@fig:ipm-central-path展示了平面上线性规划的中心路径。

::: figure fig:ipm-central-path {fig=c4-ipm-central-path width=1}
“在约束$x, y \ge 0$、$x + 2y \le 4$和$3x + y \le 6$下最小化$-(x + y)$”的中心路径。它从$(0.683, 0.724)$附近的解析中心出发，终止于解$(\frac85, \frac65)$。闭合曲线是$t f + \varphi = \min (t f + \varphi) + d$在$d = 0.5$、$2$和$5$时的等值线，它们围绕点$x^*(t)$，分别对应$t = 1$、$4$和$16$。
:::

## 中心路径上的间隙

中心路径上的每个点都对应第四章对偶问题的一个点，因此也对应一个误差界。

::: theorem thm:ipm-central-path-gap (中心路径上的间隙)
设$f$和$g_i$凸且可微，$x^*(t)$最小化$t f + \varphi$。令$\lambda_i^*(t) = -1/\big(t \, g_i(x^*(t))\big)$。则$\lambda^*(t) > 0$，其对偶函数@eq:ldual-dual-function的值为
$$ q(\lambda^*(t)) = f(x^*(t)) - \frac{m}{t} , $$
并且$f(x^*(t)) - p^* \le m/t$。
:::

::: lean thm:ipm-central-path-gap
:::

证明分三步进行；@exr:ipm-central-path-gap-proof要求给出细节，并加入等式约束。

1. $t f + \varphi$的梯度在$x^*(t)$处为$0$。除以$t$：得$\nabla f + \sum_i \lambda_i^*(t) \nabla g_i = 0$。
2. 拉格朗日函数$f + \sum_i \lambda_i^*(t) g_i$是凸函数，在$x^*(t)$处梯度为零，所以$x^*(t)$是它的最小点，且$q(\lambda^*(t)) = f(x^*(t)) + \sum_i \lambda_i^*(t) g_i(x^*(t)) = f(x^*(t)) - m/t$。
3. 弱对偶性（@thm:ldual-weak）给出$q(\lambda^*(t)) \le p^*$。

点对$(x^*(t), \lambda^*(t))$满足KKT条件@eq:kkt-conditions，只是互补松弛条件$\lambda_i g_i = 0$被放宽为$\lambda_i g_i = -1/t$。当$t \to \infty$时，放宽后的条件趋近于原条件。对于“在$[0, 1]$上最小化$x$”的问题，界限是$2/t$。对于@fig:ipm-central-path中的规划问题，界限是$4/t$；图中的规划还验证了点对$(x^*(t), \lambda^*(t))$的间隙等于$4/t$。

## 障碍法

界限$m/t$提示了该方法：对某个$t$求中心，把$t$乘一个倍数，再从上一个点出发重新求中心。

::: algorithm alg:ipm-barrier (障碍法) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：严格可行的$x$，初始参数$t_0 > 0$，倍数$\kappa > 1$，容差$\varepsilon > 0$。
1. 令$t = t_0$
2. 重复：
3. | 中心化：从$x$出发，用阻尼牛顿法最小化$t f + \varphi$，并将$x$设为最小点
4. | 若 $m/t < \varepsilon$: 返回 $x$
5. | 令$t = \kappa t$
:::

`examples/C4/interior/`中的函数`Barrier`的循环体

```go file=examples/C4/interior/barrier.go region=barrier
tr := newton.Damped(Centering(f, g, t), x, 0.01, 0.5, 1e-5, 500) // centering step
x = tr.X
out = append(out, Center{t, x, m / t, len(tr.Steps)})
if m/t < eps { // the duality gap is at most m/t
    return out
}
t *= kappa
```

当$\frac12 \lambda(x)^2 \le 10^{-5}$时停止中心化，其中@def:qnwt-decrement是牛顿减量。阻尼牛顿法始终不会离开$D^\circ$，因为在其外$\varphi = +\infty$，且回退会缩短任何会使其离开的步。

::: corollary cor:ipm-barrier-count (中心化步数) {lean="none: the claim is about runs of the barrier method, which has no Lean version in Mathlib"}
设对@alg:ipm-barrier的每次中心化都精确进行，且$m / (t_0 \varepsilon) \ge 1$。则该方法经过$k + 1$次中心化后停止，其中$k$是使$m/(t_0 \kappa^k) < \varepsilon$成立的最小整数，即$k = \lfloor \log(m/(t_0 \varepsilon)) / \log \kappa \rfloor + 1$。它返回的点满足$f(x) - p^* < \varepsilon$。
:::

::: proof
经过$j + 1$次中心化后，参数为$t_0 \kappa^j$，第4步的检验比较$m/(t_0 \kappa^j)$与$\varepsilon$。$f(x) - p^*$的界为@thm:ipm-central-path-gap。
:::

对于从$t_0 = 1$出发的“在$[0, 1]$上最小化$x$”，取$\kappa = 2$和$\varepsilon = 10^{-3}$，该推论给出$k = \lfloor \log_2 2000 \rfloor + 1 = 11$，该方法需要$12$次中心化步（`TestBarrierInterval`）。中心化次数随$\kappa$增大而减少，但每次中心化都从离目标更远的地方开始，需要更多牛顿步。@sec:ipm-self-concordance给出单次中心化的牛顿步数界，@exr:ipm-barrier-counts-compute衡量这一取舍。

该方法需要严格可行的初始点。若不知道这样的点，第一阶段的求解方法为：从任意$x$和较大的$s$出发，求解“最小化$s$，满足$g_i(x) \le s$”，一旦$s < 0$就停止 [@boyd2004，第11.4节]。

::: check chk:ipm-barrier
对“最小化$x + y$，满足$\lvert x \rvert \le 1$和$\lvert y \rvert \le 1$”，用$m = 4$个不等式表示，求中心路径$x^*(t)$。检验$t = 1$处的界$f(x^*(t)) - p^* \le 4/t$，并证明当$t$很大时，$x^*(t) + (1, 1)$约为$(1/t, 1/t)$。
:::
