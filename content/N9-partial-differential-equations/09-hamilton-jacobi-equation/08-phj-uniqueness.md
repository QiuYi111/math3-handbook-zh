---
title: 哪个解
---

霍普夫-拉克斯公式给出一个取该数据的利普希茨函数，并且它几乎处处满足方程。它是唯一的吗？

::: example ex:phj-two-solutions (数据为 0 的两个解)
设 $n = 1$、$H(p) = \frac12 p^2$ 和 $g = 0$。霍普夫-拉克斯公式给出 $u = 0$。但该函数
$$ v(x, t) = \min\big( 0, \; |x| - \tfrac t2 \big) $$ {#eq:phj-second}
也是利普希茨连续的，且$v(x, 0) = 0$。对于$|x| > \frac t2$，它是$0$。对于$0 < |x| < \frac t2$，它有$v_t = -\frac12$和$v_x = \pm 1$，因此$v_t + \frac12 (v_x)^2 = 0$。所以该方程几乎处处成立。@fig:phj-two-solutions展示了这两个函数。
:::

::: figure fig:phj-two-solutions {fig=n9-phj-two-solutions width=0.95}
两个几乎处处满足$u_t + \frac12 (u_x)^2 = 0$、数据为$0$的利普希茨解。（a）在$(x, t)$平面中，$v = \min(0, |x| - \frac t2)$在阴影楔形区域$|x| < \frac t2$内为负值。细线是特征线，数字是斜率$v_x$。（b）在时间$t = 2$时的图像。霍普夫-拉克斯解为$0$。函数$v$的图像在$x = 0$处有一个向下的角点。
:::

比较角点。解$-|x| - \frac t2$有一个指向上的角点，特征线从两侧进入该角点。解$v$的角点指向下方，特征线从中离开，而数据中没有任何信息说明它们携带什么。下一个条件禁止此类角点。

::: definition def:phj-semiconcave (半凹函数)
若连续函数$f \colon \mathbb{R}^n \to \mathbb{R}$满足下列条件，则称它是系数为$C \ge 0$的**半凹**函数：
$$ f(x + z) - 2f(x) + f(x - z) \le C|z|^2 \qquad \text{for all } x, z \in \mathbb{R}^n . $$ {#eq:phj-semiconcave}
:::

::: lean def:phj-semiconcave
:::

若$f$属于类$C^2$，这意味着$D^2f$的所有特征值均不超过$C$。允许向上突出的角点，且$-|x|$具有常数$0$。函数$|x|$不是半凹函数，因为在$x = 0$处左侧为$2|z|$。

我们需要更多关于 $H$ 的信息。若函数 $H \in C^2(\mathbb{R}^n)$ 在常数 $\theta > 0$ 下是 [均匀凸]{.idx} 的，且满足 $w \cdot D^2H(p)w \ge \theta|w|^2$ 对所有 $p, w \in \mathbb{R}^n$ 成立，则由泰勒公式可得 $H(p) \ge H(0) + DH(0) \cdot p + \frac\theta2 |p|^2$，因此 $H$ 是凸函数且具超线性性质。

::: proposition prop:phj-semiconcave (霍普夫-拉克斯解是半凹的) {lean="none: needs the Hopf-Lax formula with a uniformly convex Hamiltonian, which Mathlib does not have"}
设$H \in C^2(\mathbb{R}^n)$关于常数$\theta$一致凸，设$g$为利普希茨函数，且设$u$为函数@eq:phj-hopf-lax。则对$t > 0$，函数$u(\cdot, t)$是以常数$\frac{1}{\theta t}$为系数的半凹函数。
:::

::: proof
设 $\bar p = \frac12 (p_1 + p_2)$。在 $\bar p$处的泰勒公式给出 $H(p_i) \ge H(\bar p) + DH(\bar p) \cdot (p_i - \bar p) + \frac\theta2 |p_i - \bar p|^2$。两个不等式的平均值是
$$ H(\bar p) \le \tfrac12 H(p_1) + \tfrac12 H(p_2) - \tfrac\theta8 |p_1 - p_2|^2 . $$ {#eq:phj-midpoint}
现在设$q_1, q_2 \in \mathbb{R}^n$和$\bar q = \frac12 (q_1 + q_2)$，设$p_i$是$L(q_i)$的最大点。由于$p_1 \cdot q_1 + p_2 \cdot q_2 = 2\bar p \cdot \bar q + \frac12 (p_1 - p_2) \cdot (q_1 - q_2)$，
$$ \begin{aligned} \tfrac12 L(q_1) + \tfrac12 L(q_2) &= \tfrac12 (p_1 \cdot q_1 + p_2 \cdot q_2) - \tfrac12 H(p_1) - \tfrac12 H(p_2) \\ &\le \bar p \cdot \bar q - H(\bar p) + \tfrac14 (p_1 - p_2) \cdot (q_1 - q_2) - \tfrac\theta8 |p_1 - p_2|^2 \\ &\le L(\bar q) + \tfrac{1}{8\theta} |q_1 - q_2|^2 . \end{aligned} $$
最后一步用到了$\frac14 ab \le \frac\theta8 a^2 + \frac{1}{8\theta} b^2$。

设$y$为$u(x, t)$的最小点。我们用相同的$y$表示$x + z$和$x - z$，并使用$q_1 = \frac{x + z - y}{t}$、$q_2 = \frac{x - z - y}{t}$和$\bar q = \frac{x - y}{t}$：
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le t \big( L(q_1) - 2L(\bar q) + L(q_2) \big) \le \frac{t}{4\theta} \Big| \frac{2z}{t} \Big|^2 = \frac{|z|^2}{\theta t} . $$
:::

这个常数是最优的：对于$H = \frac12 p^2$和$g = |x|$，我们在$x = 0$附近得到$u = \frac{x^2}{2t}$，且$u_{xx} = \frac1t$。它与$g$无关。

::: theorem thm:phj-unique (唯一性) {lean="none: needs the Hopf-Lax formula and the semiconcavity estimate, which Mathlib does not have"}
设$H \in C^2(\mathbb{R}^n)$为均匀凸的，且$g \colon \mathbb{R}^n \to \mathbb{R}$为利普希茨连续的。则在$\mathbb{R}^n \times [0, \infty)$上存在唯一一个利普希茨函数$u$，满足这三个性质：

1. $u(x, 0) = g(x)$ 对所有 $x$；
2. $u_t + H(\nabla u) = 0$ 在 $\mathbb{R}^n \times (0, \infty)$ 的几乎每一个点上；
3. 存在一个$C$，使得对每个$t > 0$，$u(\cdot, t)$都是以常数$C(1 + \frac1t)$为系数的半凹函数。

它是函数 @eq:phj-hopf-lax。
:::

::: proof
函数@eq:phj-hopf-lax具有这些性质，由@thm:phj-hopf-lax、@prop:phj-rademacher和@prop:phj-semiconcave得出。现在设$u$和$v$是两个具有这些性质的函数，它们有相同的利普希茨常数$K$，并在性质3中取相同的$C$。令$w = u - v$。它满足一个线性输运方程，其系数的散度有上界。这个上界控制了一个锥上的$w$的积分。

第一步：关于$w$的线性方程。在几乎每一个点处，$u$和$v$都可导，并满足该方程。在这类点处，
$$ w_t = -\big( H(\nabla u) - H(\nabla v) \big) = -b \cdot \nabla w , \qquad b = \int_0^1 DH\big( r\nabla u + (1 - r)\nabla v \big) \, dr , $$
因为$H(r\nabla u + (1 - r)\nabla v)$在$r$中的导数是$DH(\dots) \cdot \nabla w$。由于$|\nabla u|, |\nabla v| \le K$，我们得到$|b| \le R$，其中$R = 1 + \max_{|p| \le K} |DH(p)|$。

第二步：光滑化。设$\varphi_\varepsilon$是$x$上的光滑化核，令$u^\varepsilon(x, t) = \int \varphi_\varepsilon(y)u(x - y, t) \, dy$。对于$t > 0$，它具有以下性质，$v^\varepsilon$也具有这些性质。

- $u^\varepsilon$在$x$上光滑，具有$|\nabla u^\varepsilon| \le K$。它在$x$上的导数在$(x, t)$上连续，因为它们可以置于$\varphi_\varepsilon$上。
- $D^2u^\varepsilon \le C(1 + \frac1t)I$，即所有特征值都不超过这个数。事实上，对$u(\cdot, t)$成立的@eq:phj-semiconcave也能以相同的常数传给平均值$u^\varepsilon(\cdot, t)$。半凹性就在这里起作用。
- 对几乎每一个$t$，当$\varepsilon \to 0$时，对几乎每一个$x$都有$\nabla u^\varepsilon(x, t) \to \nabla u(x, t)$。由富比尼定理可知，对几乎每一个$t$，$u$在几乎每一个$x$处都可导（导数为$(x, t)$）。对这样的$t$，$u(\cdot, t)$的差商以$K$为界，因此由控制收敛定理（控制收敛定理）可得$\nabla u^\varepsilon = \varphi_\varepsilon * \nabla u$。在每个勒贝格点处它趋于$\nabla u$，故几乎处处成立（@prop:ldiff-approximate-identity）。

设$b_\varepsilon = \int_0^1 DH(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) \, dr$。则$|b_\varepsilon| \le R$，并且在两个梯度都收敛的地方，$b_\varepsilon \to b$成立，因为$DH$在$|p| \le K$上连续且有界。由于$H$属于$C^2$类，我们可以在积分号下求导（@lem:li-differentiate-under）：
$$ \operatorname{div} b_\varepsilon = \int_0^1 \operatorname{tr}(AM) \, dr , \qquad A = D^2H(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) , \quad M = rD^2u^\varepsilon + (1 - r)D^2v^\varepsilon . $$
设 $m = C(1 + \frac1t)$。矩阵 $A$ 和 $mI - M$ 没有负特征值：$A$ 因为 $H$ 是凸的，且 $mI - M$ 由上述界限得出。两个这样的矩阵乘积的迹非负。所以 $\operatorname{tr}(AM) \le m\operatorname{tr}A \le mn\Lambda$，其中 $\Lambda$ 是 $D^2H(p)$ 的最大特征值，对 $|p| \le K$ 成立。它有限是因为 $H$ 属于类 $C^2$。由 $C_1 = Cn\Lambda$ 可得
$$ \operatorname{div} b_\varepsilon \le C_1 \big( 1 + \tfrac1t \big) . $$ {#eq:phj-divergence}

第3步：锥上的积分。设$\phi \in C^1(\mathbb{R})$且$\phi \ge 0$，令$W = \phi(w)$。它在有界集上是利普希茨的，并且由链式法则，几乎处处有$W_t + b \cdot \nabla W = 0$。固定$x_0$和$t_0 > 0$。权重$\psi(x, t) = \max( 0, R(t_0 - t) - |x - x_0| )$在锥$|x - x_0| < R(t_0 - t)$外为零。它是利普希茨的，并且在锥内有$\psi_t = -R$和$|\nabla\psi| = 1$，其中$x \ne x_0$。因此几乎处处有$\psi_t + R|\nabla\psi| = 0$。令$e(t) = \int \psi(x, t)W(x, t) \, dx$，其中$0 \le t \le t_0$。函数$\psi W$是利普希茨的，并且在有界集外为零。因此$e$是利普希茨的。对几乎每一个$t$，$\psi W$在$t$方向上的差商对几乎每一个$x$都收敛，而且它们有界，所以由控制收敛定理$e'(t) = \int (\psi_tW + \psi W_t) \, dx$。我们代入$W_t = -b_\varepsilon \cdot \nabla W + (b_\varepsilon - b) \cdot \nabla W$。对于固定的$t$，利普希茨函数$\psi Wb_\varepsilon$具有紧支撑，因此其散度的积分为$0$：先将各项沿各自的变量积分，再用@thm:ldiff-ftc。因此$-\int \psi b_\varepsilon \cdot \nabla W = \int W(\psi \operatorname{div} b_\varepsilon + b_\varepsilon \cdot \nabla\psi)$，并且
$$ e'(t) = \int W(\psi_t + b_\varepsilon \cdot \nabla\psi) \, dx + \int \psi W \operatorname{div} b_\varepsilon \, dx + \int \psi (b_\varepsilon - b) \cdot \nabla W \, dx . $$
第一个积分至多为$\int W(\psi_t + R|\nabla\psi|) = 0$，因为$W \ge 0$。第二个积分至多为$C_1(1 + \frac1t)e(t)$，依据@eq:phj-divergence，因为$\psi W \ge 0$。

第4步：极限$\varepsilon \to 0$。对几乎每一个$t$，当$\varepsilon \to 0$时，第三个积分由控制收敛定理趋近于$0$。被积函数对几乎每一个$x$趋于$0$，其绝对值不超过$2R \, \psi|\nabla W|$，而有界支撑集上的这个函数是有界的。其余各项不再含有$\varepsilon$。所以
$$ e'(t) \le C_1 \big( 1 + \tfrac1t \big) e(t) \qquad \text{for almost every } t \in (0, t_0) . $$ {#eq:phj-gronwall}

第5步：$w = 0$。因子$\frac1t$在$0$处不可积，所以对于小的$t$，我们需要$e = 0$。由于$w(x, 0) = 0$，并且$w$的利普希茨常数为$2K$，故$|w(x, t)| \le 2Kt$。令$0 < \sigma < t_0$，取$\phi(w) = \max(0, |w| - 2K\sigma)^2$。于是当$t \le \sigma$时$W = 0$，并且$e(\sigma) = 0$。对于$\sigma \le t \le t_0$，令$c = C_1(1 + \frac1\sigma)$。由@eq:phj-gronwall，利普希茨函数$e^{-ct}e(t)$几乎处处导数至多为$0$，因此它不增长，并且$e(t) \le 0$。因此，在锥内$W = 0$，即在锥内$|w| \le 2K\sigma$。这对每个小的$\sigma$都成立，所以在锥内$w = 0$。点$(x_0, t_0)$是任意的，而这些锥覆盖了$\mathbb{R}^n \times (0, \infty)$。
:::

对$H$的假设各有各的作用。对$D^2H$的下界$\theta$给出半凹解。比较两个这样的解时，$D^2H \ge 0$和对$\Lambda$的上界就足够了。对于不凸的$H$，Crandall 和 Lions 定义了粘性解[@crandalllions1983]。N17 会介绍它们。

问题@eq:phj-cauchy现在按@def:pcl-well-posed的意义是适定的。对于有界利普希茨数据，这一解类中有且仅有一个解，并且它关于$g$在距离$\sup |g - g_1|$（@exr:phj-stability）下连续依赖。

::: check chk:phj-uniqueness
1. $\min(x, -2x)$在$\mathbb{R}$上是否半凹？$\cos x$呢？给出常数。
2. 在哪些点处，@ex:phj-two-solutions中$v$的@eq:phj-semiconcave对所有$C$都不成立？
:::
