---
title: 径向简化
---

若 $\mathbb{R}^3$ 中的势 $V(x) = v(|x|)$ 在旋转下不变，则 $-\Delta + V$ 也不变。在旋转保持的每块 $L^2(\mathbb{R}^3)$ 上，$-\Delta + V$ 成为半直线上的算子。写成 $x = r\omega$，其中 $r = |x|$，$\omega \in S^2$；令 $\sigma$ 为极坐标的面积测度（@thm:cvar-polar），从而 $\int_{\mathbb{R}^3} f \, dx = \int_0^\infty \int_{S^2} f(r\omega) \, d\sigma(\omega) \, r^2 \, dr$。

设 $P_\ell$ 为 $x_1, x_2, x_3$ 中次数为 $\ell$ 的齐次多项式（复系数）空间，并设 $P_{-1} = P_{-2} = 0$，$h_\ell = \{ p \in P_\ell : \Delta p = 0 \}$。次数为 $\ell$ 的球谐函数空间 $\mathcal{H}_\ell$ 由形如 $Y = p|_{S^2}$（$p \in h_\ell$）的限制组成；于是 $p(x) = r^\ell Y(\omega)$。数单项式个数得 $\dim P_\ell = \binom{\ell + 2}{2}$。对 $p \in h_\ell$ 和 $g \in C^2(0, \infty)$，由欧拉关系 $x \cdot \nabla p = \ell p$、$\nabla g(r) = g'(r) x/r$ 和 $\Delta g(r) = g'' + 2g'/r$，在 $\mathbb{R}^3 \setminus \{0\}$ 上有：
$$ \Delta \big( g(r) p(x) \big) = (\Delta g) p + 2 \nabla g \cdot \nabla p + g \Delta p = \Big( g'' + \frac{2\ell + 2}{r} g' \Big) p . $$ {#eq:schr-product}

::: theorem thm:schr-spherical-harmonics (球谐函数)
1. $P_\ell = h_\ell \oplus |x|^2 P_{\ell - 2}$，和 $\dim \mathcal{H}_\ell = 2\ell + 1$。
2. $\mathcal{H}_\ell$和$\mathcal{H}_m$在$L^2(S^2)$中关于$\ell \ne m$正交。
3. $L^2(S^2)$是$\mathcal{H}_\ell$与$\ell \ge 0$的正交和。
:::

::: proof
*第一部分.* 对 $p \in P_\ell$，令 $\bar p(\partial)$ 为将 $x_j$ 换成 $\partial_j$ 并把系数取共轭所得的算子。对 $p, q \in P_\ell$，令 $[p, q] = \bar p(\partial) q$ 为一个数。对单项式，当 $|\alpha| = |\beta|$ 时 $\partial^\alpha x^\beta = \alpha! \, \delta_{\alpha\beta}$，所以 $[\cdot, \cdot]$ 是 $P_\ell$ 上的内积。对 $p \in P_{\ell - 2}$ 和 $q \in P_\ell$，$[|x|^2 p, q] = \bar p(\partial) \Delta q = [p, \Delta q]$。因此 $|x|^2 P_{\ell - 2}$ 在 $P_\ell$ 中的正交补是 $\Delta : P_\ell \to P_{\ell - 2}$ 的核，即 $h_\ell$。故 $\dim h_\ell = \binom{\ell + 2}{2} - \binom{\ell}{2} = 2\ell + 1$。限制到 $S^2$ 在 $P_\ell$ 上是单射，因为 $p(x) = r^\ell p(\omega)$。

*第二部分.* 设 $p \in h_\ell$、$q \in h_m$，并设 $\chi \in C_c^\infty(0, \infty)$ 为实数且不等于 $0$。函数 $f = \chi(r) p$ 和 $g = \chi(r) q$ 属于 $C_c^\infty(\mathbb{R}^3 \setminus \{0\})$，两次分部积分得 $\int (\Delta f) \bar g \, dx = \int f \Delta \bar g \, dx$。又有 $\bar q \in h_m$。令 $D_\ell \chi = \chi'' + (2\ell + 2) \chi'/r$、$I = \int_{S^2} p \bar q \, d\sigma$。由 @eq:schr-product 和极坐标，因 $p(r\omega) \overline{q(r\omega)} = r^{\ell + m} p(\omega) \overline{q(\omega)}$，
$$ I \int_0^\infty (D_\ell \chi) \chi \, r^{\ell + m + 2} \, dr = I \int_0^\infty \chi (D_m \chi) \, r^{\ell + m + 2} \, dr . $$
两积分之差为
$$ (2\ell - 2m) \int_0^\infty \chi \chi' r^{\ell + m + 1} \, dr = -(\ell - m)(\ell + m + 1) \int_0^\infty \chi^2 r^{\ell + m} \, dr , $$
由对 $(\chi^2)'$ 的分部积分得到。若 $\ell \ne m$，它不为 $0$，所以 $I = 0$。

*第三部分.* 反复应用第一部分，得 $P_\ell = h_\ell \oplus |x|^2 h_{\ell - 2} \oplus |x|^4 h_{\ell - 4} \oplus \cdots$。由于 $|x| = 1$ 在 $S^2$ 上成立，每个多项式的限制都落在有限个 $\mathcal{H}_\ell$ 的和中。这些限制构成 $S^2$ 上的连续函数代数，它包含常数、能分离点，且对共轭封闭。由 @thm:sw-stone-weierstrass 知，它在上确界范数下稠密于 $C(S^2)$，从而在 $L^2(S^2)$ 的范数下也稠密。最后，$C(S^2)$ 稠密于 $L^2(S^2)$。对 $g \in L^2(S^2)$，令 $G(x) = g(x/|x|)$ 在 $1 < |x| < 2$ 上成立，他处 $G = 0$。由 @prop:ftr-schwartz-dense 知存在 $F_k \in C_c^\infty(\mathbb{R}^3)$，使 $F_k \to G$ 在 $L^2(\mathbb{R}^3)$ 中成立；再由极坐标得 $\int_1^2 \lVert F_k(r \cdot) - g \rVert_{L^2(S^2)}^2 r^2 \, dr \to 0$。于是对某个 $r_k$，连续函数 $F_k(r_k \cdot)$ 趋于 $g$。结合第二部分，$\mathcal{H}_\ell$ 两两正交，且它们的和稠密。
:::

例如，$h_1$ 由 $x_1, x_2, x_3$ 张成，$h_2$ 由 $x_1 x_2, x_1 x_3, x_2 x_3, x_1^2 - x_2^2, x_1^2 + x_2^2 - 2x_3^2$ 张成（@fig:schr-harmonics）。第一部分也解释了 @ex:schr-degeneracy-three：由 @eq:schr-hermite 知，$\mathbb{R}^3$ 中对应于 $2N + 3$ 的振子本征向量为 $p \, e^{-|x|^2/2}$，其中 $p$ 的最高次齐次部分遍历 $P_N$；而 $P_N = h_N \oplus |x|^2 h_{N-2} \oplus \cdots$ 分解了重数：$\binom{N+2}{2} = (2N + 1) + (2N - 3) + \cdots$。

::: figure fig:schr-harmonics {fig=n12-schr-harmonics width=0.95}
单位球面上的实球谐函数。阴影深处为正，浅处为负，它们为零的地方是节线。(a) 次数 $0$：常数。(b) 次数 $1$：$x_3$，节线是赤道。(c) 次数 $2$：$x_1^2 + x_2^2 - 2x_3^2$，节线是两个纬线圆。(d) 次数 $2$：$x_1 x_2$，节线是过两极的两个大圆。
:::

::: proposition prop:schr-radial-reduction (径向简化)
对每一个$\ell$，设$Y_{\ell m}$、$-\ell \le m \le \ell$为$\mathcal{H}_\ell$的一个标准正交基，且$v : (0, \infty) \to \mathbb{R}$连续，满足$V(x) = v(|x|)$。

1. 映射 $W$ 把族 $(u_{\ell m})$ ∈ $\bigoplus_{\ell, m} L^2(0, \infty)$ 映到 $\sum_{\ell, m} r^{-1} u_{\ell m}(r) Y_{\ell m}(\omega)$，它是到 $L^2(\mathbb{R}^3)$ 上的酉映射。其逆映射把 $\psi$ 映到
$$ u_{\ell m}(r) = r \int_{S^2} \overline{Y_{\ell m}(\omega)} \, \psi(r\omega) \, d\sigma(\omega) . $$ {#eq:schr-radial-coefficient}
2. 若 $u \in C^2(0, \infty)$ 且 $Y \in \mathcal{H}_\ell$，则 $f(x) = r^{-1} u(r) Y(\omega)$ 在 $\mathbb{R}^3 \setminus \{0\}$ 上属于 $C^2$，并且在那里
$$ (-\Delta + V) f = r^{-1} (\tau_\ell u)(r) \, Y(\omega) , \qquad \tau_\ell = -\frac{d^2}{dr^2} + \frac{\ell(\ell + 1)}{r^2} + v(r) . $$ {#eq:schr-radial}

因此，在满足下列条件的函数 $W(u_{\ell m})$ 上：只有有限个 $u_{\ell m} \ne 0$ 非零，且它们都在 $C_c^\infty(0, \infty)$ 中，$-\Delta + V$ 的作用是各 $\tau_\ell$ 的正交和，每项乘以 $2\ell + 1$。
:::

::: proof
*第一部分.* 对有限族，极坐标与 $Y_{\ell m}$ 的正交归一性给出 $\lVert \sum r^{-1} u_{\ell m} Y_{\ell m} \rVert^2 = \int_0^\infty \int_{S^2} |\sum u_{\ell m}(r) Y_{\ell m}(\omega)|^2 \, d\sigma \, dr = \sum \lVert u_{\ell m} \rVert^2$。所以 $W$ 延拓为等距映射。令 $\psi \in L^2(\mathbb{R}^3)$。由极坐标和 Fubini 定理，对几乎每个 $r$，都有 $\psi(r \cdot) \in L^2(S^2)$；由 @thm:schr-spherical-harmonics 的第 3 部分，它在 $L^2(S^2)$ 中属于 $\sum_{\ell, m} r^{-1} u_{\ell m}(r) Y_{\ell m}$，其中 $u_{\ell m}$ 如 @eq:schr-radial-coefficient 所定义，且 $\int_{S^2} |\psi(r\omega)|^2 \, d\sigma = r^{-2} \sum |u_{\ell m}(r)|^2$。再对 $r^2 \, dr$ 积分得 $\sum \lVert u_{\ell m} \rVert^2 = \lVert \psi \rVert^2$ 和 $\psi = W(u_{\ell m})$。所以 $W$ 是满射。

*第二部分.* 令 $Y(\omega) = r^{-\ell} p(x)$，其中 $p \in h_\ell$；则 $f = g(r) p(x)$，其中 $g = u \, r^{-\ell - 1}$。该表达式在远离 $0$ 处属于 $C^2$。由 $g' = u' r^{-\ell - 1} - (\ell + 1) u r^{-\ell - 2}$ 和 $g'' = u'' r^{-\ell - 1} - 2(\ell + 1) u' r^{-\ell - 2} + (\ell + 1)(\ell + 2) u r^{-\ell - 3}$，
$$ g'' + \frac{2\ell + 2}{r} g' = u'' r^{-\ell - 1} - \ell(\ell + 1) u \, r^{-\ell - 3} . $$
由@eq:schr-product、$\Delta f = r^{-1} \big( u'' - \ell(\ell + 1) u / r^2 \big) Y$，加上$V f = r^{-1} v u Y$得@eq:schr-radial。
:::

径向函数是 $u = r f$，角向运动带来离心项 $\ell(\ell + 1)/r^2$。对氢原子，$v(r) = -1/r$，有效势能 $-1/r + \ell(\ell + 1)/r^2$ 使粒子远离 $0$，且随 $\ell$ 增大而增强（@fig:schr-radial）。

::: figure fig:schr-radial {fig=n12-schr-radial width=0.95}
(a) 对 $\ell = 0, 1, 2$ 的有效势 $-\frac1r + \frac{\ell(\ell + 1)}{r^2}$，虚线为 $n = 1, 2, 3$ 的能级 $-1/(4n^2)$；能级 $n$ 属于满足 $\ell < n$ 的势。当 $\ell \ge 1$ 时，最小值是 $-1/(4\ell(\ell + 1))$，在 $r = 2\ell(\ell + 1)$ 处取到。(b) 对 $n \le 4$，按 $\ell$ 排列能级 $-1/(4n^2)$：能级 $n$ 在 $\ell = 0, \ldots, n - 1$ 时出现，每个出现 $2\ell + 1$ 次。
:::

::: check chk:schr-radial
1. 证明 $(x_1 + i x_2)^\ell$ 属于 $h_\ell$。
2. 设 $u(r) = r e^{-r/2}$ 和 $v(r) = -1/r$。计算 $\tau_0 u$，并推导出 $(-\Delta - 1/|x|) e^{-|x|/2} = -\frac14 e^{-|x|/2}$ 在 $\mathbb{R}^3 \setminus \{0\}$ 上成立。
:::
