---
title: 答案与解法
---

## 自我检测

::: answer chk:ewk-opening
1. 电阻是$\frac58 + \frac12 = \frac98$，所以$q = \frac89$。
2. $u = 1 - x$。它的通量在第一层是$1$，在第二层是$4$。这样热量就会凭空出现在接缝处。
3. $A u'$是常数，所以当$q = \big( \int_0^1 \frac{dt}{A(t)} \big)^{-1}$时$u(x) = 1 - q \int_0^x \frac{dt}{A(t)}$。
:::

::: answer chk:ewk-definition
1. $A\xi \cdot \xi = |\xi|^2$，因为反对称部分给出$0$。所以$a_0 = 1$。由$|A\xi|^2 = 10 |\xi|^2$得$a_1 = \sqrt{10}$。
2. 不能。在$0$附近不存在满足$|x| \ge a_0$的$a_0 > 0$。
3. 是的，因为$\nabla u = 0$。对于有界的$U$，$H_0^1(U)$中只有常数$0$（@exr:esb-one），所以没有其他常数能解狄利克雷问题。
4. $U_i$中的散度定理给出在整个$\partial U_i$上的积分，其中$\partial U$上的部分是$0$，因为$\varphi$。
:::

::: answer chk:ewk-dual
1. $v(0) = \int_{-1}^0 v' \, dx$，所以$F = \mathbf{1}_{(-1, 0)}$。解为$u = \frac{1 - |x|}{2}$。
2. 对于$a < 1$，$H_0^1(-1, 1)$中的函数有界于$C \lVert v \rVert_{H^1}$，且$|x|^{-a}$可积。对于$a \ge 1$，积分对$v = 1 - |x|$发散。
3. 泛函$-\Delta u$在$u$处取值$\int_U \nabla u \cdot \nabla u \, dx$。利用其范数的定义。
:::

::: answer chk:ewk-existence
1. $\beta = \frac92$。但对$u \in H_0^1(0, 1)$有$\int_0^1 u' u \, dx = 0$，所以$a(u, u) = \lVert u' \rVert^2$，不需要平移。
2. 设$u_R(x) = \varphi(\frac xR)$，其中$\varphi \ne 0$是检验函数。则$\lVert \Delta u_R \rVert_{H^{-1}} \le \lVert \nabla u_R \rVert = \frac1R R^{n/2} \lVert \nabla \varphi \rVert$，但$\lVert u_R \rVert = R^{n/2} \lVert \varphi \rVert$。令$R \to \infty$。
3. 用$w$检验$w = u_1 - u_2$的方程：$a_0 \lVert \nabla w \rVert^2 \le \lVert f_1 - f_2 \rVert \lVert w \rVert \le \lVert f_1 - f_2 \rVert \, \frac d\pi \lVert \nabla w \rVert$。所以$\lVert \nabla w \rVert \le \frac{d}{\pi a_0} \lVert f_1 - f_2 \rVert$。
:::

::: answer chk:ewk-fredholm
1. 右端为$0$的解是$\sin 2\pi x$的倍数，当$m \ne 2$时它们与$\sin m\pi x$正交。所以对所有$m \ne 2$成立。
2. 是的，因为$\dim N^* = \dim N$。
3. 由于$H_0^1(U)$到$L^2(U)$的紧嵌入。
4. 若$u \in N$，则$0 = a(u, u) = \lVert u' \rVert^2$，所以$u = 0$。利用@thm:ewk-fredholm的第一条结论。
:::

::: answer chk:ewk-conditions
1. $f |B_R| + |\partial B_R| = 0$给出$f = -\frac nR$。解为$u = \frac{|x|^2}{2R} + t$。
2. $u = \frac{x(1 - x)}{2} + \frac{1}{2\kappa}$。当$\kappa \to \infty$时它趋于狄利克雷问题的解。当$\kappa \to 0$时它无界增长，因为诺伊曼问题对$f = 1$无解。
3. $f$在每个球上的积分必须是$0$。
:::

::: answer chk:ewk-energy
1. $\ell(u) = a(u, u)$，所以$J(u) = -\frac12 a(u, u) \le 0$。
2. 证明给出$a_0 \lVert \nabla (u_k - u) \rVert \le \lVert (A - A_k) \nabla u \rVert = \delta_k \lVert \nabla u \rVert$。
3. 由柯西-施瓦茨不等式$1 = \big( \int_0^1 A^{1/2} A^{-1/2} \, dy \big)^2 \le \int_0^1 A \, dy \cdot \frac{1}{A_h}$。仅当$A$几乎处处为常数时取等号。
:::

::: answer chk:ewk-plate
1. $|D^2 u|^2 = 8$，且$\Delta u = 0$，所以两个积分分别是$8\pi$和$0$。函数$u$不在$H_0^2$中。
2. $24 u'' = 2 - 12x + 12x^2$对$x = \frac12 \pm \frac{\sqrt3}{6}$是$0$，即在$0.211$和$0.789$处。
3. 是的。当$n = 2$时，$H_0^2(U)$中的函数连续，满足$\sup |v| \le C \lVert v \rVert_{H^2(U)}$（@thm:esm-embedding）。所以板可以承受一点荷载。
:::

::: answer chk:ewk-fem
1. 设$e = u - u_V$。对基函数$\varphi_i$得到$0 = \int_0^1 e' \varphi_i' \, dx = \frac{e(p_i) - e(p_{i-1})}{p_i - p_{i-1}} - \frac{e(p_{i+1}) - e(p_i)}{p_{i+1} - p_i}$。所以函数$e$的线性插值在所有区间上斜率相同。它在两端都为$0$，因此它是$0$。
2. 对角线上的值为$4$，沿坐标轴方向的四个相邻点的值为$-1$，沿正方形对角线方向的两个相邻点的值为$0$。
3. $D(u - u_\mathcal{T}, u_\mathcal{T}) = 0$，所以$\lVert \nabla u \rVert^2 = \lVert \nabla u_\mathcal{T} \rVert^2 + \lVert \nabla (u - u_\mathcal{T}) \rVert^2$。
:::

## 练习题

::: solution exr:ewk-form
$a(u, v) = \int_{B_1} \big( \nabla u \cdot \nabla v + (x \cdot \nabla u) v + 2uv \big) \, dx$，且$a(u, v) = \int_{B_1} fv \, dx$对所有$v \in H_0^1(B_1)$成立。对检验函数$\int (x \cdot \nabla u) u \, dx = \frac12 \int x \cdot \nabla (u^2) \, dx = -\frac n2 \int u^2 \, dx$成立，再由稠密性这在$H_0^1(B_1)$中也成立。所以$a(u, u) = \lVert \nabla u \rVert^2 + (2 - \frac n2) \lVert u \rVert^2$。对$n \le 4$，它至少是$\lVert \nabla u \rVert^2$。利用@eq:ewk-poincare。
:::

::: solution exr:ewk-matrix
特征值$3$对应$(1, 1)$，$1$对应$(1, -1)$。$A$是对称的，所以$a_0 = 1$和$a_1 = 3$。椭圆的半轴沿$(1, 1)$为$\frac{1}{\sqrt3}$，沿$(1, -1)$为$1$。当$\nabla u$平行于$(1, 1)$时通量最大，为斜率的三倍。
:::

::: solution exr:ewk-three-layers
电阻分别为$0.2$、$5$和$0.2$，合计$5.4$。所以$q = \frac{20}{5.4} = 3.70$瓦/平方米。砖层每层温度下降$0.74$度。接缝温度分别为$19.26$度和$0.74$度。全砖墙需要宽度$5.4 \cdot 0.5 = 2.7$米。
:::

::: solution exr:ewk-neumann-line
条件为$\frac13 + k + 1 = 0$，所以$k = -\frac43$。于是$u' = \frac{4x - x^3}{3}$，它在$x = 1$处等于$1$，且$u = \frac{2x^2}{3} - \frac{x^4}{12} + t$可加任意常数$t$。
:::

::: solution exr:ewk-classical
对$v \in C_c^\infty(U)$分部积分得$\int_U A \nabla u \cdot \nabla v \, dx = -\int_U \operatorname{div}(A \nabla u) \, v \, dx$。所以对所有$v$有$\int_U (Lu - f) \, v \, dx = 0$。由@prop:lcvx-function-determined得$Lu - f = 0$几乎处处成立。此函数连续，所以在处处为$0$。
:::

::: solution exr:ewk-drift
对$u \in C_c^\infty(U)$有$\int_U (b \cdot \nabla u) \, u \, dx = \frac12 \int_U b \cdot \nabla(u^2) \, dx = -\frac12 \int_U (\operatorname{div} b) \, u^2 \, dx$。两边关于$H^1(U)$连续，所以对$u \in H_0^1(U)$也成立。因此
$$ a(u, u) \ge a_0 \lVert \nabla u \rVert^2 + \int_U \big( c - \tfrac12 \operatorname{div} b \big) u^2 \, dx \ge a_0 \lVert \nabla u \rVert^2 . $$
当@eq:ewk-poincare成立时，该形式是强制的，且@thm:hilb-lax-milgram适用。满足$\operatorname{div} b = 0$的流动保持体积不变。它把热量带到别处，但不改变$u^2$的积分。
:::

::: solution exr:ewk-dual
*第一部分.* 对有界$U$，内积$D$在$H_0^1(U)$上给出一个范数，由@eq:ewk-poincare，它与$H^1(U)$的范数等价。所以赋范空间$H_0^1(U)$（配$D$）是希尔伯特空间，且$\ell$在其上有界。由@thm:hilb-riesz-frechet，存在$w$，对所有$v$有$\ell(v) = D(w, v)$。取$F = \nabla w$。

*第二部分.* 等式$\ell(v) = D(w, v)$说明$-\Delta w = \ell$。对任意其他$F$有$\lVert \nabla w \rVert^2 = \ell(w) = \int_U F \cdot \nabla w \, dx \le \lVert F \rVert \, \lVert \nabla w \rVert$。所以$\lVert \nabla w \rVert \le \lVert F \rVert$。
:::

::: solution exr:ewk-disc
两个函数都调和。由圆上的连续性得$\gamma = 1 + \beta$。径向导数在内为$\gamma \cos \theta$，在外为$(1 - \beta) \cos \theta$，所以$k\gamma = 1 - \beta$。因此
$$ \gamma = \frac{2}{1 + k} , \qquad \beta = \frac{1 - k}{1 + k} . $$
由@prop:ewk-transmission，$u$在每个球$B_R$内、当$R > 1$时是弱解。圆盘中的通量是远处通量的$k\gamma = \frac{2k}{1 + k}$倍。当$k \to \infty$时，因子趋于$2$。此时圆盘温度为常数$0$，通量线与它垂直相交。
:::

::: solution exr:ewk-compact-solution
设$w_k = u_k - u$。弱收敛序列有界，由@thm:ewk-fredholm的最后一条结论得$\lVert w_k \rVert_{H^1(U)} \le C \lVert f_k - f \rVert \le C'$。每个子列都有进一步子列，在$H_0^1(U)$中弱收敛，并在$L^2(U)$的范数下收敛到某$w$。对$v \in H_0^1(U)$有$a(w_k, v) = \int_U (f_k - f) v \, dx \to 0$，所以$a(w, v) = 0$且$w = 0$。因此整个序列在$L^2(U)$中$w_k \to 0$。由@lem:ewk-energy
$$ \frac{a_0}{2} \lVert \nabla w_k \rVert^2 \le \int_U (f_k - f) \, w_k \, dx + \beta \lVert w_k \rVert^2 \to 0 . $$
:::

::: solution exr:ewk-mixed
*第一部分.* 如果不存在这样的$C$，则存在$v_j \in V$满足$\lVert v_j \rVert = 1$和$\lVert \nabla v_j \rVert \to 0$。由@thm:esm-rellich-kondrachov，某子列在$L^2(U)$中收敛。由于$\nabla v_j \to 0$，它在$H^1(U)$中收敛到函数$v$，且$\nabla v = 0$和$\lVert v \rVert = 1$。$U$连通，所以$v$是常数$t \ne 0$。迹连续，所以$t = Tv = 0$在$\Gamma_0$上几乎处处成立。矛盾。

*第二部分.* $V$是$H^1(U)$的闭子空间，因为$T$连续。由第一部分，该形式在$V$上强制，而由@thm:esb-trace，右端是有界泛函。用@thm:hilb-lax-milgram。光滑解在$\Gamma_0$上满足$u = 0$，在$\partial U$的其余部分满足$A \nabla u \cdot \nu = h$。
:::

::: solution exr:ewk-robin
*第一部分.* 只需证明：$\lVert u \rVert^2 \le C \big( \lVert \nabla u \rVert^2 + \int_{\partial U} \kappa u^2 \, dS \big)$ 对 $u \in H^1(U)$ 成立。否则，存在满足 $\lVert v_j \rVert = 1$ 的 $v_j$，使得括号内的表达式趋于 $0$。如同在 @exr:ewk-mixed 中那样，某个子列在 $H^1(U)$ 中收敛到常数 $t \ne 0$。于是 $t^2 \int_{\partial U} \kappa \, dS = 0$，所以 $\kappa = 0$ 几乎处处成立，矛盾。

*第二部分.* 设 $a(u, v) = \int_U A \nabla u \cdot \nabla v \, dx$。由第一部分对常数 $1$可知，存在一个 $\gamma > 0$，使得
$$ a(v, v) + \int_{\partial U} v^2 \, dS \ge \gamma \lVert v \rVert_{H^1(U)}^2 , \qquad v \in H^1(U) . $$
对于$\kappa \ge 1$，测试函数$u_\kappa$给出$\gamma \lVert u_\kappa \rVert_{H^1(U)}^2 \le \lVert f \rVert \lVert u_\kappa \rVert$。因此，$u_\kappa$在$H^1(U)$中有界，且$\kappa \int_{\partial U} u_\kappa^2 \, dS \le C$。取任意序列$\kappa \to \infty$。$u_\kappa$的某个子列弱收敛于某个$u$，迹也弱收敛于$Tu$。但迹趋于$0$，所以$u \in H_0^1(U)$。对于$v \in H_0^1(U)$，我们有$a(u_\kappa, v) = \int_U fv \, dx$，且在极限情况下$a(u, v) = \int_U fv \, dx$。因此，$u$解了狄利克雷问题。令$w = u_\kappa - u$。在$a(u_\kappa, u) = a(u, u) = \int_U fu \, dx$条件下
$$ a(w, w) + \kappa \int_{\partial U} u_\kappa^2 \, dS = \int_U f u_\kappa \, dx - a(u, u_\kappa) \to \int_U fu \, dx - a(u, u) = 0 . $$
左边的两项都至少为 $0$，且 $Tw = Tu_\kappa$。所以 $\gamma \lVert w \rVert_{H^1(U)}^2 \to 0$。每一列的极限都相同。
:::

::: solution exr:ewk-weak-coefficients
*第一部分.* @eq:ewk-average 的证明对代替 $B$ 的每个有界周期函数都成立。对平均值为 $0$ 的 $\sin 2\pi y$，该证明给出 $A_k \rightharpoonup 1$。现在对 $\varepsilon = \frac1k$ 和 $A(y) = 1 + \frac12 \sin 2\pi y$ 使用 @prop:ewk-harmonic-mean。这里
$$ \frac{1}{A_h} = \int_0^1 \frac{dy}{1 + \frac12 \sin 2\pi y} = \frac{1}{\sqrt{1 - \frac14}} = \frac{2}{\sqrt3} . $$

*第二部分.* 将$u_k' \to u'$代入$L^2(0, 1)$。对每个连续的$g$
$$ \int_0^1 A_k u_k' g \, dx = \int_0^1 A_k (u_k' - u') g \, dx + \int_0^1 A_k u' g \, dx \to \int_0^1 u' g \, dx . $$
但$A_k u_k' \to \frac{\sqrt3}{2} u'$成立。所以$u' = \frac{\sqrt3}{2} u'$，因此$u' = 0$，$u = 0$和$f = 0$。
:::

::: solution exr:ewk-critical-potential
*第一部分.* 设 $2^* = \frac{2n}{n - 2}$。则 $\frac2n + \frac{1}{2^*} + \frac{1}{2^*} = 1$。将函数按 $0$ 延拓后，由霍尔德不等式和 @thm:esm-sobolev 可得 $\int_U |cuv| \, dx \le \lVert c \rVert_{L^{n/2}} \lVert u \rVert_{L^{2^*}} \lVert v \rVert_{L^{2^*}} \le K^2 \lVert c \rVert_{L^{n/2}} \lVert \nabla u \rVert \lVert \nabla v \rVert$。

*第二部分.* 设 $c_k = c$，其中 $|c| > k$，其余情况为 $0$。由控制收敛定理得 $\lVert c_k \rVert_{L^{n/2}} \to 0$。所以
$$ \int_U |c| u^2 \, dx \le \int_U |c_k| u^2 \, dx + k \lVert u \rVert^2 \le K^2 \lVert c_k \rVert_{L^{n/2}} \lVert \nabla u \rVert^2 + k \lVert u \rVert^2 . $$
选取 $k$，使得 $K^2 \lVert c_k \rVert_{L^{n/2}} \le \varepsilon$，且 $C_\varepsilon = k$。对 $\varepsilon = \frac{a_0}{2}$，取 $\beta = C_\varepsilon$ 时可得 @eq:ewk-energy。@thm:ewk-fredholm 的证明只用到这个估计和形式的有界性，因此仍然成立。

*第三部分.* $|x|^{-s} \in L^{n/2}(B_1)$ 成立，当且仅当 $\frac{sn}{2} < n$ 成立，即 $s < 2$。
:::

::: solution exr:ewk-poisson-ratio
*第一部分.* $V$ 是 $H^2(U)$ 的闭子空间，并且该形式有界。对 $u \in V$ 和 $v \in C_c^\infty(U)$，我们有 $\int_U \nabla u \cdot \nabla v \, dx = -\int_U v \, \Delta u \, dx$；由稠密性，这对 $v = u$ 也成立。所以 $\lVert \nabla u \rVert^2 \le \lVert u \rVert \lVert \Delta u \rVert \le \frac d\pi \lVert \nabla u \rVert \lVert \Delta u \rVert$ 成立。结合 $|\Delta u| \le \sqrt2 \, |D^2 u|$ 和 @eq:ewk-poincare，可得 $\lVert u \rVert_{H^2(U)}$ 不超过 $C \lVert D^2 u \rVert$ 的常数倍。该形式在 $(u, u)$ 处至少为 $(1 - \sigma) \lVert D^2 u \rVert^2$。因此它是强制的，并且 @thm:hilb-lax-milgram 适用。

*第二部分.* 设 $v \in V$ 在 $\bar U$ 上光滑。分部积分两次。在圆周上 $v = 0$，所以圆周上 $\nabla v = v_r \nu$，并且
$$ \int_U \big( \sigma \Delta u \Delta v + (1 - \sigma) D^2 u : D^2 v \big) \, dx = \int_U v \, \Delta^2 u \, dx + \int_{\partial U} \big( \sigma \Delta u + (1 - \sigma) u_{rr} \big) v_r \, dS . $$
检验函数给出 $\Delta^2 u = 1$。于是对任意 $v$，圆周上的积分均为 $0$。当 $\Delta u = u_{rr} + u_r$ 在 $r = 1$ 处取值时，条件为 $u_{rr} + \sigma u_r = 0$。$\Delta^2 u = 1$ 在 $0$ 附近光滑的径向解为 $\frac{r^4}{64} + \gamma r^2 + \delta$。条件为 $\frac{12}{64} + 2\gamma + \sigma (\frac{4}{64} + 2\gamma) = 0$，所以 $\gamma = -\frac{3 + \sigma}{32 (1 + \sigma)}$。当 $u(1) = 0$ 时
$$ u = \frac{1}{64} \Big( r^4 - \frac{2(3 + \sigma)}{1 + \sigma} \, r^2 + \frac{5 + \sigma}{1 + \sigma} \Big) . $$
这就是解，因为根据假设，解是光滑的。

*第三部分.* 夹紧的板有 $u = \frac{(1 - r^2)^2}{64}$，在中心的值是 $\frac{1}{64}$。当 $\sigma = 0.3$ 时，简支的板在中心为 $\frac{5.3}{1.3} \cdot \frac{1}{64}$，是前者的 $4.08$ 倍。
:::

::: solution exr:ewk-lax-milgram
*第一部分.* 该形式为 $\int_U uv \, dx + h \, a(u, v)$。由 @lem:ewk-energy，它在 $(u, u)$ 处的值至少为 $(1 - h\beta) \lVert u \rVert^2 + \frac{h a_0}{2} \lVert \nabla u \rVert^2$，因此它在 $H_0^1(U)$ 上是强制的。解 $u$ 满足 $(1 - h\beta) \lVert u \rVert^2 \le \int_U f u \, dx \le \lVert f \rVert \lVert u \rVert$。

*第二部分.* 用第一部分 $m$ 次，取 $h = \frac tm$。该界趋于 $e^{\beta t} \lVert u_0 \rVert$。

*第三部分.* 这里 $\beta = 0$。由 $(1 + hL) w_k = (1 + h\lambda_k) w_k$ 得 $(1 + hL)^{-1} w_k = \frac{w_k}{1 + h\lambda_k}$。该算子有界，所以 $u_m = \sum_k (1 + \frac{t\lambda_k}{m})^{-m} (u_0, w_k) \, w_k$。由帕塞瓦尔等式，只需对 $r = \frac{t\lambda_k}{m} > 0$ 证明
$$ 0 \le (1 + r)^{-m} - e^{-rm} \le \frac4m . $$
设$q = \frac{1}{1 + r}$和$p = e^{-r}$。则$p \le q$和$q - p \le q - (1 - r) = \frac{r^2}{1 + r}$。所以$q^m - p^m \le m (q - p) q^{m-1} \le m r^2 (1 + r)^{-m}$。对于$m \ge 2$，有$(1 + r)^m \ge \frac{m(m - 1)}{2} r^2$，其上界为$\frac{2}{m - 1} \le \frac4m$。对于$m = 1$，差值最多为$1$。
:::

::: solution exr:ewk-garding
*第一部分.* 取 $\hat u(\xi) = \int u(x) e^{-2\pi i x \cdot \xi} \, dx$，由普朗歇尔等式，对 $|\alpha| = |\gamma| = m$ 可得 $\int \partial^\alpha u \, \partial^\gamma u \, dx = (2\pi)^{2m} \int \xi^{\alpha + \gamma} |\hat u|^2 \, d\xi$。所以 $a(u, u) \ge (2\pi)^{2m} a_0 \int |\xi|^{2m} |\hat u|^2 \, d\xi$。又 $|\xi|^{2m} = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \xi^{2\alpha} \ge \sum_{|\alpha| = m} \xi^{2\alpha}$，由此得到 $a_0 |u|_m^2$。

*第二部分.* 设 $K$ 为阶数为 $m$ 的多重指标的个数。系数一致连续。因此存在 $r$，使得对 $|x - y| \le 2r$ 有 $|a_{\alpha\gamma}(x) - a_{\alpha\gamma}(y)| \le \frac{a_0}{2K}$。设 $y$ 是 $u$ 的支撑集内的一点，并把系数换成它们在 $y$ 处的值。$a(u, u)$ 的变化至多为 $\frac{a_0}{2K} \big( \sum_\alpha \lVert \partial^\alpha u \rVert \big)^2 \le \frac{a_0}{2} |u|_m^2$。使用第一部分。

*第三部分.* 由普朗歇尔等式，得 $\lVert u \rVert_{H^{m-1}}^2 = \int P |\hat u|^2 \, d\xi$ 和 $|u|_m^2 = \int Q |\hat u|^2 \, d\xi$，其中 $P$ 是次数为 $2m - 2$ 的多项式，并且 $Q(\xi) \ge \sum_i \xi_i^{2m} \ge n^{1 - m} |\xi|^{2m}$。所以当 $|\xi| \to \infty$ 时 $\frac PQ \to 0$，且 $P \le \varepsilon Q + C_\varepsilon$。

*第四部分.* 用有限多个半径为 $r$ 的球覆盖 $\bar U$。将单位分解除以它在 $\bar U$ 附近各平方之和的平方根，得到 $\eta_j$。由莱布尼茨法则，有 $\eta_j \partial^\alpha u = \partial^\alpha (\eta_j u) - R_{j\alpha}$ 和 $\lVert R_{j\alpha} \rVert \le C \lVert u \rVert_{H^{m-1}}$。设 $S = \sum_j |\eta_j u|_m^2$。对每个 $\delta > 0$，这给出
$$ |u|_m^2 = \sum_{j, \alpha} \lVert \eta_j \partial^\alpha u \rVert^2 \le (1 + \delta) S + C_\delta \lVert u \rVert_{H^{m-1}}^2 . $$
同样地，对每个 $\eta_j u$ 使用第二部分，
$$ a(u, u) = \sum_{j, \alpha, \gamma} \int_U a_{\alpha\gamma} \, \eta_j \partial^\alpha u \; \eta_j \partial^\gamma u \, dx \ge \sum_j a(\eta_j u, \eta_j u) - \delta S - C_\delta \lVert u \rVert_{H^{m-1}}^2 \ge \Big( \frac{a_0}{2} - \delta \Big) S - C_\delta \lVert u \rVert_{H^{m-1}}^2 . $$
当 $\delta$ 很小时，可得 $a(u, u) \ge \frac{3 a_0}{8} |u|_m^2 - C \lVert u \rVert_{H^{m-1}}^2$。现在用很小的 $\varepsilon$ 和第三部分，得到对检验函数的结论。两边在 $H^m(U)$ 中连续。
:::

::: solution exr:ewk-fem-order
包 `examples/N11/fem` 中的函数 `Corner` 生成 L 形区域的网格。增量的比值 $\frac{E_{2m} - E_m}{E_{4m} - E_{2m}}$ 为：

| $m$ | 正方形 | L形区域 |
| --- | --- | --- |
| $4$ | $3.61$ | $3.39$ |
| $8$ | $3.87$ | $3.35$ |
| $16$ | $3.96$ | $3.21$ |

我们有 $\lVert \nabla u \rVert^2 - E_m = \lVert \nabla (u - u_\mathcal{T}) \rVert^2$。若它接近 $\gamma h^2$，则比值接近 $4$。在正方形中，比值趋于 $4$。在 L 形区域中，比值下降。这表明误差大于 $h$ 阶，且 $u$ 不在 $H^2$ 中：如第四章所示，在内角附近 $u$ 的表现像 $r^{2/3}$。这样一部分的误差具有 $h^{4/3}$ 的阶，所以最终比值趋于 $2^{4/3} = 2.52$。在这些网格上，光滑部分仍占主导。
:::

::: solution exr:ewk-lean-energy
第一个陈述是一个平方除以一个正数。第二个陈述使用了第一个陈述，并结合了$s = G$、$t = Bm$和$\varepsilon = a_0$。

```lean
import Mathlib

theorem weighted_mean {s t ε : ℝ} (hε : 0 < ε) :
    s * t ≤ ε / 2 * s ^ 2 + 1 / (2 * ε) * t ^ 2 := by
  have h : ε / 2 * s ^ 2 + 1 / (2 * ε) * t ^ 2 - s * t
      = (ε * s - t) ^ 2 / (2 * ε) := by
    field_simp
    ring
  have : 0 ≤ (ε * s - t) ^ 2 / (2 * ε) := by positivity
  linarith

theorem energy_estimate {a₀ B G m a : ℝ} (h₀ : 0 < a₀)
    (ha : a₀ * G ^ 2 - B * G * m ≤ a) :
    a₀ / 2 * G ^ 2 ≤ a + B ^ 2 / (2 * a₀) * m ^ 2 := by
  have h := weighted_mean (s := G) (t := B * m) h₀
  have e : 1 / (2 * a₀) * (B * m) ^ 2 = B ^ 2 / (2 * a₀) * m ^ 2 := by ring
  nlinarith [h, e, ha]
```
:::
