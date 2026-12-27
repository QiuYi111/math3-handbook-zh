---
title: 热迹
---

设 $U \subset \mathbb{R}^n$ 是开集，满足 $|U| < \infty$，不一定有界，也不一定有正则边界。当 $-\Delta_U$ 具有紧预解式时，其特征值 $0 < \lambda_1 \le \lambda_2 \le \cdots$ 由 $N(\lambda) = \#\{k : \lambda_k < \lambda\}$ 计数，而**热迹**为
$$ \operatorname{tr} e^{t\Delta_U} = \sum_{k} e^{-t\lambda_k} = \int_0^\infty e^{-t\lambda} \, dN(\lambda) , \qquad t > 0 . $$ {#eq:trid-heat-trace}

::: proposition prop:trid-heat-upper (热迹的上界)
对于 $t > 0$，$e^{t\Delta_U}$是迹类算子，且 $\operatorname{tr} e^{t\Delta_U} \le (4\pi t)^{-n/2} |U|$。因此 $-\Delta_U$具有紧预解式。
:::

::: proof
设 $T = e^{t\Delta_U/2}$，则 $T = T^*$ 且 $T^2 = e^{t\Delta_U}$。由于 $K_s * K_s = K_{2s}$ 且 $K_s$ 是偶函数，故 $\lVert K_{t/2} \rVert_2^2 = K_t(0) = (4\pi t)^{-n/2}$。设 $(e_j)$ 是 $L^2(U)$ 的一组标准正交基，并固定 $N$。对满足 $|c| \le 1$ 且 $f = \sum_{j \le N} c_j e_j$ 的 $c \in \mathbb{C}^N$，由 @prop:qfrm-domination 和柯西-施瓦茨不等式，对几乎每个 $x$ 可得 $|\sum_{j \le N} c_j \, T e_j(x)| \le (K_{t/2} * |f|)(x) \le \lVert K_{t/2} \rVert_2 \lVert f \rVert_2 \le (4\pi t)^{-n/4}$。在除去一个零测集之外，这对所有实部和虚部均为有理数的 $c$ 都成立，因而对所有满足 $|c| \le 1$ 的 $c$ 成立，于是 $\sum_{j \le N} |T e_j(x)|^2 \le (4\pi t)^{-n/2}$。对 $U$ 积分，并令 $N \to \infty$，得 $\lVert T \rVert_{\mathcal{S}_2}^2 \le (4\pi t)^{-n/2} |U|$。所以 $e^{t\Delta_U} = T^* T$ 是迹类算子，其迹为 $\lVert T \rVert_{\mathcal{S}_2}^2$（@prop:trid-trace）。

在 $-\Delta_U$ 对应于 $(-\infty, \lambda)$ 的谱投影的值域上，有 $\lVert e^{t\Delta_U} u \rVert \ge e^{-t\lambda} \lVert u \rVert$。紧算子仅在有限维子空间上有下界，所以这个值域是有限维的，$\sigma_{ess}(-\Delta_U) = \emptyset$，并且 @cor:essp-compact-resolvent 适用。
:::

下界需要立方体的核。在 $I = (-r, r)$ 上，特征函数为 $\varphi_k(x) = r^{-1/2} \sin(k\pi (x + r)/(2r))$，特征值为 $\lambda_k = (k\pi/(2r))^2$；如同 @ex:spub-heat-interval 中一样，$e^{t\Delta_I}$ 有连续核 $p_I(t, x, y) = \sum_k e^{-t\lambda_k} \varphi_k(x) \varphi_k(y)$。在立方体 $Q = I^n$ 上，乘积 $\Phi_k = \varphi_{k_1}(x_1) \cdots \varphi_{k_n}(x_n)$ 在 $\overline{Q}$ 上光滑，且满足 $-\Delta \Phi_k = (\lambda_{k_1} + \cdots + \lambda_{k_n}) \Phi_k$。它们是在 $I$ 上检验函数乘积的 $H^1$ 极限，因为 $\varphi_k \in Q_I$。所以它们属于 $-\Delta_Q$ 的形式域，并由 @eq:qfrm-dirichlet-domain 知它们是特征函数。由富比尼定理（@thm:fub-fubini，@thm:fub-complete），它们是标准正交的。它们也是完备的。对于 $n = 1$，经过尺度变换后就是 @ex:spub-dirichlet-interval。设 $f \in L^2(Q)$ 与所有这些函数正交，并设 $\Psi$ 是最后 $n - 1$ 个变量上的乘积。由托内利定理（@thm:fub-tonelli）和柯西-施瓦茨不等式，$g(x_1) = \langle f(x_1, \cdot), \Psi \rangle$ 属于 $L^2(I)$；又由富比尼定理，它与每个 $\varphi_k$ 正交，所以对几乎每个 $x_1$ 有 $g(x_1) = 0$。由于 $\Psi$ 只有可数多个，对几乎每个 $x_1$，函数 $f(x_1, \cdot)$ 与它们全都正交。对 $n$ 用归纳法可知它为零，于是 $f = 0$。由 @thm:spub-compact-resolvent 得 $e^{t\Delta_Q} u = \sum_k e^{-t(\lambda_{k_1} + \cdots + \lambda_{k_n})} \langle u, \Phi_k \rangle \Phi_k$。因为 $|\varphi_k| \le r^{-1/2}$ 且 $\sum_k e^{-t\lambda_k} < \infty$，核级数 $\sum_k e^{-t(\lambda_{k_1} + \cdots + \lambda_{k_n})} \Phi_k(x) \Phi_k(y)$ 绝对一致收敛。它是 $e^{t\Delta_Q}$ 的核，并可分解为 $p_Q(t, x, y) = \prod_i p_I(t, x_i, y_i)$。

::: lemma lem:trid-interval-kernel (立方体中心的核)
$p_I(t, 0, 0) = (4\pi t)^{-1/2} \sum_{j \in \mathbb{Z}} (-1)^j e^{-j^2 r^2/t}$，且 $p_Q(t, 0, 0) \ge (4\pi t)^{-n/2} (1 - 2n e^{-r^2/t})$。
:::

::: proof
因为 $\varphi_k(0)^2$ 在奇数 $k$ 时为 $1/r$，在偶数 $k$ 时为 $0$，所以 $p_I(t, 0, 0) = \frac{1}{2r} \sum_{k \text{ odd}} e^{-ak^2}$（其中 $a = \pi^2 t/(4r^2)$），即对所有奇数 $k \in \mathbb{Z}$ 求和。这个和等于 $\vartheta(a/\pi) - \vartheta(4a/\pi)$，其中 $\vartheta(s) = \sum_{m \in \mathbb{Z}} e^{-\pi m^2 s}$。把 @thm:psum-theta 应用于两项。由于 $\pi^2/a = 4r^2/t$，
$$ \sum_{k \text{ odd}} e^{-ak^2} = \sqrt{\frac{\pi}{a}} \Big( \sum_{m} e^{-4m^2 r^2/t} - \frac12 \sum_{j} e^{-j^2 r^2/t} \Big) = \frac{r}{\sqrt{\pi t}} \sum_{j} (-1)^j e^{-j^2 r^2/t} , $$
因为第一个和是第二个和在偶数项上的部分$j$。这是公式。该和是$1 - 2e^{-r^2/t} + 2(e^{-4r^2/t} - e^{-9r^2/t}) + \cdots$，其项递减，因此至少为$1 - 2e^{-r^2/t}$。伯努利不等式$(1 - s)^n \ge 1 - ns$对$s \le 1$给出了上界$p_Q(t, 0, 0) = p_I(t, 0, 0)^n$；对$s > 1$而言，该上界为负数，因此成立。
:::

第 $j$ 项是位于 $2rj$ 的图像源的自由核 $K_t$，符号为 $(-1)^j$；这些符号使和在 $\pm r$ 处为零（@fig:trid-images）。

::: figure fig:trid-images {fig=n12-trid-images width=0.95}
(a) 在 $I = (-1, 1)$ 上、当 $t = 0.1$ 时的 $p_I(t, x, 0)$（实线），即 $2j$ 处带符号高斯函数之和（虚线）。(b) $(4\pi t)^{1/2} p_I(t, 0, 0)$（实线）和界 $1 - 2e^{-1/t}$（虚线）。
:::

设$d(x)$为$x \in U$到$\mathbb{R}^n \setminus U$的距离。

::: theorem thm:trid-heat-trace (热迹的一阶项)
设$U \subset \mathbb{R}^n$为开集，且具有$|U| < \infty$，设$M, \rho_0 > 0$具有$|\{x \in U : d(x) < \rho\}| \le M\rho$，对$0 < \rho \le \rho_0$成立。则对$t > 0$，
$$ |U| - nM\sqrt{\pi n t} - 2n |U| e^{-\rho_0^2/(nt)} \le (4\pi t)^{n/2} \operatorname{tr} e^{t\Delta_U} \le |U| . $$ {#eq:trid-heat-trace-bounds}
所以当 $t \to 0$ 时，$\operatorname{tr} e^{t\Delta_U} = (4\pi t)^{-n/2} (|U| + O(\sqrt t))$。
:::

::: proof
*核*。由@prop:trid-heat-upper的证明可知，$T = e^{t\Delta_U/2}$是希尔伯特-施密特算子，因此它有核$k \in L^2(U \times U)$，由于$T$是自伴且实对称的，故该核为实对称。设$p_U(x) = \int_U k(x, z)^2 \, dz$，则$\operatorname{tr} e^{t\Delta_U} = \lVert T \rVert_{\mathcal{S}_2}^2 = \int_U p_U(x) \, dx$。

*与立方体的比较。* 设$Q \subset U$是立方体，$k_Q$是$e^{t\Delta_Q/2}$的核。由@prop:qfrm-domination，对$Q$中支撑的$f \ge 0$，有$0 \le e^{t\Delta_Q/2} f \le T f$。用$f = \mathbf{1}_A$和$\mathbf{1}_B$对框$A, B \subset Q$作测试，得到$0 \le k_Q \le k$在$Q \times Q$上几乎处处成立。所以对几乎每个$x \in Q$，$p_U(x) \ge \int_Q k_Q(x, z)^2 \, dz = p_Q(t, x, x)$，其中等号是$k_Q(x, \cdot)$按$Q$的特征函数展开的 Parseval 等式。同时取所有中心和有理性、边长为有理数的立方体。由于$p_Q(t, x, x)$关于$Q$的中心和边长连续，对几乎每个$x \in U$，这个不等式对每个满足$x \in Q \subset U$的立方体$Q$都成立。

*$x$处的立方体。* 中心为$x$、半边长为$r = d(x)/\sqrt n$的立方体，其半对角线为$d(x)$，因此位于$U$（@fig:trid-cubes）内。由@lem:trid-interval-kernel，平移至$x$，得$p_U(x) \ge (4\pi t)^{-n/2} (1 - 2n e^{-d(x)^2/(nt)})$。

*积分*。根据托内利定理，
$$ \int_U e^{-d^2/(nt)} \, dx = \int_0^\infty |\{d < \rho\}| \, \frac{2\rho}{nt} e^{-\rho^2/(nt)} \, d\rho \le \frac{M\sqrt{\pi n t}}{2} + |U| e^{-\rho_0^2/(nt)} , $$
由$|\{d < \rho\}| \le M\rho$得$\rho \le \rho_0$，由$|\{d < \rho\}| \le |U|$得$\rho > \rho_0$，以及$\int_0^\infty \rho^2 e^{-\rho^2/(nt)} \, d\rho = \sqrt{\pi} (nt)^{3/2}/4$。对$p_U$的界进行积分得到@eq:trid-heat-trace-bounds的左边，右边为@prop:trid-heat-upper。
:::

::: figure fig:trid-cubes {fig=n12-trid-cubes width=0.8}
一个椭圆在某些点上，中心的平方为$x$，半对角线为$x$和$d(x)$。虚线曲线距离边界为$\sqrt{2t}$，$t = 0.03$。在其外部，@lem:trid-interval-kernel的界限较差，在宽度约为$|\partial U| \sqrt{2t}$的条带内。
:::

对于一个具有分段光滑边界的平面区域，$M$涉及$|\partial U|$，误差的阶数为真实第二项$-|\partial U| / (8\sqrt{\pi t})$。

::: check chk:trid-heat-trace
1. 对于区间$(0, L)$，证明热迹在每一个$t > 0$上至多为$L/\sqrt{4\pi t}$。
2. 为什么对几乎每一个$x$，都有$p_U(x) \le (4\pi t)^{-n/2}$？
:::
