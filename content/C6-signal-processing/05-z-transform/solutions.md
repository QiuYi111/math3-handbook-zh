---
title: 答案与解法
---

## 自我检测

::: answer chk:ztrf-opening
1. 递推式是 $x[n] = y[n] + \frac12 x[n-1]$。它给出 $4, 2, 4, 2, 1$。
2. $x[n] = y[n] - a\, x[n-D] - b\, x[n-E]$。脉冲响应是$\sum_k (-a S^D - b S^E)^k \delta$。第$k$项在$\ell^1$中的范数至多为$(|a| + |b|)^k$，因此$\lVert g \rVert_1 \le \frac{1}{1 - |a| - |b|}$。
3. 当$|a| \ne 1$时，它有稳定的逆。当$|a| < 1$时，逆是因果的。
:::

::: answer chk:ztrf-transform
1. 两半合起来在环域$0.5 < |z| < 2$上给出$\frac{1}{1 - 0.5/z} + \frac{0.5z}{1 - 0.5z} = \frac{0.75}{(1 - 0.5/z)(1 - 0.5z)}$。极点是$0.5$和$2$。
2. 这些区域是$|z| > 3$、$0.5 < |z| < 3$和$0 < |z| < 0.5$。第二个区域包含单位圆，其信号位于$\ell^1$。
3. $|z| > |a|$时，$-z \frac{d}{dz} \frac{1}{1 - a/z} = \frac{a/z}{(1 - a/z)^2}$。
:::

::: answer chk:ztrf-difference
1. $H(z) = \frac{2 - 1/z}{1 - 0.9/z}$，具有极点 $0.9$ 和零点 $0.5$。
2. 部分分式 $\frac{2}{1 - 1/z} - \frac{1}{1 - 0.5/z}$ 得到 $h[n] = 2 - 0.5^n$。前几项样本为 $1, 1.5, 1.75, 1.875$。递推关系 $y[n] = x[n] + 1.5\, y[n-1] - 0.5\, y[n-2]$ 产生相同结果。
3. 极点是 $\pm 0.9i$。样本是 $1, 0, -0.81, 0, 0.6561, \dots$，符号模式具有周期 $4$。
:::

::: answer chk:ztrf-stability
1. 极点是$z^2 + 0.5$的根，即$\pm i\sqrt{0.5}$，其模为$0.7071$。测试数值为$\gamma_2 = 0.5$和$\gamma_1 = 0$。递推关系是稳定的。
2. 测试数值为 $0.2$、$0.70833$ 和 $-0.60976$。因此所有根均位于开单位圆盘内。
3. $P(1) = 1 - \sum_j a_j \le 0$，以及$P(z) \to \infty$在实轴上为$z \to \infty$。所以$P$有一个实根$\ge 1$。
:::

::: answer chk:ztrf-geometry
1. $1 + w + w^2 + w^3 = \frac{1 - w^4}{1 - w}$，其中$w = \frac1z$。零点是$-1$、$i$和$-i$，所以滤波器去除频率$\pi$和$\frac\pi2$。
2. $y[n] = x[n] - x[n-2] - 0.81\, y[n-2]$，相差一个因子。增益在$\frac\pi2$处最大，为$\frac{2}{0.19} = 10.53$。
3. 取$p = \frac13$，滤波器$H_p$有零点$3$和极点$\frac13$。乘以$\frac{1}{H_p(z)} = \frac{1 - \frac13 z^{-1}}{z^{-1} - \frac13}$，其增益为$1$。它的极点$3$抵消了$H$的零点，新的零点是$\frac13$。
:::

::: answer chk:ztrf-factorization
1. $R(\omega) = |1 + e^{-i\omega}|^2$。零点$-1$在圆上，而$G$有两重这个零点。所以只差一个符号有一个因子，其抽头为$(1, 1)$。
2. 不是，也不是。第一个在$\pi$处是$-3$。第二个是$c + 2c^2$，其中$c = \cos\omega$，在$c = -\frac14$处为$-\frac18$。
3. 零点是 $2$ 和 $\frac12$。将 $2$ 替换为 $\frac12$：$2 \big( 1 - \frac{1}{2z} \big)^2$ 的抽头是 $(2, -2, \frac12)$。能量在两种情况下都是 $8.25$。
:::

::: answer chk:ztrf-bilinear
1. 阶数为1时，不出现$p$和$q$。第4步的公式取$\Omega_c = 1$得到$H(z) = \frac12 (1 + z^{-1})$，因此$y[n] = \frac12(x[n] + x[n-1])$。在$\pi$处的增益为$0$。
2. 得到$0$、$-1$和$\frac{i-1}{i+1} = i$。
3. $1 + 4^N \ge 10^4$需要$N \ge 6.64$，所以$N = 7$。
:::

::: answer chk:ztrf-realization
1. 这里 $N = 2$ 和 $k = 2$，所以偏移量是 $\frac{0.001}{p - \bar p} = \frac{0.001}{0.18 i} = -0.0056 i$。极点向实轴移动。
2. 根是$\pm\sqrt e$。这一移动是$\sqrt e$，它不是$e$的常数倍所界住的。对于重根，距离的乘积是$0$。
3. 十个分段需要$50$。阶数为$20$的直接形式需要$21 + 20 = 41$。
:::

## 练习题

::: solution exr:ztrf-taps
$H(z) = 1 + 2z^{-1} + z^{-2} = (1 + z^{-1})^2$。它在$-1$处有二重零点，并滤除频率$\pi$。
:::

::: solution exr:ztrf-growing
$|z| > 2$时，$X(z) = \frac{1}{1 - 2/z}$。单位圆不在该区域内。级数$\sum_n 2^n e^{-in\omega}$对每个$\omega$都发散，所以不存在$\hat x$。
:::

::: solution exr:ztrf-is-it-stable
不对。极点是方程$z^2 - 1.5z + 0.5 = (z - 1)(z - 0.5)$的根，而$1$不在圆内。脉冲响应是$h[n] = 2 - 0.5^n$，它不趋于$0$。输入$x[n] = 1$（$n \ge 0$）的输出是$\sum_{k=0}^{n} (2 - 0.5^k) \ge n + 1$。
:::

::: solution exr:ztrf-shift
令$m = n - k$。那么
$$ \sum_n x[n-k]\, z^{-n} = \sum_m x[m]\, z^{-m-k} = z^{-k} \sum_m x[m]\, z^{-m} . $$
当$z \ne 0$时，因子$z^{-k}$有限且不为$0$。所以一边绝对收敛当且仅当另一边绝对收敛，收敛区域相同。
:::

::: solution exr:ztrf-polynomial-factor
设$w = \frac1z$，$a = \frac12$。算子$-z \frac{d}{dz}$就是$w \frac{d}{dw}$。把它作用两次于$\frac{1}{1 - aw}$，先得到$\frac{aw}{(1 - aw)^2}$，然后得到
$$ H = \frac{aw\, (1 + aw)}{(1 - aw)^3} = \frac{\frac12 w + \frac14 w^2}{1 - \frac32 w + \frac34 w^2 - \frac18 w^3} . $$
所以递推关系是 $y[n] = \frac12 x[n-1] + \frac14 x[n-2] + \frac32 y[n-1] - \frac34 y[n-2] + \frac18 y[n-3]$。它的前几项值为 $0, \frac12, 1, \frac98$，这符合预期。
:::

::: solution exr:ztrf-triangle
商$H = \frac{1}{A}$已化为最简形式，因此@thm:ztrf-stability要求求出$P(z) = z^2 - a_1 z - a_2$在开圆盘内的所有根。（若$a_2 = 0$，则$P$在$0$处有额外根，但这些根无关紧要。）第一个测试数值是$\gamma_2 = -a_2$，第一个条件是$|a_2| < 1$。新的系数是
$$ \frac{-a_1 - (-a_2)(-a_1)}{1 - a_2^2} = \frac{-a_1 (1 + a_2)}{1 - a_2^2} = \frac{-a_1}{1 - a_2} . $$
由于$1 - a_2 > 0$，第二个条件是$|a_1| < 1 - a_2$。
:::

::: solution exr:ztrf-all-pass
（a）递推关系为 $y[n] = -\bar p\, x[n] + x[n-1] + p\, y[n-1]$。当 $p = 0$ 时，它的延迟为 1。当 $p \ne 0$ 时，$w = \frac1z$ 中的零点为 $\bar p$，分母的零点为 $\frac1p$。由于 $|p|^2 \ne 1$，两者不同，所以 $H_p$ 已化为最简形式，极点为 $p$，其稳定性由 @thm:ztrf-stability 确定。在圆周上 $z^{-1} = \bar z$，因此 $|z^{-1} - \bar p| = |z - p| = |z|\, |1 - p z^{-1}| = |1 - p z^{-1}|$。稳定滤波器的乘积仍稳定，且增益相乘。

（b）设 $w = \frac1z$。两个平方中的交叉项都是 $-2\operatorname{Re}(wp)$，因此
$$ |w - \bar p|^2 - |1 - pw|^2 = |w|^2 + |p|^2 - 1 - |p|^2 |w|^2 = (|w|^2 - 1)(1 - |p|^2) . $$
当 $|z| > 1$ 时，该项为负；当 $|z| < 1$ 时，该项为正。

（c）取 $q = p e^{-i\omega}$ 和 $u = 1 - q$，可得 $e^{-i\omega} - \bar p = e^{-i\omega}(1 - \bar q) = e^{-i\omega}\, \bar u$，因此 $H_p(e^{i\omega}) = e^{-i\omega}\, \bar u / u$。其相位为 $\theta(\omega) = -\omega - 2 \arg u$。由于 $u' = iq$，$\arg u$ 的导数为 $\operatorname{Im} \frac{u'}{u} = \operatorname{Re} \frac{q}{1 - q}$。因此
$$ \tau = -\theta' = 1 + 2\operatorname{Re} \frac{q}{1 - q} = \operatorname{Re} \frac{1 + q}{1 - q} = \frac{1 - |q|^2}{|1 - q|^2} = \frac{1 - |p|^2}{|e^{i\omega} - p|^2} . $$
:::

::: solution exr:ztrf-notch-60
这里 $\omega_0 = 2\pi \cdot \frac{60}{8000} = 0.047124$，和 $2\cos\omega_0 = 1.997780$。递推关系是
$$ y[n] = x[n] - 1.997780\, x[n-1] + x[n-2] + 1.977802\, y[n-1] - 0.9801\, y[n-2] . $$
50 Hz 处的增益为 $0.6178$，几乎与 60 Hz 处 50 Hz 陷波的增益相同。从 $n = 459$ 起，功率 $r^n$ 低于 $0.01$，此时 $r = 0.99$；从 $n = 919$ 起，功率低于 $r = 0.995$。带宽减半的陷波需要两倍的时间。
:::

::: solution exr:ztrf-causal-or-stable
部分分式分解给出
$$ \frac{1}{(1 - 0.5/z)(1 - 2/z)} = \frac43 \cdot \frac{1}{1 - 2/z} - \frac13 \cdot \frac{1}{1 - 0.5/z} . $$
在 $|z| > 2$ 上，两项都对应因果信号：$x[n] = \frac43 2^n - \frac13 0.5^n$ 对应 $n \ge 0$，前几个样本为 $1, 2.5, 5.25$。在 $0.5 < |z| < 2$ 上，第一项对应 $-\frac43 2^n$，其中 $n < 0$，依据 @ex:ztrf-two-sequences。因此 $x[n] = -\frac43 2^n$ 对应 $n < 0$，$x[n] = -\frac13 0.5^n$ 对应 $n \ge 0$，该信号属于 $\ell^1$。第三个环带 $|z| < 0.5$ 给出一个向过去增长的信号。这三个信号各不相同，且没有一个同时具备这两种性质。
:::

::: solution exr:ztrf-three-factors
$33 + 40\cos\omega + 8\cos 2\omega = (5 + 4\cos\omega)^2$。因此 $G(z) = (2z^2 + 5z + 2)^2$ 有二重零点 $-\frac12$ 和 $-2$。每个因子从这四重零点中取两个，每对取一个：可以取 $-\frac12$ 两次，每个点各取一次，或取 $-2$ 两次。取合适的常数后，因子为
$$ (2 + z^{-1})^2 , \qquad (2 + z^{-1})(1 + 2z^{-1}) , \qquad (1 + 2z^{-1})^2 , $$
其抽头为 $(4, 4, 1)$、$(2, 5, 2)$ 和 $(1, 4, 4)$，各自可相差一个符号。第一个是最小相位滤波器。
:::

::: solution exr:ztrf-energy
抽头为 $h_n = f_n - \zeta f_{n-1}$ 和 $\tilde h_n = f_{n-1} - \bar\zeta f_n$，且 $f_{-1} = 0$。两种情况下，$|h_n|^2$ 与 $|\tilde h_n|^2$ 的交叉项都是 $-2\operatorname{Re}(\zeta f_{n-1} \bar f_n)$。因此
$$ |h_n|^2 - |\tilde h_n|^2 = |f_n|^2 + |\zeta|^2 |f_{n-1}|^2 - |f_{n-1}|^2 - |\zeta|^2 |f_n|^2 = (1 - |\zeta|^2) \big( |f_n|^2 - |f_{n-1}|^2 \big) . $$
求和$0, \dots, n$构成望远级数，结果为$(1 - |\zeta|^2)\, |f_n|^2$。对于$n = M$，其值为$0$，因为$F$仅包含抽头$f_0, \dots, f_{M-1}$。
:::

::: solution exr:ztrf-bilinear
（a）方程 $s(z + 1) = z - 1$ 的解为 $z(1 - s) = 1 + s$。当 $s \ne 1$ 时，它只有一个解 $z = \frac{1+s}{1-s}$，且该解不为 $-1$，因为 $1 + s \ne -(1 - s)$。当 $s = 1$ 时，它无解。因此 $\beta$ 如所述是双射。进一步
$$ \operatorname{Re} \beta(z) = \operatorname{Re} \frac{(z - 1)(\bar z + 1)}{|z + 1|^2} = \frac{|z|^2 - 1}{|z + 1|^2} , $$
因为$z - \bar z$是虚数。$\operatorname{Re}\beta(z)$的符号与$|z| - 1$相同，由此得到三个像。值$1$被排除在右侧。对于$z \to -1$，分子趋近于$-2$，分母趋近于$0$。

（b）$\frac{e^{i\omega} - 1}{e^{i\omega} + 1} = \frac{e^{i\omega/2} - e^{-i\omega/2}}{e^{i\omega/2} + e^{-i\omega/2}} = i\tan\frac\omega2$，且当 $|\omega| < \pi$ 时 $\cos\frac\omega2 \ne 0$ 成立。

（c）设 $w = \frac1z$，则 $\beta = \frac{1-w}{1+w}$。把 $P(s) = \sum_{k \le N} u_k s^k$ 和 $Q(s) = \sum_{k \le N} v_k s^k$ 写成 $v_N \ne 0$ 的形式，且不含公共根。将 $G(\beta)$ 的分子和分母同乘以 $(1 + w)^N$：
$$ H = \frac{\tilde P(w)}{\tilde Q(w)} , \qquad \tilde P(w) = \sum_{k=0}^{N} u_k (1 - w)^k (1 + w)^{N-k} , \qquad \tilde Q(w) = \sum_{k=0}^{N} v_k (1 - w)^k (1 + w)^{N-k} . $$
两者都是 $w$ 的多项式，次数不超过 $N$。因为 $Q$ 的所有根实部均为负，所以有 $\tilde Q(0) = Q(1) \ne 0$。除以 $Q(1)$ 后，分母的常数项为 $1$，因此 $H$ 是一个递推关系的传递函数，该递推关系最多有 $N + 1$ 个抽头，最多用到 $N$ 个过去的输出。

设 $\tilde Q(w) = 0$。则 $w \ne 0$，且由 $\tilde Q(-1) = v_N 2^N \ne 0$ 得 $w \ne -1$。因此 $\tilde Q(w) = (1 + w)^N Q(\beta(z))$，其中 $z = \frac1w$，而 $\beta(z)$ 是 $Q$ 的一个根。它的实部为负，所以由（a）得 $|z| < 1$。所有极点都在开圆盘内，因此由 @thm:ztrf-stability 知递推关系稳定。频率响应为 $H(e^{i\omega}) = G(\beta(e^{i\omega}))$，公式由（b）给出。
:::

::: solution exr:ztrf-butterworth
（a）设 $Q$ 如 @def:ztrf-butterworth 所述。它是实值的，因此 $\overline{Q(i\Omega)} = Q(-i\Omega)$，且 $Q(s) Q(-s) = 1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$ 对所有 $s = i\Omega$ 成立。两个多项式在无穷多个点处相等，则它们恒等，所以这对所有 $s$ 成立。右侧的根由 $\big( \frac{s}{i\Omega_c} \big)^{2N} = -1$ 给出，即
$$ s_k = i\Omega_c\, e^{i\theta_k} = \Omega_c (-\sin\theta_k + i\cos\theta_k) , \qquad \theta_k = \frac{(2k-1)\pi}{2N} , \qquad k = 1, \dots, 2N . $$
它们是 $2N$ 个不同的点。没有 $\theta_k$ 是 $\pi$ 的倍数，因为 $2k - 1$ 是奇数而 $2N$ 是偶数。所以 $\operatorname{Re} s_k < 0$ 当且仅当 $0 < \theta_k < \pi$，即 $k \le N$。方程 $Q(s)$ 的根实部为负，方程 $Q(-s)$ 的根实部为正。因此 $Q$ 的根为 $s_1, \dots, s_N$，而 $Q(0) = 1$ 给出 $Q(s) = \prod_{k=1}^{N} (1 - s/s_k)$。所以这样的 $G$ 至多有一个。

用这个乘积定义 $Q$。由于 $\theta_{N+1-k} = \pi - \theta_k$，有 $s_{N+1-k} = \bar s_k$，且 $Q$ 是实数。多项式 $Q(s) Q(-s)$ 和 $1 + \big( \frac{s}{i\Omega_c} \big)^{2N}$ 有相同的 $2N$ 个单根、次数 $2N$ 以及在 $0$ 处的取值 $1$。因此它们相等，由 $s = i\Omega$ 得 @eq:ztrf-butterworth。

(b) $(\Omega/\Omega_c)^{2N}$ 从 $0$ 经过 $1$ 在 $\Omega_c$ 增加到 $\infty$。对于 $|\Omega| < \Omega_c$，几何级数给出 $\frac{1}{1 + (\Omega/\Omega_c)^{2N}} = 1 - (\Omega/\Omega_c)^{2N} + \cdots$。这个幂级数没有含 $\Omega, \dots, \Omega^{2N-1}$ 的项，因此这些导数在 $0$ 处为零。
:::

::: solution exr:ztrf-sensitivity
设 $E(z) = \sum_{k=1}^{N} e_k z^{N-k}$，则新多项式为 $P + E$。取 $\rho \le 1$ 小于 $p$ 到其他每个根的距离的一半。令 $D$ 为圆盘 $|z - p| \le \rho$。在 $D$ 上有 $|E(z)| \le K\varepsilon$，其中 $K = \sum_{k} (|p| + 1)^{N-k}$。令 $m > 0$ 为 $|P|$ 在圆周 $|z - p| = \rho$ 上的最小值，并令 $\varepsilon_0 = \frac{m}{2K}$。当 $\varepsilon \le \varepsilon_0$ 时，在圆周上有 $|E| < |P|$。由鲁歇定理（@thm:argp-rouche），$P + E$ 在 $|z - p| < \rho$ 内的根数与 $P$ 相同，即恰好一个，$\tilde p$。

用$S(z) = \prod_{j \ge 2} (z - p_j)$写出$P(z) = (z - p)\, S(z)$。在$D$上，对一个$\sigma > 0$有$|S| \ge \sigma$。由$P(\tilde p) = -E(\tilde p)$可得
$$ \tilde p - p = -\frac{E(\tilde p)}{S(\tilde p)} , \qquad |\tilde p - p| \le \frac{K\varepsilon}{\sigma} . $$
函数 $\frac ES$ 关于 $e_k$ 是线性的。因此其导数 $\frac{E'S - ES'}{S^2}$ 在 $D$ 上不超过 $K_1 \varepsilon$，其中常数 $K_1$ 只依赖于 $P$ 和 $\rho$。从 $p$ 到 $\tilde p$ 的线段位于 $D$ 内。因此
$$ \Big| \tilde p - p + \frac{E(p)}{S(p)} \Big| = \Big| \frac{E(p)}{S(p)} - \frac{E(\tilde p)}{S(\tilde p)} \Big| \le K_1 \varepsilon\, |\tilde p - p| \le \frac{K_1 K}{\sigma}\, \varepsilon^2 . $$
这里$E(p) = \sum_k e_k p^{N-k}$和$S(p) = \prod_{j \ge 2} (p - p_j)$，所以这就是@eq:ztrf-sensitivity。
:::

::: hint exr:ztrf-schur-algorithm
1. 映射$u \mapsto \frac{u - \gamma_0}{1 - \bar\gamma_0 u}$将闭单位圆盘映射到自身。因此$g = \frac{f - \gamma_0}{1 - \bar\gamma_0 f}$具有$|g| \le 1$和$g(0) = 0$。将最大模原理应用于$\frac{g(z)}{z}$在圆盘$|z| \le \rho$上，并令$\rho \to 1$。
2. 乘以 $P^*$：$f_1 = \frac{P - \gamma P^*}{z\, (P^* - \bar\gamma P)}$，其中 $\gamma = P(0)$。分子是 $(1 - |\gamma|^2)\, z\, Q$。分母中的括号是分子逆序后再除以次数 $N$，结果为 $(1 - |\gamma|^2)\, Q^*$。
3. 这个过程只能在模为 $1$ 的值处结束。寻找具有这一性质的函数 $f$，并与第 2 部分比较。
:::

::: hint exr:ztrf-fejer-bound
1. $1 + \lambda \cos t \ge 0$ 对于所有 $t$ 意味着 $|\lambda| \le 1 = 2\cos\frac\pi3$。
2. 设 $h_0, \dots, h_n$ 为某个因子的实抽头。$\cos t$ 的系数为 $\lambda_1 = 2\sum_k h_k h_{k+1}$，且 $\sum_k h_k^2 = 1$。设 $s_k = \sin\frac{(k+1)\pi}{n+2}$，使 $s_{k-1} + s_{k+1} = 2\cos\frac{\pi}{n+2}\, s_k$ 成立，其中 $s_{-1} = s_{n+1} = 0$。利用 $2|h_k h_{k+1}| \le \frac{s_{k+1}}{s_k} h_k^2 + \frac{s_k}{s_{k+1}} h_{k+1}^2$ 并相加。当 $h_k$ 与 $s_k$ 成比例时取等号。当 $n = 2$ 时，取 $h = \frac12 (1, \sqrt2, 1)$，得到 $1 + \sqrt2 \cos t + \frac12 \cos 2t$。
:::

::: solution exr:ztrf-rounding-run
`PoleRadii`程序在`examples/C6/ztransform/sections.go`中实现了两者功能。精确滤波器的模最大为$0.9932$。

| 小数 | 直接形式 | 章节 |
| --- | --- | --- |
| 3 | 1.4818 | 0.9930 |
| 4 | 1.1839 | 0.9932 |
| 5 | 1.1676 | 0.9932 |
| 6 | 1.0419 | 0.9932 |

直接形式在所有四种情况下都不稳定。各节在所有四种情况下都稳定。
:::

::: solution exr:ztrf-lean
模长的平方是 $(\operatorname{Re})^2 + (\operatorname{Im})^2 = (2 + \cos x)^2 + \sin^2 x = 5 + 4\cos x$。

```lean
import Mathlib

theorem ztrf_factor (x : ℝ) :
    5 + 4 * Real.cos x = ‖(2 : ℂ) + Complex.exp (x * Complex.I)‖ ^ 2 := by
  rw [Complex.sq_norm, Complex.normSq_apply]
  simp only [Complex.add_re, Complex.add_im, Complex.exp_ofReal_mul_I_re,
    Complex.exp_ofReal_mul_I_im, Complex.re_ofNat, Complex.im_ofNat]
  nlinarith [Real.sin_sq_add_cos_sq x]
```
:::
