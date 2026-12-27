---
title: 答案与解法
---

## 自我检测

::: answer chk:lag-curve
1. $f(\cos t, \sin t) = \cos t + \sin t = \sqrt2 \sin(t + \pi/4)$。最大值是$\sqrt2$，在$t = \pi/4$处取得，即点$(1, 1)/\sqrt2$。最小值是$-\sqrt2$，在$t = 5\pi/4$处取得，即点$-(1, 1)/\sqrt2$。
2. $\nabla f = (1, 1)$和$\nabla g = (2, 0)$。它们不在同一条直线上。$(1, 0)$处的切线方向是$(0, 1)$，而$\nabla f \cdot (0, 1) = 1 > 0$，所以当沿圆逆时针向上移动时，$f$增大。
:::

::: answer chk:lag-theorem
1. 椭圆是紧致的，$\nabla g = (2x, 8y)$仅在原点处为零，而原点不在椭圆上。方程为$1 = 2\lambda x$和$2 = 8\lambda y$，因此得$x = 1/(2\lambda)$和$y = 1/(4\lambda)$。约束条件给出$1/(4\lambda^2) + 1/(4\lambda^2) = 8$，所以得$\lambda = \pm\tfrac14$。对于$\lambda = \tfrac14$，该点为$(2, 1)$，对应$f = 4$；对于$\lambda = -\tfrac14$，该点为$(-2, -1)$，对应$f = -4$。最大值为4，最小值为$-4$。
2. 现在$1/(2\lambda^2) = c$，所以在最大值处$\lambda = 1/\sqrt{2c}$，该点是$(\sqrt{2c}/2, \sqrt{2c}/4)$，且$M(c) = \sqrt{2c}$。于是$M'(c) = 1/\sqrt{2c}$，它在$c = 8$处等于$\tfrac14$，也就是第1部分的乘子。
:::

::: answer chk:lag-several
1. 这些方程是 $(1, 0, 0) = \lambda (2x, 2y, 2z) + \mu (0, 1, 1)$。后两个方程给出 $2\lambda y = 2\lambda z = -\mu$。若 $\lambda = 0$，第一个方程给出 $1 = 0$，因此得到 $\lambda \ne 0$ 和 $y = z$。平面方程给出 $y = z = \tfrac12$，球面方程给出 $x^2 = \tfrac12$。$x$的最大值是 $1/\sqrt2$，在 $(1/\sqrt2, \tfrac12, \tfrac12)$处取得，最小值是 $-1/\sqrt2$。
2. 梯度$(2x, 2y, 2z)$和$(0, 1, 1)$仅在$x = 0$和$y = z$成立时才相关。此时平面给出$y = z = \tfrac12$和$x^2 + y^2 + z^2 = \tfrac12 \ne 1$。因此不存在这样的点位于圆上。
:::

::: answer chk:lag-applications
1. 由@prop:lag-am-gm，取$n = 3$，得$xyz \le \big((x + y + z)/3\big)^3 = 8$，等号在$(2, 2, 2)$处成立。所以最大值是8。
2. 矩阵是 $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$，特征值为 3 和 1，对应的特征向量是 $(1, 1)$ 和 $(1, -1)$。由 @prop:rayleigh-quotient-extremum可知，最大值为 3，出现在 $\pm(1, 1)/\sqrt2$，最小值为 1，出现在 $\pm(1, -1)/\sqrt2$。
:::

::: answer chk:lag-inequality
1. 在内部，$\nabla(xy) = (y, x) = \mathbf{0}$只在原点成立，那里$f = 0$。原点是鞍点：在直线$y = x$上$f > 0$，在直线$y = -x$上$f < 0$。在边界上，@ex:lag-circle给出最大值1，在$\pm(1, 1)$处取得；最小值$-1$在$\pm(1, -1)$处取得。这些是该圆盘上的极值。
2. 在$(1, 1)$处，方程$(1, 1) = \lambda (2, 2)$给出$\lambda = \tfrac12 \ge 0$，正如@prop:lag-boundary-sign对最大值的要求。在最小值点，$\lambda = -\tfrac12 \le 0$。
:::

## 练习题

::: solution exr:lag-practice
1. 这些方程是$2xy = 2\lambda x$和$x^2 = 2\lambda y$。如果$x = 0$，则$y = \pm\sqrt3$和$f = 0$。如果$x \ne 0$，则$y = \lambda$和$x^2 = 2y^2$，所以$3y^2 = 3$和$y = \pm 1$，$x = \pm\sqrt2$，$f = 2y$。最大值是2，出现在$(\pm\sqrt2, 1)$，最小值是$-2$，出现在$(\pm\sqrt2, -1)$。
2. 这些方程表示 $(1, -2, 2) = 2\lambda (x, y, z)$，因此该点是 $(1, -2, 2)$ 的倍数，其长度为 3。球面上的点是 $\pm(1, -2, 2)$。最大值是 $f(1, -2, 2) = 9$，最小值是 $-9$。
3. 如同@ex:lag-quartic：最大值是$\sqrt2$，出现在$(\pm 2^{-1/4}, \pm 2^{-1/4})$，最小值是1，出现在$(\pm 1, 0)$和$(0, \pm 1)$。
:::

::: solution exr:lag-ellipse-distance
求$f = x^2 + y^2$的最小值和最大值。集合$x^2 + xy + y^2 = 3$是闭集，且有界，因为$x^2 + xy + y^2 \ge \tfrac12 (x^2 + y^2)$。梯度$(2x + y, x + 2y)$只在原点为零。把第一个方程$2x = \lambda (2x + y)$乘以$y$，第二个方程$2y = \lambda (x + 2y)$乘以$x$，再相减，得$0 = \lambda (y^2 - x^2)$。这里$\lambda \ne 0$，否则$x = y = 0$。所以$y = x$或$y = -x$。若$y = x$，则$3x^2 = 3$，点是$\pm(1, 1)$，距离为$\sqrt2$。若$y = -x$，则$x^2 = 3$，点是$\pm(\sqrt3, -\sqrt3)$，距离为$\sqrt6$。所以最近的点是$\pm(1, 1)$，最远的点是$\pm(\sqrt3, -\sqrt3)$。
:::

::: solution exr:lag-can
面积是$A = 2\pi r^2 + 2\pi r h$，约束是$\pi r^2 h = V$，且$r, h > 0$。在约束上，$A \ge 2\pi r h = 2V/r$和$A \ge 2\pi r^2$，所以当$r$很小或很大时，$A$很大。固定面积$A_0$。面积$A \le A_0$的罐子，其$r$在闭区间$[r_0, r_1]$内，其中$r_0 > 0$，且$h = V/(\pi r^2)$，所以它们构成紧集，$A$在这个紧集上有最小值。它就是所有罐子中的最小值。

这些方程是$4\pi r + 2\pi h = \lambda \cdot 2\pi r h$和$2\pi r = \lambda \pi r^2$。第二个方程给出$\lambda = 2/r$，然后第一个方程给出$4\pi r + 2\pi h = 4\pi h$，所以$h = 2r$。
:::

::: solution exr:lag-two-constraints-practice
这条曲线是闭合且有界的，其梯度$(1, 1, 1)$和$(0, 2y, 2z)$在此曲线上独立，因为$y = z = 0$不在圆柱面上。方程$(1, 2, 0) = \lambda (1, 1, 1) + \mu (0, 2y, 2z)$给出$\lambda = 1$、$2\mu y = 1$和$2\mu z = -1$。因此$z = -y$成立，而圆柱面给出$y = \pm\sqrt2$。平面给出$x = 1 - y - z = 1$。最大值为$1 + 2\sqrt2$，出现在$(1, \sqrt2, -\sqrt2)$，最小值为$1 - 2\sqrt2$，出现在$(1, -\sqrt2, \sqrt2)$。
:::

::: solution exr:lag-weighted-am-gm
固定$s > 0$，在由$x_i \ge 0$和$w_1 x_1 + \dots + w_n x_n = s$的点组成的紧集$T$上令$P(\mathbf{x}) = x_1^{w_1} \cdots x_n^{w_n}$。它在该集合上连续，在$(s, \dots, s)$处为正，当某个$x_i = 0$时为零。所以它的最大值在某点$\mathbf{a}$取得，且所有$a_i > 0$。那里$\partial_i P = w_i P / x_i$和$\nabla g = (w_1, \dots, w_n)$，所以$w_i P(\mathbf{a})/a_i = \lambda w_i$，所有$a_i$都等于$P(\mathbf{a})/\lambda$。约束给出$a_i = s$，且$P(\mathbf{a}) = s^{w_1 + \dots + w_n} = s$。所以$P \le s$在$T$上成立，只在$\mathbf{a}$处取等号。取$s = w_1 x_1 + \dots + w_n x_n$。
:::

::: solution exr:lag-plane-distance
在超平面上最小化$f(\mathbf{x}) = \lVert \mathbf{x} - \mathbf{p} \rVert^2$。最小值存在，理由和@sec:lag-applications中的抛物线一样：限制到超平面上、以$\mathbf{p}$为中心且与超平面相交的闭球内，这部分是紧集。$g = \mathbf{a} \cdot \mathbf{x}$的梯度是$\mathbf{a} \ne \mathbf{0}$。方程$2(\mathbf{x} - \mathbf{p}) = \lambda \mathbf{a}$说明$\mathbf{x} = \mathbf{p} + t\mathbf{a}$，其中$t = \lambda/2$。约束给出$\mathbf{a} \cdot \mathbf{p} + t \lVert \mathbf{a} \rVert^2 = b$，所以$t = (b - \mathbf{a} \cdot \mathbf{p}) / \lVert \mathbf{a} \rVert^2$。这是唯一候选点，距离为$|t| \lVert \mathbf{a} \rVert = |\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$。当$\mathbf{p} = \mathbf{0}$时，它是$|b| / \lVert \mathbf{a} \rVert$，与@prop:rn-distance-hyperplane一致。
:::

::: solution exr:lag-snell
1. 线上部分的长度是$a / \cos\theta_1$，线下部分的长度是$b / \cos\theta_2$，因此$T = a/(v_1 \cos\theta_1) + b/(v_2 \cos\theta_2)$，其中$\theta_1, \theta_2$在$(-\pi/2, \pi/2)$中。路径在$x = a \tan\theta_1$处穿过直线，并结束于$x = a\tan\theta_1 + b\tan\theta_2$，所以约束条件是$a\tan\theta_1 + b\tan\theta_2 = d$。
2. 这些方程是
$$ \frac{a \sin\theta_1}{v_1 \cos^2\theta_1} = \frac{\lambda a}{\cos^2\theta_1} , \qquad \frac{b \sin\theta_2}{v_2 \cos^2\theta_2} = \frac{\lambda b}{\cos^2\theta_2} , $$
所以$\sin\theta_1 / v_1 = \lambda = \sin\theta_2 / v_2$。约束的梯度$(a/\cos^2\theta_1, b/\cos^2\theta_2)$永远不为零，且$T$在角度趋近于$\pm\pi/2$时趋于无穷大，因此存在最短时间，并满足这些方程。
:::

::: solution exr:lag-entropy
1. $\partial_i H = -\ln p_i - 1$和$\nabla g = (1, \dots, 1)$。所以$-\ln p_i - 1 = \lambda$对所有$i$成立，所有$p_i$都相等，且$p_i = 1/n$。这时$H = -n \cdot \tfrac1n \ln \tfrac1n = \ln n$。
2. 函数$t \ln t$当$t \to 0^+$时趋于0，所以扩充后的$H$在紧集$T_n$上连续，该紧集由满足$p_i \ge 0$和$\sum p_i = 1$的点组成，它在此有最大值。当$n = 1$时，该集合只有一个点，且$H = 0 = \ln 1$。设$n \ge 2$。在满足$p_j = 0$的点处，$H$是其余$n - 1$个数的熵，所以由归纳法$H \le \ln(n - 1) < \ln n$。由于$H(1/n, \dots, 1/n) = \ln n$，最大值在所有$p_i > 0$都相等的点处取得，那里适用第1部分。所以最大值是$\ln n$。
:::

::: solution exr:lag-multiplier-rate
1. 方程 $(1, 1) = 2\lambda (x, y)$得出 $x = y$，所以在最大值时，有 $x = y = \sqrt{c/2}$，$M(c) = 2\sqrt{c/2} = \sqrt{2c}$和$\lambda = 1/(2x) = 1/\sqrt{2c}$。确实 $M'(c) = 1/\sqrt{2c}$。
2. 方程 $(y, x) = \lambda (1, 1)$得出 $x = y = c/2$，因此得到 $M(c) = c^2/4$和 $\lambda = c/2$。确实 $M'(c) = c/2$。最大值存在，因为 $xy$在闭区间 $x, y \ge 0$、$x + y = c$上连续，且在端点处为 0。
:::

::: solution exr:lag-disc-practice
内部，仅在$(0, \tfrac12)$处有$\nabla f = (2x, 1 - 2y) = \mathbf{0}$，此时$f = \tfrac14$。黑塞矩阵为$\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$，因此这是一个鞍点。在圆上，$2x = 2\lambda x$，$1 - 2y = 2\lambda y$。

- 若$x = 0$，则$y = \pm 1$。在$(0, 1)$处，$f = 0$，$\lambda = -\tfrac12$。在$(0, -1)$处，$f = -2$，$\lambda = -\tfrac32$。
- 若$\lambda = 1$，则$1 - 2y = 2y$，所以$y = \tfrac14$，$x = \pm\sqrt{15}/4$，且$f = \tfrac{15}{16} - \tfrac{1}{16} + \tfrac14 = \tfrac98$。

最大值是 $\tfrac98$，出现在 $(\pm\sqrt{15}/4, \tfrac14)$，为 $\lambda = 1 \ge 0$。最小值是 $-2$，出现在 $(0, -1)$，为 $\lambda = -\tfrac32 \le 0$。点 $(0, 1)$ 的值是 $\lambda < 0$，因此它只能是极小值的候选点，但其值 0 并非最小值。
:::

::: solution exr:lag-second-eigenvalue
1. 这个集合是闭且有界的，所以$\lambda_2$存在。$\mathbf{x} \cdot \mathbf{x}$和$\mathbf{x} \cdot \mathbf{v}_1$的梯度分别是$2\mathbf{x}$和$\mathbf{v}_1$。只有当$\mathbf{x}$是$\mathbf{v}_1$的倍数时，它们才线性相关。而单位向量垂直于$\mathbf{v}_1$时，这是不可能的。
2. 由@thm:lagrange-several-constraints，得$2A\mathbf{u} = 2\mu \mathbf{u} + \nu \mathbf{v}_1$。由@prop:rayleigh-quotient-extremum，$A\mathbf{v}_1 = \lambda_1 \mathbf{v}_1$，可知$\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u} = \lambda_1 \mathbf{v}_1 \cdot \mathbf{u} = 0$。将方程与$\mathbf{v}_1$作点积：得$0 = 0 + \nu$。所以$A\mathbf{u} = \mu \mathbf{u}$，且$\mu = \mathbf{u} \cdot A\mathbf{u} = \lambda_2$。
3. $Q = 4x^2 + 2xy + 4y^2 + 2z^2$。在球面上最大值是$\lambda_1 = 5$，在$\mathbf{v}_1 = (1, 1, 0)/\sqrt2$处取到。在满足$x + y = 0$的向量中，写成$\mathbf{x} = (t, -t, s)$，其中$2t^2 + s^2 = 1$。则$Q = 6t^2 + 2s^2 = 3(2t^2) + 2s^2 \le 3$，当$s = 0$时取等号。所以$\lambda_2 = 3$，在$\mathbf{u} = \pm(1, -1, 0)/\sqrt2$处取到，确实$A\mathbf{u} = 3\mathbf{u}$。
:::

::: solution exr:lag-degenerate
1. 在曲线上，$(x - 1)^3 = y^2 \ge 0$，因此$x \ge 1$，且$f \ge x^2 \ge 1$。等号仅在$(1, 0)$处成立，该点在曲线上。
2. 方程是 $2x = 3\lambda (x - 1)^2$ 和 $2y = -2\lambda y$。第二个方程给出 $y = 0$ 或 $\lambda = -1$。若 $y = 0$，曲线为 $x = 1$，第一个方程变为 $2 = 0$。若 $\lambda = -1$，第一个方程为 $3x^2 - 4x + 3 = 0$，由于 $16 - 36 < 0$，它没有实数根。
3. 在$(1, 0)$处，$\nabla g = \mathbf{0}$，所以$\mu = 0$和$\lambda = 1$都成立。一般地：若$\nabla g(\mathbf{a}) = \mathbf{0}$，取$\mu = 0$和$\lambda = 1$。否则，由@thm:lagrange-one-constraint得$\lambda$，其中$\nabla f = \lambda \nabla g$，且$\mu = 1$成立。此形式源于弗里茨·约翰（1948），也是Mathlib中该定理的表述形式。
:::

::: solution exr:lag-lean
首先证明 `ν ≠ 0`。若 `ν = 0`，则 `μ ≠ 0`，方程变为 `μ • g' = 0`，所以 `g' = 0`，这为假。然后除以 `ν`：由 `ν • f' = -(μ • g')`得 `f' = -(μ / ν) • g'`。该证明已用 Mathlib 验证：

```lean
import Mathlib.Analysis.Calculus.LagrangeMultipliers

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    {f g : E → ℝ} {a : E} {f' g' : StrongDual ℝ E}
    (hext : IsLocalExtrOn f {x | g x = g a} a)
    (hg : HasStrictFDerivAt g g' a) (hf : HasStrictFDerivAt f f' a) (hg0 : g' ≠ 0) :
    ∃ c : ℝ, f' = c • g' := by
  obtain ⟨μ, ν, hne, h⟩ := hext.exists_multipliers_of_hasStrictFDerivAt_1d hg hf
  have hν : ν ≠ 0 := by
    rintro rfl
    have hμ : μ ≠ 0 := by
      intro hμ
      exact hne (by simp [hμ])
    rw [zero_smul, add_zero] at h
    exact hg0 ((smul_eq_zero.mp h).resolve_left hμ)
  refine ⟨-(μ / ν), ?_⟩
  have h2 : ν • f' = -(μ • g') := eq_neg_of_add_eq_zero_right h
  calc f' = ν⁻¹ • (ν • f') := by rw [smul_smul, inv_mul_cancel₀ hν, one_smul]
    _ = -(μ / ν) • g' := by
      rw [h2, smul_neg, smul_smul, div_eq_inv_mul]
      exact (neg_smul _ _).symm
```

数字`c = -(μ / ν)`是乘数$\lambda$。在$\mathbb{R}^n$中，线性映射`f'`是$\mathbf{v} \mapsto \nabla f(\mathbf{a}) \cdot \mathbf{v}$，因此`f' = c • g'`说明$\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$。
:::

::: solution exr:lag-second-order
1. 设 $\varphi(t) = f(\boldsymbol{\gamma}(t))$。由链式法则两次得 $\varphi''(0) = \mathbf{v} \cdot H_f(\mathbf{a}) \mathbf{v} + \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$。同样地，$g(\boldsymbol{\gamma}(t)) = c$给出 $0 = \mathbf{v} \cdot H_g(\mathbf{a}) \mathbf{v} + \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}''(0)$。将第二式乘以 $\lambda$后从第一式中减去。含有 $\boldsymbol{\gamma}''(0)$的项相消，因为 $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$，且 $H_f - \lambda H_g = H_L$。
2. $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{v} = \lambda \nabla g(\mathbf{a}) \cdot \mathbf{v} = 0$，因为$\nabla g(\mathbf{a}) \cdot \mathbf{v}$是$g(\boldsymbol{\gamma}(t)) = c$的导数。所以$\varphi'(0) = 0$，$\varphi''(0) < 0$，由N1的二阶导数判别法可知这是一个严格局部最大值。
3. 这里$\lambda = \tfrac12$，$H_f = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$，$H_g = 2I$，所以$H_L = \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$。速度是$\mathbf{v} = (-1, 1)$，且$\mathbf{v} \cdot H_L \mathbf{v} = -4$。直接计算得$f(\boldsymbol{\gamma}(t)) = 2\cos(\pi/4 + t)\sin(\pi/4 + t) = \sin(\pi/2 + 2t) = \cos 2t$，它在0处的二阶导数是$-4$。
:::

::: solution exr:lag-isoperimetric-polygon
1. 角度的集合是紧集，所以$A$有最大值。若某些$\theta_j = 0$，则另一个$\theta_k$为正；将一小部分$\varepsilon$从$\theta_k$移动到$\theta_j$会使$2A$以速率$\cos 0 - \cos\theta_k > 0$变化，因此$A$增大。若某些$\theta_j = \pi$，由于$n \ge 3$，另一个$\theta_k$小于$\pi$，且可由第一种情况取正值。将$\varepsilon$从$\theta_j$移动到$\theta_k$会使$2A$以速率$-\cos\pi + \cos\theta_k = 1 + \cos\theta_k > 0$变化。因此最大值出现在所有$\theta_i$位于$(0, \pi)$（一个开集）的点上，拉格朗日定理给出$\tfrac12 \cos\theta_i = \lambda$对所有$i$成立。余弦函数在$(0, \pi)$上是一一对应的，因此所有$\theta_i$都等于$2\pi/n$。
2. 中心和（第$i$条）边构成一个三角形，高为$r$，底为$2r\tan\alpha_i$，所以其面积为$r^2 \tan\alpha_i$，该边的长度为$2r\tan\alpha_i$。对$i$求和，得$p^2 = 4r^2 (\sum \tan\alpha_i)^2$，所以$p^2 / (4 \sum \tan\alpha_i) = r^2 \sum \tan\alpha_i = A$。
3. 设$F_0 = n \tan(\pi/n)$，在相等角度处的值。集合中满足$F \le F_0$且所有$\alpha_i \ge 0$的点构成一个紧集：$F \le F_0$使每个$\alpha_i$至多为$\arctan F_0 < \pi/2$。因此$F$在此处取得最小值。若某些$\alpha_j = 0$，另一些$\alpha_k$为正，且将$\varepsilon$从$\alpha_k$移动到$\alpha_j$时，$F$的变化率为$1 - 1/\cos^2\alpha_k < 0$；所以最小值出现在所有$\alpha_i > 0$均为零的点上。拉格朗日定理给出所有$i$的$1/\cos^2\alpha_i = \lambda$，且$1/\cos^2$在$(0, \pi/2)$上是一一对应的，因此所有$\alpha_i = \pi/n$和$F \ge n\tan(\pi/n)$成立。由第2部分可知$A \le p^2/(4n\tan(\pi/n))$，当且仅当所有$\alpha_i$相等时取等号，此时为正则多边形。
4. $\tan x > x$对$0 < x < \pi/2$成立，因为$\tan x - x$的导数是$\tan^2 x > 0$。代入$x = \pi/n$，得$n \tan(\pi/n) > \pi$，所以$A < p^2/(4\pi)$，即周长为$p$的圆的面积。又有$n \tan(\pi/n) = \pi \cdot \tan x / x$，其中$x = \pi/n \to 0$，它趋于$\pi$。
:::

::: hint exr:lag-second-eigenvalue
第二部分中，拉格朗日定理带两个约束条件给出$2A\mathbf{u} = 2\mu\mathbf{u} + \nu\mathbf{v}_1$。将$\mathbf{v}_1$与之取点积，可得$\nu = 0$。
:::

::: hint exr:lag-degenerate
对于第2部分，第二个方程迫使$y = 0$或$\lambda = -1$成立；两种都试一下。对于第3部分，分$\nabla g(\mathbf{a}) = \mathbf{0}$和$\nabla g(\mathbf{a}) \ne \mathbf{0}$两种情况。
:::

::: hint exr:lag-lean
从 Mathlib 定理中获取 `μ` 和 `ν`，利用 `obtain` 证明 `ν ≠ 0`，通过反证法结合 `smul_eq_zero`，然后取 `c = -(μ / ν)`。
:::

::: hint exr:lag-second-order
链式法则得到 $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$。再用乘积法则求一次导数；$\nabla f(\boldsymbol{\gamma}(t))$的导数是 $H_f(\boldsymbol{\gamma}(t)) \boldsymbol{\gamma}'(t)$。
:::

::: hint exr:lag-isoperimetric-polygon
在第1部分和第3部分中，先把极值点从角度集合的边缘移开：把一个小角度从一侧移到另一侧，并计算变化率。在内部，拉格朗日方程说明，所有$i$的$1/\cos^2\alpha_i$值都相同：$\cos\theta_i$。
:::
