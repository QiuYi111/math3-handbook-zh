---
title: 广义解（分布意义下的解）
---

公式$u(x, t) = g(x - bt)$对任意函数$g$都有意义。对于边缘清晰的云团，$g$是一个集合的示性函数。这时$u$在边缘处没有导数，@eq:pfo-constant无法在那里验证。但物理意义与之前相同：云团以速度$b$运动。

一种办法是不对$u$求导，而去检验方程。设$\psi$是$\mathbb{R}^n \times [0, \infty)$上的$C^1$类函数，且具有紧支集；它在$t = 0$处的值不必为$0$。设$u$是@eq:pfo-constant的$C^1$类解。将方程乘以$\psi$，并对每个变量分部积分。唯一的边界项来自$t = 0$：
$$ \int_0^\infty \int_{\mathbb{R}^n} u \, (\psi_t + b \cdot \nabla \psi) \, dx \, dt + \int_{\mathbb{R}^n} g(x) \psi(x, 0) \, dx = 0 . $$ {#eq:pfo-integrated}
现在所有导数都在$\psi$上。当$u$和$g$局部可积时，方程有意义。如果对每个这样的$\psi$，@eq:pfo-integrated都成立，我们就说$u$在积分意义下满足输运方程，初值为$g$。

::: proposition prop:pfo-integrated (粗糙的初始值) {lean="none: Mathlib has no weak solutions of the transport equation tested against C1 functions with compact support"}
设$b \in \mathbb{R}^n$，并设$g$在$\mathbb{R}^n$上局部可积。那么$u(x, t) = g(x - bt)$对$\mathbb{R}^n \times [0, \infty)$上的每个紧支集$C^1$类函数$\psi$都满足@eq:pfo-integrated。反过来，如果$u$在$\mathbb{R}^n \times [0, \infty)$上局部可积，且对所有这样的$\psi$都满足@eq:pfo-integrated，那么$u(x, t) = g(x - bt)$对几乎每个$(x, t)$都成立。
:::

::: proof
随波逐流：设$v(y, t) = u(y + bt, t)$，$\eta(y, t) = \psi(y + bt, t)$。那么在点$(y + bt, t)$处有$\eta_t = \psi_t + b \cdot \nabla \psi$。映射$(y, t) \mapsto (y + bt, t)$是线性的，行列式为$1$，所以@eq:pfo-integrated变成
$$ \int_0^\infty \int_{\mathbb{R}^n} v(y, t) \, \eta_t(y, t) \, dy \, dt + \int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy = 0 . $$ {#eq:pfo-moving-frame}
当$\psi$取遍所有紧支集的$C^1$类函数时，$\eta$也取遍所有这类函数。由于当$t$很大时$\eta$为$0$，我们有$\int_0^\infty \eta_t \, dt = -\eta(y, 0)$。由富比尼定理（@thm:fub-fubini）
$$ \int_0^\infty \int_{\mathbb{R}^n} g(y) \eta_t(y, t) \, dy \, dt = -\int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy . $$
所以@eq:pfo-moving-frame对$v(y, t) = g(y)$成立。这是第一个结论。

反过来，设$u$满足@eq:pfo-integrated，且设$w(y, t) = v(y, t) - g(y)$。后两个方程给出$\iint w \, \eta_t = 0$对所有$\eta$成立。设$\chi$为在$\mathbb{R}^n \times (0, \infty)$内具有紧支集的$C^1$函数。函数$\eta(y, t) = -\int_t^\infty \chi(y, s) \, ds$属于类$C^1$，且在$\mathbb{R}^n \times [0, \infty)$内具有紧支集，且$\eta_t = \chi$。因此$\iint w\chi = 0$对所有这样的$\chi$成立。

这说明 $w = 0$ 几乎处处成立。设 $K \subset \mathbb{R}^n \times (0, \infty)$ 为紧集，且设 $K' \subset \mathbb{R}^n \times (0, \infty)$ 为一个紧集，包含所有距离 $K$ 不超过 $\delta$ 的点，其中 $\delta > 0$ 为某个常数。设 $w_0 = w$ 在 $K'$ 上，其余地方为 $0$，这是一个可积函数。对于一个满足 $\varepsilon < \delta$ 的光滑函数核 $(\zeta_\varepsilon)$ 及一点 $p \in K$，其卷积 $w_0 * \zeta_\varepsilon(p)$ 等于 $\iint w\chi$ 且满足 $\chi(q) = \zeta_\varepsilon(p - q)$，因此它等于 $0$。由 @prop:lsp-mollify 可得 $w_0 * \zeta_\varepsilon \to w_0$ 在 $L^1$ 中成立，因此 $w = 0$ 几乎处处在 $K$ 上成立。可数多个集合 $K$ 覆盖 $\mathbb{R}^n \times (0, \infty)$。因此 $v(y, t) = g(y)$ 几乎处处成立，即为 $u(x, t) = g(x - bt)$。
:::

所以，对每个$g$，积分方程在相差一个测度为$0$的集合的意义下恰有一个解。若$g$是$C^1$类函数，它就是@prop:pfo-constant的解。设$g$属于$L^p(\mathbb{R}^n)$，且$1 \le p < \infty$。则范数$\lVert u(\cdot, t) \rVert_p$保持不变，并且在$t \to 0$时，有$u(\cdot, t) \to g$在$L^p$中成立。这是因为平移在$L^p$中是连续的（@prop:lsp-translation）。

::: example ex:pfo-jump (跳跃以速度$b$移动)
设$n = 1$，并设$g = 1$对$x < 0$成立、设$g = 0$对$x > 0$成立。由@prop:pfo-integrated可知，解在$x < bt$时为$1$，在$x > bt$时为$0$。跳跃能按另一速度$s$移动吗？设$u = 1$在$x < st$上成立，并设$0$在$x > st$上成立。在跳跃附近的区间$[\alpha, \beta]$中，其中的量$\int_\alpha^\beta u \, dx = st - \alpha$以速率$s$增长。左端的流入带来$b \cdot 1$，右端没有流出。因此平衡要求$s = b$，命题说的也是这个。
:::

初始值的跳跃保持相同的大小，拐点仍为拐点。该方程不会使任何量变得平滑，与第五章的热方程相反。

对于像$u_t + uu_x = 0$这样的非线性方程，也可以写出一个积分方程，该方程源自平衡定律$u_t + (\frac12 u^2)_x = 0$。它使得解在时间$T$的@thm:pfo-breaking之后继续存在，并出现跃变。但此时解的唯一性失效，需要附加条件来选择一个解。第十章讨论这个问题。

::: check chk:pfo-generalized
1. 设 $g(x) = |x|$在 $\mathbb{R}$上。$u(x, t) = g(x - bt)$在通常意义下满足 @eq:pfo-constant的集合是哪个？
2. 计算@eq:pfo-integrated在$n = 1$、$b = 0$、$u = 1$和$g = 0$中的左侧值。哪一个$\psi$表明$u$在此$g$下不是解？
3. 设$g_k \to g$一致成立，其中$g_k \in C^1(\mathbb{R}^n)$。证明初值为$g_k$的解一致收敛到$g(x - bt)$。
:::
