---
title: 球面上的均值
---

## 球面上的极大函数

设$S$为$\mathbb{R}^n$中的单位球面，其中$n \ge 2$，并设$f$是$\mathbb{R}^n$上的博雷尔函数。以$x$为球心、半径为$r$的球面上$f$的均值为
$$ A_r f(x) = \frac{1}{\sigma(S)} \int_S f(x - ru) \, d\sigma(u) , \qquad M_S f(x) = \sup_{r > 0} A_r |f|(x) . $$ {#eq:hos-spherical}
函数$M_S f$是$f$的**球面极大函数**。用极坐标，球上的均值等于各球面上均值的平均。因此$Mf \le M_S f$，而关于$M_S$的估计更强。

球面是零测集。因此，对$f \in L^p$而言$M_S f$是否有限，或者它对几乎处处相等的函数是否不变，都不清楚。当$p$较小时，它并不有限。

::: example ex:hos-spherical (均值无穷的函数)
令$f(x) = |x|^{1-n} \big( \log \frac{1}{|x|} \big)^{-1}$对应$0 < |x| < \frac12$，令$f(x) = 0$对应其他$x$。在极坐标中
$$ \int f^p \, dx = \sigma(S) \int_0^{1/2} s^{(n-1)(1-p)} \Big( \log\frac1s \Big)^{-p} \, ds . $$
当$p = \frac{n}{n-1}$时，被积函数为$\frac1s (\log\frac1s)^{-p}$，且积分有限。所以对$1 \le p \le \frac{n}{n-1}$有$f \in L^p$。现设$x \ne 0$。以$x$为球心、半径为$|x|$的球面包含点$0$（@fig:hos-spherical）。它的维数是$n - 1$，所以其中满足$|y| \le \varepsilon$的部分至少贡献
$$ c \int_0^\varepsilon s^{1-n} \Big( \log\frac1s \Big)^{-1} s^{n-2} \, ds = c \int_0^\varepsilon \frac{ds}{s \log\frac1s} = \infty . $$
在$x = 0$处，当$r \to 0$时，均值趋于$\infty$。所以$M_S f = \infty$处处成立。
:::

::: figure fig:hos-spherical {fig=n13-hos-spherical width=0.9}
左：球心$x$取不同值、半径均为$|x|$的圆。它们都经过奇点$0$。右：当$n = 2$时，函数@ex:hos-spherical沿过$0$的直线的取值。
:::

::: theorem thm:hos-spherical (球面极大定理) {lean="none: new; Mathlib has no spherical means"}
设$n \ge 3$和$\frac{n}{n-1} < p < \infty$。存在常数$C = C(n, p)$，使得对每个博雷尔函数$f \in L^p(\mathbb{R}^n)$，函数$M_S f$可测（对勒贝格集而言），且
$$ \lVert M_S f \rVert_p \le C \, \lVert f \rVert_p . $$ {#eq:hos-spherical-bound}
:::

由该例可知，对$p$的条件是最优的。证明把测度$\sigma$按频率切块。频率大小为$2^j$的那一块是厚度为$2^{-j}$的球壳上的高度为$2^j$的函数。所以它的极大函数在$L^1$上有弱估计，常数的阶为$2^j$。在$L^2$上，$\hat\sigma$的衰减给出小常数$2^{-j(n-2)/2}$。我们做插值，再把各块相加。

## 频率片段

取@eq:hlp-cutoff中的$\Phi$和$\psi$，令
$$ \sigma^0 = \sigma * \Phi , \qquad \sigma^j = \sigma * \psi_{2^{-j}} \quad (j \ge 1) , \qquad M_j f = \sup_{r > 0} |f * (\sigma^j)_r| . $$
函数$\sigma^j$是光滑的，其变换在$j = 0$处为$m_0 = \hat\sigma \hat\Phi$，在$j \ge 1$处为$m_j(\xi) = \hat\sigma(\xi) \, \hat\psi(2^{-j}\xi)$。这些函数属于$C_c^\infty(\mathbb{R}^n)$，因此$\sigma^j$是一个施瓦茨函数。

::: lemma lem:hos-pieces (单个块的估计) {lean="none: new; Mathlib has no spherical means"}
存在一个常数 $C = C(n)$，使得对所有 $j \ge 0$
$$ M_j f \le C 2^j \, Mf \quad (f \in L^1_{\mathrm{loc}}) , \qquad \lVert M_j f \rVert_2 \le C 2^{-j(n-2)/2} \, \lVert f \rVert_2 \quad (f \in L^2) . $$
:::

::: proof
*第一个估计。* 我们断言$|\sigma^j(x)| \le C 2^j (1 + |x|)^{-n-1}$。于是@thm:hmx-majorant给出该估计。半径为$s$的球，其$\sigma$测度至多为$C s^{n-1}$：当$s$较小时，由@eq:hos-surface-measure得到；其余情形由$\sigma(S) < \infty$得到。我们用$|\psi(z)| \le C (1 + |z|)^{-n-1}$。对$|x| \le 2$，把$S$分成满足$|x - u| \le 2^{-j}$的部分和当$i \ge 1$时满足$2^{i-1-j} < |x - u| \le 2^{i-j}$的部分：
$$ |\sigma^j(x)| \le \int_S 2^{jn} |\psi(2^j (x - u))| \, d\sigma(u) \le C 2^{jn} \sum_{i \ge 0} 2^{-i(n+1)} \, 2^{(i-j)(n-1)} = C 2^j \sum_{i \ge 0} 2^{-2i} . $$
对于$|x| > 2$，所有$u \in S$都有$|x - u| \ge \frac{|x|}{2}$，因此$|\sigma^j(x)| \le C 2^{jn} (2^j |x|)^{-n-1} \le C |x|^{-n-1}$。对于$j = 0$，该论证与$\Phi$相同。

$f \in C_c(\mathbb{R}^n)$的第二个界。对于$j = 0$，由第一个界可得，因为$M$在$L^2$上有界。设$j \ge 1$和$F_r = f * (\sigma^j)_r$。则$\hat F_r(\xi) = \hat f(\xi) \, m_j(r\xi)$。我们用$r$上的积分$F_r$及其导数来控制$r$上的上确界。设$G_r = r \, \partial_r F_r$。由于$m_j$有紧支集，可对$F_r(x)$的反演公式在积分号下求导。于是$\hat G_r(\xi) = \hat f(\xi) \, \tilde m_j(r\xi)$，其中$\tilde m_j(\xi) = \xi \cdot \nabla m_j(\xi)$。对$r \to 0$，有$F_r(x) \to f(x) \int \sigma^j \, dx = f(x) \, m_j(0) = 0$。因此
$$ |F_r(x)|^2 = \int_0^r \partial_\rho |F_\rho(x)|^2 \, d\rho \le 2 \int_0^\infty |F_\rho(x)| \, |G_\rho(x)| \, \frac{d\rho}{\rho} . $$
右边与$r$无关。我们对$x$积分，并使用柯西-施瓦茨不等式：
$$ \lVert M_j f \rVert_2^2 \le 2 \Big( \int_0^\infty \lVert F_\rho \rVert_2^2 \, \frac{d\rho}{\rho} \Big)^{1/2} \Big( \int_0^\infty \lVert G_\rho \rVert_2^2 \, \frac{d\rho}{\rho} \Big)^{1/2} . $$
由普朗歇尔定理和托内利定理可知，第一个积分是
$$ \int |\hat f(\xi)|^2 \int_0^\infty |m_j(\rho\xi)|^2 \, \frac{d\rho}{\rho} \, d\xi \le \log 4 \cdot \sup |m_j|^2 \cdot \lVert f \rVert_2^2 , $$
因为 $m_j(\rho\xi) \ne 0$ 仅对 $2^{j-1} \le \rho|\xi| \le 2^{j+1}$ 成立。第二个积分的上界与 $\tilde m_j$ 相同。由 @thm:hos-surface-decay 可知，函数 $\hat\sigma$ 和 $\nabla\hat\sigma$ 在 $|\xi| \ge 2^{j-1}$ 上至多为 $C 2^{-j(n-1)/2}$。函数 $\hat\psi(2^{-j}\xi)$ 的梯度至多为 $C 2^{-j}$。因此 $\sup |m_j| \le C 2^{-j(n-1)/2}$ 和 $\sup |\tilde m_j| \le C 2^j \, 2^{-j(n-1)/2}$。综上，$\lVert M_j f \rVert_2^2 \le C 2^{j - j(n-1)} \lVert f \rVert_2^2$。这是第二个上界。

*所有 $f \in L^2$.* 设 $f_k \in C_c(\mathbb{R}^n)$，其中 $f_k \to f$属于 $L^2$。对固定的 $x$和 $r$，有 $f_k * (\sigma^j)_r(x) \to f * (\sigma^j)_r(x)$。因此 $M_j f \le \liminf_k M_j f_k$，且 Fatou 引理给出 $f$的上界。
:::

## 定理的证明

::: proof (@thm:hos-spherical的证明)
$f \in C_c(\mathbb{R}^n)$对$f \ge 0$和$p \le 2$的界。由@eq:hlp-telescope，和$\sigma^0 + \dots + \sigma^J$是$\sigma * \Phi_{2^{-J}}$。因此
$$ \sum_{j=0}^J f * (\sigma^j)_r(x) = \sigma(S) \int A_r f(x - z) \, \Phi_{2^{-J} r}(z) \, dz \to \sigma(S) \, A_r f(x) \qquad (J \to \infty) , $$
因为$A_r f$有界且连续。因此$\sigma(S) \, M_S f \le \sum_{j \ge 0} M_j f$。由@lem:hos-pieces和@thm:ldiff-maximal-inequality，算子$M_j$是弱(1,1)型$(1, 1)$，常数为$C2^j$；在$L^2$上范数为$C2^{-j(n-2)/2}$。对$1 < p < 2$，用@thm:hip-marcinkiewicz（$\frac1p = 1 - \frac\theta2$），于是$1 - \theta = \frac2p - 1$。常数不超过$C2^{j\kappa}$，其中
$$ \kappa = (1 - \theta) - \theta \, \frac{n-2}{2} = \frac2p - 1 - (n - 2) \Big( 1 - \frac1p \Big) = \frac np - (n - 1) . $$ {#eq:hos-exponent}
这在$p > \frac{n}{n-1}$处为负。对于$p = 2$，指数是$-\frac{n-2}{2} < 0$。因此，对$j$的求和在$\frac{n}{n-1} < p \le 2$和$\lVert M_S f \rVert_p \le C \lVert f \rVert_p$处收敛。

$p > 2$的情形相同。均值$A_r$的总权重为$1$。因此由赫尔德不等式得$(A_r f)^{p/2} \le A_r(f^{p/2})$，进而$(M_S f)^{p/2} \le M_S(f^{p/2})$。对$f^{p/2} \in C_c(\mathbb{R}^n)$上的$L^2$的界即为所求。

*下半连续函数。* 设$g \ge 0$为递增函数列$f_k \in C_c(\mathbb{R}^n)$、$f_k \ge 0$的极限。由单调收敛定理，对一切$x$和$r$，$A_r f_k(x)$递增到$A_r g(x)$。因此$M_S g = \sup_k M_S f_k$。每个$M_S f_k$是$x$的连续函数的上确界，故可测。由单调收敛定理得$\lVert M_S g \rVert_p \le C \lVert g \rVert_p$。

*所有 Borel 函数。* 设$f \in L^p$为 Borel 函数，且设$\varepsilon > 0$。写$|f| = \sum_i c_i 1_{E_i}$，其中$c_i > 0$，$E_i$为 Borel 集。因$f \in L^p$，这些集合测度有限。故存在开集$G_i \supseteq E_i$使$c_i |G_i \setminus E_i|^{1/p} \le 2^{-i}\varepsilon$。则$g = \sum_i c_i 1_{G_i}$逐点满足$|f| \le g$，且$\lVert g \rVert_p \le \lVert f \rVert_p + \varepsilon$。每个$1_{G_i}$是$C_c(\mathbb{R}^n)$中递增列的极限，$g$也是。由于$M_S f \le M_S g$，只要$M_S f$可测，最后一步就给出@eq:hos-spherical-bound。

*可测性。* 取$f_k \in C_c(\mathbb{R}^n)$使$\lVert f - f_k \rVert_p \le 2^{-k}$，并令$g_k$为上一步中$|f - f_k|$的控制函数，取$\varepsilon = 2^{-k}$。范数之和$\lVert M_S g_k \rVert_p \le C2^{1-k}$有限。因此对几乎处处的$x$有$M_S g_k(x) \to 0$。对这样的$x$，对$r > 0$一致地有$| A_r |f|(x) - A_r |f_k|(x) | \le M_S g_k(x) \to 0$。于是$r \mapsto A_r |f|(x)$是$(0, \infty)$上连续函数的一致极限，故连续。对几乎处处的$x$，对$r$的上确界等于对有理数$r > 0$的上确界，这是$x$的可测函数。
:::

若$f = 0$几乎处处成立，则定理给出$M_S f = 0$几乎处处成立。因此，对几乎每一个$x$，所有$r > 0$的平均值$A_r f(x)$仅依赖于$f$在$L^p$中的类别。

::: corollary cor:hos-spherical-limit (小半径情形下的球面平均值) {lean="none: new; Mathlib has no spherical means"}
设$n \ge 3$，$\frac{n}{n-1} < p < \infty$，$f \in L^p(\mathbb{R}^n)$。则对几乎处处的$x$，当$r \to 0$时$A_r f(x) \to f(x)$。
:::

::: proof
如同@thm:ldiff-lebesgue-differentiation的证明中一样，把$f$与上一个证明中的连续函数$f_k$比较。由于逐点有$A_r f_k \to f_k$，$\limsup_{r \to 0} |A_r f - f| \le M_S g_k + g_k$。当$k \to \infty$时，它几乎处处趋于$0$，因为$\sum_k \lVert g_k \rVert_p < \infty$也如此。
:::

在平面上，$L^2$对$M_j$的上界不会变小，级数发散。但$M_S$在$L^p(\mathbb{R}^2)$上对所有$p > 2$有界，这是博尔盖恩[@bourgain1986]的一个定理，我们不证明。由@ex:hos-spherical可知，它在$p = 2$上失效。

::: check chk:hos-spherical
1. 设$n = 3$。分别对$p = 2$和$p = \frac32$计算@eq:hos-exponent中的指数$\kappa$。
2. 证明在哪里用到$n \ge 3$？
3. 为何证明不只使用各部分的$L^2$界？
:::
