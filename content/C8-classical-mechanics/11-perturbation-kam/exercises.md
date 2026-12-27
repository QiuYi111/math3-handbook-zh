---
title: 练习
---

::: exercise exr:kam-mean-sin {level=1}
计算$\sin^2t$在一个周期内的平均值。将方程$x' = -\varepsilon x\sin^2t$、$x(0) = 1$取平均，并将结果与精确解进行比较。
:::

::: exercise exr:kam-rotor-area {level=1}
计算映射 @eq:kam-rotor的雅可比行列式。然后将该映射表示为两个剪切变换的复合，并求其逆映射。
:::

::: exercise exr:kam-fixed-points {level=1}
求$K > 0$时@eq:kam-rotor在圆柱面上的所有不动点。求导数的特征值，并判断不动点在何处是鞍点，何处是椭圆点。
:::

::: exercise exr:kam-accelerator {level=1}
设 $K = 2\pi$。沿 @eq:kam-rotor 的轨道从 $(q, p) = (\pi/2, 0)$ 出发。得出对于 $K = 2\pi$，不存在环绕圆柱的不变圆。
:::

::: exercise exr:kam-kapitza {level=2}
证明 @prop:kam-kapitza。
:::

::: exercise exr:kam-section-area {level=2}
证明 @prop:kam-section-area。
:::

::: exercise exr:kam-homological {level=2}
设 $\nu = (1, \sqrt2)$。解 @eq:kam-homological得 $h = \cos\varphi_1\cos\varphi_2 + \sin(3\varphi_1 - 2\varphi_2)$。解中哪一项最大，为什么？对于哪些 $\nu$，此 $h$无解？
:::

::: exercise exr:kam-golden {level=2}
设 $\alpha = (\sqrt5 - 1)/2$。证明对所有 $z \in \mathbb{Z}^2$、$z \ne 0$，有 $\lvert z_1 + z_2\alpha\rvert \ge \gamma/\lvert z\rvert$，其中满足 $\gamma = (3 - \sqrt5)/2$。提示：乘以 $z_1 + z_2\alpha'$，其中 $\alpha'$是 $x^2 + x - 1$的另一个根。
:::

::: exercise exr:kam-duffing {level=2}
证明 @prop:kam-lindstedt-duffing。对于上下界，将 $x = A\sin u$ 代入周期积分中。
:::

::: exercise exr:kam-rope {level=2}
由小摆动的作用导出定律 @eq:kam-rope-laws。水平位移 $\ell q_{\max}$ 如何随 $\ell$ 变化？若 $g = 9.81$ m/s、$^2$，且绳长从 $1$ m 增长到 $2$ m，给出这些定律成立的时间。
:::

::: exercise exr:kam-averaging {level=3}
证明 @thm:kam-averaging。
:::

::: exercise exr:kam-adiabatic {level=3}
证明 @prop:kam-adiabatic。
:::

::: exercise exr:kam-diophantine-measure {level=3}
证明 @prop:kam-diophantine-measure。
:::

::: exercise exr:kam-resonance-pendulum {level=3}
证明 @prop:kam-resonance-pendulum。
:::

::: exercise exr:kam-kolmogorov {level=4 source=kolmogorov1954}
这是柯尔莫哥洛夫迭代的一个步骤。设$\nu$满足@eq:kam-diophantine，且
$$ H = \langle\nu, I\rangle + \tfrac12\langle Q(\varphi)I, I\rangle + \varepsilon\bigl( A(\varphi) + \langle B(\varphi), I\rangle \bigr) , $$ {#eq:kam-exr-kolmogorov}
其中对称矩阵$Q$、函数$A$和向量$B$在区域$T^n$上是光滑的。为简化问题，$H$在$I$中不含三阶或更高阶的项。设$Q$的平均值$\bar Q$是可逆的。寻找一个生成函数$\langle\varphi, I'\rangle + \varepsilon(X(\varphi) + \langle\xi, \varphi\rangle + \langle Y(\varphi), I'\rangle)$，满足$\xi \in \mathbb{R}^n$。证明$X$、$\xi$和$Y$可以选取使得在新变量下成立。
$$ H = E' + \langle\nu, I'\rangle + \tfrac12\langle Q'(\varphi')I', I'\rangle + O(\varepsilon^2) $$ {#eq:kam-exr-step}
其中$E'$是常数，$Q' = Q + O(\varepsilon)$，对每个有界的$I'$成立。你在何处用到$\bar Q$可逆？
:::

::: exercise exr:kam-poincare {level=4 source=poincare1892}
设$n = 2$，设$D$是开连通集，并设$H_0$满足@eq:kam-nondegenerate。设$F = F_0 + \varepsilon F_1 + \cdots$在$T^2 \times D$上具有光滑系数，并且对$\varepsilon$的每一阶，都有$\{F, H_0 + \varepsilon H_1\} = 0$。（a）证明$F_0$只依赖于$I$。（b）设$f_z(I)$和$h_z(I)$分别是$F_1$和$H_1$的傅里叶系数。证明$\langle z, \nu\rangle f_z = \langle z, \partial F_0/\partial I\rangle h_z$。（c）设对所有$z \ne 0$和所有$I$，都有$h_z(I) \ne 0$。证明$dF_0$和$dH_0$在每一点处都线性相关。（d）给出一个满足（c）的假设的解析函数$H_1$。
:::

::: exercise exr:kam-compute-rotor {level=2 compute=true}
程序@alg:kam-rotor。绘制$40$点的$1000$轨道，针对$K = 0.5$和$K = 2$。沿$(0.1, 0)$的轨道进行$100\,000$次踢动，报告最大的$\lvert p\rvert$。然后将初始值改变$10^{-9}$。每次$K$会发生什么变化？
:::

::: exercise exr:kam-lean {level=2 lean=true}
对于$\nu = (1, x)$，鸽笼原理证明@prop:kam-dirichlet可得一个$z$，具有$0 < z_2 \le N$。在Lean中证明这一点。查找Mathlib中的`Real.exists_int_int_abs_mul_sub_le`。

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  sorry
```
:::
