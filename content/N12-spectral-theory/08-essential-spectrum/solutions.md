---
title: 答案与解法
---

## 自我检测

::: answer chk:essp-opening
1. $\int \operatorname{sech}^2 x \, dx = [\tanh x]_{-\infty}^{\infty} = 2$。令$t = \tanh x$，则$dt = \operatorname{sech}^2 x \, dx$且$\operatorname{sech}^2 = 1 - t^2$，所以$\int \operatorname{sech}^4 x \, dx = \int_{-1}^1 (1 - t^2) \, dt = \frac43$。
2. 乘积$s^2 \cdot st$是奇函数，所以它的积分是$0$。此外，它们是自伴算子$H_V$分别对应不同特征值$-4$和$-1$的特征向量。
:::

::: answer chk:essp-parts
1. 没有变化：$\sigma_d(A_1) = \{ -3, -2 \} \cup \{ -\frac1n : n \ge 2 \}$，且$\sigma_{ess}(A_1) = \{0\}$，因为重数$5$是有限的。
2. 由@thm:spub-compact-resolvent，$\sigma(A) = \{ \lambda_n \}$的特征值具有有限重数且$|\lambda_n| \to \infty$。因此，有界区间中仅包含有限个$\lambda_n$，$\sigma(A)$的每一点都是孤立点，且$\sigma(A) = \sigma_d(A)$。
:::

::: answer chk:essp-weyl-sequences
1. 当$c_n = 0$时，因子$e^{ikx}$在$\bar u_n u_m$中约去，且$\langle u_n, u_m \rangle = (L_n L_m)^{-1/2} \int \varphi(x/L_n) \varphi(x/L_m) \, dx$，它在一般情况下不为$0$，例如$\varphi \ge 0$的情形。所以$(u_n)$不是正交归一的。它是一个奇异的 Weyl 序列：对$\lVert (H_0 - k^2) u_n \rVert$的估计没有用到$c_n$；对$g \in L^1 \cap L^2$，有$|\langle g, u_n \rangle| \le L_n^{-1/2} \lVert \varphi \rVert_\infty \lVert g \rVert_1 \to 0$，所以$u_n \rightharpoonup 0$，因为$u_n$有界且$L^1 \cap L^2$稠密。
2. $\ker(A - \lambda)$中的任意正交归一序列，因为此时$(A - \lambda) x_n = 0$。
:::

::: answer chk:essp-weyl
1. 由@prop:sadj-sum-product的第3部分，得$(A + B)^* = A^* + B^* = A + B$在$D(A)$上成立。若$B$有有限秩，则$B (A - i)^{-1}$也有有限秩，且有限秩的有界算子是紧算子。
2. 当$n \ne 0$时，方程给出$E = r + \frac1r$；当$n = 0$时，方程给出$E = 2r - 2$。所以$r^2 - 2r - 1 = 0$，由$|r| < 1$得$r = 1 - \sqrt2$。于是$E = -2\sqrt2$。
:::

::: answer chk:essp-schrodinger
1. 是的。对$R > 0$，$V \chi_{\{|x| < R\}}$有紧支集，所以属于$L^2$，并且$|V \chi_{\{|x| \ge R\}}| \le (1 + R)^{-1/4}$；当$R$足够大时，该项很小。它不属于$L^2$，因为$4\pi \int_0^\infty (1 + r)^{-1/2} r^2 \, dr = \infty$。
2. $V \in L^2(\mathbb{R})$，所以由@thm:essp-schrodinger得$\sigma_{ess}(H) = [0, \infty)$。由于$V \ge 0$，$H \ge 0$，所以$0$以下没有谱。
:::

::: answer chk:essp-confining
1. $\log(1 + x^2) \ge 0$是连续的且趋近于$\infty$，所以是。$-x^2$没有下界，所以不是。
2. 对$|x| > 1$，切片$\{ y : x^2 y^2 < 1 \}$的长度为$\frac{2}{|x|}$，且$\int_{|x| > 1} \frac{2}{|x|} \, dx = \infty$。支撑位于通道远处的单位向量，其值约为$\int |\partial_y u|^2 \ge \frac{\pi^2 x^2}{4}$，因为通道宽度为$\frac{2}{|x|}$。所以这类向量能量很大，不能构成 Weyl 序列。该定理只给出充分条件。
:::

::: answer chk:essp-fredholm
1. $P$的核是$I - P$的像，像具有无限维，因此$P$不是Fredholm算子。$(P - \frac12)^2 = \frac14$，所以$P - \frac12$可逆，且是一个Fredholm算子，其指标为$0$。
2. $C$是自伴算子，所以是闭算子；由@prop:ubd-closed-graph-norm可知，$D(C)$配有$C$的图范数后是完备的。
:::

::: answer chk:essp-periodic
1. $H(\theta) = c + 2 \cos\theta$取遍$[c - 2, c + 2]$中的所有值。$\Delta(E) = E - c$，而$|E - c| \le 2$给出相同的区间。
2. $a^2 + 2 + 2 \cos\theta$在$\theta = \pi$处最小，在$\theta = 0$处最大。因此$\pm |a|$是$H(\pi)$的特征值，$\pm \sqrt{a^2 + 4}$是$H(0)$的特征值。
:::

::: answer chk:essp-computing
1. 该矩阵属于另一个算子：它在$\pm L$处满足狄利克雷条件，其中$\operatorname{sech} x$不等于$0$，且用差商代替了$-u''$。这些因素导致阶为$e^{-2L}$和$h^2$的误差。
2. 由@thm:essp-floquet-bloch可知，$\{ |\Delta| \le 2 \}$是$p$个带$B_k$的并集，算法返回的每个区间都是相互接触的带的并集。
:::

::: solution exr:essp-projection
$\sigma(P) \subset \{0, 1\}$。若$\operatorname{ran} P \ne 0$，则$1$是特征值，重数为$\dim \operatorname{ran} P$；若$\ker P \ne 0$，则$0$是特征值，重数为$\dim \ker P$。这两点都是孤立的，所以若其特征空间有限维且非零，则属于$\sigma_d$；若其特征空间无限维，则属于$\sigma_{ess}$。

| $\operatorname{ran} P$ | $\ker P$ | $\sigma_d(P)$ | $\sigma_{ess}(P)$ |
| --- | --- | --- | --- |
| 有限 | 有限 | $\sigma(P)$ | $\emptyset$ |
| 无限 | 有限 | $\{0\}$（若$\ker P \ne 0$） | $\{1\}$ |
| 有限 | 无限 | $\{1\}$（若$P \ne 0$） | $\{0\}$ |
| 无限 | 无限 | $\emptyset$ | $\{0, 1\}$ |
:::

::: solution exr:essp-compact
*借助 Weyl 定理。* $T$是紧算子，所以相对于零算子是相对紧的，且$T = 0 + T$是自伴算子。在无限维空间上，$\sigma_{ess}(0) = \{0\}$，所以$\sigma_{ess}(T) = \{0\}$。

*直接证明。* 设$\delta > 0$且$J = \{ t : |t| \ge \delta \}$。若$E(J)$的秩无限，则其像中存在正交归一序列$(x_n)$。于是$x_n \rightharpoonup 0$，所以由@prop:fred-weak-to-norm得$T x_n \to 0$，而$\lVert T x_n \rVert^2 = \int_J t^2 \, d\mu_{x_n} \ge \delta^2$。因此$E(J)$的秩有限。对$\lambda \ne 0$和$\delta = |\lambda|/2$，这表明$E((\lambda - \delta, \lambda + \delta))$的秩有限，所以由@prop:essp-characterization的第 2 部分得$\lambda \notin \sigma_{ess}(T)$。若$0 \notin \sigma_{ess}(T)$，则对某个$\delta$，$E((-\delta, \delta))$的秩有限，于是$\mathcal{H} = \operatorname{ran} E((-\delta, \delta)) \oplus \operatorname{ran} E(J)$将是有限维的。所以$\sigma_{ess}(T) = \{0\}$。
:::

::: solution exr:essp-multiplication
$\lVert x_n \rVert^2 = n \cdot \frac1n = 1$，且$\lVert (M_x - \lambda) x_n \rVert^2 = n \int_{I_n} (x - \lambda)^2 \, dx \le \frac{1}{n^2}$。对$g \in L^2(0, 1)$，由 Cauchy-Schwarz 不等式得$|\langle g, x_n \rangle| \le \lVert \chi_{I_n} g \rVert \to 0$，这一步用了控制收敛定理。所以$(x_n)$是奇异的 Weyl 序列，由@thm:essp-weyl-criterion得$\lambda \in \sigma_{ess}(A)$。由于$\sigma(M_x) = [0, 1]$，$x$的本质值域是$\sigma_{ess}(A) = [0, 1]$。
:::

::: solution exr:essp-free-band
对$p = 1$，$H(\theta) = 2 \cos\theta$的值域填满$[-2, 2]$。判别式为$\operatorname{tr} M_0 = E$，而$|E| \le 2$是同一个集合。对$a = 0$，由@ex:essp-period-two得$[-2, 0] \cup [0, 2]$。
:::

::: solution exr:essp-characterization
设$I_\varepsilon = (\lambda - \varepsilon, \lambda + \varepsilon)$。由@prop:spub-spectrum-support的第 1 部分，不与$\sigma(A)$相交的 Borel 集满足$E = 0$。

*第 1 部分。* 设$\lambda \in \sigma_d(A)$，选取$\varepsilon$，使$I_\varepsilon \cap \sigma(A) = \{\lambda\}$。则$E(I_\varepsilon) = E(\{\lambda\})$；由@prop:spub-spectrum-support的第 2 部分，它是到$\ker(A - \lambda)$上的投影，且秩有限。反之，设$\lambda \in \sigma(A)$，并设$E(I_\varepsilon)$的秩为有限数$m$。若$I_\varepsilon \cap \sigma(A)$有$m + 1$个点，则在$I_\varepsilon$中，围绕这些点的互不相交的开区间对应的正交投影$E(J_k) \le E(I_\varepsilon)$非零，于是秩至少为$m + 1$。所以$I_\varepsilon \cap \sigma(A)$是有限的，且$\lambda$是孤立点。对更小的$\varepsilon'$，若$I_{\varepsilon'} \cap \sigma(A) = \{\lambda\}$，则$E(\{\lambda\}) = E(I_{\varepsilon'}) \ne 0$的秩有限，所以$\lambda$是有限重数的特征值。

*第 2 部分。* 若每个$E(I_\varepsilon)$的秩都无限，则每个$E(I_\varepsilon) \ne 0$，所以$\lambda \in \sigma(A)$，且由第 1 部分得$\lambda \notin \sigma_d(A)$。若$\lambda \in \sigma_{ess}(A)$，则$\lambda \in \sigma(A) \setminus \sigma_d(A)$，所以由第 1 部分，没有$E(I_\varepsilon)$的秩有限。

*第 3 部分。* 设$\lambda_k \to \lambda$满足$\lambda_k \in \sigma_{ess}(A)$，且$\varepsilon > 0$。对$|\lambda_k - \lambda| < \frac\varepsilon2$，$(\lambda_k - \frac\varepsilon2, \lambda_k + \frac\varepsilon2) \subset I_\varepsilon$，所以$E(I_\varepsilon)$的秩无限，由第 2 部分得$\lambda \in \sigma_{ess}(A)$。若$\lambda$是互异点列$\mu_k \in \sigma_d(A)$的极限，则每个$I_\varepsilon$都包含无穷多个$\mu_k$，它们的特征向量彼此正交，且都位于$\operatorname{ran} E(I_\varepsilon)$中。所以$E(I_\varepsilon)$的秩无限，且$\lambda \in \sigma_{ess}(A)$。
:::

::: solution exr:essp-compact-resolvent
若$A$有紧预解式，则@thm:spub-compact-resolvent给出有限重数的特征值，满足$|\lambda_n| \to \infty$，所以$\sigma(A)$的每一点都是孤立的，且$\sigma_{ess}(A) = \emptyset$。反之，设$\sigma_{ess}(A) = \emptyset$。由@prop:essp-characterization的第 2 部分，每个$\lambda \in \mathbb{R}$都有一个包含它的区间$I_\lambda$，使$E(I_\lambda)$的秩有限。其中有限多个覆盖$[-N, N]$，所以$E([-N, N])$的秩有限。于是，如同第 1 部分的证明，$\sigma(A) \cap [-N, N]$是有限个有限重数特征值的集合，而$E([-N, N])$是到这些特征空间上的投影$E(\{\lambda\})$之和。所有特征空间的一组正交归一基构成特征向量的正交归一序列$(e_n)$。它是完备的，因为对每个$x$都有$E([-N, N]) x \to x$。每个$[-N, N]$只包含有限个$\lambda_n$，所以$|\lambda_n| \to \infty$；由@thm:spub-compact-resolvent可知$A$有紧预解式。对于第二个结论，由@thm:essp-weyl的第 2 部分得$\sigma_{ess}(A + B) = \sigma_{ess}(A) = \emptyset$。
:::

::: solution exr:essp-confining
*形式。* 由$|V| \le V + 2c$和$V + c \le |V| + c$，故$Q(q)$是形式$\int (V + c) |u|^2$在$H^1$上的定义域。由@exr:qfrm-multiplication可知，该形式是闭的且非负；$\int |\nabla u|^2$也是闭的且非负。因此由@exr:qfrm-form-sum，它们的和$q + c$是闭的，且$q \ge -c$。

*紧性。* 设$\lVert u \rVert_+^2 = q(u) + (c + 1) \lVert u \rVert^2 = \lVert \nabla u \rVert^2 + \int (V + c + 1) |u|^2$，并设$K$为$Q(q)$在此范数下的单位球。因为$V + c + 1 \ge 1$，$K$在$L^2$中有界。由@eq:essp-tails，尾部一致地小。对于平移，$\lVert \tau_h u - u \rVert \le |h| \lVert \nabla u \rVert \le |h|$，先对$u \in C_c^\infty$成立，再由$H^1$中的稠密性推出。因此，由@thm:lsp-kolmogorov-riesz，$K$在$L^2(\mathbb{R}^n)$中全有界。由@thm:qfrm-representation，$Q(q) = D((H + c + 1)^{1/2})$，且$\lVert (H + c + 1)^{1/2} u \rVert = \lVert u \rVert_+$，所以$(H + c + 1)^{-1/2}$把$L^2$的单位球映入$K$，是一个紧算子。于是$(H + c + 1)^{-1} = (H + c + 1)^{-1/2} (H + c + 1)^{-1/2}$是紧的，因而$H$有紧预解式。

*谱。* 由@thm:spub-compact-resolvent，$\sigma(H)$是一列有限重数的特征值，且$|\lambda_n| \to \infty$。由于$H \ge -c$，由@cor:essp-compact-resolvent得$\lambda_n \to \infty$和$\sigma_{ess}(H) = \emptyset$。
:::

::: solution exr:essp-fredholm
*$\lambda \notin \sigma_{ess}$给出弗雷德霍姆算子。* 若$\lambda \in \rho(A)$，则$A - \lambda$是从$D_A$到$\mathcal{H}$的双射。若$\lambda \in \sigma_d(A)$，按@exr:essp-characterization选取$\varepsilon$，使$E((\lambda - \varepsilon, \lambda + \varepsilon)) = E(\{\lambda\}) = P$。核为$\operatorname{ran} P$，维数有限。令$f(t) = (t - \lambda)^{-1}$取$|t - \lambda| \ge \varepsilon$，否则取$f(t) = 0$。则$|f| \le \frac1\varepsilon$，且$t f(t)$有界。因此当$y \in \operatorname{ran} P^\perp$时，向量$x = f(A) y$属于$D(A)$，且$(A - \lambda) x = E(\{ |t - \lambda| \ge \varepsilon \}) y = (I - P) y = y$。又当$e \in \operatorname{ran} P$时$\langle e, (A - \lambda) x \rangle = \langle (A - \lambda) e, x \rangle = 0$。所以$\operatorname{ran}(A - \lambda) = \operatorname{ran} P^\perp$是闭的，余维数为$\dim \ker(A - \lambda)$，指标为$0$。

*由弗雷德霍姆算子推出$\lambda \notin \sigma_{ess}$。* 设$N = \ker(A - \lambda)$，维数有限，投影为$Q$，并设值域是闭的。把$A - \lambda$限制在$D(A) \cap N^\perp$（$D_A$的闭子空间）上，它到$\operatorname{ran}(A - \lambda)$（一个希尔伯特空间）是有界双射。由@thm:omap-bounded-inverse，对$w \in D(A) \cap N^\perp$有$\lVert w \rVert \le \lVert w \rVert_A \le M \lVert (A - \lambda) w \rVert$。若$\lambda \in \sigma_{ess}(A)$，取奇异魏尔序列$(x_n)$。则$Q x_n \to 0$，因为$Q$是有限秩的，且$x_n \rightharpoonup 0$。于是$w_n = x_n - Q x_n$满足$\lVert w_n \rVert \to 1$和$(A - \lambda) w_n = (A - \lambda) x_n \to 0$，与上述界矛盾。

*指标。* 对实数$\lambda$，由@prop:sadj-kernel-range得$\operatorname{ran}(A - \lambda)^\perp = \ker(A - \lambda)$，且值域是闭的，因此其余维数为$\dim \ker(A - \lambda)$。
:::

::: solution exr:essp-sech-one
由$s' = -st$和$t' = s^2$，得$u' = (s^2 + ikt + k^2) e^{ikx}$和$u'' = (-2s^2 t + 2ik s^2 - k^2 t + ik^3) e^{ikx}$。所以$-u'' - 2s^2 u = (k^2 t - ik^3) e^{ikx} = k^2 u$。

设$a = \frac{d}{dx} + t$，所以$a^* = -\frac{d}{dx} + t$。在$H^2(\mathbb{R})$上，$a^* a = -\frac{d^2}{dx^2} + t^2 - s^2 = H + 1$且$a a^* = -\frac{d^2}{dx^2} + t^2 + s^2 = H_0 + 1$。设$H u = E u$满足$E < 0$。若$a u \ne 0$，则$a a^* (a u) = a (H + 1) u = (E + 1) a u$，所以$H_0 (a u) = E (a u)$。但由$H_0 \ge 0$知这是不可能的。因此$a u = 0$，即$u' = -t u$且$u = C \operatorname{sech} x$，且$E = -1$。

当$x \to \infty$时，$u \approx (1 - ik) e^{ikx}$；当$x \to -\infty$时，$u \approx -(1 + ik) e^{ikx}$。两者都是$e^{ikx}$的倍数，比值$-\frac{1 - ik}{1 + ik}$的模为$1$。从左来的波穿过时相位改变，没有任何部分返回。
:::

::: solution exr:essp-sech-family
利用$t^2 = 1 - s^2$，得$a_n^* a_n = -\frac{d^2}{dx^2} + n^2 t^2 - n s^2 = H_n + n^2$和$a_n a_n^* = -\frac{d^2}{dx^2} + n^2 t^2 + n s^2 = H_{n-1} + n^2$。方程$f' = -n t f$给出$f = C \operatorname{sech}^n x$，而$-f' + n t f = 0$给出$f = C \cosh^n x$，它不在$L^2$中。因此$\ker a_n = \operatorname{span} \{\operatorname{sech}^n\}$且$\ker a_n^* = 0$。

情形$n = 0$即$H_0$，有$\sigma_d = \emptyset$。假设命题对$n - 1$成立。设$H_n u = E u$满足$E < 0$。若$a_n u = 0$，则$u$是$\operatorname{sech}^n$的倍数，且$E = -n^2$。否则$H_{n-1} (a_n u) = a_n (a_n^* a_n - n^2) u = E \, a_n u$，故$E \in \{ -1, \ldots, -(n - 1)^2 \}$。反之，若$H_{n-1} w = -j^2 w$满足$j < n$且$w \ne 0$，则$a_n^* w \ne 0$且$H_n (a_n^* w) = a_n^* (a_n a_n^* - n^2) w = -j^2 a_n^* w$。当$E \ne -n^2$时，$a_n$在$E$的特征子空间上是单射，所以其维数至多为$1$；当$E = -n^2$时，每个特征向量都在$\ker a_n$中，因为$-n^2 \notin \sigma(H_{n-1})$。所以$H_n$的负特征值为$-1, \ldots, -n^2$，且都是单重的。$V = -n(n + 1) \operatorname{sech}^2 x$属于$L^2(\mathbb{R})$，故由@thm:essp-schrodinger得$\sigma_{ess}(H_n) = [0, \infty)$，负谱为$\sigma_d(H_n)$。特征函数为$\operatorname{sech}^n x$、$a_n^* \operatorname{sech}^{n-1} x$、$a_n^* a_{n-1}^* \operatorname{sech}^{n-2} x$，依此类推。
:::

::: solution exr:essp-step
$M_V$有界，所以它的相对界为$0$（@exr:krel-bounded），且$H = H_0 + V$在$H^2(\mathbb{R})$上自伴。由于$\langle u, H u \rangle = \lVert u' \rVert^2 - \int_0^\infty |u|^2 \ge -\lVert u \rVert^2$，$\sigma(H) \subset [-1, \infty)$。对$\lambda = k^2 - 1$，取@ex:essp-cutoff-waves中的$u_n$。它们的支集位于$(0, \infty)$，此处$V = -1$，故$(H - \lambda) u_n = (H_0 - k^2) u_n \to 0$，且$\lambda \in \sigma_{ess}(H)$。所以$\sigma_{ess}(H) = [-1, \infty)$。若$M_V$是相对紧的，由@thm:essp-weyl的第2部分可得$[0, \infty)$。直接验证：$(H_0 - i) u_n \rightharpoonup 0$，但$V (H_0 - i)^{-1} (H_0 - i) u_n = -u_n$的范数为$1$，所以由@prop:fred-weak-to-norm可知$V (H_0 - i)^{-1}$不是紧的。
:::

::: solution exr:essp-jacobi-limit
$(H - H_b) u(n) = (a_n - 1) u(n + 1) + (a_{n-1} - 1) u(n - 1) + (b_n - b) u(n)$。每一项都是一个对角算子$D$乘以一个移位，其中对角元趋于$0$。$D$是其截断到$|n| \le N$上的算子的范数极限，而这些截断的秩有限，所以由@prop:fred-ideal的第1部分，它是紧的。由@prop:fred-ideal的第2部分，$D$乘以移位是紧的，再由第1部分，和$H - H_b$也是紧的。由@thm:essp-weyl的第2部分得$\sigma_{ess}(H) = \sigma_{ess}(H_{free}) + b = [b - 2, b + 2]$，其中@exr:essp-free-band且@thm:essp-floquet-bloch。

在$\ell^2(\mathbb{N})$上（$\mathbb{N} = \{1, 2, \ldots\}$），记作$\ell^2(\mathbb{Z}) = \ell^2(\mathbb{N}) \oplus \ell^2(\mathbb{Z} \setminus \mathbb{N})$。则$H_{free} = H_+ \oplus H_- + F$，其中$F$的秩为$2$，来自$0$与$1$之间的耦合。反射$n \mapsto 1 - n$使$H_-$与$H_+$酉等价，故由@prop:essp-characterization的第2部分得$[-2, 2] = \sigma_{ess}(H_+ \oplus H_+) = \sigma_{ess}(H_+)$。上面的第一部分论证随后对$\ell^2(\mathbb{N})$仍然适用。
:::

::: solution exr:essp-kronig-limit
当$k = m\pi$时，$f(k) = (-1)^m$。设$k = (m - 1)\pi + \delta$满足$0 < \delta < \pi$。则$(-1)^{m-1} f(k) = \cos\delta + \frac{\alpha}{2k} \sin\delta$，而$|f(k)| \le 1$要求$\frac{\alpha}{2k} \le \frac{1 - \cos\delta}{\sin\delta} = \tan\frac\delta2$。由于$k < m\pi$，由此得$\delta \ge 2 \arctan \frac{\alpha}{2m\pi}$，故$k \ge m\pi - \varepsilon_m(\alpha)$，其中$\varepsilon_m(\alpha) = \pi - 2 \arctan \frac{\alpha}{2m\pi} \to 0$。对$E \le 0$，$\Delta(E) = 2 \cosh\kappa + \frac{\alpha}{\kappa} \sinh\kappa > 2$，所以那里没有谱。因此谱位于$\bigcup_m [(m\pi - \varepsilon_m)^2, m^2\pi^2]$。当$\alpha \to \infty$时，$u'$的跃变$\alpha u(n)$迫使有界能量的态满足$u(n) \to 0$。于是单元$(n, n + 1)$解耦为$(0, 1)$上狄利克雷问题的若干副本，其特征值为$m^2\pi^2$，每个的重数都是无穷。
:::

::: solution exr:essp-period-three
令$w = e^{i\theta}$，则
$$ H(\theta) = \begin{pmatrix} v_0 & 1 & \bar w \\ 1 & v_1 & 1 \\ w & 1 & v_2 \end{pmatrix} . $$
在$(H u)(3m)$中，项$u(3m - 1) = u(2 + 3(m - 1))$给出$\sum_m u(2 + 3(m - 1)) e^{-im\theta} = \bar w (U u)_2$；在$(H u)(3m + 2)$中，项$u(3(m + 1))$给出$w (U u)_0$；其余项给出元素$1$和$v_j$。令$e_j = E - v_j$，按第一行展开得
$$ \det (E - H(\theta)) = e_0 (e_1 e_2 - 1) - (e_2 + w) - (\bar w + e_1) = \Delta(E) - 2 \cos\theta , $$
并且 $\operatorname{tr}(M_2 M_1 M_0) = e_0 e_1 e_2 - e_0 - e_1 - e_2 = \Delta(E)$。所以 $E \in \sigma(H(\theta))$ 当且仅当 $\Delta(E) = 2 \cos\theta$。

对每个$y \in [-2, 2]$，$\Delta(E) = y$有三个实根（计重数），它们是厄米矩阵的特征值。若$\Delta'(E_0) = 0$且$|\Delta(E_0)| < 2$，则在$\Delta(E_0)$的某一侧附近，$y$只有一个根，所以$\Delta$在$|\Delta| < 2$上是严格单调的。因此$\{ |\Delta| \le 2 \}$由三个区间组成，在每个区间上$\Delta$的取值范围在$\pm 2$之间。其中两个区间恰好在$\Delta \mp 2$的二重根处相接，即$H(0)$或$H(\pi)$的二重特征值处。

对于$v = (0, 0, c)$，$\Delta(E) = E^3 - c E^2 - 3E + c$。对于$c = 0$，$\Delta - 2 = (E + 1)^2 (E - 2)$和$\Delta + 2 = (E - 1)^2 (E + 2)$，所以能带在$\pm 1$处相切，填满$[-2, 2]$。对于$H(0)$，向量$(1, -1, 0)$的特征值是$-1$；在$(1, 1, 0)/\sqrt2$与$(0, 0, 1)$张成的空间上，矩阵为$\begin{pmatrix} 1 & \sqrt2 \\ \sqrt2 & c \end{pmatrix}$，其特征值为$\frac12 (1 + c \pm \sqrt{(c - 1)^2 + 8})$。其中一个是$-1$当且仅当$(3 + c)^2 = (c - 1)^2 + 8$，即$c = 0$。对于$H(\pi)$，用$\operatorname{diag}(1, 1, -1)$作共轭变换后，非对角元素为$1, -1, 1$；$(1, 1, 0)$有特征值$1$，其余部分为$\begin{pmatrix} -1 & \sqrt2 \\ \sqrt2 & c \end{pmatrix}$，它有特征值$1$当且仅当$(3 - c)^2 = (c + 1)^2 + 8$，即$c = 0$。所以对于$c \ne 0$，$H(0)$和$H(\pi)$的所有特征值都是单重的，三个能带被两个带隙隔开。
:::

::: solution exr:essp-weyl-form
1. 由于$\sigma(A)$是闭集，韦伊集合位于$\sigma(A)$中。$\sigma(A)$中位于其外的点是孤立的，且不是无穷重特征值。$\sigma(A)$中的孤立点$\lambda$是特征值，因为对小的$\varepsilon$有$E(\{\lambda\}) = E((\lambda - \varepsilon, \lambda + \varepsilon)) \ne 0$。因此，位于韦伊集合外的点构成$\sigma_d(A)$，该集合是$\sigma_{ess}(A)$。一个紧自伴$K$关于$A$是相对紧的，而$A + K$是有界且自伴的，因此@thm:essp-weyl得出韦伊的结果。
2. $E(\Omega)$对于$D$是投射到$e_j$的张成空间上的，具有$r_j \in \Omega$，因此$\sigma(D)$是$\{ r_j \}$的闭包，即$[0, 1]$。$[0, 1]$中的每一个点都是其他$r_j$的极限，所以$\sigma_d(D) = \emptyset$且$\sigma_{ess}(D) = [0, 1]$。由@exr:essp-multiplication得$\sigma_{ess}(M_x) = [0, 1]$，而$M_x$没有特征值，因为$(x - \lambda) f = 0$几乎处处迫使$f = 0$。
3. @thm:essp-weyl仅说明本质谱一致，且$\sigma_{ess}(U D U^{-1}) = [0, 1] = \sigma_{ess}(M_x)$。它并未涉及$\sigma_{ess}$内的特征值，且紧扰动可能产生或消除这些特征值。
:::

::: solution exr:essp-kronig-wells
1. 在长度为$\ell = 1 - b$的自由段上，$(u, u')$乘以$\begin{pmatrix} \cos k\ell & \frac{\sin k\ell}{k} \\ -k \sin k\ell & \cos k\ell \end{pmatrix}$，在屏障上则是$\begin{pmatrix} \cosh \kappa b & \frac{\sinh \kappa b}{\kappa} \\ \kappa \sinh \kappa b & \cosh \kappa b \end{pmatrix}$。乘积的迹是$2 \cos k\ell \cosh \kappa b + (\frac\kappa k - \frac k\kappa) \sin k\ell \sinh \kappa b$，此即公式。迹与周期的起始位置无关。
2. 由$V_0 = \alpha/b$、$\kappa b = (\alpha b - k^2 b^2)^{1/2} \to 0$，得$\cosh \kappa b \to 1$和$\frac{\sinh \kappa b}{\kappa} = b (1 + o(1))$。然后$\frac{\kappa^2 - k^2}{k \kappa} \sinh \kappa b = \frac{(\kappa^2 - k^2) b}{k} (1 + o(1)) \to \frac{\alpha}{k}$，并$\Delta(E) \to 2 \cos k + \frac{\alpha}{k} \sin k$。
3. 对于$E = -\kappa^2 < 0$、$u_1 = \cosh \kappa x$和$u_2 = \frac{\sinh \kappa x}{\kappa}$，所以$\Delta = 2 \cosh\kappa + \frac\alpha\kappa \sinh\kappa$。对于$\alpha \ge 0$、$\Delta > 2$。一般地$\Delta - 2 = \frac{\sinh\kappa}{\kappa} (2\kappa \tanh\frac\kappa2 + \alpha)$，且$\kappa \tanh\frac\kappa2$从$0$增加到$\infty$。因此对于$\alpha < 0$，存在唯一的$\kappa_0 > 0$满足$\Delta = 2$，$\Delta > 2$适用于$\kappa > \kappa_0$，谱从$-\kappa_0^2$开始。
:::

::: solution exr:essp-box-sech
取$h = 10^{-3}$时：

| $L$ | $E_0$ | $E_1$ | $E_2$ | $E_3$ |
| --- | --- | --- | --- | --- |
| $5$ | $-3.999999993$ | $-0.998908784$ | $0.19406665$ | $0.72168811$ |
| $10$ | $-4.000000191$ | $-1.000000320$ | $0.03405031$ | $0.13509834$ |
| $20$ | $-4.000000191$ | $-1.000000369$ | $0.00720722$ | $0.02880429$ |
| $40$ | $-4.000000191$ | $-1.000000369$ | $0.00166456$ | $0.00665767$ |

$E_0$与$E_1$在$L \ge 20$时的误差是差商的误差；当$h$减半时，误差缩小到原来的1/$4$。$(\frac{m\pi}{2(L - 3/2)})^2$的预测值：当$m = 1$时为$0.20142$、$0.034151$、$0.0072094$、$0.0016646$；当$0.80568$时为$0.13660$、$0.028837$、$0.0066585$。在$L$较大时，它们接近$m = 2$的$E_2$和$E_3$。

对于$k > 0$，$u_k = (3t^2 - 3ikt - 1 - k^2) e^{ikx}$在$+\infty$附近近似为$(1 - ik)(2 - ik) e^{ikx}$，在$-\infty$附近近似为$(1 + ik)(2 + ik) e^{ikx}$，误差为$O(e^{-2|x|})$。写成$(1 - ik)(2 - ik) = \rho e^{-i\beta}$，其中$\beta = \arctan k + \arctan\frac k2$。实数解为$\operatorname{Re}(e^{i\gamma} u_k)$，在$\pm L$处的Dirichlet条件给出$\cos(kL - \beta + \gamma) = 0 = \cos(-kL + \beta + \gamma)$，所以$2(kL - \beta) = m\pi$。当$k$较小时，$\beta \approx \frac32 k$，所以$k (2L - 3) \approx m\pi$。
:::

::: solution exr:essp-lean-compact
```lean
import Mathlib

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℂ E]

theorem isCompactOperator_of_sub (S T : E →L[ℂ] E) (hS : IsCompactOperator S)
    (hTS : IsCompactOperator (T - S)) : IsCompactOperator T := by
  have h := hS.add hTS
  have e : (⇑S + ⇑(T - S) : E → E) = ⇑T := by
    ext x
    simp
  rwa [e] at h

theorem isCompactOperator_sub_trans (A C D : E →L[ℂ] E)
    (hCA : IsCompactOperator (C - A)) (hDC : IsCompactOperator (D - C)) :
    IsCompactOperator (D - A) := by
  have h := hDC.add hCA
  have e : (⇑(D - C) + ⇑(C - A) : E → E) = ⇑(D - A) := by
    ext x
    simp
  rwa [e] at h
```

`IsCompactOperator`是函数的性质，所以`hS.add hTS`说的是逐点相加得到的$S + (T - S)$，而`simp`表明该函数是$T$。这个关系是自反的，因为$0$是紧算子；它是自伴的，依据是`IsCompactOperator.neg`。第二个定理使它具有传递性。对于有界自伴算子$A$和$C$，如果$C - A$是紧算子，那么@thm:essp-weyl的第2部分给出$\sigma_{ess}(C) = \sigma_{ess}(A)$，所以$\sigma_{ess}$在每个等价类上为常数。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
