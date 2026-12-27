---
title: 练习
---

::: exercise exr:cano-quarter-turn {level=1}
证明$(q, p) \mapsto (p, -q)$是$\mathbb{R}^{2n}$上的辛映射。若把它连续应用两次，得到哪个映射？
:::

::: exercise exr:cano-squares {level=1}
对$n = 1$，由@eq:cano-bracket-coordinates计算$\{q^2, p^2\}$，并验证@eq:cano-square-bracket。
:::

::: exercise exr:cano-scaling {level=1}
设$c \ne 0$。证明$(q, p) \mapsto (cq, p/c)$是辛映射。当$a, b$取何值时，$(q, p) \mapsto (aq, bp)$是辛映射？
:::

::: exercise exr:cano-bracket-rules {level=2}
由@eq:cano-bracket-derivative证明@prop:cano-bracket-rules。
:::

::: exercise exr:cano-angular {level=2}
证明@prop:cano-angular-brackets。先证明对常向量$\mathbf{a}$和$\mathbf{b}$有$\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q}$。
:::

::: exercise exr:cano-linear {level=2}
证明 @prop:cano-linear。
:::

::: exercise exr:cano-euler-canonical {level=2}
证明 @prop:cano-euler-canonical。
:::

::: exercise exr:cano-verlet-composition {level=2}
把@eq:cano-verlet的步骤$S_h$写成三个辛映射的复合，并证明@prop:cano-verlet-canonical。
:::

::: exercise exr:cano-log-map {level=2}
在$q > 0$、$0 < p < \pi$上，设$Q = \ln(\sin p/q)$和$P = q\cot p$。证明$(q, p) \mapsto (Q, P)$是辛映射且为单射。
:::

::: exercise exr:cano-polar-lift {level=2}
设$h(x, y) = (r, \theta)$为平面（除去射线$y = 0$、$x \le 0$）上的极坐标。证明余切提升得到$p_r = (xp_x + yp_y)/r$和$p_\theta = xp_y - yp_x$。将$\frac12(p_x^2 + p_y^2)$写成新坐标下的形式。
:::

::: exercise exr:cano-jacobi {level=3}
用两种方法证明@thm:cano-jacobi-identity。

1. 将@eq:cano-bracket-fields应用于函数$h$。
2. 在辛坐标下计算，不使用@eq:cano-bracket-fields。证明求和式中的每一项都恰好含有一个二阶导数。再证明$f$的二阶导数全部消失，并利用求和式的对称性。
:::

::: exercise exr:cano-characterization {level=3}
证明@thm:cano-characterization。从括号到形式的推导，使用@prop:cano-fields。
:::

::: exercise exr:cano-darboux-planar {level=3}
证明@prop:cano-darboux-planar。举例说明：若$f$在某处为零，则$dX \wedge dY = \sigma$可能给不出一个坐标卡。
:::

::: exercise exr:cano-kepler-algebra {level=3}
证明@prop:cano-kepler-algebra。用$m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$表示，其中$\mathbf{W} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p}$，$\mathbf{u} = \mathbf{q}/\lvert\mathbf{q}\rvert$。对于最后一个结论，使用矩阵
$$ R(\mathbf{a}, \mathbf{b}) = \begin{pmatrix} \hat{\mathbf{a}} & \mathbf{b} \\ -\mathbf{b}^{\mathsf T} & 0 \end{pmatrix} , \qquad \hat{\mathbf{a}}\mathbf{x} = \mathbf{a} \times \mathbf{x} . $$
:::

::: exercise exr:cano-moser {level=4 source=moser1965}
莫泽用一条路径把两个形式连接起来，并沿这条路径进行移动。

1. 设$M$为一个无边界的紧致连通定向流形，维数为$n \ge 1$，且$\mu_0$、$\mu_1$为正体积形式，满足$\int_M\mu_0 = \int_M\mu_1$。定义$\mu_t = \mu_0 + t(\mu_1 - \mu_0)$。证明存在一个形式$\alpha$及场$Z_t$，满足$\mu_1 - \mu_0 = d\alpha$和$i_{Z_t}\mu_t = -\alpha$。
2. 设$\psi_t$是满足$\frac{d}{dt}\psi_t = Z_t \circ \psi_t$和$\psi_0 = \mathrm{id}$的映射。证明$\psi_1$是$M$到$\psi_1^*\mu_1 = \mu_0$的微分同胚。
3. 修改论证，使其证明@thm:cano-darboux。
:::

::: exercise exr:cano-modified-hamiltonian {level=4 source=hairer2006}
设$S_h$是Störmer-Verlet方法在$T = \frac12p^2$与$\mathbb{R}$上光滑的$U(q)$下的步长。对函数$G$，定义$\mathsf{A}G = \{G, T\}$和$\mathsf{B}G = \{G, U\}$。

1. 证明$G \circ S_h$在$h$中的泰勒级数是形式乘积$e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}G$。
2. 求$H_2$，使$\tilde{H}_h = H + h^2H_2$在紧集上满足$\tilde{H}_h \circ S_h - \tilde{H}_h = O(h^5)$。验证@eq:cano-modified-verlet。
3. 假设点$S_h^k(z_0)$在$kh \le t$时始终位于一个紧集内。证明$\lvert H(S_h^kz_0) - H(z_0) \rvert \le C(h^2 + th^4)$，其中$C$与$h \le 1$、$k$和$t$无关。
4. 对初始值为$(1, 0)$的单摆，求到$h^2$阶的最大能量误差。将其与@ex:cano-pendulum-energy比较。
:::

::: exercise exr:cano-compute {level=2 compute=true}
对@ex:cano-pendulum-energy中的四种方法取$h = 0.1$和$h = 0.2$，把最大能量误差列成表，分别列出到$t = 10$、$10^3$和$10^4$时的结果。哪些误差随$t$增大而增长？当$h$减半时，每个误差变化多少倍？
:::

::: exercise exr:cano-lean {level=2 lean=true}
在Lean中证明$J^2 = -I$和$J^{\mathsf T} = -J$。Mathlib的`Matrix.J`在我们的记法中为$-J$，而这两个事实不依赖于此符号。

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 := by
  sorry

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ := by
  sorry
```
:::
