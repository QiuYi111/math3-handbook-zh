---
title: 阻尼牛顿法与牛顿减量
---

对罗森布罗克函数使用纯牛顿法，一步就把$f$从$4.73$增大到$1411.8$。解决方法是第6章的线搜索：保持牛顿步的方向，缩短步长，直到$f$下降得足够多。

::: proposition prop:qnwt-descent (牛顿步是一个下降方向)
如果$\nabla^2 f(x)$是正定的且$\nabla f(x) \ne 0$，那么牛顿步$p = -\nabla^2 f(x)^{-1} \nabla f(x)$是$f$在$x$处的下降方向（@def:gdes-descent-direction）。
:::

::: proof
一个正定矩阵的逆仍然是正定的。所以 $\nabla f(x)^{\mathsf T} p = - \nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x) < 0$。
:::

::: lean prop:qnwt-descent
:::

这是@def:gdes-descent-direction之后的注记中的情况$D = \nabla^2 f(x)^{-1}$。

## 牛顿减量

证明中的量$-\nabla f(x)^{\mathsf T} p$衡量$x$离极小值点有多远，而且这种衡量与坐标无关。

::: definition def:qnwt-decrement (牛顿减量)
设$\nabla^2 f(x)$正定。函数$f$在$x$处的**牛顿减量**是
$$ \lambda(x) = \big( \nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x) \big)^{1/2} . $$ {#eq:qnwt-decrement}
:::

::: lean def:qnwt-decrement
:::

记牛顿步为$p$，则$\lambda(x)^2 = -\nabla f(x)^{\mathsf T} p = p^{\mathsf T} \nabla^2 f(x) p$。所以$\lambda(x)$是牛顿步在由海森矩阵给出的范数$(v^{\mathsf T} \nabla^2 f(x) v)^{1/2}$下的长度。它具有仿射不变性：在$g(y) = f(Ay + b)$下，@prop:qnwt-affine-invariance的证明中的公式给出$\lambda_g(y) = \lambda_f(Ay + b)$（@exr:qnwt-affine-decrement）。

::: proposition prop:qnwt-decrement-bound (减量衡量差距) {lean="none: the second part needs Hessian bounds for functions of several variables, which Mathlib does not have"}
设$\nabla^2 f(x)$为正定矩阵。

1. 模型@eq:qnwt-model在$x$处取得最小值$f(x) - \frac12 \lambda(x)^2$。
2. 若对所有$y \in \mathbb{R}^n$有$\mu I \preceq \nabla^2 f(y) \preceq M I$，其中$0 < \mu \le M$，且$f^* = \min f$，则
$$ \frac{\mu}{2M} \lambda(x)^2 \le f(x) - f^* \le \frac{M}{2\mu} \lambda(x)^2 . $$
:::

::: proof
1. 模型的最小点是牛顿步$p$。由$\nabla f(x)^{\mathsf T} p = -\lambda^2$和$p^{\mathsf T} \nabla^2 f(x) p = \lambda^2$，模型在该处的值为$f(x) - \lambda^2 + \frac12 \lambda^2$。
2. 记$g = \nabla f(x)$和$H = \nabla^2 f(x)$。$H^{-1}$的特征值在$[1/M, 1/\mu]$中，所以$\lVert g \rVert^2 / M \le \lambda^2 \le \lVert g \rVert^2 / \mu$。由@prop:cvxf-hessian-bounds，$f$是强凸的，强凸参数为$\mu$，并且是 L-光滑的，常数为$M$。由不等式@eq:cvxf-pl得$f(x) - f^* \le \lVert g \rVert^2 / (2\mu) \le M \lambda^2 / (2\mu)$。在点$x - g/M$处应用下降引理（@thm:cvxf-descent-lemma）得$f^* \le f(x) - \lVert g \rVert^2 / (2M)$，所以$f(x) - f^* \ge \lVert g \rVert^2 / (2M) \ge \mu \lambda^2 / (2M)$。
:::

第一部分说明$\frac12 \lambda(x)^2$是模型预测的下降量。对于二次函数$f$，它恰好是准确的差距$f(x) - f^*$。因此，当$\frac12 \lambda(x)^2 \le \varepsilon$时方法停止。第二部分说明这个检验在$M/\mu$倍因子内成立，而自协调函数理论消除了这个因子（见下文）。

## 阻尼牛顿法

沿牛顿步，Armijo 条件@eq:gdes-armijo成为$f(x + tp) \le f(x) - \alpha t \lambda(x)^2$，因为$\nabla f(x)^{\mathsf T} p = -\lambda(x)^2$。回溯法先尝试$t = 1$，因此只要全牛顿步使$f$下降得足够多，方法就采用全步。

::: algorithm alg:qnwt-damped-newton (阻尼牛顿法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：$f$、它的梯度和海森矩阵、起点$x_0$、常数$\alpha \in (0, \frac12)$和$\beta \in (0, 1)$、容差$\varepsilon > 0$以及步数上限$n$。
1. 置$x = x_0$
2. 对$k = 0, 1, \dots, n - 1$执行：
3. | 用 Cholesky 分解求解$\nabla^2 f(x) \, p = -\nabla f(x)$，并置$\lambda^2 = -\nabla f(x)^{\mathsf T} p$
4. | 若 $\lambda^2 / 2 \le \varepsilon$: 返回 $x$
5. | 置$t = 1$
6. | 当$f(x + t p) > f(x) - \alpha t \lambda^2$时，重复：
7. | | 置$t = \beta t$
8. | 置$x = x + t p$
9. 返回 $x$
:::

`examples/C4/newton/`中的函数`Damped`的循环体为

```go file=examples/C4/newton/newton.go region=damped-newton
d, lam2, _ := Direction(p.Hess(x), g) // solve the Newton system by Cholesky
tr.Dec = append(tr.Dec, math.Sqrt(lam2))
if lam2/2 <= eps { // the decrement bounds f(x) − f*: stop
    break
}
t := 1.0
for p.F(axpy(x, t, d)) > fx-alpha*t*lam2 { // backtracking on the Newton step
    t *= beta
    tr.Evals++
}
x = axpy(x, t, d)
```

从$(-1.2, 1)$出发，取$\alpha = 10^{-4}$和$\beta = \frac12$，在罗森布罗克函数上第一步是全步，$f$从$24.2$降到$4.732$。第二步被缩短到$t = \frac18$。总共，该方法用了$21$步、$50$次$f$的取值，使梯度降到$10^{-8}$以下（`TestRosenbrock`）。这里及下文，取值次数包括代码中对$f$的每一次调用，也包括在同一点重复的调用。函数`Direction`也会平移非正定的海森矩阵，见@sec:qnwt-modified的说明。

## 两个阶段

Boyd 和 Vandenberghe [@boyd2004, 第9.5.3节] 的收敛理论把整个过程分为两个阶段。梯度较大时，每一步至少使$f$下降一个固定量。梯度一旦变小，就接受全步，收敛是二次的。

::: theorem thm:qnwt-damped (阻尼牛顿法的两个阶段) {lean="none: Mathlib has no convergence results for the damped Newton method"}
设$f \colon \mathbb{R}^n \to \mathbb{R}$属于$C^2$类，且设$0 < \mu \le M$和$L > 0$为常数，使得对所有$x, y \in \mathbb{R}^n$，
$$ \mu I \preceq \nabla^2 f(x) \preceq M I , \qquad \lVert \nabla^2 f(x) - \nabla^2 f(y) \rVert \le L \lVert x - y \rVert . $$
执行@alg:qnwt-damped-newton中的步骤，但不做停止检验，取$\alpha \in (0, \frac12)$和$\beta \in (0, 1)$，并令
$$ \eta = \min \big( 1, 3 (1 - 2\alpha) \big) \frac{\mu^2}{L} , \qquad \gamma = \alpha \beta \eta^2 \frac{\mu}{M^2} . $$
1. 如果 $\lVert \nabla f(x_k) \rVert \ge \eta$，那么 $f(x_{k+1}) \le f(x_k) - \gamma$。
2. 若$\lVert \nabla f(x_k) \rVert < \eta$，则线搜索取$t = 1$，且$\lVert \nabla f(x_{k+1}) \rVert < \eta$，
$$ \frac{L}{2\mu^2} \lVert \nabla f(x_{k+1}) \rVert \le \Big( \frac{L}{2\mu^2} \lVert \nabla f(x_k) \rVert \Big)^2 . $$
设$f^* = \min f$，$\varepsilon_0 = 2\mu^3 / L^2$，$0 < \varepsilon \le \varepsilon_0 / 2$。则对每个$k$，都至少有$f(x_k) - f^* \le \varepsilon$。
$$ \frac{f(x_0) - f^*}{\gamma} + \log_2 \log_2 \frac{\varepsilon_0}{\varepsilon} . $$ {#eq:qnwt-count}
:::

证明的思路如下，细节留给@exr:qnwt-damped-proof。记$g = \nabla f(x_k)$，以$p$表示牛顿步，并记$\lambda = \lambda(x_k)$。

1. 由界$\nabla^2 f \preceq M I$和$\lVert p \rVert^2 \le \lambda^2 / \mu$，得$f(x_k + tp) \le f(x_k) - t \lambda^2 + \frac{M}{2\mu} t^2 \lambda^2$。所以每个$t \le \mu / M$都通过 Armijo 检验，回溯停止时$t \ge \beta \mu / M$成立。下降量至少为$\alpha \beta (\mu / M) \lambda^2 \ge \alpha \beta \mu \lVert g \rVert^2 / M^2 \ge \gamma$。
2. 沿射线对海森矩阵的 Lipschitz 界给出$f(x_k + p) \le f(x_k) - \lambda^2 \big( \frac12 - \frac{L \lambda}{6 \mu^{3/2}} \big)$。当$\lVert g \rVert < \eta$时，括号内至少为$\alpha$，所以$t = 1$通过。再得$\nabla f(x_k + p) = \int_0^1 \big( \nabla^2 f(x_k + sp) - \nabla^2 f(x_k) \big) p \, ds$，其范数至多为$\frac{L}{2} \lVert p \rVert^2 \le \frac{L}{2\mu^2} \lVert g \rVert^2$。
3. 由于$f$下降，第一部分至多持续$(f(x_0) - f^*)/\gamma$步。之后第二部分永远成立，量$\frac{L}{2\mu^2} \lVert g \rVert$每步平方，开始时至多为$\frac12$，而@eq:cvxf-pl把它变成对$f(x_k) - f^*$的界。

@eq:qnwt-count的第二项很小：当$\varepsilon = 10^{-20} \varepsilon_0$时，它约为$6.1$。第一项不能很好地起指导作用。常数$\mu$、$M$和$L$依赖于坐标，而该方法不依赖于坐标（@prop:qnwt-affine-invariance），并且$\gamma$通常很小。对于自协调函数，其限制$\varphi$在每条直线上满足$\lvert \varphi''' \rvert \le 2 (\varphi'')^{3/2}$，同样的两个阶段成立，其中$\gamma$仅依赖于$\alpha$和$\beta$ [@boyd2004，第9.6节]，[@nesterov2018]。第9章使用了这一理论。

## 运行过程中的两个阶段

设$f(x, y) = \log (e^{x + y} + e^{-x} + e^{-y})$，严格凸，其最小值点为$(0, 0)$和$f^* = \log 3$。远离原点时，一个指数项占主导，Hessian 近似为$0$。在$(10, 2)$处，牛顿步的长度为$8.9 \cdot 10^8$。结合$\alpha = \frac14$和$\beta = \frac12$，回退法将其缩减至$t = 2^{-26}$，下一个点为$(-1.87, 7.93)$。这些步长是
$$ 2^{-26}, \; 2^{-15}, \; \tfrac18, \; 1, \; 1, \; 1, \; 1 , $$
递减量 $\lambda(x_k)$ 为 $1.996 \cdot 10^4$、$367.2$、$2.952$、$0.6347$、$0.1782$、$0.008457$、$2.56 \cdot 10^{-5}$ 和 $2.32 \cdot 10^{-10}$（`TestDampedPhases`）。从 $k = 3$ 起，为 $\lambda(x_{k+1}) \le \lambda(x_k)^2$。该函数在整个 $\mathbb{R}^2$ 上并非强凸，因此如原文所述定理不适用，但 @fig:qnwt-damped 展示了两个阶段。从 $(6, 6)$ 开始的纯牛顿法跃迁至约 $(-7.3 \cdot 10^6, -7.3 \cdot 10^6)$。

::: figure fig:qnwt-damped {fig=c4-qnwt-damped width=0.8}
阻尼牛顿法在对数尺度上的牛顿降阶量$\lambda(x_k)$，其目标函数为$\log (e^{x + y} + e^{-x} + e^{-y})$，参数为$\alpha = \frac14$和$\beta = \frac12$，从三个初始点出发。空心点标记从$x_k$处发生截断的步（$t < 1$）。虚线标记从$(10, 2)$出发的那次运行的纯牛顿阶段的起点。从$(6, 6)$开始，步长为$2^{-20}$、$\frac14$、$1$、$1$；从$(-8, 4)$开始，步长为$2^{-12}$、$\frac12$、$1$、$1$、$1$。
:::

::: check chk:qnwt-damped
设 $f(x) = x - \log x$，其中 $x \le 0$ 时取 $f(x) = +\infty$。在 $x_0 = 3$ 处，计算牛顿步长和 $\lambda(x_0)$。找出带参数 $\alpha = \frac14$ 和 $\beta = \frac12$ 的回退法所接受的步长 $t$。在新点 $x_1$ 处，比较 $\frac12 \lambda(x_1)^2$ 与 $f(x_1) - f^*$。
:::
