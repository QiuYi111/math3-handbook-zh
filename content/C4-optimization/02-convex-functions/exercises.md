---
title: 练习
---

::: exercise exr:cvxf-normal-cone {level=1}
设$C$为一个非空闭凸集，且$x \in C$。

1. 证明 $\partial \iota_C(x) = \{ g : \langle g, y - x \rangle \le 0 \text{ for all } y \in C \}$，且该集合是一个闭凸锥。
2. 求正方形$C = [0, 1]^2$在$x = (\frac12, \frac12)$、$x = (1, \frac12)$和$x = (1, 1)$处的$\partial \iota_C(x)$。
3. 求单位圆盘在点$x$处的$\partial \iota_C(x)$，该点满足$\lVert x \rVert = 1$。
:::

::: exercise exr:cvxf-quasiconvex-line {level=2}
设$f \colon \mathbb{R} \to \mathbb{R}$连续。证明：$f$是拟凸的，当且仅当$f$非增，或$f$非减，或存在一点$c$，使$f$在$(-\infty, c]$上非增、在$[c, \infty)$上非减。
:::

::: exercise exr:cvxf-monotone-convex {level=2}
设$f \colon \mathbb{R}^n \to \mathbb{R}$对所有$x, y$可微，且满足$\langle \nabla f(x) - \nabla f(y), x - y \rangle \ge 0$。证明：$f$是凸函数。把$f$限制在直线$\varphi(t) = f(x + t(y - x))$上，证明$\varphi'$非减；再由 N1，一元可微函数若导数非减，则该函数是凸函数。
:::

::: exercise exr:cvxf-logistic {level=2}
对于向量$a \in \mathbb{R}^n$，其中$a \ne 0$且标签为$b \in \{ -1, 1 \}$，设$\ell(x) = \log(1 + e^{-b \langle a, x \rangle})$为单个样本的逻辑损失。

1. 证明当$u = b \langle a, x \rangle$且$\sigma(u) = 1 / (1 + e^{-u})$时，$\nabla^2 \ell(x) = \sigma(u) \sigma(-u) \, a a^{\mathsf T}$成立。
2. 证明$\ell$是凸函数，且当$L = \frac14 \lVert a \rVert^2$时是 L-光滑的，并且这个$L$是最优常数。
3. 证明$\ell$不是强凸的。$\ell(x) + \frac{\lambda}{2} \lVert x \rVert^2$的$\mu$和$L$分别是什么？
:::

::: exercise exr:cvxf-self-conjugate {level=2}
设$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$为正常函数且$f^* = f$。证明$f(x) = \frac12 \lVert x \rVert^2$。先用@eq:cvxf-fenchel-young（其中$y = x$）。然后证明$g \le h$蕴含$h^* \le g^*$。
:::

::: exercise exr:cvxf-norm-conjugate {level=2}
设$\lVert \cdot \rVert$是$\mathbb{R}^n$上的一个范数，其对偶范数为$\lVert y \rVert_* = \sup_{\lVert x \rVert \le 1} \langle y, x \rangle$。

1. 证明当$\lVert y \rVert_* \le 1$时，$\lVert \cdot \rVert$的共轭为$0$；否则为$+\infty$。
2. 证明$\lVert \cdot \rVert_1$的对偶范数是$\lVert \cdot \rVert_\infty$，且欧几里得范数等于其自身的对偶范数。
3. 求$\frac12 \lVert x \rVert_1^2$的共轭。
:::

::: exercise exr:cvxf-subdifferential-sum {level=2}
设$f_1, f_2$在$\mathbb{R}^n$上为凸函数且取有限值。证明：当$h(x) = \phi(Ax + b)$满足$\phi$（如规则4所述）时，包含关系$\partial f_1(x) + \partial f_2(x) \subseteq \partial (f_1 + f_2)(x)$和$A^{\mathsf T} \partial \phi(Ax + b) \subseteq \partial h(x)$成立；并且当$f_1(x) = f_2(x)$成立时，$\partial f_1(x) \cup \partial f_2(x)$的凸包包含于$\partial \max(f_1, f_2)(x)$。
:::

::: exercise exr:cvxf-linear-fractional {level=2}
设$P = \{ x : Gx \le h \}$是有界多面体，且$c^{\mathsf T} x + d > 0$在$P$上成立。考虑在$P$上最小化$(a^{\mathsf T} x + b) / (c^{\mathsf T} x + d)$的问题。令$s = 1 / (c^{\mathsf T} x + d)$，$z = s x$。证明该问题等价于以下线性规划：
$$ \text{minimize } a^{\mathsf T} z + b s \quad \text{subject to } Gz \le h s , \ c^{\mathsf T} z + d s = 1 , \ s \ge 0 . $$
:::

::: exercise exr:cvxf-legendre-compute {level=2 compute=true}
使用`Conjugate`包中的`examples/C4/convfn`。

1. 在网格$-3, -2.99, \dots, 3$上对$f(x) = \frac13 \lvert x \rvert^3$取样，计算其在斜率$-4, -3.99, \dots, 4$处的共轭，并与$\frac23 \lvert y \rvert^{3/2}$比较。误差在哪里最大？为什么？
2. 计算$\cos x$在$[0, 4\pi]$上样本的双共轭，并与$\cos x$一起作图。两者在哪些区间上一致？
:::

::: exercise exr:cvxf-lean-convex {level=2 lean=true}
Mathlib 用`ConvexOn ℝ s f`表示函数`f`在集合`s`上为凸。证明$x^2 + \lvert x \rvert$在$\mathbb{R}$上是凸的。用`Even.convexOn_pow`表示$x^2$，用`convexOn_univ_norm`表示$\lVert x \rVert = \lvert x \rvert$，用`ConvexOn.add`表示两函数之和。

```lean
import Mathlib

theorem convexOn_sq_add_norm :
    ConvexOn ℝ Set.univ (fun x : ℝ => x ^ 2 + ‖x‖) := by
  sorry
```
:::

::: lean exr:cvxf-lean-convex
:::

::: exercise exr:cvxf-first-order-proof {level=3}
证明@thm:cvxf-first-order的第2部分。设$f$在开凸集$C$上可导。

1. 设不等式@eq:cvxf-first-order在$x \ne y$处严格成立。令$x \ne y$，并设$0 < t < 1$和$z = (1 - t) x + t y$。把$z$处的严格不等式分别用于点$x$和$y$，再将两个结果分别乘以权重$1 - t$和$t$后相加。由此得出$f$是严格凸的。
2. 设$f$严格凸且$x \ne y$。在$x$处应用定理第1部分，取$x$与$y$的中点$m$，并与$f(m) < \frac12 f(x) + \frac12 f(y)$比较。
3. 函数$x^4$是严格凸的，且$f''(0) = 0$。检验它在$x = 0$处是否满足第2部分的条件，并说明为什么@prop:cvxf-hessian-test的海森矩阵判别法对严格凸性没有逆命题。
:::

::: exercise exr:cvxf-continuity-proof {level=3}
按定理后给出的三个步骤证明@thm:cvxf-continuity。第一步，选取$\delta$，使顶点$x \pm \delta e_i$位于$\operatorname{dom} f$内部。然后使用以这些顶点为顶点的交叉多面体，它包含球$B(x, \delta / \sqrt{n})$；再利用其每一点都是其顶点的凸组合这一事实。第三步，对于$y, z \in B(x, r)$（其中$y \ne z$），令$w = z + r (z - y) / \lVert z - y \rVert$，并将$z$写成$y$与$w$的凸组合。
:::

::: exercise exr:cvxf-cocoercive-proof {level=3}
按定理后给出的思路证明@prop:cvxf-cocoercive。

1. 证明$g(z) = f(z) - \langle \nabla f(x), z \rangle$是凸函数且L-光滑，并在$z = x$处取得最小值。
2. 将@eq:cvxf-sufficient-decrease应用于$g$在$y$处，得到$f(x) \le f(y) - \langle \nabla f(x), y - x \rangle - \frac{1}{2L} \lVert \nabla f(y) - \nabla f(x) \rVert^2$。
3. 交换 $x$ 和 $y$ 并相加。
:::

::: exercise exr:cvxf-fenchel-history {level=4 source=fenchel1949}
兰兰1949年的论文中定义了凸函数的共轭，如@def:cvxf-conjugate所示。在此之前，力学使用了勒让德变换：对于一个$C^2$函数$f$在$\mathbb{R}$上的定义，具有$f'' > 0$且$f'$到$\mathbb{R}$的映射，其变换为$g(y) = x y - f(x)$，其中$f'(x) = y$。

1. 证明$g = f^*$，证明$g' = (f')^{-1}$，并证明$g$的勒让德变换为$f$。
2. 设$L(v) = \frac12 m v^2$为质量为$m$的自由粒子的拉格朗日量。求其勒让德变换$H(p)$，即以动量$p$表示的能量。
:::
