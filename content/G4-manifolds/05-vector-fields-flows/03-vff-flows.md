---
title: 流
---

每个点$p$都有最大积分曲线$\gamma_p$。现在让起点也变化。沿所有曲线经过同一时间$t$，就同时移动了$M$的点，正如地球自转同时移动地球上的所有点。

::: definition def:vff-flow (流) {lean="none: Mathlib has integral curves, but not the maximal flow of a vector field"}
设$X$是$M$上的光滑向量场，其最大积分曲线为$\gamma_p \colon J_p \to M$。$X$的**流定义域**是集合
$$ \mathcal{D} = \{ (t, p) \in \mathbb{R} \times M : t \in J_p \} , $$
$X$的**最大流**是映射$\theta \colon \mathcal{D} \to M$，$\theta(t, p) = \gamma_p(t)$。我们称之为**向量场的流**，并记作$\theta_t(p) = \theta(t, p)$。对每个$t$，映射$\theta_t$定义在集合$M_t = \{ p \in M : (t, p) \in \mathcal{D} \}$上。
:::

曲线$t \mapsto \theta_t(p)$是$\gamma_p$，且$\theta_0 = \mathrm{id}_M$。两个例子展示了$\mathcal{D}$在@fig:vff-flow-domain中的形状。对于区间$M = (0, 1)$上的场$\partial/\partial x$，过$x$的曲线是$t \mapsto x + t$（只要它仍在$(0, 1)$内）。因此$J_x = (-x, 1 - x)$，且$\mathcal{D}$是斜带$-x < t < 1 - x$。对于$\mathbb{R}$上的$x^2 \, \partial/\partial x$，@eq:vff-escape给出区域$tx < 1$上的$\theta_t(x) = x/(1 - tx)$。

::: figure fig:vff-flow-domain {fig=g4-vff-flow-domain width=1.0}
$(t, x)$平面中的两个流定义域$\mathcal{D}$。(a) $(0, 1)$上的场$\partial/\partial x$：带$-x < t < 1 - x$。(b) $\mathbb{R}$上的场$x^2 \, \partial/\partial x$：双曲线$tx = 1$两支之间的区域$tx < 1$。每个面板中的水平线段是一条最大积分曲线的定义域$J_x$。
:::

在两个例子中，$\mathcal{D}$是开集，且包含直线$t = 0$。在其有定义的范围内，流满足群律。

::: lemma lem:vff-group-law (群律) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$p \in M$，$s \in J_p$，且设$q = \theta_s(p)$。则$J_q = J_p - s = \{ t - s : t \in J_p \}$，且对$t \in J_q$有$\theta_t(q) = \theta_{s + t}(p)$。
:::

::: proof
曲线$\gamma(t) = \gamma_p(s + t)$（$t \in J_p - s$）从$q$出发，速度为$\gamma_p'(s + t) = X_{\gamma(t)}$。因此它是从$q$出发的积分曲线。由@thm:vff-integral-curves，有$J_p - s \subseteq J_q$，且$\gamma = \gamma_q$在$J_p - s$上成立。同理，曲线$t \mapsto \gamma_q(t - s)$是从$p$出发的积分曲线，因为由第一部分有$\gamma_q(-s) = p$。所以$J_q + s \subseteq J_p$，且两区间一致。
:::

## 对初值的光滑依赖性

流对$p$和$t$都是光滑的。这需要解对初值的光滑依赖性。N3证明了解对初值的连续依赖性（@thm:cmap-dependence）。这种光滑依赖性是N4的一个定理（@cor:dep-ck），我们在此陈述而不加证明；[@lee2013, 附录D]也给出了证明。

::: lemma lem:vff-smooth-dependence (对初值的光滑依赖性) {lean="none: the proof is long and is left to a later pass"}
设$F \colon W \to \mathbb{R}^n$在开集$W \subseteq \mathbb{R}^n$上光滑，且设$\mathbf{x}_0 \in W$。存在$\varepsilon > 0$、$W$中的开集$V \ni \mathbf{x}_0$以及光滑映射$\Phi \colon (-\varepsilon, \varepsilon) \times V \to W$，使得对每个$\mathbf{x} \in V$，曲线$t \mapsto \Phi(t, \mathbf{x})$满足$\mathbf{y}' = F(\mathbf{y})$，$\mathbf{y}(0) = \mathbf{x}$。
:::

$\Phi$的连续性已由在两个问题中应用同一个场的@thm:cmap-dependence得出：起点分别为$\mathbf{x}$和$\mathbf{z}$时，@lem:vff-cutoff的截断问题的两个解满足$|\Phi(t, \mathbf{x}) - \Phi(t, \mathbf{z})| \le |\mathbf{x} - \mathbf{z}| \, e^{L|t|}$。导数$D_{\mathbf{x}} \Phi$满足线性化方程$\mathbf{Y}' = DF(\Phi) \, \mathbf{Y}$，N4中的证明表明差商收敛于它。

## 流的基本定理

::: theorem thm:vff-fundamental-flows (流的基本定理) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
设$X$是$M$上的光滑向量场，其流定义域为$\mathcal{D}$，最大流为$\theta$。

1. $\mathcal{D}$在$\mathbb{R} \times M$中是开集且包含$\{0\} \times M$，并且$\theta \colon \mathcal{D} \to M$是光滑的。
2. 对每个$t$，集合$M_t$是开集，且$\theta_t$是$M_t$到$M_{-t}$的微分同胚，其逆为$\theta_{-t}$。
3. 如果$p \in M_s$，且$\theta_s(p) \in M_t$，那么$p \in M_{s + t}$，且$\theta_t(\theta_s(p)) = \theta_{s + t}(p)$。
4. 对$p \in M_t$，有$d(\theta_t)_p(X_p) = X_{\theta_t(p)}$。
:::

::: proof
第3项是@lem:vff-group-law。我们先证明第1项。

*局部流。*设$q \in M$。在$q$处的坐标卡$(U, \varphi)$中，对分量$\hat{X}$应用@lem:vff-smooth-dependence。它给出$\varepsilon > 0$、开集$U_0 \ni q$以及在$(-\varepsilon, \varepsilon) \times \varphi(U_0)$上的光滑映射$\Phi$。对$p \in U_0$，曲线$t \mapsto \varphi^{-1}(\Phi(t, \varphi(p)))$是从$p$出发的积分曲线。由@thm:vff-integral-curves知，它是$\gamma_p$的限制。因此$(-\varepsilon, \varepsilon) \times U_0 \subseteq \mathcal{D}$，且$\theta$在此处光滑。

*整个$\mathcal{D}$。* 设$\mathcal{W}$为这样的$(t, p) \in \mathcal{D}$构成的集合：存在$\mathcal{D}$中的邻域$I \times U$，使$\theta$在该邻域上光滑。这里$I$是包含$0$和$t$的开区间，且$U$是开集。则$\mathcal{W}$是开集，且$\theta$在$\mathcal{W}$上光滑。我们证明$\mathcal{W} = \mathcal{D}$。假设$(t_0, p_0) \in \mathcal{D} \setminus \mathcal{W}$，不妨设$t_0 > 0$；情形$t_0 < 0$相同。设$\tau$是满足$(t, p_0) \notin \mathcal{W}$的$t \ge 0$的下确界。由$p_0$处的局部流得$\tau > 0$，且$\tau \le t_0$，所以$\tau \in J_{p_0}$。设$q_0 = \theta_\tau(p_0)$，取$q_0$处局部流所给的$\varepsilon$和$U_0$。由$\gamma_{p_0}$的连续性，存在$t_1 \in (\tau - \varepsilon, \tau)$使得$\theta_{t_1}(p_0) \in U_0$成立。由于$t_1 < \tau$，点$(t_1, p_0)$属于$\mathcal{W}$，且有邻域$I \times U_1$使$\theta$在其上光滑。缩小$U_1$，使$\theta_{t_1}(U_1) \subseteq U_0$成立。对$p \in U_1$和$|t - t_1| < \varepsilon$，第3项给出
$$ \theta(t, p) = \theta\big( t - t_1, \theta(t_1, p) \big) , $$
而右边作为光滑映射的复合在$(t, p)$上光滑。所以$\theta$在包含$[0, t_1 + \varepsilon) \times \{p_0\}$的$(I \cup (t_1 - \varepsilon, t_1 + \varepsilon)) \times U_1$上光滑。于是当$0 \le t < t_1 + \varepsilon$时$(t, p_0) \in \mathcal{W}$，并且$t_1 + \varepsilon > \tau$。这与$\tau$的选择矛盾。

第2项。$M_t$是开集，因为$\mathcal{D}$是开集。设$p \in M_t$。由@lem:vff-group-law（取$s = t$），过$\theta_t(p)$的曲线的定义域为$J_p - t$，它包含$-t$。因此$\theta_t(p) \in M_{-t}$，且$\theta_{-t}(\theta_t(p)) = \theta_0(p) = p$。同理，$\theta_t \circ \theta_{-t}$是$M_{-t}$上的恒等映射。两个映射都由第1项知是光滑的。

第4项。当$|s|$小时，由第3项得$\theta_t(\gamma_p(s)) = \gamma_p(s + t)$。在$s = 0$处求导，由链式法则@thm:tgt-chain-rule，得$d(\theta_t)_p(\gamma_p'(0)) = \gamma_p'(t)$，这就是所证。
:::

证明展示了局部信息如何沿着曲线传播：在$\gamma_{p_0}$的每个点附近，流在短时间内是光滑的，而群律将这些短段拼接成整条曲线。

::: example ex:vff-sphere-flow (旋转场的流)
由@ex:vff-latitude可知，$S^2$上旋转场的流$Z = (-y, x, 0)$为
$$ \theta_t(x, y, z) = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z) = R_t \, p , $$
其中$R_t \in SO(3)$是绕$z$轴旋转角度$t$的旋转。这里$\mathcal{D} = \mathbb{R} \times S^2$，群运算法则为$R_s R_t = R_{s + t}$。@fig:vff-sphere-rotation的（b）图展示了$\theta_{\pi/3}$在一个小正方形上的情形。第4项说明：$R_t$把该场映射到自身，即$R_t Z(p) = Z(R_t p)$；这可以从公式中直接验证。
:::

## 计算流

大多数流动没有公式。要绘制它们，我们需要数值积分@eq:vff-ode。经典龙格-库塔方法在每一步取场的四个值，其在固定时间内的误差阶为$h^4$，与步长$h$有关。

::: algorithm alg:vff-flow (用龙格-库塔方法得到的流)
输入：开集$\mathbb{R}^n$上的光滑场$X$，或$\mathbb{R}^n$中由$\mathbb{R}^n$中的场给出的流形上的光滑场；一点$\mathbf{x}$；时间$t$；步数$m$。

1. 令$h = t/m$，$\mathbf{y} = \mathbf{x}$。
2. 重复 $m$ 次：计算 $\mathbf{k}_1 = X(\mathbf{y})$、$\mathbf{k}_2 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_1)$、$\mathbf{k}_3 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_2)$ 和 $\mathbf{k}_4 = X(\mathbf{y} + h\mathbf{k}_3)$，并将 $\mathbf{y}$ 替换为 $\mathbf{y} + \frac{h}{6}(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)$。

$\theta_t(\mathbf{x})$的近似值，误差为阶$h^4$。
:::

```go file=examples/G4/flow/flow.go region=flow
// Field is a vector field on an open set of R^n, or on a manifold in R^n: it gives the vector X(x) at the point x.
type Field func(x []float64) []float64

// axpy returns x + a*v.
func axpy(x []float64, a float64, v []float64) []float64 {
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + a*v[i]
    }
    return out
}

// Step returns one step of the classical Runge-Kutta method of order 4 for x' = X(x), from x with the step h.
func Step(X Field, x []float64, h float64) []float64 {
    k1 := X(x)
    k2 := X(axpy(x, h/2, k1))
    k3 := X(axpy(x, h/2, k2))
    k4 := X(axpy(x, h, k3))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + h*(k1[i]+2*k2[i]+2*k3[i]+k4[i])/6
    }
    return out
}

// Flow returns theta_t(x), the point at the time t on the integral curve of X that starts at x, by n steps of
// Step. A negative t runs the curve backwards.
func Flow(X Field, x []float64, t float64, n int) []float64 {
    h := t / float64(n)
    y := append([]float64(nil), x...)
    for k := 0; k < n; k++ {
        y = Step(X, y, h)
    }
    return y
}
```

这个程序包还包含本章中出现的各个场。

```go file=examples/G4/flow/flow.go region=fields
// Rotation returns the field x -> a x x on R^3, the velocity of the rotation about the axis a. It is tangent to
// every sphere about 0. Rotation([]float64{0, 0, 1}) is (-y, x, 0).
func Rotation(a []float64) Field {
    return func(x []float64) []float64 {
        return []float64{a[1]*x[2] - a[2]*x[1], a[2]*x[0] - a[0]*x[2], a[0]*x[1] - a[1]*x[0]}
    }
}

// Hopf is the field (-x2, x1, -x4, x3) on R^4, which is tangent to S^3 and has no zero there: it is
// multiplication by i on C^2.
func Hopf(x []float64) []float64 {
    return []float64{-x[1], x[0], -x[3], x[2]}
}

// Torus returns the field d/dtheta + alpha d/dphi on the torus of revolution with the radii a > b, as a field on
// R^3: at the point with the angles (theta, phi) it is the derivative of the parametrization along (1, alpha).
func Torus(a, b, alpha float64) Field {
    return func(x []float64) []float64 {
        theta := math.Atan2(x[1], x[0])
        r := math.Hypot(x[0], x[1])
        phi := math.Atan2(x[2], r-a)
        st, ct, sp, cp := math.Sin(theta), math.Cos(theta), math.Sin(phi), math.Cos(phi)
        R := a + b*cp
        return []float64{-R*st - alpha*b*sp*ct, R*ct - alpha*b*sp*st, alpha * b * cp}
    }
}

// TorusPoint is the point of the torus of revolution with the radii a > b at the angles theta and phi.
func TorusPoint(a, b, theta, phi float64) []float64 {
    R := a + b*math.Cos(phi)
    return []float64{R * math.Cos(theta), R * math.Sin(theta), b * math.Sin(phi)}
}
```

这些测试检验该方法与我们已知的流动是否一致。对于旋转向量场和$p = (0.6, 0, 0.8)$，在$t = 1.3$处经过$200$步的流动与$R_{1.3}\,p$至$10^{-10}$相符，且该点始终位于$S^2$到$10^{-12}$上。在时间$0.7$和$0.6$的两个流动根据群运算法则，得到时间$1.3$到$10^{-10}$的流动。在半径为$2$和$0.75$的环面上，$\partial/\partial u + \sqrt{2} \, \partial/\partial v$在时间$2$经过$400$步的流动最终到达角度$(u_0 + 2, v_0 + 2\sqrt{2})$到$10^{-8}$。在$S^3$上，经过$(\frac12, \frac12, \frac12, \frac12)$点的霍普夫场曲线在时间$2\pi$后闭合，到达$10^{-9}$，共经过$1000$步。

该方法并不知道流形的存在。一个$\mathbb{R}^3$中的场，若与$S^2$相切，其精确曲线位于$S^2$上，但该方法每走一步，都会让点略微离开球面。时间一长，这种误差就会累积，于是程序会把点投影回该流形，或者改用局部坐标图来积分。

::: check chk:vff-flows
1. 求$\partial/\partial x$在$M = \mathbb{R} \setminus \{0\}$上的流定义域。
2. 求$x \, \partial/\partial x + 2y \, \partial/\partial y$在$\mathbb{R}^2$上的流，并验证群运算法则。
3. 对@ex:vff-sphere-flow中的$Z$和$R_t$，验证$R_t Z(p) = Z(R_t p)$。
:::
