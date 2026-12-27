---
title: 修正牛顿法和信赖域方法
---

远离非凸函数 $f$ 的极小值点时，Hessian 矩阵可能有负特征值，牛顿系统 @eq:qnwt-newton-system 可能指向鞍点或极大值点。一种修正方法改变矩阵，另一种修正方法限制步长。

## 不定Hessian矩阵

设 $f(x, y) = \frac14 x^4 - \frac12 x^2 + \frac12 y^2$。则 $\nabla f = (x^3 - x, y)$，$\nabla^2 f = \operatorname{diag}(3x^2 - 1, 1)$。极小值点位于 $(\pm 1, 0)$，此时 $f = -\frac14$；而 $(0, 0)$ 是鞍点，其 Hessian 矩阵为 $\operatorname{diag}(-1, 1)$。

在$(0.3, 1)$处，梯度是$(-0.273, 1)$，Hessian 矩阵是$\operatorname{diag}(-0.73, 1)$，它是不定的。牛顿步$p = (-0.3740, -1)$落在$(-0.0740, 0)$处，紧邻鞍点：在$x$方向上，模型具有负曲率，该步走向其最大值。用$0.73$代替$-0.73$时，得到步长$(0.3740, -1)$，方向指向极小值点$(1, 0)$（@fig:qnwt-indefinite）。

::: figure fig:qnwt-indefinite {fig=c4-qnwt-indefinite width=0.8}
$f$的水平曲线，对应 $f = -0.2$、$-0.1$、$0$、$0.2$ 和 $0.6$；曲线 $f = 0$ 是一条经过鞍点（空心点）的八字形曲线。从 $(0.3, 1)$ 出发，牛顿步到达 $(-0.074, 0)$，修正步到达 $(0.674, 0)$。
:::

这里 $p$ 仍然是下降方向。在 $(0.3, 0.1)$ 处则不是：那里 $p = (-0.3740, -0.1)$，且 $\nabla f^{\mathsf T} p = 0.102 - 0.01 > 0$，所以任何线搜索都无济于事。

## 三种修正方法

记 $H = \nabla^2 f(x_k)$，$g = \nabla f(x_k)$。每种修正方法都把 $H$ 换成一个正定的 $\tilde H$，并取 $p = -\tilde H^{-1} g$，由 @prop:qnwt-descent 可知它是一个下降方向。@alg:qnwt-damped-newton 的线搜索保持不变。

1. 平移。使用 $\tilde H = H + \tau I$，其中 $\tau > -\lambda_{\min}(H)$。函数 `Direction` 依次尝试 $\tau = 0$、$10^{-3}$、$10^{-2}, \dots$，直到 Cholesky 分解成功：

```go file=examples/C4/newton/newton.go region=direction
L, ok := Cholesky(H)
for t := 1e-3; !ok; t *= 10 { // H is not positive definite: shift it
    tau = t
    L, ok = Cholesky(shift(H, tau))
}
```

在该例中，$\tau = 1$ 是第一个成功的取值（`TestIndefinite`），此时 $\tilde H = \operatorname{diag}(0.27, 2)$，$p = (1.011, -0.5)$。每次尝试都要做一次 Cholesky 分解，约需 $n^3/3$ 次运算。$\tau$ 很大时，得到近似为 $-g/\tau$ 的短梯度步。

2. 修正 Cholesky 方法。Gill 与 Murray 的方法运行一次 @alg:cholesky，并把过小的主元逐次增大。它给出 $L L^{\mathsf T} = H + E$，其中对角矩阵 $E \succeq 0$；当 $H$ 安全正定时，$E = 0$ [@nocedal2006，第3.4节]。

3. 特征值。由@thm:spectral-real，$H = Q \operatorname{diag}(\lambda_i) Q^{\mathsf T}$，其中 $Q$ 为正交矩阵。取 $\tilde H = Q \operatorname{diag}(\max(\lvert \lambda_i \rvert, \delta)) Q^{\mathsf T}$，其中 $\delta > 0$ 很小。沿负特征值的特征向量方向，步长现在向下行。在该例中，只要 $\delta \le 0.73$，就得到 $\operatorname{diag}(0.73, 1)$。

在 Hessian 矩阵正定的极小值点附近，三种修正都不改变 $H$，所以 @thm:qnwt-local-quadratic 仍然适用。

## 信赖域

线搜索先选择一个方向，再确定长度。信赖域方法先对长度进行限制，然后在该限制范围内最小化模型。

::: definition def:qnwt-trust-region (信赖域方法)
设$f$二阶连续可导，设$B_k$为对称矩阵，例如$\nabla^2 f(x_k)$，并设$m_k(p) = f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} B_k p$。固定$\eta \in [0, \frac14)$和$\Delta_{\max} > 0$。给定$\Delta_k \in (0, \Delta_{\max}]$，**信赖域方法**取$p_k$作为近似解，它是下列问题的解：
$$ \min_p \; m_k(p) \quad \text{subject to} \quad \lVert p \rVert \le \Delta_k , $$ {#eq:qnwt-tr-sub}
满足$m_k(p_k) < m_k(0)$，并计算实际下降量与预测下降量之比
$$ \rho_k = \frac{f(x_k) - f(x_k + p_k)}{m_k(0) - m_k(p_k)} . $$ {#eq:qnwt-ratio}
若$\rho_k > \eta$，则令$x_{k+1} = x_k + p_k$；否则令$x_{k+1} = x_k$。若$\rho_k < \frac14$，令$\Delta_{k+1} = \Delta_k / 4$；若$\rho_k > \frac34$且$\lVert p_k \rVert = \Delta_k$，令$\Delta_{k+1} = \min(2 \Delta_k, \Delta_{\max})$；否则令$\Delta_{k+1} = \Delta_k$。
:::

::: lean def:qnwt-trust-region
:::

球$\lVert p \rVert \le \Delta_k$是信赖域。它是紧集，因此即使$B_k$是不定的，@eq:qnwt-tr-sub也有极小值点。比值接近$1$说明模型在球上表现好，比值小说明模型表现差。

## Cauchy点

最省计算的有效步，是沿$-g$在球内最小化模型的步。以下记$g = \nabla f(x_k) \ne 0$、$B = B_k$、$\Delta = \Delta_k$、$m(p) = g^{\mathsf T} p + \frac12 p^{\mathsf T} B p$，并省略常数项$f(x_k)$。

::: proposition prop:qnwt-cauchy-point (Cauchy点) {lean="none: Mathlib has no trust region results, and the case analysis of the one dimensional model is long"}
设$B$对称，$g \ne 0$和$\Delta > 0$。若$g^{\mathsf T} B g \le 0$，则令$\tau = 1$，否则令$\tau = \min \big( \lVert g \rVert^3 / (\Delta \, g^{\mathsf T} B g), 1 \big)$。则Cauchy点$p^C = -\tau (\Delta / \lVert g \rVert) \, g$在区间$\{ -s g / \lVert g \rVert : 0 \le s \le \Delta \}$上最小化$m$，且
$$ m(0) - m(p^C) \ge \frac12 \lVert g \rVert \min \Big( \Delta, \frac{\lVert g \rVert}{\lVert B \rVert} \Big) , $$ {#eq:qnwt-cauchy-decrease}
其中若$B = 0$，最小值为$\Delta$。
:::

::: proof
设$u = g / \lVert g \rVert$和$c = u^{\mathsf T} B u$，所以$\lvert c \rvert \le \lVert B \rVert$和$\varphi(s) = m(-s u) = -s \lVert g \rVert + \frac12 c s^2$。

情况一：$c \le 0$。则$\varphi$在$[0, \Delta]$上递减，其最小值点为$s = \Delta$（$\tau = 1$），下降量为$\Delta \lVert g \rVert - \frac12 c \Delta^2 \ge \Delta \lVert g \rVert$。

情况2：$c > 0$。抛物线$\varphi$的极小值点在$s^* = \lVert g \rVert / c = \lVert g \rVert^3 / g^{\mathsf T} B g$。若$s^* \le \Delta$，则$s^* = \tau \Delta$，下降量为$\lVert g \rVert^2 / (2c) \ge \lVert g \rVert^2 / (2 \lVert B \rVert)$。若$s^* > \Delta$，则$\tau = 1$，$\varphi$在$[0, \Delta]$上递减，且$c \Delta < \lVert g \rVert$，所以下降量为$\Delta \lVert g \rVert - \frac12 c \Delta^2 > \frac12 \Delta \lVert g \rVert$。

每种情况都得到@eq:qnwt-cauchy-decrease。
:::

## 狗腿

设$B$为正定矩阵。模型在牛顿点$p^B = -B^{-1} g$处取得最小值，并沿$-g$到达$p^U = -(g^{\mathsf T} g / g^{\mathsf T} B g) \, g$。狗腿路径从$0$到$p^U$，然后直线延伸至$p^B$。若$\lVert p^B \rVert \le \Delta$成立，则狗腿步为$p^B$；若$\lVert p^U \rVert \ge \Delta$成立，则为Cauchy点$-\Delta g / \lVert g \rVert$；否则为路径离开球体的点$p^U + s (p^B - p^U)$$0 < s < 1$（即@fig:qnwt-trust-region）。

第二段上，$m$是关于$s$的凸二次函数，它在$s = 1$处的导数为$\nabla m(p^B)^{\mathsf T} (p^B - p^U) = 0$。因此，$m$沿该路径下降，狗腿步使模型下降的量至少与Cauchy点一样多。沿路径范数递增（见@nocedal2006，引理4.2），所以路径只离开球一次。函数`Dogleg`是

```go file=examples/C4/newton/newton.go region=dogleg
cauchy := func() []float64 { // the minimizer of the model along −g in the ball
    tau := 1.0
    if gBg > 0 {
        tau = math.Min(gn*gn*gn/(delta*gBg), 1)
    }
    return axpy(make([]float64, len(g)), -tau*delta/gn, g)
}
L, ok := Cholesky(B)
if !ok {
    return cauchy()
}
minus := axpy(make([]float64, len(g)), -1, g)
pB := CholSolve(L, minus) // the Newton step
if convex.Norm2(pB) <= delta {
    return pB
}
pU := axpy(make([]float64, len(g)), -gn*gn/gBg, g) // the minimizer along −g
if convex.Norm2(pU) >= delta {
    return cauchy()
}
// the point where the segment from pU to pB leaves the ball: |pU + s (pB − pU)| = delta
dd := axpy(pB, -1, pU)
a, b, c := convex.Dot(dd, dd), 2*convex.Dot(pU, dd), convex.Dot(pU, pU)-delta*delta
s := (-b + math.Sqrt(b*b-4*a*c)) / (2 * a)
return axpy(pU, s, dd)
```

::: figure fig:qnwt-trust-region {fig=c4-qnwt-trust-region width=0.8}
$g = (-1.5, -2)$、$B = \operatorname{diag}(1, 4)$和$\Delta = 1.1$下的狗腿路径，以及模型在$p^B = (1.5, 0.5)$附近的等高线。点$p^U = (0.514, 0.685)$在球内，所以它是Cauchy点。在狗腿点$(0.916, 0.610)$处模型值为$-1.430$，而$p^U$处为$-1.070$。
:::

## 算法

::: algorithm alg:qnwt-trust-region (狗腿信赖域方法) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
输入：带梯度和Hessian的$f$，起点$x_0$，半径$0 < \Delta_0 \le \Delta_{\max}$、$\eta \in [0, \frac14)$以及容差$\varepsilon$。
1. 设定$x = x_0$和$\Delta = \Delta_0$
2. 当$\lVert \nabla f(x) \rVert \ge \varepsilon$时：
3. | 令$g = \nabla f(x)$、$B = \nabla^2 f(x)$，并令$p$为狗腿步（若$B$不是正定的，则为Cauchy点）
4. | 令$\rho = (f(x) - f(x + p)) / (m(0) - m(p))$
5. | 若$\rho < \frac14$，设$\Delta = \Delta / 4$；若$\rho > \frac34$且$\lVert p \rVert = \Delta$，设$\Delta = \min(2 \Delta, \Delta_{\max})$
6. | 若 $\rho > \eta$，则设 $x = x + p$
7. 返回 $x$
:::

函数`TrustRegion`在`examples/C4/newton/`中依照算法逐行执行。

在罗森布罗克函数@eq:kkt-rosenbrock上，使用$(-1.2, 1)$，结合$\Delta_0 = 1$、$\Delta_{\max} = 10$和$\eta = 0.1$，使得$\lVert \nabla f \rVert$在$24$次迭代内（包含被拒绝的迭代）低于$10^{-8}$，而阻尼牛顿法`TestRosenbrock`则需要$21$次。

该理论仅需柯西下降性质。设$f$在$x_0$的水平集附近有界且梯度满足利普希茨条件，且$\lVert B_k \rVert$有界。每一步将模型减少一个固定的@eq:qnwt-cauchy-decrease比例，如同狗腿法一样。则$\liminf_k \lVert \nabla f(x_k) \rVert = 0$对$\eta = 0$成立，且$\lim_k \lVert \nabla f(x_k) \rVert = 0$对$\eta > 0$成立[@nocedal2006，定理4.5和4.6]。在极小点处海森矩阵正定附近，该方法采取完整的牛顿步并实现二次收敛[@nocedal2006，第4.4节]。

::: check chk:qnwt-modified
对于模型@fig:qnwt-trust-region与$\Delta = 0.5$的模型，狗腿路径在哪个步骤进行？将其模型值与边界@eq:qnwt-cauchy-decrease比较。
:::
