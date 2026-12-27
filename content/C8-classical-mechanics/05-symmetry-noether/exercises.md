---
title: 练习
---

::: exercise exr:symn-charge {level=1}
对于带电粒子在$z = 0$中的@pit:symn-momentum，用$p_y$证明：$x'' = -\nu^2(x - x_0)$，其中$\nu = eB/m$，且$x_0$为常数。
:::

::: exercise exr:symn-lifts {level=1}
哪些映射是$L = \frac12(x'^2 + y'^2) - x^2y^2$的对称性：映射$(x, y) \mapsto (y, x)$、映射$(-x, y)$、旋转$90$度、映射$(2x, \frac12y)$？诺特定理会给出一个积分吗？
:::

::: exercise exr:symn-screw-chart {level=1}
将@ex:symn-screw的$L$写成柱坐标$(r, \theta, z)$，其中$U = f(r, \theta - z/\beta)$。求这些坐标下的积分。用$w = \theta - z/\beta$替换$\theta$。$z$在坐标卡$(r, w, z)$中是循环的吗？
:::

::: exercise exr:symn-polar {level=1}
对于$L = \frac12m(r'^2 + r^2\theta'^2) - U(r, \theta)$，$\theta$在什么时候是循环坐标？对于权重$U = mgr\sin\theta$，求$dp_\theta/dt$，并将其解释为力矩。
:::

::: exercise exr:symn-cyclic {level=2}
由@thm:symn-noether推导出@prop:symn-cyclic的第一部分。
:::

::: exercise exr:symn-clairaut {level=2}
一个点在旋转曲面上自由运动。设$r$是它到轴的距离，$\alpha$是其速度与平行圆之间的夹角。证明$r\cos\alpha$是常数。证明从半径为$r_0$的平行圆出发的点，到轴的距离永远不会小于$r_0$。
:::

::: exercise exr:symn-so2 {level=2}
设$L = \frac12m\lvert\mathbf{v}\rvert^2 + \frac12eB(x_1v_2 - x_2v_1)$在平面上。证明$SO(2)$保持$L$，并求动量映射。角动量是常数吗？
:::

::: exercise exr:symn-oscillator {level=2}
利用@prop:symn-similarity求$x'' = -x^{2n-1}$的周期如何依赖于振幅，其中$n \ge 1$。对于哪些$n$它与振幅无关？
:::

::: exercise exr:symn-virial {level=2}
证明@prop:symn-virial。
:::

::: exercise exr:symn-spherical {level=2}
推导@eq:symn-spherical-r。对于$c \ne 0$，求使$U_{\mathrm{eff}}$取最小的角度$\theta_0$，并证明$\theta$在该角度附近的小振动具有角频率$\nu$，且满足$\nu^2 = \frac g\ell(1 + 3\cos^2\theta_0)/\cos\theta_0$。
:::

::: exercise exr:symn-lean {level=2 lean=true}
在 Lean 中证明叉积的雅可比恒等式，以及@prop:symn-so3背后的括号公式。Mathlib 中已有 `jacobi_cross`、`lie_lie`和实例`Cross.lieRing`。

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  sorry

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  sorry
```
:::

::: exercise exr:symn-three-bodies {level=2 compute=true}
用龙格-库塔方法计算$0 \le t \le 5$中@ex:symn-three-bodies的运动，步长取$h = 0.02$、$0.01$、$0.005$。记录$\mathbf{P}$、$\mathbf{K}$、$\mathbf{M}$和$E$的最大误差。其中哪些误差按 $h^4$ 下降？
:::

::: exercise exr:symn-noether {level=3}
证明@prop:symn-up-to-derivative。推出：若$X$保持$L$，则$I_X$沿运动为常数。再取$L = \frac12m\lvert\mathbf{v}\rvert^2 - mgz$和$X = \mathbf{e}_3$，求$f$和积分。
:::

::: exercise exr:symn-equivariance {level=3}
写出 $\Phi_g(p) = g \cdot p$。证明 $\xi_Q(g \cdot p) = d(\Phi_g)_p\bigl( (\mathrm{Ad}_{g^{-1}}\xi)_Q(p) \bigr)$。然后证明 @prop:symn-equivariance。
:::

::: exercise exr:symn-ten-integrals {level=3}
证明@prop:symn-ten-integrals。对于第1部分，先证明$U(R\mathbf{x} + \mathbf{b}) - U(\mathbf{x})$与$\mathbf{x}$无关。
:::

::: exercise exr:symn-boost {level=3}
证明 @prop:symn-boost。
:::

::: exercise exr:symn-noether1918 {level=4 source=noether1918}
诺特研究了变换群保持不变的积分。她的第一定理是关于具有$\rho$个参数的群，第二定理是关于依赖于$\rho$个任意函数的群。沿曲线写出$\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$。

1. 让场$X_1, \dots, X_\rho$保持$L$。证明沿每一条光滑曲线（无论是否有运动），$\sum_i \mathcal{E}_iX_a^i$是状态函数的导数，对每个$a$。
2. 对于@eq:symn-extended的$\hat{L}$，证明当$\kappa > 0$时$\hat{L}(q, t, \kappa w, \kappa u) = \kappa\hat{L}(q, t, w, u)$成立。由此得出，在导数为正的任意参数变换下，$\int\hat{L}\,d\tau$不变。
3. 设 $\hat{\mathcal{E}}_i$、$\hat{\mathcal{E}}_t$ 属于 $\hat{L}$。证明 $\sum_i \hat{\mathcal{E}}_iw^i + \hat{\mathcal{E}}_tu = 0$ 沿每条曲线成立。
4. 证明 $\hat{L}$ 在$(w, u)$中的二阶导数矩阵永远不可逆。
:::

::: exercise exr:symn-jacobi {level=4 source=jacobi1836}
两个质量分别为$1 - \mu$和$\mu$、$0 < \mu < 1$的质点，围绕其质心在圆周上运动，彼此相距$1$，以速率$1$运动，具有$G = 1$。第三个质量极轻、对其影响可忽略的质点，在它们所在的平面内运动。在随它们一起旋转的参考系中，它们保持在$(-\mu, 0)$和$(1 - \mu, 0)$处。设$r_1$和$r_2$为$\mathbf{y} = (y_1, y_2)$到它们的距离，且
$$ V(\mathbf{y}) = -\frac{1 - \mu}{r_1} - \frac{\mu}{r_2} - \tfrac12\lvert\mathbf{y}\rvert^2 . $$

1. 证明$\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$是常数。（许多书使用这个数的$-2$倍。）
2. 证明恰好有两个平衡点满足$y_2 \ne 0$，且它们满足$r_1 = r_2 = 1$。
3. 证明恰好三个点满足$y_2 = 0$，两个物体在直线上留下的每个区间中各有一个。
4. 计算五个值以及$V$在$\mu = 0.01$中的值。
:::
