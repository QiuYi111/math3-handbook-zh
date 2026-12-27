---
title: 答案与解法
---

## 自我检测

::: answer chk:hht-opening
1. $|x| = |x - 1|$只对$x = \frac12$成立。
2. $f = 0$。由$Hf = f$得到$H^2 f = f$，以及$H^2 f = -f$。
3. 左边有因子$r^{-1 - 1/q}$，右边有因子$r^{-1/p}$。所以$1 + \frac1q = \frac1p \le 1$，因为$p \ge 1$，只有$p = 1$、$q = \infty$可行。积分$\int_{-\infty}^x f$是一个例子。
:::

::: answer chk:hht-riesz
1. 由对偶性，在$p = \frac43$处有$1 + \sqrt2$。取$c = 1 + \sqrt2$得到在$p = 8$处的$c + \sqrt{c^2 + 1} = 5.0273$。
2. 我们除以$\lVert f \rVert_{2p} \lVert Hf \rVert_{2p}$。如果$X = \infty$，$X^2 \le 1 + 2cX$什么也推不出来。
3. $f = -H(Hf)$，所以 $\lVert f \rVert_p \le N_p \lVert Hf \rVert_p$。
:::

::: answer chk:hht-weak
1. 在@eq:hht-cancel中要减去$\frac{1}{x - c_j}$。没有它，$|H b_j|$只按$\frac{1}{|x|}$衰减，这是不可积的。
2. 由下节的定律，或直接求解，得到$\alpha |\{ |H 1_{[0,1]}| > \alpha \}| = \frac{2 \alpha}{\sinh \pi \alpha}$。当$\alpha \to 0$时，它趋于$\frac2\pi$。
3. 它只“看到”$|f|$。均值$m_j$取自$f$本身。
:::

::: answer chk:hht-stein-weiss
1. $\sinh \pi \alpha = 2$，所以 $\alpha = \frac1\pi \log(2 + \sqrt5) = 0.4595$。
2. $\frac{4}{\sinh \pi \alpha}$，因为$1_E + 1_F = 1_{E \cup F}$。
3. $2 \cdot 1_E$不是指示函数。$|2 H 1_E| > \alpha$表示$|H 1_E| > \frac\alpha2$，因此测度是$2|E| / \sinh \frac{\pi \alpha}{2}$。
:::

::: answer chk:hht-truncations
1. 它是$0$，因为集合$\{y \in [0, 1] : |y - \frac12| > \varepsilon\}$关于$\frac12$对称。
2. 对近部分$f_1$，我们只知道$\lVert f_1 \rVert_1 \le 2 \varepsilon Mf(x)$。要对$L^p$给出界，需要$\lVert f_1 \rVert_p$，并给出$(M(|f|^p))^{1/p}$来代替$Mf$。
3. $Hf$在$0$附近不可积，而且每一点都是一个区间的中心，这个区间只包含$0$。所以$M(Hf) = \infty$处处成立，第二种形式没有给出任何信息。由@cor:hht-pointwise的第1部分及其证明，@eq:hht-cotlar的右边几乎处处有限。
:::

::: answer chk:hht-fourier
1. 投影到频率$k \ge 0$：因子对$k > 0$是$1$，对$k < 0$是$0$，对$k = 0$是$1$。它在$L^p(\mathbb{T})$上有界，界由@prop:hht-conjugate给出。
2. 对小的$R$不成立：$\hat f$连续且$\hat f(0) = 1$，所以对小的$R > 0$有$\hat f(R) \ne 0$。若在$[-1, 1]$之外$\hat f = 0$，则对$R \ge 1$有$S_R f = f$，而这是可积的。
3. 是：级数$\sum \frac{1}{k \log^4 k} (1 + \log_2 k)^2$的收敛性类似于$\sum \frac{1}{k \log^2 k}$。
:::

::: answer chk:hht-characterization
1. 只有$aI$，因为$H$与反射反交换。
2. 它不与缩放对易：$f(rx - 1)$和$f(r(x - 1))$不同。
:::

::: answer chk:hht-discrete
1. 对$n \ne 0$有$(H_d a)_n = \frac1n$，且$(H_d a)_0 = 0$。范数的平方是$2 \sum \frac{1}{n^2} = \frac{\pi^2}{3}$，且$\int_0^1 \pi^2 (1 - 2x)^2 \, dx = \frac{\pi^2}{3}$。
2. 不是。$H_d^2$把$f$乘以$-\pi^2 (1 - 2x)^2$，这个因子不是常数。
3. 不是。第1部分中的数列不在$\ell^1$中。
:::

::: answer chk:hht-computing
1. $\frac{2}{\pi L} \int f$项消失。$Hf$则至少以$\frac{1}{x^2}$的速度衰减，边缘处的误差阶为$L^{-2}$。
2. 端点为$p_j$，其$|p_j|$很大。以$p_j$为中心的区间长度量级为$e^{-\pi \alpha}$，而$p_j$附近的数存储时误差约为$10^{-16} |p_j|$。如果误差大于区间长度，这个区间就会丢失。最好用$x - p_j$来计算。
:::

## 练习题

::: solution exr:hht-two-blocks
由线性性质得$H 1_E(x) = \frac1\pi \log \big| \frac{x (x - 2)}{(x - 1)(x - 3)} \big|$。在$x = \frac32$处，该分数为$\frac{(3/2)(-1/2)}{(1/2)(-3/2)} = 1$。所以其值为$0$。
:::

::: solution exr:hht-scaling
$f(rx)$的变换是$\frac1r \hat f(\frac\xi r)$。乘以$-i \operatorname{sgn} \xi = -i \operatorname{sgn} \frac\xi r$就得到$(Hf)(rx)$的变换。$f(-x)$的变换是$\hat f(-\xi)$，且等于$-i \operatorname{sgn} \xi \, \hat f(-\xi) = - \widehat{Hf}(-\xi)$。平移让变换乘以$e^{-2 \pi i h \xi}$，而乘法可以交换。
:::

::: solution exr:hht-even
由@eq:hht-symmetry，$f(-x) = f(x)$给出$Hf(x) = -Hf(-x)$。如果$f$是奇函数，那么$-Hf(x) = H(f(- \, \cdot))(x) = -Hf(-x)$，所以$Hf$是偶函数。
:::

::: solution exr:hht-sine
设 $b = \frac{1}{2 \pi}$。$\cos x$的变换为 $\frac12 (\delta_b + \delta_{-b})$。与 $-i \operatorname{sgn} \xi$相乘得 $\frac{1}{2i} (\delta_b - \delta_{-b})$，即 $\sin x$的变换。因此 $H \cos = \sin$。$\sin x$的变换 $\frac{1}{2i}(\delta_b - \delta_{-b})$变为 $-\frac12 (\delta_b + \delta_{-b})$，所以 $H \sin = -\cos$。这与 @exr:plch-hilbert-cos一致。
:::

::: solution exr:hht-transpose
由@eq:hht-transpose，该恒等式对$f, g \in S(\mathbb{R})$成立。在$L^p$中取$f_n \to f$，在$L^{p'}$中取$g_n \to g$，且$f_n, g_n \in S(\mathbb{R})$。那么由@thm:hht-riesz，在$L^p$中有$H f_n \to Hf$，在$L^{p'}$中有$H g_n \to Hg$。由Hölder不等式，两个积分都收敛。
:::

::: solution exr:hht-mean-zero
假设$I = \int f \ne 0$。取足够大的$R$，使$f_1 = f 1_{[-R, R]}$和$f_2 = f - f_1$满足$\lVert f_2 \rVert_1 \le \eta |I|$，其中$\eta = \frac{1}{400}$。于是$|\int f_1| \ge \frac{399}{400} |I|$。对$T > 2R$和几乎所有满足$T < |x| < 2T$的$x$，@lem:hht-away给出
$$ \Big| H f_1(x) - \frac{1}{\pi x} \int f_1 \Big| \le \frac1\pi \int_{-R}^R |f(y)| \frac{|y|}{|x - y| |x|} \, dy \le \frac{2R}{\pi T^2} \lVert f \rVert_1 . $$
所以对于大的$T$，$|H f_1(x)| \ge \frac{|I|}{4 \pi T}$在那里成立，因为$\frac{399}{800} > \frac14$。由@eq:hht-weak，$|H f_2| > \frac{|I|}{8 \pi T}$所成集合的测度至多为$72 \pi \eta T < T$。集合$T < |x| < 2T$的测度为$2T$。所以$|Hf| \ge \frac{|I|}{8 \pi T}$在测度至少为$T$的部分上成立，并且$|Hf|$在$T < |x| < 2T$上的积分至少为$\frac{|I|}{8 \pi}$。我们对所有大的$k$把$T = 2^k$加起来，得到$\int |Hf| = \infty$，这产生矛盾。
:::

::: solution exr:hht-square
若$\eta$和$\xi - \eta$符号相同$s$，则$\xi$也具有这一符号。左边是$(-is)^2 = -1$，右边是$1 + (-is)(-2is) = -1$。若它们符号不同，左边是$(-i)(i) = 1$，括号内的和是$0$。

由于$f$和$Hf$都在$L^2$中，@prop:plch-product给出了乘积对每个$\xi$的变换。由恒等式，对于$\xi \ne 0$，
$$ \widehat{(Hf)^2}(\xi) = \int m(\eta) m(\xi - \eta) \hat f(\eta) \hat f(\xi - \eta) \, d\eta = \widehat{f^2}(\xi) + 2 m(\xi) \, \widehat{f \, Hf}(\xi) , $$
因为代入$\eta \to \xi - \eta$后，含有$m(\eta)$和含有$m(\xi - \eta)$的两项相等。由$f \, Hf \in L^1 \cap L^2$知，最后一项是$2 H(f \, Hf) \in L^2$的变换。因此，函数$(Hf)^2 - f^2$在$L^1$中与函数$2 H(f \, Hf)$在$L^2$中的变换作为广义函数是相同的，并且几乎处处相等。现在$f^2 \in L^2$，因为$f$有界。所以$(Hf)^2 \in L^2$。
:::

::: solution exr:hht-dual-norm
证明@thm:hht-riesz的第三步在$N_{p'}$为有限时对每一个$p \in (1, \infty)$都成立，并得到$N_p \le N_{p'}$。我们将它应用于$p$和$p'$。由定理的第2部分可知，整个空间上的范数分别为$N_p$和$N_{p'}$。
:::

::: solution exr:hht-l1-divergence
$S_N$在$L^1(\mathbb{T})$上有界，其范数为$\lambda_N$。设$F_n$为费耶核，则$\lVert F_n \rVert_1 = 1$。对于固定的$N$和$n \to \infty$，$F_n$中满足$|k| \le N$的傅里叶系数趋于$1$。所以$S_N F_n$一致趋于狄利克雷核$D_N$，且由@ex:fejr-lebesgue-bounds得$\lambda_N \ge \lVert D_N \rVert_1 \ge \frac{4}{\pi^2} \log(N + 1)$。若$S_N f$对每个$f$都在$L^1$中收敛，则范数$\lambda_N$将被@thm:omap-banach-steinhaus所界住。
:::

::: solution exr:hht-characterization
$T$是乘法。设$f$在施瓦茨空间$\mathcal{S}(\mathbb{R})$中，设$\tau_y g = g(\cdot - y)$，并设$h \in L^2$。映射$u \mapsto \langle Tu, h \rangle$在$L^2$上连续，因此它是与$L^2$中某个函数的内积。由富比尼定理，它可以移到积分$f * g = \int f(y) \, \tau_y g \, dy$的内部，并且
$$ \langle T(f * g), h \rangle = \int f(y) \langle T \tau_y g, h \rangle \, dy = \int f(y) \langle \tau_y (Tg), h \rangle \, dy = \langle f * Tg, h \rangle . $$
所以 $T(f * g) = f * Tg$，经变换 $\hat f \, \widehat{Tg} = m \hat f \hat g$，其中 $\hat g(\xi) = e^{-\pi \xi^2} > 0$。$T$的界给出 $\int (|m|^2 - \lVert T \rVert^2) |\varphi|^2 \hat g^2 \, d\xi \le 0$对所有 $\varphi = \hat f \in \mathcal{S}(\mathbb{R})$成立。我们让 $\varphi$趋于有界区间的指示函数。因此，$(|m|^2 - \lVert T \rVert^2) \hat g^2$在每个有界区间上的积分至多为 $0$，且 $|m| \le \lVert T \rVert$几乎处处成立。函数 $f * g$在 $L^2$中稠密：若 $\int \hat f \hat g \overline{\hat h} = 0$对所有 $f$成立，则 $\hat g \hat h = 0$。因此 $\widehat{Tf} = m \hat f$对所有 $f \in L^2$成立。

*伸缩。*$T(f(r \, \cdot))$和$(Tf)(r \, \cdot)$的变换分别是$m(\xi) \frac1r \hat f(\frac\xi r)$和$\frac1r m(\frac\xi r) \hat f(\frac\xi r)$。因此，对每个$r > 0$，几乎对所有$\xi$都有$m(\xi) = m(\frac\xi r)$。由富比尼定理，存在$\xi_0 > 0$，使得对几乎所有的$r > 0$都有$m(\xi_0) = m(\frac{\xi_0}{r})$。所以$m$在$(0, \infty)$上几乎处处是常数$c_+$，同理在$(-\infty, 0)$上几乎处处是常数$c_-$。取$a = \frac12 (c_+ + c_-)$和$b = \frac i2 (c_+ - c_-)$，得到$m = a - i b \operatorname{sgn} \xi$。这是第一部分。

*反射*。$T$ 与反射反交换，因此 $m(-\xi) = -m(\xi)$。所以 $c_- = -c_+$ 和 $a = 0$。
:::

::: solution exr:hht-growth
由@eq:hmx-power和@thm:hht-stein-weiss，并结合$\frac{1}{\sinh t} = 2 \sum_{j \ge 0} e^{-(2j + 1) t}$适用于$t > 0$，
$$ \lVert H 1_E \rVert_p^p = 2 p |E| \int_0^\infty \frac{\alpha^{p-1}}{\sinh \pi \alpha} \, d\alpha = 4 p |E| \sum_{j \ge 0} \frac{\Gamma(p)}{((2j + 1) \pi)^p} . $$
和至少为$1$，且$\Gamma(p + 1) \ge \int_p^\infty t^p e^{-t} \, dt \ge p^p e^{-p}$。所以$N_p \ge \frac1\pi (4 \Gamma(p + 1))^{1/p} \ge \frac{p}{e \pi}$。对于$p = 2$，和为$\frac{\pi^2}{8}$，结果为$|E|$，这符合预期。对于$p = 4$，和为$\frac{\pi^4}{96}$，且$\frac{4 \cdot 24}{\pi^4} \cdot \frac{\pi^4}{96} = 1$。所以$\lVert H 1_E \rVert_4 = \lVert 1_E \rVert_4$也成立。
:::

::: solution exr:hht-two-intervals
这里$R(x) = \frac{x (x - 2)}{(x - 1)(x - 3)}$，且$k > 1$。$R = k$是$q(x) = (k - 1) x^2 - (4k - 2) x + 3k = 0$。我们得到$q(1) = 1$，$q(2) = -k$，$q(3) = -3$，以及$q(x) \to \infty$。所以根在区间$(1, 2)$内有一个，在区间$(3, \infty)$内有一个：
$$ r_{1,2} = \frac{2k - 1 \mp \sqrt{k^2 - k + 1}}{k - 1} . $$
$R = -k$是$(k + 1) x^2 - (4k + 2) x + 3k = 0$。左边在$x = 0, 1, 2, 3$处依次取值为$3k$，$-1$，$-k$，$3$。所以根在$(0, 1)$和$(2, 3)$中：
$$ s_{1,2} = \frac{2k + 1 \mp \sqrt{k^2 + k + 1}}{k + 1} . $$
四个区间是 $(s_1, 1)$、$(1, r_1)$、$(s_2, 3)$、$(3, r_2)$。（点 $1$ 和 $3$ 的测度为 $0$。）它们的总长度是 $r_1 + r_2 - s_1 - s_2 = \frac{4k - 2}{k - 1} - \frac{4k + 2}{k + 1} = \frac{4k}{k^2 - 1} = \frac{2}{\sinh \pi \alpha}$。集合 $\{ H 1_E < -\alpha \}$ 是关于 $\frac32$ 的镜像。因此测度为 $\frac{4}{\sinh \pi \alpha}$，且 $|E| = 2$。对于 $\alpha = \frac12$，根是 $r = 1.1086, 3.4163$ 和 $s = 0.9019, 2.7539$。
:::

::: solution exr:hht-cotangent
核是奇函数，所以它在$\varepsilon < |y| < \frac12$上的积分是$\int_\varepsilon^{1/2} (f(x - y) - f(x + y)) \cot(\pi y) \, dy$。差至多为$2y \sup |f'|$，且$y \cot \pi y \le \frac1\pi$，所以极限是$(0, \frac12)$上的积分。

对于$f = e_k$与$k \ge 1$而言，结果是$-2i e_k(x) \int_0^{1/2} \sin(2 \pi k y) \cot(\pi y) \, dy$。由于$\sin(2 \pi k y) \cot(\pi y) = 1 + 2 \sum_{j=1}^{k-1} \cos(2 \pi j y) + \cos(2 \pi k y)$，最后一个积分是$\frac12$，因此结果为$-i e_k(x)$。对于$k \le -1$，结果是$i e_k(x)$，而对于$k = 0$，结果是$0$。

对于$f$一般情况下的$\sum |k| |c_k(f)| \le \big( \sum_{k \ne 0} k^{-2} \big)^{1/2} \big( \sum k^4 |c_k(f)|^2 \big)^{1/2} < \infty$，因为$f'' \in L^2$。被积函数中$e_k$项至多为$4 \pi |k| |c_k(f)| \, y \cot \pi y \le 4 |k| |c_k(f)|$。因此我们可以交换求和与积分的顺序，得到$\sum_k (-i \operatorname{sgn} k) c_k(f) e_k(x) = \tilde f(x)$。
:::

::: solution exr:hht-rademacher
$r_j$在$(0, 1)$上正交归一：当$i < j$时，函数$r_i$在$r_j$积分为$0$的那些区间上是常数。因此$\sum a_j r_j$在$L^2(0, 1)$中收敛于某个$f$。设$I$是长度为$2^{-n}$的二进区间。当$j \le n$时，函数$r_j$在$I$内部是常数。当$j > n$时，$r_j$的周期$2^{1-j}$整除$2^{-n}$，所以$\int_I r_j = 0$。因此对$I$内部的$x$，
$$ \sum_{j \le n} a_j r_j(x) = \frac{1}{|I|} \int_I f \, dy . $$
对于几乎每一个$x$，右边趋向于$f(x)$在$n \to \infty$处。事实上，它与$f(x)$的差值最多为$\frac{1}{|I|} \int_{x - |I|}^{x + |I|} |f - f(x)| \, dy$，且在每个勒贝格点（@thm:ldiff-lebesgue-differentiation）处，这个差值趋向于$0$。@thm:hht-rademacher-menshov需要$\sum |a_j|^2 (1 + \log_2 j)^2 < \infty$。对于这个系统，对数是不必要的。
:::

::: solution exr:hht-best-constants
设$1 < p < 2$且$0 < a < \frac1p$。当$\operatorname{Im} z > 0$时，数$\zeta = \frac{z+1}{z-1}$满足$\operatorname{Im} \zeta < 0$，所以$\operatorname{Re}(i \zeta) > 0$且$G$是解析函数。当$|z| \to \infty$时，由$\zeta \to 1$知，$|G(z)| \le \frac{C}{|z|}$对大$|z|$成立。对实$x \ne \pm 1$，$i \zeta$的辐角在$|x| > 1$时为$\frac\pi2$，在$|x| < 1$时为$-\frac\pi2$。所以边界值是$u + iv$，其中
$$ u = \cos \tfrac{\pi a}{2} \, (|\zeta|^a - 1) , \qquad v = \sin \tfrac{\pi a}{2} \, (\pm |\zeta|^a - 1) . $$

*$Hu = v$。* 设$t > 0$，设$G_t(x) = G(x + it) = u_t + i v_t$在$L^2$中，并设$\operatorname{Im} w > 0$。函数$\frac{G(z + it)}{z - \overline w}$在$\operatorname{Im} z \ge 0$上解析，对大$|z|$至多为$C |z|^{-2}$。所以它在$\mathbb{R}$上的积分是$0$。$\frac{1}{x - \overline w}$的变换是$-2 \pi i e^{-2 \pi i \overline w \xi} 1_{(0, \infty)}(\xi)$，由普兰歇尔定理得
$$ \int_0^\infty \hat G_t(-\xi) e^{-2 \pi i \overline w \xi} \, d\xi = 0 \qquad (\operatorname{Im} w > 0) . $$
对于 $w = s + i$，这是可积函数在 $s$ 下的变换，因此 $\hat G_t = 0$ 在 $(-\infty, 0)$ 上成立。由于 $u_t$ 和 $v_t$ 是实数，$\hat u_t = \frac12 \hat G_t$ 和 $\hat v_t = \frac{1}{2i} \hat G_t = -i \hat u_t$ 分别在 $(0, \infty)$ 和 $H u_t = v_t$ 上成立。对于 $0 < t \le 1$，我们有 $|G_t(x)| \le C (1 + |x - 1|^{-a})$ 在 $|x| \le 2$ 上，以及 $|G_t(x)| \le \frac{C}{|x|}$ 在 $|x| > 2$ 上。这个上界位于 $L^p$，因为 $ap < 1$。因此 $u_t \to u$ 和 $v_t \to v$ 在 $L^p$ 上，以及 $Hu = v$。

*比值。*$a \to \frac1p$时，$|\zeta|^a$在$(0, 2)$上的$\Lambda$范数趋于$\infty$。在$(0, 2)$之外，$u$和$v$的范数保持有界；在$(0, 2)$上，数$1$至多将它们改变为$2^{1/p}$。所以
$$ N_p \ge \frac{\lVert v \rVert_p}{\lVert u \rVert_p} \ge \frac{\Lambda \sin \frac{\pi a}{2} - C}{\Lambda \cos \frac{\pi a}{2} + C} \longrightarrow \tan \frac{\pi}{2p} . $$
对于$p > 2$我们有$N_p = N_{p'} \ge \tan \frac{\pi}{2p'} = \cot \frac{\pi}{2p}$，因为$\frac{1}{p'} = 1 - \frac1p$。
:::

::: solution exr:hht-kolmogorov-proof
对于$z = x + it$，我们有$F = P_t * f + i Q_t * f$，其中包含$P_t(x) = \frac{1}{\pi} \frac{t}{x^2 + t^2}$和$Q_t(x) = \frac1\pi \frac{x}{x^2 + t^2}$。所以$\operatorname{Re} F \ge 0$。令$D = |F + \alpha|^2 = |F|^2 + 2 \alpha \operatorname{Re} F + \alpha^2$。则$\operatorname{Re} \Phi = 1 - \frac{\alpha (\operatorname{Re} F + \alpha)}{D}$。由于$D \ge \alpha (\operatorname{Re} F + \alpha)$，故$\operatorname{Re} \Phi \ge 0$。若$|F| \ge \alpha$，则$D \ge 2 \alpha (\operatorname{Re} F + \alpha)$，且$\operatorname{Re} \Phi \ge \frac12$。

*积分。* 设$I = \lVert f \rVert_1$。因为$f$有紧支集，$F(z) = \frac{i I}{\pi z} + O(|z|^{-2})$，所以$|z| \to \infty$时$\Phi(z) = \frac{i I}{\pi \alpha z} + O(|z|^{-2})$。由柯西定理，$\Phi$从$-\rho + it$到$\rho + it$的积分是沿该线段的上半圆积分的相反数。对$\rho \to \infty$，它趋于$- \frac{i I}{\pi \alpha} \cdot i \pi = \frac I\alpha$。所以$\int \operatorname{Re} \Phi(x + it) \, dx = \frac I\alpha$，且
$$ |\{ x : |F(x + it)| \ge \alpha \}| \le \frac{2I}{\alpha} . $$

*极限*。函数$P_t * f$和$Q_t * f$的变换分别为$e^{-2 \pi t |\xi|} \hat f$和$-i \operatorname{sgn} \xi \, e^{-2 \pi t |\xi|} \hat f$。因此，在$t \to 0$时，$F(\cdot + it) \to f + i Hf$在$L^2$中成立；并且对一个序列$t_n \to 0$，几乎处处成立。若$|Hf(x)| > \alpha$，则当$n$充分大时，有$|F(x + i t_n)| > \alpha$。Fatou引理给出$|\{ |Hf| > \alpha \}| \le \frac2\alpha \lVert f \rVert_1$。

*实数 $f$.* 设 $f^+$ 和 $f^-$ 分别为正部和负部，其范数为 $\beta, \gamma > 0$。若 $|Hf| > \alpha$，则 $|H f^+| > \frac{\beta \alpha}{\beta + \gamma}$ 或 $|H f^-| > \frac{\gamma \alpha}{\beta + \gamma}$。每个集合的测度至多为 $\frac{2 (\beta + \gamma)}{\alpha}$。因此常数为 $4$。
:::

::: solution exr:hht-compute
```go file=examples/N13/hilbert/hilbert.go region=maximal
s, p, top := complex128(0), complex128(1), 0.0
for _, v := range c {
    p *= z
    s += v * p
    top = math.Max(top, cmplx.Abs(s))
}
```

代码对网格中的每一个点$e^{2 \pi i x}$运行一次，该网格共有$4n$个点，且`top`在此点处取最大值。$f$的范数为$1$。对$10$种选择求平均值为

| $n$ | 最大值的范数 | 上界 $\log_2 n + 1$ |
|---|---|---|
| $16$ | $1.17$ | $5$ |
| $64$ | $1.20$ | $7$ |
| $256$ | $1.22$ | $9$ |

范数保持在$1.2$附近，远低于上界。这与Hunt关于$p = 2$的定理一致。该定理给出了$\mathcal{C}$的一个上界，且与$n$无关。如果所有$a_k$都相等，那么对这些$n$中的每一个，范数都介于$1.08$和$1.09$之间。
:::

::: solution exr:hht-lean
```lean
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

example (x y z : ℝ) (h1 : x ≠ y) (h2 : y ≠ z) (h3 : z ≠ x) :
    1 / ((x - y) * (y - z)) + 1 / ((y - z) * (z - x)) + 1 / ((z - x) * (x - y)) = 0 := by
  have a := sub_ne_zero.mpr h1
  have b := sub_ne_zero.mpr h2
  have c := sub_ne_zero.mpr h3
  field_simp
  ring
```

这个恒等式说明了$\frac{1}{(x - y)(x - z)} = \frac{1}{(x - y)(y - z)} + \frac{1}{(x - z)(z - y)}$。我们乘以$\frac{1}{\pi^2} f(y) f(z)$，并在$y$和$z$上积分，不考虑收敛性。左边得到$(Hf(x))^2$。右边的每一项给出$H(f \, Hf)(x)$。项$f^2$在此形式中不可见，因为它来自靠近$y = z = x$的点。因此，该恒等式解释了引理，但并未证明它。

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
