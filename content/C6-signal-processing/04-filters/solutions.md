---
title: 答案与解法
---

## 自我检测

::: answer chk:fltr-opening
1. $\omega = \frac{2\pi \cdot 1000}{44100} = 0.1425 = 0.0454\pi$.
2. 无。200 Hz 处的增益可以是任意值。
3. 增益被平方。因此阻带误差至多为$0.0001$，即 80 dB。在通带内增益介于$(1 - \delta_p)^2$和$(1 + \delta_p)^2$之间，所以误差至多为$2\delta_p + \delta_p^2$。
:::

::: answer chk:fltr-ideal
1. $h[0] = \frac13$，$h[1] = \frac{\sqrt3}{2\pi} = 0.2757$，$h[2] = \frac{\sqrt3}{4\pi} = 0.1378$和$h[3] = 0$。
2. 它返回自己的脉冲响应，在$\frac12$处抽头为$0$，在$\frac{\sin(\pi n/2)}{\pi n}$处为零。能量为$\frac{1}{2\pi} \int \lvert m \rvert^2 = \frac12$，是$\delta$能量的一半。
3. 理想滤波器不是因果的。一个稳定的、有间隙的非因果滤波器，其响应为$\max(0, 1 - \frac{2\lvert \omega \rvert}{\pi})$。它的图形由直线段组成，没有跳变。所以它的傅里叶系数至多为常数乘以$\frac{1}{n^2}$，并且属于$\ell^1$。
:::

::: answer chk:fltr-linear-phase
1. 它具有$M = 1$下的反对称性，因此属于类型 IV。在$\omega = 0$处的零点是必然的。
2. $M = 90$，因此是45个样本或$5.6$毫秒。
3. $(h * g)[M + N - n] = \sum_k h[M - k]\, g[N - (n - k)] = (h * g)[n]$。对于类型 IV，两个因子都变号，所以$h * h$是对称的。它有$2M + 1$个抽头，因此属于类型 I。
:::

::: answer chk:fltr-window
1. 窗函数在$\lvert n \rvert \le K$时为$1$，其他位置为$0$。它的变换是狄利克雷核，该公式说明部分傅里叶和是与这个核的卷积。
2. 过渡带大约变窄一半。衰减保持大致不变，因为它取决于$\beta$。
3. 由$\beta = 0.5842 \cdot 9^{0.4} + 0.07886 \cdot 9 = 2.117$和$\frac{22}{0.71785} = 30.6$得$M = 31$，所以共32个抽样点。
:::

::: answer chk:fltr-least-squares
1. 该盒子的平均值是$a_0 = \frac{\omega_c}{\pi}$。
2. $Q_{00} = \frac{2\pi}{3}$和$b_0 = \frac\pi3$，所以$a_0 = \frac12$。$Q_{11} = \frac\pi3 + \frac{\sqrt3}{4} = 1.4802$和$b_1 = \sin \frac\pi3 = 0.8660$，所以$a_1 = 0.5851$。
3. $W = 100$ 在阻带，$W = 1$ 在通带。使用这个权重时，阻带中的 $0.001$ 误差相当于通带中的 $0.01$ 误差。
:::

::: answer chk:fltr-equiripple
1. 最佳常数是$\frac32$，即最小值与最大值的平均数。误差$x - \frac32$在$-\frac32$处为$0$，在$\frac32$处为$3$。当$r = 1$时，两个点就足够了。
2. 这里$r = K + 1 = 4$，共有$r + 1 = 5$个符号交替的点。由@prop:fltr-lower-bound得$E \ge 0.1$。为了得到上界，我们需要$X$上的最大误差，它至少为$0.3$。
3. 点数较少时，不可能存在$r + 1$个交替点。当恰好有$r$个点时，多项式经过所有值，误差为$0$。点数少于$r$个时，存在无穷多个这样的多项式，唯一性不成立。
:::

::: answer chk:fltr-wiener
1. 平均值是$0$，且为$c_x[k] = \frac12 \cos \omega_0 k$。这不在$\ell^1$中，因此该序列在我们意义上没有密度。其所有能量集中在频率$\pm\omega_0$上。
2. 平方增益是$\cos^2 \frac\omega2$。因此密度在$1$处为$0$，在$0$处为$\pi$。
3. 每个频率处都有$\hat h = \frac14$。滤波器乘以$\frac14$，因为没有哪个频率比另一个好。
:::

::: answer chk:fltr-lms
1. $h_{n+1} = h_n + \mu(3 - h_n)$，所以$h_n = 3 - 3(1 - \mu)^n$。当$0 < \mu < 2$时，它趋向于$3$，且一步之后就有$\mu = 1$。
2. $R$的所有元素都是原来的4倍。将$\mu$除以$4$可得到相同的行为。
3. 抽头始终不变。矩阵$R$是$0$，因此它不是正定的，$h^*$也无法确定。
:::

## 练习题

::: solution exr:fltr-read
1. $\omega_p = 0.3\pi$和$\omega_s = 0.5\pi$。误差约为$\delta_p = 0.10$和$\delta_s = 0.05$。计算值为$0.1014$和$0.0507$，因此衰减为$25.9$dB。
2. 有7个极点：3个在通带，4个在阻带，误差符号交替变化。对于11个抽头$K = 5$和$r + 1 = 7$。因此由@thm:fltr-alternation可知，这是在通带权重$1$和阻带权重$2$下最优的滤波器。
:::

::: solution exr:fltr-one-two-one
$A(\omega) = 2 + 2 \cos \omega = 4 \cos^2 \frac\omega2$。该滤波器是I型，$M = 2$。增益为$4$、$2$和$0$。滤波器类型并不强制在$\pi$处取零：抽头$(1, 4, 1)$在该处的增益为$2$。
:::

::: solution exr:fltr-sixty-decibels
大小除以$10^{60/20} = 1000$，能量除以$10^6$。对于因子$50$，需要$20 \log_{10} 50 = 34.0$dB。
:::

::: solution exr:fltr-high-pass
1. $\hat g(\omega) = \sum_n h[n]\, e^{i\pi n} e^{-in\omega} = \hat h(\omega - \pi)$.
2. 对于实数列$h$，$g$在$\omega$处的增益等于$h$在$\pi - \omega$处的增益。因此通带为$[\pi - \omega_p, \pi]$，误差为$\delta_p$；阻带为$[0, \pi - \omega_s]$，误差为$\delta_s$。过渡带宽度不变。
3. 我们有 $g[M - n] = (-1)^{M-n} h[M - n] = (-1)^M (-1)^n h[n] = (-1)^M g[n]$。因此，型 I 变为型 I，型 II 变为型 IV。型 II 在 $\pi$处的强制零点移动到 $0$，这是型 IV 所必需的。
:::

::: solution exr:fltr-type-two
设$M = 2K + 1$。@eq:fltr-symmetric的第$n$项与第$M - n$项相等，且当$n = K - k$时$\frac M2 - n = k + \frac12$。因此$A(\omega) = \sum_{k=0}^{K} 2h[K - k] \cos (k + \frac12)\omega$。由
$$ \cos (k + \tfrac12)\omega + \cos (k - \tfrac12)\omega = 2 \cos k\omega \cos \tfrac\omega2 $$
每个$\cos (k + \frac12)\omega$都是$\cos \frac\omega2$乘以$\cos \omega$的多项式：当$k = 0$时，该多项式为$1$，该公式由情况$k - 1$推出情况$k$。和也有同样的形式。在$\omega = \pi$处，因子$\cos \frac\pi2$为$0$。
:::

::: solution exr:fltr-window
有限信号$w$的变换是有限和，因此我们可以将其与积分交换顺序：
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu) \sum_n w[n]\, e^{-in(\omega - \nu)}\, d\nu = \sum_n w[n]\, e^{-in\omega} \cdot \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu)\, e^{in\nu}\, d\nu . $$
由$\ell^2$中的反演公式，最后一个因子是$h[n]$，其和为$\hat g(\omega)$。为了交换顺序，我们利用了$w$是有限的。积分存在，因为$\hat h \in L^2(-\pi, \pi)$在有界区间上可积。
:::

::: solution exr:fltr-kaiser-eighty
$\beta = 0.1102 \cdot 71.3 = 7.857$和$\frac{72}{2.285 \cdot 0.05\pi} = 200.6$，所以$M = 201$，滤波器有202个抽头。I型需要偶数$M$，所以$M = 202$，有203个抽头。延迟是101个样本，即$12.6$毫秒。
:::

::: solution exr:fltr-two-taps
方程是$2h[0] + 0.9\, h[1] = 1$和$0.9\, h[0] + 2h[1] = 0.9$。行列式为$4 - 0.81 = 3.19$，所以$h[0] = \frac{2 - 0.81}{3.19} = 0.3730$和$h[1] = \frac{1.8 - 0.9}{3.19} = 0.2821$。由@eq:fltr-error-tap得误差为$h[0] = 0.3730$。一个抽头时有$2h[0] = 1$，误差为$\frac12$。
:::

::: solution exr:fltr-predict
1. 对于$k \ge 0$有$g[k] = c_x[k + 2] = 0.81\, c_x[k]$。因此$h = (0.81, 0, \dots, 0)$满足这些方程。矩阵$(0.9^{\lvert j - k \rvert})$是正定的，因为每个$x[n]$都包含新的数值$\sqrt{0.19}\, w[n]$，它与所有先前的值都不相关。所以任何非零系数的组合，其均方都不为$0$。误差是$1 - 0.81^2 = 0.3439$。
2. 对于$d[n] = x[n+1]$，当$0 \le k < L$时有$g[k] = c_x[k+1] = 0.9\, c_x[k]$。对于$d[n] = x[n]$，右边是$c_x[k]$。矩阵相同，因此所有抽头都乘以$0.9$。
3. 设$h$为$x[n]$的抽头，因此$e = 1 - \sum_k h[k]\, c_x[k]$。预测误差是$1 - \sum_k 0.9\, h[k] \cdot 0.9\, c_x[k] = 1 - 0.81(1 - e) = 0.19 + 0.81\, e$。当$L = 2$时，这为$0.19 + 0.81 \cdot 0.37304 = 0.4922$。
:::

::: solution exr:fltr-two-intervals
设$c = \cos \frac\pi4 = \frac{\sqrt2}{2}$。在$x = \cos \omega$中，两个频带是$[c, 1]$（我们希望$1$）和$[-1, -c]$（我们希望$0$）。尝试$p(x) = \frac12 + ax$。在$c$和$1$处的误差分别是$\frac12 - ac$和$\frac12 - a$。当$a = \frac{1}{1 + c} = 2 - \sqrt2 = 0.5858$时，它们符号相反，大小为$\frac32 - \sqrt2 = 0.0858$。误差在每个区间上是线性的。它在$-1, -c, c, 1$处取值为$+, -, +, -$的倍数，因此4个点处符号交替。对于次数$1$，三个点就足够了，由@thm:fltr-alternation可知$p$是最优的。抽头是$(\frac a2, \frac12, \frac a2)$，其中$\frac a2 = 0.2929$。

截断的理想滤波器有$p(x) = \frac12 + \frac2\pi x$，在$x = 1$处的误差为$\frac2\pi - \frac12 = 0.137$。
:::

::: solution exr:fltr-least-squares
1. 将$W(A - D)^2 = WA^2 - 2WDA + WD^2$与$A = \sum_k a_k \cos k\omega$相乘，并进行积分。所有积分都存在，因为$W$和$D$有界。
2. $a^{\mathsf T} Q a = \int_0^\pi W A^2\, d\omega \ge 0$。如果它为$0$，那么在$W > 0$的点集上几乎处处有$WA^2 = 0$，所以在几乎每个点上$A = 0$。这个点集具有正测度，因此$A$在$[0, \pi]$中有无穷多个零点。但$A(\omega) = p(\cos \omega)$，其中$p$是多项式，且$\cos$在$[0, \pi]$上是一一对应的。所以$p = 0$。多项式$T_0, \dots, T_K$线性无关，因此$a = 0$。如果只在一点处$W \ne 0$，所有积分都为$0$，且$Q = 0$。
3. $Q$是对称且正定的，因此是可逆的。设$Qa^* = b$。则
$$ J(a) = (a - a^*)^{\mathsf T} Q (a - a^*) - b^{\mathsf T} a^* + \int_0^\pi W D^2\, d\omega . $$
第一项在$a \ne a^*$时为正，在$0$时为$a = a^*$。
:::

::: solution exr:fltr-lower-bound
设$m = \min_i \lvert e(x_i) \rvert > 0$，并假设$E < m$。取最佳多项式$q$，误差为$e_q = W(f - q)$，且$\lVert e_q \rVert = E < m$。则$e - e_q = W(q - p)$。在$x_i$处有$\lvert e_q(x_i) \rvert < \lvert e(x_i) \rvert$，所以$e(x_i) - e_q(x_i)$与$e(x_i)$同号，且不为$0$。因为$W > 0$，多项式$q - p$在$x_0 < \dots < x_r$处符号交替。由介值定理，它在$r$个区间$(x_{i-1}, x_i)$中的每一个内都有一个零点。零点可能落在$X$的空隙中，但这没关系，因为$q - p$在整个$\mathbb{R}$上有定义。次数不超过$r - 1$且有多于$r$个零点的多项式是$0$。这与它在$x_i$处的非零值矛盾。所以$m \le E$。
:::

::: solution exr:fltr-wiener-infinite
1. $u[n]$和$v[n]$是$x[k]$和$w[k]$的有限组合在均方意义下的极限。因此$\mathbb{E}\, [u[n]\, \overline{v[n]}] = 0$，差的均方为$\mathbb{E}\, \lvert u[n] \rvert^2 + \mathbb{E}\, \lvert v[n] \rvert^2 = c_u[0] + c_v[0]$。由@eq:fltr-filtered-density得$S_u = \lvert 1 - \hat h \rvert^2 S_x$和$S_v = \lvert \hat h \rvert^2 S_w$。$c[0]$是密度的均值，所以误差是
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \big( \lvert 1 - \hat h \rvert^2 S_x + \lvert \hat h \rvert^2 S_w \big)\, d\omega . $$
2. 将$S = S_x + S_w > 0$和$q = \frac{S_x}{S}$相加，结果为实数。左边是$S \lvert \hat h \rvert^2 - 2 S_x \operatorname{Re} \hat h + S_x$，右边是$S \lvert \hat h \rvert^2 - 2 S q \operatorname{Re} \hat h + S q^2 + S_x (1 - q)$。这里$Sq = S_x$和$Sq^2 = S_x q$，因此两边相等。
3. 函数$S$的傅里叶系数为$c_x[-n] + c_w[-n]$，其绝对值之和有限，且它从不为$0$。由@thm:gelf-wiener，$\frac1S$有一同类级数。乘积$S_x \cdot \frac1S$是$\ell^1$中两个序列卷积的变换，所以它是$\hat h_0$的，且$h_0 \in \ell^1$。对于$h = h_0$，@eq:fltr-complete-square的第一项为$0$，误差是@eq:fltr-wiener-response中的第二个积分。对于任何其他$h \in \ell^1$，连续函数$S \lvert \hat h - \hat h_0 \rvert^2$并非处处为$0$，所以其积分是正的。
:::

::: solution exr:fltr-step-bound
1. $R = \begin{pmatrix} 1 & 0.9 \\ 0.9 & 1 \end{pmatrix}$有特征值$1.9$，特征向量为$(1, 1)$；另有特征值$0.1$，特征向量为$(1, -1)$。该上界为$\mu < \frac{2}{1.9} = 1.053$。
2. $1.9\mu - 1 = 1 - 0.1\mu$时，$\lvert 1 - 1.9\mu \rvert$和$\lvert 1 - 0.1\mu \rvert$中较大的那个最小，因此$\mu = 1$。每一步的因子是$0.9$。由$0.9^n \le \frac{1}{1000}$得$n \ge 65.6$，所以66步。
3. 然后$R = I$，一步之后平均误差为$0$，此时$\mu = 1$。由@eq:fltr-lms-square可知这步不可行：当$L = 2$时，均方需要$\mu < \frac12$。第二部分同样存在此警告。
:::

::: hint exr:fltr-parks-mcclellan
对于类型 II，写$A(\omega) = \cos \frac\omega2 \cdot p(\cos \omega)$。加权误差是$W(D - A) = W \cos \frac\omega2 \cdot \big( \frac{D}{\cos(\omega/2)} - p \big)$。在阻带$D = 0$上，频率$\pi$处的新权重为$0$，必须将它从网格中排除。对于74个抽头，多项式$p$的次数为$36$。将衰减与窗函数的$59.26$ dB进行比较。
:::

::: hint exr:fltr-lms-square
1. $e[n] = v[n] - u_n^{\mathsf T} x_n$，且$u_n$与$x_n$和$v[n]$无关。当有@eq:fltr-lms-floor时，极限为$\sigma^2 \big( 1 + \frac{\mu L}{2 - (L+2)\mu} \big)$。对于较小的$\mu$，附加的分数约为$\frac{\mu L}{2}$。
2. 写出$u_{n+1} u_{n+1}^{\mathsf T}$，取平均，并舍去含$\mu^2$及四个因子$x$的项。方程的解是$C = \frac{\mu\sigma^2}{2} I$，因此附加误差是$\frac{\mu\sigma^2}{2} \operatorname{tr} R$。由于$R$是正定矩阵，解是唯一的。
3. 选取$\mu \operatorname{tr} R$接近$0.1$，并在启动后的许多步中取平均。
:::

::: solution exr:fltr-exchange-run
程序是`examples/C6/filters/exchange.go`。衰减分别为$33.44$、$58.01$和$60.99$ dB，交替极值个数为18、34和36。这比@thm:fltr-alternation对63和67个抽头提出的要求多一个。步数取决于网格和第一个参考，大约十步或更少。除中间抽头外，从中间起每隔一个抽头都是$0$（除舍入误差外）。对33个抽头来说，这意味着两个端点抽头为$0$。@ex:fltr-equiripple用频带的对称性解释了这一点。
:::

::: solution exr:fltr-lean
```lean
import Mathlib

theorem fltr_geometric (x : ℝ) (h : |x| < 1) :
    HasSum (fun n : ℕ => x ^ n) (1 / (1 - x)) := by
  have s : Summable (fun n : ℕ => x ^ n) :=
    summable_geometric_of_abs_lt_one h
  have t : ∑' n : ℕ, x ^ n = 1 / (1 - x) := by
    rw [tsum_geometric_of_abs_lt_one h, one_div]
  exact t ▸ s.hasSum
```

`HasSum f s`指出级数收敛，且其和为$s$。Mathlib将和写作$(1 - x)^{-1}$，而`one_div`改变了其形式。
:::
