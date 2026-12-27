---
title: 答案与解法
---

## 自我检测

::: answer chk:hml-opening
1. @eq:hml-chirp中的指数$\frac12 (\frac1p - \frac12)$不能为正。因此对$p \ge 2$成立。
2. 平移$f(x) \mapsto f(x + a)$的范数为$1$，对所有$p$成立。
3. 第二个算子是先作第一个算子，再按$\frac{1}{2\pi}$平移。因此像的范数相等。
:::

::: answer chk:hml-rules
1. $\overline f$的变换是$\overline{\hat f(-\xi)}$。因此$\overline{T_m \overline f}$的符号是$\overline{m(-\xi)}$，其范数等于$m$的范数。反射$\xi \mapsto -\xi$依照规则4保持范数。
2. 是的。$\mathcal{M}_2$由所有有界函数组成，并且$|1/m| \le 1/c$。
3. 仅当$b = 0$时成立，因为$\mathcal{M}_1$中的元素几乎处处等于一个连续函数。
:::

::: answer chk:hml-half-spaces
1. $V(m) = 2 + 3 + 5 = 10$，且两个极限都是$0$。相应的界是$5 N_p$。
2. 映射$\xi \mapsto r\xi + b$把一个区间映到另一个区间，规则4说明范数相等。
3. 三角形是三个半平面的公共部分，所以它的界是$\big( \frac12 (1 + N_p) \big)^3$。补集的符号是$1$减去这个符号，它的界是$1 + \big( \frac12 (1 + N_p) \big)^3$。
:::

::: answer chk:hml-marcinkiewicz
1. 第一个满足，因为$|\xi m'(\xi)| = |\cos(\log |\xi|)| \le 1$。第二个不满足：它在$[2^j, 2^{j+1}]$上的变差约为$\frac2\pi 2^j$。
2. 在@eq:hml-weights中（其中权重$|\delta_{j,i}|$之和至多为$2A$），以及在@lem:hlp-intervals中（其常数与区间个数无关）。
3. 对$a \ge 0$成立。此时$0 \le m \le 1$，且$m$在$0$的两侧单调。对$a < 0$它无界。
:::

::: answer chk:hml-mikhlin
1. $1$，$2$，$2$和$3$。
2. $m = 1 - (1 + |\xi|^2)^{-1}$，所以 $\nabla m = 2\xi (1 + |\xi|^2)^{-2}$ 和 $|\xi| \, |\nabla m| = 2|\xi|^2 (1 + |\xi|^2)^{-2} \le \frac12$。
3. 当$2k = n$时，积分$\int_{|x| > r} |x|^{-2k} dx$发散。因子$(2^j r)^{n/2 - k}$等于$1$，所以按八度求和也发散。
:::

::: answer chk:hml-derivatives
1. 对所有$p$成立。$\delta_0$的变换是$1$，所以由@ex:hml-bessel-kernel得$J_{-2} \delta_0 = G$，并且$G \in L^p$。
2. $\partial_1 u = T_a (u - \Delta u)$，其中$a(\xi) = \frac{2\pi i \xi_1}{1 + 4\pi^2 |\xi|^2}$。作伸缩$\xi \mapsto \frac{\xi}{2\pi}$后变为$i \xi_1 \langle \xi \rangle^{-2}$，阶为$-1$。所以$a \in \mathcal{M}_p$。
3. 命题2和3只对整数$k$有意义。在@eq:hml-split中，函数$\xi_j^k$必须是多项式，$D$也必须是多项式。
:::

::: answer chk:hml-product
1. 由@thm:hml-product知成立，因为所有导数在$\xi_1, \xi_2 \ne 0$处都为$0$。由@thm:hml-mikhlin知不成立，因为$m$在坐标轴上不连续。
2. 不成立，因为$m$在对角线上有跳跃。它是乘子：由规则4，其范数至多为$N_p$，即$\operatorname{sgn}$在直线上的范数。
3. $\lambda = 1$适用于$(1, 0)$。对于$(0, 4)$，我们需要$(4\lambda^2)^2 = 1$，所以$\lambda = \frac12$。
:::

::: answer chk:hml-transference
1. 这个$m$几乎处处等于$0$，因此$T_m = 0$，而$\tilde T_m P = P$。函数$m$在整数处不连续。
2. 不成立。设$p < 2$，并假设范数至多为$C$。对所有符号取$\lVert \sum_k \varepsilon_k c_k e_k \rVert_p^p$的平均。在每个$x$处应用@thm:hlp-khinchin，得到对所有多项式$P$有$A_p \lVert P \rVert_2 \le C \lVert P \rVert_p$，这不成立。对$p > 2$，用对偶性。
3. 设$m(\xi) = 2\xi$在$|\xi| \le \frac12$上，其余处$m(\xi) = \operatorname{sgn} \xi$。则$V(m) = 2$，且$m(-\infty) + m(\infty) = 0$。由@eq:hml-bounded-variation，其界为$N_p$。
:::

::: answer chk:hml-computing
1. 对其他$p$，函数$|P|^p$一般不是三角多项式，它在网格上的平均值不是它的积分。条件$pD < M$表示：除$0$以外，$|P|^p$的频率中没有$M$的倍数。
2. 除去常数因子，这些步骤适用于$T^* T$。商趋向于所有以$c_k \ne 0$开头的$|m(k)|$中的最大值$k$。如果起点在所有$|m(k)|$达到最大值的每个$k$处系数$0$都等于0，则它小于$\sup |m(k)|$。
3. 每一步对$M^n$个点进行四次变换。运算次数最多为$C_n M^n \log M$。
:::

## 解法

::: solution exr:hml-symbols
第一个、第二个和最后一个满足条件。第一个是度为$0$的齐次函数；第二个在@sec:hml-derivatives的意义下阶为$-2$；$\cos(\log|\xi|) = \frac12 (|\xi|^i + |\xi|^{-i})$由@ex:hml-mikhlin涵盖。函数$\sin \xi_1$的导数不递减，且$\operatorname{sgn} \xi_1$不连续。但五个都是乘子：$\sin \xi_1$可写成两个平移的组合，而$\operatorname{sgn} \xi_1$以直线上的范数$N_p$为界。
:::

::: solution exr:hml-translation
所有范数都是$1$。符号是测度$\delta_{-a}$、$\frac12 (\delta_{-a} + \delta_a)$和$\frac{1}{2i} (\delta_{-a} - \delta_a)$的傅里叶变换。每个测度的总变差为$1$，所以由@prop:hml-one，范数至多为$1$。每个符号都满足$\sup |m| = 1$，所以由规则3，范数至少为$1$。
:::

::: solution exr:hml-fejer
对于$S_N$，取$(-N - \frac12, N + \frac12)$的示性函数，得到$1 < p < \infty$（@ex:hml-partial-sums）的界$N_p$。对于$\sigma_N$，系数$\hat f(k)$出现在$|k| \le j \le N - 1$时的$S_j$中。因此它的乘子因子在$|k| < N$时为$1 - \frac{|k|}{N}$，其他情况为$0$，且$m(\xi) = \max \big( 0, 1 - \frac{|\xi|}{N} \big)$连续。该函数是$\frac{\sin^2 \pi N x}{N \pi^2 x^2} \ge 0$的变换。由@ex:hml-positive，对所有$p$其$m(0) = 1$为1。所以对$1 \le p \le \infty$和三角多项式$f$，有$\lVert \sigma_N f \rVert_p \le \lVert f \rVert_p$，常数为$1$；$p = 1$和$p = \infty$也成立。
:::

::: solution exr:hml-resolvent
$I - \Delta$的符号是$1 + 4\pi^2 |\xi|^2$，所以这个符号是$m(\xi) = - \frac{4\pi^2 \xi_1 \xi_2}{1 + 4\pi^2 |\xi|^2}$。我们有$|\xi_1 \xi_2| \le \frac12 |\xi|^2$，当$\xi_1 = \xi_2$且其余坐标都为$0$时取等号。所以$\sup |m| = \frac12$，这就是对$p = 2$的范数。伸缩后$m$变为$-\xi_1 \xi_2 \langle \xi \rangle^{-2}$，阶为$0$，所以它是$1 < p < \infty$的乘子。对$p = 1$和$p = \infty$，它不是。由规则4和5，当$t \to \infty$时$m(t\xi)$的极限$-\xi_1 \xi_2 |\xi|^{-2}$也会属于$\mathcal{M}_1$，而这个极限几乎处处不能等于一个连续函数。
:::

::: solution exr:hml-rules
*规则1.* 设$f \in L^2 \cap L^p$。则$T_{m_2} f \in L^2 \cap L^p$，$T_{m_1} T_{m_2} f$的变换是$m_1 m_2 \hat f$，且$\lVert T_{m_1} T_{m_2} f \rVert_p \le \lVert m_1 \rVert_{\mathcal{M}_p} \lVert m_2 \rVert_{\mathcal{M}_p} \lVert f \rVert_p$。三角不等式显然成立。为完整起见，设$(m_k)$是$\mathcal{M}_p$中的柯西列。由规则3，它也是$L^\infty$中的柯西列，故在其中有极限$m$。对$\varepsilon > 0$和充分大的$k$，对所有$l \ge k$有$\lVert m_l - m_k \rVert_{\mathcal{M}_p} \le \varepsilon$。对$l \to \infty$应用规则5，得到$\lVert m - m_k \rVert_{\mathcal{M}_p} \le \varepsilon$。

*规则2.* 设$g \in L^2 \cap L^{p'}$，并设$h$是一个在有限测度集外为$0$的简单函数。由普朗歇尔定理
$$ \int T_{\overline m} g \; \overline h \, dx = \int \overline m \, \hat g \, \overline{\hat h} \, d\xi = \int g \, \overline{T_m h} \, dx . $$
所以它的绝对值至多为$\lVert g \rVert_{p'} \lVert m \rVert_{\mathcal{M}_p} \lVert h \rVert_p$。由@lem:hip-converse得$\lVert T_{\overline m} g \rVert_{p'} \le \lVert m \rVert_{\mathcal{M}_p} \lVert g \rVert_{p'}$。由@chk:hml-rules的第1部分，$m$和$\overline m$的范数相同。交换$p$和$p'$可得另一个不等式。

*规则4.* 设$Vf(x) = f(L^T x)$。$Vf$的变换是$|\det L|^{-1} \hat f(L^{-1} \xi)$。所以$V^{-1} T_m V$把$\hat f(\xi)$乘以$m(L\xi)$。$|\det L|^{-1/p}$这个因子在$f$与$Vf$的范数之间抵消。同理，$M_{-b} T_m M_b$的符号是$m(\xi + b)$，而$M_b$保持所有范数不变。因子$e^{2\pi i a \cdot \xi}$引入一个平移。现在设$m(\xi) = m_1(\xi_1)$和$f \in \mathcal{S}(\mathbb{R}^n)$。$x_1$中的部分变换表明，对每个$x' \in \mathbb{R}^{n-1}$都有$T_m f(\cdot, x') = T_{m_1} f(\cdot, x')$。对$p < \infty$，我们在$x'$上对$\int |T_{m_1} f(x_1, x')|^p dx_1 \le \lVert m_1 \rVert_{\mathcal{M}_p}^p \int |f(x_1, x')|^p dx_1$积分。对$p = \infty$，我们取上确界。

*规则5.* 由规则3知，$|m_k| \le C$几乎处处成立。设$f \in L^2 \cap L^p$。由控制收敛定理，$m_k \hat f \to m \hat f$在$L^2$中成立，从而$T_{m_k} f \to T_m f$在$L^2$中成立，并且对某个子列几乎处处成立。由法图引理，对$p < \infty$有$\lVert T_m f \rVert_p \le C \lVert f \rVert_p$。对$p = \infty$，该界在几乎每个点处成立。
:::

::: solution exr:hml-between
由规则2，界$\lVert T_m f \rVert_r \le K \lVert f \rVert_r$（其中$K = \lVert m \rVert_{\mathcal{M}_p}$）对$r = p$和$r = p'$在$L^2 \cap L^r$上成立。因此，它对那些在有限测度集外取值为$0$的简单函数成立。由@rem:hip-extension可知，这对@thm:hip-riesz-thorin已经足够，即使$p$或$p'$为$\infty$时也是如此。这些界可推广到$L^2 \cap L^q$，因为简单函数在两种范数下都能逼近。

点$\frac12$位于$\frac1p$与$\frac{1}{p'}$的正中间。因此定理给出$\lVert m \rVert_\infty = \lVert m \rVert_{\mathcal{M}_2} \le K$。当$q = 2$和$q = p$时，命题两边相等。当$q$严格介于$p$与$2$之间时，对给定的$\theta$有$\frac1q = \frac{1 - \theta}{2} + \frac\theta p$。对$L^2$和$L^p$应用同一定理即可得该结论。其右端至多为$K$，而$\lVert m \rVert_\infty \le \lVert m \rVert_{\mathcal{M}_q}$是把$q$换成$p$的第一步。这就是规则3。
:::

::: solution exr:hml-one
*一个测度给出一个乘子。* 设$m = \hat\mu$。对$f \in L^1 \cap L^2$，由富比尼定理，函数$f * \mu(x) = \int f(x - y) \, d\mu(y)$的变换是$\hat f \hat\mu$，所以$T_m f = f * \mu$，且$\lVert f * \mu \rVert_1 \le |\mu|(\mathbb{R}^n) \lVert f \rVert_1$。

*一个乘子给出一个测度。* 设$K = \lVert m \rVert_{\mathcal{M}_1}$和$G_\varepsilon = T_m \varphi_\varepsilon$，所以$\lVert G_\varepsilon \rVert_1 \le K$和$\hat G_\varepsilon = m e^{-\pi \varepsilon^2 |\xi|^2}$。在$C_0(\mathbb{R}^n)$上的泛函$h \mapsto \int G_\varepsilon h \, dx$的范数至多为$K$。该空间是可分的，所以由@prop:wtop-sequential可知，存在$\varepsilon_k \to 0$，使得它们在每个$h$处都收敛到一个范数至多为$K$的泛函$\Lambda$。对实部和虚部分别应用@thm:rmk-dual可知，存在一个复测度$\mu$，满足$\Lambda(h) = \int h \, d\mu$。具有紧支集的连续函数在$L^1(|\mu|)$中稠密，所以$|\mu|(\mathbb{R}^n) = \lVert \Lambda \rVert \le K$。

设 $h \in \mathcal{S}$。由 @thm:ftr-multiplication及控制收敛定理
$$ \int G_{\varepsilon_k} \hat h \, dx = \int m \, e^{-\pi \varepsilon_k^2 |\xi|^2} h \, d\xi \to \int m h \, d\xi , \qquad \int G_{\varepsilon_k} \hat h \, dx \to \int \hat h \, d\mu = \int \hat\mu \, h \, d\xi . $$
于是$m = \hat\mu$几乎处处成立。由第一部分，$K \le |\mu|(\mathbb{R}^n)$，所以两者相等。
:::

::: solution exr:hml-mixed
设$m(\eta) = \frac{\eta_1 \eta_2}{\eta_1^2 + \eta_2^2}$是$\mathbb{R}^2$上的函数。它关于$0$是齐次的，且在$0$之外光滑，所以由@ex:hml-mikhlin得$m \in \mathcal{M}_p(\mathbb{R}^2)$。如同规则4，对其它变量积分可知，$\mathbb{R}^n$上的符号$m(\xi_1, \xi_2)$的范数至多为$C_p = \lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^2)}$。几乎处处
$$ -4\pi^2 \xi_1 \xi_2 \, \hat u = m(\xi_1, \xi_2) \big( -4\pi^2 \xi_1^2 \hat u - 4\pi^2 \xi_2^2 \hat u \big) . $$
所以$\partial_1 \partial_2 u = T_m (\partial_1^2 u + \partial_2^2 u)$，由三角不等式可得结论。
:::

::: solution exr:hml-homogeneous
第一个结论是@ex:hml-mikhlin的第1部分。若$m \in \mathcal{M}_1$，则由@prop:hml-one可知，$m$几乎处处等于一个在$\mathbb{R}^n$上连续的函数$h$。二者在$0$之外都连续，所以在那里相等。对$\xi \ne 0$，当$t \to 0$时有$m(\xi) = m(t\xi) \to h(0)$。所以$m$是常数。
:::

::: solution exr:hml-chirp
假设存在这样的常数$C$。那么$m \in \mathcal{M}_p$，因为施瓦茨函数已经足够。由规则2，我们可以假设$1 \le p < 2$。存在可逆矩阵$L$和数$\sigma_j \in \{1, -1, 0\}$，满足$q(L\xi) = \sum_j \sigma_j \xi_j^2$。因为$q \ne 0$，我们可以取$\sigma_1 \ne 0$。由规则4和@chk:hml-rules的第1部分，我们可以假设$q$具有这种形式，且$\sigma_1 = 1$。

设$f(x) = e^{-\pi a x_1^2} \prod_{j \ge 2} e^{-\pi x_j^2}$。符号是单变量函数的乘积，所以$T_m f$也是乘积。对$j \ge 2$，各因子与$a$无关，且都不为$0$。由@eq:hml-chirp
$$ \frac{\lVert T_m f \rVert_p}{\lVert f \rVert_p} = c_0 \Big( 1 + \frac{a^2}{\pi^2} \Big)^{\frac12 (\frac1p - \frac12)} $$
其中$c_0 > 0$与$a$无关。当$a \to \infty$时，它趋于无穷，这矛盾。
:::

::: solution exr:hml-imaginary
1. 我们用归纳法证明，如@ex:hml-mikhlin所示有$\partial^\beta |\xi|^{is} = |\xi|^{is - 2|\beta|} P_\beta(s, \xi)$。对$\beta = 0$，设$P_0 = 1$。利用$j = |\beta|$，再求一次导数可得
$$ \partial_l \big( |\xi|^{is - 2j} P_\beta \big) = |\xi|^{is - 2(j + 1)} \big( (is - 2j) \, \xi_l P_\beta + |\xi|^2 \partial_l P_\beta \big) . $$
括号关于$j + 1$在$\xi$中是齐次的，其系数关于$s$的次数至多为$j + 1$。因此$|P_\beta| \le C (1 + |s|)^{|\beta|} |\xi|^{|\beta|}$，并且当$A = C(1 + |s|)^k$时@eq:hml-mikhlin成立。由@thm:hml-mikhlin得@eq:hml-imaginary。
2. 由规则2，令$1 < p < 2$；当$p = 2$时范数为$1$。对$1 < r < p$，在$\lVert m \rVert_\infty = 1$的条件下，@exr:hml-between给出界$\big( C_r (1 + |s|)^k \big)^\theta$，其中$\theta = \big( \frac1p - \frac12 \big) \big( \frac1r - \frac12 \big)^{-1}$。对$r \to 1$，有$\theta \to 2 \big( \frac1p - \frac12 \big)$。选取$r$，使$k\theta \le 2k \big( \frac1p - \frac12 \big) + \varepsilon$。
:::

::: solution exr:hml-l1
假设存在这样的$C$，并设$m(\xi) = \xi_1^2 / |\xi|^2$。我们证明$m \in \mathcal{M}_1$。

设$\varphi \in \mathcal{S}$，先假设在$0$附近有$\hat\varphi = 0$。那么$-\hat\varphi / (4\pi^2 |\xi|^2)$是某个$u \in \mathcal{S}$的变换。我们有$\Delta u = \varphi$和$\partial_1^2 u = T_m \varphi$，所以$\lVert T_m \varphi \rVert_1 \le C \lVert \varphi \rVert_1$。对一般的$\varphi \in \mathcal{S}$，令$\hat\chi$是光滑且具有紧支集的函数，并在$0$附近等于$1$。设$\varphi_\delta$的变换为$(1 - \hat\chi(\xi / \delta)) \hat\varphi(\xi)$。那么$\varphi_\delta = \varphi - \varphi * \chi_\delta$，其中$\chi_\delta(x) = \delta^n \chi(\delta x)$。所以$\lVert \varphi_\delta \rVert_1 \le (1 + \lVert \chi \rVert_1) \lVert \varphi \rVert_1$。当$\delta \to 0$时，$T_m \varphi_\delta \to T_m \varphi$在$L^2$中成立，且对某个子列几乎处处成立。由法图引理，$\lVert T_m \varphi \rVert_1 \le C (1 + \lVert \chi \rVert_1) \lVert \varphi \rVert_1$。

所以$m \in \mathcal{M}_1$。由于$m$是$0$次齐次的且不是常数，这与@exr:hml-homogeneous矛盾。
:::

::: solution exr:hml-heat
先设$\kappa = 1$，并设$\xi \in \mathbb{R}^n$和$\tau$分别是$x$和$t$的频率。当$f = \partial_t u - \Delta u$时，算子$f \mapsto \partial_t u$和$f \mapsto \partial_i \partial_j u$的符号是
$$ \frac{2\pi i \tau}{2\pi i \tau + 4\pi^2 |\xi|^2} , \qquad \frac{-4\pi^2 \xi_i \xi_j}{2\pi i \tau + 4\pi^2 |\xi|^2} . $$
设$m$是其中之一。分母仅在$0$处为$0$，所以$m$在$0$之外光滑，且当$\lambda > 0$时$m(\lambda \xi, \lambda^2 \tau) = m(\xi, \tau)$成立。对$\beta \in \{0, 1\}^{n+1}$和$\eta = (\xi, \tau)$，函数$\eta^\beta \partial^\beta m(\eta)$有同样的不变性：$\xi_l$中每求一次导，都会产生一个因子$\lambda^{-1}$，它会被$\xi_l$抵消；对$\tau$也是如此。所以它的值由紧集$|\xi|^4 + \tau^2 = 1$上的值决定，而它在该紧集上连续。@thm:hml-product的最后一个条件成立，且两个算子都有界。

对一般的$\kappa$，设$v(x, t) = u(\sqrt\kappa \, x, t)$。那么$\Delta v = \kappa (\Delta u)(\sqrt\kappa \, x, t)$，对$\partial_i \partial_j$同理。变量替换把所有的范数都乘上同一个因子。所以关于$v$和$\kappa = 1$的结论就是关于$u$和$\kappa$的结论。
:::

::: solution exr:hml-boxes
1. @cor:hml-square-sums的证明仍然有效，只需在方框条件$|\xi_i| < N_i + \frac12$下进行。对三角多项式$P$，当$\min_i N_i$足够大时，有$S_N P = P$。
2. 设$P$有$l$条边。对$R > 0$，集合$RP$是$l$个半平面的交。当$R' > R$接近$R$时，集合$R'P$和$RP$包含$\mathbb{Z}^2$中的相同点，且这些点都不在$R'P$的边界上。所以对$k \in RP$的求和是一个在整数处连续的函数在$R'P$上的取值，它在$L^p$上的范数至多为$\big( \frac12 (1 + N_p) \big)^l$。当$R$足够大时，每个$k \in \mathbb{Z}^2$都在$RP$中，因为$0$是内点。再由三角多项式的稠密性即得结论。
:::

::: solution exr:hml-sharp
1. 由规则2，取$1 \le p \le 2$。设$K_t$为$m_t$的逆变换。在分布意义下，$e^{it|\xi|^2}$的逆变换是一个模为$(\pi / t)^{n/2}$的函数，这由@ex:hml-chirp的高斯公式得出。因此，$K_t$是这个函数、$\check\chi$（即$\chi$的逆变换）与$\lVert K_t \rVert_\infty \le (\pi / t)^{n/2} \lVert \check\chi \rVert_1$的卷积。此外，$\lVert K_t \rVert_2 = \lVert \chi \rVert_2$。由$\int |K_t|^2 \le \lVert K_t \rVert_\infty^{2 - p} \int |K_t|^p$我们得到
$$ \lVert K_t \rVert_p \ge c \, t^{\frac n2 (2 - p) \frac1p} = c \, t^{n (\frac1p - \frac12)} . $$
设 $f \in \mathcal{S}$在 $\chi$的支撑上满足 $\hat f = 1$。则 $T_{m_t} f = K_t$，且 $\lVert f \rVert_p$与 $t$无关。
2. 在$\chi$的支集上，$m_t$的$|\beta|$阶导数至多为$C t^{|\beta|}$。因此，对$|\beta| \le k$而言，@eq:hml-mikhlin以$A = C t^k$成立。假设$c \, t^{n(\frac1p - \frac12)} \le C t^k$对所有$t \ge 1$成立，故$k \ge n \big( \frac1p - \frac12 \big)$对所有$p > 1$成立。当$p \to 1$时，我们得到$k \ge \frac n2$。当$n$为奇数时，满足条件的最小整数是$[\frac n2] + 1$，所以这个数是最优的。当$n$为偶数时，这个数是$\frac n2 = [\frac n2]$，而这个例子无法判定这个阶数是否已经足够。
:::

::: solution exr:hml-subspace
1. 设 $f, g \in \mathcal{S}(\mathbb{R}^n)$，对于$\varepsilon > 0$，设 $F(x, y) = f(x) e^{-\pi \varepsilon |y|^2 / p}$ 和 $G(x, y) = g(x) e^{-\pi \varepsilon |y|^2 / p'}$。如@eq:hml-transfer-integral中那样，取$p p' = p + p'$，
$$ \varepsilon^{\frac l2} \int T_m F \; \overline G \, dx \, dy = \int_{\mathbb{R}^n} \hat f(\xi) \, \overline{\hat g(\xi)} \, \Big( \frac{p + p'}{\varepsilon} \Big)^{\frac l2} \int_{\mathbb{R}^l} m(\xi, \eta) \, e^{-\pi (p + p') |\eta|^2 / \varepsilon} \, d\eta \, d\xi . $$
对几乎所有的$\xi$，内层平均趋于$m(\xi, 0)$，并且它被$\sup |m|$所控制。因此右边趋于$\int m_0 \hat f \, \overline{\hat g} \, d\xi = \int T_{m_0} f \; \overline g \, dx$。由 Hölder 不等式，左边至多为$\lVert m \rVert_{\mathcal{M}_p} \lVert f \rVert_p \lVert g \rVert_{p'}$，因为$\varepsilon^{l/2} \int e^{-\pi \varepsilon |y|^2} dy = 1$。函数 $g$ 在 $L^{p'}$ 中稠密，由此得到结论。
2. $\mathbb{R}^n = \mathbb{R}^2 \times \mathbb{R}^{n-2}$的单位球的指示函数在球面之外是连续的。因此，对一切满足$|\xi| \ne 1$的$\xi \in \mathbb{R}^2$，它在$(\xi, 0)$处连续，且在那里$m_0$是单位圆盘的指示函数。由第 1 部分，该球也不属于$\mathcal{M}_p(\mathbb{R}^n)$。
:::

::: solution exr:hml-compute
该软件包中的函数`Room`对$M$取高于$2pN$的$2$的最小幂次，对$D$取满足$pD < M$的最大整数。这些结果由`Lower`和`Torus`给出。

| $N$ | 正方形，$p = 4$ | $p = 6$ | $p = 8$ | 圆盘，$p = 4$ | $p = 6$ | $p = 8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $2$ | $1.2009$ | $1.3795$ | $1.4714$ | $1.1971$ | $1.3745$ | $1.5111$ |
| $4$ | $1.3062$ | $1.5374$ | $1.8317$ | $1.3336$ | $1.6396$ | $1.9092$ |
| $8$ | $1.3889$ | $1.7306$ | $2.1060$ | $1.4790$ | $1.9568$ | $2.4091$ |

对于正方形，$N_p^2$是全体$N$的上界。当$p = 4$时它为$5.83$，当$p = 8$时它为$\cot^2 \frac{\pi}{16} = 25.27$。由规则 3，第二个数也是对$p = 6$的界。由@prop:hml-lower-bound和规则 4，圆盘的所有结果（除去舍入误差）都是单位圆盘在$\mathcal{M}_p(\mathbb{R}^2)$中范数的下界。因此每列中最大的那个就是最好的下界。由第 12.7 节，对这些$p$，真实范数都是无穷大。
:::

::: solution exr:hml-lean
`fourierMultiplierCLM_apply`把算子写成变换、与符号相乘以及逆变换。在两个乘积之间，变换与逆变换相互抵消，而`smulLeftCLM_smulLeftCLM_apply`把这两个乘积连接起来。这个引理需要缓增增长条件。

```lean
import Mathlib.Analysis.Distribution.FourierMultiplier

open SchwartzMap FourierTransform

variable {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] [FiniteDimensional ℝ E]
  [MeasurableSpace E] [BorelSpace E] {g h : E → ℂ}

/-- The operator of `g` after the operator of `h` has the symbol `g * h`. -/
theorem multiplier_comp (hg : g.HasTemperateGrowth) (hh : h.HasTemperateGrowth) (f : 𝓢(E, ℂ)) :
    fourierMultiplierCLM ℂ g (fourierMultiplierCLM ℂ h f) = fourierMultiplierCLM ℂ (g * h) f := by
  simp only [fourierMultiplierCLM_apply, FourierTransform.fourier_fourierInv_eq]
  rw [smulLeftCLM_smulLeftCLM_apply hg hh]

/-- So two operators of this kind commute. -/
theorem multiplier_comm (hg : g.HasTemperateGrowth) (hh : h.HasTemperateGrowth) (f : 𝓢(E, ℂ)) :
    fourierMultiplierCLM ℂ g (fourierMultiplierCLM ℂ h f) =
      fourierMultiplierCLM ℂ h (fourierMultiplierCLM ℂ g f) := by
  rw [multiplier_comp hg hh, multiplier_comp hh hg, mul_comm]
```
:::
