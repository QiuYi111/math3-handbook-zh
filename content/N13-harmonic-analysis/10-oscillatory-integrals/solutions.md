---
title: 答案与解法
---

## 检查你的理解

::: answer chk:hos-opening
1. 当$|x^2 - 1| \le \frac1\lambda$时，在$x = \pm 1$附近可得到两个长度约为$\frac1\lambda$的区间。这比$\lambda^{-1/2}$短得多，因为相位在那里具有导数$\pm 2$。
2. 由于$x^2 + 2x = (x + 1)^2 - 1$，该积分等于$e^{-i\lambda} \sqrt{\pi/\lambda} \, e^{i\pi/4}$。
3. 当$\lambda < 1$时，界$\frac2\lambda$大于$2$，而$|I(\lambda)| \le 2$总是成立。
:::

::: answer chk:hos-nonstationary
1. 这里$v = 1$，$Da = i a'$。分部积分给出$\int e^{i\lambda x} a \, dx = -\frac{1}{i\lambda} \int e^{i\lambda x} a' \, dx = \frac1\lambda \int e^{i\lambda x} \, i a' \, dx$。
2. 它对所有$a \in C_c^\infty(\mathbb{R})$成立，因为$\varphi' \ge 1$处处成立。
3. 积分是$2 \int_0^1 (1 - x) \cos(\lambda x) \, dx = \frac2\lambda \int_0^1 \sin(\lambda x) \, dx = 2\lambda^{-2} (1 - \cos\lambda)$。第一次分部积分没有边界项，因为振幅是连续的。在第二次分部积分中，其导数的跃变仍然存在。因此，导数的跃变阶数为$k$时，只能实现衰减$\lambda^{-k-1}$。
4. 对于固定的$\lambda$，当$s \to 0$时，积分趋近于$\int a \, dx \ne 0$。若只用一个常数，就会对所有$\lambda$得到$|\int a \, dx| \le \frac{C_1}{\lambda}$，但这是错的。梯度$|\varphi_s'| = s$没有共同的下界。
:::

::: answer chk:hos-van-der-corput
1. 函数$g$不变号，因此$|g(b) - g(a)|$是$|g(a)|$和$|g(b)|$中的较大者减去较小者。由此得到$c_1 = 2$，再结合$c_{k+1} = 2c_k + 2$得到$c_k = 2^{k+1} - 2$。
2. 这里 $\varphi''' = 6$，所以上界是 $18 \, (6\lambda)^{-1/3} < 10 \lambda^{-1/3}$。
3. 该引理不适用，因为$|x|$在$0$处没有二阶导数。积分仍然很小。它等于$2 \int_0^1 e^{i\lambda x} \, dx$，其值至多为$\frac4\lambda$。
:::

::: answer chk:hos-stationary-phase
1. 临界点是$0$，且$\varphi(0) = 1$，$\varphi''(0) = -1$。主项是$e^{i\lambda} \, e^{-i\pi/4} \, (\frac{2\pi}{\lambda})^{1/2} \, a(0)$。
2. 一步得到$\frac{1}{2\lambda} \lVert g' \rVert_1$，这只给出$O(\lambda^{-1})$。新的积分具有相同的临界点，我们必须用到它是$O(\lambda^{-1/2})$这一点。
3. $\mathbb{R}$上的积分定义为$\lambda$固定时$v \to \infty$的极限。对于固定的$v$，边界项不是$0$。它们的阶为$\frac1\lambda$，比我们想要的误差还大。
:::

::: answer chk:hos-several-variables
1. 它们分别是$(\frac\pi\lambda)^{n/2} \, e^{i\pi n/4} \, a(0)$和$(\frac\pi\lambda)^{n/2} \, e^{-i\pi n/4} \, a(0)$。
2. 我们有$B_0 (B_0^{-1} B - 1)^k = (B B_0^{-1} - 1)^k B_0$，而$B B_0^{-1}$是$B_0^{-1} B$的转置。对$k$求和得$B_0 R = R^{\mathsf T} B_0$。因此$R^{\mathsf T} B_0 R = B_0 R^2 = B$。
3. 变量替换把临界点移到$y = 0$，其中$z$为任意值。于是对所有$z$，相位都是$Q$，只有振幅$b_z$依赖于$z$。函数$b_z$具有一致的界。
:::

::: answer chk:hos-surfaces
1. 在$(y, |y|^2)$处的法向量是$(-2y, 1)$的倍数。因此，满足$\omega_n \ne 0$的所有方向都在某一点处是法向。对于$\omega_n = 0$以及这些方向附近的所有方向，$\hat\mu$比任意次幂衰减得都快，因为$\operatorname{supp} \psi$上的法向始终远离$\omega_n = 0$。
2. 由缩放，变换为$r^{n-1} \hat\sigma(r\xi)$。因此它至多为$C r^{n-1} (1 + r|\xi|)^{-(n-1)/2}$。
3. 设$E$是$A \subseteq V$上的图像$X(y) = (y, h(y))$。锥面是$A \times (0, 1]$在$(y, t) \mapsto t X(y)$下的像。此映射的雅可比行列式为$t^{n-1} |{\det(DX, X)}|$。由于$X$是与$DX$的各列都正交的单位向量，这等于$t^{n-1} (\det DX^{\mathsf T} DX)^{1/2} = t^{n-1} (1 + |\nabla h|^2)^{1/2}$。在$t$上积分得到因子$\frac1n$。
:::

::: answer chk:hos-lattice
1. 当$|\hat\rho(\xi)| \le C(1 + |\xi|)^{-2}$时，$N_\delta$的误差是$C r \delta^{-1}$。当$\delta = 1$时，它等于$R\delta$。这只给出@eq:hos-gauss-bound的界$O(R)$。
2. 函数$\chi_R$不连续，级数$\sum |k|^{-3/2}$在平面上发散。因此@thm:psum-lattice不适用。
3. 点数是$(2R + 1)^2 = 4R^2 + 4R + 1$，面积是$4R^2$。误差的阶为$R$，因为每条直边都包含$2R + 1$个整数点。
:::

::: answer chk:hos-operators
1. 对于$(x - y)^2$，它是$-2$，并且定理对所有$a$都适用。对于$(x + y)^3$，它是$6(x + y)$，并且在$\operatorname{supp} a$上$x + y \ne 0$时定理适用。
2. 作除法后，梯度至少为$c$，导数有一致的界，对接近$y$的$y'$也是如此。因此，一个常数对所有对$y, y'$都成立。
3. 若$|x - x_0| \le \varepsilon$，则在球$|y - y_0| \le \frac\varepsilon\lambda$上，$\varphi(x, y) - \varphi(x_0, y)$的变化至多为$C\varepsilon \cdot \frac\varepsilon\lambda$。因此当$\varepsilon$很小且$\lambda$很大时，不会发生抵消，从而$|T_\lambda f(x)| \ge c \, (\frac\varepsilon\lambda)^n$。当$\lVert f \rVert_2 = C (\frac\varepsilon\lambda)^{n/2}$时，$T_\lambda$的范数至少为$c_\varepsilon \lambda^{-n/2}$。
:::

::: answer chk:hos-spherical
1. 对于$p = 2$，我们得到$\kappa = \frac32 - 2 = -\frac12$；对于$p = \frac32$，我们得到$\kappa = 0$。因此$p = \frac32$是端点。
2. 在$L^2$的界的求和中，$2^{-j(n-2)/2}$。对于$n = 2$，这些界不会变小。
3. $L^2$的界只能给出$p \ge 2$时的定理。对于$p < 2$，我们需要某个低于$p$的指数的界，而为此我们只有极大函数$M$。
:::

## 习题

::: solution exr:hos-quartic
变量替换 $x = \lambda^{-1/4} y$ 把它化为 $\lambda = 1$。对于 $\operatorname{Re} z > 0$，
$$ \int_0^\infty e^{-zx^4} \, dx = \Gamma(\tfrac54) \, z^{-1/4} . $$
对于$z > 0$，这是一个变量替换，并且两边在$z$中全纯。令$z = \varepsilon - i$和$\varepsilon \to 0$。利用$e^{-zx^4} = -\frac{1}{4zx^3} \frac{d}{dx} e^{-zx^4}$分部积分可知，在$[u, v]$上的积分至多为$Cu^{-3}$，且对所有$0 \le \varepsilon \le 1$都有相同的$C$。因此极限$\varepsilon \to 0$可以与反常积分交换，其值为$\Gamma(\frac54) (-i)^{-1/4} = \Gamma(\frac54) \, e^{i\pi/8}$。
:::

::: solution exr:hos-critical-points
临界点为 $\pm 1$、$\varphi''(\pm 1) = \pm 2$ 和 $\varphi(\pm 1) = \mp \frac23$。对于 $J = (-1, 1)$，$a$ 的支撑集没有临界点，因此积分衰减速度比任何幂函数都快。对于 $J = (0, 2)$，其阶为 $\lambda^{-1/2}$，主项为 $e^{-2i\lambda/3} \, e^{i\pi/4} \, (\frac\pi\lambda)^{1/2} \, a(1)$。当 $a(1) = 0$ 时，结果为 $0$。
:::

::: solution exr:hos-two-bounds
导数$2x + 1$单调，且至少为$1$，因此由$k = 1$可得$\frac3\lambda$。取$\varphi'' = 2$时，情形$k = 2$得到$\frac{8}{\sqrt{2\lambda}}$。当$\lambda > \frac{9}{32}$时，第一个界更优。
:::

::: solution exr:hos-saddle
Hessian 矩阵的特征值为 $2$ 和 $-2$，因此惯性指数为 $0$ 和 $|{\det H}| = 4$。主项为 $\frac{2\pi}{\lambda} \cdot \frac{a(0)}{2} = \frac{\pi}{\lambda} a(0)$。
:::

::: solution exr:hos-monotone
设 $x(s) = \frac{1}{3\lambda} (2s + \sin s)$，其中 $0 \le s \le 2\pi\lambda$。该函数光滑递增，且满足 $x(2\pi\lambda) = \frac{4\pi}{3}$。设 $s(x)$ 为其反函数，并设 $\varphi_\lambda(x) = \frac{s(x)}{\lambda}$。则 $\varphi_\lambda' = \frac{3}{2 + \cos s} \ge 1$，且
$$ \int_0^{4\pi/3} e^{i\lambda\varphi_\lambda(x)} \, dx = \int_0^{2\pi\lambda} e^{is} \, \frac{2 + \cos s}{3\lambda} \, ds = \frac{\pi\lambda}{3\lambda} = \frac\pi3 . $$
形如 $\frac C\lambda$（常数 $C$ 固定）的界，当 $\lambda$ 较大时不成立。函数 $\varphi_\lambda'$ 大约上下起伏 $\lambda$ 次。
:::

::: solution exr:hos-amplitude
设 $E(x) = \int_a^x e^{i\lambda\varphi(t)} \, dt$。由 @thm:hos-van-der-corput 在 $[a, x]$ 上得 $|E(x)| \le B = c_k \lambda^{-1/k}$。由于 $E$ 具有连续导数 $e^{i\lambda\varphi}$，且 $E(a) = 0$，对实部和虚部分别用 @thm:bv-parts 可得
$$ \int_a^b e^{i\lambda\varphi} \, g \, dx = E(b) \, g(b) - \int_a^b E \, dg . $$
第一项至多为 $B |g(b)|$。收敛到最后一个积分的和式 $\sum_j E(x_j) (g(x_j) - g(x_{j-1}))$ 至多为 $B \, V(g)$。如果 $g$ 具有连续导数，则 $dg = g' \, dx$ 和 $V(g) = \int |g'| \, dx$。
:::

::: solution exr:hos-bessel
相位$\sin\theta$的临界点为：$\frac\pi2$，其中$\varphi = 1$，$\varphi'' = -1$；以及$\frac{3\pi}{2}$，其中$\varphi = -1$，$\varphi'' = 1$。设$\eta \in C_c^\infty((0, 2\pi))$在两个临界点附近都等于$1$。由@thm:hos-one-variable及分割，振幅为$\eta$的积分，其主项为
$$ \Big( \frac{2\pi}{r} \Big)^{1/2} \big( e^{ir - i\pi/4} + e^{-ir + i\pi/4} \big) = 2 \Big( \frac{2\pi}{r} \Big)^{1/2} \cos\big( r - \tfrac\pi4 \big) $$
误差为 $O(r^{-3/2})$。函数 $1 - \eta$ 可延拓为周期为 $2\pi$ 的光滑函数，且在临界点附近为 $0$。因此，如 @thm:hos-nonstationary 那样，可以在一个周期内做两次分部积分。边界项相互抵消，这一部分为 $O(r^{-2})$。除以 $2\pi$ 得 @eq:hos-bessel。
:::

::: solution exr:hos-dirichlet
如 $|\frac{\sin x}{x}| \le 1$ 所示，其中 $|x| \le 1$ 的部分至多为 $2$。设 $1 \le u < v$。在 $[u, v]$ 上，相位 $x$ 与振幅 $g(x) = \frac1x$ 满足 $|g(v)| + V(g) = \frac1v + \frac1u - \frac1v = \frac1u \le 1$。因此，由 @prop:hos-amplitude 取 $k = 1$ 和 $\lambda = 1$，可得这一部分的界 $3$。该函数是偶函数，所以其中 $x \le -1$ 的部分也至多为 $3$。总和为 $8$。
:::

::: solution exr:hos-segment
我们有 $\hat\mu(\xi) = \int e^{-2\pi i t\xi_1} \, \psi(t) \, dt = \hat\psi(\xi_1)$。它不依赖于 $\xi_2$，所以 $\hat\mu(0, \xi_2) = \int \psi \, dt$ 在方向 $(0, \pm 1)$ 上没有衰减。函数 $\hat\psi$ 的衰减速度比 $\frac{1}{|\xi_1|}$ 的任何幂都快，且在给定的集合中，有 $|\xi| \le (1 + \frac1c) |\xi_1|$。
:::

::: solution exr:hos-morse
*临界点。* 映射 $\nabla_x \varphi$ 在 $(x_0, z_0)$ 处为 $0$，其对 $x$ 的导数在该点为 $H$。由 @thm:implicit-function 可知，存在开球 $V_1 \ni x_0$ 和 $Z_1 \ni z_0$ 以及光滑映射 $x_c \colon Z_1 \to V_1$，使得对每个 $z \in Z_1$，$x_c(z)$ 是 $\varphi(\cdot, z)$ 在 $V_1$ 内唯一的临界点。

*泰勒公式。* 对于 $x \in V_1$ 和 $z \in Z_1$，从 $x_c = x_c(z)$ 到 $x$ 的线段位于 $V_1$ 内。由于一阶导数在 $x_c$ 处为零，
$$ \varphi(x, z) = \varphi(x_c, z) + (x - x_c) \cdot B(x, z) (x - x_c) , \quad B(x, z) = \int_0^1 (1 - t) \, D_x^2 \varphi(x_c + t(x - x_c), z) \, dt . $$
矩阵 $B$ 关于 $(x, z)$ 对称且光滑。在 $x = x_c(z)$ 处，它为 $\frac12 D_x^2 \varphi(x_c(z), z)$。特别地，$B_0 = B(x_0, z_0) = \frac12 H$。

*根。* 我们把球缩小，使得 $\lVert B_0^{-1} B - 1 \rVert \le \frac12$。级数 $\sum_k \binom{1/2}{k} A^k$ 及关于 $A$ 的各元素的所有导数，在 $\lVert A \rVert \le \frac12$ 上一致收敛。因此 @eq:hos-root 中的 $R(x, z)$ 是光滑的。级数 $(1 + s)^{1/2}$ 与自身相乘（Cauchy 乘积）得 $1 + s$，而同一矩阵的幂彼此可交换。所以 $R^2 = B_0^{-1} B$。由 @chk:hos-several-variables 的第二个问题可得 $R^{\mathsf T} B_0 R = B_0 R^2 = B$。

*标准形。* 由@thm:spectral-real可知，存在正交矩阵$O$和对角矩阵$\Lambda$，满足$B_0 = O^{\mathsf T} \Lambda O$，并把正特征值排在前面。设$J$为这些特征值符号组成的对角矩阵，$P = |\Lambda|^{1/2} O$。则$B_0 = P^{\mathsf T} J P$，且$w \cdot J w = Q(w)$ 化为含 $H$ 符号的形式 @eq:hos-model。我们定义
$$ y(x, z) = P \, R(x, z) \, (x - x_c(z)) . $$
然后 $Q(y(x, z)) = (x - x_c) \cdot R^{\mathsf T} P^{\mathsf T} J P R (x - x_c) = (x - x_c) \cdot B (x - x_c)$。这是性质3。

*逆映射。* 在 $x = x_c(z)$ 处，因子 $PR$ 的导数乘以 $x - x_c = 0$。所以
$$ D_x y(x_c(z), z) = P \, R(x_c(z), z) , \qquad D_x y(x_0, z_0) = P . $$
映射$\Psi(x, z) = (y(x, z), z)$在$(x_0, z_0)$处的导数是一个分块矩阵，其对角块 $P$ 和 $1$ 可逆。由@thm:inverse-function可知，它在$(x_0, z_0)$的邻域上一一对应，且像集是该邻域内的开集。其逆映射光滑（见@rem:inv-ck）。我们选取球$V \subseteq V_1$，再选取球$Z \subseteq Z_1$，使得$V \times Z$位于这个邻域内，且$x_c(Z) \subseteq V$。这是可行的，因为$x_c$连续，且满足$x_c(z_0) = x_0$。至此性质1和性质2成立。

*行列式。* 在 $x = x_c(z)$ 处有 $(D_x y)^{\mathsf T} J \, D_x y = R^{\mathsf T} B_0 R = B = \frac12 D_x^2 \varphi$。由于 $|{\det J}| = 1$，可得 $|{\det D_x y}|^2 = 2^{-n} \, |{\det D_x^2 \varphi}|$，这就是性质4。
:::

::: solution exr:hos-cubic
我们有 $\hat\mu(\xi) = \int e^{i\varphi(t)} \, \psi(t) \, dt$，其中 $\varphi(t) = -2\pi (\xi_1 t + \xi_2 t^3)$。由 $|\hat\mu| \le \lVert \psi \rVert_1$，可以假设 $|\xi| \ge 1$。

*情形 $|\xi_2| \ge \frac16 |\xi_1|$。* 则 $|\xi| \le 7 |\xi_2|$。由 $|\varphi'''| = 12\pi |\xi_2|$，对 @prop:hos-amplitude 取 $k = 3$ 得 $|\hat\mu(\xi)| \le C |\xi_2|^{-1/3} \le C |\xi|^{-1/3}$。

*情形 $|\xi_2| < \frac16 |\xi_1|$。* 则 $|\xi| \le 2 |\xi_1|$，且在 $[-1, 1]$ 上 $|\varphi'| \ge 2\pi (|\xi_1| - 3 |\xi_2|) \ge \pi |\xi_1|$ 成立。在 $[-1, 0]$ 和 $[0, 1]$ 上，函数 $\varphi'$ 单调。因此，情形 $k = 1$ 给出 $|\hat\mu(\xi)| \le \frac{C}{|\xi_1|} \le C |\xi|^{-1/3}$。

*指数。* 假设对所有满足 $\frac13 < \beta < 1$ 的 $s \ne 0$，都有 $|\hat\mu(0, s)| \le C |s|^{-\beta}$。若 $\beta$ 更大，则更小的值也成立，因为 $\hat\mu$ 有界。令 $\kappa(s) = e^{-\pi s^2}$，则 $\hat\kappa = \kappa$。由 Fubini 定理
$$ \int \hat\mu(0, s) \, \delta\kappa(\delta s) \, ds = \int \psi(t) \, \kappa(t^3/\delta) \, dt = \delta^{1/3} \int \psi(\delta^{1/3} u) \, \kappa(u^3) \, du . $$
左边至多为 $C\delta^\beta \int |s|^{-\beta} \kappa(s) \, ds$。除以 $\delta^{1/3}$ 后，当 $\delta \to 0$ 时它趋于 $0$。但右边除以 $\delta^{1/3}$ 后趋于 $\psi(0) \int \kappa(u^3) \, du \ne 0$。
:::

::: solution exr:hos-ball
我们沿用 @thm:hos-lattice 的证明。在 $\mathbb{R}^3$ 上，由 @thm:gauss-general 和 @thm:hos-surface-decay 得 $|\hat\chi_1(\xi)| \le C |\xi|^{-1} |\xi|^{-1}$。我们用 $|\hat\rho(\xi)| \le C (1 + |\xi|)^{-2}$。所以
$$ \big| N_\delta(r) - \tfrac{4\pi}{3} r^3 \big| \le C r^3 \sum_{k \ne 0} (r|k|)^{-2} (1 + \delta|k|)^{-2} . $$
满足 $2^j \le |k| < 2^{j+1}$ 的点至多有 $C 8^j$ 个。它们至多贡献 $C r 2^j$，也至多贡献 $C r 2^{-j} \delta^{-2}$。对 $j$ 求和至多为 $C r \delta^{-1}$。由 @eq:hos-sandwich，误差至多为 $C (R^2 \delta + R \delta^{-1})$，再由 $\delta = R^{-1/2}$ 得 $O(R^{3/2})$。
:::

::: solution exr:hos-schrodinger
函数$\bar u(x, -t)$满足关于$\bar f$的方程，所以设$t \ge 0$。设$\chi \in C_c^\infty(\mathbb{R}^n)$在$|\xi| \le 1$时等于$1$，在$|\xi| \ge 2$时等于$0$。由于$\hat u(\xi, t) = e^{-4\pi^2 it|\xi|^2} \hat f(\xi)$，有$u(\cdot, t) = K_t * f$，其中
$$ K_t(x) = \int e^{2\pi i x \cdot \xi - 4\pi^2 it|\xi|^2} \, \chi(\xi) \, d\xi = \int e^{i\lambda\varphi(\xi, v)} \, \chi(\xi) \, d\xi , \quad \lambda = 4\pi^2 t , \quad v = \frac{x}{2\pi t} , \quad \varphi(\xi, v) = v \cdot \xi - |\xi|^2 . $$
我们必须证明 $|K_t(x)| \le C (1 + t)^{-n/2}$ 对所有 $x$ 成立。对于 $t \le 1$，我们使用 $|K_t| \le \lVert \chi \rVert_1$。设 $t \ge 1$。

*$v$ 很大。* 当 $|v| \ge 8$ 且 $|\xi| \le 2$ 时，有 $|\nabla_\xi \varphi| = |v - 2\xi| \ge \frac{|v|}{2}$。相位 $\frac{\varphi}{|v|}$ 的梯度至少为 $\frac12$，且各阶导数有共同上界。因此，取参数 $\lambda |v| \ge \lambda$ 应用 @thm:hos-nonstationary，对所有这样的 $v$ 给出 $C_N \lambda^{-N}$。

*$v$ 有界。* 所有满足 $|\xi| \le 2$ 且 $|v| \le 8$ 的 $(\xi, v)$ 构成紧集。在满足 $v \ne 2\xi$ 的点附近用 @thm:hos-nonstationary。在满足 $v = 2\xi$ 的点附近，Hessian 为 $-2$，由 @thm:hos-stationary-phase 的第2部分得 $C\lambda^{-n/2}$，其中常数对所有靠近该点的 $v$ 都适用。@thm:hos-surface-decay 的证明中的两个有限覆盖，则给出对 $|v| \le 8$ 统一适用的一个常数。
:::

::: solution exr:hos-spherical-needed
设 $|x| \ge 2$。以 $x$ 为球心、半径为 $|x|$ 的球经过 $0$。它在单位球内的部分面积至少为 $c > 0$。因此 $M_S f(x) \ge c |x|^{1-n}$。由于 $(n - 1)p = n$，函数 $|x|^{-(n-1)p} = |x|^{-n}$ 在 $|x| \ge 2$ 上的积分是无穷大。

弱型估计也不成立。函数$f$（见@ex:hos-spherical）当$p = \frac{n}{n-1}$时属于$L^p$，并且处处有$M_S f = \infty$。因此，对每个$\alpha$，都有$|\{M_S f > \alpha\}| = \infty$。
:::

::: solution exr:hos-huxley
我们在对$k$的求和中使用了约去，而@thm:hos-lattice的证明忽略了这一点。至于@eq:hos-sphere，@thm:hos-stationary-phase给出$\hat\chi_1(\xi) = |\xi|^{-3/2} \operatorname{Re}(c \, e^{2\pi i|\xi|}) + O(|\xi|^{-5/2})$，其中$c$是一个数。误差项对$N_\delta(r)$的贡献至多为$C r^{-1/2} \sum |k|^{-5/2}$，并且有界。因此，我们需要估计$M \le m < 2M$且$|t| \le m$时$e^{2\pi i r|k|}$在$k = (t, m)$上的求和。其余部分由对称性得出。

*我们引用的结果。* 设$g$为实值函数，且在长度为$L \ge 1$的区间上$\Lambda \le |g^{(5)}| \le h\Lambda$。则$|\sum_t e^{2\pi i g(t)}| \le C (h^{1/8} \Lambda^{1/30} L + \Lambda^{-1/30} L^{7/8})$。这是 van der Corput 关于五阶导数求和的方法[@titchmarsh1986, 定理5.13]。

*一个壳。* 设$g(t) = r \sqrt{t^2 + m^2}$。它的五阶导数为$r m^{-4} q(\frac tm)$，其中$q(s) = 15 s (3 - 4s^2) (1 + s^2)^{-9/2}$。我们略去满足$|q(\frac tm)| \le R^{-\varepsilon}$的$t$。对每个$m$，这些项至多为$C(M R^{-\varepsilon} + 1)$。对其余项，取$\Lambda = c R^{1-\varepsilon} M^{-4}$和$h = CR^\varepsilon$。若$R^{1/3 - \varepsilon} \le M \le R^{1/3 + \varepsilon}$且$\varepsilon$很小，则$\Lambda$接近$R^{-1/3}$。第一项相对于$M$几乎增益$R^{-1/90}$，第二项几乎增益$R^{-1/24 + 1/90}$。因此，存在$\tau > 0$，使得壳上的和对所有这些$M$至多为$C M^2 R^{-\tau}$。对$t$作分部求和，可使带光滑因子$|k|^{-3/2} \hat\rho(\delta k)$的和保持这个界，于是该和至多为$C M^{1/2} R^{-\tau} (1 + \delta M)^{-2}$。

*壳层求和。* 设$\delta = R^{-1/3 - \nu}$，其中$0 < \nu < \min(\varepsilon, \tau)$，$r = R \pm \delta$。满足$M \le R^{1/3 - \varepsilon}$的壳层贡献至多$C R^{1/2} R^{1/6 - \varepsilon/2}$。从$M$到$R^{1/3 + \varepsilon}$的壳层贡献至多$C R^{1/2 - \tau} \delta^{-1/2} = C R^{2/3 + \nu/2 - \tau}$。对更大的$M$，含大$N$的因子$(1 + \delta M)^{-N}$使其余部分小于任意次幂。误差$R\delta$为$R^{2/3 - \nu}$。所有指数都小于$\frac23$。要得到 Huxley 的指数，还需要更多。
:::

::: solution exr:hos-stein-wainger
*第一部分。* 虚部给出$\frac{\sin P(x)}{x}$的积分。我们对$d$作归纳。当$d = 0$时，积分为$0$，因为$\frac1x$是奇函数。设$d \ge 1$，并设$P$在$x^d$处的首项系数为$\gamma \ne 0$。代换$x = |\gamma|^{-1/d} y$不改变$\frac{dx}{x}$，因此可设$|\gamma| = 1$。在区间$[u, v]$上，若$u \ge 1$，则$|P^{(d)}| = d! \ge 1$；当$d = 1$时，导数$P'$为常数。振幅$\frac1x$满足$\frac1v + V(\frac1x) = \frac1u \le 1$。因此，当$\lambda = 1$时，@prop:hos-amplitude把$[u, v]$上的积分以$c_d$为界，对$[-v, -u]$同样成立。对$|x| \le 1$，我们比较$P$与$P_1 = P - \gamma x^d$。由于$|e^{iP} - e^{iP_1}| \le |x|^d$，变换的代价至多为$2 \int_0^1 x^{d-1} \, dx = \frac2d$。与$P_1$对应的积分至多为$C_{d-1}$。因此$C_d \le 2c_d + \frac2d + C_{d-1}$。

*第二部分.* 由Fubini定理 $\widehat{H_{a,b} f}(\xi) = m(\xi) \hat f(\xi)$ 与
$$ m(\xi) = \int_{a < |t| < b} e^{-2\pi i(\xi_1 t + \xi_2 t^2)} \, \frac{dt}{t} . $$
对次数至多为$2$的多项式，第一部分给出：对所有$\xi$、$a$和$b$，$|m(\xi)| \le C_2$成立。Plancherel 定理给出该界。文献讨论了所有$1 < p < \infty$的情形。
:::

::: solution exr:hos-best-constant
设$\varphi'' = \pm 2\gamma$，其中$\gamma \ge \frac12$。配方并令$t = \sqrt{\lambda\gamma} \, (x - x_0)$。除一个模为$1$的因子和一个复共轭外，该积分等于$(\lambda\gamma)^{-1/2} (F(v) - F(u))$，其中$u < v$任意。最坏情形是$\gamma = \frac12$，且$C = \sqrt2 \sup |F(v) - F(u)|$。

这是@fig:hos-opening中螺旋线上两点间的最大距离。我们在网格上计算$F$，用其幂级数，对大的$u$则用其在无穷远处的展开。这一搜索不是证明。网格上的最大距离为$2.379$，对应$v = -u = 1.516$。由此得$C = 3.364$，小于$c_2 = 8$的一半。软件包`examples/N13/oscillatory`的测试包含这一搜索。
:::

::: solution exr:hos-lean
圆盘内的所有点都位于正方形 $|x|, |y| \le 10$ 中。因此，该集合是一个有限集，Lean 可以对其进行计数。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Data.Set.Card
import Mathlib.Data.Int.Interval
import Mathlib.Tactic.Linarith

/-- The number of integer points in the closed disc of radius 10 is 317. -/
theorem disc_ten : {p : ℤ × ℤ | p.1 ^ 2 + p.2 ^ 2 ≤ 100}.ncard = 317 := by
  have h : {p : ℤ × ℤ | p.1 ^ 2 + p.2 ^ 2 ≤ 100} =
      ↑((Finset.Icc (-10 : ℤ) 10 ×ˢ Finset.Icc (-10 : ℤ) 10).filter
        (fun p => p.1 ^ 2 + p.2 ^ 2 ≤ 100)) := by
    ext ⟨x, y⟩
    simp only [Set.mem_ofPred_eq, Finset.coe_filter, Finset.mem_product, Finset.mem_Icc]
    constructor
    · intro hxy
      refine ⟨⟨⟨?_, ?_⟩, ?_, ?_⟩, hxy⟩ <;> nlinarith [sq_nonneg x, sq_nonneg y]
    · exact fun hxy => hxy.2
  rw [h, Set.ncard_coe_finset]
  decide +kernel
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
