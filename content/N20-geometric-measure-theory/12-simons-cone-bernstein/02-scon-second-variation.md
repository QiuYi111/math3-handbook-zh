---
title: 面积的二阶变分
---

面积最小的曲面处于平衡状态：对任意微小变化，面积的一阶导数为$0$。二阶导数则说明微小变化是否能使面积减小。我们计算一个位于$\mathbb{R}^n$中的超曲面的两个导数，其中$n \ge 2$。

## 超曲面及其曲率

本章中，$M$ 是 $\mathbb{R}^n$ 的一个 *超曲面*，它是一个属于 $C^\infty$ 类、维度为 $n - 1$ 的子流形，并带有属于 $C^\infty$ 类、在 $M$ 上定义的单位法向量场 $\nu$。它不必是 $\mathbb{R}^n$ 的闭子集。对 $M$ 的积分是关于 $\mathcal{H}^{n-1}$ 的。设 $\sigma$ 和 $\tau$ 是 $M$ 上某一点处的切向量，则

$$ A(\sigma, \tau) = D_\sigma \nu \cdot \tau . $$

这个双线性形式是 $M$ 的 *第二基本形式*。它是对称的，因为 $\partial_i \nu \cdot \partial_j X = -\nu \cdot \partial_i \partial_j X$ 在 $M$ 的参数化 $X$ 中成立。且 $D_\sigma \nu$ 与 $M$ 相切，因为 $\lvert \nu \rvert = 1$。其特征值 $\kappa_1, \dots, \kappa_{n-1}$ 是主曲率。我们记作

$$ H = \kappa_1 + \dots + \kappa_{n-1}, \qquad \lvert A \rvert^2 = \kappa_1^2 + \dots + \kappa_{n-1}^2 . $$

数$H$是平均曲率。若在$M$上$H = 0$，则称$M$是*极小*的。对半径为$R$的球面，取外法向时所有$\kappa_i$都等于$1/R$。把$\nu$换为$-\nu$会改变$A$和$H$的符号，但不改变$\lvert A \rvert^2$。

对于在$M$上属于$C^1$类的函数$f$，设$\nabla f$为其沿$M$（切向量）的梯度。对于一个切向量场$T$，设$\operatorname{div}_M T = \sum_i D_{\tau_i} T \cdot \tau_i$与切空间的一个正交归一基$\tau_i$的内积。若$T$属于$C^1$类且在$M$中有紧支集，则

$$ \int_M \operatorname{div}_M T = 0 . $$ {#eq:scon-divergence}

这是关于定向流形$M$上的形式$\iota_T \operatorname{vol}_M$的 Stokes 定理（@thm:stk-stokes）。$M$的 Laplace 算子为$\Delta f = \operatorname{div}_M \nabla f$。因此，若$f$属于$C^2$类，$g$属于$C^1$类，且二者之一具有紧支集，则$\int_M g \, \Delta f = - \int_M \nabla f \cdot \nabla g$。

::: example ex:scon-cone-curvature (曲面在曲线上的曲率)
设 $\gamma$ 是开象限中的一个曲线，以弧长参数化，方向为 $(u', v') = (\cos\theta, \sin\theta)$。我们在 @eq:scon-rotation 的超曲面 $M_\gamma$ 上取单位法向量场 $\nu = (\sin\theta \, \frac{x}{\lvert x \rvert}, \, -\cos\theta \, \frac{y}{\lvert y \rvert})$。沿曲线方向，$\nu$ 的导数是 $\theta'$ 乘以单位切向量。在第一个球面的 $k$ 方向上，它乘以 $\frac{\sin\theta}{u}$；在第二个球面的 $k$ 方向上，它乘以 $-\frac{\cos\theta}{v}$。因此这些是主曲率，$M_\gamma$ 为极小的当且仅当

$$ \theta' = k \Bigl( \frac{\cos\theta}{v} - \frac{\sin\theta}{u} \Bigr) . $$ {#eq:scon-profile}

在对角线$\theta = \pi/4$和$u = v = r / \sqrt2$上，其中$r = \lvert z \rvert$。主曲率是$0$一次，$\frac1r$具有重数$k$，以及$-\frac1r$具有重数$k$。因此，不含顶点的锥面是极小的，且具有$n = 2k + 2$

$$ \lvert A \rvert^2 = \frac{2k}{r^2} = \frac{n - 2}{r^2} . $$ {#eq:scon-cone-curvature}
:::

## 公式

设 $\varphi \in C_c^1(M)$。我们将每个点 $x$ 沿着 $M$ 的法线方向移动到 $F_t(x) = x + t \varphi(x) \nu(x)$。只有紧集 $\operatorname{supp} \varphi$ 内的点会移动，见 @fig:scon-variation。选取一个开集 $M' \subset M$，其闭包在 $M$ 中是紧的，并且包含 $\operatorname{supp} \varphi$。当 $\lvert t \rvert$ 足够小时，映射 $F_t$ 在 $M'$ 上是单射的。因此面积公式（@thm:arco-area）给出 $F_t(M')$ 的面积为

$$ a(t) = \int_{M'} J F_t . $$

::: figure fig:scon-variation {fig=n20-scon-variation width=0.95}
(a) 悬链面的局部剖面图，以及对它作的一个很小的法向改动。(b) 面积变化精确到二阶的近似$\frac{t^2}{2} Q(\varphi)$，窄凸起和宽凸起各有一条曲线。两条抛物线在$0$处的斜率都是$t = 0$。
:::

::: theorem thm:scon-second-variation (一阶变分与二阶变分) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
设$M$是$\mathbb{R}^n$和$\varphi \in C_c^1(M)$的超曲面。函数$a$在$t = 0$附近属于类$C^2$，且$a'(0) = \int_M H \varphi$。若$M$是最小的，则

$$ a''(0) = \int_M \lvert \nabla \varphi \rvert^2 - \lvert A \rvert^2 \varphi^2 . $$ {#eq:scon-second-variation}
:::

::: proof
固定一点$M$及该点处的正交归一主方向基$\tau_1, \dots, \tau_{n-1}$。函数$F_t$在方向$\tau_i$上的导数为

$$ (1 + t \varphi \kappa_i) \tau_i + t \, (\nabla \varphi \cdot \tau_i) \, \nu . $$

这些向量的标量积矩阵是 $D + t^2 b b^{\mathsf T}$，其中 $D$是一个对角矩阵，对角线元素为 $(1 + t \varphi \kappa_i)^2$和 $b_i = \nabla \varphi \cdot \tau_i$。其行列式为 $\det D \cdot (1 + t^2 \, b \cdot D^{-1} b)$，且 $b \cdot D^{-1} b = \lvert \nabla \varphi \rvert^2 + O(t)$。雅可比式 $JF_t$是其平方根。

$$ JF_t = \prod_i (1 + t \varphi \kappa_i) \cdot \Bigl( 1 + \frac{t^2}{2} \lvert \nabla \varphi \rvert^2 + O(t^3) \Bigr) = 1 + t \varphi H + t^2 \Bigl( \varphi^2 \sum_{i < j} \kappa_i \kappa_j + \frac12 \lvert \nabla \varphi \rvert^2 \Bigr) + O(t^3) . $$

行列式是关于$t$的多项式，其系数在$\operatorname{supp} \varphi$上连续，除了常数项$1$。因此，对于较小的$\lvert t \rvert$，我们可以对积分下求导。这得到$a'(0) = \int_M H \varphi$。由于$2 \sum_{i<j} \kappa_i \kappa_j = H^2 - \lvert A \rvert^2$，我们有$a''(0) = \int_M \lvert \nabla \varphi \rvert^2 + (H^2 - \lvert A \rvert^2) \varphi^2$。当$H = 0$时，这就是结论。
:::

@eq:scon-second-variation右边是方向$\varphi$下面积的**二阶变分**，在$M$处取得。我们将其记为$Q(\varphi)$。第一项是表面弯曲的代价，第二项是已有曲率带来的收益。

::: definition def:scon-stable (稳定的最小超曲面) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
一个极小超曲面$M$是**稳定的极小超曲面**如果

$$ \int_M \lvert A \rvert^2 \varphi^2 \le \int_M \lvert \nabla \varphi \rvert^2 \qquad \text{for all } \varphi \in C_c^1(M) . $$ {#eq:scon-stability}
:::

不等式也对定义在$M$中的每一切维函数$\varphi$成立，其中$\nabla \varphi$几乎处处存在。为此，利用局部坐标系中的平滑化方法，并借助单位分解，对$\varphi$进行平滑化处理。平滑后的函数一致收敛，其支撑集保持在一个紧致集合内，且其梯度在$L^2(M)$中收敛。

我们将其应用于极小值点。第11章定义了当一个集合$E$在开集$U$中是*周长极小化集合*（@def:mnsr-minimizer）时的情形。正则部分$\operatorname{reg} E$由边界在$U$内的点组成，这些点附近边界是一条光滑的超曲面，且在一边具有$E$。其余部分为$\operatorname{sing} E$。$E$的代表被选取使得其边界是$\lvert D 1_E \rvert$的支撑集。

::: proposition prop:scon-minimizer-stable (极小值点是稳定的) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是开集$U \subset \mathbb{R}^n$中的周长极小化者。则$\operatorname{reg} E$，其外法向为$\nu_E$，要么为空集，要么是稳定的极小超曲面。
:::

::: proof
设 $M = \operatorname{reg} E$ 和 $\varphi \in C_c^1(M)$。集合 $U \setminus \operatorname{sing} E$ 由 @cor:mnsr-reduced-regular 知是开集。因此存在一个域 $X \in C_c^1(U \setminus \operatorname{sing} E; \mathbb{R}^n)$，在 $M$ 上满足 $X = \varphi \nu_E$。我们通过让 $\varphi \nu_E$ 在靠近 $\operatorname{supp} \varphi$ 的法线方向上保持常数，并乘以一个截断函数来得到它。

对于小的 $\lvert t \rvert$，映射 $\Phi_t(z) = z + t X(z)$是 $\mathbb{R}^n$上的光滑同胚，属于类 $C^1$，且在紧集 $K = \operatorname{supp} X$之外恒为恒等映射。集合 $\Phi_t(E)$与 $E$仅在 $K$处不同。选取一个开集 $W$，使得 $K \subset W$成立，且其闭包在 $U \setminus \operatorname{sing} E$中是紧的。在 $W$中，$E$的边界是 $M \cap W$，$\Phi_t(E)$的边界是 $\Phi_t(M \cap W)$。由 @prop:fper-lipschitz在每个点附近应用可知，$W$中的周长等于这些超曲面的面积。所以

$$ P(\Phi_t(E); W) - P(E; W) = a(t) - a(0) $$

具有函数$a$的@thm:scon-second-variation。左边至少为$0$，因为$E$是极小值点。因此$a'(0) = 0$，即$\int_M H \varphi = 0$。这对所有$\varphi$成立，所以$H = 0$。则$a''(0) \ge 0$是@eq:scon-stability。
:::

$\varphi$的支撑集是$\operatorname{reg} E$的一个紧致子集。因此，检验函数在奇点集附近消失，且关于奇点附近的变动没有任何说明。这足以支持后续所有内容。

## 锥体的稳定性测试

一个顶点为$0$的锥体是集合$S$，满足$\lambda S = S$对所有$\lambda > 0$成立。设$\Sigma$是单位球面$S^{n-1}$上一个非空紧致超曲面，且无边界。去掉顶点后的该锥体是$M = \{ r \sigma : r > 0, \sigma \in \Sigma \}$。法向量$\nu$沿每条射线保持不变，因此径向方向的主曲率是$0$，且$\lvert A \rvert^2$是$r^{-2}$乘以$\sigma$的函数。在极坐标下，$M$的测度是$r^{n-2} \, dr \, d\sigma$。

::: proposition prop:scon-cone-stability (曲率不变的锥的稳定性) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
设$n \ge 3$，设$M \subset \mathbb{R}^n$为上述以$\Sigma$为基础的最小锥，且$\lvert A \rvert^2 = \frac{c}{r^2}$为常数$c \ge 0$。则$M$稳定当且仅当

$$ c \le \Bigl( \frac{n - 3}{2} \Bigr)^2 . $$ {#eq:scon-hardy}
:::

::: proof
设$\psi$在$\mathbb{R}$上属于$C_c^1$类函数，且$\varphi = r^{(3-n)/2} \, \psi(\log r)$。因子$r^{(3-n)/2}$使检验式的两边在缩放下不变。由$s = \log r$得$\varphi_r = r^{(1-n)/2} \bigl( \psi' - \frac{n-3}{2} \psi \bigr)$和$r^{n-2} dr = r^{n-1} ds$。混合项$\int \psi \psi' \, ds$为$0$，所以

$$ Q(\varphi) = \mathcal{H}^{n-2}(\Sigma) \int_{\mathbb{R}} \psi'^2 + \Bigl( \frac{(n-3)^2}{4} - c \Bigr) \psi^2 \, ds . $$ {#eq:scon-radial}

*必要性。* 将$\psi(s)$替换为$\psi(s / L)$，并引入一个大的$L$。$\psi'^2$的积分变为$L^{-1} \int \psi'^2$，$\psi^2$的积分变为$L \int \psi^2$。若$c > \frac{(n-3)^2}{4}$，则当$L$充分大时，有$Q(\varphi) < 0$。

充分性。设$\varphi \in C_c^1(M)$为任意值。在每条射线上，我们写出$\varphi = r^{(3-n)/2} \psi(\log r)$，其中$\psi$依赖于$\sigma$。我们有$\lvert \nabla \varphi \rvert^2 \ge \varphi_r^2$。上述在每条射线上的计算得到$\int \varphi_r^2 \, r^{n-2} \, dr \ge \frac{(n-3)^2}{4} \int \varphi^2 \, r^{n-4} \, dr$。对$\Sigma$进行积分，若@eq:scon-hardy成立，则得到$Q(\varphi) \ge 0$。
:::

::: example ex:scon-test (锥体覆盖球面乘积的检验方法)
对于以$S^k \times S^k$为底的锥体，常数为$c = n - 2$，见@eq:scon-cone-curvature。在以$S^p \times S^q$为底、满足$p + q = n - 2$且半径取值合适的锥体上，常数相同（@exr:scon-product-curvature）。此检验把$n - 2$与$\frac{(n-3)^2}{4}$作比较：对$n = 4$，比较$2$与$\frac14$；对$n = 6$，比较$4$与$\frac94$；对$n = 7$，比较$5$与$4$；对$n = 8$，比较$6$与$\frac{25}{4}$。因此这些锥体在$4 \le n \le 7$时不稳定，在$n \ge 8$时稳定。@fig:scon-test同时展示了两方面。
:::

::: figure fig:scon-test {fig=n20-scon-test width=0.85}
稳定性测试的两个方面。点表示整体$n$的数值。直线$n - 2$与抛物线$\frac{(n-3)^2}{4}$在$n = 5 + 2\sqrt2 = 7.83$处相交。
:::

由@prop:scon-minimizer-stable可知，参数$k = 1$和$k = 2$对应的锥体不界定极小元。对于$k = 2$，函数$\varphi$必须很宽，这就是第12.1节中增益如此小的原因。

::: check chk:scon-second-variation
1. 在$\mathbb{R}^3$中求半径为$R$的圆柱面的$H$和$\lvert A \rvert^2$，取向外的法向量。
2. 为什么超平面是稳定的？
3. 在$\mathbb{R}^6$中，一个极小锥满足$\lvert A \rvert^2 = c / r^2$，其中常数$c$。对于哪些$c$，它是稳定的？
:::
