---
title: 练习
---

$U$有界，边界光滑。若无其他说明，解在$\bar U \times [0, T]$上或在$\bar U$上属于$C^2$类。

::: exercise exr:pne-sine-energy {level=1}
一根弦位于$[0, \pi]$上，按$u = \sin x \cos t$运动。计算它的动能、势能和总能量。什么时候能量全是动能？
:::

::: exercise exr:pne-insulated {level=1}
设$u_t = u_{xx}$在$[0, 1] \times [0, T]$上成立，两端满足$u_x = 0$。证明平均值$m = \int_0^1 u \, dx$是常数，$\int_0^1 (u - m)^2 \, dx$不会增长，且$u$由初始值唯一决定。
:::

::: exercise exr:pne-saddle {level=1}
计算$u = x^2 - y^2$在单位圆盘上的狄利克雷积分。找出一个与它在边界上取相同值的多项式$v \ne u$，并验证@eq:pne-pythagoras。
:::

::: exercise exr:pne-neumann-condition {level=1}
设$-\Delta u = f$在$U$中成立，且在$\partial U$上满足$\partial_\nu u = b$。证明$\int_U f \, dx + \int_{\partial U} b \, dS = 0$，并说明这对热流意味着什么。
:::

::: exercise exr:pne-robin {level=2}
证明@prop:pne-elliptic的第3部分。如果$U$不连通，证明会失败在哪里？
:::

::: exercise exr:pne-klein-gordon {level=2}
求$u_{tt} - \Delta u + u = 0$的能量，并证明：若在$\partial U \times [0, T]$上给定了$u$，在$t = 0$处给定了$u$和$u_t$，则至多有一个解。
:::

::: exercise exr:pne-heat-decay {level=2}
证明 @prop:pne-heat-decay。
:::

::: exercise exr:pne-density {level=2}
一根两端固定的弦，在$[0, L]$上有连续的质量密度$\rho(x) > 0$，所以$\rho \, u_{tt} = u_{xx}$。求它的能量并证明唯一性。用初始时刻的能量，对所有$t$给出$\int_0^L u_t^2 \, dx$和$\max_x |u|$的上界。
:::

::: exercise exr:pne-source {level=2}
设$u$在$\bar U$上属于$C^2$类，且满足$-\Delta u = f$；设$\mathcal{A}$如@thm:pne-dirichlet所述；并设$J(v) = \frac12 D(v) - \int_U f v \, dx$。证明：对所有$v \in \mathcal{A}$，$J(v) = J(u) + \frac12 D(v - u)$。
:::

::: exercise exr:pne-equipartition {level=3}
证明@prop:pne-equipartition。举一个例子，说明时间$R$不能再小。
:::

::: exercise exr:pne-cubic {level=3}
设$\Omega$、$x_0$、$t_0$如@thm:pne-cone所述，设$u$在$\Omega \times [0, t_0]$上属于$C^2$类，且满足$u_{tt} = \Delta u - u^3$，位于锥内。

1. 证明 $\int_{B_{t_0 - t}} \big( \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4 \big) \, dx$ 不会增大。
2. 设$\tilde u$是另一个这样的解，两边满足$u = \tilde u$和$u_t = \tilde u_t$，且在$t = 0$时在$\bar B_{t_0}$上成立。证明在锥内$u = \tilde u$。
:::

::: exercise exr:pne-damped {level=3}
用文中的函数$F$证明@prop:pne-damped。
:::

::: exercise exr:pne-caccioppoli {level=3}
设$u$在包含闭球$\bar B(x_0, 2R)$的开集$\mathbb{R}^n$上是调和的。

1. 证明 Caccioppoli 不等式$\int_{B(x_0, R)} |\nabla u|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$。把$\Delta u = 0$乘以$\eta^2 u$，其中$\eta \in C_c^\infty(B(x_0, 2R))$，$0 \le \eta \le 1$，$\eta = 1$在$B(x_0, R)$上成立，且$|\nabla\eta| \le \frac2R$。
2. 推导 Liouville 定理：定义在$\mathbb{R}^n$上的有界调和函数是常数。把第 1 部分反复用于$u$的导数。
:::

::: exercise exr:pne-maxwell {level=3}
在真空中，电场$E$和磁场$B$满足$E_t = \operatorname{curl} B$和$B_t = -\operatorname{curl} E$，光速为$1$。设$E$和$B$在$\Omega \times [0, t_0]$上属于$C^1$类，满足$\Omega \subseteq \mathbb{R}^3$，锥如@thm:pne-cone所述。证明：如果在$t = 0$时这个等式在$\bar B_{t_0}$上成立，那么在锥内$E = B = 0$。使用$\operatorname{div}(E \times B) = B \cdot \operatorname{curl} E - E \cdot \operatorname{curl} B$。
:::

::: exercise exr:pne-weierstrass {level=4 source=hilbert1904b}
1. 对@sec:pne-counterexample中的魏尔斯特拉斯积分$J$，令$v_\varepsilon(x) = \frac12 + \frac{\arctan(x/\varepsilon)}{2 \arctan(1/\varepsilon)}$。证明：当$0 < \varepsilon \le 1$时，$J(v_\varepsilon) \le \frac{2\varepsilon}{\pi}$；并且该类中没有函数满足$J(v) = 0$。
2. 设$W$在矩形$[0, l] \times [0, l']$上属于$C^1$类，狄利克雷积分为$D$。证明 Hilbert 不等式$\big| \int_0^l W(x, l') \, dx - \int_0^l W(x, 0) \, dx \big| \le D + \frac14 l l'$。
3. 在@thm:pne-dirichlet的$\mathcal{A}$类中，令$D(v_j)$趋于$D$的下确界$d$。证明：当$j, k \to \infty$时，$D(v_j - v_k) \to 0$。

希尔伯特的论文在由有限多片组成的黎曼面上取一个极小化序列。利用第 2 部分，他选出一个子列，使它在所有顶点为有理数的矩形上的积分收敛。由这些极限，他构造出一个调和函数，它在一个闭曲线上有给定的跳跃。
:::

::: exercise exr:pne-friedrichs-lewy {level=4 source=friedrichslewy1928}
1. 设$\varphi \in C^1[a, b]$且$|\varphi'| < 1$。设$P = (x_1, t_1)$是位于$\varphi$的图形上方的一点，使过$P$的两条直线$|x - x_1| = t_1 - t$与图形的交点都在$P$下方。设$G$是图形与这两条直线之间的闭区域，设$u$在包含$G$的开集上属于$C^2$类，且满足$u_{tt} = u_{xx}$。证明：若在图形上$u(P) = 0$，则$u = u_t = 0$成立。把$2u_t (u_{tt} - u_{xx})$在$G$上积分。
2. 设$\alpha$、$\beta$、$\gamma$在闭三角形$|x - x_0| \le t_0 - t$上连续，其中$t \ge 0$。设$u$在包含该三角形的开集上属于$C^2$类，且在$t = 0$处$u_{tt} = u_{xx} + \alpha u_t + \beta u_x + \gamma u$，并且$u = u_t = 0$。证明在三角形内$u = 0$。

Friedrichs 和 Lewy 用这个积分证明第 1 部分。他们还证明了，在特征三角形中，当$a, b > 0$且所有系数都有一阶连续导数时，方程$a u_{tt} - b u_{xx} + c u_t + d u_x + e u = 0$的解也是唯一的。
:::

::: exercise exr:pne-leapfrog-energy {level=2 compute=true}
计算@ex:pwv-plucked中被拨动弦的能量@eq:pne-leapfrog-energy，其中弦长为$N = 100$，初始位移为@eq:pwv-leapfrog-start。取$\lambda = 0.9$、$1$和$1.05$，计算到$10^5$步。这三种情形都满足@prop:pne-leapfrog的第 1 部分。你观察到了什么？
:::

::: exercise exr:pne-lean-energy {level=1 lean=true}
在 Lean 中配合 Mathlib，设`E : ℝ → ℝ`可微，满足`E 0 = 0`，且对所有`t`，`0 ≤ E t`；对`0 < t`，`deriv E t ≤ 0`。证明：对所有`0 ≤ t`，`E t = 0`。使用`antitoneOn_of_deriv_nonpos`。
:::

## 谈谈它

- 向朋友解释，为什么杆会忘记它的初始状态，而弦不会。
- 热流有唯一的过去，却无法计算。唯一性在实践中能给你什么？
- 为什么建筑师不把高塔的阻尼器造得尽可能强呢？
- 项目：用慢动作拍摄一根吉他弦或一根悬挂的绳子。测量其振幅如何衰减，并求出阻尼系数$a$。
