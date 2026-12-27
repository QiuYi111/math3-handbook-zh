---
title: 答案与解法
---

## 自我检测

::: answer chk:qfrm-forms
1. 以$m = -C$为下界，$\lVert u \rVert^2 \le \lVert u \rVert_q^2 = q(u) + (1 + C) \lVert u \rVert^2 \le (1 + 2C) \lVert u \rVert^2$。因此，形式范数等价于$\mathcal{H}$的范数，且$Q(q) = \mathcal{H}$在其内是完备的。
2. $u_n - u = \frac1n \sin n\pi x$，所以$\lVert u_n - u \rVert^2 = \frac{1}{2n^2}$且$\lVert u_n - u \rVert = \frac{1}{\sqrt 2 \, n} \to 0$。但$q(u_n - u) = \frac{1}{n^2} \int_0^1 n^2 \pi^2 \cos^2 n\pi x \, dx = \frac{\pi^2}{2}$对每个$n$都成立，所以$u_n$在二次型范数下不收敛于$u$。
:::

::: answer chk:qfrm-representation
1. $\langle u, A u \rangle = \sum_k (k\pi)^2 |u_k|^2$，且由@thm:qfrm-representation的第3部分，闭二次型为$Q(q) = D(A^{1/2}) = \{ u \in \ell^2 : \sum_k k^2 |u_k|^2 < \infty \}$上的$q(u) = \sum_k (k\pi)^2 |u_k|^2$。下界是$\pi^2$。
2. 取$m = \pi^2$，平移后的二次型为$q(u) + (1 - \pi^2) \lVert u \rVert^2$，其算子为$A + 1 - \pi^2$。因此，$G = (A + 1 - \pi^2)^{-1}$是在第$k$个坐标上乘以$\big( (k^2 - 1)\pi^2 + 1 \big)^{-1}$。其范数为$1$，在$k = 1$处取到。
:::

::: answer chk:qfrm-friedrichs
1. $A_F$是$S$的闭扩张，因此它扩张了$\bar S$。若一个自伴算子扩张自伴算子$\bar S$，则由@prop:sadj-maximal可知二者相等。
2. $D(A_F) \subset Q(\bar q_S) = H_0^1(0, 1)$，所以每个$u \in D(A_F)$都有$u(0) = 0$。函数$u = 1 + h x (1 - x)$满足$u'(0) = h = h u(0)$和$u'(1) = -h = -h u(1)$，因此它属于罗宾算子的定义域，并且$u(0) = 1$。
:::

::: answer chk:qfrm-dirichlet
1. $w$ 在闭扇形上连续，$0$ 在其两条边上连续，$\chi$ 对 $|x| \ge \frac12$ 而言为零，因此闭集 $\{ |w| \ge \varepsilon \} \cap \operatorname{supp} \chi$ 是 $U$ 的紧子集。故 $\chi G_\varepsilon(w)$ 是 $C^1$ 在 $U$ 中具有紧支撑的函数，且由 @lem:qfrm-lattice 的第2部分可知，它属于 $Q_U$。其梯度 $G_\varepsilon(w) \nabla \chi + \chi G_\varepsilon'(w) \nabla w$ 在 $L^2$ 中依控制收敛定理趋于 $w \nabla \chi + \chi \nabla w$，因为 $|G_\varepsilon(w)| \le |w|$、$0 \le G_\varepsilon' \le 1$、$G_\varepsilon'(w) \to 1$ 满足 $w > 0$，且 $|\nabla w| = \frac23 r^{-1/3}$ 是平方可积的。因此 $\chi G_\varepsilon(w) \to v$ 以范数形式和 $v \in Q_U$ 表示。由于 $\Delta v$ 有界，故 $v \in D(-\Delta_U)$ 由 @eq:qfrm-dirichlet-domain 得出。
2. 矩形$(-1, 1) \times (0, 1)$在$U$内，由@ex:qfrm-box知其第一特征值为$\pi^2 (\frac14 + 1) = \frac{5\pi^2}{4}$。正方形$(-1, 1)^2$包含$U$，其特征值为$\pi^2 (\frac14 + \frac14) = \frac{\pi^2}{2}$。由@prop:qfrm-domain-inclusion，$4.93 \approx \frac{\pi^2}{2} \le \lambda_1 \le \frac{5\pi^2}{4} \approx 12.34$，而$9.6397$介于二者之间。
:::

::: answer chk:qfrm-positivity
1. $\langle u, T u \rangle$是实数，因为$T$是自伴的，且$|T u| \le T |u|$，所以$\langle u, T u \rangle \le \int |u| \, |T u| \, d\mu \le \langle |u|, T |u| \rangle$。由于$\lVert |u| \rVert = \lVert u \rVert$，从$\lVert u \rVert^2$中减去得到不等式。
2. 设$z_1 < \cdots < z_r$为零点。在相邻零点之间的每个区间上，$|u| = \pm u$是$C^1$，且$|u|' = \pm u'$。所以$|u|$连续且分段$C^1$，因而绝对连续，且几乎处处导数为$\operatorname{sign}(u) u'$。该导数属于$L^2$，且$|(|u|)'| = |u'|$几乎处处成立，因此积分相等。
:::

::: answer chk:qfrm-extensions
1. 对$u \in D(A_K)$令$b = u'(0) = u'(1) = u(1) - u(0)$。分部积分得$\langle u, A_K u \rangle = -\int_0^1 \bar u u'' = \int_0^1 |u'|^2 - \big( \overline{u(1)} - \overline{u(0)} \big) b = \int_0^1 |u'|^2 - |u(1) - u(0)|^2$。由柯西-施瓦茨不等式得$|u(1) - u(0)|^2 = |\int_0^1 u'|^2 \le \int_0^1 |u'|^2$，等号成立当且仅当$u'$为常数，即在$\ker A_K$上。
2. 由@eq:qfrm-trace-bound，值$u(0)$在$H^1(0, 1)$上连续，所以$u(0) = 0$定义了一个闭子空间，且该条件在取闭包后仍成立。导数$u'(0)$对二次型范数不连续：满足$u'(0) = u'(1) = 0$的$C^1$函数在$H^1(0, 1)$中稠密，所以把 Neumann 条件加进定义域，得到的二次型的闭包仍是$q_N$。该条件只能从算子中得出。
:::

::: answer chk:qfrm-computing
1. $V_\ell \subset Q_U$，所以$q_U(u) / \lVert u \rVert^2$在$V_\ell$上的最小值至少是它在$Q_U$上的下确界$\lambda_1$。把$\ell$减半得到$V_\ell \subset V_{\ell/2}$，而更大空间上的最小值更小。
2. 已知梯度$g_1 = (-1, 0)/\ell$、$g_2 = (1, -1)/\ell$、$g_3 = (0, 1)/\ell$和面积$\ell^2/2$，按$\frac{\ell^2}{2} g_i \cdot g_j$得到各项，组成矩阵$\frac12 \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix}$。行列式两端$(0, 0)$和$(\ell, \ell)$处的项是$0$。在另一个三角形$(0, 0), (\ell, \ell), (0, \ell)$中，两端处的帽子函数是$1 - y/\ell$和$x/\ell$，它们的梯度互相正交，所以那里的项也是$0$。
:::

::: answer chk:qfrm-link-n11
1. 对$\varphi \in C_c^\infty(U)$，$|\varphi|^2$和$|\nabla \varphi|^2$在$U$上以及在$\mathbb{R}^n$上的积分相等，所以通过$0$延拓是从$C_c^\infty(U)$（装备$H^1(U)$范数）到$H^1(\mathbb{R}^n)$的等距映射。它可以延拓成闭包上的等距映射。这些延拓在$H^1(\mathbb{R}^n)$中的极限在$U$外为$0$，在$U$上等于$H^1(U)$中的极限，所以延拓后的映射就是通过$0$延拓，其像为闭包$Q_U$。
2. 它们都对应于 $\Delta u \in L^2$，这些正是正方形的 $u \in H_0^1 \cap H^2$。如果存在 $u \in H_0^1$ 和 $f = -\Delta u \in L^2$，则 $u$ 是 $f$ 的弱解，而 @thm:edq-convex 给出 $u \in H^2$。因此，$D(-\Delta_U) = H^2 \cap H_0^1$ 对应于正方形。
:::

## 练习题

::: solution exr:qfrm-multiplication
当$m = 0$时，形式范数为$\lVert u \rVert_q^2 = \int (1 + g) |u|^2 \, d\mu$，所以$Q(q)$是空间$L^2((1 + g) \mu)$，它是完备的。对$u \in L^2$，取$u_n = u \chi_{\{ g \le n \}} \in C$。由控制收敛定理，在$L^2$中有$u_n \to u$，所以$C$稠密；对$u \in Q(q)$，在$L^2((1 + g)\mu)$中也有同样的结论，所以$C$是形式核心。如果$g v \in L^2$，那么对$u \in Q(q)$有$q(u, v) = \langle u, g v \rangle$，由@thm:qfrm-representation第4部分可知$v$属于$D(A)$且$A v = g v$。反过来，如果对一切$u \in Q(q)$都有$q(u, v) = \langle u, f \rangle$，取$u = \chi_E h$，其中$E \subset \{ g \le n \}$测度有限且$h$有界。那么对所有这样的$E$和$h$有$\int_E \bar h (g v - f) \, d\mu = 0$，所以对每个$n$，几乎处处在$\{ g \le n \}$上有$g v = f$，并且$g v = f \in L^2$。
:::

::: solution exr:qfrm-c1-closure
当$m = 0$时，形式范数是$H^1(0, 1)$的范数。如果$u_n \in C^1[0, 1]$关于它是柯西序列，且$u_n \to 0$在$L^2$中，那么$u_n$在完备空间$H^1(0, 1)$中收敛，极限为$0$，且$q(u_n) \to 0$。所以@eq:qfrm-closable成立。闭包在$H^1(0, 1)$中的定义域是$\overline{C^1[0, 1]}$。这正是$H^1(0, 1)$：对$u \in H^1(0, 1)$，取$L^2$中连续的$g_n \to u'$，令$u_n(x) = u(0) + \int_0^x g_n$。则$u_n \in C^1[0, 1]$，$u_n' \to u'$属于$L^2$，且$\sup |u_n - u| \le \lVert g_n - u' \rVert \to 0$。所以闭包是$q_N$，由@ex:qfrm-interval-forms可知其算子是Neumann算子。

对于该限制，闭包$\{ u \in C^1[0, 1] : u(0) = u(1) = 0 \}$在$H^1(0, 1)$包含$C_c^\infty(0, 1)$，因此$H_0^1(0, 1)$，并且它位于$H_0^1(0, 1)$中，该集合是闭集，因为$u \mapsto u(0)$和$u \mapsto u(1)$由@eq:ubd-sup-bound连续。因此闭包是$q_D$.
:::

::: solution exr:qfrm-half-line-friedrichs
对$u \in C_c^\infty(0, \infty)$，有$\langle u, S u \rangle = \int_0^\infty |u'|^2 \ge 0$，形式范数是$H^1(0, \infty)$的范数。令$Q_0 = \{ u \in H^1(0, \infty) : u(0) = 0 \}$；它是闭的，因为$u \mapsto u(0)$连续。$C_c^\infty(0, \infty)$的闭包位于$Q_0$中。反过来，令$u \in Q_0$。取光滑的$\theta$，使得$1$在$[0, 1]$上、$0$在$[2, \infty)$上成立，则当$R \to \infty$时，由控制收敛定理在$H^1$中有$\theta(x/R) u \to u$，因为$\theta(x/R)$的导数至多为$\lVert \theta' \rVert_\infty / R$。属于$Q_0$且在$[b, \infty)$上为零的函数属于$H_0^1(0, b)$；缩放成$(0, b)$后，由@exr:ubd-closure-cc知它是$C_c^\infty(0, b)$中函数的极限。所以$Q(\bar q_S) = Q_0$。

$A_D^{+}$是自伴的，它延拓了$S$，因为$\varphi \in C_c^\infty(0, \infty)$的奇延拓光滑，且它的定义域由$H^2(\mathbb{R})$中奇函数的限制组成，这些奇函数属于$H^1(0, \infty)$并在$0$处为零。所以$D(A_D^{+}) \subset Q(\bar q_S)$，并且由@thm:qfrm-friedrichs第4部分得$A_D^{+} = A_F$。半直线上的Neumann算子，像第4章那样由偶延拓构造，是另一个非负延拓。它的形式是$H^1(0, \infty)$上的$\int_0^\infty |u'|^2$，与@ex:qfrm-interval-forms中的$q_N$相同。
:::

::: solution exr:qfrm-robin-large
对$0 \le h \le h'$，在$H^1(0, 1)$上有$q_h \le q_{h'}$，由@thm:qfrm-representation第1部分得$\lambda_1(h) \le \lambda_1(h')$。在$H_0^1(0, 1)$上，$q_h = q_D$，所以对单位向量有$\lambda_1(h) \le \inf q_D(u) = \pi^2$。函数$u = \cos k (x - \frac12)$满足$u(0) = \cos \frac k2$和$u'(0) = k \sin \frac k2$，所以$u'(0) = h u(0)$推出$k \tan \frac k2 = h$，由对称性得$u'(1) = -h u(1)$。在$(0, \pi)$上，函数$k \tan \frac k2$从$0$增加到$\infty$，所以对$h > 0$，那里恰好有一个根。奇函数$\sin k (x - \frac12)$需要$k \cot \frac k2 = -h < 0$，所以$k > \pi$，低于$\pi^2$的特征值来自偶函数的根。所以$\lambda_1(h) = k^2$对应这个根。

令$k = \pi - \delta$。则$\tan \frac k2 = \cot \frac\delta2 = \frac2\delta - \frac\delta6 + O(\delta^3)$，方程变为$\frac{2\pi}{\delta} - 2 + O(\delta) = h$。所以$\delta = \frac{2\pi}{h + 2} + O(h^{-3}) = \frac{2\pi}{h} + O(h^{-2})$，并且
$$ \lambda_1(h) = (\pi - \delta)^2 = \pi^2 - 2\pi\delta + \delta^2 = \pi^2 - \frac{4\pi^2}{h} + O(h^{-2}) . $$
对$h = 100$，这两项给出$9.4748$，与$9.4865$不符。对$h = 10$，它们给出$5.92$，与$6.9047$不符：项$O(h^{-2})$仍然很大。形式$\delta = 2\pi/(h + 2)$给出$9.4864$和$6.854$。
:::

::: solution exr:qfrm-lsc-weak
令$q(u_n) \to c$沿一个子列成立。则$\lVert u_n \rVert_q^2 = q(u_n) + (1 - m) \lVert u_n \rVert^2$有界。$Q(q)$是希尔伯特空间，因而自反；由@thm:wtop-reflexive-ball第2部分，再取一个子列，它在$Q(q)$中弱收敛到某个$v$。对$h \in \mathcal{H}$，映射$w \mapsto \langle h, w \rangle$是$Q(q)$上的有界线性泛函，因为$\lVert w \rVert \le \lVert w \rVert_q$。所以$\langle h, u_n \rangle \to \langle h, v \rangle$，也有$\langle h, u_n \rangle \to \langle h, u \rangle$。因此$u = v \in Q(q)$。$Q(q)$的范数凸且连续，所以@cor:wtop-lower-semicontinuous给出$\lVert u \rVert_q^2 \le \liminf \lVert u_n \rVert_q^2 = c + (1 - m) \lVert u \rVert^2$，因为$\lVert u_n \rVert \to \lVert u \rVert$。所以$q(u) \le c$。

反过来，假设该性质成立，且$(u_n)$以范数形式满足柯西条件。它在$\mathcal{H}$中收敛到某个$u$。对固定的$n$，$u_k - u_n \to u - u_n$在$\mathcal{H}$和$\liminf_k q(u_k - u_n) \le \varepsilon_n$中成立，且满足$\varepsilon_n \to 0$，因此$u - u_n \in Q(q)$在$q(u - u_n) \le \varepsilon_n$下成立。经过使$q \ge \lVert \cdot \rVert^2$的平移后，这说明$u_n \to u$在范数形式下成立，所以$Q(q)$是完备的。
:::

::: solution exr:qfrm-domain-inclusion
函数$\varphi \in C_c^\infty(U)$通过$0$延拓后属于$C_c^\infty(V)$，并且作为$\mathbb{R}^n$上的函数是同一个函数，在$H^1(\mathbb{R}^n)$中范数相同。所以$C_c^\infty(U)$在$H^1(\mathbb{R}^n)$中的闭包$Q_U$包含在$C_c^\infty(V)$的闭包$Q_V$中；两个形式都是$\int |\nabla u|^2$，所以$q_V = q_U$在$Q_U$上成立。由@thm:qfrm-representation第1部分，$\inf \sigma(-\Delta_V)$是$q_V(u)$在$Q_V$的单位向量上的下确界，该集合比$Q_U$的单位向量集合大，所以它至多为$\inf \sigma(-\Delta_U)$。取$U \ne V$可以达到相等：对$V = \mathbb{R}^n$，取$U = \mathbb{R}^n \setminus \{0\}$且$n \ge 2$，由@ex:qfrm-punctured得$-\Delta_U = -\Delta_V$，且两个下界都为$0$。
:::

::: solution exr:qfrm-neumann-box
*第1部分.* 在一个区间$(0, a)$上，设$f \in L^2(0, a)$与所有$\cos(k\pi x/a)$（$k \ge 0$）正交。它在$(-a, a)$上的偶延拓$F$与余弦正交，因为$\int_{-a}^a F \cos = 2 \int_0^a f \cos$；由于$F$是偶函数，它与正弦也正交。这些函数构成$L^2(-a, a)$的傅里叶基，所以$F = 0$和$f = 0$。由范数得到因子$\nu_k$。对长方体，各个变量基的乘积是标准正交的；由Fubini定理和对$n$的归纳可得到完备性，如@ex:qfrm-box中所做的那样。用奇延拓作同样的论证可知，正弦$\sin(k\pi x/a)$（$k \ge 1$）在$L^2(0, a)$中完备，所以带$k_j \ge 1$的$s_{k,j}$构成标准正交基。

*第2部分.* 固定$j$和$k$，满足$k_j \ge 1$。则$s_{k,j} = \sigma(x_j) \tau(x')$，其中$\sigma$是正弦因子，属于$H_0^1(0, a_j)$，而$\tau$是其余因子的乘积，在闭面上光滑。选$\sigma_m \in C_c^\infty(0, a_j)$，使$\sigma_m \to \sigma$在$H^1$中，并选$\tau_m$在开面的$C_c^\infty$中，使$\tau_m \to \tau$在$L^2$中。由弱导数的定义，$\langle \sigma_m \tau_m, \partial_j u \rangle = -\langle \sigma_m' \tau_m, u \rangle$，取极限得
$$ \langle s_{k,j}, \partial_j u \rangle = -\langle \partial_j s_{k,j}, u \rangle = -\frac{k_j \pi}{a_j} \langle c_k, u \rangle , $$
因为$\partial_j s_{k,j} = \frac{k_j \pi}{a_j} c_k$，且当$k_j \ge 1$时正弦和余弦的因子$\nu$一致。在基$(s_{k,j})$中的Parseval等式给出$\lVert \partial_j u \rVert^2 = \sum_{k_j \ge 1} (k_j \pi / a_j)^2 |\langle c_k, u \rangle|^2$，对$j$求和得$\sum_k \mu_k |\langle c_k, u \rangle|^2$。反过来，若这个和有限，令$g_j = -\sum_{k_j \ge 1} (k_j\pi/a_j) \langle c_k, u \rangle s_{k,j} \in L^2(R)$。对$\varphi \in C_c^\infty(R)$，有$\langle \partial_j \varphi, c_k \rangle = -\langle \varphi, \partial_j c_k \rangle = \frac{k_j\pi}{a_j} \langle \varphi, s_{k,j} \rangle$中的条件成立，所以$-\langle \partial_j \varphi, u \rangle = -\sum_k \langle \partial_j \varphi, c_k \rangle \langle c_k, u \rangle = \langle \varphi, g_j \rangle$。因此$\partial_j u = g_j$在分布意义下成立，且$u \in H^1(R)$。

*第三部分.* 单位映射把$u \mapsto (\langle c_k, u \rangle)_k$映到$\ell^2$，并把$\sum_k \mu_k |x_k|^2$这个形式映到其定义域上的二次型，该定义域关于乘以$\mu_k$的乘法算子是闭的，这一结论由@exr:qfrm-multiplication可知。所以$-\Delta_R^N c_k = \mu_k c_k$，下界是$\mu_0 = 0$，而且对每个$C$，只有有限多个$k$满足$\mu_k \le C$。因此特征值具有有限重数，并趋于$\infty$；由@thm:spub-compact-resolvent可知，该算子的预解式是紧的。
:::

::: solution exr:qfrm-half-line-robin
对$u \in H^1(0, \infty)$中的函数$|u|^2$，其导数为$2 \operatorname{Re}(\bar u u') \in L^1$，所以它在$\infty$处有极限；由于$|u|^2$可积，这个极限为$0$。所以$|u(0)|^2 = -2 \operatorname{Re} \int_0^\infty \bar u u' \le 2 \lVert u \rVert \lVert u' \rVert \le \varepsilon \lVert u' \rVert^2 + \varepsilon^{-1} \lVert u \rVert^2$。取$\varepsilon = 1/(2|\alpha|)$得到$q(u) \ge \frac12 \lVert u' \rVert^2 - 2\alpha^2 \lVert u \rVert^2$，同时得到$q(u) \le \frac32 \lVert u' \rVert^2 + 2\alpha^2 \lVert u \rVert^2$。因此$q$有下界，并且它的形式范数与$H^1(0, \infty)$的范数等价：$q$是闭的。

设$v$在算子的定义域内，且$q(u, v) = \langle u, f \rangle$对$u \in H^1(0, \infty)$成立。分布意义下，测试函数给出$-v'' = f$，因此由@lem:sadj-weak-derivative可知，在每个有界区间上$v' \in H^1$，并且$v \in H^2(0, \infty)$。对支撑有界的$u \in H^1$，有$\int_0^\infty \bar u' v' = -\overline{u(0)} v'(0) - \int_0^\infty \bar u v''$，所以$q(u, v) - \langle u, f \rangle = \overline{u(0)} (\alpha v(0) - v'(0)) = 0$，且$v'(0) = \alpha v(0)$。反之，每个满足该条件的$v \in H^2(0, \infty)$都有$q(u, v) = \langle u, -v'' \rangle$，因此由@thm:qfrm-representation的第4部分可知，该算子在这些$v$上是$-v''$的。

对$\alpha < 0$，$v = e^{\alpha x}$属于$H^2(0, \infty)$，且满足$v'(0) = \alpha = \alpha v(0)$和$-v'' = -\alpha^2 v$。由$\varepsilon = 1/|\alpha|$及$\alpha |u(0)|^2 \ge -\lVert u' \rVert^2 - \alpha^2 \lVert u \rVert^2$可得$q(u) \ge -\alpha^2 \lVert u \rVert^2$，所以特征值$-\alpha^2$是谱的最低点。
:::

::: solution exr:qfrm-form-sum
$q(u) \ge (m_1 + m_2) \lVert u \rVert^2$。有这下界后，$\lVert u \rVert_q^2 = \lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2 - \lVert u \rVert^2$，且它介于$\frac12 (\lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2)$和$\lVert u \rVert_{q_1}^2 + \lVert u \rVert_{q_2}^2$之间，因为$\lVert u \rVert \le \lVert u \rVert_{q_i}$。$q$的柯西序列也是$q_1$和$q_2$的柯西序列，所以它在$Q(q_1)$和$Q(q_2)$中收敛，且两个极限都等于它在$\mathcal{H}$中的极限$u$。所以$u \in Q(q)$，并且该序列在$q$的二次型范数下收敛到$u$。

若$v \in D(A_1) \cap D(A_2)$和$u \in Q(q_1) \cap Q(q_2)$，则$q(u, v) = \langle u, A_1 v \rangle + \langle u, A_2 v \rangle$，而@thm:qfrm-representation的第4部分给出$v \in D(A_1 \dotplus A_2)$，伴有$(A_1 \dotplus A_2) v = A_1 v + A_2 v$。

由@exr:qfrm-multiplication可知，$M_V$的形式是$\{ V^{1/2} u \in L^2 \}$上的$\int V |u|^2$，而$-\Delta$的形式是$H^1(\mathbb{R}^n)$上的$\int |\nabla u|^2$。对$\varphi \in C_c^\infty(\mathbb{R}^n)$，有$\int V |\varphi|^2 \le \lVert \varphi \rVert_\infty^2 \int_{\operatorname{supp} \varphi} V < \infty$，所以交集包含$C_c^\infty(\mathbb{R}^n)$，并且是稠密的。对$n = 1$，设$(r_k)$是全体有理数的枚举，并设$V(x) = \sum_k 2^{-k} |x - r_k|^{-1/2}$。在区间$I$上，对每个$r$都有$\int_I |x - r|^{-1/2} \, dx \le 2 \sqrt{2|I|}$，所以$V$在有界集上可积。若$u \in H^2(\mathbb{R})$且$V u \in L^2$，则$u$连续；而$u(r_k) \ne 0$会在$r_k$附近导致$|V u|^2 \ge c |x - r_k|^{-1}$，后者不可积。因此，在有理数点上有$u = 0$，并且$u = 0$：$D(-\Delta) \cap D(M_V) = \{0\}$。
:::

::: solution exr:qfrm-ball
边长为$2/\sqrt n$的立方体$(-1/\sqrt n, 1/\sqrt n)^n$包含于$B$，因为它的顶点范数为$1$，且其第一个特征值为$n \pi^2 / (2/\sqrt n)^2 = n^2 \pi^2 / 4$。立方体$(-1, 1)^n$包含$B$，且其特征值为$n \pi^2 / 4$。@prop:qfrm-domain-inclusion给出了两个界。当$n = 2$时，它们是$4.93 \le 5.7832 \le 9.87$，并且下界非常接近。外方形的面积是$4$，接近圆的面积$\pi$；内方形的面积是$2$，而特征值按面积的倒数缩放：$\lambda_1(t U) = t^{-2} \lambda_1(U)$。
:::

::: solution exr:qfrm-punctured-disk
$Q_U \subset Q_D$由@prop:qfrm-domain-inclusion得出。由于$C_c^\infty(D)$是$q_D$的形式核，且$Q_U$在$H^1(\mathbb{R}^2)$中闭合，因此只需证明$\varphi \in Q_U$对$\varphi \in C_c^\infty(D)$成立。设$\eta_\varepsilon$为@ex:qfrm-punctured在$n = 2$上的截断函数。则$(1 - \eta_\varepsilon) \varphi \to \varphi$在$H^1$中以$\varepsilon \to 0$形式出现，因此只需证明$\psi = (1 - \eta_\varepsilon) \varphi \in Q_U$。函数$\psi$在$|x| \le \varepsilon^2$处为零，故其支撑集仅包含有限个$p_k$，且满足$2^{-k} \ge \varepsilon^2$。设$\delta$小于任意两个这些点之间的距离的一半，并且小于它们到$\{0\}$的距离，将$\psi_\delta = \psi \prod_k (1 - \eta_\delta(x - p_k))$定义在这些$k$上。因子$\eta_\delta(\cdot - p_k)$的支撑集互不相交，因此$\psi - \psi_\delta = \sum_k \eta_\delta(x - p_k) \psi$，且每一项在$H^1$中由@ex:qfrm-punctured的估计趋于$0$。函数$\psi_\delta$属于$C_c^\infty(U)$。所以$\psi \in Q_U$，且$Q_U = Q_D$具有相同形式。由@thm:qfrm-representation中的唯一性，得$-\Delta_U = -\Delta_D$。
:::

::: solution exr:qfrm-krein-zero
对$u, v \in D(A_K)$，以同样的方式令$b_u = u(1) - u(0) = u'(0) = u'(1)$和$b_v$。分部积分得到
$$ \langle u, A_K v \rangle = \int_0^1 \bar u' v' - \big[ \bar u v' \big]_0^1 = \int_0^1 \bar u' v' - \overline{b_u} \, b_v , $$
其关于$u$和$v$在共轭意义下对称，因此$A_K$是对称的。由于$C_c^\infty(0, 1) \subset D(A_K)$，它是稠定算子。由$u = v$可知，它是$\int |u'|^2 - |\int u'|^2 \ge 0$。若$A_K u = 0$，则$u'' = 0$，所以$u = a + b x$，而这些满足条件。对$z = -1$和$f \in L^2$，设$u_p \in H^2(0, 1)$是$-u'' + u = f$的一个解。通解是$u_p + \alpha e^x + \beta e^{-x}$，而两个条件$u'(0) = u(1) - u(0)$和$u'(1) = u(1) - u(0)$是关于$(\alpha, \beta)$的两个线性方程。若$f = 0$且$u$满足它们，则$0 = \langle u, (A_K + 1) u \rangle \ge \lVert u \rVert^2$，因此齐次系统只有零解，该方程组可逆，并且$A_K + 1$是满射。由@prop:sadj-real-point可知，$A_K$是自伴的。

映射$u(x) \mapsto u(1 - x)$保持$D(A_K)$，并与$A_K$可交换，因此特征函数关于$\frac12$分为偶函数和奇函数。对$\lambda = k^2 > 0$，$u = \cos k(x - \frac12)$满足$u'(0) = k \sin \frac k2 = -u'(1)$，所以$\sin \frac k2 = 0$，进而$k = 2\pi j$，于是$u(1) - u(0) = 0 = u'(0)$：特征值是$4\pi^2 j^2$。对$u = \sin k(x - \frac12)$，有$u'(0) = u'(1) = k \cos \frac k2$和$u(1) - u(0) = 2 \sin \frac k2$，所以条件是$\tan \frac k2 = \frac k2$。利用$s = k/2$，在$(\pi, \frac{3\pi}{2})$上对$\sin s - s \cos s$用二分法求得$s \approx 4.49341$，所以$k \approx 8.98682$和$\lambda \approx 80.763$。下一个根给出$\lambda \approx 238.72$，依此类推；再结合重数为$2$的$0$，谱从$0, 0, 39.478, 80.763, 157.914$开始。
:::

::: solution exr:qfrm-interval-positivity
对$U = (0, 1)$，由@ex:qfrm-friedrichs-interval以及@def:qfrm-dirichlet-laplacian后的讨论可得$Q_U = H_0^1(0, 1)$和$q_U = q_D$。@lem:qfrm-lattice的第1部分给出$|u| \in H_0^1(0, 1)$，满足$q_D(|u|) \le q_D(u)$，因此由@thm:qfrm-beurling-deny可知$e^{-tA_D}$保持正性。特征函数$\sqrt 2 \sin k\pi x$对应特征值$k^2 \pi^2$，由此得到核$2 \sum_{k \ge 1} e^{-k^2\pi^2 t} \sin k\pi x \sin k\pi y$。当$t$较小时，约$t^{-1/2}$项的大小接近其最大值，正负号随$k$变化；正性来自级数中看不出来的抵消。当$t$较大时，$|\sin k\theta| \le k |\sin \theta|$给出
$$ p_t(x, y) \ge 2 \sin \pi x \sin \pi y \Big( e^{-\pi^2 t} - \sum_{k \ge 2} k^2 e^{-k^2 \pi^2 t} \Big) , $$
当$\sum_{k \ge 2} k^2 e^{-(k^2 - 1)\pi^2 t} < 1$时该式为正，例如$t \ge 0.2$，此时和约为$0.011$。
:::

::: solution exr:qfrm-half-square
在$y = 0$和$x = \pi$上，两项都为零；在$y = x$上，两项相等。每一项都是正弦函数的乘积，且满足$-\Delta = 1 + 4 = 5$。由$\sin 2y = 2 \sin y \cos y$得$u = 2 \sin x \sin y (\cos y - \cos x)$，它在$T$上为正，因为$0 < y < x < \pi$给出$\cos y > \cos x$。因此，$u|_T$是实值连续函数；把$0$扩充后，它属于$H^1$；并且在$T$外满足$0$。所以由@lem:qfrm-lattice的第2部分可知它属于$Q_T$，由@eq:qfrm-dirichlet-domain可知它属于$D(-\Delta_T)$。因此$5$是$-\Delta_T$和$\lambda_1(T) \le 5$的特征值。

设$\sigma(x, y) = (y, x)$。若$\varphi_m \in C_c^\infty(T)$在二次型范数下趋于$v$，则$\varphi_m - \varphi_m \circ \sigma \in C_c^\infty(W)$，其范数是$\varphi_m$范数的$\sqrt 2$倍，因此这些函数在$H^1$中收敛于扩充后的$\tilde v$，且$\tilde v \in Q_W$。现在设$-\Delta_T v = \lambda v$，并设$w \in C_c^\infty(W)$为实数。把$w = w_s + w_a$写成$w_s = \frac12 (w + w \circ \sigma)$与$w_a = \frac12 (w - w \circ \sigma)$之和。由于$\sigma$保持测度与梯度的点积，且$\tilde v \circ \sigma = -\tilde v$，$\nabla w_s \cdot \nabla \tilde v$与$w_s \tilde v$的积分都等于$0$。函数$w_a$在对角线以及$T$的其余边界附近为零，因此由@lem:qfrm-lattice的第2部分可知，$w_a$在$T$上的限制属于$Q_T$。所以
$$ q_W(w, \tilde v) = 2 \int_T \nabla w_a \cdot \nabla v = 2 \lambda \int_T w_a v = \lambda \langle w, \tilde v \rangle . $$
这对复数 $w$ 也成立，且由连续性可知对 $w \in Q_W$ 也成立。@thm:qfrm-representation 的第4部分给出 $-\Delta_W \tilde v = \lambda \tilde v$。由 @ex:qfrm-box 和 $a = \pi$ 可得 $W$ 的特征值为 $j^2 + k^2$。特征值 $2$ 的特征空间由 $\sin x \sin y$ 张成，该空间是对称的，而 $\tilde v$ 是反对称的，且不满足 $0$。所以 $\lambda \ne 2$，从而 $\lambda \ge 5$，且 $\lambda_1(T) = 5$。
:::

::: solution exr:qfrm-friedrichs1934
1. $[u, v]$关于 $v$ 是线性的；由对称性有 $\overline{[v, u]} = \overline{\langle v, S u \rangle} = \langle S u, v \rangle = \langle u, S v \rangle = [u, v]$。又 $[u, u] \ge \lVert u \rVert^2$，所以 $S \ge 1$。这样，该双线性形式就是一个内积。
2. 这一包含映射的范数至多为 $1$，因此它可以延拓为 $J : \mathcal{K} \to \mathcal{H}$，且 $\lVert J \rVert \le 1$。令 $x \in \mathcal{K}$，其中 $J x = 0$；它是 $D(S)$ 中柯西序列 $(u_n)$ 的极限，且有 $u_n \to 0$ 属于 $\mathcal{H}$。则 $[u_n, u_n] \le C$。给定 $\varepsilon > 0$，取 $N$，使得对 $n, m \ge N$ 有 $[u_n - u_m, u_n - u_m] \le \varepsilon^2$。在 $[u_n, u_n] = [u_n, u_n - u_m] + \langle S u_n, u_m \rangle$ 中，由柯西-施瓦茨不等式，第一项至多为 $C^{1/2} \varepsilon$；当 $m \to \infty$ 时，第二项趋于 $0$。因此对 $n \ge N$ 有 $[u_n, u_n] \le C^{1/2} \varepsilon$，且 $x = \lim u_n = 0$。
3. 对 $f \in \mathcal{H}$，$w \mapsto \langle f, J w \rangle$ 是 $\mathcal{K}$ 上的有界线性泛函，其范数至多为 $\lVert f \rVert$。由 @thm:hilb-riesz-frechet 知存在 $G f \in \mathcal{K}$，满足 $[G f, w] = \langle f, J w \rangle$，即 $[w, G f] = \langle J w, f \rangle$。如同 @thm:qfrm-representation 的证明中那样，有 $[G f, G f] = \langle J G f, f \rangle \le \lVert G f \rVert_{\mathcal{K}} \lVert f \rVert$，所以 $JG$ 在 $\mathcal{H}$ 上有界，范数至多为 $1$。由于 $\langle J G g, f \rangle = [G g, G f] = \overline{[G f, G g]} = \langle g, J G f \rangle$，$JG$ 是自伴的。若 $J G f = 0$，则 $G f = 0$，因为由第2部分知 $J$ 是单射，所以对 $w \in D(S)$ 有 $\langle J w, f \rangle = [w, G f] = 0$，且 $f = 0$，这是因为 $D(S)$ 在 $\mathcal{H}$ 中稠密。因此 $JG$ 是单射，其值域是稠密的，因为 $(\operatorname{ran} JG)^\perp = \ker JG = 0$ 对自伴算子 $JG$ 成立。$JG$ 的逆 $A$ 因此是稠密定义的、对称的，且值域为 $\mathcal{H}$，所以由 @prop:sadj-real-point 知它是自伴的。对 $v, w \in D(S)$，有 $[w, v] = \langle w, S v \rangle = [w, G S v]$；又由于 $D(S)$ 在 $\mathcal{K}$ 中稠密，故 $v = G S v$。所以 $v \in D(A)$，且 $A v = S v$。
4. 赋以 $\mathcal{K}$ 的范数的 $J(\mathcal{K})$ 是 $D(S)$ 在形式范数下的完备化；由 @eq:qfrm-closable 之后的构造可知，它是 $Q(\bar q_S)$。所以 $D(A) = \operatorname{ran} JG \subset Q(\bar q_S)$，$A$ 是 $S$ 的自伴扩张，且由 @thm:qfrm-friedrichs 的第4部分知 $A = A_F$。
:::

::: solution exr:qfrm-beurlingdeny1958
1. 设 $p = q + \lambda \lVert \cdot \rVert^2$，它是一个闭形式，对应的算子是 $\lambda + A$。由于 $(\lambda + A) u = \lambda f$，对 $w \in Q(q)$ 有 $p(w, u) = \lambda \langle w, f \rangle$，且
$$ J(w) = p(w) - 2 \lambda \operatorname{Re} \langle f, w \rangle + \lambda \lVert f \rVert^2 = p(w - u) - p(u) + \lambda \lVert f \rVert^2 . $$
由于$p(w - u) \ge \lambda \lVert w - u \rVert^2$，$u$是唯一的极小值点。由于$f$是实数，$J(\bar u) = J(u)$，因此$\bar u = u$和$u$是实数。
2. 由假设有 $q(\min(u, 1)) \le q(u)$。当 $u \le 1$ 时，有 $\min(u, 1) - f = u - f$。当 $u > 1$ 时，有 $|\min(u, 1) - f| = 1 - f < u - f$，因为 $f \le 1$。所以 $\lVert \min(u, 1) - f \rVert \le \lVert u - f \rVert$ 且 $J(\min(u, 1)) \le J(u)$。由唯一性知 $\min(u, 1) = u$，即 $u \le 1$。
3. 由第2部分可知，算子 $T = \frac nt (\frac nt + A)^{-1}$ 把实值函数 $f \le 1$ 映到实值函数 $\le 1$，$T^n = (1 + \frac tn A)^{-n}$ 也是如此。由 @prop:ston-euler，有 $T^n f \to e^{-tA} f$ 属于 $L^2$，故有子列几乎处处收敛，且 $e^{-tA} f \le 1$。若又 $q(|u|) \le q(u)$，则由 @thm:qfrm-beurling-deny 知 $e^{-tA}$ 保持正性，且 $0 \le f \le 1$ 给出 $0 \le e^{-tA} f \le 1$。

对 $q_U$，共轭保持 $C_c^\infty(U)$ 和该形式不变，所以它也保持 $Q_U$ 和 $q_U$ 不变。关于 $|u|$ 的条件见 @lem:qfrm-lattice 的第1部分。对 $\min(u, 1)$，其中 $u$ 是 $Q_U$ 中的实值函数，令 $F_\varepsilon$ 为 $C^1$，满足对 $s \le 1$ 有 $F_\varepsilon(s) = s$，且满足 $0 \le F_\varepsilon' \le 1$ 和 $|F_\varepsilon(s) - \min(s, 1)| \le \varepsilon$。@lem:qfrm-lattice 第2部分中链式法则的证明适用于 $F_\varepsilon$，所以有 $F_\varepsilon(u^+) \in H^1(\mathbb{R}^n)$，其中 $|\nabla F_\varepsilon(u^+)| \le |\nabla u^+|$；又有 $0 \le F_\varepsilon(u^+) \le |u|$，所以由第3部分得 $F_\varepsilon(u^+) \in Q_U$。此外还有 $u^- = \frac12 (|u| - u) \in Q_U$。因此 $F_\varepsilon(u) = F_\varepsilon(u^+) - u^-$ 属于 $Q_U$，且 $\nabla F_\varepsilon(u) = F_\varepsilon'(u) \nabla u$、$q_U(F_\varepsilon(u)) \le q_U(u)$。当 $\varepsilon \to 0$ 时，在 $L^2$ 中有 $F_\varepsilon(u) \to \min(u, 1)$，因为二者之差至多为 $\varepsilon$，并且它在 $u \le 1$ 上为零，而该集合的补集具有有限测度。@prop:qfrm-lower-semicontinuous 给出 $\min(u, 1) \in Q_U$ 和 $q_U(\min(u, 1)) \le q_U(u)$。形式 $q_D$ 对应于 $U = (0, 1)$ 的情形。
:::

::: solution exr:qfrm-lshape-compute
`go test -run TestTable -v`在`examples/N12/forms`中打印出这些数值。对 L 形区域，它们是$9.916549$、$9.728373$、$9.669817$和$9.650416$。$\ell = \frac1{32}$与$\frac1{64}$处的收敛阶分别是$\log_2 (0.188176 / 0.058556) = 1.684$和$\log_2 (0.058556 / 0.019401) = 1.594$，都高于$\frac43$，并且在下降。若$\lambda_\ell = \lambda + c \ell^p$，则$\lambda_{2\ell} - \lambda_\ell = c \ell^p (2^p - 1)$，所以$c \ell^p = (\lambda_{2\ell} - \lambda_\ell)/(2^p - 1)$且$\lambda = \lambda_\ell - (\lambda_{2\ell} - \lambda_\ell)/(2^p - 1)$。在$\ell = \frac1{64}$处，$p = \frac43$给出$9.637651$，误差为$-0.0021$；实测的$p = 1.594$给出$9.640803$，误差为$+0.0011$。它们比$\lambda_{1/64}$本身的精度好约五倍和十倍，后者误差为$0.0107$。这些宽度下还没有达到精确的$p$，所以外推只部分成功。

对于正方形，这些数值是 $20.505545$、$19.929790$、$19.786792$ 和 $19.751101$，对应的速率为 $2.010$ 和 $2.002$。取 $p = 2$、$\lambda \approx 19.751101 - 0.035691/3 = 19.739204$ 时，与 $2\pi^2 = 19.739209$ 相比，误差从 $0.0119$ 降到 $5 \cdot 10^{-6}$。光滑的特征函数使展开式 $\lambda + c \ell^2 + O(\ell^4)$ 很精确，而L形区域的角点破坏了这种精度。
:::

::: solution exr:qfrm-lax-milgram
`IsCoercive.continuousLinearEquivOfBilin` 是映射 $u \mapsto f$，其中 $B u v = \langle f, v \rangle$，它是 $V$ 到自身的连续线性等价；其存在性就是表示定理的有界情形。该问题的解就是把这个等价映射的逆作用于 $f$。对于唯一性，把这一等价作用于 $u$，并与每个 $v$ 作内积比较。

```lean
import Mathlib

open scoped RealInnerProductSpace

variable {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]

/-- Lax-Milgram: a coercive bounded bilinear form has a solution operator. -/
theorem laxMilgram_existsUnique (B : V →L[ℝ] V →L[ℝ] ℝ) (hB : IsCoercive B) (f : V) :
    ∃! u : V, ∀ v : V, B u v = ⟪f, v⟫ := by
  refine ⟨hB.continuousLinearEquivOfBilin.symm f, ?_, ?_⟩
  · intro v
    rw [← hB.continuousLinearEquivOfBilin_apply,
      ContinuousLinearEquiv.apply_symm_apply]
  · intro u hu
    apply hB.continuousLinearEquivOfBilin.injective
    rw [ContinuousLinearEquiv.apply_symm_apply]
    apply ext_inner_right ℝ
    intro v
    rw [hB.continuousLinearEquivOfBilin_apply, hu]
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
