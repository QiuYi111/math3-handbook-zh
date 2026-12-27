---
title: 近似与紧致性
---

具有有界周长的序列应当有极限。由 Rellich 和 Kondrachov 定理，光滑函数具有这一性质。为此，我们把 BV 函数用变分几乎相同的函数逼近，这些逼近函数是光滑函数。

::: theorem thm:fper-approximation (用光滑函数逼近)
设$u \in L^1_{\mathrm{loc}}(U)$，且$|Du|(U) < \infty$。存在函数$u_h \in C^\infty(U)$，使得
$$ \int_U |u_h - u| \, dx \to 0 \qquad \text{and} \qquad \int_U |\nabla u_h| \, dx \to |Du|(U) . $$ {#eq:fper-strict}
如果 $u \in BV(U)$，那么 $u_h \in W^{1,1}(U)$。
:::

函数$u$在$U$的边界附近不一定可积。所以我们用一个越靠近边界越小的半径来磨光。截断函数的梯度很大，而证明表明这些项会相互抵消。

::: proof
设$\varepsilon > 0$。选取开集$U_1 \Subset U_2 \Subset \dots$，其并集为$U$，且$|Du|(U \setminus \overline{U_1}) < \varepsilon$。设$V_1 = U_2$，对$j \ge 2$有$V_j = U_{j+1} \setminus \overline{U_{j-1}}$。这些集合覆盖$U$，且每一点至多属于其中两个。设$\zeta_j \in C_c^\infty(V_j)$，$\zeta_j \ge 0$，是单位分解，满足在$U$上$\sum_j \zeta_j = 1$。

设$\rho_\delta$为偶磨光核。选取$\delta_j > 0$足够小，使得$\rho_{\delta_j} * (u \zeta_j)$的支撑集在$V_j$内，且
$$ \int_U |\rho_{\delta_j} * (u \zeta_j) - u \zeta_j| \, dx < 2^{-j} \varepsilon , \qquad \int_U |\rho_{\delta_j} * (u \nabla \zeta_j) - u \nabla \zeta_j| \, dx < 2^{-j} \varepsilon . $$ {#eq:fper-small-errors}
设$v = \sum_j \rho_{\delta_j} * (u \zeta_j)$。在每个点附近，和中只有有限多项，所以$v \in C^\infty(U)$，且$\int_U |v - u| < \varepsilon$。

*变分。* 设$X \in C_c^\infty(U; \mathbb{R}^n)$，且$|X| \le 1$，并设$X_j = \rho_{\delta_j} * X$在$\zeta_j$的支撑集的邻域上成立。磨光核是偶函数。所以
$$ \begin{aligned} \int_U v \operatorname{div} X \, dx &= \sum_j \int_U u \, \zeta_j \operatorname{div} X_j \, dx \\ &= \sum_j \int_U u \operatorname{div} (\zeta_j X_j) \, dx - \sum_j \int_U X \cdot \big( \rho_{\delta_j} * (u \nabla \zeta_j) \big) \, dx . \end{aligned} $$ {#eq:fper-split-variation}
只有有限项不为$0$，因为$X$的支撑集是紧的。我们有$\sum_j \nabla \zeta_j = 0$。所以，在每一项中减去$u \nabla \zeta_j$，最后的和不变；由@eq:fper-small-errors可知，它至多为$\varepsilon$。在第一个和中，$|\zeta_1 X_1| \le 1$，且$j = 1$那一项至多为$|Du|(U)$。其余各项至多为$\sum_{j \ge 2} |Du|(V_j) \le 2 |Du|(U \setminus \overline{U_1}) < 2\varepsilon$。合起来，$\int_U |\nabla v| \le |Du|(U) + 3\varepsilon$。

取$\varepsilon = \frac1h$，得到$u_h$，且$\limsup_h \int_U |\nabla u_h| \le |Du|(U)$。由@prop:fper-semicontinuous可知，下极限至少为$|Du|(U)$。
:::

我们称@eq:fper-strict中的收敛是*严格*的。它弱于范数收敛。对于康托尔函数$c$和光滑函数$u_h$，测度$Dc - Du_h$在零测集上有一部分，$Du_h$无法抵消它。所以对每个$h$，都有$|D(c - u_h)|(0, 1) \ge |Dc|(0, 1) = 1$。满足$\int |\nabla u| < \infty$的光滑函数在范数$\int_U |u| + |Du|(U)$下不稠密。半空间也说明同样的问题。

::: theorem thm:fper-compactness (紧致性)

1. 设$u_h \in BV_{\mathrm{loc}}(U)$，满足
$$ \sup_h \Big( \int_V |u_h| \, dx + |Du_h|(V) \Big) < \infty \qquad \text{for each } V \Subset U . $$ {#eq:fper-bounded}
则存在一个子列和一个$u \in BV_{\mathrm{loc}}(U)$，沿该子列，$u_h \to u$在$L^1_{\mathrm{loc}}(U)$中，且$Du_h \to Du$弱*收敛。
2. 设$E_h$对每个$V \Subset U$满足$\sup_h P(E_h; V) < \infty$。则有一个子列在$L^1_{\mathrm{loc}}(U)$中收敛到一个在$U$中具有局部有限周长的集合$E$。
3. 设所有$E_h$都在同一个球$B(0, R)$内，且$\sup_h P(E_h) < \infty$。则存在一个子列和一个集合$E \subset B(0, R)$，满足$|E_h \Delta E| \to 0$，且沿该子列$P(E) \le \liminf_h P(E_h)$。
:::

::: proof
*第一部分.* 设$B \Subset U$为一个球。由@thm:fper-approximation可知存在$v_h \in C^\infty(B) \cap W^{1,1}(B)$，满足$\int_B |v_h - u_h| < \frac1h$和$\int_B |\nabla v_h| \le |Du_h|(B) + 1$。因此$(v_h)$在$W^{1,1}(B)$中有界。球是一个利普希茨域，且由@thm:esm-rellich-kondrachov知$W^{1,1}(B)$嵌入$L^1(B)$是紧的。因此$(v_h)$的一个子列在$L^1(B)$中收敛，同一子列也收敛于$(u_h)$。可数多个球$B \Subset U$覆盖了$U$，且每个紧集都包含有限多个这样的球的并。对角序列在$L^1_{\mathrm{loc}}(U)$中收敛到一个函数$u$。由@prop:fper-semicontinuous知$u \in BV_{\mathrm{loc}}(U)$和$Du_h \to Du$在弱*意义下收敛。

*第二部分.* 函数 $1_{E_h}$ 满足 @eq:fper-bounded。一个进一步的子列几乎处处收敛，因此极限几乎处处只取值 $0$ 和 $1$。集合 $E$ 是 $1_E$ 的。

*第三部分.* 使用第2部分与$U = \mathbb{R}^n$。这里$E_h \Delta E \subset B(0, R)$几乎处处成立，所以$|E_h \Delta E| \to 0$。最后一个不等式是@prop:fper-semicontinuous。
:::

::: example ex:fper-escape (失去紧致性的三种方式)
质量可以趋于无穷大。这些球$E_h = B(h e_1, 1)$的周长都相同。它们趋向于$\emptyset$在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中，但$|E_h \Delta \emptyset| = \omega_n$。因此第3部分需要一个包含所有集合的球。

周长可以趋近于边界。设$U$为平面上的单位圆盘。当$h$很大时，令$E_h$由$h^3$个半径为$\frac{1}{4h^2}$且位于$U$内的不相交圆盘组成，每个圆盘到$\partial U$的距离小于$\frac1h$。这些圆盘有空间存在，因为宽度为$\frac1h$的环带面积约为$\frac{2\pi}{h}$。对于$V \Subset U$，我们有$P(E_h; V) = 0$，当$h$足够大时成立，且$E_h \to \emptyset$。但$P(E_h; U) = \frac{\pi h}{2} \to \infty$。每个$V \Subset U$的上界弱于$U$的上界。

集合可以振荡。集合$E_h = \{ x \in (0, 1) : \sin(2\pi h x) > 0 \}$在$(0, 1)$中的周长为$2h - 1$。没有子列收敛，因为对所有$a < b$都有$\int_a^b 1_{E_h} \to \frac{b - a}{2}$，任何极限都将具有值$\frac12$。周长的上界排除了这种情况。
:::

::: check chk:fper-compactness
1. 在@thm:fper-approximation的证明中，哪一步不等式用到了每个点至多属于集合$V_j$中的两个？
2. 让$u_h$近似$1_E$，如@eq:fper-strict所示，对于半空间$E$和$U = B(0, 1)$。$\int_U |\nabla u_h|$的极限是什么？
3. 为什么@thm:fper-compactness的第二部分不需要对$\int_V |u_h|$作上界估计？
:::
