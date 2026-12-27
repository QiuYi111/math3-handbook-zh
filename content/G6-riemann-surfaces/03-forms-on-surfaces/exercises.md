---
title: 练习
---

::: exercise exr:sdf-dz-infinity {level=1}
在$\mathbb{P}^1$上定义$w = 1/z$。

1. 求$dz$在$\infty$处的阶，以及对于每个$n \in \mathbb{Z}$，$z^n \, dz$在$0$和$\infty$处的阶。
2. 设$R = p/q$，其中多项式$p$和$q$无公共零点，$p \neq 0$。证明$\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$。
3. 推导出$\deg (R \, dz) = -2$，无需@thm:sdf-degree。
:::

::: exercise exr:sdf-rational-residues {level=1}
设$\omega = dz/(z^2 + 1)$在$\mathbb{P}^1$上。

1. 求$\omega$在$i$和$-i$处的留数，以及在$\infty$处的阶与留数。
2. 对$z \, \omega$做同样的计算，并分别对两者检验@eq:sdf-residue-theorem。
:::

::: exercise exr:sdf-rotation-form {level=1}
设$\omega = x \, dy - y \, dx$在$\mathbb{C}$上。

1. 把$\omega$写成$dz$和$d\bar{z}$的组合，并求出其$(1, 0)$型和$(0, 1)$型部分。$\omega$有类型吗？
2. 计算 $\partial \omega$、$\bar{\partial} \omega$ 和 $d \omega$，并验证 $d\omega = 2 \, dx \wedge dy$。
3. 计算 $\star \omega$。
:::

::: exercise exr:sdf-cubic {level=1}
设$X$是亏格为$1$的紧致曲面$y^2 = x^3 - x$。

1. 在坐标图中证明$dx/y$在$X$上既无零点也无极点，在$\infty$处也一样。
2. 求$dx$和$dy$在$X$上的零点与极点，并求两者的次数。
:::

::: exercise exr:sdf-dbar-rules {level=2}
设$f$和$g$是黎曼曲面$X$上的光滑函数。

1. 不使用坐标图计算，证明$\bar{\partial} f = 0$当且仅当对于每个$p$，$df_p \colon T_p X \to \mathbb{C}$是$\mathbb{C}$-线性的。
2. 证明 $\bar{\partial} (f g) = f \, \bar{\partial} g + g \, \bar{\partial} f$。
:::

::: exercise exr:sdf-orders-infinity {level=2}
设$X$为曲面$y^2 = x^5 - 1$。由@exr:rsurf-pole-orders可得$\operatorname{ord}_\infty x = -2$和$\operatorname{ord}_\infty y = -5$。

1. 利用@eq:sdf-order-df求$\operatorname{ord}_\infty (dx)$和$\operatorname{ord}_\infty (dx/y)$，不用坐标图$v$。
2. 求所有整数$i$和$j$对应的$\operatorname{ord}_\infty (x^i y^j \, dx)$。
3. 求所有使得$x^i y^j \, dx$在$X$上全纯的$i \geq 0$和$j \in \mathbb{Z}$。
:::

::: exercise exr:sdf-residue-algebra {level=2}
这是关于极点的@prop:sdf-residue-chart的第二种证明，不用积分。设$z$和$w$是以$p$为中心的坐标图，设$\omega = \sum_{n \geq -m} c_n w^n \, dw$是在$p$附近的亚纯微分。

1. 证明在$0$处亚纯的函数$F$的导数$F'(z)$中不含$z^{-1}$项。由此推出，对于$n \neq -1$，$w^n \, dw$在坐标图$z$中的留数为$0$。
2. 写成$w = z \, h(z)$，其中$h(0) \neq 0$，并证明$dw/w$在坐标图$z$中的留数为$1$。
3. 得出结论。
:::

::: exercise exr:sdf-zeros-pencil {level=2}
设$X$为曲面$y^2 = x^5 - 1$，并对$a \in \mathbb{C}$设$\omega_a = (x - a) \, dx/y$。

1. 求$x \, dx/y$的零点及其阶数。
2. 求每个$a$对应的$\omega_a$的零点。
3. 证明对每个点$p \in X$，存在且仅存在一个（在相差一个非零常数倍的意义下）$dx/y$与$x \, dx/y$的线性组合，其两个系数不全为$0$，且该组合在$p$处为零。
:::

::: exercise exr:sdf-pullback {level=2}
设$F \colon X \to Y$是非常值的全纯映射，在$p$处的重数为$e_p$，并设$\omega \neq 0$是$Y$上的非零亚纯微分。

1. 证明$F^* \omega$是$X$上的亚纯微分，且具有$\operatorname{ord}_p (F^* \omega) = e_p ( \operatorname{ord}_{F(p)} \omega + 1 ) - 1$。
2. 证明 $\operatorname{Res}_p (F^* \omega) = e_p \operatorname{Res}_{F(p)} \omega$。
3. 对$\mathbb{P}^1$上的$\omega = dz$以及满足$n \geq 1$的$F(z) = z^n$，在$0$和$\infty$处检验第一部分。
:::

::: exercise exr:sdf-imaginary-period {level=2}
设$e_1 > e_2 > e_3$为实数，且$h(x) = (x - e_1)(x - e_2)(x - e_3)$。

1. 利用$x = - t$和@eq:sdf-agm-period证明$\int_{-\infty}^{e_3} dx/\sqrt{- h(x)} = \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$。
2. 设 $T(x) = e_2 + (e_1 - e_2)(e_3 - e_2)/(x - e_2)$。证明 $T$是将 $(-\infty, e_3)$映射到 $(e_2, e_1)$的递增函数，并且满足 $h(T(x)) = c^2 \, h(x)/(x - e_2)^4$与 $c = (e_1 - e_2)(e_2 - e_3)$。推得 $\int_{e_2}^{e_1} dx/\sqrt{- h(x)}$的值相同。
3. 证明：线段$[e_2, e_1]$在两张叶上来回走所得的提升是一条闭合回路，其周期是$dx/y$沿该回路的周期$\pm 2 \pi i/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$。
:::

::: exercise exr:sdf-hurwitz-from-degree {level=3}
@thm:sdf-degree的证明只对映到$\mathbb{P}^1$的映射使用了黎曼-赫尔维茨公式。设$F \colon X \to Y$是两个紧黎曼曲面之间的全纯映射，度数为$n$，两个曲面的亏格分别为$g$和$h$，并假设$Y$上存在非常值的亚纯函数。

1. 设$\omega \neq 0$是定义在$Y$上的亚纯微分形式。由@exr:sdf-pullback可知$\deg (F^* \omega) = n \deg \omega + \sum_{p \in X} (e_p - 1)$。
2. 证明$X$存在一个非常数的亚纯函数，并由此推导出$2g - 2 = n(2h - 2) + \sum_p (e_p - 1)$。
:::

::: exercise exr:sdf-fermat-forms {level=3}
设$C$为$x^d + y^d = 1$在$\mathbb{P}^2$中的费马曲线，且满足$d \geq 3$，设$\omega_{a,b} = x^a y^b \, dx/y^{d - 1}$满足$a, b \geq 0$和$a + b \leq d - 3$。

1. 证明在每个具有$x = 0$的$d$点处，$\omega_{a,b}$的阶为$a$；在每个具有$y = 0$的$d$点处，其阶为$b$。在无穷远的每个$d$点处，其阶为$d - 3 - a - b$。它没有其他零点。
2. 验证次数为$2g - 2$。
3. 设$\zeta = e^{2 \pi i/d}$。利用自同构$(x, y) \mapsto (\zeta x, y)$和$(x, y) \mapsto (x, \zeta y)$证明各$\omega_{a,b}$彼此正交。
:::

::: exercise exr:sdf-single-pole {level=3}
设$X$是紧黎曼曲面。

1. 设$p \in X$，并设$\omega$是$X$上的全纯微分，且满足$\operatorname{ord}_p \omega = 0$。用留数证明：$X$上不存在亚纯函数，它恰有一个极点，且该极点是$p$处的一阶极点。
2. 设$X$为$y^2 = h(x)$的@prop:sdf-hyperelliptic-differentials，在$g \geq 1$处。求每个点$p$处的这样的$\omega$。
3. 对一般亏格为$g \geq 1$的$X$，这类$\omega$的存在性要到第六章才能证明。请改用@cor:brc-simple-pole来证明这些$X$中的情形。
:::

::: exercise exr:sdf-upper-bound {level=3}
设$X$为亏格是$g$的紧黎曼面，因此$H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$。

1. 设$\omega, \eta \in \Omega(X)$和$\omega + \bar{\eta} = dF$，并设$F$为光滑函数。证明$\omega \wedge \bar{\omega} = d(F \bar{\omega})$，并由@thm:sdf-positivity推出$\omega = 0$。再证明$\eta = 0$也成立。
2. 由此推出：$\omega + \bar{\eta} \mapsto \operatorname{per}_{\omega + \bar{\eta}}$是从$\Omega(X) \oplus \overline{\Omega(X)}$到$\operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{C})$的单射线性映射，且$\dim \Omega(X) \leq g$。
:::

::: exercise exr:sdf-three-kinds {level=4 source=riemann1857}
阿贝尔积分是紧曲面$X$上亚纯微分$\omega$沿$\int_{p_0}^p \omega$的积分。若$\omega$全纯，则它是第一类；若$\omega$有极点且留数全为$0$，则它是第二类；其余情形为第三类。

1. 设$P$为极点集，并设$p_0, p \notin P$。证明：在$p$处的值由$\omega$、$p_0$和$p$确定，至多相差$\omega$在$X \setminus P$上的周期。证明这些周期对每个$q \in P$都包含$2 \pi i \operatorname{Res}_q \omega$。
2. 在$y^2 = x^3 - x$上，找出$dx/y$、$x \, dx/y$和$dx/((x - 2) y)$的类型，并找出所有极点和留数。
3. 设$\omega$为第二类微分。证明在每个极点附近，$\int \omega$是单值亚纯函数。
4. 阅读黎曼如何用奇点和周期的实部来确定他曲面上的积分，并与极点约束@eq:sdf-pole-constraint比较。
:::

::: exercise exr:sdf-fermat-periods {level=4 source=rohrlich1978}
设$C$为费马曲线$x^d + y^d = 1$，其中$d \geq 3$，并设$\zeta = e^{2 \pi i/d}$。对满足$r + s \leq d - 1$的$r, s \geq 1$，令$\omega_{r,s} = x^{r - 1} y^{s - d} \, dx$，这是一个全纯微分。

1. 设$\gamma$为实点路径，其中$x$从$0$到$1$，且$y \geq 0$。证明$\int_\gamma \omega_{r,s} = \frac{1}{d} B(\frac{r}{d}, \frac{s}{d})$，其中$B$是@def:gz-beta中的贝塔函数。
2. 在$C$上设$A(x, y) = (\zeta x, y)$和$B(x, y) = (x, \zeta y)$。证明链$\kappa = \gamma - A \gamma - B \gamma + A B \gamma$是一个循环。
3. 证明$\int_\kappa \omega_{r,s} = \frac{1}{d} (1 - \zeta^r)(1 - \zeta^s) B(\frac{r}{d}, \frac{s}{d})$，并求$A^j B^k \kappa$的积分。
4. Rohrlich 证明，循环$A^j B^k \kappa$生成$H_1(C, \mathbb{Z})$。由此推出$d = 3$的周期格。
:::

::: exercise exr:sdf-compute {level=2 compute=true}
以两种方式计算$I = \int_1^\infty dx/\sqrt{x^3 - x}$，一种使用Go语言包`periods`，另一种使用自己编写的程序。

1. 使用$I = \pi/M(\sqrt{2}, 1)$。平均法迭代多少步可得到$10$位正确的十进制小数？
2. 证明$x = 1 + \tan^2 s$把$I$化为$\int_0^{\pi/2} 2 \, ds/\sqrt{1 + \cos^2 s}$，并用梯形法则分别取$4$、$8$和$16$个等距节点。为什么它收敛得这么快？
3. 对以$-1/2$为中心、半边长$3/4$的正方形使用`Loop`，这个正方形绕着$-1$和$0$转一圈。把$dx/y$沿其提升路径的积分与$2I$比较。
:::

::: exercise exr:sdf-lean {level=2 lean=true}
$dz/z$绕单位圆的周期是$2 \pi i$。用`circleIntegral.integral_sub_inv_of_mem_ball`在Lean中证明它。

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  sorry
```
:::
