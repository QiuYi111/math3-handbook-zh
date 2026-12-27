---
title: 答案与解法
---

## 自我检测

::: answer chk:ipm-penalty
条件$2x + \nu = 0$在$x = 1$处给出$\nu^* = -2$。对于$x < 1$，函数$x^2 + \rho (1 - x)$的导数为$2x - \rho$。对于$\rho = 1$，它在$x = \frac12$处为零，这是极小值点，但不可行。对于$\rho = 3$，在$x = 1$处的次导数为$2 + [-3, 3] = [-1, 5]$，包含$0$，因此$x = 1$是极小值点。@prop:ipm-exact-penalty的阈值为$\lvert \nu^* \rvert = 2$，且$1 < 2 < 3$。
:::

::: answer chk:ipm-augmented
条件$2x + \nu + \rho (x - 1) = 0$得出$x = (\rho - \nu)/(2 + \rho)$，因此$h = x - 1 = -(\nu + 2)/(2 + \rho)$。接着$\nu_{k+1} + 2 = (\nu_k + 2)\big(1 - \rho/(2 + \rho)\big) = (\nu_k + 2)/(1 + \rho/2)$。对于$\rho = 2$，当$2^{k-1} > 10^6$时，误差$2 \cdot 2^{-k}$小于$10^{-6}$，即经过$21$轮之后。
:::

::: answer chk:ipm-barrier
问题可分解。在每个坐标中，$t x - \log(1 - x) - \log(1 + x)$的导数为$t + 1/(1 - x) - 1/(1 + x)$；当$t(1 - x^2) + 2x = 0$时，导数为零。$(-1, 1)$中的根为$x = (1 - \sqrt{1 + t^2})/t$；$x^*(t)$在两个坐标中都取这个值。在$t = 1$处，该根为$1 - \sqrt 2 \approx -0.414$，因此$f(x^*(1)) = 2 - 2\sqrt 2 \approx -0.828$。当$p^* = -2$时，对偶间隙为$1.172 \le 4$。当$t$很大时，$\sqrt{1 + t^2} = t + 1/(2t) + O(t^{-3})$，因此$x = -1 + 1/t + O(t^{-2})$。
:::

::: answer chk:ipm-self-concordance
这里$f'' = 1/x^2 + 1/(1 - x)^2$，$f''' = -2/x^3 + 2/(1 - x)^3$。在$x = \frac14$处，$f'' = 16 + \frac{16}{9} = \frac{160}{9} \approx 17.78$，$\lvert f''' \rvert = 128 - \frac{128}{27} \approx 123.3$，而$2 f''^{3/2} \approx 149.9$。该区间为$\lvert y - \frac14 \rvert < 3/\sqrt{160} \approx 0.237$，即$(0.013, 0.487)$，它包含于$(0, 1)$。
:::

::: answer chk:ipm-path-following
起点是可行的：$x_1 + x_2 = 1$，且$A^{\mathsf T} y + s = (-1 + 2, -1 + 3) = c$。乘积为$(1, \frac32)$，所以$\mu = \frac54$，$\lVert XSe - \mu e \rVert / \mu = \frac{\sqrt 2}{4} / \frac54 \approx 0.283 \le 0.4$。这里$\sigma = 1 - 0.4/\sqrt 2 \approx 0.717$，$\mu_{10} = \frac54 \sigma^{10} \approx 0.045$。方程为$x_1 + x_2 = 1$，$s_1 = 1 - y$，$s_2 = 2 - y$，$x_1 (1 - y) = x_2 (2 - y) = \mu$。所以$y < 1$是$\mu/(1 - y) + \mu/(2 - y) = 1$的解；当$\mu \to 0$时，该点趋于$x = (1, 0)$，$y = 1$。
:::

::: answer chk:ipm-primal-dual
这里$r_p = 1 - 2 = -1$，$r_d = (1, 2) - (1, 1) = (0, 1)$，$\mu = 1$。当$x = s = e$时，第三行变为$\Delta x_j + \Delta s_j = -1$，第二行给出$\Delta s = (-\Delta y, 1 - \Delta y)$。所以$\Delta x = (-1 + \Delta y, -2 + \Delta y)$，而$\Delta x_1 + \Delta x_2 = -1$给出$\Delta y = 1$，$\Delta x = (0, -1)$，$\Delta s = (-1, 0)$。完整步长给出$x = (1, 0)$，$y = 1$，$s = (0, 1)$；这些值对两个问题都可行，且$\langle x, s \rangle = 0$，因此是最优解。于是$\mu_a = 0$，$\sigma = 0$。项$\Delta X^a \Delta S^a e$等于$0$，所以校正步等于仿射步。第7步在$0.99$处停止，此时为$x = (1, 0.01)$，$s = (0.01, 1)$，$y = 0.99$，以及$\mu = 0.01$，$r_p = -0.01$。
:::

::: answer chk:ipm-conic
矩阵的特征值为$t + 1$和$t - 1$，所以该矩阵半正定，当且仅当$t \ge 1$；最小的$t$为$1 = \lambda_{\max}(A)$。矩阵$X = \frac12 \left[\begin{smallmatrix} 1 & 1 \\ 1 & 1 \end{smallmatrix}\right] = v v^{\mathsf T}$由$v = (1, 1)/\sqrt 2$构成，其$\operatorname{tr} X = 1$，$\operatorname{tr}(AX) = 1$。对每个可行的$t$，$t - \operatorname{tr}(AX) = \operatorname{tr}\big((tI - A) X\big) \ge 0$，所以$t \ge 1$，而$X$验证了该值。
:::

::: answer chk:ipm-link-c3
这里$D = \operatorname{diag}(\frac14, \frac16)$，$A D A^{\mathsf T} = \frac{5}{12}$，$r_c = \mu e - XSe = (\frac14, -\frac14)$，右边为$-A S^{-1} r_c = -(\frac18 - \frac1{12}) = -\frac1{24}$。所以$\Delta y = -\frac1{10}$，$\Delta s = -A^{\mathsf T} \Delta y = (0.1, 0.1)$，$\Delta x = S^{-1}(r_c - X \Delta s) = (0.1, -0.1)$。新点$x = (0.6, 0.4)$，$s = (2.1, 3.1)$的乘积为$(1.26, 1.24)$，所以$\mu$仍为$1.25$，而邻近度从$0.283$降到$0.011$。
:::

## 练习题

::: solution exr:ipm-penalty-numbers
$P_\rho(x) = x^2 + \frac\rho2 (x - 1)^2$的导数为$2x + \rho(x - 1)$，所以$x_\rho = \rho/(2 + \rho)$：当$\rho = 1$时$\frac13$，当$\rho = 100$时$\frac{50}{51} \approx 0.980$。估计值$\rho (x_\rho - 1) = -2\rho/(2 + \rho)$趋于$\nu^* = -2$。由于$1 - x_\rho = 2/(2 + \rho)$，当$\rho > 2 \cdot 10^6 - 2$时，误差小于$10^{-6}$。
:::

::: solution exr:ipm-central-path-interval
将$t - 1/x + 1/(1 - x) = 0$乘以$x(1 - x)$得$t x^2 - (t + 2) x + 1 = 0$。两根之积为$1/t$，两根之和为$1 + 2/t$，所以一个根在$(0, 1)$内，另一个根大于$1$；其中较小的是$x^*(t)$。在$t = 2$处，$x^*(2) = (4 - \sqrt 8)/4 = 1 - \frac{\sqrt 2}{2} \approx 0.293$。由$g_1 = -x$，$g_2 = x - 1$，得到$\lambda_1 = 1/(2 x^*) = 1 + \frac{\sqrt 2}{2}$，$\lambda_2 = 1/(2(1 - x^*)) = \frac{\sqrt 2}{2}$。对偶函数为$q(\lambda) = \inf_x \big( (1 - \lambda_1 + \lambda_2) x - \lambda_2 \big)$，它等于$-\lambda_2$，因为$1 - \lambda_1 + \lambda_2 = 0$。所以$q = -\frac{\sqrt 2}{2} = x^*(2) - 1 = f(x^*(2)) - 2/t$。
:::

::: solution exr:ipm-triangle-barrier
$-\log x - \log y - \log(1 - x - y)$的梯度在$1/x = 1/y = 1/(1 - x - y)$时为零，所以中心是$(\frac13, \frac13)$。所有松弛变量均为$\frac13$，而@prop:ipm-barrier-convex给出$\nabla^2 \varphi = 9 \big( e_1 e_1^{\mathsf T} + e_2 e_2^{\mathsf T} + (1, 1)(1, 1)^{\mathsf T} \big) = \left[\begin{smallmatrix} 18 & 9 \\ 9 & 18 \end{smallmatrix}\right]$。其特征值沿$(1, 1)$方向为$27$，沿$(1, -1)$方向为$9$，所以椭圆在这两个方向上的半轴分别为$1/\sqrt{27} \approx 0.19$和$\frac13$。
:::

::: solution exr:ipm-penalty-multiplier-limit
解为$(-1, -1)$；在该点，$(1, 1) + \nu (2x_1, 2x_2) = 0$给出$\nu^* = \frac12$。取$h = x_1^2 + x_2^2 - 2$时，$P_\rho$的梯度为$(1, 1) + 2\rho h \, (x_1, x_2)$。所以在驻点处$h \ne 0$，$x_1 = x_2 = u = -1/(2\rho h)$。于是$h = 2u^2 - 2$，由此得$1 + 4\rho u (u^2 - 1) = 0$，$\rho h = -1/(2u)$。当$\rho \to \infty$时，$u(u^2 - 1) = -1/(4\rho) \to 0$，所以靠近$-1$的根趋于$-1$，$\rho h \to \frac12 = \nu^*$。
:::

::: solution exr:ipm-multipliers-error
由$Q x^* + \nu^* a = 0$和$\langle a, x^* \rangle = 1$得$x^* = -\nu^* Q^{-1} a$，$\nu^* = -1/\beta$。$L_\rho(\cdot, \nu)$的最小化点具有$Qx + (\nu + \rho h) a = 0$，所以$h = \langle a, x \rangle - 1 = -(\nu + \rho h)\beta - 1$，$h = -(1 + \nu \beta)/(1 + \rho \beta)$。于是
$$ \nu_+ - \nu^* = \nu + \frac1\beta - \frac{\rho (1 + \nu \beta)}{1 + \rho \beta} = \frac{1 + \nu \beta}{\beta (1 + \rho \beta)} = \frac{\nu - \nu^*}{1 + \rho \beta} . $$
在@sec:ipm-augmented中，$Q = 2I$，$a = (1, 1)$，所以$\beta = 1$，$\nu^* = -1$，因子为$1/(1 + \rho)$。
:::

::: solution exr:ipm-log-self-concordant
当$-\log x$时，$\phi'' = 1/x^2$，$\lvert \phi''' \rvert = 2/x^3 = 2 \phi''^{3/2}$。当$e^x$时，$\phi''' / \phi''^{3/2} = e^{-x/2}$；当$x < -2 \log 2$时，该式大于$2$。当$f(x) = x \log x - \log x$时，$f'' = 1/x + 1/x^2$，$f''' = -1/x^2 - 2/x^3$。代入$u = 1/x > 0$时，条件变为$u^2 (1 + 2u) \le 2 \big( u (1 + u) \big)^{3/2}$。两边平方并除以$u^3$，得$u (1 + 2u)^2 \le 4 (1 + u)^3$，即$0 \le 4 + 11u + 8u^2$，该式成立。
:::

::: solution exr:ipm-logdet-self-concordant
$X + sV = X^{1/2} (I + s M) X^{1/2}$与$M = X^{-1/2} V X^{-1/2}$结合，得到$\det(X + sV) = \det X \prod_i (1 + s \mu_i)$，而$X + sV$正定当且仅当所有$1 + s \mu_i > 0$成立。在该区间上，$-\log \det(X + sV)$等于一个常数加上函数$-\log(1 + s \mu_i)$之和。每个函数经仿射变换后均为$-\log$，因此是凸函数且自共轭，其和也由@prop:ipm-self-concordant-calculus可知具有相同性质。由于此性质在每条直线上均成立，故$-\log \det$是凸函数且自共轭。
:::

::: solution exr:ipm-lp-path-gap
这里$\nabla \varphi(x) = \sum_i a_i / s_i$，所以条件$t c + \nabla \varphi(x^*(t)) = 0$就是$c + A^{\mathsf T} \lambda = 0$，其中$\lambda_i = 1/(t s_i) > 0$。对偶函数为$q(\lambda) = \inf_x \big( \langle c + A^{\mathsf T} \lambda, x \rangle - \langle b, \lambda \rangle \big)$：当$c + A^{\mathsf T} \lambda = 0$时，它等于$-\langle b, \lambda \rangle$，否则为$-\infty$。所以$\lambda$对偶可行，对偶间隙为$\langle c, x \rangle + \langle b, \lambda \rangle = \langle \lambda, b - Ax \rangle = \sum_i \lambda_i s_i = m/t$。
:::

::: solution exr:ipm-lambda-max-dual
取$m = 1$，$y = t$，$b = -1$，$C = -A$，$A_1 = -I$。则@eq:ipm-sdp-dual是“最大化$-t$，且满足约束$tI - A \succeq 0$”，@eq:ipm-sdp是“最小化$-\operatorname{tr}(AX)$，且满足约束$\operatorname{tr} X = 1$，$X \succeq 0$”。条件$tI - A \succeq 0$等价于$t \ge \lambda_{\max}$，所以第一个值为$-\lambda_{\max}$。写$X = \sum_k \mu_k v_k v_k^{\mathsf T}$，其中$\mu_k \ge 0$，$\sum_k \mu_k = 1$。则$\operatorname{tr}(AX) = \sum_k \mu_k v_k^{\mathsf T} A v_k \le \lambda_{\max}$，当$X = v v^{\mathsf T}$时取等，此时$v$是$\lambda_{\max}$的单位特征向量。所以两个值都是$\lambda_{\max}$，仅相差一个负号，具体取决于表述方式。
:::

::: solution exr:ipm-penalty-convergence-proof
$x_k$与$x_{k+1}$的极小性给出$a_k + \rho_k b_k \le a_{k+1} + \rho_k b_{k+1}$，$a_{k+1} + \rho_{k+1} b_{k+1} \le a_k + \rho_{k+1} b_k$。相加得$(\rho_{k+1} - \rho_k)(b_{k+1} - b_k) \le 0$，所以$b_{k+1} \le b_k$。第一个不等式则给出$a_{k+1} - a_k \ge \rho_k (b_k - b_{k+1}) \ge 0$。另外，$P_{\rho_{k+1}}(x_{k+1}) \ge P_{\rho_k}(x_{k+1}) \ge P_{\rho_k}(x_k)$，$f(x_k) \le P_{\rho_k}(x_k) \le P_{\rho_k}(x^*) = f(x^*)$。这是第1部分。对第2部分，设沿子列有$x_k \to \bar x$。则$\rho_k b_k \le f(x^*) - a_k \le f(x^*) - a_0$，所以由连续性得$b_k \to 0$，$h(\bar x) = 0$。又$f(\bar x) = \lim a_k \le f(x^*)$，所以可行点$\bar x$是全局极小点。
:::

::: solution exr:ipm-central-path-gap-proof
如同证明@prop:ipm-relaxed-kkt一样，$x = x^*(t)$在$\{ Ax = b \}$上最小化凸函数$t f + \varphi$，当且仅当$t \nabla f(x) + \nabla \varphi(x) = -A^{\mathsf T} w$对某个$w$成立。除以$t$，并使用@prop:ipm-barrier-convex的梯度：$\nabla f + \sum_i \lambda_i^*(t) \nabla g_i + A^{\mathsf T} \nu = 0$，其中$\nu = w/t$。拉格朗日函数$f + \sum_i \lambda_i^*(t) g_i + \langle \nu, Ax - b \rangle$在$x$上是凸的，因为$\lambda^*(t) > 0$，且其梯度在$x^*(t)$处为零。所以$x^*(t)$使其最小，且$q(\lambda^*(t), \nu) = f(x^*(t)) + \sum_i \lambda_i^*(t) g_i(x^*(t)) = f(x^*(t)) - m/t$，因为$Ax^*(t) = b$，且每一项$\lambda_i^* g_i$都是$-1/t$。弱对偶性给出$q \le p^*$。
:::

::: solution exr:ipm-newton-stays-near-proof
引理：设$P = \{ j : u_j v_j \ge 0 \}$，其余下标组成$M$。由于$\langle u, v \rangle \ge 0$，$\sum_M \lvert u_j v_j \rvert \le \sum_P u_j v_j$。所以
$$ \lVert UVe \rVert^2 \le \Big( \sum_P u_j v_j \Big)^2 + \Big( \sum_M \lvert u_j v_j \rvert \Big)^2 \le 2 \Big( \sum_P u_j v_j \Big)^2 \le 2 \Big( \frac14 \sum_P (u_j + v_j)^2 \Big)^2 \le \frac18 \lVert u + v \rVert^4 . $$
命题：由$A \Delta x = 0$和$\Delta s = -A^{\mathsf T} \Delta y$得$\langle \Delta x, \Delta s \rangle = -\langle A \Delta x, \Delta y \rangle = 0$。将第三行$S \Delta x + X \Delta s = r_c$乘以$(XS)^{-1/2}$：得$u + v = (XS)^{-1/2} r_c$，其中$u = D^{-1/2} \Delta x$，$v = D^{1/2} \Delta s$。这里$\langle u, v \rangle = 0$，$u_j v_j = \Delta x_j \Delta s_j$。所以$\lVert \Delta X \Delta S e \rVert \le 2^{-3/2} \lVert (XS)^{-1/2} r_c \rVert^2 \le 2^{-3/2} \lVert r_c \rVert^2 / \min_j x_j s_j$。现在$r_c = -(XSe - \mu e) - (1 - \sigma) \mu e$，因为$\langle e, XSe \rangle = n \mu$，两部分正交，且$\lVert r_c \rVert^2 \le (\theta^2 + n (1 - \sigma)^2) \mu^2$。最后$x_j s_j \ge \mu - \lVert XSe - \mu e \rVert \ge (1 - \theta) \mu$。
:::

::: solution exr:ipm-short-step-proof
设该点位于$\mathcal{N}_2(0.4)$。凡满足$r_p = 0$和$r_d = 0$的行，对任何步长都保持$Ax = b$和$A^{\mathsf T} y + s = c$。对于步长$\alpha \Delta$，
$$ x_j(\alpha) s_j(\alpha) = (1 - \alpha) x_j s_j + \alpha \sigma \mu + \alpha^2 \Delta x_j \Delta s_j . $$
在$\alpha = 1$处，关于$j$的和为$n \sigma \mu$，因为$\langle \Delta x, \Delta s \rangle = 0$，所以$\mu_+ = \sigma \mu$，$X_+ S_+ e - \mu_+ e = \Delta X \Delta S e$。由$\theta = 0.4$和$n(1 - \sigma)^2 = 0.16$，@prop:ipm-newton-stays-near给出$\lVert \Delta X \Delta S e \rVert \le 0.32 \mu / (2^{3/2} \cdot 0.6) \le 0.1886 \mu$。由于$\sigma \ge 0.6$，它至多为$0.24 \mu \le \theta \mu_+$。对$\alpha \in [0, 1]$，该公式给出$x_j(\alpha) s_j(\alpha) \ge (1 - \alpha) 0.6 \mu + 0.6 \alpha \mu - 0.1886 \mu > 0$。因此，$x(\alpha)$和$s(\alpha)$的任何分量都不达到$0$，由连续性得$x_+ > 0$和$s_+ > 0$。由归纳法，每个迭代点都在$\mathcal{N}_2(0.4)$和$\mu_k = \sigma^k \mu_0$中。最后$\log \sigma < -0.4/\sqrt n$，所以对$k \ge 2.5 \sqrt n \log(\mu_0/\varepsilon)$有$\mu_k < \mu_0 e^{-0.4 k/\sqrt n} \le \varepsilon$。
:::

::: solution exr:ipm-frisch
1. 除以$\mu$不改变最大点；最大化$\frac1\mu \langle c, x \rangle - \varphi(x)$就是最小化$t \langle -c, x \rangle + \varphi(x)$，且$t = 1/\mu$。2. 在$x^*(t) \approx 1/t$处，二阶导数$1/x^2 + 1/(1 - x)^2$约为$t^2$。梯度步长需为$1/t^2$的量级，否则会越过最小点，而合适的步长沿路径变化。牛顿法除以二阶导数，且具有仿射不变性（@prop:qnwt-affine-invariance），所以在路径上每一点附近，步长$1$都适用。3. 一个合理的回答是：1955年时，每一步都要靠手工或在早期计算机上求解一个线性方程组。另外，当时还没有关于步长、以及$\mu$下降速度的规则。@sec:ipm-self-concordance和@sec:ipm-path-following的理论给出带界限的这类规则，而"链接"部分的稀疏Cholesky分解使每一步的计算量很小。
:::

::: solution exr:ipm-fiacco-mccormick
1. 在$(-\infty, 0)$上，函数$u \mapsto -1/u$的导数为$1/u^2 > 0$和$-2/u^3 > 0$，所以它是凸的且递增的；由@prop:cvxf-composition，每个$-1/g_i$也是凸的。2. 这里$B(x) = 1/x + 1/(1 - x)$，$x_r$解$1 - r/x^2 + r/(1 - x)^2 = 0$。所以$x_r^2 = r / \big( 1 + r/(1 - x_r)^2 \big)$。当$r$很小时，根也很小，所以$x_r^2 = r (1 + O(r))$，$x_r \approx \sqrt r$。$x + r \varphi$的最小点为$x^*(1/r) \approx r$。3. $-1/g_i$的梯度是$\nabla g_i / g_i^2$，所以$f + rB$的驻点条件是$\nabla f + \sum_i \lambda_i \nabla g_i = 0$，其中$\lambda_i = r / g_i^2 > 0$。与@thm:ipm-central-path-gap相同，$\lambda$对偶可行，间隙为$-\sum_i \lambda_i g_i = r B(x_r)$。在例子中它约为$r/\sqrt r = \sqrt r$，一般事先未知。对数精确给出间隙$m r$，它与$r$成线性关系，与问题无关。
:::

::: solution exr:ipm-diet-compute
由$x = s = e$，该方法需$6$步。$\mu$的值就是@sec:ipm-primal-dual的值。残差$\lVert r_p \rVert$和$\lVert r_d \rVert$开始时为$4.12$和$2.83$，一步后约为$0.29$和$0.51$，之后随$\mu$下降。参数$\sigma$在第一步为$7.8 \cdot 10^{-3}$，之后低于$10^{-6}$。步长第一步为$\alpha_p = 0.929$和$\alpha_d = 0.821$，第二步为$0.982$和$0.987$，此后为$0.99$。由$x = s = 10e$，该方法需$8$步。用因子$0.9$时，从$e$出发需$10$步，从$10e$出发需$12$步，因为最后$\mu$每步只下降约$10$。从中心点出发、取$\mu = 1$的短步法需$94$步（`TestShortStep`）。
:::

::: solution exr:ipm-barrier-counts-compute
对于`TestBarrierCounts`的问题，中心化在$\frac12 \lambda^2 \le 10^{-5}$处停止时，中心化次数和牛顿步数如下：

| $\kappa$ | 中心化 | 牛顿步 |
| --- | --- | --- |
| $2$ | $28$ | $70$ |
| $10$ | $10$ | $61$ |
| $50$ | $6$ | $40$ |
| $100$ | $6$ | $48$ |

对$\kappa = 10$，各次中心化依次需$4$、$10$、$8$、$7$、$7$，之后每次需$5$步；对$\kappa = 100$，依次需$4$、$11$、$12$、$7$、$7$和$7$。总数在很宽的$\kappa$范围内保持不变，这里$\kappa = 50$最好。较大的$\kappa$可减少中心化次数，但每次中心化会多花几步。@thm:ipm-self-concordant-newton的界允许每单位中心化初始间隙用$375$步，远多于表中的任何计数。
:::

::: solution exr:ipm-lean-neg-log
一个严格凹函数的否定是严格凸的，因此`strictConcaveOn_log_Ioi.neg`证明了这一点。
```lean
import Mathlib
theorem ipm_neg_log_strictConvex :
    StrictConvexOn ℝ (Set.Ioi 0) (fun x : ℝ => -Real.log x) := by
  exact strictConcaveOn_log_Ioi.neg
```
:::
