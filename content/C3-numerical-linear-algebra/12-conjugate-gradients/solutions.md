---
title: 答案与解法
---

## 自我检测

::: answer chk:cgm-opening
1. 当$x$很小时，有$\cot x \approx 1/x$，因此$\sqrt{\kappa} \approx 2(m + 1)/\pi$。由@prop:cgm-steps可知，步数的增长约为$\sqrt{\kappa}$，也就是约与$m$同阶。
2. $\sqrt{414.3} = 20.35$ 和 $\sigma = 19.35/21.35 = 0.9063$。
3. 误差的能量范数为$\lVert x^{*} - x \rVert_A$。
:::

::: answer chk:cgm-derivation
1. $y^{\mathsf T} J_k y = \lVert V_k y \rVert_A^{2} > 0$对于$y \ne 0$。所以$J_k y_k = \lVert b \rVert e_1$有一个解，且$L D L^{\mathsf T}$的因式分解存在。
2. $p_k = r_k + \beta_{k - 1} p_{k - 1}$ 和 $r_k \perp p_{k - 1} \in \mathcal{K}_k$，所以 $p_k^{\mathsf T} r_k = r_k^{\mathsf T} r_k$。
3. 两个共轭方向张成平面，且@prop:cgm-conjugate-directions给出了该平面上的最小值。
:::

::: answer chk:cgm-polynomial
1. $p(\lambda) = 1 - \lambda q(\lambda)$.
2. 大的那些：它们的项携带小的权重 $c_i^{2}$。
3. $\delta_1 = v_1^{\mathsf T} A v_1 = 4$，所以 $p_1(\lambda) = 1 - \lambda/4$，与 $\alpha_0 = 1/4$相符。
:::

::: answer chk:cgm-chebyshev
1. $x_j = 5 - 4 \cos(j\pi/2)$给出：1，5，9。现取$\gamma = 5/4$、$T_2(\gamma) = 2\gamma^{2} - 1 = 17/8$，于是$M = 8/17$。
2. 则 0 不是 $k$ 中的 $(a, b)$ 个零之一，所以 $d$ 有 $k + 1$ 个不同的零。
3. @eq:cgm-cosh的两项在$\gamma$处均为正，且第一项为$\sigma^{-k}$。
:::

::: answer chk:cgm-superlinear
1. 因子$1 - x/\lambda_n$消去$\lambda_n$的贡献，并且它在$[a, b]$上的大小至多为1。
2. $(10 - 0.1)/0.1 = 99$.
3. 平滑的初始向量在大特征值方向上的分量很小，而小特征值决定了$\kappa$通过$\lambda_1$表现出来。
:::

::: answer chk:cgm-finite
1. 瑞茨值首先在特征值相距较远、位于较大端的地方收敛。
2. 每一项$\alpha_j \lVert r_j \rVert^{2}$为正，总和缺少了$\lVert e_{k + d} \rVert_A^{2} \ge 0$。
3. $\lVert e \rVert_A^{2} = r^{\mathsf T} A^{-1} r$，且$A^{-1}$的特征值位于$[1/\lambda_n, 1/\lambda_1]$。
:::

::: answer chk:cgm-normal
1. 由@eq:cgm-ls-pythagoras可知，两者相差一个常数。
2. 收敛速率由$\kappa^{2} = 100$决定，因此所需的步数为$\tfrac12 (10 + 1) \ln(2 \cdot 10^{6})$，向上取整为80。
3. $B_k^{\mathsf T} B_k = V_k^{\mathsf T} A^{\mathsf T} A V_k$是对称的，一个下双对角矩阵与一个上双对角矩阵的乘积是三对角矩阵。
:::

## 练习题

::: solution exr:cgm-hand
1. $r_0 = p_0 = (1, 2)$, $A p_0 = (6, 7)$, $\alpha_0 = 5/20 = 1/4$, $x_1 = (1/4, 1/2)$, $r_1 = (-1/2, 1/4)$。然后 $\beta_0 = 1/16$, $p_1 = (-7/16, 3/8)$, $A p_1 = (-11/8, 11/16)$, $\alpha_1 = 4/11$，和 $x_2 = (1/11, 7/11)$。
2. $(1, 2) \cdot (-11/8, 11/16) = 0$.
3. $\delta_1 = 4$, $\eta_1 = \sqrt{\beta_0}/\alpha_0 = 1$, $\delta_2 = 11/4 + 1/4 = 3$。因此$J_2 = A$，特征值为$(7 \pm \sqrt{5})/2$，满足终止条件。
:::

::: solution exr:cgm-sigma
$\sqrt{\kappa} = 10$给出$9/11$。$T_1(\gamma) = \gamma = 101/99$，以及$2/(9/11 + 11/9) = 198/202 = 99/101$。
:::

::: solution exr:cgm-t3
利用$\cos 3t = 4 \cos^{3} t - 3 \cos t$，点$\cos(j\pi/3)$处的值为$1, \tfrac12, -\tfrac12, -1$，对应的余弦值为$1, -1, 1, -1$。映射$x = 5.5 - 4.5 y$把它们分别映成1、3.25、7.75和10。
:::

::: solution exr:cgm-gamma
设 $\gamma = \cosh t$。证明的第4步得到 $e^{t} = \gamma + \sqrt{\gamma^{2} - 1} = 1/\sigma$，所以 $T_k(\gamma) = \cosh k t = (\sigma^{-k} + \sigma^{k})/2$。
:::

::: solution exr:cgm-steps-100
$\tfrac12 \cdot 11 \cdot \ln(2 \cdot 10^{6}) = 79.8$。取$\ln(11/9) = 0.20067$、$2\sigma^{73} = 8.7 \cdot 10^{-7}$和$2\sigma^{72} = 1.06 \cdot 10^{-6}$。
:::

::: solution exr:cgm-outliers-m
在$m$个$\lambda_i$类异常值上使用$q(x) = \prod_{i} (1 - x/\lambda_i) \, p^{*}_{k - m}(x)$。每个因子位于$[a, b]$上的$(0, 1)$，因此界限为$1/T_{k - m}(\gamma)$。
:::

::: solution exr:cgm-small-outlier
取$q(x) = (1 - x/\lambda_1) p^{*}_{k - 1}(x)$和$\lvert 1 - x/\lambda_1 \rvert \le (b - \lambda_1)/\lambda_1$，在区间$[a, b]$上成立。这个因子的代价约为$\ln((b - \lambda_1)/\lambda_1) / \ln(1/\sigma_{b/a})$步，在@fig:cgm-outliers中约为11步。
:::

::: solution exr:cgm-cgnr
$A = U \Sigma V^{\mathsf T}$给出$A^{\mathsf T} A = V \Sigma^{2} V^{\mathsf T}$。借助$\sqrt{\kappa(A^{\mathsf T} A)} = \kappa(A)$，@eq:cgm-sigma得到$(\kappa - 1)/(\kappa + 1) = 1 - 2/(\kappa + 1)$。
:::

::: solution exr:cgm-conjugate
将证明中的$x_{j + 1} = x_j + \zeta_{j + 1} \tilde p_{j + 1}$与$x_{j + 1} = x_j + \alpha_j p_j$进行比较。所以$p_j$是$\tilde p_{j + 1}$的倍数，且$P_k^{\mathsf T} A P_k = D_k$是对角阵。若$\sum c_j p_j = 0$，乘以$p_i^{\mathsf T} A$得$c_i p_i^{\mathsf T} A p_i = 0$，因此$c_i = 0$。
:::

::: solution exr:cgm-stop
由@sec:cgm-finite的第三道检查题可知，$\lVert e_k \rVert_A \le \lVert r_k \rVert / \sqrt{\lambda_1}$，且$\lVert e_0 \rVert_A \ge \lVert r_0 \rVert / \sqrt{\lambda_n}$。两式相除。当$r = (1, 0)$时，得$\lVert e \rVert_A = 1$；当$r = (0, 1)$时，得$\lVert e \rVert_A = 1/10$。
:::

::: solution exr:cgm-minmax-unique
对每个$x_j$，都有$(-1)^j d(x_j) \ge 0$，因此$d$在每个区间$[x_{j - 1}, x_j]$内都有一个零点。如果在内部网格点$x_j$处有$d(x_j) = 0$，那么$p^{*}_k$和$p$在该点都取局部极值，于是$d'(x_j) = 0$，且该零点是二重的。这样计数，$d$在$[a, b]$内共有$k$个零点（计重数），并且$d(0) = 0$使得$k + 1$。所以$d = 0$。
:::

::: solution exr:cgm-lanczos-cg
由@alg:cgm-cg、$A p_j = (r_j - r_{j + 1})/\alpha_j$和$A r_j = A p_j - \beta_{j - 1} A p_{j - 1}$可得，所以
$$ A r_j = -\frac{r_{j + 1}}{\alpha_j} + \Bigl( \frac{1}{\alpha_j} + \frac{\beta_{j - 1}}{\alpha_{j - 1}} \Bigr) r_j - \frac{\beta_{j - 1}}{\alpha_{j - 1}} r_{j - 1} . $$
将$r_j = (-1)^j \rho_j v_{j + 1}$与$\rho_j = \lVert r_j \rVert$相加。$v_{j + 2}$和$v_j$的系数分别为$\rho_{j + 1}/(\alpha_j \rho_j) = \sqrt{\beta_j}/\alpha_j$和$\sqrt{\beta_{j - 1}}/\alpha_{j - 1}$，均为正数。这是来自$v_1$的Lanczos递推关系；当$\eta_j$为正时，该递推是唯一的。
:::

::: solution exr:cgm-error-estimate
$e_0 = e_k + x_k$与$x_k^{\mathsf T} A e_k = x_k^{\mathsf T} r_k = 0$结合，得$\lVert e_k \rVert_A^{2} = \lVert e_0 \rVert_A^{2} - \lVert x_k \rVert_A^{2}$。这里$\lVert e_0 \rVert_A^{2} = b^{\mathsf T} A^{-1} b$和$\lVert x_k \rVert_A^{2} = y_k^{\mathsf T} J_k y_k = \lVert b \rVert^{2} e_1^{\mathsf T} J_k^{-1} e_1$，是@thm:arn-gauss-quadrature关于$f(\lambda) = 1/\lambda$的高斯法则。另外$x_k = \sum_{j < k} \alpha_j p_j$与共轭$p_j$结合，得$\lVert x_k \rVert_A^{2} = \sum_{j < k} \alpha_j^{2} p_j^{\mathsf T} A p_j = \sum_{j < k} \alpha_j \lVert r_j \rVert^{2}$。减去$k$和$k + d$的公式。
:::

::: solution exr:cgm-lsqr-cgls
兰兰的归纳法：$u_{j + 1}^{\mathsf T} u_j = (v_j^{\mathsf T} A^{\mathsf T} u_j - \mu_j)/\nu_{j + 1} = 0$，因为$A^{\mathsf T} u_j = \mu_j v_j + \nu_j v_{j - 1}$；较早的向量以相同方式消失。矩阵@eq:cgm-gkl-relation的第$j$列是第一个递推关系。然后$B_k^{\mathsf T} B_k = V_k^{\mathsf T} A^{\mathsf T} A V_k$，而$V_k$来自@thm:cgm-lsqr-cgls证明中的三阶递推关系。
:::

::: solution exr:cgm-hestenes
对@alg:cgm-cg进行归纳可得$p_j = \lVert r_j \rVert^{2} \sum_{i \le j} r_i / \lVert r_i \rVert^{2}$，因此$p_i^{\mathsf T} p_j > 0$对所有$i, j$成立。结合终止性，得$e_k = \sum_{j \ge k} \alpha_j p_j$。然后$\lVert e_k \rVert^{2} - \lVert e_{k + 1} \rVert^{2} = \alpha_k p_k^{\mathsf T} (e_k + e_{k + 1})$，是若干正项之和。
:::

::: solution exr:cgm-greenbaum
将计算出的递推关系写成带有小扰动的精确兰茨科斯递推。从$k$之后继续递推，使用与前面向量正交的向量，直到递推终止；结果得到一个精确的三对角矩阵$\hat J$。帕吉的分析表明，$\hat J$的特征值接近于$A$的特征值。从$e_1$出发对$\hat J$进行共轭梯度法，可重现计算出的系数。
:::

::: solution exr:cgm-compute
`CG`乘以`PoissonKappa`和`ChebyshevBound`得到这些曲线。步数随$m$大约翻倍，与$\sqrt{\kappa}$一致：前三个网格分别为42、83和166，如@fig:cgm-opening所示。该界所需的步数约为原来的$1.8$倍。
:::

::: solution exr:cgm-lean
```lean
import Mathlib

open Polynomial Polynomial.Chebyshev

example {n : ℕ} {P : ℝ[X]} {x : ℝ} (hx : 1 ≤ x) (hdeg : P.degree ≤ n)
    (hbnd : ∀ y ∈ Set.Icc (-1 : ℝ) 1, |P.eval y| ≤ 1) :
    P.eval x ≤ (T ℝ n).eval x := by
  simpa using eval_iterate_derivative_le_of_forall_abs_le_one (k := 0) hx hdeg hbnd
```
:::
