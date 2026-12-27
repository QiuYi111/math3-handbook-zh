---
title: 练习
---

::: exercise exr:dfm-wedge-compute {level=1}
用@eq:dfm-wedge和@sec:dfm-alternating中的规则，在$\mathbb{R}^3$上和$\mathbb{R}^4$上计算这些楔积。

1. $(dx + dy) \wedge (dx - dy)$.
2. $(dx + 2 \, dy + dz) \wedge (dy - dz)$.
3. 在$\mathbb{R}^4$上，用坐标$(x, y, z, w)$考察$(dx \wedge dy + dz \wedge dw) \wedge (dx \wedge dy + dz \wedge dw)$。
:::

::: exercise exr:dfm-wedge-eval {level=1}
设$\alpha = dx \wedge dy + 3 \, dy \wedge dz$在$\mathbb{R}^3$上，且设$u = (1, 0, 2)$和$v = (0, 1, 1)$。

1. 用@eq:dfm-wedge-det计算$\alpha(u, v)$。
2. 求向量$n$，使得对所有$u$和$v$都有$\alpha(u, v) = n \cdot (u \times v)$，并用它验证第一部分的值。
3. 找出两个向量 $u$、$v$，使其满足 $\alpha(u, v) = 0$，且不平行。所有这样的平面有什么共同点？
:::

::: exercise exr:dfm-interior {level=1}
计算这些内积与@eq:dfm-interior-covectors的值。

1. 对$X = \partial_x$和对旋转向量场$X = -y \, \partial_x + x \, \partial_y$，计算$i_X(dx \wedge dy)$。
2. 对$X = \partial_x$和对$X = x \, \partial_x + y \, \partial_y + z \, \partial_z$，计算$i_X(dx \wedge dy \wedge dz)$。
3. 对第2部分的第二个向量场验证$i_X i_X (dx \wedge dy \wedge dz) = 0$。
:::

::: exercise exr:dfm-polar-pullback {level=1}
设 $P(r, t) = (r \cos t, r \sin t)$。依照@sec:dfm-pullback的规则计算 $P^*(x \, dy - y \, dx)$、$P^*(x \, dx + y \, dy)$ 和 $P^*(dx \wedge dy)$。将最后一个结果与 @prop:dfm-top-pullback 对比。
:::

::: exercise exr:dfm-curl-grad {level=2}
利用@eq:dfm-grad-curl-div证明：对$\mathbb{R}^3$的开集上的函数$f$，$d(df) = 0$恒等式$\operatorname{curl} \operatorname{grad} f = 0$成立；再证明对$1$-形式$\omega$，$d(d\omega) = 0$恒等式$\operatorname{div} \operatorname{curl} F = 0$成立。在$f = x^2 y z$上和$F = (yz, xz^2, x^3)$上分别验证这两个恒等式。
:::

::: exercise exr:dfm-angle-not-exact {level=2}
在$\mathbb{R}^2 \setminus \{0\}$上设$d\theta = (x \, dy - y \, dx)/(x^2 + y^2)$。

1. 证明$d\theta$是闭形式。
2. 设$c(s) = (0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$为$A$的@fig:dfm-angle。假设$d\theta = df$对函数$f$成立。证明$\int_0^{2\pi} (c^* d\theta) = 0$，并解释为何该图与之矛盾。
3. 图中的闭合曲线$B$位于半平面$x > 0$内。求一个在该半平面内的函数$f$，使其满足$df = d\theta$，并解释为何沿$B$的积分等于$0$。
:::

::: exercise exr:dfm-sphere-stereo {level=2}
$S^2$的南半球坐标图$\varphi_S(x, y, z) = (x, y)/(1 + z)$的逆映射是$\psi_S(w) = (2w_1, 2w_2, 1 - \lvert w \rvert^2)/(1 + \lvert w \rvert^2)$。

1. 计算$\psi_S^*\omega$在$w = 0$处的值，其中$\psi_S(0)$是北极点。
2. 证明$\psi_S^*\omega = 4 (1 + \lvert w \rvert^2)^{-2} \, dw_1 \wedge dw_2$处处成立。使用过渡映射$w = u/\lvert u \rvert^2$、@eq:dfm-area-stereo和@prop:dfm-top-pullback。
3. 解释两个坐标图之间符号的变化。
:::

::: exercise exr:dfm-cartan-functions {level=2}
1. 对函数$f$及其微分$df$，验证嘉当公式@eq:dfm-cartan。
2. 在$\mathbb{R}^2$上设$X = -y \, \partial_x + x \, \partial_y$。用嘉当公式和@eq:dfm-lie-coordinates分别计算$\mathcal{L}_X(x \, dy)$。
3. 对同一个向量场计算$\mathcal{L}_X(dx \wedge dy)$，并说明它对流意味着什么。
:::

::: exercise exr:dfm-pendulum {level=2}
在圆柱面$T^*S^1$上（取$\omega = dq \wedge dp$），设$H = \frac12 p^2 - \cos q$。

1. 由@eq:dfm-hamiltonian计算$X_H$，并验证$X_H H = 0$。
2. 证明在曲线$q = 2 \arcsin(k \sin s)$（$p = 2k \cos s$，$0 < k < 1$）上有$H = 2k^2 - 1$，并且在$p = \pm 2 \cos(q/2)$上有$H = 1$。
3. 在圆柱上求$X_H$的零点，并求出每个零点处$H$的值。
4. 在带有面积形式的$S^2$上，对$H = x$求$X_H$。
:::

::: exercise exr:dfm-torus-forms {level=2}
在角度为$(\theta, \varphi)$的环面$T^2$上，映射$F(\theta, \varphi) = (2\theta + \varphi, \theta + \varphi)$是良定义的。

1. 计算 $F^*d\theta$、$F^*d\varphi$ 和 $F^*(d\theta \wedge d\varphi)$。
2. 证明$a \, d\theta + b \, d\varphi$仅当$a = b = 0$时才恰当。使用圆$\varphi = 0$和圆$\theta = 0$。
3. $F^*d\theta$是恰当形式吗？$F$是微分同胚吗？
:::

::: exercise exr:dfm-prove-d {level=3}
本题给出@thm:dfm-exterior-derivative存在性部分的另一种证明，以及对@prop:dfm-invariant-formula的验证。

1. 对于图表$(U, \varphi)$，在$d_\varphi \omega = \varphi^* \, d\big( (\varphi^{-1})^* \omega \big)$上定义$U$，其中N2在$\varphi(U)$上的$d$。使用@thm:pullback-commutes-d证明$d_\varphi \omega = d_{\tilde\varphi} \omega$在两个图表的重叠部分成立。
2. 证明@eq:dfm-invariant-formula的右侧关于$Y$是$C^\infty(M)$-线性的：当$Y$被替换为$fY$时，它除了乘上因子$f$外不变。
3. 解释为什么第2部分以及$X$、$Y$的反称性说明右边是一个$2$-形式。
:::

::: exercise exr:dfm-prove-cartan {level=3}
1. 直接用$\mathcal{L}_X$、@eq:dfm-interior-antiderivation和$d^2 = 0$的规则验证$f \, dg$上的嘉当公式。
2. 证明$\mathcal{L}_X i_Y - i_Y \mathcal{L}_X = i_{[X, Y]}$在微分形式上成立。先在函数上和微分形式$df$上验证，然后利用两边都是局部的、且都是次数为$-1$的反导子。
3. 证明$\mathcal{L}_X \mathcal{L}_Y - \mathcal{L}_Y \mathcal{L}_X = \mathcal{L}_{[X, Y]}$在微分形式上成立。
:::

::: exercise exr:dfm-gauge {level=3}
设$A = -\phi \, dt + A_x \, dx + A_y \, dy + A_z \, dz$在$\mathbb{R}^4$上，且$F = dA$。

1. 计算 $dA$，并读出 $B = \operatorname{curl} \vec{A}$ 和 $E = -\nabla \phi - \partial_t \vec{A}$。
2. 利用$d(dA) = 0$和@prop:dfm-maxwell证明这些$E$和$B$满足两个齐次麦克斯韦方程。你使用了哪些向量微积分恒等式？
3. 证明$A + df$给出相同的$E$和$B$，并写出$\phi$和$\vec{A}$的变化。
4. 求常量场 $E = (0, 0, 1)$ 和 $B = (0, 0, 2)$ 的势函数。
:::

::: exercise exr:dfm-canonical-nondegenerate {level=3}
1. 设$\tilde{q}$是$M$的第二个坐标图，$\tilde{p}$是它给出的$T^*M$的典范坐标下的动量。证明$\tilde{p}_j = \sum_i p_i \, \partial q^i / \partial \tilde{q}^j$，并直接验证$\sum_j \tilde{p}_j \, d\tilde{q}^j = \sum_i p_i \, dq^i$。
2. 设$\omega$是$2n$维向量空间上的$2$-形式。证明若$\omega^n \ne 0$，则$\omega$非退化。
3. 利用第2部分和@eq:dfm-canonical，再给出一种证明$-d\lambda$非退化的方法。
:::

::: exercise exr:dfm-cartan1899 {level=4 source=cartan1899}
普法夫问题问：一个$1$-形式最少能写成几个函数的表达式。嘉当1899年的论文用外微分解决了这个问题。形式$\alpha = f \, dg$需要两个函数。

1. 证明当$\alpha = f \, dg$时，$\alpha \wedge d\alpha = 0$成立。
2. 在$\mathbb{R}^3$上取坐标$(x, z, p)$，设$\alpha = dz - p \, dx$。计算$d\alpha$和$\alpha \wedge d\alpha$，并得出结论：$\alpha$在任何开集上都不是$f \, dg$的形式。
3. 找出具有$\alpha = dg_1 + f \, dg_2$的函数。
4. 阅读[@cartan1899]的前几节。嘉当是如何写出普法夫表达式的导出形式的？
:::

::: exercise exr:dfm-maxwell1865 {level=4 source=maxwell1865}
设$E = (\cos(z - t), 0, 0)$，$B = (0, \cos(z - t), 0)$。

1. 用@eq:dfm-maxwell-df和@eq:dfm-minkowski-star验证它们的场形式满足$dF = 0$和$d{\star}F = 0$。
2. 在具有$\rho = 0$和$J = 0$的区域中，$E$的每一个分量都满足波动方程$\partial_t^2 E = \Delta E$。使用$\operatorname{curl} \operatorname{curl} = \nabla \operatorname{div} - \Delta$。
3. 在@maxwell1865的第六部分，麦克斯韦推导出这些波，并将它们的速度与光速进行比较。他比较了哪些数值？
:::

::: exercise exr:dfm-compute {level=2 compute=true}
程序包`examples/G4/forms`把$\mathbb{R}^n$上的一个微分形式存储为从指标集到多项式的映射（@alg:dfm-exterior-algebra，@alg:dfm-d）。

1. 用`NewForm`和`Plus`在$\mathbb{R}^4$上构建$w = x_1 x_2 \, dx_3 + x_4^2 \, dx_1$，并打印`w.D()`和`w.D().D()`。手工验证第一个结果。
2. 使用`RandomForm`在$200$个随机生成的$\mathbb{R}^4$上检验$d \circ d = 0$，这些形式的次数为$0$到$3$，系数的次数最多为$4$。
3. 使用`Lie`、`Interior`和`D`检验卡塔兰公式对度数为$0$到$4$的$100$个随机微分形式，这些形式具有随机的多项式场。
4. 计算$\omega \wedge \omega$在$\omega = dx_1 \wedge dx_3 + dx_2 \wedge dx_4$处的取值，并与@eq:dfm-canonical比较。
:::

::: exercise exr:dfm-lean {level=2 lean=true}
在 Mathlib 中，赋范空间$E$上的$k$-形式是一个从`E → E [⋀^Fin k]→L[ℝ] ℝ`到连续交替映射的映射，`extDeriv`是它的外导数。证明：对于$C^2$类形式，$d \circ d = 0$。

```lean
example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {k : ℕ}
    (ω : E → E [⋀^Fin k]→L[ℝ] ℝ) (hω : ContDiff ℝ 2 ω) :
    extDeriv (extDeriv ω) = 0 := by
  sorry
```
:::

::: lean exr:dfm-lean
:::
