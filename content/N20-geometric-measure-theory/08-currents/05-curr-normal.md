---
title: 法流
---

有限质量的电流可以粗糙到只在一个点上有一个向量。如果边界也有有限质量，这种粗糙性就大多被排除了。

::: definition def:curr-normal (法流)
一个电流$T \in \mathcal{D}_m(U)$是**正常电流**，如果$\mathbf{M}(T) + \mathbf{M}(\partial T) < \infty$。它在局部是正常的，如果对每个在$U$中闭包为紧集的开集$V$，都有$\mathbf{M}_V(T) + \mathbf{M}_V(\partial T) < \infty$。
:::

有些书还要求紧支集。带边界的紧致定向曲面给出一个法流。分散开的质量也给出法流。

::: example ex:curr-spread (流过正方形的流)
对$\mathbb{R}^2$上的$\omega = \omega_1 \, dx + \omega_2 \, dy$，令$T(\omega) = \int_{[0, 1]^2} \omega_1 \, dx \, dy$。则$\vec{T} = e_1$，测度$\lVert T \rVert$是正方形上的勒贝格测度，且$\mathbf{M}(T) = 1$。边界是
$$ \partial T(f) = \int_{[0, 1]^2} \frac{\partial f}{\partial x} \, dx \, dy = \int_0^1 f(1, y) \, dy - \int_0^1 f(0, y) \, dy , $$
所以$\mathbf{M}(\partial T) = 2$。该电流是水平线段$[\![(0, y), (1, y)]\!]$的平均值。没有曲线承载它。
:::

## 最高维数

::: theorem thm:curr-top-dimension (维数最高的正常电流) {lean="none: Mathlib has no currents and no functions of bounded variation of several variables"}
设$T \in \mathcal{D}_n(U)$是局部法流。则存在唯一的$u \in L^1_{\mathrm{loc}}(U)$满足$T = [\![U]\!] \llcorner u$。它具有局部有界变差，$\lVert T \rVert$是$|u|$乘以勒贝格测度，且$\lVert \partial T \rVert = |Du|$。该电流是法流，当且仅当$u \in BV(U)$。
:::

::: proof
*测度。* 空间$\Lambda_n \mathbb{R}^n$是一维的。由@prop:curr-finite-mass，存在有符号的拉东测度$\mu$满足$T(\varphi \, dx^1 \wedge \dots \wedge dx^n) = \int \varphi \, d\mu$，且$|\mu| = \lVert T \rVert$。由@eq:curr-field-form，有$\partial T(\omega_X) = \int \operatorname{div} X \, d\mu$和$\sup \lVert \omega_X \rVert = \sup |X|$。每个$(n-1)$-形式都形如$\omega_X$，所以对开集$V$
$$ \mathbf{M}_V(\partial T) = \sup \Big\{ \int \operatorname{div} X \, d\mu : X \in C_c^\infty(V; \mathbb{R}^n), \ |X| \le 1 \Big\} . $$ {#eq:curr-boundary-variation}

这个测度是一个函数。设$W$是$V$中的开集，且其闭包是紧致的，设$V$是$U$中的开集，且其闭包是紧致的。对于足够小的$\varepsilon$，定义$u_\varepsilon(x) = \int \rho_\varepsilon(x - y) \, d\mu(y)$在$W$上，其偶次平滑核为$\rho_\varepsilon$。该函数是光滑的，且满足$\int_W |u_\varepsilon| \, dx \le |\mu|(V)$。对于$X \in C_c^\infty(W; \mathbb{R}^n)$满足$|X| \le 1$，场$X * \rho_\varepsilon$的支撑在$V$内，长度至多为$1$，所以
$$ \int_W u_\varepsilon \operatorname{div} X \, dx = \int \operatorname{div} (X * \rho_\varepsilon) \, d\mu \le \mathbf{M}_V(\partial T) . $$
所以$u_\varepsilon$在$L^1(W)$中一致有界，且变差$|Du_\varepsilon|(W)$有界。由@thm:fper-compactness，存在序列$\varepsilon_j \to 0$，使得$L^1_{\mathrm{loc}}(W)$中的$u_{\varepsilon_j} \to u$收敛。对$\varphi \in C_c^\infty(W)$，有$\int u_\varepsilon \varphi \, dx = \int \varphi * \rho_\varepsilon \, d\mu \to \int \varphi \, d\mu$。所以$\mu$在$W$上有密度$u$。两个集合$W$上的密度在公共部分几乎处处相等，因此得到一个函数$u \in L^1_{\mathrm{loc}}(U)$。

*边界。* 现在@eq:curr-boundary-variation中的上确界包含$\int_V u \operatorname{div} X \, dx$。这正是$|Du|(V)$的定义。两个拉东测度$\lVert \partial T \rVert$和$|Du|$在开集上相等，所以它们相等。最后一个结论就是$\mathbf{M}(T) = \int_U |u| \, dx$和$\mathbf{M}(\partial T) = |Du|(U)$。
:::

所以$\partial([\![U]\!] \llcorner u)$是微分形式语言中$u$的导数。对$u = \mathbf{1}_E$，它在$V$中的质量是$E$在$V$中的周长。如果边界是$0$，那么函数的导数是$0$。

::: corollary cor:curr-constancy (常数定理) {lean="none: Mathlib has no currents"}
设$U$连通，$T \in \mathcal{D}_n(U)$满足$\partial T = 0$。则存在实数$c$使得$T = c \, [\![U]\!]$。这里不假设质量有限。
:::

这就是**常数定理**。

::: proof
设$\Phi(\varphi) = T(\varphi \, dx^1 \wedge \dots \wedge dx^n)$，其中$\varphi \in C_c^\infty(U)$。对$X = \varphi e_i$，由@eq:curr-field-form得$\Phi(\partial_i \varphi) = \partial T(\omega_X) = 0$。我们先证明$\Phi$在边平行于坐标轴的开立方体$Q \subset U$上是常数。

设$\varphi \in C_c^\infty(Q)$的积分为$0$。我们断言可取$\varphi = \sum_i \partial_i X_i$，其中$X_i \in C_c^\infty(Q)$，使得$\Phi(\varphi) = 0$。当$n = 1$时，取$X_1(x) = \int_{-\infty}^x \varphi$。当$n > 1$时，令$\varphi_1(x_2, \dots, x_n) = \int \varphi \, dx_1$，并令$\eta$是$x_1$的光滑函数，积分为$1$，且支集在$Q$的少坐标一侧。固定$x_2, \dots, x_n$后，函数$\varphi - \eta \varphi_1$在$x_1$中的积分为$0$，所以如前所述它是$\partial_1 X_1$。函数$\varphi_1$对$n - 1$个变量中的$0$积分，我们归纳处理它，再乘以$\eta$。

固定$\psi \in C_c^\infty(Q)$，其积分为$1$。对每个$\varphi \in C_c^\infty(Q)$，函数$\varphi - (\int \varphi) \psi$的积分为$0$，所以$\Phi(\varphi) = \Phi(\psi) \int \varphi \, dx$。因此对支集在$Q$中的形式有$T = c_Q [\![Q]\!]$。两个相交的立方体上的常数相等。对每个数$c$，满足$c_Q = c$的立方体之并是开的，而$U$是这些集合的不交并。由于$U$连通，只能有一个$c$。由单位分解，对所有形式有$T = c [\![U]\!]$。
:::

这一定理说明，无边界的薄片不能有洞，也不能改变密度。如果$U$不连通，每个连通分支各有常数。圆的例子见@exr:curr-circle-constancy。

## 小集

::: theorem thm:curr-absolute (法流“看不见”小集) {lean="none: Mathlib has no currents"}
设$T \in \mathcal{D}_m(U)$局部法流，且$m \ge 1$；设$A \subset U$满足$\mathcal{H}^m(A) = 0$。则$\lVert T \rVert(A) = 0$。对博雷尔集$A$，只需对每个坐标投影$p_I(x) = (x_{i_1}, \dots, x_{i_m})$，集合$p_I(A)$在$\mathbb{R}^m$中是零测集即可。
:::

::: proof
*博雷尔集。* 设 $T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$，对每个 $I$ 都是有符号 Radon 测度。固定 $I$ 和 $\varphi \in C_c^\infty(U)$。由 @eq:curr-product-rule，当前 $T \llcorner \varphi$ 是正规的，且具有紧支集。因此 $S = p_{I\#}(T \llcorner \varphi)$ 是 $\mathbb{R}^m$ 上的 $m$ 维正规当前。由 @thm:curr-top-dimension 知存在一个 $u \in L^1(\mathbb{R}^m)$，使得
$$ \int_{\mathbb{R}^m} \psi u \, dy = S(\psi \, dy^1 \wedge \dots \wedge dy^m) = T(\varphi \cdot (\psi \circ p_I) \, dx^I) = \int_U (\psi \circ p_I) \, \varphi \, dT_I $$
对 $\psi \in C_c^\infty(\mathbb{R}^m)$。所以测度 $\varphi \, T_I$ 在 $p_I$ 下的像有密度。设 $N \supset p_I(A)$ 为博雷尔零测集。则 $\int_{p_I^{-1}(N)} \varphi \, dT_I = 0$。这对每个 $\varphi$ 都成立，因此测度 $T_I$ 在 $p_I^{-1}(N)$ 的所有博雷尔子集上取值为 $0$，且对每个博雷尔集 $A' \subset A$ 有 $T_I(A') = 0$。这对每个 $I$ 都成立。因此向量测度 $\vec{T} \, \lVert T \rVert$ 在 $A$ 上取值为 $0$，且 $\lVert T \rVert(A) = 0$，因为 $\vec{T} \ne 0$ 几乎处处成立。

*所有满足 $\mathcal{H}^m(A) = 0$ 的集合。* 测度 $\mathcal{H}^m$ 是博雷尔正则的，因此 $A$ 包含于某个博雷尔集 $A' \subset U$ 中，且满足 $\mathcal{H}^m(A') = 0$。投影 $p_I$ 的利普希茨常数为 $1$，所以 $p_I(A')$ 是零测集。
:::

所以平面中的 $T(\omega) = \omega_1(0)$ 不是正规当前。

::: check chk:curr-normal
1. 设 $u = \mathbf{1}_{(0, 1)} + 2 \cdot \mathbf{1}_{(1, 3)}$ 定义在 $\mathbb{R}$ 上。计算 $\partial([\![\mathbb{R}]\!] \llcorner u)$ 及其质量。
2. 当前 $T \in \mathcal{D}_2(\mathbb{R}^2)$ 满足 $\partial T = 0$，且具有紧支集。$T$ 是什么？
3. 界 $\mathcal{H}^m(A) = 0$ 在 @thm:curr-absolute 中是精确的吗？对圆的情形，比较 $[\![S]\!]$ 和 $A = S$。
:::
