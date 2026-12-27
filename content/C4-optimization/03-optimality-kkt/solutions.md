---
title: 答案与解法
---

## 自我检测

::: answer chk:kkt-problems
最小化 $-xy$，满足约束条件 $x + y - 4 \le 0$、$-x \le 0$ 和 $-y \le 0$。可行域是一个闭合三角形，因此由 @prop:kkt-existence可知存在最优解；该最优解为 $(2, 2)$。目标函数 $-xy$的海森矩阵的行向量为 $(0, -1)$ 和 $(-1, 0)$，其为不定矩阵，故该问题不是凸规划问题。第二个问题最小化 $-\log x - \log y$，该函数在开象限上是凸的，并带有仿射约束。因此，该问题是在该集合上的凸规划问题，且具有相同的最优解。
:::

::: answer chk:kkt-unconstrained
梯度 $(3x^2 - 3, \ 2y)$ 在 $(1, 0)$ 和 $(-1, 0)$ 处为零。Hessian 矩阵是对其角元素为 $6x$ 和 $2$ 的对角矩阵。在 $(1, 0)$ 处，特征值 $6$ 和 $2$ 为正，因此这是一个严格局部极小点。在 $(-1, 0)$ 处，特征值为 $-6$ 和 $2$，因此这是一个鞍点。该局部极小点不是全局极小点，因为 $f(x, 0) \to -\infty$ 当 $x \to -\infty$ 时成立。
:::

::: answer chk:kkt-convex-set
将 $(2, -1, 0)$ 截断至盒子内得到 $(1, 0, 0)$。此时为 $\nabla f = (-2, 2, 0)$。第一个坐标达到其上界，对应 $-\partial_1 f = 2 \ge 0$；第二个坐标达到其下界，对应 $-\partial_2 f = -2 \le 0$；第三个坐标达到其下界，对应 $-\partial_3 f = 0 \le 0$。因此得到 $-\nabla f \in N_C(x)$，而 $(1, 0, 0)$ 是最优解。
:::

::: answer chk:kkt-theorem
约束是 $g = 2 - x - y \le 0$。平稳性表示为 $(2x, 2y) + \lambda (-1, -1) = 0$。当 $\lambda = 0$ 时，该点为 $(0, 0)$，该点不可行。在活动约束下，有 $x = y = \lambda / 2$ 和 $x + y = 2$，因此 $x = y = 1$ 和 $\lambda = 2 \ge 0$。最优解为 $(1, 1)$。
:::

::: answer chk:kkt-second-order
在$(0, 0)$处有$(0, 2) + \nu (0, -c) = 0$，因此$\nu^* = 2/c$。拉格朗日函数的海森矩阵是主对角线上元素为$-2 + 2\nu^* = -2 + 4/c$和$2$的对角矩阵。约束条件的切空间由$(1, 0)$张成，因此约化海森矩阵为$-2 + 4/c$。当$c < 2$成立时，该矩阵为正定，故原点是一个严格局部极小值点。在约束$y = x^2/c$下，有$f = x^4/c^2 + (2/c - 1) x^2$。当$c = 2$成立时，其值为$x^4/4$，因此原点仍为严格极小值点，尽管该检验无结论。当$c > 2$成立时，它并非极小值点。
:::

::: answer chk:kkt-convex
每一个具有$x$的$2 < x < 4$，例如$x = 3$，都是Slater点。在$x^* = 2$处，站优性表示为$2 \cdot 2 + \lambda (2 \cdot 2 - 6) = 0$，因此$\lambda^* = 2$。然后$x^2 + 1 + 2 (x - 2)(x - 4) = 3x^2 - 12x + 17 = 3 (x - 2)^2 + 5$，其最小值为$5$，出现在$x = 2$。
:::

::: answer chk:kkt-worked
由三角形的对称性 $(x, y) \mapsto (y, x)$ 可知，最接近 $(-1, 3)$ 的点是 $(0, 1)$，其乘数为 $3$（对应 $x \ge 0$）、$0$（对应 $y \ge 0$）和 $2$（对应 $x + y \le 1$）。对于总功率 $6$，三个通道均开启：$3\nu - 7 = 6$ 产生 $\nu = \frac{13}{3} > 4$，功率为 $(\frac{10}{3}, \frac73, \frac13)$。
:::

## 练习题

::: solution exr:kkt-disc-linear
站稳性由$(1, 1) + 2 \lambda (x, y) = 0$给出，因此$\lambda \ne 0$，约束是活跃的且$x = y = -1/(2\lambda)$。接着$x^2 + y^2 = 1$得出$x = y = -1/\sqrt2$和$\lambda = 1/\sqrt2$。点$(1, 1)/\sqrt2$需要$\lambda = -1/\sqrt2 < 0$。该圆盘是紧集，因此存在极小值点。LICQ在每一点成立，所以极小值点是KKT点，且为$-(1, 1)/\sqrt2$。
:::

::: solution exr:kkt-half-disc-active
写出$g_1 = x^2 + y^2 - 1$和$g_2 = -y$。在$(1, 0)$时，两者均活跃，梯度为$(2, 0)$和$(0, -1)$。在$(0, 1)$时，仅$g_1$活跃，梯度为$(0, 2)$。在$(0, 0)$时，仅$g_2$活跃，梯度为$(0, -1)$。每种情况下活跃的梯度线性无关，因此满足LICQ条件。
:::

::: solution exr:kkt-saddle-line
是的，在直线$y = 0$上，$f = x^2 \ge 0$，因此$(0, 0)$是一个严格的全局极小点。函数$f$的海森矩阵是主对角线元素为$2$和$-2$的对角矩阵，它是不定的。但$\nabla f(0, 0) = 0$给出$\nu^* = 0$，所以$H$是$f$的海森矩阵，临界锥是直线$d_2 = 0$。在该处，$d^{\mathsf T} H d = 2 d_1^2 > 0$成立于$d \ne 0$，且@thm:kkt-second-order的第二部分适用。
:::

::: solution exr:kkt-triangle
最小化 $\frac12 (x - 2)^2 + \frac12 (y - 1)^2$，满足 $g_1 = -x$、$g_2 = -y$ 和 $g_3 = x + y - 1$。尝试 $(1, 0)$：$g_1$ 不活跃，因此 $\lambda_1 = 0$，且平稳性条件为 $(-1, -1) + \lambda_2 (0, -1) + \lambda_3 (1, 1) = 0$。所以得到 $\lambda_3 = 1$ 和 $\lambda_2 = 0$。该问题为凸问题，因此 $(1, 0)$ 是最优解。约束 $y \ge 0$ 以零乘子形式活跃：该点是向量 $x + y = 1$ 上的投影，恰好落在顶点处。
:::

::: solution exr:kkt-water-three
平稳性是$-1/(\alpha_i + p_i) - \lambda_i + \eta = 0$与$\eta = 1/\nu = \frac13$。对于$i = 1, 2$，是$\alpha_i + p_i = 3$和$\lambda_i = 0$。对于$i = 3$，是$p_3 = 0$和$\lambda_3 = \frac13 - \frac14 = \frac1{12} \ge 0$。功率之和为$3$，且$\lambda_3 p_3 = 0$。第三通道在$\nu > 4$时获得功率，即当总功率超过$(4 - 1) + (4 - 2) = 5$时。
:::

::: solution exr:kkt-price
角点为 $(x_\varepsilon, 1 + \varepsilon)$，含 $x_\varepsilon = \sqrt{5 - (1 + \varepsilon)^2}$。存在 $(1, 2) = \lambda_1 (2x_\varepsilon, 2 + 2\varepsilon) + \lambda_2 (0, 1)$，产生 $\lambda_1 = 1/(2 x_\varepsilon)$ 和 $\lambda_2 = 2 - (1 + \varepsilon)/x_\varepsilon$，两者在小的 $\varepsilon$ 时均为正。因此该角点为极小值点，其值为 $f(\varepsilon) = -x_\varepsilon - 2 (1 + \varepsilon)$。其导数为 $(1 + \varepsilon)/x_\varepsilon - 2$，在 $\varepsilon = 0$ 处为 $\frac12 - 2 = -\frac32$。
:::

::: solution exr:kkt-no-multiplier
两个半径为$1$的圆盘仅在原点相切，因此可行域是$\{ (0, 0) \}$，原点是最小值点。没有一点同时满足$g_i < 0$，因此Slater条件不成立。在原点处，$\nabla g_1 = (-2, 0)$且$\nabla g_2 = (2, 0)$，而站定性条件$(1, 1) + \lambda_1 (-2, 0) + \lambda_2 (2, 0) = 0$在第二坐标上不成立。
:::

::: solution exr:kkt-mfcq-not-licq
三个梯度$(-1, 0)$、$(0, -1)$和$(-1, -1)$位于$\mathbb{R}^2$内，因此它们线性相关，LICQ不成立。方向$d = (1, 1)$给出内积$-1$、$-1$和$-2$，因此MFCQ成立。在象限$f = x + 2y \ge 0 = f(0, 0)$上，所以原点是一个极小值点。站定性表达为$(1, 2) = \lambda_1 (1, 0) + \lambda_2 (0, 1) + \lambda_3 (1, 1)$。其满足$\lambda \ge 0$的解为$\lambda = (1 - t, 2 - t, t)$，对应于$0 \le t \le 1$的乘子的一段。
:::

::: solution exr:kkt-entropy
利用两个方程的乘子 $\eta$ 和 $\beta$，平稳性可表示为 $\log p_i + 1 + \eta + \beta a_i = 0$，因此 $p_i = e^{-1 - \eta} e^{-\beta a_i}$，而 $\sum_i p_i = 1$ 给出 $p_i = e^{-\beta a_i} / Z(\beta)$。均值 $m(\beta) = \sum_i a_i p_i$ 的导数为 $-\sum_i (a_i - m(\beta))^2 p_i < 0$，因为 $a_i$ 并不全相等。当 $\beta \to -\infty$ 时，它趋近于 $\max a_i$，当 $\beta \to +\infty$ 时趋近于 $\min a_i$，因此在恰好一个 $\beta$ 处为 $m(\beta) = m$。目标函数在 $p > 0$ 上严格凸，约束为仿射函数，因此该 KKT 点是唯一的最小值点。
:::

::: solution exr:kkt-portfolio-compute
写出$-w_i \le 0$乘以$\lambda_i$。不考虑活动符号时，@prop:kkt-markowitz的公式给出$w \approx (-0.116, 0.483, 0.634)$，这不可行。当$w_1 = 0$活动，$w = (0, 0.25, 0.75)$和$\lambda_1 \approx 0.108 \ge 0$时，这就是极小化点，具有$\sigma \approx 0.320$。当$w_2 = 0$时，$w = (0.125, 0, 0.875)$可行但$\lambda_2 \approx -0.112 < 0$。当$w_3 = 0$时，$w = (-0.75, 1.75, 0)$不可行。当有两个或三个活动符号时，四个或五个约束方程位于$\mathbb{R}^3$中，因此它们是线性相关的，对每一个$r$系统都是奇异的。单个资产组合无论如何都无法达到收益$0.13$。
:::

::: solution exr:kkt-frontier-compute
短空头头寸的风险位于双曲线 $\sigma^2 = (A r^2 - 2Br + C)/D$上。在 $w \ge 0$的情况下，两个前沿在 $0.0661$与 $0.1223$之间的网格点上一致，此时 $w_3$和 $w_1$在 @prop:kkt-markowitz处变号。超出该范围，符号前沿严格位于右侧：它使用位于 $0.0661$下方的资产1和资产2，以及位于 $0.1223$上方的资产2和资产3。
:::

::: solution exr:kkt-lean-fermat
```lean
import Mathlib

theorem deriv_zero_of_isLocalMin (f : ℝ → ℝ) (a : ℝ) (h : IsLocalMin f a) :
    deriv f a = 0 :=
  h.deriv_eq_zero
```

若`f`在`a`处可导，Mathlib 通过费马法则证明该命题。若不可导，则`deriv f a`为$0$，由定义可知。
:::

::: solution exr:kkt-variational-proof
设 $x_k = x^* + t_k d_k \in S$与$t_k \to 0$、$t_k > 0$及$d_k \to d$。则$x_k \to x^*$，因此对大的$k$有$f(x_k) \ge f(x^*)$。可微性给出$f(x_k) - f(x^*) = t_k \langle \nabla f(x^*), d_k \rangle + o(t_k) \ge 0$。除以$t_k$，并取$k \to \infty$得$\langle \nabla f(x^*), d \rangle \ge 0$。
:::

::: solution exr:kkt-licq-proof
由 LICQ 可知，行$\nabla g_i(x)$、$i \in \mathcal{A}(x)$和$\nabla h_j(x)$满秩，故$u$存在。若$d = 0$，则无需证明。设$\varepsilon > 0$和$v = d + \varepsilon u$。则$\langle \nabla h_j(x), v \rangle = 0$，所以@lem:lag-tangent-curves给出一条$C^1$曲线$\gamma$，满足$h(\gamma(t)) = 0$、$\gamma(0) = x$和$\gamma'(0) = v$；当$p = 0$时，取$\gamma(t) = x + tv$。对活跃的$i$，当$t > 0$较小时有$g_i(\gamma(t)) = t \langle \nabla g_i(x), v \rangle + o(t) \le -\varepsilon t + o(t) < 0$，而不活跃的$g_i$保持为负。因此$\gamma(t) \in S$，而$x_k = \gamma(1/k)$表明$v \in T_S(x)$。由于$T_S(x)$是闭集，$d = \lim_{\varepsilon \to 0} v$属于它。
:::

::: solution exr:kkt-second-order-proof
设$d \in \mathcal{C}(x^*, \lambda^*)$，$d \ne 0$，并设$E$为满足$\langle \nabla g_i(x^*), d \rangle = 0$的活跃$i$。由 LICQ 可知，$g_i$、$i \in E$以及所有$h_j$的梯度线性无关，且$d$与它们正交，因此@lem:lag-tangent-curves给出曲线$\gamma$。其他活跃的$g_i$满足$\langle \nabla g_i(x^*), d \rangle < 0$，所以当$t > 0$较小时，它们在$\gamma(t)$处为负；不活跃的约束也为负。故$\gamma(t) \in S$。若$\lambda^*_i > 0$，则由临界锥的定义得$i \in E$，因此对所有$i$有$\lambda^*_i g_i(\gamma(t)) = 0$，且$f(\gamma(t)) = \mathcal{L}(\gamma(t))$。由于$\nabla_x \mathcal{L}(x^*) = 0$，泰勒公式给出$\mathcal{L}(y) = \mathcal{L}(x^*) + \frac12 (y - x^*)^{\mathsf T} H (y - x^*) + o(\lVert y - x^* \rVert^2)$。由$y = \gamma(t)$和$(\gamma(t) - x^*)/t \to d$，
$$ 0 \le f(\gamma(t)) - f(x^*) = \tfrac12 t^2 d^{\mathsf T} H d + o(t^2) , $$
所以 $d^{\mathsf T} H d \ge 0$。
:::

::: solution exr:kkt-slater-equality
三元组的集合$\mathcal{G}$是凸集，因为$g$和$f$是凸的，而$Ax - b$是仿射的，且该集合不包含满足$(0, 0, t)$的点，其中$t < p^*$成立。由@prop:cvxs-disjoint-separation可知存在$(\lambda, \nu, \mu) \ne 0$，使得$\langle \lambda, u \rangle + \langle \nu, v \rangle + \mu t \ge \mu p^*$位于$\mathcal{G}$上。增大$u$和$t$可得$\lambda \ge 0$与$\mu \ge 0$。假设$\mu = 0$，则对所有$x$有$\langle \lambda, g(x) \rangle + \langle \nu, Ax - b \rangle \ge 0$。在Slater点处，这给出$\lambda = 0$。于是仿射函数$\langle \nu, Ax - b \rangle$在$\mathbb{R}^n$上非负，因此由行的独立性可得$A^{\mathsf T} \nu = 0$和$\nu = 0$，矛盾。故$\mu > 0$成立。将等式两边除以$\mu$，得到对所有$x$成立的$f(x) + \langle \lambda, g(x) \rangle + \langle \nu, Ax - b \rangle \ge p^*$，并如@thm:kkt-convex-slater证明中的第4步完成证明。
:::

::: solution exr:kkt-karush
1. 设$\gamma$为$d$的曲线。则$x_k = \gamma(1/k)$位于$S$中，并且$k(x_k - x^*) \to d$，因此$d \in T_S(x^*)$。由@prop:kkt-tangent-linearized可得$\mathcal{F}(x^*) = T_S(x^*)$。证明@thm:kkt-licq的前4步仅通过此等式使用LICQ，除了乘子的唯一性。
2. 在原点处，$g_1 = -y$和$g_2 = y - x^3$均活跃，梯度分别为$(0, -1)$和$(0, 1)$。因此$\mathcal{F}(0) = \{ d : d_2 = 0 \}$包含$(-1, 0)$。具有此速度的曲线在$t > 0$较小时有$x < 0$，但在$S$上有$x^3 \ge y \ge 0$，故该处有$x \ge 0$。
:::

::: solution exr:kkt-kuhn-tucker
在满足 $-F_k(x) \le 0$ 的条件下，最小化 $-g(x)$，使用乘子 $u_k$ 和 $-x_i \le 0$，再使用乘子 $s_i$。站arity 条件为 $-\nabla g(x) - \sum_k u_k \nabla F_k(x) - s = 0$，因此得到 $s = -\nabla_x \varphi$。符号 $s \ge 0$ 变为 $\nabla_x \varphi \le 0$。互补松弛条件 $s_i x_i = 0$ 表明 $\langle x, \nabla_x \varphi \rangle$ 的每一项都消失；每一项为 $\le 0$，因此这等价于总和为 $0$。由于 $\nabla_u \varphi = F(x)$，剩余条件为可行性 $F(x) \ge 0$、符号 $u \ge 0$ 以及互补松弛条件 $\langle u, F(x) \rangle = 0$，其中每一项都有一个符号。
:::
