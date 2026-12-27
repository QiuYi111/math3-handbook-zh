---
title: 算子
---

## 两变量的相位

设$W \subseteq \mathbb{R}^n \times \mathbb{R}^n$为开集，设$\varphi \colon W \to \mathbb{R}$为光滑函数，且设$a \in C_c^\infty(W)$。对$\lambda > 0$设
$$ T_\lambda f(x) = \int_{\mathbb{R}^n} e^{i\lambda\varphi(x, y)} \, a(x, y) \, f(y) \, dy . $$
核有界且具有紧支集，所以$T_\lambda$在$L^2(\mathbb{R}^n)$上有界。对不同的$y$，若相位随$x$的变化方式也不同，那么它会使范数变小。*混合海森矩阵*$M(x, y)$衡量了这一点。它是元素为$\frac{\partial^2 \varphi}{\partial x_j \, \partial y_k}(x, y)$的$n \times n$矩阵。

模型为$\varphi(x, y) = -x \cdot y$，包含$M = -1$。不考虑振幅时，$T_\lambda f(x) = \hat f(\frac{\lambda x}{2\pi})$，由普朗歇尔定理得$\lVert T_\lambda f \rVert_2 = (\frac{2\pi}{\lambda})^{n/2} \lVert f \rVert_2$。若$\varphi(x, y) = g(x) + h(y)$，则$M = 0$。于是$e^{i\lambda g}$和$e^{i\lambda h}$不改变$L^2$范数，且无衰减。

::: theorem thm:hos-hormander (具有混合海森矩阵的算子) {lean="none: new; Mathlib has no oscillatory integral operators"}
设$M(x, y)$对所有$(x, y) \in \operatorname{supp} a$可逆。则存在常数$C$，使得
$$ \lVert T_\lambda f \rVert_2 \le C \lambda^{-n/2} \, \lVert f \rVert_2 \qquad (f \in L^2(\mathbb{R}^n), \ \lambda > 0) . $$ {#eq:hos-hormander}
:::

核的模不衰减，所以对$T_\lambda$用施瓦茨检验不起作用。我们改为对$T_\lambda^* T_\lambda$用它。该算子的核是$x$上的积分，相位为$\varphi(x, y) - \varphi(x, y')$；当$y \ne y'$时，该相位没有临界点。这是$TT^*$方法的一种形式。

::: proof
*小支撑集。* 设$(x_0, y_0) \in \operatorname{supp} a$，设$M_0 = M(x_0, y_0)$，并设$c = \frac{1}{2 \lVert M_0^{-1} \rVert}$。存在开球$X \ni x_0$和$Y \ni y_0$，使得在$X \times Y$上$X \times Y \subseteq W$且$\lVert M(x, y) - M_0 \rVert \le c$。对$x \in X$和$y, y' \in Y$，我们沿从$y'$到$y$的线段积分：
$$ \nabla_x \varphi(x, y) - \nabla_x \varphi(x, y') = \int_0^1 M(x, y' + t(y - y')) \, (y - y') \, dt . $$
当$|M_0 w| \ge 2c |w|$对所有$w$成立时，这给出
$$ |\nabla_x \varphi(x, y) - \nabla_x \varphi(x, y')| \ge 2c |y - y'| - c |y - y'| = c \, |y - y'| . $$ {#eq:hos-gradient-gap}
现在假设$\operatorname{supp} a \subset X \times Y$。由富比尼定理
$$ \lVert T_\lambda f \rVert_2^2 = \iint k(y, y') \, f(y) \, \overline{f(y')} \, dy \, dy' , \qquad k(y, y') = \int e^{i\lambda(\varphi(x, y) - \varphi(x, y'))} \, a(x, y) \, \overline{a(x, y')} \, dx . $$

*核$k$。* 设$r = |y - y'| > 0$，其中$y$和$y'$属于$\operatorname{supp} a$在$Y$下的投影。积分$k(y, y')$的相位为$\frac1r (\varphi(x, y) - \varphi(x, y'))$，参数为$\lambda r$。由@eq:hos-gradient-gap，该相位关于$x$的梯度至少为$c$。由$y$中的中值定理，关于$x$的每个导数都被一个不依赖于$y$和$y'$的常数所界定。因此，阶数为$0$和$n + 1$、常数一致的@thm:hos-nonstationary给出$|k(y, y')| \le C \, (1 + \lambda |y - y'|)^{-n-1}$。对其他所有$y \ne y'$，有$k(y, y') = 0$。右侧在$y$上或在$y'$上的积分为$C\lambda^{-n} \int (1 + |z|)^{-n-1} \, dz$。由施瓦茨检验（@prop:bop-schur，取$p = q = 1$），核为$|k|$的算子在$L^2$上的范数至多为$C\lambda^{-n}$。所以$\lVert T_\lambda f \rVert_2^2 \le C\lambda^{-n} \lVert f \rVert_2^2$。

*一般情形。* 有限个集合$X \times Y$覆盖紧集$\operatorname{supp} a$。由@eq:hos-partition，我们把$a$写成振幅之和，各振幅的支集都包含在这些集合中。$T_\lambda$的范数至多为各部分范数之和。
:::

::: corollary cor:hos-hormander-lp (从$L^p$到$L^{p'}$) {lean="none: new; Mathlib has no oscillatory integral operators"}
在@thm:hos-hormander中令$1 \le p \le 2$和$\frac1p + \frac{1}{p'} = 1$。则$\lVert T_\lambda f \rVert_{p'} \le C \lambda^{-n/p'} \, \lVert f \rVert_p$对所有$f \in L^p(\mathbb{R}^n)$成立。
:::

::: proof
当$p = 2$时，这正是定理。当$p = 1$时，有$|T_\lambda f(x)| \le \lVert a \rVert_\infty \lVert f \rVert_1$。当$1 < p < 2$时，我们用@thm:hip-riesz-thorin，取$\frac{1}{p'} = \frac\theta2$。常数至多为$C\lambda^{-n\theta/2} = C\lambda^{-n/p'}$。
:::

::: check chk:hos-operators
1. 当$n = 1$时，求$\varphi(x, y) = (x - y)^2$和$\varphi(x, y) = (x + y)^3$的混合海森矩阵。@thm:hos-hormander在哪里适用？
2. 为何证明将相位除以$|y - y'|$？
3. 设$a(x_0, y_0) \ne 0$，并设当$|y - y_0| \le \frac\varepsilon\lambda$时$f(y) = e^{-i\lambda\varphi(x_0, y)}$，对其他$y$有$f(y) = 0$。用$f$证明阶数$\lambda^{-n/2}$是最优的。
:::
