---
title: 答案与解法
---

## 自我检测

::: answer chk:mahl-opening
1. 行列式是$2 \cdot \frac12 - 0 = 1$。由于$(0, 1) = 2(1, \frac12) - (2, 0)$，该点属于格点。数$2$和$-1$没有公因数，所以该向量是本原的。
2. 平均值仅取决于$B$的体积。无论形状如何，体积相同的两个集合具有相同的平均值。
3. 在维度$1$中，仅有协体积为$1$的格点是$\mathbb{Z}$。没有随机选择，一个集合中的非零整数个数并非其长度。
:::

::: answer chk:mahl-lattices
1. 在$\mathbb{Z}$和$\mathbb{R}$中，答案相同：这些群是满足$m \ge 1$的$m\mathbb{Z}$。商群有$m$个元素，长度为$m$。群$\{0\}$在两种情形下余体积都是无穷大。
2. 离散子群是闭的。这里它紧致且离散，所以是有限的。集合$F = G$与每个陪集相交于$|\Gamma|$个点，所以由@lem:mahl-count得$\operatorname{covol}(\Gamma) = 1/|\Gamma|$。
3. 由@eq:mahl-unfold，测度$\lambda$以及余体积都乘以$5$。
:::

::: answer chk:mahl-modular
1. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 和 $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，或它们的相反数。
2. $y > 2$部分的面积是$\int_2^\infty dy/y^2 = \frac12$。份额是$\frac12 \cdot \frac3\pi \approx 0.4775$。
3. 当$|\tau| = 1$时，向量$\tau$和$1$一样短。那么，以$\tau$为第一个向量的基，其形状也可以落在$\mathcal{F}$中。事实上，映射$\tau \mapsto -1/\tau$把这段弧映到自身。
:::

::: answer chk:mahl-siegel
1. 这里$a_1 = 1$，$a_2 = \frac{\sqrt3}{2}$，$n_{12} = \frac12$。所以$a_1/a_2 = \frac{2}{\sqrt3}$，两个条件都取等号。这些条件与余体积无关。
2. 证明用到了：对所有非零$w \in \Lambda$，$|w| \ge |v_1|$都成立。这给出@eq:mahl-projection，从而得到$a_2/a_1$的下界。
3. 数$i(n - i)$分别是$3$、$4$、$3$。这个界是$\frac{1}{36}(\frac{2}{\sqrt3})^{10} = \frac{1}{36}(\frac43)^5 \approx 0.1171$。
:::

::: answer chk:mahl-criterion
1. 当$c > (4/3)^{1/4}$时，由@cor:mahl-systole可得结论。
2. 由@eq:mahl-ell可得$\ell(h\Lambda) \ge \ell(\Lambda)/\max_{h \in C}\lVert h^{-1} \rVert$。另一方面，该集合是$C$在连续映射下的像。所以它是紧的，由判据得到$r$。
3. 当$t \to \infty$时，有$\operatorname{diag}(1/t, 1/t, t^2)\mathbb{Z}^3$。这里$a_1 = a_2 = 1/t$。
:::

::: answer chk:mahl-mean-value
1. 向量$0$属于每个格点。它会给左边加上$f(0)$；而如果在一点上改变$f$，右边不变。
2. 当$n = 1$时，空间$X_1$只是一个点，且$\sum_{m \ne 0} f(m)$不等于$\int f$。证明用到$G$在非零向量上可传递，而$SL(1, \mathbb{R}) = \{1\}$不能传递。
3. $B$中的非零点成对出现，形式为$\pm v$，所以它们的个数是偶数。如果每个格点都有这样一个点，个数至少是$2$，均值就不可能是$1$。
:::

::: answer chk:mahl-cocompact
1. $B(v, e) = 3v_1 - 3v_3$，$Q(e) = 6$。所以$s_e(v) = v - (v_1 - v_3)(3, 0, 1) = (-2v_1 + 3v_3, \, v_2, \, -v_1 + 2v_3)$。
2. 整数组成的收敛序列最终恒定。对$x^2 - \sqrt2y^2$而言，$Q \circ \gamma_k$的系数形如$a + b\sqrt2$，其中$a$、$b$是整数。这些数在$\mathbb{R}$中稠密，所以这一步不成立。
3. 没有新内容：$H = SO(n)$是紧的，$H_{\mathbb{Z}}$是有限的。
:::

::: answer chk:mahl-dani
1. 向量是$(\frac q2 - p, q)$。最短的是$(1, 0)$，所以$\ell(\Lambda_{1/2}) = 1$。当$t$很大时，$g_t\Lambda_{1/2}$的最短向量是$(0, 2)$的像，极限是$2$。
2. 对每个整数$q$，都有$\lVert q(\alpha + 1) \rVert = \lVert q\alpha + q \rVert = \lVert q\alpha \rVert$。
3. 当$t \to -\infty$时，对每个$\alpha$，向量$g_t(1, 0)$的长度为$e^t \to 0$。所以轨道总会进入尖点。
:::

::: answer chk:mahl-computing
1. 取$v = (4, 1)$、$w = (7, 2)$，得到$\frac{30}{17}$，所以$m = 2$，$u = (-1, 0)$。接着$v = (-1, 0)$，$w = (4, 1)$，$m = -4$，$u = (0, 1)$。格点是$\mathbb{Z}^2$。
2. 形状$x + iy$在$\mathcal{F}$中，所以$v$是最短向量，且$|v| = y^{-1/2}$。最大值是$(4/3)^{1/4} \approx 1.0746$，当$y = \frac{\sqrt3}{2}$时取到。
3. 把协体积为$1$的随机格点乘以$\sqrt5$。
:::

## 练习题

::: solution exr:mahl-points
(a) $\tau = i$。(b) 用$(3, 1)$减去$(1, 2)$：基$(1, 2)$、$(2, -1)$正交，且两向量长度均为$\sqrt5$。于是$\tau = i$。(c) 取$v = (1, 1)$与$w = (3, 0) - (1, 1) = (2, -1)$，则$\langle v, w \rangle = 1$、$|v|^2 = 2$，余体积为$3$。故$|\operatorname{Re}\tau| = \frac12$，$\operatorname{Im}\tau = \frac32$。点$\pm\frac12 + \frac32i$构成同一格。(d) $\langle v, w \rangle/|v|^2 = \frac12$，$\operatorname{Im}\tau = 2\sqrt3/4$。这是角点$\frac12 + \frac{\sqrt3}{2}i$，即六角格。
:::

::: solution exr:mahl-reduce
设$v = (8, 3)$和$w = (13, 5)$。则$\frac{119}{73}$给出$m = 2$和$u = (-3, -1)$。接着，$v = (-3, -1)$、$w = (8, 3)$和$-\frac{27}{10}$给出$m = -3$和$u = (-1, 0)$。最后，$v = (-1, 0)$和$w = (-3, -1)$给出$m = 3$和$u = (0, -1)$。因此，该格是$\mathbb{Z}^2$。也可以从行列式$13 \cdot 3 - 5 \cdot 8 = -1$看出这一点。行列式为$\pm 1$的整数矩阵有整数逆矩阵。
:::

::: solution exr:mahl-not-lattice
$\Gamma$的不同元素至少有一个坐标相差$1$，因此$\Gamma$是离散的。在坐标$g = kan$中，右乘编号为$m$的元素会把$x = n_{12}$变为$x + m$，而$k$和$a$不变。因此，集合$F = \{ 0 \le x < 1 \}$与每个陪集$g\Gamma$恰好交于一点。由@lem:mahl-count和@eq:mahl-hyperbolic可知，余体积为$\mu_G(F) = \int_0^\infty dy/y^2 = \infty$。
:::

::: solution exr:mahl-hexagonal
1\. 由@eq:mahl-form-bound取$\ge$，长度为$1$的向量$m + k\tau$满足$m^2 - |mk| + k^2 \le 1$，所以$(m, k)$是$\pm(1, 0)$、$\pm(0, 1)$、$\pm(1, 1)$、$\pm(1, -1)$之一。向量$\pm 1$的长度总是$1$。向量$\pm\tau$在$|\tau| = 1$时长度为1。我们有$|1 \pm \tau|^2 = 1 \pm 2x + |\tau|^2$。这仅在$|\tau| = 1$和$x = \mp\frac12$时为$1$。因此，最短向量在角点有$6$个，在弧上的其他点有$4$个，在其余位置有$2$个。

2．如果$\gamma$固定$\tau$，那么$\gamma$给出的基与$1, \tau$形状相同，余体积也相同。因此，它形如$\zeta, \zeta\tau$，其中$|\zeta| = 1$，且$\zeta\Lambda = \Lambda$。所以$\zeta = \zeta \cdot 1$是最短向量。若最短向量只有两个，则$\zeta = \pm 1$和$\gamma = \pm I$。若有四个，则是$\pm 1, \pm\tau$。当$\zeta = \pm\tau$时，$\tau^2$也是其中之一。现在$\tau \ne \pm 1$，所以$\tau^2 = -1$和$\tau = i$。

3\. 它们是六角格（@cor:mahl-systole），所以最短向量有$6$个。
:::

::: solution exr:mahl-cocompact
函数$1$属于$C_c(G/\Gamma)$。由@lem:lhaa-fiber可知，在$C_c(G)$中存在$u \ge 0$，对所有$g$满足$\sum_\gamma u(g\gamma) = 1$。设$u'$为另一个这样的函数。由于$\nu$是右不变的，
$$ \int u \, d\nu = \int u(g)\sum_\gamma u'(g\gamma) \, d\nu(g) = \sum_\gamma \int u(g\gamma^{-1})u'(g) \, d\nu(g) = \int u' \, d\nu . $$ {#eq:mahl-same-mass}
对于$h \in G$，函数$u'(g) = u(hg)$与$u$有相同的性质。因此$\int u(hg) \, d\nu(g) = \int u \, d\nu > 0$。由@prop:lhaa-modular可知，左平移会把$\nu$乘以$\Delta_G(h)^{\pm 1}$的幂。这个因子必须是$1$，所以$\Delta_G = 1$。由@thm:lhaa-quotient-measure可知，在$G/\Gamma$上存在不变 Radon 测度$\lambda \ne 0$。它是有限的，因为$G/\Gamma$是紧集。
:::

::: solution exr:mahl-finite-index
存在$G$上的连续函数$f > 0$，满足$\int f \, d\mu_G < \infty$，因为$G$是可数多个紧集的并。由@eq:mahl-unfold可知，和$s(g) = \sum_{\gamma \in \Gamma} f(g\gamma)$在$G/\Gamma$上的积分有限，因此它几乎处处有限。令$\varphi = f/s$在定义且$s$有限处成立，其余处令$\varphi = 0$。则$\sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$几乎处处成立，且由@eq:mahl-unfold得$\operatorname{covol}(\Gamma) = \int_G \varphi \, d\mu_G$。

设$\Gamma$是$\Gamma'\delta_1, \dots, \Gamma'\delta_m$的不相交并，且设$\psi(g) = \sum_i \varphi(g\delta_i)$。则对几乎所有的$g$有$\sum_{\gamma' \in \Gamma'}\psi(g\gamma') = \sum_{\gamma \in \Gamma}\varphi(g\gamma) = 1$。因此$\operatorname{covol}(\Gamma') = \int_G \psi \, d\mu_G$。由右不变性可知这是$m\int_G \varphi \, d\mu_G = m\operatorname{covol}(\Gamma)$。
:::

::: solution exr:mahl-unipotent
整数矩阵构成的群$\Gamma$是离散的。设$g \in N$。用$I + mE_{ij}$（$i < j$）右乘，就把$g$的第$i$列乘以$m$加到第$j$列。这使$g_{ij}$改变$m$，而第$j$列中除第$i$行上方的元素外，其余元素不变。对每一列$j = 2, \dots, n$，按此顺序取$i = j - 1, j - 2, \dots, 1$，并选取$m \in \mathbb{Z}$，使新的$g_{ij}$落在$[0, 1)$中。之后的步骤不会改动已完成的元素：同一列中后续步骤只改变更高行中的元素，其他列中的步骤不改变第$j$列。所以每个陪集$g\Gamma$都与紧集相交，该紧集由$N$中对角线上方元素落在$[0, 1]$中的矩阵组成。因此$N/\Gamma$是紧的，由@exr:mahl-cocompact知$\Gamma$是格。
:::

::: solution exr:mahl-short
由@eq:mahl-ell-y可知，条件$\ell < r$就是说$y > r^{-2}$。对于$r \le 1$，我们有$r^{-2} \ge 1$，所以这是$|x| \le \frac12$在$r^{-2}$上方的整个带状区域。其面积为$\int_{r^{-2}}^\infty dy/y^2 = r^2$，所占份额为$\frac3\pi r^2$。

对于$r \ge 1$，直线$y = r^{-2}$与单位圆相交于$x = \pm x_0$，且$x_0 \le \frac12$因为$r^{-2} \ge \frac{\sqrt3}{2}$。对于$|x| \le x_0$，弧在直线之上，所有$y \ge \sqrt{1 - x^2}$都计入。对于$x_0 \le |x| \le \frac12$，所有$y > r^{-2}$都计入。所以面积是
$$ 2\int_0^{x_0} \frac{dx}{\sqrt{1 - x^2}} + 2\big( \tfrac12 - x_0 \big)r^2 = 2\arcsin x_0 + 2r^2\big( \tfrac12 - x_0 \big) , $$ {#eq:mahl-short-area}
再乘因式$\frac3\pi$即得公式。对于$r = 1$，它是$\frac3\pi$；对于$r = (4/3)^{1/4}$，它是$\frac6\pi\arcsin\frac12 = 1$。
:::

::: solution exr:mahl-bounded-basis
设$C$是列向量长度不超过$R$的$g \in SL(n, \mathbb{R})$的集合。它在矩阵空间中闭且有界，因此是紧集。若每个$\Lambda \in M$都有所述的基，则可以改变一个向量的符号，得到具有$g \in C$的$\Lambda = g\mathbb{Z}^n$。因此$M$在$C$的紧像中。

反过来，设$M$的闭包$L$是紧的。$X_n$中开集$\{ g : \lVert g \rVert < R \}$的像是开集，并且覆盖$X_n$。它们随$R$增大，因此其中有一个包含$L$。$g$各列的长度至多为$\lVert g \rVert$。
:::

::: solution exr:mahl-forms
1\. 如@lem:mahl-no-zero所示，只需证明$p \mid x^2 + y^2$蕴含$p \mid x$和$p \mid y$。此时$p^2 \mid pz^2$，所以$p \mid z$，并且可以把解除以$p$。假设$p$不整除$y$。那么$y$在模$p$下可逆，且$s = xy^{-1}$满足模$p$的$s^2 = -1$。因此$s$在模$p$的$p - 1$个非零剩余类构成的群中阶为$4$，且有$4 \mid p - 1$。矛盾。所以$p \mid y$，进而$p \mid x$。

2\. $1^2 + 2^2 = 5 \cdot 1^2$。对$x^2 + y^2 - 7z^2$，第 1 部分说明除$0$外没有整数零点，所以整数点是该形式对应的群中的余紧格。对$x^2 + y^2 - 5z^2$，该定理没有给出结论。由 Godement 判别法，整数点不是余紧的。
:::

::: solution exr:mahl-quadratic
1\. 我们有$\alpha + \alpha' = b/a$和$\alpha\alpha' = c/a$，由此得到乘积。这些根是无理数。因此，整数$m$、$q$满足$m + q\alpha = 0$会推出$q = 0$和$m = 0$，对$\alpha'$也同样成立。

2\. 设$x = m + q\alpha$。则$m + q\alpha' = x - q(\alpha - \alpha') = -(\alpha - \alpha')\big( q - \frac{x}{\alpha - \alpha'} \big)$。取$\beta = -1/(\alpha - \alpha')$，向量$M(m, q)$就是$(x, q + \beta x)$。所以$Q(m, q) = -a(\alpha - \alpha') \cdot X \cdot Y$，其中$(X, Y) = M(m, q)$。矩阵$g_t$保持乘积$XY$，因此$h_t = M^{-1}g_tM$保持$Q$。

3．设$H$是$Q$构成的群。由@thm:mahl-anisotropic可知，轨道$H\mathbb{Z}^2$是紧的，所以它在$M$下的像也是紧的。它包含所有格$Mh_t\mathbb{Z}^2 = g_tM\mathbb{Z}^2 = g_tB\Lambda_\alpha$，其中$B = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}$。现在$g_t\Lambda_\alpha = (g_tB^{-1}g_t^{-1})\,g_tB\Lambda_\alpha$，且对$t \ge 0$，第一个因子$\begin{pmatrix} 1 & 0 \\ -\beta e^{-2t} & 1 \end{pmatrix}$保持在某个紧集中。由@eq:mahl-ell可知，对$t \ge 0$，数$\ell(g_t\Lambda_\alpha)$有正下界。由@thm:mahl-dani可知，数$\alpha$是坏逼近的。
:::

::: solution exr:mahl-sol
矩阵$S$是对称矩阵，行列式为$1$，迹为$3$。其特征值为$\mu = \frac{3 + \sqrt5}{2}$和$\mu^{-1}$，因此可表示为$PSP^{-1} = \operatorname{diag}(\mu, \mu^{-1}) = g_T$，其中$T = \log\mu \approx 0.9624$为实数，$P$为可逆实矩阵。

由于$g_{kT}P = PS^k$，我们有$(Pm, kT)(Pm', k'T) = (P(m + S^km'), (k + k')T)$，这在$\Gamma$中成立，因为$S^k$的元素都是整数。其逆是$(-PS^{-k}m, -kT)$。所以$\Gamma$是一个子群。它是离散的，因为$P\mathbb{Z}^2$在$\mathbb{R}^2$中是离散的，且$T\mathbb{Z}$在$\mathbb{R}$中也是离散的。

设 $(v, t) \in G$。我们从右边乘以 $(0, kT)$，得到 $(v, t')$ 且满足 $t' = t + kT \in [0, T)$。然后我们乘以 $(Pm, 0)$，得到 $(v + g_{t'}Pm, t')$。我们可以选择 $m$，使得第一个分量落在 $g_{t'}P[0, 1]^2$ 中。因此每个陪集都与紧集 $\{ (g_sPx, s) : x \in [0, 1]^2, 0 \le s \le T \}$ 相交。故 $G/\Gamma$ 是紧的，且 $\Gamma$ 是一个晶格，由 @exr:mahl-cocompact 得出。

由此可知，$G$是单模的。在映射$ax + b$构成的群中，每个缩放$x \mapsto ax$在$a \ne 1$时会使正规子群中的长度变大或变小。这里$\det g_s = 1$：一个方向变长，另一个方向按相同因子变短。
:::

::: solution exr:mahl-cusp-measure
由$a_i = a_1/(t_1 \cdots t_{i - 1})$和$\prod_i a_i = 1$得$a_1^n = \prod_{i = 2}^n t_1 \cdots t_{i - 1} = \prod_{i = 1}^{n - 1} t_i^{n - i}$。

*上界。* 由@thm:mahl-siegel的证明可知，每个满足$\ell < r$的格点都有一个位于$\mathfrak{S}$中的基，且满足$a_1 = \ell < r$。因此，通过将@lem:mahl-count应用于$F = \{ g \in \mathfrak{S} : a_1 < r \}$，只需对$\mu_G(F)$进行估计。固定$t_2, \dots, t_{n - 1}$，令$q = \prod_{i \ge 2} t_i^{n - i}$。该条件为$t_1^{n - 1} < r^n/q$，且
$$ \int_{t_1^{n - 1} < r^n/q} t_1^{n - 1} \, \frac{dt_1}{t_1} = \frac{r^n}{(n - 1)q} . $$ {#eq:mahl-cusp-integral}
因子$1/q$将另一个$t_i$的指数从$i(n - i)$变为$(i - 1)(n - i) > 0$。因此，对于$2 \le i \le n - 1$，在$0 < t_i \le \frac{2}{\sqrt3}$上的积分收敛，且$\mu_G(F) \le C'r^n$。

*下界。* 设$F'$为满足$g \in \mathfrak{S}$且$t_1^{n - 1} < r^n$与$\frac12 \le t_i \le 1$的$i \ge 2$的集合。在$F'$上，有$a_1^n \le t_1^{n - 1} < r^n$，因此$\ell < r$。$F'$的测度为$c'r^n$，且具有$c' > 0$。我们证明，$F'$中每个陪集上的元素个数有一个仅依赖于$n$的上界$m$。然后由@lem:mahl-count得$\lambda(\ell < r) \ge c'r^n/m$。

设$v_1, \dots, v_n$是$F'$的一个基。由于$t_1 < 1$，我们有$a_1 < a_2 \le \dots \le a_n$。一个向量$\sum m_jv_j$，其最后一个非零系数为$m_j$，其长度至少为$a_j$。因此$\pm v_1$是唯一的最短向量，且$v_1$在符号上是唯一的。在$v_1^\perp$中，投影$v_2', \dots, v_n'$构成$\Lambda'$的一个基。由同样的论证可知$\ell(\Lambda') = a_2$，且$a_i \le 2^{n}a_2$推出$|v_j'| \le n2^na_2$。以$\frac12a_2$为半径围绕$\Lambda'$上各点的球不重叠。因此，$\Lambda'$在半径为$n2^na_2$的球内的点数有一个仅依赖于$n$的上界。对每个$v_j'$，至多有两个$v_j \in \Lambda$在其上方且满足$|n_{1j}| \le \frac12$。这限制了基的个数。

对于每个$r > 0$，集合$\{ \ell < r \}$都有正测度，因而非空。由@thm:mahl-mahler知，空间$X_n$不是紧的。
:::

::: solution exr:mahl-free
1\. 设$X$和$Y$是平面中的集合$|x| > |y|$和$|x| < |y|$。当$k \ne 0$且$(x, y) \in Y$时，有$|x + 2ky| \ge 2|y| - |x| > |y|$，所以$U^kY \subseteq X$。同理有$L^kX \subseteq Y$。设$w = U^{k_1}L^{k_2}U^{k_3} \cdots U^{k_s}$的指数非零，首尾都是$U$的幂。于是$wY \subseteq X$，所以$w \ne I$。任何其他约化词$\ne 1$，用适当的$U$的幂对它作共轭，都可化为这样的词。所以没有约化词能得到$I$。

2\. 令$S$为上述所描述的矩阵之集。此类矩阵的乘积与逆仍为同类矩阵，故$S$是一个群。它包含$U$和$L$，所以$F \subseteq S$。令$g \in S$的第一列为$(a, c)$，其中$a$为奇数、 $c$为偶数，故$|a| \ne |c|$。若$|a| > |c| > 0$，则某个$U^kg$的第一个元素为$a + 2kc$，且$|a + 2kc| \le |c|$，甚至$< |c|$。若$|c| > |a|$，则某个$L^kg$的第二个元素为$c + 2ka$，其大小小于$|a|$。这些步骤使$|a| + |c|$变小，所以最终$c = 0$。于是$a = \pm 1$，且由模$4$的余数得$a = 1$。因此最后一个矩阵是$U$的幂，且$g \in F$。

3\. 群$F$包含从$SL(2, \mathbb{Z})$到有限群$SL(2, \mathbb{Z}/4)$的同态的核。因此$F$在$SL(2, \mathbb{Z})$中具有有限指数，并且由@thm:mahl-modular和@exr:mahl-finite-index可知它是格。
:::

::: solution exr:mahl-density
设$B$是以$0$为中心、体积为$V < 2\zeta(n)$的球。由@thm:mahl-siegel-formula知，$B$中原始向量的平均个数是$V/\zeta(n) < 2$。连同$v$，$-v$也在$B$中，所以这个个数是偶数，于是有些格在$B$中没有原始向量。那么它在$B$中也没有非零向量，因为每个非零向量都是满足$|w| \le |mw|$的原始向量$w$的倍式$mw$。

所以对每个小于体积为$2\zeta(n)$的球的半径$R_0$的$R$，都有一个满足$\ell \ge R$的格。由@cor:mahl-systole知，函数$\ell$有最大值，且最大值$\ge R_0$。设$\Lambda$是满足$\ell(\Lambda) \ge R_0$的格。以$R_0/2$为半径、围绕其格点的球不重叠。每个体积为$1$的胞腔对应一个球，所以密度等于一个球的体积，即$2\zeta(n)/2^n$。

当$n = 2$时，这是$\frac{\pi^2}{12} \approx 0.8225$。对于六边形格，$\ell^2 = \frac{2}{\sqrt3}$，密度为$\frac\pi4 \cdot \frac{2}{\sqrt3} \approx 0.9069$。
:::

::: solution exr:mahl-matrix
$\Lambda_A$的非零向量是满足$x = Aq + p$的$(x, q)$。数$|x|^m|q|^n$对$g_t(x, q) = (e^{t/m}x, e^{-t/n}q)$保持不变。

设$A$是极坏可逼近的，常数为$c$。若$q \ne 0$，则$g_t(x, q)$的两部分$x'$和$q'$满足$|x'|^m|q'|^n \ge c$，所以较大的那部分至少为$c^{1/(m + n)}$。若$q = 0$，则$x = p$，且$t \ge 0$时$|x'| \ge |p| \ge 1$。因此$\ell(g_t\Lambda_A) \ge \min(1, c^{1/(m + n)})$，由@thm:mahl-mahler知其闭包是紧集。

反过来，设对所有$t \ge 0$，有$\ell(g_t\Lambda_A) \ge r$，其中$0 < r \le 1$。设$q \ne 0$和$x = Aq + p$。选取$t$满足$e^{-t/n}|q| = \frac r2$。这个$t$是正数，因为$|q| \ge 1$。向量$g_t(x, q)$的长度至少为$r$，所以$e^{t/m}|x| \ge \frac{\sqrt3}{2}r \ge \frac r2$。因此$|x|^m|q|^n = (e^{t/m}|x|)^m(e^{-t/n}|q|)^n \ge (\frac r2)^{m + n}$，且$A$是极差可逼近的。
:::

::: solution exr:mahl-law
对`examples/G12/lattices`的测试在一次运行中得出这些份额。精确值为@eq:mahl-short和@eq:mahl-short-long。

| $r$ | $\ell < r$ 的份额 | 精确概率 |
| --- | --- | --- |
| $0.5$ | $0.2412$ | $0.2387$ |
| $1$ | $0.9554$ | $0.9549$ |
| $1.02$ | $0.9792$ | $0.9791$ |
| $1.05$ | $0.9963$ | $0.9963$ |

$r = 0.5$ 的标准误差是$\sqrt{0.2387 \cdot 0.7613/100000} \approx 0.0013$。该处的差约为两个标准误差，其他行的差都小于一个标准误差。
:::

::: solution exr:mahl-lean
一个平方数除以$3$的余数是$0$或$1$，所以`three_dvd`得知$3$同时整除$x$和$y$。那么$3$也整除$z$，且$(x/3, y/3, z/3)$是一个解。此时，证明@lem:mahl-no-zero取最小解。在 Lean 中，对$|z|$的上界$n$作归纳更容易，而`descent`用这种方法证明了$z = 0$。剩下的就是$x^2 + y^2 = 0$。

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.Ring

theorem three_dvd {x y z : ℤ} (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) :
    x % 3 = 0 ∧ y % 3 = 0 := by
  have hx : x % 3 = 0 ∨ x % 3 = 1 ∨ x % 3 = 2 := by omega
  have hy : y % 3 = 0 ∨ y % 3 = 1 ∨ y % 3 = 2 := by omega
  have h' : (x ^ 2 + y ^ 2) % 3 = 0 := by rw [h]; exact Int.mul_emod_right 3 _
  rcases hx with hx | hx | hx <;> rcases hy with hy | hy | hy <;>
    simp [pow_two, Int.add_emod, Int.mul_emod, hx, hy] at h' ⊢

theorem descent (n : ℕ) : ∀ x y z : ℤ, z.natAbs ≤ n → x ^ 2 + y ^ 2 = 3 * z ^ 2 → z = 0 := by
  induction n with
  | zero => intro x y z hz _; omega
  | succ n ih =>
    intro x y z hz h
    obtain ⟨hx, hy⟩ := three_dvd h
    obtain ⟨a, rfl⟩ := Int.dvd_of_emod_eq_zero hx
    obtain ⟨b, rfl⟩ := Int.dvd_of_emod_eq_zero hy
    have hz3 : z % 3 = 0 := by
      have h2 : (z ^ 2) % 3 = 0 := by
        rw [show z ^ 2 = 3 * (a ^ 2 + b ^ 2) by linarith]; exact Int.mul_emod_right 3 _
      have hc : z % 3 = 0 ∨ z % 3 = 1 ∨ z % 3 = 2 := by omega
      rcases hc with hc | hc | hc <;> simp [pow_two, Int.mul_emod, hc] at h2 ⊢
    obtain ⟨c, rfl⟩ := Int.dvd_of_emod_eq_zero hz3
    have hc : c = 0 := ih a b c (by omega) (by linarith)
    omega

example (x y z : ℤ) (h : x ^ 2 + y ^ 2 = 3 * z ^ 2) : x = 0 ∧ y = 0 ∧ z = 0 := by
  obtain rfl := descent z.natAbs x y z le_rfl h
  have hx : x ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  have hy : y ^ 2 = 0 := by linarith [sq_nonneg x, sq_nonneg y]
  exact ⟨pow_eq_zero_iff (two_ne_zero) |>.mp hx, pow_eq_zero_iff (two_ne_zero) |>.mp hy, rfl⟩
```
:::
