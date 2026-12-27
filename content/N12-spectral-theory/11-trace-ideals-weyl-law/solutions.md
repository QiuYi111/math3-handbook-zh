---
title: 答案与解法
---

## 自我检测

::: answer chk:trid-opening
1. $\frac{\pi}{0.4} - \frac12 \sqrt{10\pi} + \frac14 = 7.853982 - 2.802496 + 0.25 = 5.301486$.
2. 迹是边长为$\pi$的正方形在时刻$s = t\pi^2/a^2$的迹。将$s$代入@eq:trid-square-trace：$\frac{a^2}{4\pi t} - \frac{a}{2\sqrt{\pi t}} + \frac14$。面积是$a^2$，边界长度是$4a$，常数是$\frac14$，对每一个$a$都成立。
:::

::: answer chk:trid-schatten
1. $\sum_k k^{-p/2} < \infty$ 与 $p > 2$ 完全相同。
2. $\lVert A \rVert = s_1(A)$，和 $s_1(A)^p \le \sum_n s_n(A)^p$。
:::

::: answer chk:trid-trace
1. $\operatorname{tr} A = 0 + 0 = 0$。但$A^* A$的特征值为$1$和$0$，所以$\lVert A \rVert_{\mathcal{S}_1} = 1$。
2. $T_k g = \langle \bar e, g \rangle e$与$e(x) = e^x$相乘，是一个秩为一的算子，所以$\operatorname{tr} T_k = \int_0^1 e^{2x} \, dx = \frac{e^2 - 1}{2}$。
:::

::: answer chk:trid-kss
1. $\lVert \mathbf{1}_{[0, 1]} \rVert_2 \lVert \mathbf{1}_{[-1, 1]} \rVert_2 = \sqrt 2$. 因为 $\check g(z) = \int_{-1}^1 e^{2\pi i z\xi} \, d\xi = \frac{\sin 2\pi z}{\pi z}$，核是 $\mathbf{1}_{[0, 1]}(x) \frac{\sin 2\pi(x - y)}{\pi(x - y)}$。
2. $(-\Delta + 1)^{-1} = T_g$与$g(\xi) = (4\pi^2 |\xi|^2 + 1)^{-1}$结合，这在$L^p(\mathbb{R}^3)$中对$2p > 3$成立。因此该定理对每一个$p \ge 2$都适用。
:::

::: answer chk:trid-birman-schwinger
1. 利用$x = x'/\lambda$和$y = y'/\lambda$，被积函数获得$\lambda^4 \cdot \lambda^2$，测度变为$\lambda^{-6}$。这个数值也不会改变：伸缩$u \mapsto \lambda^{3/2} u(\lambda x)$是幺正的，将$-\Delta + V$映射为$\lambda^{-2}$倍的$-\Delta + \lambda^2 V(\lambda x)$，在幺正等价意义下成立。
2. @eq:trid-bs-bound给出$N(0, H) \le \lVert V \rVert_R^2 / (16\pi^2) < 1$，所以$N(0, H) = 0$。
:::

::: answer chk:trid-heat-trace
1. 各项$e^{-t\pi^2 k^2/L^2}$在$k$中递减，因此它们在$k \ge 1$上的和至多为$\int_0^\infty e^{-t\pi^2 x^2/L^2} \, dx = \frac{L}{2\sqrt{\pi t}} = \frac{L}{\sqrt{4\pi t}}$。
2. 由帕塞瓦尔恒等式$p_U(x) = \sum_j |\langle k(x, \cdot), e_j \rangle|^2 = \sum_j |T e_j(x)|^2$，以及@prop:trid-heat-upper的证明，每个部分和被$(4\pi t)^{-n/2}$所限制。
:::

::: answer chk:trid-weyl
1. 因为$N(\lambda_k) < k \le N(\lambda_k + \varepsilon)$对每一个$\varepsilon > 0$成立，所以它表示$\lambda_k \sim 4\pi^2 \big( k/(\omega_n |U|) \big)^{2/n}$。
2. 在两个不等式$\int P_1(e^{-x}) e^{-x} \, d\nu_t \le \nu_t([0, 1]) \le \int P_2(e^{-x}) e^{-x} \, d\nu_t$中，将点态不等式与$\nu_t$相乘积分。
:::

::: answer chk:trid-li-yau
1. 在$F \le \lVert e_\xi \rVert_{L^2(U)}^2 = |U|$中，$m$是浴缸的高度。特征基存在是因为$|U| < \infty$（@prop:trid-heat-upper）。
2. 这个上界是$\frac12 \cdot 4\pi^2 \cdot \frac{1}{\pi} \cdot \frac{1}{\pi^2} = \frac{2}{\pi} \approx 0.64$，远低于$2$。
:::

::: answer chk:trid-computing
1. 在窗框上，三个模型函数的大小分别为$\frac{1}{4\pi t}$、$\frac{1}{8\sqrt{\pi t}}$和$1$。迹中的误差来自截断误差以及阶数为$\sqrt t$的项。它是较大项的一个较小部分，因此对$\frac{1}{4\pi t}$的系数影响最小，对常数项影响最大。
2. 通过交错，$j_{1,2} > j_{0,2}$和$j_{3,1} > j_{2,1}$，因此位于$5.2$下方的零是$j_{0,1} < j_{1,1} < j_{2,1}$。考虑重数$1, 2, 2$，$j_{2,1}^2 = 26.37$是$\lambda_4 = \lambda_5$。
:::

## 练习题

::: solution exr:trid-diagonal
$A^* A e_k = |a_k|^2 e_k$，所以 $|A| e_k = |a_k| e_k$。奇异值是 $|A|$ 的非零特征值，按重数从大到小排列，也就是非零的 $|a_k|$ 从大到小排列，于是 $\lVert A \rVert_{\mathcal{S}_p}$ 的公式成立。对 $p_0 \le p < q$，令 $S = \lVert A \rVert_{\mathcal{S}_p}$。则 $s_n(A)/S \le 1$，所以 $\sum_n (s_n(A)/S)^q \le \sum_n (s_n(A)/S)^p = 1$，且 $\lVert A \rVert_{\mathcal{S}_q} \le S$。又 $s_1^p \le \sum_n s_n^p \le s_1^{p - p_0} \sum_n s_n^{p_0}$，所以 $s_1 \le \lVert A \rVert_{\mathcal{S}_p} \le s_1^{1 - p_0/p} \lVert A \rVert_{\mathcal{S}_{p_0}}^{p_0/p}$，右端趋于 $s_1 = \lVert A \rVert$。
:::

::: solution exr:trid-no-schatten
元素为 $1/\log(k + 1)$ 的对角算子（$k \le N$）具有有限秩，并按范数收敛到 $A$，因为其元素趋于 $0$。所以 $A$ 是紧算子。由 @exr:trid-diagonal 得 $s_k(A) = 1/\log(k + 1)$。对 $p < \infty$，当 $k$ 充分大时，有 $(\log(k + 1))^p \le k + 1$，所以 $\sum_k (\log(k + 1))^{-p} \ge \sum_k \frac{1}{k + 1} - C = \infty$。
:::

::: solution exr:trid-projection
设$f_1, \ldots, f_n$为$P$的范围的一个标准正交基。对于标准正交基$(e_j)$，$\langle e_j, P e_j \rangle = \lVert P e_j \rVert^2 = \sum_i |\langle f_i, e_j \rangle|^2$，由帕塞瓦尔恒等式得$\sum_j \sum_i |\langle f_i, e_j \rangle|^2 = \sum_i \lVert f_i \rVert^2 = n$。由于$P^* P = P$具有特征值$1$，其重数为$n$，其余情况为$0$，$s_1 = \cdots = s_n = 1$和$\lVert P \rVert_{\mathcal{S}_p} = n^{1/p}$。
:::

::: solution exr:trid-interval-trace
令 $s = \pi t/L^2$，则对 $\vartheta(s) = \sum_{m \in \mathbb{Z}} e^{-\pi m^2 s}$ 有 $\sum_{k \ge 1} e^{-t\pi^2 k^2/L^2} = \frac12 (\vartheta(s) - 1)$。由 @thm:psum-theta、$\vartheta(s) = s^{-1/2} \vartheta(1/s)$ 和 $s^{-1/2} = L/\sqrt{\pi t}$ 得 $\pi/s = L^2/t$。所以迹为 $\frac{L}{2\sqrt{\pi t}} (1 + 2\sum_{j \ge 1} e^{-j^2 L^2/t}) - \frac12$，这就是所求公式。对 $L = \pi$，把迹写成 $\frac12 \sqrt{\pi/t} - \frac12 + \varepsilon(t)$，其中对 $t \le 1$ 有 $0 < \varepsilon(t) \le 2\sqrt{\pi/t} \, e^{-\pi^2/t}$。边长为 $\pi$ 的正方形，其迹为 $\big( \frac12 \sqrt{\pi/t} - \frac12 + \varepsilon \big)^2 = \frac{\pi}{4t} - \frac12 \sqrt{\pi/t} + \frac14 + O(t^{-1} e^{-\pi^2/t})$。
:::

::: solution exr:trid-triangle
设 $S_N = (\sum_{n \le N} s_n^p)^{1/p}$，并取 $B_N = \sum_{n \le N} c_n \langle y_n, \cdot \rangle x_n$，其中 $c_n = s_n^{p-1}/S_N^{p-1}$。则 $C B_N = \sum_{n \le N} c_n s_n \langle y_n, \cdot \rangle y_n$，所以 $\operatorname{tr}(C B_N) = \sum_{n \le N} s_n^p / S_N^{p-1} = S_N$。$B_N$ 的奇异值是 $c_n$；由于 $(p - 1) q = p$，有 $\sum_{n \le N} c_n^q = \sum_{n \le N} s_n^p / S_N^p = 1$。所以对每个 $N$，上确界至少为 $S_N$，因而至少为 $\lVert C \rVert_{\mathcal{S}_p}$；由 @prop:trid-trace-holder 可知它至多为 $\lVert C \rVert_{\mathcal{S}_p}$。对紧算子 $C$、紧算子 $D$ 和有限秩的 $B$，有 $\operatorname{tr}((C + D)B) = \operatorname{tr}(CB) + \operatorname{tr}(DB)$，取上确界便得 $\lVert C + D \rVert_{\mathcal{S}_p} \le \lVert C \rVert_{\mathcal{S}_p} + \lVert D \rVert_{\mathcal{S}_p}$。
:::

::: solution exr:trid-trace-holder
记 $s_n = s_n(A)$。*一个有界的量。* 对紧算子 $D$ 和 $M \ge 1$，令 $\sigma_k = \sum_{m \le k} \langle x_m, D y_m \rangle$、$\tau_k = \sum_{m \le k} s_m(D)$，则由 @eq:trid-ky-fan-sup 得 $|\sigma_k| \le \tau_k$。分部求和并用 $s_m - s_{m+1} \ge 0$ 可得
$$ \Big| \sum_{m \le M} s_m \langle x_m, D y_m \rangle \Big| = \Big| \sum_{m < M} (s_m - s_{m+1}) \sigma_m + s_M \sigma_M \Big| \le \sum_{m < M} (s_m - s_{m+1}) \tau_m + s_M \tau_M = \sum_{m \le M} s_m s_m(D) . $$

*$AB$ 是迹类算子。* 设 $(u_n)$、$(v_n)$ 分别是 $k$ 向量组的正交族，且 $C = \sum_{n \le k} \langle v_n, \cdot \rangle u_n$，于是 $\lVert C \rVert \le 1$、$s_m(BC) \le s_m(B)$。则 $\sum_{n \le k} \langle v_n, AB u_n \rangle = \sum_m s_m \langle x_m, BC y_m \rangle$，再用 $D = BC$ 和序列上的 Hölder 不等式，由 @eq:trid-ky-fan-sup 得 $\sum_{n \le k} s_n(AB) \le \sum_m s_m s_m(B) \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$。

*公式。* 设 $A_N = \sum_{n \le N} s_n \langle x_n, \cdot \rangle y_n$。则 $A_N B = \sum_{n \le N} s_n \langle B^* x_n, \cdot \rangle y_n$的迹为 $\sum_{n \le N} s_n \langle x_n, B y_n \rangle$。$A - A_N$的奇异值为 $s_{N+1}, s_{N+2}, \ldots$，因此上一步得到 $\lVert (A - A_N) B \rVert_{\mathcal{S}_1} \le (\sum_{n > N} s_n^p)^{1/p} \lVert B \rVert_{\mathcal{S}_q} \to 0$。由 $|\operatorname{tr} T| \le \lVert T \rVert_{\mathcal{S}_1}$、$\operatorname{tr}(AB) = \sum_n s_n \langle x_n, B y_n \rangle$，以及利用 $D = B$与 $M \to \infty$的界可得 $|\operatorname{tr}(AB)| \le \sum_n s_n s_n(B) \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$。
:::

::: solution exr:trid-kss-torus
*向量。* $f g(D) e_k = g(k) f e_k$ 和 $|e_k| = 1$，所以 $\sum_k \lVert f g(D) e_k \rVert^2 = \sum_k |g(k)|^2 \lVert f \rVert_2^2$。

*核。* 设 $G(z) = \sum_k g(k) e^{2\pi i k z}$，则由 Parseval 恒等式得 $G \in L^2(\mathbb{T})$，其中 $\lVert G \rVert_2 = \lVert g \rVert_{\ell^2}$。对 $h \in L^2(\mathbb{T})$，有 $g(D) h = \sum_k g(k) \hat h(k) e_k = G * h$，所以 $f g(D)$ 的核是 $f(x) G(x - y)$。它的平方积分等于 $\int |f(x)|^2 \int |G(x - y)|^2 \, dy \, dx = \lVert f \rVert_2^2 \lVert G \rVert_2^2$，因为 $\mathbb{T}$ 在平移下不变。
:::

::: solution exr:trid-bathtub-equality
若取等号，则函数 $(|\xi|^2 - R^2)(F - G) \ge 0$ 的积分为 $0$，故该函数几乎处处为零，而且 $F = G$ 在球面 $|\xi| = R$ 外几乎处处为零，而球面是零测集。又因为 $|U| < \infty$，由 Cauchy–Schwarz 不等式得 $\varphi_k \in L^1$，所以 $\hat\varphi_k$ 和 $F$ 都是连续的。一个连续函数若几乎处处等于 $|U| \mathbf{1}_{|\xi| \le R}$，就在开球内等于 $|U|$，在闭球外等于 $0$，这在球面上任一点都不可能。所以该引理对 $F$ 严格成立，对 @eq:trid-li-yau 也严格成立。
:::

::: solution exr:trid-volterra
$J^* g(x) = \int_x^1 g$，且$J J^*$的核为$\min(x, y)$，如@ex:trid-mercer所示。若$J J^* u = \mu u$与$\mu > 0$，则$u = \mu^{-1} \int_0^1 \min(x, y) u(y) \, dy$连续于$u(0) = 0$，则$u' = \mu^{-1} \int_x^1 u$与$u'(1) = 0$，且$u'' = -u/\mu$。因此$u = \sin(\omega x)$与$\omega = \mu^{-1/2}$及$\cos \omega = 0$，即$\omega = (k - \frac12)\pi$，且每个特征值都是单重的。反之，这些函数是特征函数。$J^* J$与$J J^*$的非零特征值在重数上一致，所以$s_k(J) = \mu_k^{1/2} = \frac{2}{(2k - 1)\pi}$。
:::

::: solution exr:trid-rectangle
特征值为$(j\pi/a)^2 + (k\pi/b)^2$。所以迹是$Z_a(t) Z_b(t)$，其中区间迹$Z_L(t) = \frac{L}{\sqrt{4\pi t}} - \frac12 + \varepsilon_L(t)$来自@exr:trid-interval-trace。这里对$t \le 1$有$0 < \varepsilon_L(t) \le C t^{-1/2} e^{-L^2/t}$。展开相乘，得到$\frac{ab}{4\pi t} - \frac{a + b}{4\sqrt{\pi t}} + \frac14$再加上至多为$C' t^{-1} e^{-m^2/t}$的各项，其中$m = \min(a, b)$。对每个$c < m^2$，这是$O(t^{-1/2} e^{-c/t})$。迹确定了$t^{-1}$和$t^{-1/2}$的系数，所以$ab$和$a + b$成立，而$a$、$b$是$x^2 - (a + b)x + ab$的根。
:::

::: solution exr:trid-images
将$x + r$平移$2r$会使正弦函数乘以因子$(-1)^k$，且正弦函数关于其每一个零点呈奇对称；这给出了对称性与周期$4r$。固定$y \in I$，并称该级数为$h(x)$；它收敛均匀，因此$h$是连续的，并在$\pm r$处为零。将$x \mapsto x - 4rj$代入第一类项，将$x \mapsto 2r - 4rj - x$代入第二类项。由于$K_t$是偶函数，$\varphi_k$具有周期$4r$和$\varphi_k(2r - x) = -\varphi_k(x)$，各项变为对$K_t(x - y) \varphi_k(x)$在区间$I + 4rj$和$(r, 3r) + 4rj$上的积分，这些积分拼接覆盖了$\mathbb{R}$。
$$ \int_I h(x) \varphi_k(x) \, dx = \int_{\mathbb{R}} K_t(x - y) \varphi_k(x) \, dx = e^{-t\lambda_k} \varphi_k(y) , $$
由给定公式，取 $a = k\pi/(2r)$。于是 $h$ 与 $p_I(t, \cdot, y)$ 在 $L^2(I)$ 的标准正交基 $(\varphi_k)$ 下有相同的系数，且二者都连续，所以它们相等。在 $x = y = 0$ 处，各项为 $K_t(2rm)$，符号为 $(-1)^m$，这正是 @lem:trid-interval-kernel 中的公式。
:::

::: solution exr:trid-bs-ball
对径向特征函数 $\psi$，设特征值为 $-\kappa^2 < 0$。则 $u = r\psi$ 满足 $u(0) = 0$，在 $r < 1$ 上满足 $-u'' = (g - \kappa^2) u$，在 $r > 1$ 上满足 $-u'' = -\kappa^2 u$，且 $u$ 与 $u'$ 在 $1$ 处连续。这里 $\kappa^2 < g$：由 $H \ge -g$ 得 $\kappa^2 \le g$，而 $\kappa^2 = g$ 在内部给出 $u = r$，所以 $u'(1) = u(1)$，而在外部有 $u'(1) = -\kappa u(1)$。于是内部 $u = \sin(kr)$，其中 $k = \sqrt{g - \kappa^2}$；外部 $u = c e^{-\kappa r}$，且 $k \cot k = -\kappa < 0$。若 $g \le \pi^2/4$，则 $k < \pi/2$ 和 $k \cot k > 0$，所以无解。若 $g > \pi^2/4$，函数 $k \cot k + \sqrt{g - k^2}$ 在 $k = \pi/2$ 处为正，在 $\min(\pi, \sqrt g)$ 附近为负，所以它在那里有一个零点。基态是径向的。因为 $V$ 是径向的，$H$ 的每个特征子空间由函数 $\psi = r^{-1} u(r) Y_{\ell m}$ 张成。对 $H^1$ 中这样的 $\psi$，用极坐标得 $q(\psi) = \int_0^\infty \big( |u'|^2 + \ell(\ell + 1) |u|^2 / r^2 - g \mathbf{1}_{r < 1} |u|^2 \big) \, dr$，如 @prop:schr-radial-reduction 所示。离心项非负，所以径向函数 $\psi_0 = r^{-1} u Y_{00}$ 满足 $q(\psi_0) \le q(\psi)$ 和 $\lVert \psi_0 \rVert = \lVert \psi \rVert$。因此若 $q(\psi) = -\kappa^2 \lVert \psi \rVert^2$，则 $q(\psi_0) \le -\kappa^2 \lVert \psi_0 \rVert^2$；由极小-极大原理，在径向函数上，$H$ 有不大于 $-\kappa^2$ 的特征值。
:::

::: solution exr:trid-karamata-monotone
由 $1 + \sin \lambda \ge 0$ 得 $N \ge 0$ 和 $N(0) = 0$。分部积分给出 $\int_0^\infty e^{-t\lambda} \, dN = t \int_0^\infty e^{-t\lambda} N(\lambda) \, d\lambda = \frac1t + t \operatorname{Im} \frac{1}{(t - i)^2} = \frac1t + \frac{2t^2}{(1 + t^2)^2}$。所以 $t Z(t) = 1 + \frac{2t^3}{(1 + t^2)^2} \to 1$，而 $N(\lambda)/\lambda = 1 + \sin \lambda$ 是振荡的。不成立的那个假设是 $N$ 单调不减：在 $\lambda = (2m + 1)\pi$ 处 $N'(\lambda) = 1 + \sin \lambda + \lambda \cos \lambda = 1 - (2m + 1)\pi < 0$。
:::

::: solution exr:trid-thin-domain
$|U| = \int 2 e^{-x^2} \, dx = 2\sqrt\pi$，且@thm:trid-weyl-law给出$N(\lambda) \sim \pi \cdot 2\sqrt\pi \cdot \lambda/(4\pi^2) = \lambda/(2\sqrt\pi)$。到边界的垂直距离限制了$d$，因此$\{d < \rho\}$包含满足$e^{-x^2} - \rho < |y| < e^{-x^2}$的点。对于$|x| \le \sqrt{\log(1/\rho)}$，该集合在$y$中的长度为$2\rho$，所以$|\{d < \rho\}| \ge 4\rho \sqrt{\log(1/\rho)}$，且不存在常数$M$成立。
:::

::: solution exr:trid-polygon
1. 每个直角对应$\frac{\pi^2 - \pi^2/4}{24\pi \cdot \pi/2} = \frac1{16}$，四个直角对应$\frac14$，即常数@eq:trid-square-trace。
2. 特征函数$\sin jx \sin ky - \sin kx \sin jy$满足$j > k \ge 1$时，其迹为$\frac12 (S(t)^2 - S(2t))$，其中$S(t) = \sum_{k \ge 1} e^{-tk^2}$。由@exr:trid-interval-trace，$S(t) = \frac12 \sqrt{\pi/t} - \frac12 + o(1)$，所以迹是
$$ \frac{\pi}{8t} - \frac{(2 + \sqrt 2)\sqrt\pi}{8\sqrt t} + \frac38 + o(1) . $$
面积$\frac{\pi^2}{2}$给出$\frac{\pi}{8t}$，周长$(2 + \sqrt 2)\pi$给出第二项。角度$\frac\pi2, \frac\pi4, \frac\pi4$给出$\frac1{16} + 2 \cdot \frac{15}{96} = \frac38$。
3. 由$\alpha_1 + \alpha_2 + \alpha_3 = \pi$可知，常数为$\frac{1}{24\pi} \big( \pi^2 \sum_i \frac{1}{\alpha_i} - \pi \big)$。由于$1/\alpha$是凸函数，故$\sum_i 1/\alpha_i \ge 9/\pi$成立，且仅当角度相等时取等号，因此常数至少为$\frac{9\pi - \pi}{24\pi} = \frac13$。
:::

::: solution exr:trid-liyau1983
1. $C_n = 4\pi^2 \omega_n^{-2/n}$，且韦伊定律给出 $\lambda_N \sim 4\pi^2 (N/(\omega_n |U|))^{2/n} = C_n (N/|U|)^{2/n}$。
2. $\lambda - \lambda_k$的项为正当且仅当$\lambda_k < \lambda$，因此$\sum_k (\lambda - \lambda_k)_+ = \max_N (N\lambda - \sum_{k \le N} \lambda_k)$。由@eq:trid-li-yau可知，其值至多等于实数$N \ge 0$上$N\lambda - \frac{n}{n + 2} C_n |U|^{-2/n} N^{1 + 2/n}$的最大值。该最大值在$N_* = |U| (\lambda/C_n)^{n/2}$处取得，值为$\frac{2}{n + 2} N_* \lambda$，而$C_n^{-n/2} = \omega_n/(2\pi)^n$给出了贝雷津界。
3. 对每一个$\lambda > 0$，都有$\sum_{k \le N} \lambda_k \ge N\lambda - \sum_k (\lambda - \lambda_k)_+ \ge N\lambda - \frac{2}{n + 2} \omega_n |U| \lambda^{1 + n/2} / (2\pi)^n$。选择$\lambda = C_n (N/|U|)^{2/n}$，使得$\omega_n |U| \lambda^{n/2}/(2\pi)^n = N$。右边是$\frac{n}{n + 2} N\lambda$，它是@eq:trid-li-yau。
:::

::: solution exr:trid-compute-disk
在$[0.002, 0.02]$上，拟合得到$A = 3.141690$、$L = 6.287627$、$c = 0.170516$，如@sec:trid-computing所示。在$[0.0002, 0.002]$上，得到$A = 1.19$、$L = -139$和$c = -161$。原因是截断：$\lambda_{2000} = 8161$，因此在$t = 0.0002$处，缺失的特征值对约$1220$的迹贡献了约$e^{-1.63}/(4t) \approx 240$。窗函数必须具有$t_0 \lambda_K$大的性质；对于$t_0 = 0.0002$，这需要$\lambda_K$接近$8 \cdot 10^4$，大约有$2 \cdot 10^4$个特征值。
:::

::: solution exr:trid-lean-trace
```lean
import Mathlib

open LinearMap

theorem trace_nonneg_of_eigenvalues {E : Type*} [NormedAddCommGroup E]
    [InnerProductSpace ℝ E] [FiniteDimensional ℝ E] {n : ℕ}
    (hn : Module.finrank ℝ E = n) {T : E →ₗ[ℝ] E} (hT : T.IsSymmetric)
    (hpos : ∀ i, 0 ≤ hT.eigenvalues hn i) : 0 ≤ T.trace ℝ E := by
  rw [hT.trace_eq_sum_eigenvalues hn]
  simpa using Finset.sum_nonneg fun i (_ : i ∈ Finset.univ) => hpos i
```

重写之后的目标是，特征值之和转化为$\mathbb{R}$后非负，而`simpa`消除了这个转化。一个正交投影$P$是对称的，其特征值为$0$和$1$，因此该定理给出$\operatorname{tr} P \ge 0$，迹公式给出$\operatorname{tr} P = n$，即特征值的个数等于$1$，如@exr:trid-projection所示。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
