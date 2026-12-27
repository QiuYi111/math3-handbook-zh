---
title: 答案与解法
---

## 自我检测

::: answer chk:hcz-opening
1. $|\xi_i \xi_j| \le \frac12 (\xi_i^2 + \xi_j^2) \le \frac12 |\xi|^2$对所有$i \ne j$成立。因此乘子至多为$\frac12$。
2. 设$u(x) = v(x_1) w(s x_2)$，其中$v, w \ne 0$，且$s \to 0$。则$\Delta u = \partial_1^2 u + s^2 v(x_1) w''(s x_2)$。$\partial_1^2 u$的范数为$s^{-1/2} \lVert v'' \rVert_2 \lVert w \rVert_2$，而最后一项的范数比它多一个$s^2$的因子。因此两范数之商趋于$1$。
3. 只有$a = n$。幂在$0$附近对$a < n$可积，而离$0$很远时对$a > n$可积。因此$a = n$在两端都失效。
:::

::: answer chk:hcz-decomposition
1. 当$\alpha = 3$时，唯一的停止立方体是$[0, \frac14)$，其均值为$4$。因此那里有$g = 4$，而$b$在$[0, \frac18)$上为$4$，在$[\frac18, \frac14)$上为$-4$。当$\alpha = 9$时没有停止立方体，因此$g = f$，并且$b = 0$。
2. 没有平均值高于$\alpha$，所以$g = f$，且$b = 0$。
3. 是。$g$取$f$的值以及$f$的平均值。否：在$Q_k$上$f = 0$时，$b = -m_k$。但$|b| \le \max(f, m_k)$在$Q_k$上成立。
:::

::: answer chk:hcz-weak
1. 在@eq:hcz-bad-part中，那里减去了$K(x, z_k) \int b_k \, dy = 0$。没有它，我们就只能用$|K(x, y)| \le A |x - y|^{-n}$，而它离$Q_k$很远时不可积。不可能对$k$求和。
2. $K = 0$。结论是$|\{|af| > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$，其中$C = \sup |a|$，这就是马尔可夫不等式。
3. 一开始$T$仅在$L^2$上有定义。对于$f \in L^1 \cap L^2$，所有$b_k$和$g$都在$L^2$内，且$\sum_k Tb_k$在$L^2$中收敛到$Tb$。对于其他$f \in L^1$，符号$Tf$在@lem:hcz-extension之前没有意义。
:::

::: answer chk:hcz-main
1. 对$|x|^{-n}$，@eq:hcz-cancel不成立。对$|x|^{-n} \sin |x|$，积分$n\omega_n \int_r^R \frac{\sin t}{t} dt$有界，但@eq:hcz-smooth不成立。若$|y| = 1$，则当$|x|$很大时，正弦因子的变化不会变小，所以积分像$\int \frac{dt}{t}$一样发散。
2. $|K_t(x)| \le A t^{-n} |x/t|^{-n} = A |x|^{-n}$。在两个积分中令$x = tx'$和$y = ty'$。
3. 映射$x \mapsto -x$改变$\int_{r < |x| < R} K \, dx$的符号，所以这个积分对所有$r < R$都等于$0$。
:::

::: answer chk:hcz-homogeneous
1. $\theta = \pm 1$给出$-\frac{i\pi}{2} \big( \frac1\pi \operatorname{sgn} \omega + \frac1\pi \operatorname{sgn} \omega \big) = -i \operatorname{sgn} \xi$，因为$\log 1 = 0$。
2. $\int m(\omega) \, d\sigma(\omega) = \int \Omega(\theta) c \, d\sigma(\theta) = 0$，因为括号函数在$\omega$上的积分$c$与$\theta$无关。这个恒等式的符号是$1$。它不是这种核的奇异积分。
3. 在$T_\varepsilon f$的第二种形式中，有$\Omega(-\theta) = -\Omega(\theta)$，这给出负号。
:::

::: answer chk:hcz-riesz
1. 乘子满足$\overline{-i \xi_j / |\xi|} = i \xi_j / |\xi|$，因此由普朗歇尔定理得到该恒等式。核是实值的，所以实值$f$的截断也是实值的。
2. $\partial_j$的乘子是$2\pi i \xi_j = -(-i \xi_j / |\xi|) \, 2\pi |\xi|$。又有$\sum_j (-i \xi_j / |\xi|) (2\pi i \xi_j) = 2\pi |\xi|$。
3. 由普朗歇尔定理可知 $\int \sum_j \frac{\xi_j^2}{|\xi|^2} |\hat f|^2 \, d\xi = \lVert f \rVert_2^2$。
:::

::: answer chk:hcz-truncations
1. $K = 0$，所以对所有的$\varepsilon$，$T_\varepsilon = 0$，并且$T^* f = 0$，而$Tf = f$。
2. 柯尔莫哥洛夫不等式，其中常数$\frac{1}{1 - r}$变为无穷大。弱$L^1$中的函数不一定在$B$上可积。
3. $|Tf(x)| = \lim |T_\varepsilon f(x)| \le \sup_\varepsilon |T_\varepsilon f(x)|$ 几乎对每一个 $x$ 成立。
:::

::: answer chk:hcz-vector
1. 由@chk:hcz-riesz的第3部分可知，它是$1$。核是长度为$c_n |x|^{-n}$的向量$c_n x |x|^{-n-1}$，所以$\big\lVert (\sum_j |R_j f|^2)^{1/2} \big\rVert_p \le C_n \max(p, p') \lVert f \rVert_p$。
2. 左边至多为$\sum_j \lVert T f_j \rVert_p \le C \sum_j \lVert f_j \rVert_p$，后者至多为右边范数的$CN$倍。因此常数会随$N$增大。
3. $\partial_1 \partial_2 (x_1 x_2 u) = u + x_1 \partial_1 u + x_2 \partial_2 u + x_1 x_2 \partial_1 \partial_2 u$。在$0$处，它就是$u_\varepsilon(0) = \log \varepsilon^2$。
:::

::: answer chk:hcz-computing
1. $|a_j|$在所有位置上的平均值是$1$。前两个的平均值是$2 > \frac32$，因此它们构成一个停止立方体，具有$g = 1$。后两个的平均值是$0$。所以$g = (1, 1, 0, 0)$和$b = (2, -2, 0, 0)$。
2. $1$个、$4$个和$16$个数上的平均值分别是$1$、$\frac14$和$\frac{1}{16}$。因此表格得到$16$个数值，停止立方体是正方形$[0, 2)^2$。
3. 这里$k = \pm(3, 4)$且$|k| = 5$，所以$R_1 f = \frac35 \sin 2\pi (3x_1 + 4x_2)$。
:::

## 解法

::: solution exr:hcz-block
在$[0, 1)$、$[0, 2)$、$[0, 4)$、$[0, 8)$上的均值分别是$1$、$\frac12$、$\frac14$、$\frac18$。最后一个不超过$\alpha$，所以唯一的停时立方体是$[0, 4)$。那里$g = \frac14 = 2\alpha$，并且$b$在$[0, 1)$上是$\frac34$，在$[1, 4)$上是$-\frac14$。
:::

::: solution exr:hcz-mean-zero
第一个和第三个是奇函数，所以它们的平均值是$0$。第四个是$\frac{x_1^2 - x_2^2}{|x|^4}$，因为$x_1^4 - x_2^4 = (x_1^2 - x_2^2)|x|^2$，所以它的平均值也是$0$。在圆周上，第二个是$\cos^2 \varphi$，其平均值为$\frac12$。因此$\frac{x_1^2}{|x|^4} - \frac{1}{2|x|^2}$的平均值是$0$。
:::

::: solution exr:hcz-r1r2
该符号是$(-i)^2 \frac{\xi_1 \xi_2}{|\xi|^2} = -\frac{\xi_1 \xi_2}{|\xi|^2}$。由@ex:hcz-symbol，平面中的核是$\frac{x_1 x_2}{\pi |x|^4}$。
:::

::: solution exr:hcz-scaling
在$T_\varepsilon$中作代换$y = \frac{y'}{r}$，对$f_r(x) = f(rx)$得到$T(f_r) = (Tf)_r$。由于$\lVert f_r \rVert_p = r^{-n/p} \lVert f \rVert_p$，关于$f_r$的估计说明$\lVert Tf \rVert_q \le C r^{n/q - n/p} \lVert f \rVert_p$对所有$r > 0$成立。若$p \ne q$，令$r \to 0$或$r \to \infty$，使右边趋于$0$。于是$Tf = 0$对所有这样的$f$成立，且它们在$L^2$中稠密。
:::

::: solution exr:hcz-gradient
设$|x - z| > 2|y - z|$。从$x - z$到$x - y$的线段长为$|y - z| < \frac12 |x - z|$，所以线上各点到$0$的距离至少为$\frac12 |x - z|$。沿该线段对$\nabla k$积分得
$$ |k(x - y) - k(x - z)| \le |y - z| \, A \Big( \frac{|x - z|}{2} \Big)^{-n-1} = 2^{n+1} A \, \frac{|y - z|}{|x - z|^{n+1}} . $$
这是条件2，条件3是对$k(x - y) - k(w - y)$的相同上界。现在使用@eq:hcz-kernel-hormander。
:::

::: solution exr:hcz-riesz-lower
由@eq:hcz-riesz-squares得$f = -\sum_j R_j (R_j f)$。所以由@cor:hcz-riesz-norm得$\lVert f \rVert_p \le \lVert H \rVert_p \sum_j \lVert R_j f \rVert_p$。
:::

::: solution exr:hcz-ball
设$x = (1 + h, 0)$，其中$0 < h < \frac1{10}$。该点在闭球外，所以$R_1 1_B(x) = \frac{1}{2\pi} \int_B \frac{x_1 - y_1}{|x - y|^3} dy$，且被积函数为正。设$y = x - r(\cos \varphi, \sin \varphi)$，其中$|\varphi| \le \frac\pi4$且$5h \le r \le \frac45$。则$2(1 + h) r \cos \varphi \ge 1.4 \, r \ge 3h + r^2$，所以$|y|^2 = (1 + h)^2 - 2(1 + h) r \cos \varphi + r^2 \le 1$。因此$y \in B$，且
$$ R_1 1_B(x) \ge \frac{1}{2\pi} \int_{-\pi/4}^{\pi/4} \cos \varphi \, d\varphi \int_{5h}^{4/5} \frac{dr}{r} = \frac{\sqrt2}{2\pi} \log \frac{4}{25h} . $$
当$h \to 0$时，这趋于$\infty$。在闭球外，$R_1 1_B$连续，所以它在正测度集上无界。
:::

::: solution exr:hcz-not-l1
设$m = \int f \, dx$且$s > 0$。选取$\rho$，使$f_2 = f 1_{\{|x| > \rho\}}$满足$\lVert f_2 \rVert_1 \le \min(s, \frac m2)$，并设$f_1 = f - f_2$。对$R \ge 4\rho$，令$E_R$为使$R < |x| < 2R$且$x_1 \ge \frac12 |x|$成立的集合。它的测度为$\kappa R^n$，其中$\kappa > 0$。对$x \in E_R$和$|y| \le \rho$，有$x_1 - y_1 \ge \frac14 |x|$和$|x - y| \le 2|x|$。于是由@prop:hcz-kernel-formula，在$E_R$上几乎处处有
$$ R_1 f_1(x) \ge c_n \frac{|x| / 4}{(2|x|)^{n+1}} \int f_1 \, dy \ge 2 c' m R^{-n} $$
其中$c' > 0$只依赖于$n$。由弱估计，$|R_1 f_2| > c' m R^{-n}$在测度至多为$\frac{C s}{c' m} R^n$的集合上成立。选取足够小的$s$，使该测度至多为$\frac\kappa2 R^n$。于是在$E_R$中测度至少为$\frac\kappa2 R^n$的一部分上，$R_1 f \ge c' m R^{-n}$成立，从而$\int_{E_R} |R_1 f| \, dx \ge \frac12 \kappa c' m$成立。当$R = 4\rho, 8\rho, 16\rho, \dots$取这些值时，集合$E_R$互不相交，所以$|R_1 f|$的积分是无穷的。
:::

::: solution exr:hcz-cauchy-riemann
设 $f = \partial_1 u + i \partial_2 u$，所以 $\hat f = 2\pi i (\xi_1 + i \xi_2) \hat u$。然后
$$ \widehat{\partial_j u} = \frac{\xi_j}{\xi_1 + i\xi_2} \hat f = \frac{\xi_j (\xi_1 - i \xi_2)}{|\xi|^2} \hat f , \qquad \partial_j u = -R_j (R_1 - i R_2) f . $$
所以$C_p = 2 \lVert H \rVert_p^2$是一个可能的常数。
:::

::: solution exr:hcz-l2
对$\xi = 0$，使用@eq:hcz-cancel。设$\xi \ne 0$且$\rho = \frac{1}{|\xi|}$。

*当$|x|$较小时。* 积分在$\varepsilon < |x| < \min(\rho, R)$上的部分为$0$，或至多为
$$ \Big| \int K(x) \, dx \Big| + \int_{|x| < \rho} \frac{A}{|x|^n} \, 2\pi |x| |\xi| \, dx \le A + 2\pi n \omega_n A , $$
因为 $|e^{-2\pi i x \cdot \xi} - 1| \le 2\pi |x| |\xi|$。

*大 $|x|$.* 设 $a = \max(\varepsilon, \rho)$。若 $a \ge R$，则无剩余。否则设 $\kappa = K 1_{\{a < |x| < R\}}$ 和 $I = \int \kappa(x) e^{-2\pi i x \cdot \xi} dx$。设 $z = \frac{\xi}{2|\xi|^2}$，于是有 $|z| = \frac\rho2$ 和 $z \cdot \xi = \frac12$。若将 $x$ 替换为 $x - z$，则得到 $I = -\int \kappa(x - z) e^{-2\pi i x \cdot \xi} dx$。两种形式的平均值为
$$ 2|I| \le \int_{|x| > 2|z|} |\kappa(x) - \kappa(x - z)| \, dx + \int_{|x| \le \rho} |\kappa(x - z)| \, dx , $$
因为对$|x| \le \rho \le a$有$\kappa(x) = 0$。由@lem:hcz-truncated，第一个积分至多为$(1 + 2n\omega_n \log 3) A$。第二个积分中，在被积函数不为$0$处有$\rho \le a < |x - z| \le \frac32 \rho$，所以它至多为$A n\omega_n \log \frac32$。

这些界的和为$C_n A$。由杨不等式和卷积定理，$T_{\varepsilon,R}$的乘子为@eq:hcz-l2，再由普朗歇尔定理得到结论。
:::

::: solution exr:hcz-riesz-rotation
*乘子。* 设$m_j$为$T_j$的乘子。$f_\rho$的变换是$\hat f(\rho\xi)$。因此，@eq:hcz-covariance两边的变换分别是$m_j(\xi) \hat f(\rho\xi)$和$\sum_k \rho_{kj} m_k(\rho\xi) \hat f(\rho\xi)$。对高斯函数$f$，这给出：对几乎所有$\xi$，$m(\rho\xi) = \rho \, m(\xi)$成立。同样，对每个$r > 0$以及几乎所有$\xi$，$m(r\xi) = m(\xi)$成立。当$m(\xi) = -i \xi / |\xi|$时，两者都成立，所以$R_j$满足这些条件。

*方向。* 零测集依赖于$\rho$，因此我们对$m$作光滑化。设$m^t = m * \varphi_t$，其中$\varphi \in C_c^\infty(\mathbb{R}^n)$为径向函数，积分为$1$，且满足$\varphi_t(x) = t^{-n} \varphi(x/t)$。则$m^t$连续，且对所有$\xi$和$\rho$有$m^t(\rho\xi) = \rho \, m^t(\xi)$。设$\xi \ne 0$，并令$e$为垂直于$\xi$的单位向量。反射$x \mapsto x - 2(x \cdot e)e$固定$\xi$，因此固定$m^t(\xi)$，且$m^t(\xi) \cdot e = 0$。所以$m^t(\xi) = c_t(\xi) \, \xi / |\xi|$。若$|\xi'| = |\xi|$，则存在$\rho$，满足$\rho\xi = \xi'$，于是$c_t(\xi') = c_t(\xi)$。现在令$t \to 0$。对几乎所有$\xi$，有$m^t(\xi) \to m(\xi)$（@thm:ldiff-lebesgue-differentiation）。所以在几乎处处有$m(\xi) = c(|\xi|) \, \xi / |\xi|$，其中$c$是$(0, \infty)$上的有界博雷尔函数。

*长度。* 对每个$r > 0$，由极坐标，对几乎所有$s$有$c(rs) = c(s)$。由托内利定理，存在$s$，使对几乎所有$r$有$c(rs) = c(s)$。所以$c$几乎处处为常数，且$m_j(\xi) = c \, \xi_j / |\xi|$。这就是$ic R_j$的乘子。
:::

::: solution exr:hcz-sequence
1. 数$\int_{\varepsilon < |x| < 1} K \, dx$有界，界为$A$，所以存在序列$\varepsilon_k \to 0$使它们收敛。在@thm:hcz-main第2部分的证明中，极限只用在@eq:hcz-three-parts处。所以该证明对这个序列成立。
2. 由@eq:hcz-imaginary，@eq:hcz-three-parts中最后一项是$\frac{n\omega_n}{is}(1 - \varepsilon^{is}) f(x)$。对$\varepsilon_k$，有$\varepsilon_k^{is} = e^{-2\pi i k} = 1$，所以该项为$0$。对$\varepsilon_k'$，该项为$\frac{n\omega_n}{is}(1 - e^{-i\psi}) f(x)$。其他各项的极限相同。所以第二个极限等于第一个极限加上$\frac{n\omega_n}{is}(1 - e^{-i\psi})$乘以单位算子。
:::

::: solution exr:hcz-holder
设$h = |x - w| > 0$。取足够大的$R$，使$B_{R/2}(x)$之外有$f = 0$，且在$B_{R/2}(w)$上同样成立，
$$ Tf(x) = \int_{|x - y| < R} K(x - y) \big( f(y) - f(x) \big) \, dy + f(x) L_R , \qquad L_R = \lim_{\varepsilon \to 0} \int_{\varepsilon < |y| < R} K \, dy . $$
积分收敛，因为$|y|^{a-n}$在$0$附近可积。所以截断在每个$x$处收敛，我们把这个极限取作$Tf(x)$。由@eq:hcz-cancel，有$|f(x) - f(w)| |L_R| \le A h^a$。下面比较两个积分。

*靠近$x$。* 在$|x - y| < 3h$上的部分，对$x$和$w$都至多为$A \int_{|y| < 4h} |y|^{a-n} dy = C h^a$。

远离$x$。设$3h \le |x - y| < R$。被积函数的差是
$$ \big( K(x - y) - K(w - y) \big) \big( f(y) - f(x) \big) + K(w - y) \big( f(w) - f(x) \big) . $$
由@def:hcz-kernel的条件3，第一项至多为$A h^\delta |x - y|^{a - n - \delta}$，其积分至多为$C h^a$，因为$a < \delta$。第二项中，$K(w - y)$在$3h \le |x - y| < R$上的积分和在$3h \le |w - y| < R$上的积分，只在$|w - y|$介于$2h$与$4h$之间或介于$R - h$与$R + h$之间的壳层上不同。所以它至多为$CA$，第二项至多贡献$C h^a$。若再把对$w$的积分区域$|w - y| < R$改为$|x - y| < R$，误差至多为$|f(w)|$乘以$A |w - y|^{-n}$在最后一个壳层上的积分。当$R \to \infty$时，误差趋于$0$。
:::

::: solution exr:hcz-doubling
*立方体。* 如果一个立方体的 $\mu(Q) = 0$，则所有 $k$ 和 $\mu = 0$ 的 $\mu(2^k Q) = 0$。因此所有立方体的 $\mu(Q) > 0$。让 $Q \in \mathcal{D}$ 的父节点为 $\widehat{Q}$。由于 $\widehat{Q} \subseteq 4Q$、$\mu(\widehat{Q}) \le A^2 \mu(Q)$。让 $Q' \ne Q$ 成为 $\widehat{Q}$ 的另一个子节点。同样地，$\mu(Q) \le A^2 \mu(Q')$，因此 $\mu(\widehat{Q}) \ge (1 + A^{-2}) \mu(Q)$。因此在每条二进制立方体增长链上都有 $\mu \to \infty$，且它们的 $|f|$ 的平均值趋于 $0$。因此，每个平均值超过 $\alpha$ 的 $|f|$ 的二进制立方体都包含在一个最大的立方体中。设 $Q_1, Q_2, \dots$ 为这些最大的立方体。它们是互不相交的。

*各部分。* 设 $g$ 是 $m_k$ 关于 $f$ 在 $\mu$ 上的平均值，且在 $Q_k$ 上，以及 $g = f$ 外部，和 $b_k = (f - m_k) 1_{Q_k}$。$Q_k$ 的父立方体的平均值至多为 $\alpha$，因此 $|m_k| \le \frac{\mu(\widehat{Q_k})}{\mu(Q_k)} \alpha \le A^2 \alpha$。设 $x$ 在所有 $Q_k$ 之外。一个边长为 $\ell$ 的二进制立方体 $Q \ni x$ 位于以 $x$ 为中心、半径为 $\sqrt n \, \ell$ 的球 $B$ 内，且 $B$ 位于立方体 $2^i Q$ 内，其中 $i$ 仅依赖于 $n$。因此，$|f - f(x)|$ 在 $Q$ 上的平均值至多为 $A^i$ 乘以在 $B$ 上的平均值，且由 @cor:hmx-differentiation 可知，当 $\ell \to 0$ 趋近于 $\mu$ 时，它在 $x$ 上几乎处处趋于 $0$。$|f|$ 在 $Q$ 上的平均值至多为 $\alpha$，因此 $|f(x)| \le \alpha$。

其余部分与勒贝格测度相同：$\int b_k \, d\mu = 0$，$\int |b_k| \, d\mu \le 2 \int_{Q_k} |f| \, d\mu$，$\sum_k \mu(Q_k) \le \frac1\alpha \lVert f \rVert_1$，$\lVert g \rVert_1 \le \lVert f \rVert_1$和$\lVert g \rVert_2^2 \le A^2 \alpha \lVert f \rVert_1$。因此$A^2$代替了$2^n$。
:::

::: solution exr:hcz-dini
我们检验@thm:hcz-main的条件。设$M = \sup |\Omega|$。则@eq:hcz-size在$M$下成立，且@eq:hcz-cancel中的积分是$0$。设$|x| > 2|y|$和$z = x - y$，所以$|z| \ge \frac12 |x|$。则
$$ \bigg| \frac{x}{|x|} - \frac{z}{|z|} \bigg| \le \frac{|x - z|}{|x|} + |z| \, \bigg| \frac{1}{|x|} - \frac{1}{|z|} \bigg| \le \frac{2|y|}{|x|} . $$
在$t^{-n}$上对$t \ge \frac12 |x|$应用中值定理。
$$ |K(z) - K(x)| \le w\Big( \frac{2|y|}{|x|} \Big) \frac{1}{|z|^n} + M \, \bigg| \frac{1}{|z|^n} - \frac{1}{|x|^n} \bigg| \le 2^n w\Big( \frac{2|y|}{|x|} \Big) \frac{1}{|x|^n} + 2^{n+1} n M \frac{|y|}{|x|^{n+1}} . $$
在极坐标下，第一项对$|x| > 2|y|$的积分是$2^n n\omega_n \int_{2|y|}^\infty w\big( \frac{2|y|}{r} \big) \frac{dr}{r} = 2^n n \omega_n \int_0^1 w(t) \frac{dt}{t}$，第二项的积分是$2^n n^2 \omega_n M$。两者都是有限的，且与$y$无关。因此@eq:hcz-smooth成立，而@thm:hcz-main给出了两个界限。关于几乎处处收敛，参见论文。
:::

::: solution exr:hcz-llogl
*第一部分.* 由@prop:hcz-symbol的证明可知，截断积分至多为$\int |\Omega(\theta)| \big( 2 \log \frac{1}{|\omega \cdot \theta|} + C \big) d\sigma$。对于$a \ge 0$和$b \ge 0$，有$ab \le a \log(1 + a) + e^b$。理由如下：对固定的$a > 0$，函数$ab - e^b$在区间$b$上的最大值出现在$b = \log a$，且其值为$a \log a - a$。结合$a = 4|\Omega|$和$b = \frac12 \log \frac{1}{|\omega \cdot \theta|}$，该积分至多为
$$ \int 4|\Omega| \log(1 + 4|\Omega|) \, d\sigma + \int |\omega \cdot \theta|^{-1/2} \, d\sigma + C \int |\Omega| \, d\sigma . $$
第二个积分与$\omega$无关。它是有界的，因为$|x_1|^{-1/2}$在单位球上可积。因此，截断积分对$\varepsilon$、$R$和$\xi$无依赖性。极限及在$L^2$上的收敛性由占优收敛定理得出，如同命题所述。

*第二部分.* 设 $1 < p < \infty$ 和 $f \in L^2 \cap L^p$。由 @thm:hcz-rotations $\lVert R_j T f \rVert_p \le \frac\pi2 \lVert H \rVert_p \lVert \Omega_j \rVert_1 \lVert f \rVert_p$。在 $L^2$ 上有 $T = -\sum_j R_j (R_j T)$。因此由 @cor:hcz-riesz-norm 及稠密性
$$ \lVert Tf \rVert_p \le \frac\pi2 \, \lVert H \rVert_p^2 \sum_{j=1}^n \lVert \Omega_j \rVert_1 \, \lVert f \rVert_p . $$
:::

::: solution exr:hcz-compute
该包的函数`Ratios`在$256^2$个点的网格上计算$\partial_1 \partial_2 u = -R_1 R_2 \Delta u$。一个$128^2$个点的网格对$0.003$给出相同的数值。

| $\varepsilon$ | $f_\varepsilon$: $p = 1.1$ | $p = 2$ | $p = 8$ | $h_\varepsilon$: $p = 1.1$ | $p = 2$ | $p = 8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $0.4$ | $0.406$ | $0.310$ | $0.158$ | $0.486$ | $0.487$ | $0.625$ |
| $0.2$ | $0.567$ | $0.342$ | $0.157$ | $0.477$ | $0.481$ | $0.732$ |
| $0.1$ | $0.728$ | $0.351$ | $0.157$ | $0.470$ | $0.477$ | $0.838$ |

对于 $p = 2$，每个比值至多为 $\frac12$，因为 $|\xi_1 \xi_2| \le \frac12 |\xi|^2$。在接近 $0$ 时，函数 $f_\varepsilon$ 类似于 $\Delta u_\varepsilon$ 在 @ex:hcz-endpoints 中的表现，是一个高峰值，且其比值在接近 $1$ 时随 $p$ 增大而增长。函数 $h_\varepsilon$ 类似于 $\Delta v_\varepsilon$，是一个有拐点的有界函数，其比值在大 $p$ 时增长。对于每个固定的 $p$ 满足 $1 < p < \infty$，比值保持有界。第六章将此类界从 $\mathbb{R}^n$ 延拓到环面上。
:::

::: solution exr:hcz-lean
带有数字$k$且长度为$2^m$的块中包含$a_j$，其数量为$2^m k \le j < 2^m (k + 1)$。我们比较的是总和，而非平均值。界限$2\alpha$沿着树向下传播：如果某个块上的总和不超过$\alpha 2^{m+1}$，且所有$a_j \ge 0$成立，则每个半块上的总和都不超过$2\alpha \cdot 2^m$。

```lean
import Mathlib.Data.Rat.Defs
import Mathlib.Tactic

variable (a : ℕ → ℚ) (α : ℚ)

/-- The sum of `a` over the `k`-th block of length `2 ^ m`. -/
def S : ℕ → ℕ → ℚ
  | 0, k => a k
  | m + 1, k => S m (2 * k) + S m (2 * k + 1)

/-- The largest blocks in the `k`-th block of length `2 ^ m` with a mean above `α`. -/
def cut : ℕ → ℕ → List (ℕ × ℕ)
  | 0, k => if α < a k then [(0, k)] else []
  | m + 1, k => if α * 2 ^ (m + 1) < S a (m + 1) k then [(m + 1, k)]
      else cut m (2 * k) ++ cut m (2 * k + 1)

theorem lt_of_mem {m k : ℕ} {q : ℕ × ℕ} (h : q ∈ cut a α m k) : α * 2 ^ q.1 < S a q.1 q.2 := by
  induction m generalizing k with
  | zero => by_cases c : α < a k <;> simp_all [cut, S]
  | succ m ih =>
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact c
    · simp only [cut, ite_eq_right c, List.mem_append] at h
      exact h.elim ih ih

theorem S_nonneg (ha : ∀ j, 0 ≤ a j) (m k : ℕ) : 0 ≤ S a m k := by
  induction m generalizing k with
  | zero => exact ha k
  | succ m ih => exact add_nonneg (ih _) (ih _)

theorem le_of_mem (ha : ∀ j, 0 ≤ a j) {m k : ℕ} {q : ℕ × ℕ} (h : q ∈ cut a α m k)
    (hr : S a m k ≤ α * 2 ^ m) : S a q.1 q.2 ≤ 2 * α * 2 ^ q.1 := by
  suffices H : ∀ m k, q ∈ cut a α m k → S a m k ≤ 2 * α * 2 ^ m → S a q.1 q.2 ≤ 2 * α * 2 ^ q.1 by
    refine H m k h (hr.trans ?_)
    have := (S_nonneg a ha m k).trans hr
    linarith
  intro m
  induction m with
  | zero =>
    intro k h hk
    by_cases c : α < a k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact hk
    · simp [cut, ite_eq_right c] at h
  | succ m ih =>
    intro k h hk
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact hk
    · simp only [cut, ite_eq_right c, List.mem_append] at h
      have h1 := S_nonneg a ha m (2 * k)
      have h2 := S_nonneg a ha m (2 * k + 1)
      have h3 : S a m (2 * k) + S a m (2 * k + 1) ≤ α * 2 ^ (m + 1) := not_lt.mp c
      rw [pow_succ] at h3
      exact h.elim (fun h => ih _ h (by linarith)) (fun h => ih _ h (by linarith))

theorem le_or_mem {m k j : ℕ} (hj : j / 2 ^ m = k) :
    a j ≤ α ∨ ∃ q ∈ cut a α m k, j / 2 ^ q.1 = q.2 := by
  induction m generalizing k with
  | zero =>
    simp only [pow_zero, Nat.div_one] at hj; subst hj
    by_cases c : α < a j
    · exact Or.inr ⟨(0, j), by simp [cut, c], by simp⟩
    · exact Or.inl (not_lt.mp c)
  | succ m ih =>
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · exact Or.inr ⟨(m + 1, k), by simp [cut, c], hj⟩
    · rw [pow_succ, ← Nat.div_div_eq_div_mul] at hj
      have h : j / 2 ^ m = 2 * k ∨ j / 2 ^ m = 2 * k + 1 := by omega
      simp only [cut, ite_eq_right c, List.mem_append]
      rcases h with h | h
      · exact (ih h).imp_right fun ⟨q, hq, e⟩ => ⟨q, Or.inl hq, e⟩
      · exact (ih h).imp_right fun ⟨q, hq, e⟩ => ⟨q, Or.inr hq, e⟩

example : cut (fun j => if j = 0 then 8 else 0) 1 3 0 = [(2, 0)] := by decide +kernel
```

最后一行是@ex:hcz-one-cube，每格长度为$\frac18$：最大的块有$2^2$格，因此它是$[0, \frac12)$。
:::
