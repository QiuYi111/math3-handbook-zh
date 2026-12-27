---
title: 放大是锥
---

设$E$是$U$中的极小值点，且$x \in U \cap \partial E$。我们在$x$处放大$E$，并观察$r \to 0$时的$E_{x,r} = \{ \frac{y - x}{r} : y \in E \}$。集合$E_{x,r}$是开集$\{ \frac{y - x}{r} : y \in U \}$中的极小值点。这些窗口扩大到$\mathbb{R}^n$。由@eq:fper-scaling
$$ P(E_{x,r}; B(0, s)) = r^{1-n} P(E; B(x, rs)) \qquad \text{for } \overline{B}(x, rs) \subset U . $$ {#eq:mnsr-scaling}

::: definition def:mnsr-cone (极小化锥) {lean="none: Mathlib has no sets of finite perimeter"}
一个**极小化锥**是$\mathbb{R}^n$中的极小化集$C$，满足$0 \in \partial C$且对所有$\lambda > 0$有$|C \Delta \lambda C| = 0$。若$0 \in \operatorname{sing}(C)$，则称它是*奇异的*。$E$在$x$处的**放大锥**是$E_{x,r_j}$在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中沿序列$r_j \to 0$的极限。
:::

由@eq:mnsr-boundary可知，锥的边界精确满足$\lambda \, \partial C = \partial C$，$\operatorname{reg}(C)$和$\operatorname{sing}(C)$也满足。边界上含$0$的半空间是极小化锥，且不是奇异的。“放大锥”这个名称需要证明。

::: theorem thm:mnsr-cones (单调商与放大) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是$U$中的极小值点，且$x \in U \cap \partial E$。

1. 只要$B(x, r) \subset U$，商$r^{1-n} P(E; B(x, r))$就不减。对于$0 < \rho < \sigma$和满足$\sigma < R$的$B(x, R) \subset U$，它从$\rho$到$\sigma$的增量为
$$ \int_{B(x, \sigma) \setminus B(x, \rho)} \frac{\big( (y - x) \cdot \nu_E(y) \big)^2}{|y - x|^{n + 1}} \, d|D1_E|(y) . $$ {#eq:mnsr-increase}
当$r \to 0$时，它的极限为$\omega_{n-1} \Theta(E, x)$，其中$\Theta(E, x) = \Theta^{n-1}(|D1_E|, x)$是@def:hcov-density的密度，且$\Theta(E, x) \ge 1$。因此$P(E; B(x, r)) \ge \omega_{n-1} r^{n-1}$。
2. 每个序列$r_j \to 0$都有子列，使$E_{x,r_j}$在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中收敛。每个极限$C$都是极小化锥，且对所有$r > 0$有$P(C; B(0, r)) = \Theta(E, x) \, \omega_{n-1} r^{n-1}$。
3. 设$U = \mathbb{R}^n$。则$r^{1-n} P(E; B(x, r))$在$r \to \infty$时有有限极限$\omega_{n-1} \Theta_\infty(E)$。每个序列$r_j \to \infty$都有子列，使$E_{x,r_j}$在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中收敛。每个极限$C$都是满足$P(C; B(0, r)) = \Theta_\infty(E) \, \omega_{n-1} r^{n-1}$的极小化锥。数$\Theta_\infty(E)$以及沿给定序列$r_j$的极限与$x$无关，而且这里$x$可以是$\mathbb{R}^n$中的任意一点。
4. 若$U = \mathbb{R}^n$且商对所有$r > 0$取相同的值，则$\{ y - x : y \in E \}$是极小化锥。反之，对于极小化锥，在$0$处的商是常数。
:::

::: proof
*第一部分.* 由@lem:mnsr-varifold可知，$V_E$是以$|D1_E|$为权重的驻定变分核。在$y$处的切平面是$S = \nu_E(y)^\perp$，且$P_{S^\perp}(y - x)$的长度为$|(y - x) \cdot \nu_E(y)|$。因此取$m = n - 1$时，@thm:vrfd-monotonicity就是第一个结论。由@cor:vrfd-density可知，支撑集上的密度至少为$1$，由此得到最后一个结论。

*第4部分.* 设$x = 0$。若商为常数，则@eq:mnsr-increase给出：对$|D1_E|$-几乎所有$y$，都有$y \cdot \nu_E(y) = 0$。设$\varphi \in C_c^\infty(\mathbb{R}^n)$和$g(\lambda) = \int \varphi(y) \, 1_E(\lambda y) \, dy = \lambda^{-n} \int_E \varphi(\frac y\lambda) \, dy$。我们可以在积分号下求导，且
$$ g'(\lambda) = -\lambda^{-n-1} \int_E \Big( n \varphi\big( \tfrac y\lambda \big) + \tfrac y\lambda \cdot \nabla\varphi\big( \tfrac y\lambda \big) \Big) dy = -\lambda^{-n-1} \int_E \operatorname{div} \Big( \varphi\big( \tfrac y\lambda \big) \, y \Big) dy . $$ {#eq:mnsr-radial}
由@eq:fper-normal，最后一个积分为$\int \varphi(\frac y\lambda) \, y \cdot \nu_E \, d|D1_E| = 0$。因此对每个$\varphi$，$g$是常数，且对几乎每个$y$有$1_E(\lambda y) = 1_E(y)$。故$E$是锥。反之，取$E_{0,r} = E$并使用@eq:mnsr-scaling。

*第二部分.* 对充分小的$r$，每个紧集都包含在窗口内。因此@thm:mnsr-compactness给出一个收敛子列，极限$C$是$\mathbb{R}^n$中的极小值点，且由该定理第4部分得$0 \in \partial C$。除可数多个外，对所有$s > 0$都有$P(C; \partial B(0, s)) = 0$，于是
$$ s^{1-n} P(C; B(0, s)) = \lim_{j \to \infty} (s r_j)^{1-n} P(E; B(x, s r_j)) = \omega_{n-1} \Theta(E, x) . $$ {#eq:mnsr-constant-quotient}
两边关于$s$都是从左侧连续的函数，因此这对所有$s$成立。由第4部分可知，$C$是锥。

*第三部分.* 商不会减小，且至多为 $n \omega_n$ 除以 @prop:mnsr-density。因此对于 $x \in \partial E$，极限存在，且第2部分的证明也适用于 $r_j \to \infty$。设 $x' \in \mathbb{R}^n$ 为另一点且 $p_j = \frac{x' - x}{r_j}$。则有 $E_{x',r_j} = E_{x,r_j} - p_j$ 和 $p_j \to 0$。一个小的平移只会略微改变函数 $1_C$ 在紧集上的积分，即 $\int_K |1_C(y + p_j) - 1_C(y)| \, dy \to 0$。因此两个序列具有相同的极限 $C$。球体 $B(x', r)$ 和 $B(x, r \pm |x' - x|)$ 是嵌套的，所以商也具有相同的极限。
:::

对于极限$r \to \infty$，我们称$C$为$E$的*退化*。不同的序列$r_j \to 0$会得到相同的锥吗？对于正则点，答案是肯定的，如下一推论所示。一般情况下，上述证明并未说明这一点。西蒙在一种吹胀锥的乘数为$1$且除顶点外无奇点的情形下证明了这一点[@simon1983b]。

::: corollary cor:mnsr-regular-cone (规则点与半空间) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$为$U$和$x \in U \cap \partial E$中的一个极小化点。下列条件等价。

1. 点$x$是正则点。
2. $E$在$x$处的一个吹胀锥是一个半空间。
3. $\Theta(E, x) = 1$，即 $r^{1-n} P(E; B(x, r)) \to \omega_{n-1}$ 对于 $r \to 0$。

在这种情况下 $E_{x,r} \to \{ y \cdot \nu_E(x) < 0 \}$ 对于 $r \to 0$。如果 $E$ 是 $\mathbb{R}^n$ 中的极小值点，并且一个下取极限是半空间，或 $\Theta_\infty(E) = 1$，那么 $E$ 是半空间。
:::

::: proof
从1到2，以及极限。一个正则点位于$\partial^*E$，而@thm:fper-degiorgi的第一部分给出了极限。从2到3。一个半空间，其边界上为$0$，在$0$处有商$\omega_{n-1}$，且@thm:mnsr-cones的第二部分适用。

*最后一个断言。* 如果一个收缩是半空间，则 $\Theta_\infty(E) = 1$。假设如此，则 $\partial E \ne \emptyset$，且由 @cor:mnsr-reduced-regular 可知，$E$ 存在一个正则点 $x$。在该点，商从 $r \to 0$ 的极限 $\omega_{n-1}$ 开始，不减小，最终以 $\omega_{n-1}$ 的极限结束。因此它为常数，且 $\{ y - x : y \in E \}$ 是由 @thm:mnsr-cones 第4部分构成的锥。一个锥等于其在 $0$ 处的所有扩张，而在正则点 $x$ 处，扩张是一个半空间。

从3到1。设$C$是$E$在$x$处的爆破锥。它在$0$处的商对所有半径都等于$\omega_{n-1}$，因此$\Theta_\infty(C) = 1$，且$C$是半空间$\{ y \cdot \nu < 0 \}$，由上一结论可知。沿此爆破@eq:mnsr-excess-measure的序列$r_j$及弱*收敛可得$\mathbf{e}(E_{x,r_j}; 0, 1, \nu) \to 0$。所以@thm:mnsr-epsilon的假设在$B(x, r_j)$中对某个$j$成立。
:::

::: lemma lem:mnsr-singular-limits (奇点的极限) {lean="none: Mathlib has no sets of finite perimeter"}
以 $E_j \to E$ 在 $L^1_{\mathrm{loc}}(U)$ 中如 @thm:mnsr-compactness 所示。若 $x_j \in \operatorname{sing}(E_j)$ 且 $x_j \to x \in U$，则 $x \in \operatorname{sing}(E)$。
:::

::: proof
由 @thm:mnsr-compactness 和 $x \in \partial E$ 的第4部分可知。假设 $x$ 是正则的，令 $\nu = \nu_E(x)$。法向量在 $x$ 附近连续。因此存在一个 $r > 0$，使得 $B(x, 2r) \Subset U$ 且 $(2r)^{1-n} \int_{B(x, 2r)} |\nu_E - \nu|^2 \, d|D1_E| < 2^{-n} \varepsilon(n)$。由 @eq:mnsr-excess-measure 知，$E_j$ 的积分，其中函数 $\varphi \in C_c(B(x, 2r))$ 在 $B(x, \frac{3r}{2})$ 上满足 $1$，其余地方至多满足 $1$，趋近于 $E$ 的积分。当 $j$ 足够大时，有 $B(x_j, r) \subset B(x, \frac{3r}{2})$，因此
$$ \mathbf{e}(E_j; x_j, r, \nu) \le 2^{n-1} (2r)^{1-n} \int \varphi \, |\nu_{E_j} - \nu|^2 \, d|D1_{E_j}| \le \varepsilon(n) . $$
则$x_j$是$E_j$的正规点，由@thm:mnsr-epsilon，矛盾。
:::

用语言表述：奇点在极限情况下不会消失。由$E_j = E_{x,r_j}$和$x_j = 0$可知，奇点处的吹胀锥是一个奇点锥。

::: example ex:mnsr-density-cone (双锥体的密度)
设$C = \{ x \in \mathbb{R}^3 : |x_3| > |x| \cos\beta \}$为一个双锥，其半张角为$\beta$。在$B(0, r)$中，两个侧面的面积之和为$2\pi r^2 \sin\beta$。因此在$0$处的商为常数，且该处的密度为$2\sin\beta$。对于$\beta \le 30°$，其密度至多为$1$，而@thm:mnsr-cones的第一部分表明，若$\beta < 30°$成立，则$C$不是极小值点。对于$\beta = 30°$，其密度为$1$，且$0$不是正规点。因此由@cor:mnsr-regular-cone可知，$C$不是极小值点。对于更大的$\beta$，需要使用@ex:mnsr-double-cone的圆盘。在$0$处商为常数，并不能说明锥体是静止的。
:::

甚至存在一个空隙：奇点处的密度至少为$1 + \varepsilon$，其中$\varepsilon > 0$仅依赖于$n$（@exr:mnsr-density-gap）。

::: check chk:mnsr-cones
1. @eq:mnsr-increase对半空间$E$及位于其边界上的点$x$说了什么？
2. 设$E$为Scherk曲面在$Q \times \mathbb{R}$上的下方区域。它的发散锥是什么？
3. 设$E$是$\mathbb{R}^n$中的一个最小值点，满足$E \ne \emptyset$和$E \ne \mathbb{R}^n$。$\Theta_\infty(E)$不能取哪些值？
:::
