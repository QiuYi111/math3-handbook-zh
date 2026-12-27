---
title: 用片段读出范数
---

频率至多为$R$的函数，在距离$\frac1R$上变化不大。因此它的导数由函数本身控制，它的上确界由它的大小平均值控制。$f \in L^p(\mathbb{R}^n)$的变换是一个缓增分布（@def:tdis-fourier）。如果对每个在较大球$|\xi| < R + \delta$上为$0$的Schwartz函数$\varphi$，都有$\hat f(\varphi) = 0$，则它的支集在球$|\xi| \le R$中。

::: proposition prop:hlp-bernstein (伯恩斯坦不等式) {lean="none: planned for p = 2; Mathlib has no Bernstein inequality for band-limited functions"}
设$1 \le p \le q \le \infty$、$R > 0$和$f \in L^p(\mathbb{R}^n)$，且设$\hat f$的支集在$|\xi| \le R$中。则$f$几乎处处等于一个光滑函数，且对每个多重指标$\beta$，
$$ \lVert f \rVert_q \le C R^{n (\frac1p - \frac1q)} \lVert f \rVert_p , \qquad \lVert \partial^\beta f \rVert_p \le C_\beta R^{|\beta|} \lVert f \rVert_p , $$ {#eq:hlp-bernstein}
其中$C$仅依赖于$n$，而$C_\beta$仅依赖于$n$和$\beta$。
:::

这就是**带限函数的伯恩斯坦不等式**。将带限函数与一个核卷积，若该核的符号在带内为$1$，则卷积后函数不变，然后由该核求导。

::: proof
设$t = \frac{1}{2R}$。符号$\hat\Phi(t \xi)$在$|\xi| \le 2R$上为$1$。由@prop:tdis-rules的第3部分，$f - f * \Phi_t$的变换为$(1 - \hat\Phi(t\xi)) \hat f$。对Schwartz函数$\varphi$，乘积$(1 - \hat\Phi(t \xi)) \varphi$在$|\xi| < 2R$上为$0$，所以这个变换是$0$，且$f = f * \Phi_t$几乎处处成立。右边是光滑的。

设$\frac1r = 1 - \frac1p + \frac1q$。由@cor:hip-young，有$\lVert f * \Phi_t \rVert_q \le \lVert \Phi_t \rVert_r \lVert f \rVert_p$和$\lVert \Phi_t \rVert_r = t^{-n(1 - 1/r)} \lVert \Phi \rVert_r = (2R)^{n(1/p - 1/q)} \lVert \Phi \rVert_r$。范数$\lVert \Phi \rVert_r$不超过$\lVert \Phi \rVert_1 + \lVert \Phi \rVert_\infty$。对于导数，有$\partial^\beta (f * \Phi_t) = f * \partial^\beta \Phi_t$和$\lVert \partial^\beta \Phi_t \rVert_1 = (2R)^{|\beta|} \lVert \partial^\beta \Phi \rVert_1$。
:::

该命题适用于$\Delta_j f$和$\Delta_{<j} f$，条件为$R = 2^{j+1}$和$R = 2^j$。因此，对于片段$\Delta_j f$，阶数为$1$的导数最多乘以一个因子$C 2^j$。对于$\gamma > 0$，令
$$ [f]_\gamma = \sup_{x \ne y} \frac{|f(x) - f(y)|}{|x - y|^\gamma} , $$ {#eq:hlp-holder-seminorm}
并设$C^{0,\gamma}$为具有$[f]_\gamma < \infty$的有界函数空间，其范数为$\lVert f \rVert_\infty + [f]_\gamma$。

::: theorem thm:hlp-holder (分段上的索伯列夫范数与赫尔德范数) {lean="none: new; Mathlib has Hölder functions but no Littlewood-Paley decomposition"}
1. 设 $s \ge 0$。存在 $C$，它仅依赖于 $s$，使得对 $f \in L^2(\mathbb{R}^n)$
$$ \frac1C \lVert f \rVert_{H^s}^2 \le \lVert \Delta_{<0} f \rVert_2^2 + \sum_{j \ge 0} 2^{2js} \lVert \Delta_j f \rVert_2^2 \le C \lVert f \rVert_{H^s}^2 , $$ {#eq:hlp-sobolev-pieces}
其中这些值可以是$\infty$。
2. 设$0 < \gamma < 1$。存在$C$，它只依赖于$n$和$\gamma$，且具有如下性质。若$f \in C^{0,\gamma}$，则对所有$j \in \mathbb{Z}$有$\lVert \Delta_j f \rVert_\infty \le C \, 2^{-j\gamma} [f]_\gamma$。若$f \in L^\infty(\mathbb{R}^n)$且$B = \sup_{j \ge 0} 2^{j\gamma} \lVert \Delta_j f \rVert_\infty < \infty$，则$f$几乎处处等于$C^{0,\gamma}$中的一个连续函数，且满足$[f]_\gamma \le C (\lVert f \rVert_\infty + B)$。
:::

第一部分是普朗歇尔定理。在第二部分的逆命题中，我们在$2^j \approx \frac{1}{|x - y|}$处分割这个和：慢速部分在$x$和$y$之间变化很小，快速部分则很小。

::: proof
*第一部分。* 在每个$\xi$处，符号$\hat\Phi(2\xi)$以及$\hat\psi(2^{-j}\xi)$、$j \ge 0$中至多有两个不为$0$，且它们的和为$1$。因此，它们的平方和介于$\frac12$和$1$之间。当$\hat\psi(2^{-j}\xi) \ne 0$且$j \ge 0$时，有$2^{j-1} < |\xi| < 2^{j+1}$和$\frac14 2^{2j} \le 1 + |\xi|^2 \le 5 \cdot 2^{2j}$。当$\hat\Phi(2\xi) \ne 0$时，有$1 \le 1 + |\xi|^2 \le 2$。所以$(1 + |\xi|^2)^s$，且因子$2^{2js}$和$1$至多相差因子$5^s$。再乘以$|\hat f(\xi)|^2$并积分。

*第二部分，分解$f \in C^{0,\gamma}$。* 由于$\int \psi \, dx = 0$，对每个$x$，
$$ |\Delta_j f(x)| = \Big| \int \psi_{2^{-j}}(y) \big( f(x - y) - f(x) \big) \, dy \Big| \le [f]_\gamma \int |y|^\gamma |\psi_{2^{-j}}(y)| \, dy = 2^{-j\gamma} [f]_\gamma \int |y|^\gamma |\psi(y)| \, dy . $$ {#eq:hlp-holder-pieces}

*第二部分，逆命题。* 因为$\gamma > 0$，连续函数之和$\Delta_{<0} f + \sum_{j \ge 0} \Delta_j f$一致收敛。它的极限连续，并且由@prop:hlp-decomposition可知，该极限几乎处处等于$f$。我们再次把该极限记作$f$。设$0 < |x - y| < 1$。由@prop:hlp-bernstein和中值定理，
$$ |\Delta_j f(x) - \Delta_j f(y)| \le C \min \big( 2^j |x - y|, \, 1 \big) \, 2^{-j\gamma} B \qquad (j \ge 0) , $$
和$|\Delta_{<0} f(x) - \Delta_{<0} f(y)| \le C |x - y| \lVert f \rVert_\infty$。我们将第一个界对$2^j \le \frac{1}{|x - y|}$求和，将第二个界对其余的$j$求和。两者都是等比级数，第一个是因为$\gamma < 1$，第二个是因为$\gamma > 0$，且
$$ |f(x) - f(y)| \le C |x - y| \lVert f \rVert_\infty + CB |x - y| \! \sum_{2^j \le 1/|x - y|} \! 2^{j(1 - \gamma)} + CB \! \sum_{2^j > 1/|x - y|} \! 2^{-j\gamma} \le C' |x - y|^\gamma (\lVert f \rVert_\infty + B) . $$ {#eq:hlp-holder-sum}
对于$|x - y| \ge 1$我们有$|f(x) - f(y)| \le 2 \lVert f \rVert_\infty \le 2 |x - y|^\gamma \lVert f \rVert_\infty$。
:::

对于$\gamma = 1$，其逆命题不成立。函数$f = \sum_{j \ge 1} 2^{-j} \cos(2\pi 2^j x)$具有$\Delta_j f = 2^{-j} \cos(2\pi 2^j x)$。若它满足利普希茨条件，则$f'$将有界，但其在$\pm 2^j$处的傅里叶系数模均为$\pi$。这与帕塞瓦尔公式相矛盾。

::: pitfall
$\lVert \Delta_j f \rVert_\infty$这些数值对$j \ge 0$没有看到低频部分。对于$f(x) = \cos \frac{\pi x}{4}$，在频率$\frac18$下，它们都是$0$，但$[f]_\gamma > 0$。因此，$[f]_\gamma$的界限包含低频项，此处为$\lVert f \rVert_\infty$。
:::

::: example ex:hlp-root (尖点的分解)
设$n = 1$和$a(x) = |x|^{1/2}$。则$a(2^{-j} x) = 2^{-j/2} a(x)$，所以
$$ a * \psi_{2^{-j}}(x) = 2^{-j/2} F(2^j x) , \qquad F(x) = \int |x - y|^{1/2} \psi(y) \, dy . $$ {#eq:hlp-root}
当 $\hat\psi = 0$ 接近 $0$ 时，$\int y^m \psi(y) \, dy = 0$ 对所有 $m \ge 0$ 成立。对于大的 $|x|$，我们将 $|x - y|^{1/2}$ 在 $|y| \le \frac12 |x|$ 上用关于 $y$ 的次数为 $m$ 的泰勒多项式代替，误差至多为 $C |x|^{-m - 1/2} |y|^{m+1}$。因此，$F$ 的衰减速度比每个 $|x|$ 的幂都快。

设$f = a \chi$，其中$\chi$是光滑的紧支集函数，且在$[-1, 1]$上$\chi = 1$。对于$|x| \le \frac12$，函数$\Delta_j f$和$a * \psi_{2^{-j}}$只相差一个在$|y| \ge \frac12$上的积分，这个积分对每个$m$至多为$C_m 2^{-jm}$。对于$|x| > \frac12$，函数$f$在$x$附近光滑，由泰勒公式可得：对$j \ge 0$，有$|\Delta_j f(x)| \le C_m 2^{-jm} (1 + |x|)^{-m}$。所以
$$ \lVert \Delta_j f \rVert_\infty = 2^{-j/2} \lVert F \rVert_\infty + O(2^{-jm}) , \qquad \lVert \Delta_j f \rVert_2 = 2^{-j} \lVert F \rVert_2 + O(2^{-jm}) . $$ {#eq:hlp-root-sizes}
对于我们的$\psi$，程序找到$\lVert F \rVert_\infty = 0.1081$。通过@thm:hlp-holder，$f$恰好在$C^{0,\gamma}$中当且仅当$\gamma \le \frac12$，而在$H^s$中当且仅当$s < 1$。在$L^2$中，该部分缩小了因子$2^{-j/2}$，因为它仅在一个长度约为$2^{-j}$的区间上较大。
:::

周期为$1$的函数，在@fig:hlp-slopes中显示出尖点的相同斜率，以及角点和跳跃各自的另外两个斜率。

::: figure fig:hlp-slopes {fig=n13-hlp-slopes width=0.8}
函数$|\sin \pi x|^{1/2}$、$|\sin \pi x|$和$\operatorname{sgn} \sin 2\pi x$的周期为$1$，它们的数值$\log_2 \lVert \Delta_j f \rVert_\infty$。从$j = 2$起，各点靠近斜率分别为$-\frac12$、$-1$和$0$的直线。
:::

::: corollary cor:hlp-embeddings (两个嵌入) {lean="none: new; Mathlib has no Sobolev spaces of real order with these embeddings"}
1. 设$\frac n2 < s < \frac n2 + 1$和$f \in H^s(\mathbb{R}^n)$。则在零测集上作修改后，$f \in C^{0,\gamma}$对所有$\gamma = s - \frac n2$成立，且$\lVert f \rVert_\infty + [f]_\gamma \le C \lVert f \rVert_{H^s}$。
2. 设$f \in C^{0,\gamma}$与$0 < \gamma < 1$在球外为$0$。则$f \in H^s(\mathbb{R}^n)$对$0 \le s < \gamma$成立。
:::

::: proof
*第一部分。* 由@prop:hlp-bernstein取$p = 2$和$q = \infty$，并由@eq:hlp-sobolev-pieces，得$\lVert \Delta_j f \rVert_\infty \le C 2^{jn/2} \lVert \Delta_j f \rVert_2 \le C' 2^{-j\gamma} \lVert f \rVert_{H^s}$对所有$j \ge 0$成立。同样地，$\lVert \Delta_{<0} f \rVert_\infty \le C \lVert f \rVert_2$。这些界之和有限，所以$f \in L^\infty$。现在使用@thm:hlp-holder的第二部分。

*第二部分。* 设$f = 0$对$|x| \ge \rho$满足$\rho \ge 1$，且设$j \ge 0$。对于$|x| \le 2\rho$，有$|\Delta_j f(x)| \le C 2^{-j\gamma}$。对于$|x| > 2\rho$和$|y| < \rho$，有$|x - y| \ge \frac12 |x|$和$|\psi_{2^{-j}}(x - y)| \le C 2^{jn} (2^j |x|)^{-n-1}$，因此$|\Delta_j f(x)| \le C_f 2^{-j} |x|^{-n-1}$。从而$\lVert \Delta_j f \rVert_2 \le C_f 2^{-j\gamma}$，且@eq:hlp-sobolev-pieces中的级数在$s < \gamma$时收敛。
:::

::: check chk:hlp-norms
1. 对于满足$q = p = \infty$和$\beta = 1$的$f(x) = e^{2\pi i R x}$，@eq:hlp-bernstein说明了什么？
2. 对于哪些$s$，$H^s(\mathbb{R})$中存在一个具有紧支集、有一个跳跃且没有其他奇点的函数？
3. 为何无法在推论第2部分中使用$s = \gamma$进行此证明？
:::
