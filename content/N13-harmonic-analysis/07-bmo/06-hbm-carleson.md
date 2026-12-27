---
title: Carleson 测度
---

设$u$是$f \in L^p(\mathbb{R}^n)$到半空间$\{(y, t) : y \in \mathbb{R}^n, \ t > 0\}$的泊松延拓。半空间上哪些测度$\mu$满足$\int |u|^p \, d\mu \le C \lVert f \rVert_p^p$？对于$f = 1_B$，设球$B$的半径为$r$，函数$u$在点$(y, t)$处不趋于零，而这些点的影子$B_t(y)$落在$B$内。因此这个集合的$\mu$至多是（常数乘以$|B|$）。由 Carleson 定理，这个条件也是充分的。

对于一个开集 $O \subseteq \mathbb{R}^n$，其在 $O$ 上的*帐篷*是 $\mathcal{T}(O) = \{ (y, t) : t > 0, \ B_t(y) \subseteq O \}$。对于一个球，这是一个锥体，$\mathcal{T}(B_r(x)) = \{ (y, t) : t > 0, \ |y - x| + t \le r \}$。@fig:hbm-tent 左侧展示了情形 $n = 1$。

::: definition def:hbm-carleson-measure (Carleson 测度) {lean="none: Mathlib has no Carleson measures"}
半空间上的博雷尔测度$\mu$称为**Carleson 测度**，常数为$A$，如果
$$ \mu(\mathcal{T}(B)) \le A \, |B| \qquad \text{for all balls } B \subset \mathbb{R}^n . $$ {#eq:hbm-carleson-measure}
:::

平面$\{t = t_0\}$上的勒贝格测度是 Carleson 测度，常数为$A = 1$。当$n = 1$时，竖直线$\{(0, t) : t > 0\}$上的长度测度也是如此，因为$(x - r, x + r)$上的帐篷至多含长度$r$。但$\frac1t \, dy \, dt$不是 Carleson 测度，因为它在每个帐篷上的积分在$t = 0$处发散。

::: figure fig:hbm-tent {fig=n13-hbm-tent width=0.95}
左图：区间$B$及其上的帐篷。帐篷上的点$(y, t)$的影子$(y - t, y + t)$落在$B$内。右图：@thm:hbm-carleson的证明。小帐篷位于所选区间之上；边长为其四倍的区间上的帐篷覆盖了$|F| > \alpha$的集合。
:::

对半空间上的函数$F$，令$NF(x) = \sup_{|y - x| < t} |F(y, t)|$，其中上确界是在以$x$为顶点的锥上取的。集合$\{NF > \alpha\}$是球$B_t(y)$的并，其中$|F(y, t)| > \alpha$，所以它是开集。

::: theorem thm:hbm-carleson (Carleson 嵌入定理) {lean="none: new; Mathlib has no Carleson measures"}
设$\mu$是半空间上的博雷尔测度。

1. 设$\mu$是常数为$A$的 Carleson 测度。对每个博雷尔函数$F$、所有$\alpha > 0$和所有$0 < p < \infty$，
$$ \mu\{ |F| > \alpha \} \le 4^n A \, |\{ NF > \alpha \}| , \qquad \int |F|^p \, d\mu \le 4^n A \int_{\mathbb{R}^n} (NF)^p \, dx . $$ {#eq:hbm-carleson-general}
2. 设$\mu$是常数为$A$的 Carleson 测度，并设$1 < p < \infty$。存在只依赖于$n$和$p$的常数$C$，使得对每个$f \in L^p(\mathbb{R}^n)$，其泊松延拓$u$满足
$$ \int |u|^p \, d\mu \le C A \, \lVert f \rVert_p^p . $$ {#eq:hbm-carleson}
3. 如果对一切$f \in L^p(\mathbb{R}^n)$都有$1 < p < \infty$和$\int |u|^p \, d\mu \le A' \lVert f \rVert_p^p$，那么$\mu$是常数为$A' c_0^{-p}$的 Carleson 测度，其中$c_0 = \int_{|z| < 1} P_1(z) \, dz$。
:::

思路是一个帐篷覆盖引理。我们用总测度已知的球的帐篷来覆盖点$|F(y, t)| > \alpha$。

::: proof
*第1部分。* 设$E = \{|F| > \alpha\}$和$O = \{NF > \alpha\}$。不妨假设$|O| < \infty$。对$(y, t) \in E$，有$B_t(y) \subseteq O$，所以$t$在$E$上有界。设$R_1$是这些$t$的上确界，并选取$(y_1, t_1) \in E$，满足$t_1 \ge \frac23 R_1$。从$E$中去掉所有满足$B_t(y)$与$B_{t_1}(y_1)$相交的点$(y, t)$。在剩下的部分中同样地选取$(y_2, t_2)$，如此继续，只要还有点剩下。

球$B_k = B_{t_k}(y_k)$互不相交且都含于$O$。因此$\sum_k |B_k| \le |O| < \infty$，若有无限多个，则$t_k \to 0$。于是每个$(y, t) \in E$都会在某个第$k$步被去掉，因为只要$(y, t)$还剩下，就有$t_k \ge \frac23 t$。在这一步有$t \le \frac32 t_k$，且$B_t(y)$与$B_k$相交。所以$|y - y_k| + t < (t + t_k) + t \le 4 t_k$，且$(y, t)$位于$B_{4 t_k}(y_k)$上的帐篷中。因此$\mu(E) \le \sum_k A \, 4^n |B_k| \le 4^n A \, |O|$。第二个不等式是把第一个不等式对$p \alpha^{p-1} d\alpha$积分，由@eq:hmx-layer-cake得到。半空间是可数个帐篷的并，所以$\mu$是$\sigma$-有限的。

*第2部分。* 取$\beta = 1$的@eq:hmx-cone-maximal给出$Nu \le 2^{n+1} Mf$。现在使用第1部分和@prop:ldiff-maximal-lp。

*第3部分。* 设$B$是球，$f = 1_B$。对$(y, t) \in \mathcal{T}(B)$，有$u(y, t) \ge \int_{B_t(y)} P_t(y - z) \, dz = c_0$。因此$c_0^p \, \mu(\mathcal{T}(B)) \le A' \, |B|$。
:::

## 泊松延拓的梯度

BMO 函数给出 Carleson 测度。设$b \in \mathrm{BMO}(\mathbb{R}^n)$。取$\delta = 1$的@eq:hbm-growth可知，积分$u(x, t) = \int P_t(x - z) \, b(z) \, dz$收敛。对于泊松核
$$ |\nabla P_t(w)| \le C \, (|w| + t)^{-n-1} , \qquad \nabla = (\partial_{w_1}, \dots, \partial_{w_n}, \partial_t) , $$ {#eq:hbm-poisson-gradient}
因为$t \, (t^2 + |w|^2)^{-(n+1)/2}$的每个导数都不超过$(n + 2) (t^2 + |w|^2)^{-(n+1)/2}$。因此可以在积分号下求导，并且给$b$加上常数时$\nabla u$不变。

对$f \in L^2$，我们需要含全部$n + 1$个导数的平方函数。在@eq:hlp-g-l2中我们只有$\partial_t$。$\partial_{x_i} u(\cdot, t)$的变换是$2 \pi i \xi_i e^{-2\pi t|\xi|} \hat f(\xi)$。所以$x$中的导数合在一起，在$L^2$中的范数与$\partial_t u(\cdot, t)$相同，并且
$$ \int_0^\infty \! \int_{\mathbb{R}^n} |\nabla u|^2 \, t \, dx \, dt = \int |\hat f(\xi)|^2 \int_0^\infty 8 \pi^2 |\xi|^2 e^{-4 \pi t |\xi|} \, t \, dt \, d\xi = \frac12 \lVert f \rVert_2^2 . $$ {#eq:hbm-full-gradient}

::: theorem thm:hbm-bmo-carleson (BMO 与 Carleson 测度) {lean="none: new; Mathlib has neither BMO nor Carleson measures"}
设$b \in \mathrm{BMO}(\mathbb{R}^n)$，$u$为其泊松延拓。则$|\nabla u(x, t)|^2 \, t \, dx \, dt$是 Carleson 测度，常数为$C \lVert b \rVert_{\mathrm{BMO}}^2$，其中$C$只依赖于$n$。
:::

::: proof
设$B = B_r(x_0)$，设$Q$是以$x_0$为中心、边长为$4r$的立方体。记$b = b_Q + f_1 + f_2$，其中$f_1 = (b - b_Q) 1_Q$、$f_2 = (b - b_Q) 1_{\mathbb{R}^n \setminus Q}$，并设$u_1$、$u_2$分别是$f_1$和$f_2$的泊松延拓。则$\nabla u = \nabla u_1 + \nabla u_2$。

*近处部分。* 由@eq:hbm-full-gradient和@cor:hbm-lp-norms，取$p = 2$，
$$ \int_{\mathcal{T}(B)} |\nabla u_1|^2 \, t \, dx \, dt \le \frac12 \int_Q |b - b_Q|^2 \, dx \le C |Q| \, \lVert b \rVert_{\mathrm{BMO}}^2 = C' |B| \, \lVert b \rVert_{\mathrm{BMO}}^2 . $$

*远处部分。* 设$(x, t) \in \mathcal{T}(B)$和$z \notin Q$。则$|x - x_0| \le r$，$|z - x_0| \ge 2r$，所以$|x - z| \ge \frac12 |z - x_0|$。由@eq:hbm-poisson-gradient和@lem:hbm-tail，取$\delta = 1$，
$$ |\nabla u_2(x, t)| \le C \int_{\mathbb{R}^n \setminus Q} \frac{|b(z) - b_Q|}{|z - x_0|^{n+1}} \, dz \le \frac{C'}{r} \, \lVert b \rVert_{\mathrm{BMO}} . $$
该帐篷包含于$B \times (0, r]$，且$\int_0^r t \, dt = \frac12 r^2$。所以$|\nabla u_2|^2 t$在帐篷上的积分至多为$C |B| \, \lVert b \rVert_{\mathrm{BMO}}^2$。现在使用$|\nabla u|^2 \le 2 |\nabla u_1|^2 + 2 |\nabla u_2|^2$。
:::

反过来也成立。如果$f(x) (1 + |x|)^{-n-1}$可积，$u$是$f$的泊松延拓，且$|\nabla u|^2 \, t \, dx \, dt$是 Carleson 测度，则$f \in \mathrm{BMO}$[@stein1993，第 IV 章]。

当$n = 1$且$b = \operatorname{sgn}$时，有$u(x, t) = \frac2\pi \arctan \frac xt$和$|\nabla u|^2 = \frac{4}{\pi^2 (x^2 + t^2)}$。在极坐标下可以算出，$|\nabla u|^2 \, t$在$(-r, r)$上的帐篷上的积分为$\frac{2r}{\pi}$。若没有因子$t$，该积分是无穷大。

::: check chk:hbm-carleson
1. 对哪些实数$a$，$t^a \, dy \, dt$是 Carleson 测度？
2. @thm:hbm-carleson第1部分的证明在哪里用到了$|O|$有限？
3. 设$f \in L^2(\mathbb{R}^n)$。$|\nabla u|^2 \, t \, dx \, dt$总是 Carleson 测度吗？
:::
