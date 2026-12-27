---
title: 答案与解法
---

## 检查题的答案

::: answer chk:esy-opening
1. $-\mu \, \Delta u^1 - (\lambda + \mu) \, \partial_1 (\partial_1 u^1 + \partial_2 u^2) = f^1$ 和 $-\mu \, \Delta u^2 - (\lambda + \mu) \, \partial_2 (\partial_1 u^1 + \partial_2 u^2) = f^2$。
2. 对于平移，两者都是$0$。对于$u = \varepsilon x$，有$e(u) = \varepsilon I$和$\sigma(u) = (3\lambda + 2\mu) \, \varepsilon I$，这就是在各方向上都相同的压强或拉力。
3. $-\Delta u^1 = f^1 - \operatorname{div} F^1$和$-\Delta u^2 = f^2 - \operatorname{div} F^2$。两者没有耦合。
:::

::: answer chk:esy-ellipticity
1. 对于$|t| < 4$。在$p \otimes q$处，第二项是$t \, p^1 q_1 p^2 q_2$，且$|p^1 p^2| \le \frac12 |p|^2$，$|q_1 q_2| \le \frac12 |q|^2$。Legendre 条件要求$|t| < 2$。利用行列式，Legendre–Hadamard 条件对所有$t$成立。
2. 在$\sum_k |\nabla (\zeta_k u)|^2$中，交叉项含有$\sum_k \zeta_k \nabla \zeta_k$，它是$\sum_k \zeta_k^2$的梯度的一半。它等于$0$。
3. 不对。对于$u = (x_1, -x_2)$和$t = 3$，每一点处二次型都是$2 - 3 = -1$。边界值是关键。
:::

::: answer chk:esy-elasticity
1. $\nabla u = D^2 \psi$是对称的，所以$e(u) = \nabla u$。恒等式表明$\int |D^2 \psi|^2 \, dx$等于$\frac12 \int |D^2 \psi|^2 \, dx + \frac12 \int (\Delta \psi)^2 \, dx$。比值为$1$。
2. 边界值不为零。
3. $\nu = \frac14$和$E = \frac52 \mu$用于$\lambda = \mu$。对于$\lambda = 0$，有$\nu = 0$和$E = 2\mu$：长条不会变细。
:::

::: answer chk:esy-linear
1. 在情形 (a) 中处处都不成立，因为@eq:esy-legendre在每一点都成立。在情形 (b) 中，对于$\int A G : G \, dx$的下界：@eq:esy-garding-constant仅对$H_0^1$中的函数成立，而$G$是$\zeta w$的梯度。
2. 全局估计@thm:esc-global取$c \ge 0$的形式，其中右边不出现$\sup |u|$。它用到了@prop:emx-bound。对于方程组，除非已知唯一性，否则右边会保留$u$的范数。
3. 常数矩阵的散度是$0$。弱形式$\int M : \nabla \varphi \, dx = 0$对$\varphi \in H_0^1(B_R; \mathbb{R}^N)$成立。
4. 它用$n - 2\delta$代替了$n$。这足以在步骤 2 中证明$\nabla u$有界，于是步骤 3 中的指数为$n$。
:::

::: answer chk:esy-counterexample
1. $1.1362 \cdot 1.8638 = 2.1176$，且$2.1176 \cdot 17 = 36.0 = 3^2 \cdot 2^2$。
2. 其梯度大小为$r^{-(n - \gamma)}$，且$2(n - \gamma) > n$。因此能量无穷大，该函数不属于@eq:esy-dg-energy。
3. 不对。沿方向$\omega$的射线上，矩阵$B$是常数，且依赖于$\omega$。
4. 对$p \gamma < 3$成立，故对$p < 2.64$也成立。Meyers 定理（对满足@lem:esy-meyers的方程组成立）给出某个$p > 2$。这里我们看到，它不能给出每个$p$。
:::

::: answer chk:esy-giusti-miranda
1. $|\nabla u|^2 = \frac{1}{r^2} |I - \omega \otimes \omega|^2 = \frac{n-1}{r^2}$。积分$\int_0^1 r^{n-3} \, dr$在$n \ge 3$时有限。
2. $p = 1$和$q = \frac{2}{n-2}$：两边都是$2$。
3. $|B(z)| \le \sqrt n + \frac{4}{n-2}$，因为$\frac{|z \otimes z|}{1 + |z|^2} \le 1$。所以$a_1 = 1 + \big( \sqrt n + \frac{4}{n-2} \big)^2$。
:::

::: answer chk:esy-partial
1. 正长度的曲线满足$\mathcal{H}^1(S) > 0$，所以不可能是集合$S$。对于维数为$\frac12$的康托集，有$\mathcal{H}^1(S) = 0$。该定理并不排除它。
2. $E(0, r) = r^{2-n} \, \omega_n r^n \, |M|^2 = \omega_n |M|^2 r^2$.
3. 在 Hölder 不等式下对$\int \chi(g)^2 |\nabla u|^2 \, dx$。若$p = 2$，就需要$\chi(g)$的上确界，而这个上确界并不小。
4. 系数冻结在均值$m$处，而对$m$没有界。对所有$z$使用同一个模连续函数时，数值$\varepsilon$和$R_0$与$m$无关。
:::

::: answer chk:esy-plane
1. $|u| = r^{1 - \gamma} = r^{0.4472}$，所以指数是$0.4472$。这里在$p < \frac2\gamma = 3.62$时$\nabla u \in L^p$，而$1 - \frac2p$在$p \to \frac2\gamma$时趋于$1 - \gamma$。
2. $\Delta u = \Delta v \, (-\sin v, \cos v) - |\nabla v|^2 \, u$，且$|\nabla u|^2 = |\nabla v|^2$。故$-\Delta u = |\nabla u|^2 u$当且仅当$\Delta v = 0$。
3. 它是$r^{2 - 2\gamma}$的倍数，因此递减。该公式对满足$|u| = 1$的$\int |\nabla u|^2 \, dx$的极小元成立。德乔尔吉场极小化另一种能量，其系数依赖于$x$。
:::

::: answer chk:esy-computing
1. $u$的导数在$0$附近增长：每求一次导就带来一个因子$\frac{1}{|x|}$。取$h = 10^{-3} |x|$时，所有$x$的相对误差都相同，且该规则用到的点远离$0$。
2. 当$n = 3$时，$4 (3 - 2p)^2 - p (3 - p)$关于$p$的导数为$-16 (3 - 2p) - (3 - 2p) = -17 \, (3 - 2p)$。在$\gamma$处，它是$-17 \cdot 0.7276 = -12.37$。表中为$\frac{0.2542 + 0.2406}{0.04} = 12.37$。
3. 该因子是$2^{2\gamma - 2} = 2^{0.2724} = 1.208$，且$1.208 \cdot 61.43 = 74.2$。
:::

## 习题解答

::: solution exr:esy-count
*第 1 部分.* $3^4 = 81$。*第 2 部分.* 维数为$9$的空间上的对称映射有$\frac{9 \cdot 10}{2} = 45$个自由分量。*第 3 部分.* 对称矩阵空间的维数是$6$，所以共有$\frac{6 \cdot 7}{2} = 21$个数。若没有优选方向，就剩下两个：$\lambda$和$\mu$。
:::

::: solution exr:esy-rotation-part
*第 1 部分.* 由$u = (w_2 x_3 - w_3 x_2, \ w_3 x_1 - w_1 x_3, \ w_1 x_2 - w_2 x_1)$得到
$$ \nabla u = \begin{pmatrix} 0 & -w_3 & w_2 \\ w_3 & 0 & -w_1 \\ -w_2 & w_1 & 0 \end{pmatrix} . $$
它是反对称的。所以$e(u) = 0$，$\operatorname{div} u = 0$且$\sigma(u) = 0$。

*第 2 部分.* $\nabla u = R - I$，且$e(u) = (\cos\theta - 1) I$。当$\theta = 0.01$时这是$-0.00005 \, I$，当$\theta = \frac\pi2$时是$-I$。真正的旋转不改变长度，所以应变应为$0$。误差关于$\theta$是二阶的。@eq:esy-strain是为小梯度建立的。
:::

::: solution exr:esy-rank-one
*第 1 部分.* $\det(p \otimes q) = p^1 q_1 \, p^2 q_2 - p^1 q_2 \, p^2 q_1 = 0$。

*第 2 部分.* 若行列式为$0$，则两行线性相关。因此两行都是某个向量$q$的倍数，倍数分别为$p^1$和$p^2$。

*第 3 部分.* 二次型恰好对行列式为$0$的矩阵与$t$无关，这些矩阵正是$p \otimes q$。在这些矩阵上，其值为$|p|^2 |q|^2$。因此 Legendre–Hadamard 条件无法察觉$t$。
:::

::: solution exr:esy-hedgehog-power
正如@chk:esy-giusti-miranda所述，$|\nabla u|^2 = \frac{n-1}{s^2}$在半径为$s$的球面上成立，该球面的面积为$n \omega_n s^{n-1}$。所以
$$ \int_{B_r} |\nabla u|^2 \, dx = (n - 1) \, n \omega_n \int_0^r s^{n-3} \, ds = \frac{(n-1) n \omega_n}{n - 2} \, r^{n-2} , \qquad E(0, r) = \frac{(n-1) n \omega_n}{n - 2} . $$
对于$n = 3$这是$2 \cdot 3 \cdot \frac{4\pi}{3} \, r = 8\pi r$。对于$n = 4$它是$\frac{3 \cdot 4}{2} \cdot \frac{\pi^2}{2} \, r^2 = 3\pi^2 r^2$。
:::

::: solution exr:esy-separate-proof
*第 1 部分.* 有$\pm 2 \det \xi = \pm 2 (\xi_1^1 \xi_2^2 - \xi_2^1 \xi_1^2) \le |\xi|^2$，因为差值为
$$ |\xi|^2 \mp 2 \det \xi = (\xi_1^1 \mp \xi_2^2)^2 + (\xi_2^1 \pm \xi_1^2)^2 \ge 0 . $$
取上号时，等号在$\xi_1^1 = \xi_2^2$、$\xi_2^1 = -\xi_1^2$时成立，即旋转矩阵的倍数。取下号时，得到反射的倍数。

*第 2 部分.* 由第 1 部分，当$|\xi| = 1$时，$|\xi|^2 + t \det \xi$的最小值是$1 - \frac{|t|}{2}$，且可以取到。这是第一个结论。在$p \otimes q$上，由@exr:esy-rank-one，该形式等于$|p \otimes q|^2 = |p|^2 |q|^2$，这是第二个结论。对于第三个结论，设$u \in C_c^\infty(U; \mathbb{R}^2)$。则
$$ \det \nabla u = \partial_1 u^1 \, \partial_2 u^2 - \partial_2 u^1 \, \partial_1 u^2 = \partial_1 (u^1 \, \partial_2 u^2) - \partial_2 (u^1 \, \partial_1 u^2) , $$
而紧支集函数导数的积分为$0$。两边关于$H^1$连续，因为$|\det \xi - \det \eta| \le |\xi - \eta| (|\xi| + |\eta|)$。所以结论在$H_0^1(U; \mathbb{R}^2)$中成立。
:::

::: solution exr:esy-rigid
*第 1 部分.* $\nabla u = W$，且$W + W^T = 0$。

*第 2 部分.* 右边是$\frac12 (\partial_i \partial_j u^k + \partial_i \partial_k u^j) + \frac12 (\partial_j \partial_i u^k + \partial_j \partial_k u^i) - \frac12 (\partial_k \partial_i u^j + \partial_k \partial_j u^i)$。四项相互抵消。

*第 3 部分.* 取球$B \Subset U$，设$u_\delta$是$u$的光滑化。则$e(u_\delta) = 0$，并由第 2 部分，$u_\delta$的所有二阶导数在$B$上等于$0$。所以$\nabla u_\delta$在$B$上是常数，当$\delta \to 0$时$\nabla u$也是常数。因此每个$\partial_i u^k$在$U$中有弱梯度$0$。由@prop:esb-constant，$\nabla u = W$在$U$中为常数。由$e(u) = 0$，矩阵$W$是反对称的，而$u - Wx$的梯度是$0$，所以它是一个常向量$b$。

*第 4 部分.* $n + \frac{n(n-1)}{2} = \frac{n(n+1)}{2}$。在平面上这是$3$，在空间中这是$6$。
:::

::: solution exr:esy-korn-sharp
*第 1 部分.* 设$\psi \in C_c^\infty(U)$是一个不恒为$0$的函数。向量场$w = (\partial_2 \psi, -\partial_1 \psi, 0, \dots, 0)$满足$\operatorname{div} w = 0$。它不是$0$，否则$\psi$就不依赖于$x_1$，而它却有紧支集。

*第二部分.* 由@eq:esy-korn-identity可知，商至多为$2$，且至少为$1$，因为$|\operatorname{sym} \xi| \le |\xi|$。取$w$，同第一部分，其支撑位于一个小球内；再在另一个小球内取$v = \nabla \chi$，其中$\chi \in C_c^\infty$，$\chi \ne 0$。场$u_s = (1 - s) v + s w$、$0 \le s \le 1$不为$0$。商关于$s$连续。由@chk:esy-elasticity可知，它对$s = 0$为$1$；对$s = 1$为$2$。
:::

::: solution exr:esy-triangular
*第一部分.* 由@cor:esy-existence与$N = 1$可知，第一个方程有且仅有一个解$u^1 \in H_0^1(U)$。则$F = -c \nabla u^1$在$L^2$中，且$-\operatorname{div}(b \nabla u^2) = f^2 - \operatorname{div} F$有且仅有一个解$u^2$。

*第二部分.* 设$c_1$是$|c|$的一个界，其中$c_1 \ge a_0$；并设$w = \frac1K u^2$。用$K$除第二个方程。新系统的形式为
$$ a \xi^1 \cdot \xi^1 + b \xi^2 \cdot \xi^2 + \tfrac1K c \xi^1 \cdot \xi^2 \ge a_0 |\xi|^2 - \frac{c_1}{K} |\xi^1| |\xi^2| \ge \Big( a_0 - \frac{c_1}{2K} \Big) |\xi|^2 . $$
$K = \frac{c_1}{a_0}$给出了常数$\frac{a_0}{2}$。因此，该条件依赖于我们测量未知量的单位。

*第三部分.* 对于$u^1$而言，这是@thm:edg-holder。如果$a$是霍尔德连续的，则由@thm:esc-divergence在小球上应用可知，$\nabla u^1$在紧子集上有界。因此，在每个球$B \Subset U$上都有$F = -c \nabla u^1 \in L^\infty(B)$，且@thm:edg-holder适用于$-\operatorname{div}(b \nabla u^2) = -\operatorname{div} F$在$B$中。
:::

::: solution exr:esy-density-curve
*第一部分.* 对$x \ne 0$，函数$g$在$x$附近有界，积分至多为$C r^n$。因此对所有$s < n$有$x \notin S$。在$0$处有$r^{-s} \int_{B_r} g \, dy = \frac{n \omega_n}{n - a} \, r^{n - a - s}$。所以对$n - a \le s < n$有$S = \{0\}$，且当$s$更小时$S$为空集。这里$s > 0$，所以$\mathcal{H}^s(\{0\}) = 0$，如引理所述。

*第二部分。* 线段外的点不在$S$中，如同第一部分所述。在线段上的一个点$x$处，球包含一个边长为$\sqrt2 \, r$的正方形，且位于一个边长为$2r$的正方形内。因此$\int_{B_r(x)} g \, dy$介于$r \int_0^r t^{-a} \, dt = \frac{r^{2-a}}{1 - a}$的两个倍数之间。故$S$是$2 - a \le s < 2$的线段。这些$s$大于$1$，然后线段的$\mathcal{H}^s$是$0$。

*第三部分。* 根据带$s = 1 < n$的引理，集合$S$具有$\mathcal{H}^1(S) = 0$。长度为正的曲线具有$\mathcal{H}^1(\Gamma) > 0$，因此它不是$S$的子集。
:::

::: solution exr:esy-giusti-miranda-proof
*第一部分.* 有$\nabla u = \frac1r (I - \omega \otimes \omega)$。该矩阵与$\omega \otimes \omega$的乘积为$0$，与$I$的乘积为$\frac{n-1}{r}$。所以$B : \nabla u = \frac{(n-1) p}{r}$，通量为$r^{-1} (a I + b \, \omega \otimes \omega)$，其中
$$ a = 1 + (n - 1) p^2 , \qquad b = (n - 1) pq - 1 . $$
由@eq:esy-dg-divergence与$\gamma = 1$得，散度为$r^{-2} \big( -a + (n - 2) b \big) \omega$，且
$$ -a + (n - 2) b = (n - 1) \big( (n - 2) pq - p^2 - 1 \big) . $$
当且仅当@eq:esy-gm-condition成立时，它为$0$。

*第二部分.* $\frac{z \otimes z}{1 + |z|^2}$的分量光滑，绝对值至多为$1$，所以系数光滑且有界。该形式为$|\xi|^2 + (B(z) : \xi)^2 \ge |\xi|^2$。在$z = u(x)$处有$p = 1$和$q = \frac{2}{n-2}$，第一部分给出对所有$x \ne 0$有$\operatorname{div}(A(u) \nabla u) = 0$。由@exr:esy-hedgehog-power，并仿照@prop:esb-powers的证明，$u$属于$H^1(B_1; \mathbb{R}^n)$。点$0$的处理仿照@thm:esy-de-giorgi的证明：在$0$附近为$0$的测试函数在$H_0^1(B_1; \mathbb{R}^n)$中稠密。
:::

::: solution exr:esy-plancherel
*第一部分.* 设$\zeta \in C_c^\infty(U)$，$\zeta \ne 0$，且设$u$为本题中的函数。则
$$ \nabla u = -k \, \zeta \sin(k q \cdot x) \, p \otimes q + \cos(k q \cdot x) \, p \otimes \nabla \zeta . $$
代入@eq:esy-garding-constant，除以$k^2$，令$k \to \infty$。所有含$\nabla \zeta$的项都趋于$0$。利用$I_k = \int \zeta^2 \sin^2 (k q \cdot x) \, dx$，其余部分为$I_k \, A(p \otimes q) : (p \otimes q) \ge a_0 I_k |p|^2 |q|^2 - \frac{C}{k}$。对$q \ne 0$，有$\sin^2 s = \frac12 - \frac12 \cos 2s$，两次分部积分表明$\int \zeta^2 \cos(2k q \cdot x) \, dx \to 0$。因此$I_k \to \frac12 \int \zeta^2 \, dx > 0$。

*第二部分.* 由$\widehat{\partial_j u^\beta} = 2\pi i \xi_j \hat u^\beta$和$A \nabla u : \nabla u = \lambda (\operatorname{div} u)^2 + 2\mu |e(u)|^2$得
$$ \int A \nabla u : \nabla u \, dx = 4\pi^2 \int \big( \mu |\xi|^2 |\hat u|^2 + (\lambda + \mu) |\xi \cdot \hat u|^2 \big) \, d\xi , $$
因为$2 |\operatorname{sym}(\hat u \otimes \xi)|^2 = |\hat u|^2 |\xi|^2 + |\xi \cdot \hat u|^2$对复的$\hat u$也成立。由柯西-施瓦茨不等式，$|\xi \cdot \hat u|^2 \le |\xi|^2 |\hat u|^2$。所以括号内的量至少为$\min(\mu, \lambda + 2\mu) \, |\xi|^2 |\hat u|^2$，且$4\pi^2 \int |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2 \, dx$。
:::

::: solution exr:esy-no-maximum
*第一部分.* 函数$x_1 x_j$、$j \ge 2$是调和函数，所以$\Delta u = -2n \, e_1$。此外$\operatorname{div} u = -2x_1 + k (n - 1) x_1$。方程为$2n\mu - (\lambda + \mu) \big( k (n - 1) - 2 \big) = 0$，所以
$$ k = \frac{d}{n - 1} , \qquad d = 2 + \frac{2n\mu}{\lambda + \mu} = \frac{2 \big( (n + 1) \mu + \lambda \big)}{\lambda + \mu} . $$

*第二部分.* $u^1 = 1 - |x|^2$在$\partial B_1$上为$0$，在$0$处为$1$。

*第三部分.* 在$\partial B_1$上有$|u|^2 = k^2 x_1^2 (1 - x_1^2)$。最大值为$\frac{k^2}{4}$，在$x_1^2 = \frac12$处取得。在假设$\lambda > 0$下，有$d > 0$。于是$\frac k2 < 1$意味着$d < 2 (n - 1)$，即$(n + 1) \mu + \lambda < (n - 1)(\lambda + \mu)$，也就是$2\mu < (n - 2) \lambda$。所以$\max_{\partial B_1} |u| < 1 = |u(0)|$。当$n = 3$且$\lambda = 8\mu$时，有$d = \frac83$，球面上的最大值为$\frac23$。

*第四部分.* 此时系统为$-\mu \, \Delta u = 0$。每个分量都是调和的，满足最大值原理；由@exr:esy-diagonal，$|u|$也满足最大值原理。
:::

::: solution exr:esy-diagonal
*第一部分.* 设$t^\alpha = \frac{u^\alpha}{v}$，则$\sum_\alpha (t^\alpha)^2 \le 1$。函数$s \mapsto \sqrt{\varepsilon^2 + |s|^2}$光滑且导数有界。如同@prop:esb-chain，对$N$个变量的函数，有$v \in H^1(U)$和$\nabla v = \sum_\alpha t^\alpha \nabla u^\alpha$。同理，$t^\alpha$有界且属于$H^1(U)$，其中$\nabla t^\alpha = \frac1v (\nabla u^\alpha - t^\alpha \nabla v)$。设$\varphi \in C_c^\infty(U)$，$\varphi \ge 0$。用$\varphi t^\alpha$测试方程$\alpha$并相加：
$$ 0 = \int a \nabla v \cdot \nabla \varphi \, dx + \int \frac{\varphi}{v} \Big( \sum_\alpha a \nabla u^\alpha \cdot \nabla u^\alpha - a \nabla v \cdot \nabla v \Big) \, dx . $$
形式$|w|_a^2 = a w \cdot w$是范数的平方。所以$|\nabla v|_a \le \sum_\alpha |t^\alpha| \, |\nabla u^\alpha|_a \le \big( \sum_\alpha |\nabla u^\alpha|_a^2 \big)^{1/2}$，最后一个括号非负。因此$\int a \nabla v \cdot \nabla \varphi \, dx \le 0$。

*第二部分.* 当$\varepsilon \to 0$时，在$L^2$中有$v \to |u|$，且$|\nabla v|$在$L^2$中有界。所以沿某个序列弱收敛，$\nabla v \to \nabla |u|$，并且不等式在极限中仍成立。对子解$|u|$来说，这个界是@thm:edg-bounded。这是关于单个函数的命题，所以$C$只依赖于$n$、$a_0$和$a_1$。

*第三部分.* 这是对子解$|u|$、$k_0 = K$的@thm:emx-weak-solutions。$u$的值不能超出半径为$K$的球，尽管每个单独方程只给出$|u^\alpha| \le K$。

*第四部分.* 在和中：$\sum_\alpha t^\alpha a \nabla u^\alpha = a \nabla v$。对于不同的矩阵$a^\alpha$，第一个积分不仅依赖于$\nabla v$，还依赖于其他量。每个分量仍然有界，由@thm:edg-bounded可知；但$|u|$未必满足最大值原理。
:::

::: solution exr:esy-harmonic-map
*第一部分.* 当$|t|$很小时，有$|u + t\varphi|^2 = 1 + 2t \, u \cdot \varphi + t^2 |\varphi|^2 \ge \frac14$，且$u_t$是$u$、$\varphi$和$t$的光滑函数。所以$\nabla u_t$是$t$的$3$次多项式除以$|u + t\varphi|$的幂，其系数至多为$C (1 + |\nabla u|)$。可以在积分号下求导。在$t = 0$处，$u_t$的导数为$\psi = \varphi - (u \cdot \varphi) u$，所以$|\nabla u_t|^2$的导数为$2 \, \nabla u : \nabla \psi$。由$|u|^2 = 1$得$\sum_\alpha u^\alpha \nabla u^\alpha = 0$，因此
$$ \nabla u : \nabla \big( (u \cdot \varphi) u \big) = (u \cdot \varphi) |\nabla u|^2 + \sum_\alpha u^\alpha \, \nabla u^\alpha \cdot \nabla (u \cdot \varphi) = |\nabla u|^2 \, u \cdot \varphi . $$
所以$\int \nabla u : \nabla \psi \, dx = 0$为@eq:esy-harmonic-map。

*第二部分.* $\Delta (x_\alpha r^{-1}) = x_\alpha \Delta r^{-1} + 2 \, \partial_\alpha r^{-1} = (3 - n) x_\alpha r^{-3} - 2 x_\alpha r^{-3} = -(n - 1) \, r^{-2} \, \frac{x_\alpha}{r}$，且$|\nabla u|^2 = (n - 1) r^{-2}$。

*第三部分.* 由@exr:esy-hedgehog-power知能量有限，且$u \in H^1(B_1; \mathbb{R}^3)$。对$\varphi \in C_c^\infty(B_1; \mathbb{R}^3)$，当$0$附近为$0$时，第二部分和一次分部积分给出@eq:esy-harmonic-map。对一般的$\varphi$，取函数$\xi_k$满足$0 \le \xi_k \le 1$，在$0$附近$\xi_k = 1$，$\lVert \nabla \xi_k \rVert \to 0$，且几乎处处$\xi_k \to 0$，如同@exr:esb-point-capacity。对$(1 - \xi_k) \varphi$使用方程，先作光滑化。左边收敛，因为$\nabla(\xi_k \varphi) \to 0$属于$L^2$；右边由控制收敛定理收敛，界为$|\nabla u|^2 \sup |\varphi|$。
:::

::: solution exr:esy-degiorgi
*第一部分.* 如同@eq:esy-dg-gradient，$B : \nabla u = c \, r^{-\gamma}$，其中$c = p (n - \gamma) + q (1 - \gamma)$。通量有$a = 1 + cp$和$b = cq - \gamma$。由@eq:esy-dg-divergence，散度为$0$当且仅当
$$ \big( p (n - \gamma) + q (1 - \gamma) \big) \, \big( (n - 1 - \gamma) q - \gamma p \big) = \gamma (n - \gamma) . $$
当$\gamma < \frac n2$时，能量有限；点$0$的处理同@thm:esy-de-giorgi的证明。当$\gamma = 1$时，这是@eq:esy-gm-condition。

*第二部分.* 对这个$B$，两个因子都是$K (n - 1)(n - 2\gamma)$。所以
$$ K^2 = \frac{\gamma (n - \gamma)}{(n - 1)^2 (n - 2\gamma)^2} . $$
右边在$(0, \frac n2)$上从$0$增加到$\infty$，所以$\gamma$和$K$互相确定。当$\gamma > 1$时，解无界，即$K > \frac{1}{(n - 2) \sqrt{n - 1}}$。德乔吉的系统有$K = 1$。在平面中这个界为无穷大，与@cor:esy-plane一致。

*第三部分.* 这里有$a_0 = 1$和$a_1 = 1 + K^2 n^2 (n - 1)$。对于无界解，有$\frac{a_1}{a_0} > 1 + \frac{n^2}{(n - 2)^2}$，并且每个这样的数都会出现。当$n = 3$时，极限为$10$；当$n \to \infty$时，它趋于$2$。由@rem:esy-close可知，存在一个大于$1$的数，小于这个数时这种情况不可能发生。

*第四部分。* 被积函数是梯度的二次型，其系数依赖于$x$，形式如@eq:esy-dg-energy所示。比较定理是某一函数的极值线的连续性[@degiorgi1957]。将论文中的指数与@eq:esy-dg-exponent对比，并注意到该论文共有三页。
:::

::: solution exr:esy-giusti-miranda-paper
*第一部分.* 取$A_k(y) = A \big( x_k + R_k y, \, m_k + \varepsilon_k v_k(y) \big)$时，在$B_1$中有$\operatorname{div}(A_k \nabla v_k) = 0$。积分为$\frac{R_k^2}{\varepsilon_k^2} R_k^{-n} \int_{B_{R_k}(x_k)} |\nabla u_k|^2 \, dx = 1$。

*第二部分.* $v_k$的均值为$0$，因此由@eq:esy-poincare可知，该序列在$H^1(B_1; \mathbb{R}^N)$中有界。由@thm:esm-rellich-kondrachov可知，存在一个子列：它在$L^2$中收敛于$v$，并且几乎处处收敛；同时$\nabla v_k \to \nabla v$在$L^2$中弱收敛。映射$A(x_k, m_k)$以$a_1$为界，因此对某个子列，它们收敛到一个常值映射$A_0$，其界中的常值相同。由@eq:esy-modulus可知，$|A_k(y) - A(x_k, m_k)| \le \chi(R_k^2 + \varepsilon_k^2 |v_k(y)|^2) \to 0$几乎处处成立。对于检验函数$\varphi$，由控制收敛定理，函数$A_k^T \nabla \varphi$在$L^2$中收敛，且$\nabla v_k$弱收敛。因此$\int A_0 \nabla v : \nabla \varphi \, dy = 0$。

*第三部分。* 所有球的中心是$0$，$m$是$v$在$B_{2\tau}$上的平均值。由@lem:esy-caccioppoli(a)
$$ \int_{B_\tau} |\nabla v_k|^2 \, dy \le \frac{C}{\tau^2} \int_{B_{2\tau}} |v_k - m|^2 \, dy \to \frac{C}{\tau^2} \int_{B_{2\tau}} |v - m|^2 \, dy \le C \int_{B_{2\tau}} |\nabla v|^2 \, dy \le C \tau^n . $$
最后一步是@eq:esy-decay，并用上了$\int_{B_1} |\nabla v|^2 \, dy \le 1$。假设说的是$\tau^{2-n} \int_{B_\tau} |\nabla v_k|^2 \, dy > K \tau^2$。当$k \to \infty$时，我们得到$K \le C$。所以当$K > C$时这是不可能的：如果$R$和$E(x_0, R)$足够小，那么$E(x_0, \tau R) \le K \tau^2 E(x_0, R)$。而@lem:esy-small-energy的证明中重复的正是这一步。

*第四部分.* 先写出它们对系数的假设，并与@thm:esy-partial中的假设比较。然后寻找在迭代开始时在球上很小的量，以及度量它不小之处的引理。@giaquinta1983第IV章和第VI章包含本题的间接方法和@sec:esy-partial的直接方法。
:::

::: solution exr:esy-residual-compute
*第一部分.* $p = \gamma \pm 0.02$和$\gamma \pm 0.05$的值在@ex:esy-residual-table中。@eq:esy-dg-polynomial中因子的符号在$p < \gamma$时为正，此时残差指向远离$0$的方向。当$p > \gamma$时，它指向$0$。

*第二部分.* 从区间$[0.1, \frac n2]$和一个点$x$开始，根据残差与$x$的乘积的符号将区间对半分。结果在$B$那一行。

*第三部分.* 由@exr:esy-degiorgi与$K = \frac12$、$1$及$2$可得精确值为$\frac n2 \Big( 1 - \frac{1}{\sqrt{4K^2 (n-1)^2 + 1}} \Big)$。程序也得到相同的数值：

| 耦合 | $n = 3$ | $n = 4$ | $n = 5$ |
| --- | --- | --- | --- |
| $\frac12 B$ | $0.8292$ | $1.3675$ | $1.8937$ |
| $B$ | $1.1362$ | $1.6712$ | $2.1899$ |
| $2B$ | $1.3139$ | $1.8339$ | $2.3441$ |

除$n = 3$和$\frac12 B$的情况外，所有解都是无界的。此时$|u| = |x|^{0.1708}$，且解是Hölder连续的。
:::

::: solution exr:esy-lean-exponent
用$\frac1s$代替根号，得到$\gamma (n - \gamma) = \frac{n^2}{4} \big( 1 - \frac{1}{s^2} \big)$。乘以$s^2$，并代入$s^2 - 1 = (2n - 2)^2$。

```lean
import Mathlib

/-- The exponent of De Giorgi's example. -/
theorem de_giorgi_exponent (n s γ : ℝ) (hs : 0 < s) (h : s ^ 2 = (2 * n - 2) ^ 2 + 1)
    (hγ : γ = n / 2 * (1 - 1 / s)) :
    γ * (n - γ) * ((2 * n - 2) ^ 2 + 1) = n ^ 2 * (n - 1) ^ 2 := by
  have h1 : γ * (n - γ) * s ^ 2 = n ^ 2 / 4 * (s ^ 2 - 1) := by
    rw [hγ]
    field_simp
    ring
  rw [← h, h1, h]
  ring

/-- The number s of the text is a square root. -/
example (n : ℝ) : √((2 * n - 2) ^ 2 + 1) ^ 2 = (2 * n - 2) ^ 2 + 1 :=
  Real.sq_sqrt (by positivity)
```
:::
