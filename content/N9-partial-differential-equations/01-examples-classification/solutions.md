---
title: 答案与解法
---

## 自我检查

::: answer chk:pcl-opening
1. 固定$x$时，关于$y$的函数$u - y^2$的导数为$0$，所以$u(x, y) = y^2 + h(x)$，其中$h$属于$C^1$类。直线$y = x$与每条竖直线恰交一次。取值$u(x, x) = \varphi(x)$给出$h(x) = \varphi(x) - x^2$，于是对每个$\varphi \in C^1(\mathbb{R})$，都由此选出唯一一个解。
2. 阶数是$3$。项$u_{xxx}$的系数是$1$，乘积$u u_x$中不含$3$阶导数。所以方程是半线性的，但不是线性的。
3. 不对。函数$u = \frac{x}{1 + t}$在$t > -1$时满足方程，因为$u_t = -\frac{x}{(1 + t)^2}$，且$u u_x = \frac{x}{(1 + t)^2}$。对$w = u + u$，当$x \ne 0$时，得到$w_t + w w_x = 2u_t + 4 u u_x = 2 u u_x \ne 0$。
:::

::: answer chk:pcl-models
1. 通量是 $\mathbf{F} = u b - k \nabla u$。当$b$和$k$为常数且无源时，平衡定律给出 $u_t + b \cdot \nabla u = k \Delta u$。
2. 左边是$a u$，右边是$-3b^2 u$。所以$a = -3b^2$。对于$b = 0$，函数是$0$，且对每个$a$都满足该方程。
3. 外法向量$\nu$指向盒子外。如果$\mathbf{F} \cdot \nu > 0$，量就会流出，盒内的量减少。
:::

::: answer chk:pcl-two-variables
1. 这里$a = 1$、$b = x$、$c = y$和$b^2 - ac = x^2 - y$。在$(2, 1)$处是$3$：双曲型。在$(1, 1)$处是$0$：抛物型。在$(0, 1)$处是$-1$：椭圆型。
2. 斜率方程是$y'^2 - 4 = 0$，所以特征线是直线$y - 2x = \text{const}$和$y + 2x = \text{const}$。令$\xi = y - 2x$、$\eta = y + 2x$后，方程变为$v_{\xi\eta} = 0$。因此$u = F(y - 2x) + G(y + 2x)$，其中$F$和$G$属于$C^2$类。
3. 热方程有 $b^2 - ac = 0$，新形式有 $b^2 - ac = -1$。由 @prop:pcl-invariant 可知，符号不能改变。
:::

::: answer chk:pcl-symbol
1. 矩阵中针对$x$和$y$的块是$\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$，特征值为$3$和$-1$，在$z$处的元素是$2$。符号为$(+, +, -)$，所以该方程是双曲型的。
2. 不对。法线是$(0, 1)$，并且$\sigma = y \cdot 0^2 + 1^2 = 1 \ne 0$。
3. 阶为 $4$，所以 $\partial_t^2$ 是低阶项。象征是 $|\xi|^4$，其中 $\xi$ 是法线的空间部分。仅当 $\xi = 0$ 时它才等于 $0$，所以特征平面是 $t = \text{const}$。
:::

::: answer chk:pcl-well-posed
1. 解与$x$无关，所以只对常数$g$有解：第一个性质不成立。当$g = 0$时，每个满足$h(0) = 0$的函数$h(y)$都是解，所以第二个性质不成立。第三个性质说的是给定数据对应的解，在这里没有意义。
2. $g_n^{(k)}$的大小现在是$n^{k-1}$，仅在$k = 0$时才趋于$0$。$u_n$的大小是$\frac{\sinh n|y|}{n^2}$，仍趋于$\infty$。所以第3部分仍成立，但对于$g$的上确界范数，问题是不适定的。
3. 误差是$10^{-16} \sinh(n)/n$。当$n = 41$时它是$0.78$，当$n = 42$时它是$2.1$。所以$n$大约是$41$。
:::

::: answer chk:pcl-kovalevskaya
1. $C = 3$和$T = \frac{1}{3e} = 0.123$。
2. 第1步中，求一次导数要乘因子$1/\varepsilon = k/\delta$，所以$k$次使用$L$最多要乘$(Ck/\delta)^k$，而$k!$恰好抵消这一因子。若求$2$阶导数，代价会按$k^{2k}$增长。第4步中，阶数不起作用。
3. 是的。写成$u_{xx} = u_t$后，方程在$x$中解出了二阶导数，右端在$t$中是$1$阶的。直线$x = 0$不是特征线。@cor:pcl-second-order在时间部分取$x$，可给出该直线上每一点附近的一个全纯解。
:::

::: answer chk:pcl-limits
1. $e^{-x}$的所有偶数阶导数都是$e^{-x}$。所以级数为$\sum_k \frac{t^k}{k!} e^{-x} = e^{t - x}$，它对所有$t$都收敛。
2. 直线$t = 0$是特征线。在形式$u_t = Lu$中，算子$L$的阶为$2$，而不是$1$。系数和数据都可以是解析的。
3. 函数$f$属于 $C^\infty$ 类，但不是实解析的。
:::

::: answer chk:pcl-computing
1. 把方程乘以$10^{-20}$或$10^{20}$，类型都不会改变，舍入误差与各元素的大小成正比。只用$\varepsilon$时，小方程的特征值全为零。
2. $G = \sinh(10)/100 \approx e^{10}/200 = 110$.
3. 不对。对于$M = I$和$J = 2I$，特征值分别是$1$和$4$，只有符号相同。如果$J$是正交矩阵，特征值都相等。
:::

## 习题

::: solution exr:pcl-six-equations
1. $1$阶，线性且齐次：所有系数只依赖于$x$。
2. $2$阶，半线性：二阶导数有常系数，而$\sin u$关于$u$不是线性的。
3. $3$阶，线性。
4. $2$阶，拟线性：二阶导数线性出现，其系数含有$u_x$和$u_y$。
5. $2$阶，完全非线性：含有二阶导数的乘积。
6. $1$阶，完全非线性：一阶导数是最高阶导数，且以平方形式出现。
:::

::: solution exr:pcl-type-constant
这里 $a = 1$，$b = 2$，$c = 1$，$b^2 - ac = 3 > 0$，所以方程是双曲型的。斜率满足 $y'^2 - 4y' + 1 = 0$，所以 $y' = 2 \pm \sqrt 3$。特征线是直线 $y - (2 + \sqrt 3) x = \text{const}$ 和 $y - (2 - \sqrt 3) x = \text{const}$。

设$\xi = y - (2 + \sqrt 3)x$，$\eta = y - (2 - \sqrt 3)x$。这是可逆的线性变换，其中$A = C = 0$，$B \ne 0$。因此在整个平面上$v_{\xi\eta} = 0$，并且如同@ex:pcl-wave-variables中那样
$$ u(x, y) = F \big( y - (2 + \sqrt 3) x \big) + G \big( y - (2 - \sqrt 3) x \big) , \qquad F, G \in C^2(\mathbb{R}) . $$
:::

::: solution exr:pcl-mixed-derivative
固定$x$时，函数$y \mapsto u_x(x, y)$是常数，所以$u_x(x, y) = u_x(x, 0)$。在$x$中从$0$起积分：$u(x, y) - u(0, y) = u(x, 0) - u(0, 0)$。所以
$$ u(x, y) = u(x, 0) + u(0, y) - u(0, 0) , $$
所有解都是$F(x) + G(y)$，其中$F$、$G$属于 $C^2$ 类。代入给定数据，解为$u(x, y) = f(x) + g(y) - f(0)$。它有$u(x, 0) = f(x) + g(0) - f(0) = f(x)$和$u(0, y) = g(y)$。由公式可知，这是唯一的解。
:::

::: solution exr:pcl-heat-solution
我们有$u_t = -e^{-t} \sin x$和$u_{xx} = -e^{-t} \sin x$，所以$u_t = u_{xx}$。对$w = e^{at} \cos bx$，我们得到$w_t = aw$和$w_{xx} = -b^2 w$。在$x = 0$处，函数$w$不为$0$，所以$w$是解当且仅当$a = -b^2$。
:::

::: solution exr:pcl-parabolic-form
1. 这里 $a = 1$，$b = -1$，$c = 1$，$b^2 - ac = 0$。斜率为 $y' = b/a = -1$，所以 $\xi = x + y$ 在特征线上为常数。取 $\eta = x$，有 $\xi_x = \xi_y = \eta_x = 1$ 和 $\eta_y = 0$。所以 $A = 1 - 2 + 1 = 0$，$B = 1 - 1 = 0$，$C = 1$。由于 $u_x = v_\xi + v_\eta$，标准形式为
$$ v_{\eta\eta} = v_\xi + v_\eta . $$
2. 设 $E = e^{\eta/2 - \xi/4}$，$v = Ew$。则 $v_\xi = E(w_\xi - \frac14 w)$，$v_\eta = E(w_\eta + \frac12 w)$，$v_{\eta\eta} = E(w_{\eta\eta} + w_\eta + \frac14 w)$。代入并除以 $E$：
$$ w_{\eta\eta} + w_\eta + \tfrac14 w = w_\xi - \tfrac14 w + w_\eta + \tfrac12 w . $$
除$w_{\eta\eta}$和$w_\xi$外，其余各项都抵消了，所以$w_\xi = w_{\eta\eta}$。
:::

::: solution exr:pcl-hyperbolic-form
这里 $a = 1$，$b = 0$，$c = -x^2$，$b^2 - ac = x^2 > 0$。斜率为 $y' = \pm x$，所以特征线是抛物线 $y \mp \frac12 x^2 = \text{const}$。设 $\xi = y - \frac12 x^2$，$\eta = y + \frac12 x^2$。则 $\xi_x = -x$，$\eta_x = x$，$\xi_y = \eta_y = 1$，以及
$$ A = C = x^2 - x^2 = 0 , \qquad B = -x^2 - x^2 = -2x^2 . $$
低阶项来自 $\xi_{xx} = -1$ 和 $\eta_{xx} = 1$。于是方程变为 $-4x^2 v_{\xi\eta} - v_\xi + v_\eta = 0$。由于 $x^2 = \eta - \xi$，标准形式为
$$ v_{\xi\eta} = \frac{v_\eta - v_\xi}{4(\eta - \xi)} , \qquad \eta > \xi . $$
:::

::: solution exr:pcl-invariant
1. 记 $(p_1, q_1) = (\xi_x, \xi_y)$，$(p_2, q_2) = (\eta_x, \eta_y)$。$B^2 - AC$的各项为：
   - $a^2$：$p_1^2 p_2^2 - p_1^2 p_2^2 = 0$，$c^2$同理；
   - $ab$: $2p_1 p_2 (p_1 q_2 + q_1 p_2) - 2p_1^2 p_2 q_2 - 2p_1 q_1 p_2^2 = 0$;
   - $bc$: $2q_1 q_2 (p_1 q_2 + q_1 p_2) - 2p_1 q_1 q_2^2 - 2q_1^2 p_2 q_2 = 0$;
   - $b^2$: $(p_1 q_2 + q_1 p_2)^2 - 4 p_1 q_1 p_2 q_2 = (p_1 q_2 - q_1 p_2)^2$;
   - $ac$: $2 p_1 p_2 q_1 q_2 - p_1^2 q_2^2 - q_1^2 p_2^2 = -(p_1 q_2 - q_1 p_2)^2$.

   和为 $(p_1 q_2 - q_1 p_2)^2 (b^2 - ac)$，并且 $p_1 q_2 - q_1 p_2 = \det J$。
2. 设 $d = b^2 - ac$。则 $a Q(p, q) = (ap + bq)^2 - d q^2$。若 $d < 0$，则 $a \ne 0$，由 $Q(p, q) = 0$ 得 $q = 0$ 和 $ap = 0$，所以 $p = q = 0$。若 $d \ge 0$ 且 $a = 0$，则 $Q(1, 0) = 0$。若 $d \ge 0$ 且 $a \ne 0$，取 $p = -b + \sqrt d$ 和 $q = a \ne 0$。则 $ap + bq = a\sqrt d$ 和 $aQ = a^2 d - d a^2 = 0$。所以命题成立。

   新形式为$Q'(r) = r^{\mathsf T} J M J^{\mathsf T} r = Q(J^{\mathsf T} r)$，其中$r \in \mathbb{R}^2$是列向量。若$Q$只在$0$和$Q'(r) = 0$处为$0$，则$J^{\mathsf T} r = 0$，并且由于$J$可逆，$r = 0$。
:::

::: solution exr:pcl-variable-conduction
1. 热量密度是$\kappa u$，热流是$-\lambda(x) u_x$。对$u$，当$u_t$和$u_{xx}$连续时，取$n = 1$中的@prop:pcl-balance可得$\kappa u_t = (\lambda u_x)_x = \lambda u_{xx} + \lambda' u_x$。$2$阶项中只有$\lambda u_{xx}$，所以$b^2 - ac = 0$，该方程是抛物型的。
2. 若$u_t = 0$，则$\lambda u_x$是常数$C$，所以满足$u(0) = 0$的$u(x) = C \int_0^x \frac{ds}{\lambda(s)}$。在$1$处的取值给出
$$ u(x) = \frac{\int_0^x ds/\lambda(s)}{\int_0^1 ds/\lambda(s)} . $$
当$\lambda = 1 + x$时，该式为$u(x) = \frac{\log(1 + x)}{\log 2}$。
:::

::: solution exr:pcl-backward-heat
1. 函数$u_n(x, t) = \frac1n e^{n^2 (T - t)} \sin nx$满足$(u_n)_t = -n^2 u_n = (u_n)_{xx}$和$u_n(x, T) = g_n(x)$。取$T = 1$和$n = 10$时，在$t = 0$处的大小为$\frac{1}{10} e^{100} = 2.7 \cdot 10^{42}$。
2. 假设问题是适定的。由唯一性，$g = 0$对应的解是$0$，$g_n$对应的解是$u_n$。这里$\sup |g_n| = \frac1n \to 0$，但对每个$t < T$都有$\sup_x |u_n(x, t)| = \frac1n e^{n^2(T - t)} \to \infty$。这与第三个性质矛盾。
3. 取$g_n(x) = e^{-n} \sin nx$。$k$阶导数的大小为$n^k e^{-n} \to 0$。解的大小为$e^{n^2(T - t) - n}$，它对每个$t < T$都趋于$\infty$。
:::

::: solution exr:pcl-cauchy-data
1. 在$S$上，有$z = 0$和$\partial_\nu z = 0$。函数$z$沿每个切向方向的导数是$0$，因为在$S$上有$z = 0$。所以在$S$上有$\nabla z = 0$。设在$P$处与$S$相切的$\tau$，又设$\gamma$是$S$中的 $C^1$ 曲线，满足$\gamma(0) = P$和$\gamma'(0) = \tau$。在$s = 0$处对$\nabla z(\gamma(s)) = 0$求导，得到$H\tau = 0$。

   对于$\tau \perp \nu$我们有$\tau \cdot H\nu = H\tau \cdot \nu = 0$，因为$H$是对称的。所以$H\nu = \mu\nu$对一个数$\mu$成立。矩阵$H$和$\mu\nu\nu^{\mathsf T}$在$\nu$以及所有$\tau \perp \nu$上一致，因此它们相等。在$P$处，$Lz$中阶数不超过$1$的项是$0$，所以
$$ 0 = (Lz)(P) = \sum_{i,j} a_{ij}(P) \mu \nu_i \nu_j = \mu \, \sigma(P, \nu) . $$
   由于$\sigma(P, \nu) \ne 0$，我们得到$\mu = 0$和$H = 0$。
2. 设$z = \varphi^2$，它属于$C^2$类。在$S$上，$z = 0$且$\nabla z = 2\varphi \nabla\varphi = 0$，所以柯西数据是$0$。在$S$上的二阶导数为$2\varphi \varphi_{x_i x_j} + 2 \varphi_{x_i} \varphi_{x_j} = 2 \varphi_{x_i} \varphi_{x_j}$。它们不全为$0$，因为$\nabla \varphi \ne 0$。在$P$处，$(Lz)(P) = 2 \sigma(P, \nabla\varphi(P)) = 0$。
:::

::: solution exr:pcl-light-cone
1. 条件是$\varphi_t^2 = c^2 |\nabla\varphi|^2$。设$\alpha \in [0, \frac{\pi}{2}]$为法线$(\nabla\varphi, \varphi_t)$与$t$轴之间的夹角，则$\tan \alpha = |\nabla\varphi| / |\varphi_t|$。切平面与$t$轴成$\beta = \frac{\pi}{2} - \alpha$角，所以$\tan\beta = |\varphi_t| / |\nabla\varphi|$。（若$\nabla\varphi = 0$，则$\beta = \frac{\pi}{2}$，此时曲面不是特征面，因为$\varphi_t \ne 0$。）所以条件是$\tan\beta = c$。当$c = 1$时，它是$\beta = 45$度；一般情形下为$\beta = \arctan c$。
2. 当$\varphi = t - \psi(x)$时，条件是$1 = c^2 |\nabla\psi|^2$。若$\psi = h(|x|)$且$h \in C^2$，则$|\nabla\psi| = |h'|$，因此由连续性可知，$h' = \pm\frac1c$取同一个符号。所以$\psi(x) = t_0 \pm \frac{|x|}{c}$。这些是顶点在$(0, t_0)$的圆锥的两个半部分。
:::

::: solution exr:pcl-shift-series
1. 这里 $L = \partial_x$，级数是 $\sum_k \frac{t^k}{k!} u_0^{(k)}(x)$。这是函数 $u_0$ 在 $x$ 处以增量 $t$ 的泰勒级数，因此和为 $u_0(x + t)$。它在 $|t| < R - |x|$ 内收敛，因为 $u_0$ 在以 $x$ 为中心、半径为该值的圆盘内是全纯的。对于 $|x| < R - \delta$，这包含了所有 $|t| \le \delta$。
2. 我们有$u_0^{(k)}(x) = k!\,(1 - x)^{-k-1}$，级数是$\frac{1}{1 - x} \sum_k \big( \frac{t}{1 - x} \big)^k$。它当且仅当$|t| < |1 - x|$时收敛。其和为$\frac{1}{1 - x - t}$。
3. 这里$C = 1$，所以$T = \delta/e$，且真正的界限至少为$\delta$。这一损失来自第二步。它对一阶导数使用了$k$次柯西估计，得到$\frac{k^k}{\delta^k}$，至多为$e^k \frac{k!}{\delta^k}$。对于$L = \partial_x$，可以直接使用$k$阶导数的估计：$|u_0^{(k)}(x)| \le \frac{k!}{\delta^k} \sup |u_0|$（@thm:cif-estimates）。于是级数在$|t| < \delta$内收敛。
:::

::: solution exr:pcl-heat-diverges
1. 我们有$\frac{1}{x - i} = \frac{x + i}{x^2 + 1}$，其虚部为$\frac{1}{1 + x^2}$。$\frac{1}{x - i}$的$2k$阶导数是$(2k)!\,(x - i)^{-2k-1}$。对于实数$x$，虚部的导数等于导数的虚部。由于$x - i = \rho e^{-i\theta}$，得到$(2k)!\,\rho^{-2k-1} e^{i(2k+1)\theta}$，其虚部即为所证。
2. 设$s_k = \sin((2k+1)\theta)$与$c_k = \cos((2k+1)\theta)$。则$s_{k+1} = s_k \cos 2\theta + c_k \sin 2\theta$。假设$s_k \to 0$。则$|c_k| \to 1$，且方程给出$\sin 2\theta = 0$。由于$0 < \theta < \pi$，我们有$\theta = \frac{\pi}{2}$。但这样对一切$k$都有$|s_k| = 1$，矛盾。
3. 由第2部分可知，存在一个$\varepsilon > 0$和无穷多个$k$，使得$|s_k| \ge \varepsilon$。我们有$\frac{(2k)!}{k!} = (k + 1)(k + 2) \cdots (2k) \ge k^k$。所以对这些$k$，级数的项的大小至少为
$$ \frac{|t|^k}{k!} (2k)!\,\rho^{-2k-1} \varepsilon \ge \frac{\varepsilon}{\rho} \Big( \frac{k |t|}{\rho^2} \Big)^k , $$
当$t \ne 0$时，它趋于$\infty$。各项不趋于$0$，因此级数发散。
:::

::: solution exr:pcl-ultrahyperbolic
1. 符号为$(+, +, -, -)$，$n = 4$。该方程不是椭圆型；因为$n_0 = 0$，也不是抛物型；因为$n_+ = n_- = 2$，也不是双曲型。它不属于这三种类型中的任何一种。平面$x_1 - y_1 = 0$的法向量为$(1, 0, -1, 0)$，$\sigma = 1 - 1 = 0$，因此它是特征平面。平面$y_2 = 0$有$\sigma = -1$，因此它不是特征平面。
2. 函数$u_n = \frac{e^{-\sqrt n}}{n} \sin(n y_1) \sinh(n y_2)$满足$(u_n)_{y_1 y_1} = -n^2 u_n$和$(u_n)_{y_2 y_2} = n^2 u_n$，且不依赖于$x$。因此它满足该方程。其在$y_2 = 0$上的数据为$u = 0$和$u_{y_2} = e^{-\sqrt n} \sin n y_1$。这些是@prop:pcl-hadamard的数据，且解的大小相同。因此那里的证明可逐字适用。
3. @prop:pcl-cauchy-data在$y_2 = 0$上成立。对于解析数据，@cor:pcl-second-order给出了平面附近的解。霍尔格伦定理在$C^2$中给出唯一性。本章未说明对于非解析的数据是否存在解，也未说明哪些其他数据能构成良定问题。
:::

::: solution exr:pcl-majorants
1. 设$\rho < r < \rho_0$。由柯西估计，这三个级数的系数大小均不超过$K r^{-k} \le K \rho^{-k}$，其中$K$是$|a|$、$|b|$和$|u_0|$在$|x| = r$上的上界。$\frac{M}{1 - x/\rho}$的系数为$M \rho^{-k}$。取$M = K$。
2. 设$a = \sum a_i x^i$和$b = \sum b_i x^i$。比较方程两边$t^j x^k$的系数，得到
$$ (j + 1)\, c_{j+1, k} = \sum_{i=0}^{k} \big( a_i (k - i + 1)\, c_{j, k-i+1} + b_i\, c_{j, k-i} \big) , $$
且$c_{0k}$是$u_0$的系数。因此$c_{jk}$可由对$j$的归纳确定。只出现和、积以及除以$j + 1$，所以$c_{jk}$是一个系数非负的多项式。将$a$、$b$、$u_0$换成它们的优函数。同样的多项式给出$V$的系数$C_{jk}$，于是$|c_{jk}| \le C_{jk}$。
3. 由于$V_x + V = e^{-x} W_x$，该问题化为具有$W(0, x) = \frac{M e^x}{1 - x/\rho}$的$\big( 1 - \frac{x}{\rho} \big) W_t = M W_x$。我们有$s_t = M$和$s_x = 1 - \frac{x}{\rho}$，因此每个函数$W = h(s)$都满足该方程。在$t = 0$处，当$x$较小时，$s = x - \frac{x^2}{2\rho}$给出$1 - \frac{x}{\rho} = \sqrt{1 - 2s/\rho}$，即$x = X(s) = \rho \big( 1 - \sqrt{1 - 2s/\rho} \big)$。所以
$$ V = \frac{M e^{X(s) - x}}{\sqrt{1 - 2s/\rho}} , \qquad s = x - \frac{x^2}{2\rho} + Mt . $$
只要$|s| < \frac{\rho}{2}$，它在$(t, x)$处是全纯的，因此在$(0, 0)$附近全纯。它的幂级数在那里解$V$的问题，所以由第2部分的唯一性，它就是$\sum C_{jk} t^j x^k$，并且在$(0, 0)$附近绝对收敛。由第2部分，$u$的级数也在那里收敛。其和满足该方程，因为两边系数一致。
:::

::: solution exr:pcl-hadamard-lectures
1. 实部是 $u_y$，虚部是 $u_x$，两者均为 $C^1$类。柯西-黎曼方程为 $(u_y)_x = (u_x)_y$ 和 $(u_y)_y = -(u_x)_x$。第一个是二阶偏导数的对称性，第二个是 $\Delta u = 0$。
2. 函数$h$可以连续延拓到$D^+ \cup I$。在$I$上，有$u = 0$，因此$u_x = 0$为零，且$h(x) = g(x)$为实数。根据@thm:harm-schwarz-reflection的第2部分，$h$可以延拓为圆盘$|z| < r$上的全纯函数。它在$I$上一点的泰勒级数在该点附近收敛，且当$x$为实数时，其和为$g(x)$。所以$g$在$I$上是实解析的。
3. 函数$|x|^3$属于$C^2$类，但在$0$附近不是实解析的：当$x > 0$很小时等于$x^3$的幂级数就是$x^3$，而它在$x < 0$上不等于$|x|^3$。因此，对任何$D^+$内的$r > 0$，都不存在解。若$u$是直线下方的解，则$-u(x, -y)$是直线上方的解，且数据相同，所以直线下方也没有解。对于多项式$g_n \to g$，解$u_n$在整个平面上存在。由@prop:pcl-hadamard可知，$g$的微小变化可能导致$u$的巨大变化，所以$u_n$未必收敛，这并不矛盾。
:::

::: solution exr:pcl-mach
这里$a = 1 - M^2$，$b = 0$，$c = 1$，特征值为$1 - M^2$和$1$。当$M = 0, \dots, 0.8$时方程为椭圆型，当$M = 1$时为抛物型。此时方程是$u_{yy} = 0$，特征线是直线$x = \text{const}$。当$M > 1$时，方程为双曲型。斜率满足$(1 - M^2) y'^2 + 1 = 0$，所以$m = \frac{1}{\sqrt{M^2 - 1}}$。

| $M$ | 斜率$m$ | 角度（度） |
| --- | --- | --- |
| $1.2$ | $1.508$ | $56.4$ |
| $1.4$ | $1.021$ | $45.6$ |
| $1.6$ | $0.801$ | $38.7$ |
| $1.8$ | $0.668$ | $33.7$ |
| $2.0$ | $0.577$ | $30.0$ |

角$\theta$满足$\sin\theta = \frac1M$，因为$\tan\theta = \frac{1}{\sqrt{M^2 - 1}}$。当$M \to 1$时，$\theta \to 90$度，特征线变为与流动方向垂直。当$M \to \infty$时，$\theta \to 0$，扰动保持接近流动方向。在精确运算中，$M = 1$是网格中的一个点；考虑舍入误差时，容差@alg:pcl-type能找到它。
:::

::: solution exr:pcl-lean-heat
`HasDerivAt.exp`包含链式法则。每个`convert`在同一个数的两种形式之间建立一个方程，该`ring`闭合。

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem heat_solution (x t : ℝ) :
    HasDerivAt (fun s => exp (-s) * sin x) (-(exp (-t) * sin x)) t ∧
    HasDerivAt (fun y => exp (-t) * sin y) (exp (-t) * cos x) x ∧
    HasDerivAt (fun y => exp (-t) * cos y) (-(exp (-t) * sin x)) x := by
  refine ⟨?_, (hasDerivAt_sin x).const_mul _, ?_⟩
  · have h : HasDerivAt (fun s : ℝ => exp (-s)) (exp (-t) * -1) t :=
      (hasDerivAt_id t).neg.exp
    convert h.mul_const (sin x) using 1
    ring
  · convert (hasDerivAt_cos x).const_mul (exp (-t)) using 1
    ring
```

三部分分别表示$u_t = -e^{-t} \sin x$、$u_x = e^{-t} \cos x$和$(u_x)_x = -e^{-t} \sin x$。因此在每一点处有$u_t = u_{xx}$。
:::
