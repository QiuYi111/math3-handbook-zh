---
title: 对易算子
---

对于无界算子，$A B = B A$是错误的条件，正如本节末尾奈尔的例子所示。正确的条件是对投影值测度提出的。

::: definition def:spub-strongly-commuting (强交换算子)
在$\mathcal{H}$中，两个自伴算子$A$和$B$是**强交换算子**，或称强交换，如果对所有博雷尔集$\Omega, \Omega' \subseteq \mathbb{R}$都有$E_A(\Omega) E_B(\Omega') = E_B(\Omega') E_A(\Omega)$。
:::

::: proposition prop:spub-commuting-resolvents (交换预解式)
自伴算子$A$和$B$强交换，当且仅当对所有$z, w \in \{ i, -i \}$都有$R_A(z) R_B(w) = R_B(w) R_A(z)$成立；此时对所有非实数$z$和$w$也同样成立。
:::

::: proof
对于非实数$z$，@thm:spub-spectral证明中唯一性部分的论证给出$R_A(z) = \int (z - \lambda)^{-1} \, dE_A(\lambda)$。由于$(z - \lambda)^{-1}$是简单函数的一致极限，由@eq:spbd-pvm-norm可知，$R_A(z)$是投影$E_A(\Omega)$的线性组合的范数极限。对$R_B(w)$同样成立，因此强交换性给出可交换的预解式。反之，假设四个乘积可交换。由@thm:spub-spectral后的注记，$R_B(i)$和$R_B(-i)$都与每个$E_A(\Omega)$可交换。把同一注记用于$B$，则每个$E_A(\Omega)$都与每个$E_B(\Omega')$可交换。
:::

所以当$A$和$B$的所有有界函数与$A$的所有有界函数、$B$的所有有界函数可交换时，它们强可交换。对于有界$A$和$B$，根据@thm:spbd-borel-calculus的第4部分，这意味着$A B = B A$。

::: example ex:spub-position-momentum (位置与动量)
设$Q = M_x$定义在$L^2(\mathbb{R})$上并取其最大定义域，设$P = -i \frac{d}{dx}$定义在$H^1(\mathbb{R})$上。它们在$\mathcal{S}(\mathbb{R})$上都映入自身，且$(Q P - P Q) u = -i x u' + i (x u)' = i u$，这正是@thm:uncp-heisenberg背后的关系。它们不强交换。令$E_1 = E_Q([0, 1]) = M_{\chi_{[0, 1]}}$和$E_2 = E_P([-2\pi, 2\pi])$，其中后者是乘子$\chi_{[-1, 1]}(\xi)$（@ex:spub-momentum）。如果$E_1$和$E_2$可交换，那么$E_1 E_2$就是到$\operatorname{ran} E_1 \cap \operatorname{ran} E_2$上的投影。交集中的函数$u$在$[0, 1]$外恒为零，且$u(x) = \int_{-1}^1 \hat u(\xi) e^{2\pi i x \xi} \, d\xi$可延拓为$x$的整函数，并在$(1, 2)$上恒为零，所以$u = 0$。因此$E_1 E_2 = 0$和$E_2 E_1 = (E_1 E_2)^* = 0$。但$u(x) = \int_{-1}^1 e^{2\pi i x \xi} \, d\xi = \frac{\sin 2\pi x}{\pi x}$属于$\operatorname{ran} E_2$且$E_1 u \ne 0$，因为$u(0) = 2$。所以$E_1$和$E_2$不可交换。
:::

可交换的算子族在$\mathbb{R}^n$上有共同的投影值测度。回想@sec:spub-multiplication中的$h$和$\tilde h$。

::: theorem thm:spub-joint (联合谱定理)
设$A_1, \dots, A_n$为两两强交换的自伴算子。

1. 在$\mathbb{R}^n$上存在唯一的投影值测度$E$，使得对所有博雷尔集$\Omega_k \subseteq \mathbb{R}$都有$E(\Omega_1 \times \dots \times \Omega_n) = E_{A_1}(\Omega_1) \cdots E_{A_n}(\Omega_n)$。对该测度，每个$k$都满足$A_k = \int \lambda_k \, dE(\lambda)$。
2. 若$\mathcal{H}$可分离，则存在一个有限测度空间$(X, \mu)$，定义在$X$上的实可测函数$g_1, \dots, g_n$以及一个单位元$W \colon L^2(X, \mu) \to \mathcal{H}$，满足对任意$k$有$W^{-1} A_k W = M_{g_k}$。
:::

::: proof
*有界算子。* 设$B_k = h(A_k)$。由@thm:spub-multiplication-form的证明，$E_{B_k} = h_* E_{A_k}$，因此$E_{B_k}$的取值互相可交换，且都支集在$[-1, 1]$上。固定$m$，把$[-1, 1]$分成互不相交、长度至多为$1/m$的区间$J_1, \dots, J_r$，取$c_l \in J_l$，并令$B_k^{(m)} = \sum_l c_l E_{B_k}(J_l)$。则由@eq:spbd-pvm-norm得$\lVert B_k^{(m)} - B_k \rVert \le 1/m$。对多重指标$\alpha = (l_1, \dots, l_n)$，令$P_\alpha = E_{B_1}(J_{l_1}) \cdots E_{B_n}(J_{l_n})$和$c_\alpha = (c_{l_1}, \dots, c_{l_n})$。$P_\alpha$是正交投影，当$\alpha \ne \beta$且$\sum_\alpha P_\alpha = I$时有$P_\alpha P_\beta = 0$，并且$B_k^{(m)} = \sum_\alpha (c_\alpha)_k P_\alpha$。因此对$n$元多项式$p$，$p(B^{(m)}) = \sum_\alpha p(c_\alpha) P_\alpha$的范数不超过$\sup_K |p|$，其中$K = [-1, 1]^n$。令$m \to \infty$得$\lVert p(B_1, \dots, B_n) \rVert \le \sup_K |p|$。由@thm:sw-stone-weierstrass，多项式在$C(K)$中稠密，所以$p \mapsto p(B_1, \dots, B_n)$可延拓为$C(K)$上的线性可乘映射$\Phi$，它满足$\Phi(\overline f) = \Phi(f)^*$、$\Phi(1) = I$和$\lVert \Phi(f) \rVert \le \lVert f \rVert_\infty$。@sec:spbd-borel和@sec:spbd-theorem的构造只用到这些性质和 Riesz 表示定理，而该定理在$K$上也成立。因此它给出$\mathbb{R}^n$上支集在$K$的投影值测度$G$，使得对$f \in C(K)$有$\int f \, dG = \Phi(f)$。

*矩形。* 设$\pi_k(s) = s_k$。则$(\pi_k)_* G$具有有界支撑，且$\int s \, d(\pi_k)_* G(s) = \Phi(\pi_k) = B_k$，所以由@thm:spbd-spectral中的唯一性得$(\pi_k)_* G = E_{B_k}$。因此$G(\pi_k^{-1}(\Omega_k)) = E_{B_k}(\Omega_k)$。又因为$\Omega_1 \times \dots \times \Omega_n$是各集合$\pi_k^{-1}(\Omega_k)$的交，故$G(\Omega_1 \times \dots \times \Omega_n) = E_{B_1}(\Omega_1) \cdots E_{B_n}(\Omega_n)$。

*回到$A_k$。* 设$H(s) = (\tilde h(s_1), \dots, \tilde h(s_n))$和$E = H_* G$。因为$E_{A_k} = \tilde h_* E_{B_k}$，所以$E(\Omega_1 \times \dots \times \Omega_n) = \prod_k E_{B_k}(\tilde h^{-1}(\Omega_k)) = \prod_k E_{A_k}(\Omega_k)$。特别地$(\pi_k)_* E = E_{A_k}$，故由@lem:spub-image得$\int \lambda_k \, dE(\lambda) = \int t \, dE_{A_k}(t) = A_k$。

*唯一性。* 如果 $E'$ 是另一个这样的测度，则有限测度 $\langle x, E(\cdot) x \rangle$ 和 $\langle x, E'(\cdot) x \rangle$ 在矩形上一致，而矩形在有限交下封闭且生成博雷尔集，因此它们一致，且 $E = E'$ 由极化得到。

*第2部分。* 对 $x \in \mathcal{H}$，令 $\mathcal{H}_x$ 为 $\{ \int f \, dE \, x : f \text{ bounded Borel} \}$ 的闭包。用这些算子代替 $A$ 中的多项式，@lem:spbd-cyclic-decomposition 的证明给出向量 $x_1, x_2, \dots$，使得 $\mathcal{H} = \bigoplus_j \mathcal{H}_{x_j}$，并且我们可以取 $\lVert x_j \rVert = 2^{-j}$。由 @eq:spub-bounded-norm，$f \mapsto \int f \, dE \, x_j$ 是从 $L^2(\mathbb{R}^n, \mu_{x_j})$ 中的有界 Borel 函数到 $\mathcal{H}_{x_j}$ 的稠密子空间的等距映射，因此它延拓为酉算子 $U_j$。令 $X$ 为 $X_j$ 个 $\mathbb{R}^n$ 的拷贝的不交并，其中 $\mu = \mu_{x_j}$ 是 $X_j$ 上的有限测度，$\ell \colon X \to \mathbb{R}^n$ 是每个拷贝上的恒等映射，且 $W = \bigoplus_j U_j$。那么 $W^{-1} E(\Omega) W$ 就是乘以 $\chi_\Omega \circ \ell$，因为 $E(\Omega) \int f \, dE \, x_j = \int \chi_\Omega f \, dE \, x_j$。现在 @ex:spub-multiplication-pvm 的论证给出 $W^{-1} A_k W = M_{g_k}$，使得 $g_k = \pi_k \circ \ell$。
:::

测度$E$是$A_1, \dots, A_n$的**联合谱测度**，其支撑集是它们的联合谱。对$\mathbb{R}^n$上的博雷尔函数$f$，记$f(A_1, \dots, A_n) = \int f \, dE$。

::: example ex:spub-partial-derivatives (偏导数)
在$L^2(\mathbb{R}^2)$上，令$P_k = -i \partial_k = \mathcal{F}^{-1} M_{2\pi \xi_k} \mathcal{F}$定义在$\{ u : \xi_k \hat u \in L^2 \}$上。它们的谱投影是乘子$\chi_\Omega(2\pi \xi_k)$，这些乘子可交换，联合谱测度对博雷尔集$\Omega \subseteq \mathbb{R}^2$为$E(\Omega) = \mathcal{F}^{-1} M_{\chi_\Omega(2\pi\xi)} \mathcal{F}$。其支撑集即联合谱，是整个平面。由@lem:spub-image得$P_1^2 + P_2^2 = \int (\lambda_1^2 + \lambda_2^2) \, dE(\lambda) = -\Delta$，因为按@prop:spub-laplacian中的乘子描述，和$D(P_1^2) \cap D(P_2^2)$的定义域与积分算子的定义域都是$H^2(\mathbb{R}^2)$。又$E_{-\Delta}(\Omega) = E(\{ \lambda : \lambda_1^2 + \lambda_2^2 \in \Omega \})$，所以$-\Delta$的谱投影是某环域的联合投影（@fig:spub-joint）。
:::

::: figure fig:spub-joint {fig=n12-spub-joint width=0.95}
$-i\partial_1$和$-i\partial_2$的联合谱是整个平面。(a) 圆盘$\Omega$及其在$\lambda_1$轴上的投影$\pi_1(\Omega)$：$E(\Omega) \le E(\pi_1^{-1}(\pi_1(\Omega))) = E_{P_1}(\pi_1(\Omega))$。(b) 环域$\{ 1 \le \lambda_1^2 + \lambda_2^2 \le 4 \}$，其联合投影为$E_{-\Delta}([1, 4])$。
:::

在两个算子的公共稠密不变定义域$D$上可交换并不够，即使它们在$D$上都是本质自伴的 [@nelson1959]。Nelson 的例子在$\sqrt z$的黎曼面上，其中$A = -i \partial_x$、$B = -i \partial_y$，且$D$是远离分支点的光滑紧支函数（@exr:spub-nelson）。他还证明：如果再有$A^2 + B^2$在$D$上本质自伴，那么在$D$上可交换就足够。

::: check chk:spub-commuting
1. 设$A$自伴。证明对每个实值博雷尔函数$f$，$A$与$f(A)$强交换。
2. 设$A$和$B$强交换。证明对所有实数$s$和$t$，$e^{isA}$和$e^{itB}$可交换。
:::
