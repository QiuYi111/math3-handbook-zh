---
title: 再次使用余面积公式
---

一个函数有许多超水平集$\{u > t\} = \{ x \in U : u(x) > t \}$。对于利普希茨函数，@thm:arco-coarea说明水平集面积的积分等于$\int |\nabla u|$。对于BV函数，水平集可能性质很差，但超水平集的周长仍具有正确的积分。

取$\mathbb{R}^2$上的锥 $u(x) = \max(1 - |x|, 0)$。其梯度在单位圆盘上的长度为 $1$，因此$|Du|(\mathbb{R}^2) = \pi$。当 $0 \le t < 1$ 时，集合 $\{u > t\}$ 是半径为 $1 - t$ 的圆盘；当 $t \ge 1$ 时，它是空集；当 $t < 0$ 时，它是整个平面。所以$\int_{-\infty}^\infty P(\{u > t\}) \, dt = \int_0^1 2\pi (1 - t) \, dt = \pi$。@fig:fper-coarea给出了另一个函数，并展示了它的四个超水平集。

::: figure fig:fper-coarea {fig=n20-fper-coarea width=0.95}
一条直线上的函数和一个平面上的函数。（a）$u$及其四个水平层。对每个水平层，$\{u > t\}$的周长等于端点的个数。（b）$e^{-|x - p|^2} + e^{-|x + p|^2}$的四个超水平集，其中$p = (1.2, 0)$，并给出它们的周长。
:::

::: theorem thm:fper-coarea (BV函数的余面积公式)
设 $u \in L^1_{\mathrm{loc}}(U)$。函数 $t \mapsto P(\{u > t\}; U)$取值于 $[0, \infty]$，且
$$ |Du|(U) = \int_{-\infty}^\infty P(\{u > t\}; U) \, dt . $$ {#eq:fper-coarea}
两边都可能为$\infty$。若$|Du|(U) < \infty$，则几乎对每个集合$\{u > t\}$在$U$中都有有限周长；并且对每个博雷尔集$B \subset U$
$$ |Du|(B) = \int_{-\infty}^\infty P(\{u > t\}; B) \, dt . $$ {#eq:fper-coarea-borel}
:::

不等式$\le$来自分层蛋糕公式。对于另一个不等式，我们知道光滑函数的结果，并通过严格逼近取极限。

::: proof
设 $E_t = \{u > t\}$。

*第一步：可测性。* 我们证明：可数多个向量场就足以对所有$t$在$P(E_t; U)$的定义中取上确界。设$K_1 \subset K_2 \subset \dots$为紧集，使得$U$的任一紧子集都包含在其中一个紧集里。满足$|X| \le 1$且支撑在$K_i$中的$C_c^\infty(U; \mathbb{R}^n)$中的向量场，在范数$\sup |X| + \sup |\nabla X|$下构成可分度量空间，因为它是可分空间的子集。设$\mathcal{D}$为对所有$i$的可数稠密子集的并。若在此范数下$X_k \to X$且支撑在$K_i$中，则$\int_{E_t} \operatorname{div} X_k \to \int_{E_t} \operatorname{div} X$。因此$P(E_t; U) = \sup_{X \in \mathcal{D}} \int_{E_t} \operatorname{div} X$。对每个$X$，由托内利定理（@thm:fub-tonelli），该积分是$t$的可测函数，因为$\{ (x, t) : u(x) > t \}$是可测的。

*第二步：$\le$。* 我们有$u(x) = \int_0^\infty 1_{E_t}(x) \, dt - \int_{-\infty}^0 (1 - 1_{E_t}(x)) \, dt$。设$X \in C_c^\infty(U; \mathbb{R}^n)$，其中$|X| \le 1$。则$\int_U \operatorname{div} X = 0$，且由富比尼定理可得
$$ \int_U u \operatorname{div} X \, dx = \int_{-\infty}^\infty \int_{E_t} \operatorname{div} X \, dx \, dt \le \int_{-\infty}^\infty P(E_t; U) \, dt . $$
这一步成立是因为$\int |u| |\operatorname{div} X| < \infty$。对$X$取上确界。若$|Du|(U) = \infty$，则右端也为$\infty$，且@eq:fper-coarea成立。

*第三步：光滑函数。* 设$u \in C^\infty(U)$。由萨德定理（@thm:pou-sard），对几乎每个$t$，不存在满足$u(x) = t$且$\nabla u(x) = 0$的点。对这样的$t$，隐函数定理（@thm:bder-implicit-function）表明，在$\{u = t\}$的每一点附近，开集$E_t$是某个光滑图像的一侧。同时$U \cap \partial E_t = \{u = t\}$。因此由@prop:fper-lipschitz得$P(E_t; U) = \mathcal{H}^{n-1}(\{u = t\})$。对紧集$K \subset U$，设$\chi \in C_c^\infty(U)$在$K$上等于$1$，并把@thm:arco-coarea应用于$K$上的$\chi u$。令$K$递增到$U$。我们得到
$$ \int_U |\nabla u| \, dx = \int_{-\infty}^\infty \mathcal{H}^{n-1}(\{u = t\}) \, dt = \int_{-\infty}^\infty P(E_t; U) \, dt . $$

*第四步：$\ge$。* 设$|Du|(U) < \infty$，并设$u_h$如@thm:fper-approximation所述。固定$x$。使得$u_h(x) > t$与$u(x) > t$恰有一个成立的数$t$构成一个长度为$|u_h(x) - u(x)|$的区间。所以
$$ \int_{-\infty}^\infty \big| \{u_h > t\} \Delta E_t \big| \, dt = \int_U |u_h - u| \, dx \to 0 . $$ {#eq:fper-layer-difference}
对几乎每个$t$，存在子列$|\{u_h > t\} \Delta E_t| \to 0$。由@prop:fper-semicontinuous和法图引理（@thm:mct-fatou）
$$ \int_{-\infty}^\infty P(E_t; U) \, dt \le \liminf_{h \to \infty} \int_{-\infty}^\infty P(\{u_h > t\}; U) \, dt = \lim_{h \to \infty} \int_U |\nabla u_h| \, dx = |Du|(U) . $$

*第五步：博雷尔集。* 设$|Du|(U) < \infty$。则@eq:fper-coarea对$U$的每个开子集成立，所以@eq:fper-coarea-borel对开集成立。博雷尔集$B$的类满足：其右端在$t$中可测，且公式成立；这个类包含开集。它对差集$B' \setminus B$（其中$B \subset B'$）和对递增并封闭，因为所有数都是有限的。所以它包含所有博雷尔集。
:::

该公式给出了给定集合附近光滑集合：我们对$1_E$进行平滑处理，并选取一个合适的水平。

::: corollary cor:fper-smooth-sets (靠近一个集合的光滑集合)
设 $E \subset \mathbb{R}^n$，并满足 $|E| < \infty$ 和 $P(E) < \infty$。存在有界开集 $E_h$，其边界属于类 $C^\infty$，或为空集，使得 $|E_h \Delta E| \to 0$ 和 $P(E_h) \to P(E)$。
:::

::: proof
设$\chi_R(x) = \chi(\frac xR)$，其中$\chi \in C_c^\infty(\mathbb{R}^n)$满足$0 \le \chi \le 1$，且$\chi = 1$在$B(0, 1)$上成立。对$u_\varepsilon = 1_E * \rho_\varepsilon$，由@eq:fper-mollified得$\int |\nabla u_\varepsilon| \le P(E)$。所以$w = \chi_R u_\varepsilon$满足
$$ \int |\nabla w| \, dx \le P(E) + \frac{\sup |\nabla \chi|}{R} |E| . $$
取$R = \frac{1}{\varepsilon}$并令$\varepsilon \to 0$，可得$w_h \in C_c^\infty(\mathbb{R}^n)$，其取值在$[0, 1]$中，满足$\int |w_h - 1_E| \to 0$和$\limsup_h \int |\nabla w_h| \le P(E)$。令$\delta_h \in (0, \frac12)$趋于$0$，慢到使$\frac{1}{\delta_h} \int |w_h - 1_E| \to 0$成立。由@thm:fper-coarea
$$ \int_{\delta_h}^{1 - \delta_h} P(\{w_h > t\}) \, dt \le \int |\nabla w_h| \, dx . $$
因此，我们可以选取 $t_h \in (\delta_h, 1 - \delta_h)$，使得 $(1 - 2\delta_h) P(\{w_h > t_h\}) \le \int |\nabla w_h|$不是 $w_h$的临界值。集合 $E_h = \{w_h > t_h\}$是有界且开的。它的边界为空或属于类 $C^\infty$，如上步3所述。在 $E_h \Delta E$的每一点处有 $|w_h - 1_E| \ge \delta_h$，所以 $|E_h \Delta E| \le \frac{1}{\delta_h} \int |w_h - 1_E| \to 0$。故得 $\limsup_h P(E_h) \le P(E)$，而 @prop:fper-semicontinuous给出了下界。
:::

这给出了对所有集合的不等式。其常数不是最优的。第七章找出最优常数。

::: corollary cor:fper-isoperimetric (体积与周长)
设$n \ge 2$且$E \subset \mathbb{R}^n$，其中$|E| < \infty$。则
$$ |E|^{(n-1)/n} \le \frac{1}{2 \sqrt n} \, P(E) . $$ {#eq:fper-isoperimetric}
:::

::: proof
若$P(E) = \infty$，则无须证明。设$P(E) < \infty$，并设$E_h$为@cor:fper-smooth-sets中的集合。非空的$E_h$是利普希茨域，所以@prop:esm-isoperimetric和@prop:fper-lipschitz给出对$E_h$的不等式。当$E_h = \emptyset$时，该不等式为$0 \le 0$。现在令$h \to \infty$。
:::

::: check chk:fper-coarea
1. 对$u = 1_E$和$u = 3 \cdot 1_E$检验@eq:fper-coarea。
2. 为什么在@cor:fper-smooth-sets的证明中，水平$t_h$必须远离$0$和$1$？
3. 对$n = 1$和$0 < |E| < \infty$，@eq:fper-isoperimetric说的是什么？它成立吗？
:::
