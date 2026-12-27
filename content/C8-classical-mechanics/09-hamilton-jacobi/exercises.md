---
title: 练习
---

::: exercise exr:hjac-identity {level=1}
证明$S = \sum_i q^iP_i$生成恒等映射。对常数$a$，$S = \sum_i (q^i + a^i)P_i$生成哪个映射？
:::

::: exercise exr:hjac-swap {level=1}
对$n = 1$，证明$S_1(q, Q) = qQ$生成$(q, p) \mapsto (p, -q)$。这个映射属于四种类型中的哪一种？
:::

::: exercise exr:hjac-free {level=1}
写出质量为$m$的自由粒子在$\mathbb{R}^n$中的方程@eq:hjac-time。证明$S = m\lvert q - P \rvert^2/(2t)$是$t > 0$的完全积分。这里的$P$和$Q$是什么意思？
:::

::: exercise exr:hjac-generating {level=2}
证明@prop:hjac-generating。将映射写成$\beta \circ \alpha^{-1}$的形式，其中$\alpha(q, P) = (q, \partial S/\partial q)$、$\beta(q, P) = (\partial S/\partial P, P)$。
:::

::: exercise exr:hjac-oscillator {level=2}
在@ex:hjac-oscillator中，用参数$I = E/\nu$代替$E$。求$S(q, I)$、新位置和$K(I)$。与@ex:cano-polar中$\nu = 1$的情形比较。
:::

::: exercise exr:hjac-falling {level=2}
一个单位质量在平面内运动，$U = by$，$b > 0$。求参数为$P_1 = p_x$和$E$的完全积分。用雅可比定理证明：若$P_1 \ne 0$，则轨道为抛物线。
:::

::: exercise exr:hjac-central {level=2}
1. 由$r' = w_r/m$和$\theta' = M/(mr^2)$推出@eq:hjac-central-motion中的第二个方程。
2. 在@eq:hjac-kepler-s中，设$\psi \in (-\frac\pi2, \frac\pi2)$为从节点起算的角度，于是$\cos\vartheta = \sin\iota\sin\psi$。证明对$\vartheta$的积分，其关于$\psi$的导数为$M$，关于$-(\varphi - h)$的导数为$M_3$。
:::

::: exercise exr:hjac-running {level=2}
计算 $E$、$a$、$\Lambda$ 和 $\ell'$ 对于 $m = k = 1$、$\mathbf{x} = (1, 0, 0)$ 和 $\mathbf{p} = (0, 1.2, 0)$。在何时首次出现 $\ell = \pi/2$？此时身体是否正好转过中心的四分之一？
:::

::: exercise exr:hjac-compute {level=2 compute=true}
对运行轨道，取$s_1 = \pi$和$N = 1, 2, 4, 8$运行@alg:hjac-quadrature。将$2t$与周期比较，将$2\theta$与$2\pi$比较。为何对$t$时$N = 1$就已精确？
:::

::: exercise exr:hjac-lean {level=2 lean=true}
在 Lean 中证明：若$f$连续，则$S(x) = \int_0^xf(s)\,ds$的导数为$f(x)$。

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x := by
  sorry
```
:::

::: exercise exr:hjac-time {level=3}
证明@prop:hjac-time。以$(q, P, t)$为坐标，对$dS$取$d$，并用形式$\sum_i dq^i \wedge dp_i + dH \wedge dt$刻画解。
:::

::: exercise exr:hjac-jacobi {level=3}
证明@thm:hjac-jacobi。对第1部分，将@eq:hjac-jacobi关于$t$求导，将@eq:hjac-time分别关于$P_i$和$q^i$求导。
:::

::: exercise exr:hjac-principal-function {level=3}
证明@thm:hjac-principal-function。
:::

::: exercise exr:hjac-turning {level=3}
证明@lem:hjac-turning。将$g = (r - \rho)h$写成含光滑函数$h$的形式，并令$s = \rho + y^2$。
:::

::: exercise exr:hjac-two-centers {level=3}
证明@prop:hjac-two-centers。第1部分和第2部分使用$x + iy = c\cosh(\xi + i\eta)$。第3部分先证明：在@prop:hjac-separation的第2种情况中$\{F, H\} = 0$成立，其中使用$F = -(A_1 - HB_1)$。
:::

::: exercise exr:hjac-parabolic {level=3}
一个单位质量在平面内运动，运动满足$U = -k/r + bx$。在坐标@eq:hjac-parabolic中分离哈密顿-雅可比方程。证明$p_yM - kx/r - \frac12by^2$是常数，且$M = xp_y - yp_x$。
:::

::: exercise exr:hjac-optics {level=4 source=hamilton1834}
哈密顿方法对射线的两端一视同仁，[@hamilton1834]、[@hamilton1835]。设$W(q_0, q, E)$为质量$m$在$\mathbb{R}^3$中的特征函数，它是两端的函数。

1. 证明$dW = p\,dq - p_0\,dq_0 + t\,dE$，并写出$W$所满足的两个偏微分方程。
2. 在折射率为$\mathsf{n}(q)$的介质中，光线是$\int\mathsf{n}\,d\lvert q \rvert$的驻值曲线（费马原理）。折射率为何值时，这些光线是能量为$E$的轨道？
3. 设$m = 1$，$U = by$，$\rho = \lvert q - q_0 \rvert$，$s = 2E - b(y + y_0) > b\rho$。证明
$$ W = \frac{(s + b\rho)^{3/2} - (s - b\rho)^{3/2}}{3b} $$
同时满足这两个方程。
:::

::: exercise exr:hjac-ellipsoid {level=4 source=jacobi1866}
设$a_1 > a_2 > a_3 > 0$。在椭球面$\sum x_i^2/a_i = 1$上取一点，其所有坐标$x_i \ne 0$。

1. 证明$\sum x_i^2/(a_i - \mu) = 1$的根为$0$、$\mu_1 \in (a_3, a_2)$、$\mu_2 \in (a_2, a_1)$，并由$\mu_1$、$\mu_2$求出$x_i^2$。
2. 证明$\mu_1$、$\mu_2$是正交坐标。取$A(\mu) = -4\prod_i(a_i - \mu)/\mu$，证明椭球面上的自由单位质量具有
$$ H = \frac{A(\mu_1)p_1^2 - A(\mu_2)p_2^2}{2(\mu_2 - \mu_1)} . $$
3. 分离哈密顿-雅可比方程，从而通过积分求出测地线。
:::
