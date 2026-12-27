---
title: 答案与解法
---

## 自我检测

::: answer chk:fejr-examples
1. 对奇数$k$，$\sin \frac{k\pi}{2} = (-1)^{(k-1)/2}$，所以$S_N w(\frac{\pi}{2}) = \frac{4}{\pi} (1 - \frac13 + \frac15 - \dots)$，它是莱布尼茨级数的一个部分和。该规则预测$w(\frac{\pi}{2}) = 1$，所以级数应等于$\frac{\pi}{4}$。
2. 对偶数$k$，$\sin \frac{k\pi}{2}$等于$0$，所以又是$S_N v(\frac{\pi}{2}) = 2 (1 - \frac13 + \frac15 - \dots)$，现在预测的和为$\frac{\pi}{2}$。
3. 在$\pi$附近，$w$从$1$变为$-1$，而$v$从$\pi$变为$-\pi$。因此，$f$从$1 + \pi$变为$-1 - \pi$，两边的平均值是$0$。
:::

::: answer chk:fejr-dirichlet
1. $1 + 2 \cos t = 0$给出$t = \pm \frac{2\pi}{3}$。闭式在$\frac{3t}{2}$是$\pi$的非零倍数的地方为零，即在$t = \frac{2\pi j}{3}$，且在$[-\pi, \pi]$中仅剩下$j = \pm 1$。
2. $D_N * f(\theta) = \frac{1}{2\pi} \int D_N(t) e^{ik(\theta - t)} \, dt = e^{ik\theta} \sum_{|n| \le N} \frac{1}{2\pi} \int e^{i(n - k)t} \, dt$的$e^{i(n-k)t}$的均值为$1$，当$n = k$时；否则为$0$。
3. $L_N = \frac{1}{2\pi} \int |D_N| \ge \big| \frac{1}{2\pi} \int D_N \big| = 1$.
:::

::: answer chk:fejr-pointwise
1. $0$. 由@prop:fejr-localization可知，$S_N f(0)$与$S_N 0(0) = 0$具有相同的极限行为。
2. 该假设使$G = \varphi \cot \frac{t}{2}$可积。含有$\cos Nt$的项只需$\varphi$可积，而这一点成立，因为$f$可积。
3. 在$0$处，单侧极限是$1$和$0$，所以极限是$\frac12$。在$\frac{\pi}{2}$处，函数连续，极限是$1$。在$\pi$处，左极限是$1$，右极限是$f(-\pi+) = 0$，所以极限是$\frac12$。
:::

::: answer chk:fejr-good-kernels
1. $K_n \ge 0$和$\frac{1}{2\pi} (n + 1) \frac{2\pi}{n + 1} = 1$，因此性质1和性质2在$A = 1$下成立。对于给定的$\delta$，在$\delta \le |t| \le \pi$上关于$\frac{2\pi}{n + 1} < \delta$有$K_n = 0$。卷积$K_n * f(\theta)$是$f$在$[\theta - \frac{2\pi}{n+1}, \theta]$上的平均值，通常不是一个三角多项式。
2. 如果$K_n \ge 0$，则$|K_n| = K_n$成立，且$|K_n|$的平均值为$1$。
3. 性质3. 函数$|1 + 2 \cos nt|$在$\delta \le |t| \le \pi$上的积分不趋于$0$：当$u = nt$时，它趋于$2(\pi - \delta)$倍的$|1 + 2 \cos u|$在一个周期内的平均值。
:::

::: answer chk:fejr-fejer
1. 第二部分给出$F_1(t) = \frac12 e^{-it} + 1 + \frac12 e^{it} = 1 + \cos t$。第三部分给出$\frac12 \sin^2 t / \sin^2 \frac{t}{2} = \frac12 \cdot 4 \cos^2 \frac{t}{2} = 1 + \cos t$。
2. 由@eq:fejr-fejer-mean，当$N = 0, 1, 2$时，$\sigma_N f = 0$，且$\sigma_3 f = \frac14 \cos 3\theta$和$\sigma_4 f = \frac25 \cos 3\theta$。一般地，当$N \ge 3$时，$\sigma_N f = (1 - \frac{3}{N + 1}) \cos 3\theta$，误差为$\frac{3}{N + 1}$（上确界范数）。
3. $f - g$是连续的，所有系数都是$0$，所以它的费耶尔均值是$0$。由@thm:fejr-fejer的第1部分，它们一致收敛于$f - g$，所以每个点都有$f - g = 0$。
:::

::: answer chk:fejr-abel
1. $\cos 2\theta = \frac12 (e^{2i\theta} + e^{-2i\theta})$，所以$A_r f(\theta) = r^2 \cos 2\theta$。令$z = re^{i\theta} = x + iy$，这就是$\operatorname{Re} z^2 = x^2 - y^2$，即 N5 的调和函数。
2. $P_{0.8}(\pi) = \frac{0.36}{1 + 1.6 + 0.64} = \frac{1}{9}$，即$\frac{1 - r}{1 + r}$，这是$P_r$的最小值。取$\delta = \pi$时，界@eq:fejr-poisson-bound为$\frac{0.36}{1.6 \cdot 2} = \frac{9}{80}$，比$\frac19$大。
3. 阿贝尔平均是$\frac{1 - r^2}{1 - r^3} = \frac{1 + r}{1 + r + r^2}$，它趋近于$\frac23$。
:::

::: answer chk:fejr-gibbs
1. 导数是$\frac{4}{\pi} (\cos \theta + \cos 3\theta) = \frac{8}{\pi} \cos 2\theta \cos \theta$，在$(0, \pi)$中的零点为$\frac{\pi}{4}$、$\frac{\pi}{2}$和$\frac{3\pi}{4}$。极大值点在$\frac{\pi}{4}$和$\frac{3\pi}{4}$，值为$\frac{8\sqrt2}{3\pi}$；$\frac{\pi}{2}$是极小值点，值为$\frac{8}{3\pi}$。这里$m = 2$，且由第2部分可知$\frac{\pi}{4} = \frac{\pi}{N + 1}$。
2. 常数$c$仅改变系数$\hat f(0)$，因此它使每一个部分和以及函数都加上$c$。跃变和过冲保持不变。
3. 对所有$N$，$0 \le \sigma_N f \le 1$，因为$F_N \ge 0$的均值为$1$。部分和可能超出$[0, 1]$：对于$(0, \pi)$的指示函数，即$\frac12 (1 + w)$，它们在接近$0+$时升到$1$以上，超出跳跃量$1$的8.95%，如@thm:fejr-gibbs所示。
:::

::: answer chk:fejr-divergence
1. $B_{3,1} = \cos 2\theta - \cos 4\theta$，且$S_3 B_{3,1}(0) = 1$。$B_{4,2} = \cos 3\theta - \cos 5\theta + \frac12 (\cos 2\theta - \cos 6\theta)$，且$S_4 B_{4,2}(0) = 1 + \frac12 = \frac32$。
2. 如果两个带重叠，$S_{m_q}$会在另一个带的中间切掉一块。保留的部分可能和主项一样大，符号可正可负，下界就无法保证了。
3. 卡尔森定理需要$f \in L^2(\mathbb{T})$。柯尔莫哥洛夫函数是可积的，但不是平方可积的。
:::

## 解法

::: solution exr:fejr-kernels-at-zero
在$t = 0$处，每一项$e^{int}$都是$1$。所以$D_N(0) = 2N + 1$，且$F_N(0) = \sum_{|n| \le N} (1 - \frac{|n|}{N + 1}) = 2N + 1 - \frac{N(N + 1)}{N + 1} = N + 1$。至于极限，$\sin ((N + \frac12) t) / \sin \frac{t}{2} \to (N + \frac12)/\frac12 = 2N + 1$，且$\sin^2 (\frac{(N + 1) t}{2}) / \sin^2 \frac{t}{2} \to (N + 1)^2$，除以$N + 1$得$N + 1$。
:::

::: solution exr:fejr-grandi
当$N$为偶数时$s_N = 1$，$N$为奇数时为$0$。所以$\sigma_0 = 1$、$\sigma_1 = \frac12$、$\sigma_2 = \frac23$、$\sigma_3 = \frac12$。当$N = 2k$时，在$s_0, \dots, s_N$中有$k + 1$个1，所以$\sigma_{2k} = \frac{k + 1}{2k + 1}$。当$N = 2k + 1$时，在$2k + 2$项中有$k + 1$个1，所以$\sigma_{2k+1} = \frac12$。两者都趋于$\frac12$。
:::

::: solution exr:fejr-abel-sum
幂级数$\sum (-1)^n r^n$的收敛半径为$1$，在其内部可以逐项求导：$\sum_{n \ge 1} (-1)^n n r^{n-1} = -\frac{1}{(1 + r)^2}$。乘以$r$。当$r \to 1-$时，有$-\frac{r}{(1 + r)^2} \to -\frac14$。
:::

::: solution exr:fejr-square-quarter
$w$在$\frac{\pi}{4}$处连续，值为$1$，因此$S_N w(\frac{\pi}{4}) \to 1$。对于奇数$k$，$\sin \frac{k\pi}{4} = \frac{\sqrt2}{2}$成立于$k \equiv 1, 3$，且$-\frac{\sqrt2}{2}$成立于$k \equiv 5, 7 \pmod 8$。所以$\frac{4}{\pi} \cdot \frac{\sqrt2}{2} (1 + \frac13 - \frac15 - \frac17 + \dots) = 1$，该级数是$\frac{\pi}{2\sqrt2}$。部分和的极限$S_N$沿所有奇数$N$取值，因此该级数按给定顺序收敛。
:::

::: solution exr:fejr-cesaro-trig
$\hat P(\pm 1) = \hat P(\pm 2) = \frac12$，其余系数为$0$。因此$\sigma_0 P = 0$，$\sigma_1 P = \frac12 \cos \theta$和$\sigma_N P = \frac{N}{N + 1} \cos \theta + \frac{N - 1}{N + 1} \cos 2\theta$适用于$N \ge 2$。然后得到$P - \sigma_N P = \frac{1}{N + 1} (\cos \theta + 2 \cos 2\theta)$，其最大绝对值为$\frac{3}{N + 1}$，在$\theta = 0$处取得。部分和$S_N P$保留了所有次数不超过$N$的项，并赋予权重$1$，而$\sigma_N$则给所有次数为$n \ne 0$的项赋予权重$1 - \frac{|n|}{N + 1} < 1$。
:::

::: solution exr:fejr-fejer-square
$\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{j,k=0}^{N} e^{i(k - j)t}$，以及成对的$(j, k)$与$k - j = n$的数$N + 1 - |n|$。根据@prop:fejr-fejer-formula的第2部分，这等于$(N + 1) F_N(t)$。因此$F_N \ge 0$，其均值是$e^{i0t}$的系数，即$1$。对于$t \notin 2\pi\mathbb{Z}$，$\sum_{k=0}^N e^{ikt} = \frac{e^{i(N+1)t} - 1}{e^{it} - 1}$，而$|e^{is} - 1| = 2 |\sin \frac{s}{2}|$得到$\big| \sum e^{ikt} \big|^2 = \frac{\sin^2 ((N+1) t/2)}{\sin^2 (t/2)}$。
:::

::: solution exr:fejr-poisson-lebesgue
1. 函数$1 - \cos t = 2 \sin^2 \frac{t}{2}$，且$|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$适用于$|t| \le \pi$。所以$1 - \cos t \ge \frac{2t^2}{\pi^2}$。$P_r$的分母是$(1 - r)^2 + 2r (1 - \cos t) \ge 2r \cdot \frac{2t^2}{\pi^2} \ge \frac{2 t^2}{\pi^2}$对于$r \ge \frac12$，分子是$1 - r^2 \le 2(1 - r)$。这得到$P_r(t) \le \frac{\pi^2 (1 - r)}{t^2}$。另外$P_r \le P_r(0) = \frac{1 + r}{1 - r} \le \frac{2}{1 - r}$。
2. 设 $a = 1 - r$，设 $\Phi$、$\varepsilon$、$\eta$ 和 $J$ 如 @cor:fejr-lebesgue-points 的证明中所述，且满足 $a \le \eta$。在 $|t| \le a$ 上使用 $P_r \le \frac{2}{a}$；这部分至多为 $\frac{2}{2\pi a} \cdot 2\varepsilon a = \frac{2\varepsilon}{\pi}$。在壳层 $2^j a < |t| \le 2^{j+1} a$ 上使用 $P_r \le \frac{\pi^2 a}{4^j a^2}$；这部分至多为 $\frac{\pi}{2 \cdot 4^j a} \cdot 2\varepsilon \, 2^{j+1} a = \frac{2\pi\varepsilon}{2^j}$，总和至多为 $4\pi\varepsilon$。在 $|t| > \frac{\eta}{2}$、$P_r \le \frac{4\pi^2 a}{\eta^2}$ 上，这部分趋于 $0$ 当 $a$ 趋于无穷。由于 $P_r \ge 0$ 的平均值为 $1$，故有 $\limsup_{r \to 1} |A_r f(\theta) - f(\theta)| \le (\frac{2}{\pi} + 4\pi) \varepsilon$。
:::

::: solution exr:fejr-holder
以$c = f(\theta)$，$|\varphi(t)| \le |f(\theta + t) - f(\theta)| + |f(\theta - t) - f(\theta)| \le 2K t^\alpha$适用于$0 < t \le \eta$。所以$\int_0^\eta \frac{|\varphi(t)|}{t} \, dt \le 2K \int_0^\eta t^{\alpha - 1} \, dt = \frac{2K \eta^\alpha}{\alpha}$。在$[\eta, \pi]$上，$\frac{|\varphi(t)|}{t} \le \frac{|\varphi(t)|}{\eta}$，它是可积的。所以@thm:fejr-dini适用。对于$f = \sqrt{|\theta|}$在$0$处，$|f(t) - f(0)| = |t|^{1/2}$，因此$\alpha = \frac12$和$K = 1$，以及$S_N f(0) \to 0$。
:::

::: solution exr:fejr-abel-not-cesaro
部分和为 $0, -1, 1, -2, 2, \dots$；由归纳法得 $s_{2k} = k$ 和 $s_{2k+1} = s_{2k} - (2k + 1) = -(k + 1)$，以及 $s_{2k+2} = -(k + 1) + (2k + 2) = k + 1$。配对得 $s_{2j} + s_{2j+1} = -1$，因此有 $s_0 + \dots + s_{2k+1} = -(k + 1)$ 和 $\sigma_{2k+1} = -\frac12$。将 $s_{2k+2} = k + 1$ 相加得到总和 $0$，对应于 $N = 2k + 2$，故对所有 $k$ 有 $\sigma_{2k} = 0$。平均值在 $0$ 与 $-\frac12$ 之间振荡。对于 @prop:fejr-cesaro-abel 的逆命题，需要 Cesàro 平均收敛，而这正是失败之处；Abel 平均值 $-\frac{r}{(1 + r)^2}$ 仍趋于 $-\frac14$。
:::

::: solution exr:fejr-vallee-poussin
1. 由@prop:fejr-fejer-formula的第2部分可知，对$|n| \le N + 1$、$\hat T_N(n) = 2 \big( 1 - \frac{|n|}{2N + 2} \big) - \big( 1 - \frac{|n|}{N + 1} \big)^+ = 1$，其中$x^+ = \max(x, 0)$。则对$|k| \le N + 1$有$T_N * e^{ik\theta} = \hat T_N(k) e^{ik\theta} = e^{ik\theta}$。
2. $T_N$的平均值是$2 - 1 = 1$，$|T_N|$的平均值至多为$2 + 1 = 3$，且$\int_{\delta \le |t| \le \pi} |T_N| \le 2 \int_{\delta \le |t|} F_{2N+1} + \int_{\delta \le |t|} F_N \to 0$。在$t = \frac{\pi}{N + 1}$处，@prop:fejr-fejer-formula的第3部分给出$F_{2N+1}(t) = 0$，因为$\sin \big( (N + 1) t \big) = \sin \pi = 0$。它也给出$F_N(t) = \frac{1}{(N + 1) \sin^2 (\pi / (2N + 2))} > 0$。因此，对每一个$N$都有$T_N \big( \frac{\pi}{N + 1} \big) < 0$。
3. $T_N * P = P$，所以 $T_N * f - f = T_N * (f - P) - (f - P)$，其上确界范数至多为 $3 \lVert f - P \rVert_\infty + \lVert f - P \rVert_\infty$。
:::

::: solution exr:fejr-rate
1. 由@prop:fejr-fejer-formula及$|\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) K |t| \, dt = \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$，因$F_N$为偶数。
2. 在$[0, a]$，$t F_N(t) \le (N + 1) t$，使用积分$\frac{(N + 1) a^2}{2} = \frac{1}{2(N + 1)}$。在$[a, \pi]$，$t F_N(t) \le \frac{\pi^2}{(N + 1) t}$，使用积分$\frac{\pi^2}{N + 1} \log \frac{\pi}{a} = \frac{\pi^2 \log (\pi (N + 1))}{N + 1}$。
3. $\hat f(\pm 1) = \frac12$，所以$\sigma_N \cos = \frac{N}{N + 1} \cos$对于$N \ge 1$，以及$\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$。这个函数尽可能光滑，但仍具有阶数为$\frac1N$的误差。
:::

::: solution exr:fejr-jordan-tauber
1. 对于$n \ne 0$，常数$f(-\pi)$的系数是$0$。对于递增的$p \ge 0$，写出$p(\theta) = \int_0^{p(\pi)} \mathbf{1}_{E_s}(\theta) \, ds$，其中$E_s = \{ p > s \}$是一个右端点为$\pi$的区间。菲比尼定理给出$\int p(\theta) e^{-in\theta} \, d\theta = \int_0^{p(\pi)} \int_{E_s} e^{-in\theta} \, d\theta \, ds$。在区间上的内积分至多为$\frac{2}{|n|}$，所以$|\hat p(n)| \le \frac{p(\pi)}{\pi |n|}$。同样的结论也适用于$q$，且$p(\pi) + q(\pi) = V$由@thm:bv-jordan得出。
2. $(M + 1) \sigma_M - (N + 1) \sigma_N = \sum_{k=N+1}^{M} s_k = (M - N) s_N + \sum_{k=N+1}^{M} (s_k - s_N)$。解出$s_N$并减去$\sigma_M$；这就是要证的恒等式。对$N < k \le M$，有$|s_k - s_N| \le \sum_{j=N+1}^{k} \frac{C}{j} \le \frac{C (M - N)}{N}$。当$M = \lfloor (1 + \varepsilon) N \rfloor$与$N$都很大时，有$M - N \ge \frac{\varepsilon N}{2}$和$\frac{M - N}{N} \le \varepsilon$。所以$|s_N - \sigma_M| \le \frac{2(N + 1)}{\varepsilon N} |\sigma_M - \sigma_N| + C \varepsilon$。由于$\sigma_M$和$\sigma_N$都趋于$s$，第一项趋于$0$。因此对任意$\varepsilon > 0$都有$\limsup |s_N - s| \le C\varepsilon$。
3. 在一点$\theta$处，级数的项为$a_0 = \hat f(0)$和$a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$，根据第1部分，有$n |a_n| \le \frac{2V}{\pi}$。其Cesàro平均值是$\sigma_N f(\theta)$，根据@thm:fejr-fejer的第3部分收敛于$\frac12 (f(\theta+) + f(\theta-))$，因为$f$有界且具有单侧极限。根据第2部分，部分和$S_N f(\theta)$收敛于同一数值。
:::

::: solution exr:fejr-gibbs-sawtooth
1. $Q_N'(x) = \sum_{k=1}^N \cos kx = \frac12 (D_N(x) - 1)$，和 $Q_N(0) = 0$。
2. $\frac12 D_N(t) = \frac{\sin ((N + \frac12) t)}{t} + \frac12 h(t) \sin ((N + \frac12) t)$，以及$\int_0^x \frac{\sin ((N + \frac12) t)}{t} \, dt = \operatorname{Si}((N + \frac12) x)$。函数$h$在$[0, \pi]$上可延拓为具有连续导数的函数，其幂级数展开式为$h(t) = \frac{t}{12} + \dots$，在$0$附近成立。在$M = N + \frac12$下，$\int_0^x h(t) \sin Mt \, dt = \big[ -\frac{h(t) \cos Mt}{M} \big]_0^x + \frac{1}{M} \int_0^x h'(t) \cos Mt \, dt$的绝对值至多为$\frac{1}{M} \big( \max |h| + \pi \max |h'| \big)$。
3. 在$[0, \pi]$处，$Q_N(x) = \operatorname{Si}(Mx) - \frac{x}{2} + O(\frac1N)$。在$x = \frac{\pi}{M}$处，这是$\operatorname{Si}(\pi) + O(\frac1N)$。处处不超过$\operatorname{Si}(\pi) + O(\frac1N)$，因为$\operatorname{Si} \le \operatorname{Si}(\pi)$和$x \ge 0$。所以最大值趋近于$\operatorname{Si}(\pi)$。在$[\delta, \pi]$处，$Mx \ge M\delta \to \infty$和$\operatorname{Si}(Mx) \to \frac{\pi}{2}$一致地成立，因此$Q_N \to \frac{\pi - x}{2}$一致地成立。锯齿函数在$0$处的右极限是$\frac{\pi}{2}$，跳跃为$\pi$，因此超调量是$\frac{\operatorname{Si}(\pi) - \pi/2}{\pi} = 0.0895$倍的跳跃。
:::

::: solution exr:fejr-tauber
$s_N - \sum_n a_n r^n = \sum_{n \le N} a_n (1 - r^n) - \sum_{n > N} a_n r^n$。因为$1 - r^n = (1 - r)(1 + r + \dots + r^{n-1}) \le n(1 - r)$，第一个和至多为$(1 - r) \sum_{n \le N} n |a_n|$。在第二个和中，$|a_n| \le \frac{1}{N} \sup_{n > N} n |a_n|$且$\sum r^n \le \frac{1}{1 - r}$。取$r = 1 - \frac1N$时，界为$\frac1N \sum_{n \le N} n |a_n| + \sup_{n > N} n |a_n|$。由于$n a_n \to 0$，第二项趋于$0$；第一项是一个趋于$0$的序列的Cesàro均值，所以它也趋于$0$。由于当$r = 1 - \frac1N \to 1$时$\sum a_n r^n \to s$，故$s_N \to s$。对于$\sum (-1)^n n$，$n a_n = \pm n^2$不趋于$0$，故该级数可作Abel 求和，但发散。
:::

::: solution exr:fejr-lebesgue-fejer-1900
1. 由@eq:fejr-symmetric代入$F_N$代替$D_N$，得$\sigma_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi F_N(t) \varphi(t) \, dt$，再代入$\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$。令$\Psi(r) = \int_0^r |\varphi|$，则$\Psi(r) \le \varepsilon r$对$r \le \eta$成立。命题@cor:fejr-lebesgue-points证明的三部分——在$[0, a]$上、在壳层上以及在$[\frac{\eta}{2}, \pi]$上——分别给出界$\frac{\varepsilon}{2\pi}$、$2\pi\varepsilon$和$\frac{4\pi^2}{(N + 1)\eta^2} \cdot \frac{1}{2\pi} \int_0^\pi |\varphi|$。
2. 若$f(\theta\pm)$存在且$c = \frac12 (f(\theta+) + f(\theta-))$成立，则$\varphi(t) \to 0$为$t \to 0+$，因此$\Psi(h) = o(h)$。未使用远离$\theta$的$f$的界。
3. 在$\frac{\pi}{2}$处，$f$在该点附近光滑，因此三项均适用。在$0$处，对每一个$c$都有$\varphi(t) = 2 \log t - 2c$，且对小的$h$有$\int_0^h |\varphi| \ge h \log \frac1h$，因此第一项不成立。Dini判别法也失效，Dirichlet-Jordan判别法同样失效，因为$f$在$0$附近具有无界变差。因此在$0$处三项均不适用；事实上$f(0\pm) = -\infty$。
:::

::: solution exr:fejr-dense-divergence
1. 每一项至多为 $\frac{2(1 + \pi)}{q^2}$，因此级数一致收敛。$g(\theta - x)$在$n$处的系数为$\hat g(n) e^{-inx}$，所以$S_N$与平移可交换。
2. 第$q$族的带仍然是$n_q \le |j| \le 3 n_q$，因为平移不会改变频率。正如@thm:fejr-divergent的证明中所做的那样，$S_{m_q} f = \sum_{p < q} \frac{1}{p^2} B_p(\theta - x_p) + \frac{1}{q^2} S_{m_q} B_q(\theta - x_q)$。在$\theta = x_q$处，最后一项是$\frac{1}{q^2} \sum_{k \le n_q} \frac1k \ge q \log 2$，其余各项的绝对值至多为$\frac{2(1 + \pi)}{p^2}$。
3. 有理倍数 $x$ 为 $\pi$ 的倍数等于 $x_q$，对无穷多个 $q$ 成立，且这些 $S_{m_q} f(x) \ge q \log 2 - 2(1 + \pi) \frac{\pi^2}{6}$ 是无界的。
:::

::: solution exr:fejr-gibbs-compute
@alg:fejr-gibbs的程序给出了峰值$1.18233$、$1.17901$和$1.17898$，这些峰值出现在距离$\frac{\pi}{N + 1}$不超过$10^{-12}$的点处。正如@thm:fejr-gibbs的第二部分所预言的。辛普森法则给出$\operatorname{Si}(\pi) = 1.85194$和$\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$。峰值与极限之差乘以$(N + 1)^2$，对$N = 99$和$999$，这些差接近$\frac13$。因此峰值以$\frac{1}{3 (N + 1)^2}$的方式趋近于极限，而$N = 999$已经给出五位正确数字。
:::

::: solution exr:fejr-lean-summable
Mathlib 的引理以标量乘法形式表述结果，而`smul_eq_mul`将其转化为乘积。

```lean
import Mathlib.Analysis.Fourier.AddCircle

example {T : ℝ} [Fact (0 < T)] (f : C(AddCircle T, ℂ)) (h : Summable (fourierCoeff f))
    (x : AddCircle T) :
    HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x) := by
  simpa [smul_eq_mul] using has_pointwise_sum_fourier_series_of_summable h x
```

Mathlib 中的证明采用了同样的唯一性论证，但其唯一性来自傅里叶基在$L^2$（`hasSum_fourier_series_L2`）中的完备性，而非费耶尔定理。
:::
