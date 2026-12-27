---
title: 定义
---

本章中$U \subset \mathbb{R}^n$是开集，$n \ge 1$。记号$V \Subset U$表示$V$是开集，且它在$U$中的闭包是紧的。集合$E$中的所有集合都是可测集，并且把相差一个零测集的两个集合看作同一个：$E$与$E'$相同，如果$|E \Delta E'| = 0$。我们说$E_h \to E$在$L^1_{\mathrm{loc}}(U)$中，如果对每个紧集$K \subset U$都有$|(E_h \Delta E) \cap K| \to 0$。这就是函数$1_{E_h}$的收敛。

## 有界变差函数

::: definition def:fper-bv (开集上的有界变差（BV）函数)
设 $u \in L^1_{\mathrm{loc}}(U)$。对于开集 $V \subset U$，函数 $u$ 在 $V$ 中的变分是
$$ |Du|(V) = \sup \Big\{ \int_V u \operatorname{div} X \, dx : X \in C_c^\infty(V; \mathbb{R}^n), \ |X| \le 1 \Big\} \in [0, \infty] . $$ {#eq:fper-variation}
区域$U$上的**BV函数**是一个满足$|Du|(U) < \infty$的$u \in L^1(U)$。这些函数构成的空间是$BV(U)$。如果对每个$V \Subset U$都有$|Du|(V) < \infty$，就记作$u \in BV_{\mathrm{loc}}(U)$。
:::

符号$Du$表示一个测度，下一个结果说明是哪一个。

::: proposition prop:fper-derivative (导数是测度)
设$u \in BV_{\mathrm{loc}}(U)$。在$U$上有且只有一个向量Radon测度$Du$，使得
$$ \int_U u \operatorname{div} X \, dx = - \int_U X \cdot dDu \qquad \text{for all } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:fper-parts}
它在每个开集$V \subset U$上的总变差是@eq:fper-variation中的数。反之，如果@eq:fper-parts对一个代替$Du$的向量Radon测度和所有$X \in C_c^\infty(U; \mathbb{R}^n)$都成立，那么$u \in BV_{\mathrm{loc}}(U)$。
:::

::: proof
对每个$X \in C_c^\infty(U; \mathbb{R}^n)$，令$L(X) = -\int u \operatorname{div} X$。如果$X$的支撑包含于$V \Subset U$，那么$|L(X)| \le |Du|(V) \sup |X|$。对于$X \in C_c(U; \mathbb{R}^n)$，光滑化后的场$X_\varepsilon$在$\varepsilon$很小时，其支撑包含于同一个那样的$V$中，并且一致收敛。所以$L(X_\varepsilon)$有极限$L(X)$，且具有相同的界。由@thm:hcov-vector-riesz，有且只有一个向量Radon测度$Du$满足$L(X) = \int X \cdot dDu$。如果$X$是$C^1$类的，那么$\operatorname{div} X_\varepsilon \to \operatorname{div} X$一致，因此@eq:fper-parts对$X$成立。

由@eq:hcov-variation-sup，$V$的总变差等于$L(X)$在满足$|X| \le 1$的所有$X \in C_c(V; \mathbb{R}^n)$上的上确界。光滑化保持$|X| \le 1$，所以$C_c^\infty$类的场给出相同的上确界，我们可以把$X$换成$-X$。反过来，设@eq:fper-parts对某个测度$\mu$成立。对于支撑包含于$V \Subset U$的$|X| \le 1$，两边都不超过$|\mu|(V) < \infty$。
:::

具有紧支撑的利普希茨场在@eq:fper-parts中也成立。其平滑化场一致收敛，且它们的散度有界并几乎处处收敛。如果$u$具有弱梯度$\nabla u \in L^1_{\mathrm{loc}}(U; \mathbb{R}^n)$，则@eq:fper-parts成立，且以测度$Du = \nabla u \, dx$成立。所以
$$ |Du|(V) = \int_V |\nabla u| \, dx , \qquad W^{1,1}(U) \subset BV(U) . $$ {#eq:fper-gradient}
下一个例子展示了一个没有弱梯度的BV函数。

::: example ex:fper-cantor (康托函数的导数)
设$c$是$U = (0, 1)$上的康托尔函数（@prop:bv-cantor-function）。它连续且递增。由@prop:omeas-cantor-measure，它是康托尔集上一个无点质量的概率测度$\mu_c$的分布函数，即$c(x) = \mu_c([0, x])$。对于$X \in C_c^1(0, 1)$，Fubini定理给出
$$ \int_0^1 c X' \, dx = \int \int_y^1 X'(x) \, dx \, d\mu_c(y) = - \int X \, d\mu_c . $$
所以$Dc = \mu_c$，且$|Dc|(0, 1) = 1$。导数$c'$几乎处处为$0$，且$\int |c'| = 0$。测度$Dc$集中在一个长度为$0$的集合上。所以$c$属于$BV(0, 1)$，但不属于$W^{1,1}(0, 1)$。
:::

## 周长有限的集合

::: definition def:fper-perimeter (周长)
$E$在开集$U$中的*周长*是$P(E; U) = |D1_E|(U)$，且$P(E) = P(E; \mathbb{R}^n)$。如果$P(E; U) < \infty$，则称$E$是$U$中的**有限周长集合**。如果对所有$V \Subset U$都有$P(E; V) < \infty$，则称集合$E$在$U$中有*局部有限周长*。此时，对每个博雷尔集$B \subset U$，记$P(E; B) = |D1_E|(B)$。
:::

如果$E$具有局部有限周长，那么@prop:hcov-polar给出一个博雷尔函数$\nu_E \colon U \to \mathbb{R}^n$，满足$|\nu_E| = 1$和$D1_E = -\nu_E |D1_E|$。我们选择这个符号，因为$1_E$的导数指向$E$内部，而我们要的是*外法向*。于是@eq:fper-parts变为
$$ \int_E \operatorname{div} X \, dx = \int_U X \cdot \nu_E \, d|D1_E| \qquad \text{for all } X \in C_c^1(U; \mathbb{R}^n) . $$ {#eq:fper-normal}
这个定义不涉及零测集。空集，以及一个$|U \setminus E| = 0$的集合，在$U$中的周长均为$0$。它的补集$U \setminus E$的测度为$-D1_E$，因此在$U$中的周长相同，法向相反。

::: proposition prop:fper-lipschitz (具有利普希茨边界的集合)
设$E$为开集。假设$U \cap \partial E$中的每一点都是一个球$B \subset U$的中心，在该球中，经过旋转后，$E \cap B = \{ y \in B : y_n > \psi(y') \}$可写成由一个利普希茨函数$\psi$表示的形式。对于$n = 1$，可以用反射$y \mapsto -y$代替旋转。则$E$在$U$中具有局部有限周长。此外$P(E; U) = \mathcal{H}^{n-1}(U \cap \partial E)$，且$\nu_E$是$E$在$U \cap \partial E$的$\mathcal{H}^{n-1}$-几乎每一点处的外单位法向量。
:::

::: proof
设$\nu = \frac{(\nabla \psi, -1)}{\sqrt{1 + |\nabla \psi|^2}}$，即图形上几乎每一点处的外单位法向量。设$X \in C_c^1(U; \mathbb{R}^n)$。$X$的支撑集被有限多个球覆盖：如命题中所说的球，以及不与$\partial E$相交的球。借助光滑的单位分解$X$可表示为若干场的和，这些场的支撑集都在一个球内。对于不含边界点的球，$\int_E \operatorname{div} X = 0$，因为$E$要么整个包含该球，要么完全不包含它。对于其余的球，@lem:esb-one-chart和@eq:arco-graph给出
$$ \int_E \operatorname{div} X \, dx = \int_{\mathbb{R}^{n-1}} X \cdot (\nabla \psi, -1) \, dy' = \int_{\partial E} X \cdot \nu \, d\mathcal{H}^{n-1} . $$
测度$\mu = \mathcal{H}^{n-1} \llcorner (U \cap \partial E)$在紧集上是有限的。所以由@prop:fper-derivative可得$D1_E = -\nu \mu$，其全变差为$\mu$，因为$|\nu| = 1$。对于$n = 1$，坐标图是一条半直线，而$\mathcal{H}^0$计算端点。
:::

例如，半径为$r$的球，其周长为$n \omega_n r^{n-1}$；半空间$\{ x \cdot \nu < 0 \}$在球$B(0, r)$中的周长为$\omega_{n-1} r^{n-1}$。多边形是利普希茨集，除非某个角接触另一条边。正方形展示了如何用一个向量场来表示整条边。

::: example ex:fper-square (正方形的向量场)
设$Q = (-1, 1)^2$和$0 < \delta < 1$。由@prop:fper-lipschitz可知其周长为$8$，所以任何满足$|X| \le 1$的向量场给出的值不超过$8$。在角点处，连续向量场不可能同时等于两个法向量。设$f$为奇函数，它在$[0, 1 - \delta]$上为$0$，线性增长到在$1$处取$1$，再线性下降到在$1 + \delta$处取$0$，之后$f = 0$。设$g$为偶函数，它在$[0, 1 - \delta]$上为$1$，线性下降到在$1$处取$0$，之后为$0$。向量场
$$ X(x, y) = \big( f(x) g(y), \ f(y) g(x) \big) $$
是紧支撑的利普希茨函数。对于$s = |f(x)|$和$t = |f(y)|$，且$|x|, |y| \le 1$，我们有$g(x) = 1 - s$和$g(y) = 1 - t$。所以$|X| \le s(1 - t) + t(1 - s) \le 1$，而在$Q$之外，估计也不更难。在边$x = 1$上，有$X \cdot \nu = g(y)$，且$\int_{-1}^1 g = 2 - \delta$。因此
$$ \int_Q \operatorname{div} X \, dx = 4(2 - \delta) = 8 - 4\delta . $$
这趋近于 $8 = P(Q)$。@fig:fper-field展示了 $\delta = 0.3$ 的场。
:::

::: figure fig:fper-field {fig=n20-fper-field width=0.95}
（a）$\delta = 0.3$时@ex:fper-square的向量场。它在边上近似为外法向，在角点处为$0$。（b）右侧边上$X \cdot \nu$的部分。
:::

在线上除了预期的集合外，没有其他集合。

::: proposition prop:fper-line (直线的情形)
设$I$为一个开区间。集合$E \subset I$在$I$中具有局部有限周长，当且仅当，除去零测集后，它是由以下类型的正长度区间组成的并集。每个$I$的紧子集只包含这些区间的有限多个端点。对于互不相交且没有公共端点的区间，$P(E; I)$是$I$中的端点个数。
:::

::: proof
由@prop:fper-lipschitz可知，这样的并集具有所述的周长。反过来，设$E$具有局部有限周长且$a \in I$。设$F(x) = D1_E((a, x])$，其中$x \ge a$；且$F(x) = -D1_E((x, a])$，其中$x < a$。如同@ex:fper-cantor所示，$F$的导数为$D1_E$。所以$1_E - F$具有弱导数$0$，由@prop:esb-constant可知它几乎处处是一个常数$k$。函数$F + k$右连续，并且几乎处处为$0$或$1$。所以它只取$0$和$1$两个值。不连续的点是这样的点$x$：$|D1_E(\{x\})| = 1$。每个紧集中只有有限多个这样的点。在这些点之间，函数是常数。
:::

## 下半连续性

::: proposition prop:fper-semicontinuous (下半连续性)
设$u_h \to u$在$L^1_{\mathrm{loc}}(U)$中。则对每一个开集$V \subset U$
$$ |Du|(V) \le \liminf_{h \to \infty} |Du_h|(V) . $$ {#eq:fper-lsc}
特别地，若$E_h \to E$在$L^1_{\mathrm{loc}}(U)$中，则$P(E; U) \le \liminf_h P(E_h; U)$。若对每个$V \Subset U$还有$\sup_h |Du_h|(V) < \infty$，则$Du_h \to Du$作为$U$上的测度弱*收敛。
:::

::: proof
设 $X \in C_c^\infty(V; \mathbb{R}^n)$与$|X| \le 1$。函数 $\operatorname{div} X$有界且具有紧支集。所以
$$ \int_V u \operatorname{div} X \, dx = \lim_{h \to \infty} \int_V u_h \operatorname{div} X \, dx \le \liminf_{h \to \infty} |Du_h|(V) . $$
对$X$取上确界。对于最后一句话，设$\varphi \in C_c(U; \mathbb{R}^n)$的支撑集在$V \Subset U$内，且设$X \in C_c^\infty(V; \mathbb{R}^n)$。由第一步得$\int X \cdot dDu_h \to \int X \cdot dDu$。$\varphi$和$X$对这些测度的积分之差至多为$\sup |\varphi - X| \cdot \sup_h |Du_h|(V)$，而且我们可以选择$X$，使$\sup |\varphi - X|$任意小。
:::

这就是我们要求的@sec:fper-opening中的性质。对于像素集合$P(E_h) \to 8r$和$P(D) = 2\pi r$，法向量$\nu_{E_h}$在四个方向之间跳跃。在测度$D1_{E_h}$的弱*极限下，一部分长度会相互抵消。

*磨光。* 我们经常使用下面的估计。设$u_\varepsilon = u * \rho_\varepsilon$，其中磨光核$\rho_\varepsilon$的支撑集在$\overline{B}(0, \varepsilon)$内，且$\rho_\varepsilon(-z) = \rho_\varepsilon(z)$。设$V$的$\varepsilon$-邻域$V_\varepsilon$位于$U$内。则
$$ \int_V |\nabla u_\varepsilon| \, dx \le |Du|(V_\varepsilon) . $$ {#eq:fper-mollified}
对于$X \in C_c^\infty(V; \mathbb{R}^n)$，若$|X| \le 1$，则$\int u_\varepsilon \operatorname{div} X = \int u \operatorname{div} (X * \rho_\varepsilon)$。向量场$X * \rho_\varepsilon$的支撑集在$V_\varepsilon$内，长度至多为$1$。

::: check chk:fper-definition
1. $D1_E$在$\mathbb{R}$中对于$E = (0, 1) \cup (1, 2)$是什么，以及$P(E)$是什么？
2. 对于$u \in C_c^1(U)$，$X$应指向哪个方向，才能使$\int u \operatorname{div} X$近似为$\int |\nabla u|$？
3. 找出满足$E_h \to E$和$P(E_h) \to \infty$的集合$E_h$，其中$P(E) < \infty$。
:::
