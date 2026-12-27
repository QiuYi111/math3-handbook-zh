---
title: 移动平面
---

## 一个在球内的解是径向的吗？

在球体中，方程 $-\Delta u = f(u)$ 和边界条件 $u = 0$ 在旋转下保持不变。$u$ 是否必须是径向的？一般情况下不必。第二特征值的特征函数 $x_1 g(|x|)$ 是线性 $f$ 的解，且它不是径向的，但其符号会发生变化。对于正解，答案是肯定的，对每一个 Lipschitz 函数 $f$ 都成立。

想法是将$u$与其自身的镜像进行比较。设$B = B_R$，对于$0 < \lambda < R$设
$$ \Sigma_\lambda = \{ x \in B : x_1 > \lambda \} , \qquad x^\lambda = (2\lambda - x_1, x_2, \dots, x_n) , \qquad w_\lambda(x) = u(x^\lambda) - u(x) . $$ {#eq:emx-reflection}
集合$\Sigma_\lambda$是一个*帽状区域*，集合$x^\lambda$是$x$关于平面$x_1 = \lambda$的镜像（@fig:emx-moving-plane）。若$x \in \Sigma_\lambda$，则$|x|^2 - |x^\lambda|^2 = 4 \lambda (x_1 - \lambda) > 0$。因此$x^\lambda \in B$，且$w_\lambda$在$\bar \Sigma_\lambda$上有定义。我们希望$w_\lambda \ge 0$对所有$\lambda > 0$成立。该平面从$\lambda = R$开始，此时帽状区域为空，然后向中心移动。

::: figure fig:emx-moving-plane {fig=n11-emx-moving-plane width=0.95}
(a) 在单位圆盘内取$\lambda = 0.4$时，平面为$x_1 = \lambda$，帽状区域$\Sigma_\lambda$为深色，其镜像为浅色。(b) $w_\lambda$在轴$x_2 = 0$上的图像，对应$u = 1 - |x|^2$和$\lambda = 0.2, 0.4, 0.6$两种情况。该函数为$4 \lambda (x_1 - \lambda)$：在平面上为零，在帽状区域内为正。
:::

::: theorem thm:emx-moving-planes (球内的正解是径向的)
设 $f \colon [0, \infty) \to \mathbb{R}$ 在每个有界区间上是利普希茨连续的。设 $u$ 在闭球 $\bar B$、$B = B_R \subset \mathbb{R}^n$ 上属于类 $C^2$，且 $-\Delta u = f(u)$ 和 $u > 0$ 属于 $B$ 和 $u = 0$ 在 $\partial B$ 上。则存在一个函数 $\varphi$，满足 $u(x) = \varphi(|x|)$，且 $\varphi'(r) < 0$ 对 $0 < r < R$ 成立。
:::

::: proof
*第一步：方程。* 设 $\gamma$为函数 $f$在区域 $[0, \max u]$上的利普希茨常数。在 $\Sigma_\lambda$中令 $c_\lambda(x) = -\frac{f(u(x^\lambda)) - f(u(x))}{w_\lambda(x)}$，其中 $w_\lambda(x) \ne 0$，其余部分为 $c_\lambda(x) = 0$。该函数是可测的，且满足 $|c_\lambda| \le \gamma$，并在 $\Sigma_\lambda$中满足 $-\Delta w_\lambda + c_\lambda w_\lambda = 0$。在帽状区域的边界上：在平面 $x^\lambda = x$和 $w_\lambda = 0$上。在球面部分满足 $x_1 > \lambda$时，有 $u(x) = 0$和 $x^\lambda \in B$，因此 $w_\lambda > 0$。故 $w_\lambda \ge 0$在 $\partial \Sigma_\lambda$上成立，且 $w_\lambda \ne 0$。

我们断言：*若$w_\lambda \ge 0$在$\Sigma_\lambda$中，则$w_\lambda > 0$在$\Sigma_\lambda$中，且$\partial_1 u < 0$在$B \cap \{ x_1 = \lambda \}$上。* 帽状区域是凸的，因此连通。由@cor:emx-positive，无论$c_\lambda$的符号如何，都可得$w_\lambda > 0$在$\Sigma_\lambda$中成立，或在$w_\lambda = 0$中成立。由连续性，第二种情形与球面上的$w_\lambda > 0$矛盾。平面上的点$x_0 \in B$在帽状区域内有内切球，其外法向量为$-e_1$。因此由推论得$-\partial_1 w_\lambda(x_0) < 0$。由于$w_\lambda(x) = u(2\lambda - x_1, \dots) - u(x)$，有$\partial_1 w_\lambda(x_0) = -2 \, \partial_1 u(x_0)$，断言得证。

*第2步：起点。* 设$\delta > 0$且$\gamma \, C_n^2 \, \delta^{2/n} < 1$，如@prop:emx-small-volume所述。当$\lambda$接近$R$时，有$|\Sigma_\lambda| < \delta$。函数$w_\lambda$在闭帽状区域上属于$C^2$，因此该命题后的注记适用。故$w_\lambda \ge 0$在$\Sigma_\lambda$中成立。

*第3步：中心之前不停止。* 让$\lambda^*$为所有满足$\lambda \in (0, R)$且在$\Sigma_\mu$中对任意$\mu \in [\lambda, R)$成立的$w_\mu \ge 0$的下确界。假设$\lambda^* > 0$。由连续性可知$w_{\lambda^*} \ge 0$在$\Sigma_{\lambda^*}$处成立：这个帽状区域中的一个点$x$，当$\lambda^*$接近$\mu > \lambda^*$时位于$\Sigma_\mu$内，且$w_\mu(x) \to w_{\lambda^*}(x)$。根据断言$w_{\lambda^*} > 0$，该结论成立。

选取紧集$K \subset \Sigma_{\lambda^*}$，使$|\Sigma_{\lambda^*} \setminus K| < \frac \delta2$成立。连续函数$w_{\lambda^*}$在$K$上有正的最小值。由于$u$一致连续，存在$\varepsilon \in (0, \lambda^*)$，使得$w_\lambda > 0$在$K$上成立，且当$\lambda^* - \varepsilon < \lambda \le \lambda^*$时，$|\Sigma_\lambda \setminus K| < \delta$成立。开集$V = \Sigma_\lambda \setminus K$的边界包含在$\partial \Sigma_\lambda \cup K$中。因此$w_\lambda \ge 0$在$\partial V$上成立，且$V$很小。由@prop:emx-small-volume得$w_\lambda \ge 0$在$V$中成立，因而在$\Sigma_\lambda$中也成立。这与$\lambda^*$的选取矛盾。故$\lambda^* = 0$。

*第4步：所有方向。* 现在对所有$\lambda \in (0, R)$，都有$w_\lambda \ge 0$。由断言，对$B$中所有满足$x_1 > 0$的点，有$\partial_1 u < 0$。令$\lambda \to 0$，若$x_1 > 0$，则得到$u(-x_1, x_2, \dots) \ge u(x)$。函数$u(-x_1, x_2, \dots)$满足同一个问题，因此反向不等式也成立。故$u$关于平面$x_1 = 0$对称。方向$e_1$是任意的，因为问题在旋转下不变。所以$u$关于每个过$0$的平面都对称。

若$|x| = |y|$和$x \ne y$，关于通过$0$且法向量为$x - y$的平面的反射将$x$映射到$y$。因此$u(x) = u(y)$，且$u$是径向的。由$\varphi(r) = u(r e_1)$可知，对$0 < r < R$有$\varphi'(r) = \partial_1 u(r e_1) < 0$。
:::

这是**移动平面法**。$c_\lambda$的符号未知。它不起作用，因为我们仅在小集合上使用该原理。

## 哪些条件不能去掉

::: example ex:emx-holder (一个不是利普希茨函数的函数 f)
设$B = B_{\sqrt 2}$。函数$u_0(x) = 1 - (|x|^2 - 1)_+^3$属于$C^2$，在$B$中为正，在$\partial B$上为$0$，且当$|x| \le 1$时$1$成立。在平坦部分加上一个突起：$u(x) = u_0(x) + (1 - 4 |x - p|^2)_+^3$，其中$|p| = \frac12$。该突起位于$\bar B_{1/2}(p) \subset \bar B_1$内。因此$u$为正，属于$C^2$，且不是径向的。

计算可得，当$u < 1$时，$-\Delta u = 24 \, t (1 + t) + 6n \, t^2$中的$t = (1 - u)^{1/3}$成立；又当$u > 1$时，$-\Delta u = 24 n \, \sigma^2 - 96 \, \sigma (1 - \sigma)$中的$\sigma = (u - 1)^{1/3}$成立。因此$-\Delta u = f(u)$，其中$f$连续。但$f(s)$在$s = 1$附近的大小为$|s - 1|^{1/3}$，而$f$在该处不是利普希茨连续的。
:::

定义域也很重要，因为帽状区域的像必须落在定义域内。若集合关于平面$x_1 = 0$对称，且沿方向$x_1$为凸（@exr:emx-convex-direction），则此结论成立。在环形区域$\{ \rho < |x| < R \}$中，帽状区域的像会落入孔洞，结论不成立。Coffman 在一个很薄的平面环形区域中找到了许多正解。当两个半径之比趋于$1$时，相差一个旋转的解的个数趋于无穷[@coffman1984]。图@fig:emx-annulus展示我们计算出的两个$-\Delta u = u^3$的解。

::: figure fig:emx-annulus {fig=n11-emx-annulus width=0.95}
在环形区域$1 < |x| < 2$中，满足方程$-\Delta u = u^3$、且在两圆上满足$u = 0$的正解。用极坐标网格计算，径向$r$方向有$60$个区间，角度方向有$256$个。等值线分别取最大值的$20$、$40$、$60$和$80$%。 (a) 径向解。(b) 只在一个方向上取得最大值的解。
:::

::: check chk:emx-moving-planes
1. 当$R = 1$且$\lambda = 0.4$时，在轴上的哪些$x_1$处，$w_\lambda$有定义？查看@fig:emx-moving-plane(b) 中的值。
2. 证明在$B$中如何使用$u > 0$？
3. 设$n = 1$和$R = 1$。在此情形下，用初值问题的唯一性定理证明该定理：在满足$u' = 0$的点处反射$u$。
4. $\varphi'(R) = 0$会发生吗？如果$f(0) \ge 0$，它会发生吗？
:::
