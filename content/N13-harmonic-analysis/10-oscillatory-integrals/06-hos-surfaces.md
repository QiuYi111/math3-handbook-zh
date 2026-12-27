---
title: 有曲率的曲面
---

## 曲面上的测度

设$n \ge 2$。在$\mathbb{R}^n$中的光滑*超曲面*是满足下列条件的集合$S$：对$S$的每一点，都有一个开邻域$W$，使得$S \cap W$经$\mathbb{R}^n$中的旋转后，可以表示成一个图形。
$$ \{ (y, h(y)) : y \in V \} , \qquad V \subseteq \mathbb{R}^{n-1} \text{ an open ball}, \quad h \colon V \to \mathbb{R} \text{ smooth} . $$ {#eq:hos-graph}

::: definition def:hos-surface-measure (表面积测度) {lean="none: Mathlib has the sphere measure, but no surface measure on a graph"}
图形 @eq:hos-graph 上的表面测度 $\sigma$ 是
$$ \sigma(E) = \int_{\{y \in V : (y, h(y)) \in E\}} \big( 1 + |\nabla h(y)|^2 \big)^{1/2} \, dy \qquad (E \text{ a Borel set}) . $$ {#eq:hos-surface-measure}
超曲面$S$上的表面测度是$S$上的一个博雷尔测度：在$S$的每一块上，若经旋转后成为图形，它就由上述公式给出。
:::

$S$的一块可以同时是两个超平面上方的图形，因此必须证明两者给出相同的测度。设$X(y) = (y, h(y))$，并设$\tilde X(z) = O^{\mathsf T} (z, \tilde h(z))$，其中$O$是正交矩阵，两者描述同一块。则$X = \tilde X \circ \tau$，其中$\tau(y)$由$O X(y)$的前$n - 1$个坐标组成。映射$\tau$是光滑的，其逆映射同理也是光滑的。由链式法则得$DX = (D\tilde X \circ \tau) \, D\tau$。由于$DX^{\mathsf T} DX = 1 + \nabla h \, \nabla h^{\mathsf T}$的行列式为$1 + |\nabla h|^2$，我们得到
$$ \big( 1 + |\nabla h(y)|^2 \big)^{1/2} = \big( 1 + |\nabla\tilde h(\tau(y))|^2 \big)^{1/2} \, |{\det D\tau(y)}| . $$
现在使用@thm:cvar-change-of-variables。对于单位球面，$\sigma$就是@def:cvar-surface-measure（见下文问题3）。

对于在$S$上具有紧支集的光滑函数$\psi$，我们研究测度$\mu = \psi\sigma$的傅里叶变换：
$$ \hat\mu(\xi) = \int_S e^{-2\pi i x \cdot \xi} \, \psi(x) \, d\sigma(x) . $$
这里$\psi$光滑，当且仅当$\psi(y, h(y))$在每条图形上光滑。在平坦的部分上不发生衰减。若$S$是超平面$x_n = 0$，则对每个$\xi_n$有$\hat\mu(0, \dots, 0, \xi_n) = \int \psi \, d\sigma$。

## 曲率

::: definition def:hos-curvature (具有曲率的曲面) {lean="none: Mathlib has no curvature of surfaces"}
若$\det D^2 h(y) \ne 0$成立，则超曲面$S$在图形@eq:hos-graph上的点$(y, h(y))$处具有*非零高斯曲率*。
:::

这与图形的选取无关。设$\nu$为$S$在$x_0 = X(y_0)$处的单位法向量，于是$\nu = \pm (1 + |\nabla h(y_0)|^2)^{-1/2} \, (-\nabla h(y_0), 1)$。函数$f(y) = \nu \cdot X(y)$在$y_0$处有临界点，且$D^2 f(y_0) = \pm (1 + |\nabla h(y_0)|^2)^{-1/2} \, D^2 h(y_0)$。对另一条图形，若$X = \tilde X \circ \tau$，设$\tilde f = \nu \cdot \tilde X$。则$f = \tilde f \circ \tau$。在临界点处，海森矩阵的变化为$D^2 f = D\tau^{\mathsf T} \, D^2 \tilde f \, D\tau$，因为含$\tilde f$一阶导数的项为$0$。所以$D^2 f$可逆当且仅当$D^2 \tilde f$可逆。

单位球在最低点附近是函数$h(y) = -\sqrt{1 - |y|^2}$的图像，且$D^2 h(0) = 1$。由对称性可知，球面处处具有非零曲率。抛物面$x_n = |y|^2$有$D^2 h = 2$。对于圆柱，$h$与一个变量无关，因此$\det D^2 h = 0$。

## 衰减

::: theorem thm:hos-surface-decay (具有曲率的曲面的衰减) {lean="none: new; Mathlib has no surface measures on graphs"}
设$S$是$\mathbb{R}^n$中的一个光滑超曲面，满足$n \ge 2$，设$\psi$是定义在$S$上的一个光滑函数且具有紧支集，设$\mu = \psi\sigma$。

1. 假设$S$在$\operatorname{supp} \psi$上的每一点处高斯曲率非零。那么对于每一个多重索引$\beta$，存在一个常数$C$使得
$$ |\partial^\beta \hat\mu(\xi)| \le C \, (1 + |\xi|)^{-(n-1)/2} \qquad (\xi \in \mathbb{R}^n) . $$ {#eq:hos-surface-decay}
2. 设$K$是单位向量的紧集，其中没有一个向量在$\operatorname{supp} \psi$的某点处垂直于$S$。那么对每个$N$，存在常数$C_N$，使得对所有满足$\frac{\xi}{|\xi|} \in K$的$\xi \ne 0$都有$|\hat\mu(\xi)| \le C_N (1 + |\xi|)^{-N}$。这里曲率可能为$0$。
:::

在图形上，$\hat\mu(\xi)$是一个关于$n - 1$个变量、参数为$2\pi |\xi|$的振荡积分。临界点是$\xi$垂直于$S$的点，而曲率使这些点成为非退化的。为了同时处理$\xi$的所有方向，我们使用各定理的一致版本和紧性。

::: proof
*准备工作。* 函数$\partial^\beta \hat\mu$是$(-2\pi i x)^\beta \psi\sigma$的变换，且该密度光滑，并具有相同的支集。因此我们可以取$\beta = 0$。由于$|\hat\mu| \le \int |\psi| \, d\sigma$，我们可以假设$|\xi| \ge 1$。我们用有限多个开集覆盖$\operatorname{supp} \psi$，在每个开集上，经旋转后$S$是图形；再用@eq:hos-partition把$\psi$截断。旋转$S$会同时旋转$\hat\mu$。因此我们可以假设$S$是图形@eq:hos-graph。

设$\xi = |\xi| \, \omega$，其中$\omega = (\omega', \omega_n)$，并设$\lambda = 2\pi |\xi|$。则
$$ \hat\mu(\xi) = \int_V e^{i\lambda\varphi(y, \omega)} \, a(y) \, dy , \quad \varphi(y, \omega) = -\omega' \cdot y - \omega_n h(y) , \quad a(y) = \psi(y, h(y)) \, (1 + |\nabla h(y)|^2)^{1/2} . $$
这里$a \in C_c^\infty(V)$，且$\nabla_y \varphi = -\omega' - \omega_n \nabla h(y)$。由于$(y, h(y))$处的法向量是$(-\nabla h(y), 1)$的倍数，所以这个梯度为$0$当且仅当$\omega$在该点垂直于$S$。

*第二部分。* 在紧集$\operatorname{supp} a \times K$上，连续函数$|\nabla_y \varphi|$没有零点，因此它至少为某个$c > 0$。函数$\varphi(\cdot, \omega)$的导数在$\operatorname{supp} a$上有共同的界。所以@thm:hos-nonstationary对所有$\omega \in K$给出同一个常数。

*第一部分：一点和一个方向附近。* 设$y_0 \in \operatorname{supp} a$和$|\omega_0| = 1$。我们断言存在开球$V_0 \ni y_0$和$\Omega_0 \ni \omega_0$，使得对每个$b \in C_c^\infty(V_0)$，存在常数$C$满足
$$ \Big| \int e^{i\lambda\varphi(y, \omega)} \, b(y) \, dy \Big| \le C \lambda^{-(n-1)/2} \qquad \text{for all } \omega \in \Omega_0 \text{ and } \lambda \ge 1 . $$ {#eq:hos-one-direction}
若$\nabla_y \varphi(y_0, \omega_0) \ne 0$，则对所有靠近$(y_0, \omega_0)$的$(y, \omega)$有$|\nabla_y \varphi| \ge c > 0$，而@thm:hos-nonstationary给出了更好的界。现在设$\nabla_y \varphi(y_0, \omega_0) = 0$，于是$\omega_0' = -\omega_{0,n} \nabla h(y_0)$。则$\omega_{0,n} \ne 0$，否则$\omega_0 = 0$。海森矩阵$D_y^2 \varphi = -\omega_{0,n} \, D^2 h(y_0)$因曲率而可逆。所以@thm:hos-stationary-phase的第二部分取参数$\omega$就给出该结论。

*第一部分的全部点和方向。* 固定$\omega_0$。点$y_0 \in \operatorname{supp} a$的球$V_0$覆盖这个紧集，因此其中有限多个就够了。我们用@eq:hos-partition把$a$分成若干块$b$，每块都落在这些球中。有限多个球$\Omega_0$的交$\Omega$是$\omega_0$的邻域。把各界的和@eq:hos-one-direction给出对所有方向$\Omega$的$|\hat\mu(\xi)| \le C\lambda^{-(n-1)/2}$。单位球面是紧的，所以有限多个集合$\Omega$就能覆盖它。其中最大的常数对所有方向都成立。
:::

## 球面

对于单位球面，取$\psi = 1$可以求出主项。由对称性，设$\xi = |\xi| \, e_n$。该方向上的法向量出现在点$\pm e_n$（@fig:hos-sphere）。在$e_n$附近，相位为$-\sqrt{1 - |y|^2}$，其值为$-1$，海森矩阵为$1$，符号为$n - 1$。由@thm:hos-stationary-phase的第一部分，主项为$e^{-i\lambda} \, e^{i\pi(n-1)/4} \, (\frac{2\pi}{\lambda})^{(n-1)/2}$，其中$\lambda = 2\pi|\xi|$。点$-e_n$给出其复共轭，球面的其余部分由上一个定理的第二部分给出$O(\lambda^{-N})$。所以
$$ \hat\sigma(\xi) = 2 \, |\xi|^{-(n-1)/2} \cos\big( 2\pi|\xi| - \tfrac{\pi(n-1)}{4} \big) + O\big( |\xi|^{-(n+1)/2} \big) \qquad (|\xi| \ge 1) . $$ {#eq:hos-sphere}

::: figure fig:hos-sphere {fig=n13-hos-sphere width=0.95}
左图：单位圆和一个向量$\xi$。其中两个弧段（粗线）处$\xi$垂直于圆，它们给出主项。右图：$\hat\sigma(\xi) = 2\pi J_0(2\pi|\xi|)$关于$|\xi|$的图像，位于曲线$\pm 2 |\xi|^{-1/2}$（虚线）之间。
:::

::: example ex:hos-sphere-three ($\mathbb{R}^3$中的球面)
单位球面在$\mathbb{R}^3$中位于平面$x_3 = s$和$x_3 = t$之间、满足$-1 \le s < t \le 1$的那部分面积为$2\pi (t - s)$。所以
$$ \hat\sigma(\xi) = 2\pi \int_{-1}^1 e^{-2\pi i t |\xi|} \, dt = \frac{2 \sin(2\pi|\xi|)}{|\xi|} . $$ {#eq:hos-sphere-three}
对于$n = 3$，这等于@eq:hos-sphere中的主项。
:::

由@eq:hos-sphere可知，指数$\frac{n-1}{2}$对球面是最优的。若曲率在某点为零，衰减可能更慢。对于曲线$x_2 = x_1^3$在$0$附近的情形，衰减为$|\xi|^{-1/3}$（@exr:hos-cubic）。

::: check chk:hos-surfaces
1. 抛物面$x_n = |y|^2$在哪些方向上有法向量？@thm:hos-surface-decay的第二部分对其他方向说了什么？
2. 求半径为$r$的球面的傅里叶变换$\hat\sigma$的衰减，并说明对$r$的依赖。
3. 设$E$是单位球面的一段，且是某个函数的图像。证明$\sigma(E)$在@eq:hos-surface-measure中等于以$0$为顶点、以$E$为底的圆锥体积的$n$倍。
:::
