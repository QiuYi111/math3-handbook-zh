---
title: 答案与解法
---

## 检查题的答案

::: answer chk:edq-opening
1. 该函数没有紧支集。分部积分中会出现边界项，而这些边界项在这里不等于$0$。
2. $\Delta u = -5u$且$\int u^2 \, dx = \pi^2$，所以右边是$25 \pi^2$。左边，$\partial_{11} u$和$\partial_{22} u$的平方分别给出$\pi^2$和$16 \pi^2$，混合导数$2 \cos x \cos 2y$给出$2 \cdot 4 \pi^2$。总和为$25 \pi^2$。该函数是周期的，所以相对两侧的边界项相互抵消。
3. 不行。$u' = \frac qA$，其中常数$q \ne 0$，且在$0$附近，导数$u''$的大小为$\frac{|q|}{2 \sqrt{|x|}}$。它的平方不可积。
:::

::: answer chk:edq-quotients
1. $D^h u(x) = 2x + h$，极限是$2x$。
2. 所有开集$V \subset U$，包括$V = U$。
3. 在最后一步。对于$p > 1$，我们有$p' < \infty$，所以检验函数在$L^{p'}$中稠密，且$L^{p'}$上的每个有界泛函都是$L^p$中的一个函数。
4. 是。证明中取极限$h \to 0$，用一个序列就够了。
:::

::: answer chk:edq-caccioppoli
1. $\zeta^2 (u - m)$在$H^1$中，并且在$B_R$中有紧支集，因此它属于$H_0^1(B_R)$。函数$u - m$不必在$\partial B_R$上是$0$的。
2. $u$在$B_R$上的平均值。
3. $\int |\nabla u_k|^2 \, dx = \int_{\partial B_1} u_k \, \partial_r u_k \, dS = k \int_0^{2\pi} \cos^2 k\theta \, d\theta = \pi k$，因为$u_k$是调和的。
:::

::: answer chk:edq-interior
1. 对$n = 3$成立：在每个球上有$u \in H^2$，且$H^2 \subset C^{0,1/2}$。对$n = 4$，我们处在@thm:esm-embedding的极限情形$kp = n$。此时$u$属于一切$L^q$，只要在球上$q < \infty$，但不一定连续。
2. 在@eq:edq-main式右边第二项中的界$|D_k^h A| \le K$。
3. $f$属于$L^2$，但不属于$H^1$。所以在每个较小的圆盘上得到$u \in H^2$。每个开半平面中$f$是光滑的，所以$u$在那里是光滑的。
4. 第二个函数没有紧支集，因此不是允许的检验函数。
:::

::: answer chk:edq-boundary
1. 平移会移动平坦的一侧。平移后的函数在那里不再是$0$，而且对$h$的一个符号，它在平坦一侧附近没有定义。
2. $D\Phi^{-1} = \begin{pmatrix} 1 & 0 \\ -y_1 & 1 \end{pmatrix}$，所以$\tilde A = \begin{pmatrix} 1 & -y_1 \\ -y_1 & 1 + y_1^2 \end{pmatrix}$。在$y_1 = 0$处它是单位矩阵。
3. $\tilde A$必须是利普希茨的，而$u = w \circ \Phi^{-1}$的链式法则需要$\Phi^{-1}$的二阶导数有界。$\psi$的梯度是利普希茨的，这就足以满足两者。
4. 对一切$\gamma < 1$成立，因为$H^2(U) \subset C^{0,\gamma}(\bar U)$在平面上成立。
:::

::: answer chk:edq-classical
1. 是：$u = \frac{1}{2\pi^2} \sin \pi x_1 \sin \pi x_2$。角点会给大多数数据带来麻烦，但不是所有数据都麻烦。
2. $u = \frac14 (1 - |x|^2)$，是一个多项式。
3. 证明在$U$内减去$G$，且$LG$必须在边界上光滑。对光滑边界，$\partial U$上的每个光滑函数都有这样的延拓。
:::

::: answer chk:edq-corners
1. 这个区域在孔的角落处有角度$\frac{3\pi}{2}$，因此最小的指数是$\frac23$。在六边形的角落处是$\frac32$。
2. 对$\alpha \ge 1$，梯度有界，所有$p$都允许。对$\alpha < 1$，需要$p(1 - \alpha) < 2$。二阶导数的大小为$r^{\alpha - 2}$，其中$\alpha \ne 1$。对$\alpha < 2$的情形，当$\alpha \ne 1$时，需要$p < \frac{2}{2 - \alpha}$。对$\alpha \ge 2$，所有$p$都允许。
3. $\Delta v = -2n$，$|D^2 v|^2 = 4n$，$\partial_\nu v = -2$，且$H = n - 1$。用$|\partial B_1| = n |B_1|$乘两边，两边都等于$4n^2 |B_1|$。
4. 函数$s$在$S_\omega$的边界附近不为零。若将它乘以$\eta$，拉普拉斯就不再是$0$。此外，$\eta s \notin H^2$，而该恒等式需要$H_0^2$。
:::

::: answer chk:edq-fem
1. $\alpha = \frac12$。所以收敛阶在能量范数中是$\frac12$，在$L^2$中是$1$。每个$g > 2$都能修复它。
2. 第一个界需要$u$，第二个界需要$z$。
3. $z$ 仍有右端 $e \in L^2(U)$。因此 $\lVert e \rVert \le C h \lVert \nabla e \rVert$。$L^2$ 中的误差与能量误差只差一个因子 $h$，尽管能量误差本身可能根本没有阶。
:::

## 练习解答

::: solution exr:edq-square-root
当 $x \ge 0$ 时，商为 $2x + h$；当 $x \le -h$ 时，商为 $-2x - h$。当 $x = -\tau h$ 且 $0 < \tau < 1$ 时，商为 $h ((1 - \tau)^2 + \tau^2)$，它与 $2|x| = 2 \tau h$ 之差为 $h (1 - 4\tau + 2\tau^2)$。所以处处有 $|D^h u - 2|x|| \le h$。弱二阶导数为 $2 \operatorname{sign} x$。它有界，因此在每个有界区间上 $u \in H^2$，而 $u$ 不属于 $C^2$ 类。
:::

::: solution exr:edq-angles
每个 $k$ 阶导数的大小为 $r^{\alpha - k}$，带因子 $\alpha (\alpha - 1) \cdots (\alpha - k + 1)$。梯度在 $0$ 处连续，其中 $\alpha \ge 1$，即 $\omega \le \pi$。若 $2(\alpha - 3) > -2$，即 $\alpha > 2$ 或 $\omega < \frac\pi2$，或者因子为 $0$，则三阶导数的平方可积。因子在 $\alpha = 1$ 和 $\alpha = 2$ 处为 $0$：$s = x_2$ 和 $s = 2 x_1 x_2$。所以对 $\omega \le \frac\pi2$ 和 $\omega = \pi$，有 $s \in H^3$。
:::

::: solution exr:edq-saddle
$|\nabla u|^2 = 4 |x|^2$，所以左边是 $4 \int_0^r 2\pi t^3 \, dt = 2 \pi r^4$。取 $u = |x|^2 \cos 2\theta$ 得 $\int_{B_{2r}} u^2 \, dx = \pi \int_0^{2r} t^5 \, dt = \frac{32}{3} \pi r^6$。对于 $A = I$，常数为 $17$，所以右边是 $\frac{544}{3} \pi r^4$。它大了 $\frac{272}{3} \approx 91$ 倍。
:::

::: solution exr:edq-line
对所有检验函数 $\varphi$，弱方程 $\int_0^1 u' \varphi' \, dx = \int_0^1 f \varphi \, dx$ 就是 $(u')' = -f$ 的定义。由于 $u'$ 和 $f$ 属于 $L^2(0, 1)$，有 $u' \in H^1(0, 1)$。

对 $f = x^{-1/4}$ 积分两次得 $u = -\frac{16}{21} x^{7/4} + c x$，再由 $u(1) = 0$ 得 $u = \frac{16}{21} ( x - x^{7/4} )$。函数 $u'' = -x^{-1/4}$ 无界，所以 $u \notin C^2[0, 1]$。
:::

::: solution exr:edq-fourier
$D_k^h u$ 的傅里叶变换是 $m_h \hat u$，其中 $m_h(\xi) = \frac1h ( e^{2\pi i h \xi_k} - 1 )$。当 $h \to 0$ 时，有 $|m_h(\xi)| \le 2\pi |\xi_k|$ 和 $m_h(\xi) \to 2\pi i \xi_k$。由普朗歇尔定理和法图引理
$$ \int |2\pi \xi_k|^2 \, |\hat u|^2 \, d\xi \le \liminf_j \int |m_{h_j}|^2 \, |\hat u|^2 \, d\xi = \liminf_j \lVert D_k^{h_j} u \rVert^2 \le K^2 . $$
所以 $2\pi i \xi_k \hat u \in L^2$。它是弱导数 $\partial_k u$ 的变换，范数至多为 $K$。若 $\partial_k u \in L^2$，则 $|2\pi \xi_k|^2 |\hat u|^2$ 可积并控制 $|m_h|^2 |\hat u|^2$。所以由控制收敛定理得 $\lVert D_k^h u \rVert \to \lVert \partial_k u \rVert$。
:::

::: solution exr:edq-rectangle
*有限和。* 设 $v = \sum c_{jk} \sin \frac{j\pi x_1}{a} \sin \frac{k\pi x_2}{b}$ 为有限和，令 $p = \frac{j\pi}{a}$，$q = \frac{k\pi}{b}$。正弦的乘积彼此正交，$\partial_{12} v$ 中余弦的乘积也彼此正交。它们的范数平方都是 $\frac{ab}{4}$。所以
$$ \int_U |D^2 v|^2 \, dx = \frac{ab}{4} \sum c_{jk}^2 ( p^4 + 2 p^2 q^2 + q^4 ) = \frac{ab}{4} \sum c_{jk}^2 (p^2 + q^2)^2 = \int_U (\Delta v)^2 \, dx . $$

*极限。* 设 $f = -\Delta u \in L^2(U)$。正弦的乘积构成完备正交系，所以正弦级数的部分和 $f_N$ 在 $L^2(U)$ 中收敛到 $f$。把 $f_N$ 的系数除以 $p^2 + q^2$，得到有限和 $v_N$，满足 $-\Delta v_N = f_N$。对 $v_N - v_M$ 应用第一部分，再由 @eq:ewk-estimate-zero，可知它们在 $H^2(U)$ 中构成柯西序列。极限 $v \in H^2(U) \cap H_0^1(U)$ 满足 $-\Delta v = f$。弱解唯一，所以 $v = u$。恒等式在取极限后仍成立。
:::

::: solution exr:edq-liouville
设 $|u| \le M$。$u$ 的所有导数都是调和的。对调和函数 $v$，不等式 @eq:edq-caccioppoli 给出 $\int_{B_r} |\nabla v|^2 \, dx \le \frac{17}{r^2} \int_{B_{2r}} v^2 \, dx$。我们把它用 $k$ 次：先用 $k - 1$ 阶的导数，最后用最大球内的 $u$。
$$ \int_{B_r} |D^k u|^2 \, dx \le \frac{C}{r^{2k}} \int_{B_{2^k r}} u^2 \, dx \le C' M^2 r^{n - 2k} . $$
取 $2k > n$，令 $r \to \infty$。则 $D^k u = 0$，所以 $u$ 是多项式。有界多项式是常数。
:::

::: solution exr:edq-lipschitz-wall
通量 $q = a u'$ 是常数，且 $1 = \int_0^1 u' \, dx = q \int_0^1 \frac{dx}{a} = 2 q \ln \frac32$。所以 $u' = \frac{q}{a}$，其中 $q = 1.233$。它满足利普希茨条件，所以 $u \in H^2(0, 1)$。有 $u'' = -\frac{q a'}{a^2}$，在 $x < \frac12$ 时为 $\frac{q}{a^2}$，在 $x > \frac12$ 时为 $-\frac{q}{a^2}$。在 $x = \frac12$ 处，它从 $q$ 跳到 $-q$。所以 $u$ 不属于 $C^2$ 类，且 $u''$ 在 $L^2$ 中没有弱导数。

这个例子完善了 @thm:edq-interior-smooth：对 $u \in H^3$，利普希茨系数不够，尽管 $f = 0$。
:::

::: solution exr:edq-neumann
*第一部分。* 沿平面的平移把 $U$ 映到自身，所以 $v \in H^1(U)$，且对方向 $l$，@eq:edq-parts 在 $U$ 上成立。令 $w = D_l^h u$，方程给出
$$ \lVert \nabla w \rVert^2 + \lVert w \rVert^2 = -\int_U f \, D_l^{-h} w \, dx \le \lVert f \rVert \, \lVert \partial_l w \rVert \le \lVert f \rVert \, \lVert \nabla w \rVert , $$
其中用了 @eq:edq-easy。所以对所有 $h$ 有 $\lVert D_l^h \nabla u \rVert \le \lVert f \rVert$。由 @prop:edq-quotients 得 $\partial_l \nabla u \in L^2(U)$。它是这些商的弱极限，所以范数至多为 $\lVert f \rVert$。

*第二部分。* 对检验函数，方程在弱意义下为 $-\Delta u + u = f$。所以 $\partial_{nn} u = u - f - \sum_{l < n} \partial_{ll} u \in L^2(U)$，且 $u \in H^2(U)$。现在设 $v$ 是 $C_c^\infty(\mathbb{R}^n)$ 中某函数在区域上的限制。在包含 $v$ 的支集、且平面一侧满足 $\nu = -e_n$ 的半球的条件下，由 @cor:esb-green，
$$ \int_U f v \, dx = \int_U (\nabla u \cdot \nabla v + u v) \, dx = \int_U (-\Delta u + u) v \, dx - \int_{\partial U} v \, \partial_n u \, dS . $$
所以对所有这样的 $v$，$\int_{\partial U} v \, \partial_n u \, dS = 0$，且在 $\partial U$ 上 $\partial_n u = 0$。
:::

::: solution exr:edq-hole
*第一部分。* 设 $Q = B_{2\rho} \setminus \bar B_\rho$。取 $m = u_Q$，由 @prop:edq-caccioppoli 的最后一句得 $\int_{B_\rho} |\nabla u|^2 \, dx \le \frac{C}{\rho^2} \int_Q |u - u_Q|^2 \, dx$。对 $n \ge 2$，环域 $Q$ 是连通的利普希茨域。由 @thm:esm-poincare-wirtinger 和尺度变换，最后一项积分至多为 $C' \rho^2 \int_Q |\nabla u|^2 \, dx$，其中 $C'$ 只依赖于 $n$。

*第二部分。* 设 $\varphi(\rho) = \int_{B_\rho} |\nabla u|^2 \, dx$。相加后得 $(1 + C_1) \, \varphi(\rho) \le C_1 \, \varphi(2\rho)$。所以 $\varphi(\rho) \le \vartheta \, \varphi(2\rho)$，其中 $\vartheta = \frac{C_1}{1 + C_1} < 1$。记 $\vartheta = 2^{-2\alpha}$。对 $r \le R$，取 $k \ge 0$，使 $2^{-k-1} R < r \le 2^{-k} R$。于是
$$ \varphi(r) \le \varphi(2^{-k} R) \le \vartheta^k \varphi(R) = 2^{-2\alpha k} \varphi(R) \le \Big( \frac{2r}{R} \Big)^{2\alpha} \varphi(R) . $$
所以 $C = 2^{2\alpha} = \frac1\vartheta$。当 $\frac{a_1}{a_0}$ 大时，指数 $\alpha$ 小。
:::

::: solution exr:edq-curvature-neumann
在 @lem:edq-curvature 的证明中，只有边界项改变。设 $\tau$ 为单位切向量。则 $\partial_\tau \nu = H \tau$：对半径为 $R$ 的圆盘，两边都是 $\frac1R \tau$。现在在 $\partial U$ 上 $\nabla v = (\partial_\tau v) \, \tau$，所以
$$ X \cdot \nu = \Delta v \, \partial_\nu v - (D^2 v) \nabla v \cdot \nu = -\partial_\tau v \, (D^2 v) \tau \cdot \nu . $$
沿边界对 $\nabla v \cdot \nu = 0$ 求导：$(D^2 v) \tau \cdot \nu + \nabla v \cdot H \tau = 0$。所以 $(D^2 v) \tau \cdot \nu = -H \, \partial_\tau v$ 且 $X \cdot \nu = H (\partial_\tau v)^2$。

在光滑凸域中，对在 $\bar U$ 上属于 $C^3$ 类的诺伊曼问题解，有 $\lVert D^2 v \rVert \le \lVert \Delta v \rVert$ 成立。同 @thm:edq-convex 中一样，可以期望所有凸域都有 $H^2$，而这是对的。
:::

::: solution exr:edq-mixed
函数 $r^\beta g(\theta)$ 是调和的，当且仅当 $g'' = -\beta^2 g$。由 $g(0) = 0$ 得 $g = \sin \beta\theta$，而 $g'(\omega) = 0$ 给出 $\cos \beta\omega = 0$。最小的 $\beta$ 是 $\frac{\pi}{2\omega}$。同 @prop:edq-corner 中一样，$r^\beta \sin \beta\theta \in H^2$ 当且仅当 $\beta \ge 1$，即 $\omega \le \frac\pi2$。

在一条直边上，$\omega = \pi$，$\beta = \frac12$。梯度按 $r^{-1/2}$ 增长，就像裂尖处一样，尽管边界根本没有角点。条件的变化严重得像有一条裂缝。
:::

::: solution exr:edq-drift
由 @thm:edq-interior 可知，对 $\rho < R$，$u \in H^2(B_\rho)$，且几乎处处有 $\Delta u = b \cdot \nabla u$。设 $\zeta \in C_c^\infty(B_R)$ 在 $B_{R/2}$ 上满足 $\zeta = 1$，且 $|\nabla \zeta| \le \frac CR$，$|\Delta \zeta| \le \frac{C}{R^2}$。设 $m$ 是 $u$ 在 $B_R$ 上的平均值，令 $w = \zeta (u - m)$。该函数在 $B_R$ 中紧支，所以 $w \in H_0^2(B_R)$，且
$$ \Delta w = \zeta \, b \cdot \nabla u + 2 \nabla \zeta \cdot \nabla u + (u - m) \, \Delta \zeta . $$
由 @cor:esm-sobolev-poincare 得 $\lVert u - m \rVert \le C R \lVert \nabla u \rVert$。所以由 @lem:ewk-hessian 给出
$$ \lVert D^2 u \rVert_{L^2(B_{R/2})} \le \lVert D^2 w \rVert = \lVert \Delta w \rVert \le \Big( M + \frac CR \Big) \lVert \nabla u \rVert_{L^2(B_R)} . $$

*例。* 对 $n = 1$ 和 $b = \operatorname{sign} x$，方程是 $u'' = b u'$，$u' = e^{|x|}$ 是解。于是 $u'' = \operatorname{sign}(x) \, e^{|x|}$ 在 $0$ 处跳跃，所以 $u \notin H^3$。
:::

::: solution exr:edq-plate
弱方程表示：对检验函数有 $\int_U w \, \Delta \varphi \, dx = \int_U f \varphi \, dx$，所以在分布意义下 $\Delta w = f$。设 $V \Subset W \Subset U$，并设 $w_\varepsilon = w * \rho_\varepsilon$。当 $\varepsilon$ 小时，它在 $\bar W$ 上光滑，且 $\Delta w_\varepsilon = f * \rho_\varepsilon$。在 $V \Subset W$ 上由 @eq:edq-interior 得
$$ \lVert w_\varepsilon \rVert_{H^2(V)} \le C \big( \lVert f * \rho_\varepsilon \rVert_{L^2(W)} + \lVert w_\varepsilon \rVert_{L^2(W)} \big) \le C ( \lVert f \rVert + \lVert w \rVert ) . $$
一个子列在 $H^2(V)$ 中弱收敛，其极限为 $w$。所以对每个 $V \Subset U$，有 $w \in H^2(V)$。现在 $u$ 是 $-\Delta u = -w$ 的弱解，而 @thm:edq-interior-smooth 取自 $k = 2$ 时给出 $u \in H^4(V)$。
:::

::: solution exr:edq-nirenberg
*第一部分。* 由乘积法则，$a(\zeta u, v) - a(u, \zeta v)$ 是两类项之和。第一类是 $\int a_{\alpha\gamma} \, \partial^\alpha u \, \eta \, \partial^\delta v \, dx$，其中 $|\delta| \le m - 1$，$\eta$ 是 $\zeta$ 的导数。它至多为 $C \lVert u \rVert_{H^m} \lVert v \rVert_{H^{m-1}}$。第二类是 $\int a_{\alpha\gamma} \, \eta \, \partial^\beta u \, \partial^\gamma v \, dx$，其中 $|\beta| \le m - 1$，$|\gamma| = m$。函数 $a_{\alpha\gamma} \, \eta \, \partial^\beta u$ 属于 $H_0^1(W)$，因为 $a_{\alpha\gamma}$ 是利普希茨的。所以可以把一个导数从 $v$ 移到它上面，界不变。最后 $a(u, \zeta v) = \int f \zeta v \, dx$ 至多为 $C \lVert f \rVert \, \lVert v \rVert_{H^{m-1}}$。

*第二部分。* 设 $z = D_k^h w$，$v = D_k^{-h} z$。当 $h$ 小时，两者在 $W$ 中都有紧支集。由 @eq:edq-parts 和 @lem:edq-rules 的规则1，
$$ -a(w, v) = \sum_{\alpha, \gamma} \int a_{\alpha\gamma}^h \, \partial^\alpha z \, \partial^\gamma z \, dx + \sum_{\alpha, \gamma} \int (D_k^h a_{\alpha\gamma}) \, \partial^\alpha w \, \partial^\gamma z \, dx . $$
变量的平移将第一个和式变为$a(z^{-h}, z^{-h})$，其中平移后的函数为$z^{-h}(x) = z(x - h e_k)$。由Gårding不等式，它至少为$c_0 \lVert z \rVert_{H^m}^2 - C_0 \lVert z \rVert^2$。第二个和式至多为$C \lVert w \rVert_{H^m} \lVert z \rVert_{H^m}$。由@eq:edq-easy、$\lVert v \rVert_{H^{m-1}} \le \lVert z \rVert_{H^m}$和$\lVert z \rVert \le \lVert \partial_k w \rVert \le C K$即得。结合第1部分
$$ c_0 \lVert z \rVert_{H^m}^2 \le C K \lVert z \rVert_{H^m} + C K^2 , $$
所以 $\lVert z \rVert_{H^m} \le C K$。

*第3部分。* 在$V$上取$\zeta = 1$。对$|\alpha| = m$对应的$\partial^\alpha w$应用@prop:edq-quotients，得到所有$\partial_k \partial^\alpha u$都属于$L^2(V)$。
:::

::: solution exr:edq-polygon
*第1部分。* 用$0$将$u$和$f$延拓到$r \ge 1$。于是$-\Delta u = f$在整个无界扇形内成立，因为在$r > \frac12$上有$u = 0$。函数$\sin \beta_j \theta$在$(0, \omega)$上正交。用$\varphi(r) \sin \beta_j \theta$乘方程并积分，得到$(r \partial_r)^2 u_j - \beta_j^2 u_j = -r^2 f_j$。对变量$t$，有$r \partial_r = \partial_t$和$\partial_t (e^t y_j) = e^t (\partial_t + 1) y_j$。两边除以$r$。此外还有$\int |f|^2 \, dx = \frac\omega2 \sum_j \int f_j^2 \, r \, dr = \frac\omega2 \sum_j \int g_j^2 \, dt$。

*第2部分。* 设$\tau$为傅里叶变换的变量，于是$\partial_t$变为$i\tau$。我们需要$\hat{\tilde y}_j = m_j \hat g_j$，其中
$$ m_j(\tau) = \frac{-1}{(1 + i\tau)^2 - \beta_j^2} , \qquad |m_j|^{-1} = |\beta_j - 1 - i\tau| \; |\beta_j + 1 + i\tau| . $$
乘积至少为$|\beta_j - 1| (\beta_j + 1)$，至少为$|\tau| (\beta_j + 1)$，且至少为$\tau^2$。这里$\beta_1 = \alpha < 1$，且对$j \ge 2$有$\beta_j \ge 2\alpha > 1$，因为$\omega < 2\pi$。所以$\frac{\beta_j}{|\beta_j - 1|}$被一个只依赖于$\alpha$的常数所界。因此$\beta_j^2 |m_j|$、$\beta_j |\tau| |m_j|$和$\tau^2 |m_j|$关于$j$和$\tau$一致有界。由Plancherel定理，这三个函数的范数至多为$C \lVert g_j \rVert$。

*第 3 部分。*差 $d = y_j - \tilde y_j$ 满足右端为 $0$ 的方程，所以 $d = a e^{(\beta_j - 1)t} + b e^{-(\beta_j + 1)t}$。由 $\nabla u \in L^2$ 可知，积分 $\int \beta_j^2 u_j^2 \, dt = \int \beta_j^2 \frac{u_j^2}{r^2} \, r \, dr$ 有限。因此 $e^t y_j$ 属于 $L^2(-\infty, 0)$，$e^t \tilde y_j$ 也属于。于是 $a e^{\beta_j t} + b e^{-\beta_j t}$ 属于这个空间，且 $b = 0$。当 $t > 0$ 时，有 $y_j = 0$，所以 $d = -\tilde y_j \in L^2(0, \infty)$。若 $\beta_j > 1$，则得到 $a = 0$。当 $j = 1$ 时，指数 $\alpha - 1$ 为负，$a$ 可以是任意数。所以 $u_1 = r \tilde y_1 + a r^\alpha$，我们令 $c = a$。

现在将$u - cs = \sum_j r \tilde y_j \sin \beta_j \theta$代入$S_\omega$。它的$\partial_{rr}$、$\frac1r \partial_r$、$\frac{1}{r^2} \partial_{\theta\theta}$、$\frac1r \partial_{r\theta}$和$\frac{1}{r^2} \partial_\theta$都是级数，其系数是$\frac1r$乘以$\tilde y_j''$、$\beta_j \tilde y_j'$、$\beta_j^2 \tilde y_j$和低阶项的组合。由第2部分，这些级数的范数平方和至多为$C \sum_j \lVert g_j \rVert^2 \le C \lVert f \rVert^2$。$x_1$和$x_2$中的二阶导数是这五个函数的线性组合，且系数有界。所以$u - cs \in H^2(S_\omega)$。
:::

::: solution exr:edq-grading
*第1部分。* 能量范数下的阶是$\alpha$。最后两行给出$\log_2 \frac{0.0502}{0.0318} = 0.66$，序列$0.65$、$0.65$、$0.66$缓慢上升到$\frac23$。

*第2部分。* 角上的三角形大小为$h^g$，所以它们的能量误差为$h^{g\alpha}$阶。对$g < \frac32$，为$h^{2g/3}$。从$r = h^g$起的积分@eq:edq-graded给出同一阶。对$g = 1.25$，我们期望$0.83$。对$g = 1.5$，我们期望阶为$1$，多一个因子$\sqrt{|\log h|}$，因为积分像对数一样增长。

| $m$ | $g = 1.25$ | 阶 | $g = 1.5$ | 阶 |
| --- | --- | --- | --- | --- |
| $8$ | $0.0992$ | | $0.0854$ | |
| $16$ | $0.0579$ | $0.78$ | $0.0469$ | $0.87$ |
| $32$ | $0.0335$ | $0.79$ | $0.0254$ | $0.89$ |
| $64$ | $0.0193$ | $0.80$ | $0.0136$ | $0.90$ |

阶缓慢上升到预期值。
:::

::: solution exr:edq-lean-parts
把差拆开，将第一个和式平移$1$，再把两个和式合并。每一步都要求和式只有有限项，而$v$的支集保证了这一点。

```lean
import Mathlib

theorem sum_by_parts (u v : ℤ → ℝ) (hv : v.support.Finite) :
    ∑ᶠ x, u x * (v (x + 1) - v x) = ∑ᶠ x, v x * (u (x - 1) - u x) := by
  have h₁ : (Function.support fun x => u x * v x).Finite :=
    hv.subset fun x hx => right_ne_zero_of_mul hx
  have h₂ : (Function.support fun x => u (x - 1) * v x).Finite :=
    hv.subset fun x hx => right_ne_zero_of_mul hx
  have h₃ : (Function.support fun x => u x * v (x + 1)).Finite := by
    refine (hv.preimage (f := fun x : ℤ => x + 1) (by intro a _ b _ h; simpa using h)).subset ?_
    intro x hx
    exact right_ne_zero_of_mul hx
  have shift : ∑ᶠ x, u x * v (x + 1) = ∑ᶠ x, u (x - 1) * v x := by
    rw [← finsum_comp_equiv (Equiv.addRight (1 : ℤ)) (f := fun x => u (x - 1) * v x)]
    simp
  calc ∑ᶠ x, u x * (v (x + 1) - v x)
      = ∑ᶠ x, (u x * v (x + 1) - u x * v x) := by simp only [mul_sub]
    _ = ∑ᶠ x, u (x - 1) * v x - ∑ᶠ x, u x * v x := by
        rw [finsum_sub_distrib h₃ h₁, shift]
    _ = ∑ᶠ x, (u (x - 1) * v x - u x * v x) := (finsum_sub_distrib h₂ h₁).symm
    _ = ∑ᶠ x, v x * (u (x - 1) - u x) := by congr 1; ext x; ring
```
:::
