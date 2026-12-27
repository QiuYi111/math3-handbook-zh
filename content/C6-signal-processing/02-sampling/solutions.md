---
title: 答案与解法
---

## 自我检测

::: answer chk:smpl-opening
1. 它们是以 kHz 为单位的数$|1 - 8j|$和$1 + 8j$：$1, 7, 9, 15, 17, 23, 25$。
2. $49 - 2 \cdot 24 = 1$，且这在$(-12, 12]$中。轮子似乎向前转动，每秒一圈。
:::

::: answer chk:smpl-spectrum
1. 由$\pm 5000$平移得到的副本从$5000 - 3000 = 2000$向外延伸。因此，在$2000 \le |\xi| \le 2500$上求和可能出错。
2. $\sum_n (-1)^n e^{-\pi n^2} = \sum_k e^{-\pi(k + 1/2)^2}$。其值为$0.9136$。在右侧，两项就足够了，$2e^{-\pi/4} = 0.9119$，接下来的两项又加上$0.0017$。
:::

::: answer chk:smpl-space
1. 函数$\operatorname{sinc}(t)$和$\operatorname{sinc}(t - 3)$正交，所以第一个积分是$0$。对于$F = 2$和$n = 0$，$\sqrt2 \operatorname{sinc}(2t)$的范数是$1$，所以第二个积分是$\frac12$。
2. 两者都是$0$。这里两个误差相等，尽管没有使用滤波器。
:::

::: answer chk:smpl-oversampling
1. 是的。对奇数$n$而言，$|\operatorname{sinc}(\frac n2)| = \frac{2}{\pi|n|}$ 的大小之和是无穷的。大小为$\varepsilon$、符号为$\operatorname{sinc}(\frac n2)$的误差会无界地累积。在@thm:smpl-missing的证明中采用更光滑的$\hat g$可以修复这一问题。
2. 当$E$是无穷集时，函数$V$不再是多项式乘以一个因子。它可以在整个集合$\frac\pi\lambda < |\omega| \le \pi$上取值为$0$，而不需要$v = 0$。例如，令$E$为所有整数，$v$为$f$的采样值。
:::

::: answer chk:smpl-hold
1. 在$kF$的倍数处，其中$k \ne 0$。常数仍为同一个常数，而它的频率$0$的所有副本都落在该因子的零点上。
2. 它被除以$4$。
:::

::: answer chk:smpl-quantization
1. 步长是$\frac{2}{4096} = 0.000488$伏，最大误差是它的一半，即$0.000244$伏。
2. 没有抖动时，输出为$0$，误差总是$-0.3\, \Delta$。减去抖动后，误差在$(-\frac\Delta2, \frac\Delta2]$上均匀分布。
:::

::: answer chk:smpl-sigma-delta
1. 比特是$1, 1, -1, 1, 1, 1, -1, 1$，对应的状态为$-\frac12, -1, \frac12, 0$，然后再次重复同样的内容。均值为$\frac{6 - 2}{8} = \frac12$。
2. 每一步都给状态加上$x[n] - q[n] \ge 1.1 - 1 = 0.1$。因此，状态会无界地增长。一位比特每步最多只能抵消$1$。
:::

::: answer chk:smpl-irregular
1. $B = 10$，且$\frac aB = 3$是整数，所以采样率是$20$kHz。由于$33 - 40 = -7$，该音调折叠到$7$kHz。
2. 函数$h - h(t_j)$在长度不超过$\delta$的区间左端会取$0$。反射后区间长度变为$2\delta$，因此因子会是$2\delta W$。该方法需要小于$\frac{1}{2W}$的间隙。
:::

::: answer chk:smpl-rate
1. $\cos(\frac{3\pi \cdot 2n}{4}) = \cos(\frac{3\pi n}{2}) = \cos(\frac{\pi n}{2})$。该音调会折叠，因为$\frac{3\pi}{4} > \frac\pi2$。
2. $\frac{32000}{48000} = \frac23$，所以$L = 2$且$M = 3$。带宽终止于$24000$和$16000$ Hz 中较小的那个，即$16000$ Hz。
:::

## 解答

::: solution exr:smpl-five-thousand
这里$r = 5000 > 4000$，所以$\nu_0 = 3000$且$s = -1$。你听到$3000$ Hz，这些样本是$-\sin(2\pi \cdot 3000\, t)$的样本。对于$n = 0, 1, 2$，两个列表都是$0$，$\sin(\frac{5\pi}{4}) = -\sin(\frac{3\pi}{4}) = -0.7071$和$\sin(\frac{5\pi}{2}) = -\sin(\frac{3\pi}{2}) = 1$。
:::

::: solution exr:smpl-eighty-decibels
我们需要$6.0206\, B + 1.7609 \ge 80$，所以$B \ge 12.995$。这给出$B = 13$，比值为$6.0206 \cdot 13 + 1.7609 = 80.03$ dB。
:::

::: solution exr:smpl-every-second
1. $w[n] = \frac12(1 + (-1)^n)$，且$(-1)^n = e^{-i\pi n}$。所以变换是$\frac12 \sum_n x[n]\, e^{-in\omega} + \frac12 \sum_n x[n]\, e^{-in(\omega + \pi)}$。
2. 第二项是$0$对于$|\omega| < \frac\pi2$的情形，因为此时$\omega + \pi$到每一个$2\pi$的倍数的距离都大于$\frac\pi2$。增益为$2$的理想滤波器在$|\omega| < \frac\pi2$处还原出$\hat x(\omega)$，其余地方增益为$0$。
:::

::: solution exr:smpl-radio-band
$B = 20$和$\frac aB = 4.4$，所以$m = 4$。速率是$\frac{2 \cdot 108}{5} = 43.2$MHz，对应从$\frac45 \cdot 108 = 86.4$到$108$MHz的更宽频段。由于$100 - 2 \cdot 43.2 = 13.6 < 21.6$，该电台下移至$13.6$MHz。
:::

::: solution exr:smpl-folding
*第一部分.* $2\pi(\nu - jF)\frac nF = 2\pi\nu\frac nF - 2\pi jn$。余弦函数的周期是$2\pi$，且为偶函数。

*第二部分.* 设$q = \lfloor \nu/F \rfloor$，所以$\nu = qF + r$。若$r \le \frac F2$，取$j = q$，则$|\nu - jF| = r$。若$r > \frac F2$，取$j = q + 1$，则$|\nu - jF| = F - r < \frac F2$。因此$\nu_0$具有我们想要的形式。

设$|\nu - jF|$和$|\nu - kF|$均在$[0, \frac F2]$中且满足$j \ne k$。由三角不等式得$F \le |j - k| F \le |\nu - jF| + |\nu - kF| \le F$。因此等号处处成立，两个数均为$\frac F2$。故该值是唯一的，即使两个整数$j$产生它也是如此。值$0$仅属于一个$j$。

*第三部分.* 若$r \le \frac F2$，则$\nu = qF + \nu_0$，且$\sin(2\pi\nu\frac nF) = \sin(2\pi qn + 2\pi\nu_0\frac nF) = \sin(2\pi\nu_0\frac nF)$。若$r > \frac F2$，则$\nu = (q + 1)F - \nu_0$，同样的步骤给出$\sin(-2\pi\nu_0\frac nF)$。当$\nu_0 = 0$时，所有值都是$0$；当$\nu_0 = \frac F2$时，它们都是$\sin(\pi n) = 0$。

*第四部分.* 取 $n = 1$。角度 $\frac{2\pi\nu_0}{F}$ 在 $[0, \pi]$ 中，其中余弦是严格递减的。因此不同的 $\nu_0$ 会得到不同的样本。
:::

::: solution exr:smpl-folded-phase
1. 由@prop:smpl-folding的证明可知，$2\pi\nu\frac nF = 2\pi s\nu_0\frac nF$加上$2\pi$的倍数得$\cos(2\pi\nu\frac nF + \varphi) = \cos(2\pi s\nu_0\frac nF + \varphi) = \cos(2\pi\nu_0\frac nF + s\varphi)$，因为余弦是偶函数且$s = \pm1$。利用$\varphi = -\frac\pi2$可知左边是正弦，右边是$\cos(2\pi\nu_0\frac nF - s\frac\pi2) = s\sin(2\pi\nu_0\frac nF)$。
2. 第二个正弦波的样本就是$-\sin(2\pi \cdot 3000\, t)$的样本。和信号的所有样本都是$0$，尽管声音很响。
3. 样本为$\cos(\pi n + \varphi) = (-1)^n \cos\varphi$。它们只能给出$\cos\varphi$，没有更多信息。特别地，$\varphi$和$-\varphi$的样本看起来相同，而$\varphi = \frac\pi2$给出静音。
:::

::: solution exr:smpl-hold
1. 变换为$\int_{n/F}^{(n+1)/F} e^{-2\pi it\xi} \, dt$。区间中点是$\frac{n + 1/2}{F}$，所以该值是$e^{-2\pi i(n + 1/2)\xi/F}$乘以$\int_{-1/(2F)}^{1/(2F)} e^{-2\pi it\xi} \, dt = \frac1F \operatorname{sinc}(\frac \xi F)$。乘以$x[n]$再相加。$L^1$范数之和为$\frac1F \sum_n |x[n]| < \infty$，因此可以逐项相加各变换。$x[n]\, e^{-2\pi in\xi/F}$之和为$\hat x(\frac{2\pi\xi}{F})$。
2. 函数$\Lambda(s)$在$|s| \le 1$上为$1 - |s|$，其余处为$0$。该和在$\frac nF$处取值为$x[n]$，其间是线性的，因此它是一个$Lx$。$\Lambda$的变换为$\operatorname{sinc}(\xi)^2$，$\Lambda(Ft - n)$的变换为$\frac1F e^{-2\pi in\xi/F} \operatorname{sinc}(\frac \xi F)^2$。同前相加。
3. 由于$a < t < b$，因子$(t - a)(t - b)$不为$0$，且$c$存在。函数$\varphi$在$a$、$t$和$b$处都等于$0$。由罗尔定理，$\varphi'$在$(a, t)$内有一个零点，在$(t, b)$内也有一个零点，因此$\varphi''$在两者之间有一个零点$\tau$。在$[a, b]$上，$\varphi'' = f'' - 2c$，所以$c = \frac12 f''(\tau)$。因此
$$ |f(t) - Lx(t)| = \frac12 |f''(\tau)|\, (t - a)(b - t) \le \frac M2 \cdot \frac{1}{4F^2} = \frac{M}{8F^2} , $$
因为乘积$(t - a)(b - t)$在区间中点处最大。
:::

::: solution exr:smpl-lost-sample-three
1. 由@eq:smpl-one-lost，$f(0) = \frac12 \sum_{n \ne 0} \operatorname{sinc}(\frac n3) f(n)$。该因子在$3$的倍数处为$0$，所以这些样本不计入。
2. 该函数具有正确的带宽，因为$\operatorname{sinc}(\frac t6)^2$的变换在$[-\frac16, \frac16]$上是三角形。

| $n$ | 1 | 2 | 4 | 5 |
| --- | --- | --- | --- | --- |
| $\operatorname{sinc}(\frac n3)$ | 0.8270 | 0.4135 | -0.2067 | -0.1654 |
| $f(n)$ | 0.9119 | 0.6839 | 0.1710 | 0.0365 |

$n$与$-n$相等，因此因子$\frac12$可以约去。含有$|n| \le 2$的项得到$0.7541 + 0.2828 = 1.0369$，含有$|n| \le 5$的项得到$0.9955$。精确值为$1$。
:::

::: solution exr:smpl-downsampling
这些级数绝对收敛，因此我们可以改变其求和顺序：
$$ \frac1M \sum_{j=0}^{M-1} \hat x\Big( \frac{\omega + 2\pi j}{M} \Big) = \sum_k x[k]\, e^{-ik\omega/M} \cdot \frac1M \sum_{j=0}^{M-1} e^{-2\pi ijk/M} . $$
若$M$整除$k$，则内层求和的每一项都是$1$，平均值为$1$。若不整除，则这是公比为$z = e^{-2\pi ik/M} \ne 1$、且满足$z^M = 1$的等比和，因此它为$\frac{z^M - 1}{z - 1} = 0$。最后只剩下$k = Mn$，结果为$\sum_n x[Mn]\, e^{-in\omega}$。

以例$\hat x(\omega) = \frac{1}{1 - ae^{-i\omega}}$为例。代入$z = e^{-i\omega/2}$。公式得出$\frac12 \big( \frac{1}{1 - az} + \frac{1}{1 + az} \big) = \frac{1}{1 - a^2z^2} = \frac{1}{1 - a^2e^{-i\omega}}$。这是$x[2n] = (a^2)^n$的变换，正如所料。
:::

::: solution exr:smpl-exchange-rates
左边在$n$处是$(\uparrow_L x)[Mn]$。它在$L$整除$Mn$时是$x[\frac{Mn}{L}]$，否则是$0$。右边在$L$整除$n$时是$(\downarrow_M x)[\frac nL] = x[\frac{Mn}{L}]$，否则是$0$。如果$L$和$M$没有大于$1$的公因数，则$L$整除$Mn$当且仅当它整除$n$，两边相等。

设$d > 1$同时整除两者，并取$n = \frac Ld$。则$L$整除$Mn = \frac Md L$但不整除$n$。左边是$x[\frac Md]$，右边是$0$。因此对某个$x$，两边不同。当$L = M = 2$时，左边是$x$，右边是$x$，且$0$在所有奇数时刻都出现。
:::

::: solution exr:smpl-sigma-delta-state
1. 设 $v = u[n-1] + x[n]$。则 $|v| \le 2$。若 $0 \le v \le 2$，则 $q[n] = 1$ 且 $u[n] = v - 1 \in [-1, 1]$。若 $-2 \le v < 0$，则 $q[n] = -1$ 且 $u[n] = v + 1 \in [-1, 1)$。由 $u[0]$ 归纳可得，这证明了引理的第一部分。
2. 设 $y = u[n] - x[n]$，因此 $|y| \le 2$。我们需要 $u[n-1] = y + q[n]$。若 $y \ge 0$，则取 $q[n] = -1$；若 $y < 0$，则取 $q[n] = 1$。在两种情况下均有 $|u[n-1]| \le 1$，如同第一部分一样，并有 $u[n] = u[n-1] + x[n] - q[n]$。从 $u[0]$开始，依次经过 $n = 0, -1, -2, \dots$。这给出了 $n \le 0$的所有状态和比特。
3. 由构造$u[n-1] + x[n] = u[n] + q[n]$。若$q[n] = 1$，则至少为$0$，正如规则所要求。若$q[n] = -1$，则为$u[n] - 1$，除非$u[n] = 1$，否则为负数。因此唯一例外是$u[n] = 1$。然后$v = 0$，规则取位$1$，但逆向步骤取$-1$。引理与@thm:smpl-sigma-delta仅使用状态方程，因此该例外无害。
:::

::: solution exr:smpl-nyquist-loss
1. 任取数$c_n$，其中$n \in E$。函数$\sum_{n \in E} c_n \operatorname{sinc}(Ft - n)$是带限的，带宽为$[-\frac F2, \frac F2]$。它的样本在$n \in E$时为$c_n$，对其他$n$为$0$。把它加到$f$上。已知的样本不变，丢失的样本可以改变任意量。
2. 由于$f$可积，$\hat f$连续。它在几乎每一个$|\xi| > \frac F2$上满足$0$，因此由连续性得$\hat f(\frac F2) = 0$。由于样本的大小之和有限，$\hat x$也连续。由@thm:smpl-spectrum的第2部分可知，$\hat x(\omega) = F\hat f(\frac{F\omega}{2\pi})$在几乎每一个$\omega \in [-\pi, \pi]$上成立，因而对每一个这样的$\omega$都成立。在$\omega = \pi$处，这给出$\sum_n x[n](-1)^n = 0$。若丢失一个样本，解此方程求出该样本。
3. 这个函数是
$$ \frac{\sin \pi t}{\pi} \Big( \frac1t - \frac{1}{t - 1} \Big) = -\frac{\sin \pi t}{\pi t(t - 1)} . $$
它是连续的，并且衰减如$\frac{1}{t^2}$，因此是可积的。它在速率$1$下采样，于$n = 0$和$n = 1$处为$1$，其余位置为$0$，其带符号之和为$(-1)^n$，结果为$0$，正如所必需的那样。因此，该函数与函数$0$在所有$n$处一致，除了$0$和$1$。
:::

::: solution exr:smpl-constant-input
1. 所有结果都相同，因此$Q(x) = m\Delta$对于$\theta < \frac12$和$(m + 1)\Delta$是$\theta \ge \frac12$。它仅对$\theta = 0$等于$x$。增加测量次数无济于事。
2. 令$U = \frac D\Delta + \frac12$，它在$[0, 1)$上均匀分布。则$Q(x + D) = \Delta\lfloor m + \theta + U \rfloor = \Delta(m + \lfloor \theta + U \rfloor)$。最后一个取整为$1$当且仅当$U \ge 1 - \theta$，其概率为$\theta$，否则为$0$。因此均值为$\Delta(m + \theta) = x$，方差为$\theta(1 - \theta)\Delta^2$。
3. $N$个输出的均值的方差为$\frac{\theta(1 - \theta)\Delta^2}{N} \le \frac{\Delta^2}{4N}$，仅当$\theta = \frac12$时取等号。标准差至多为$\frac{\Delta}{2\sqrt N}$，所以$N = 2500$。减去抖动后，方差对每个$x$都是$\frac{\Delta^2}{12N}$，而$\frac{10000}{12} = 833.3$给出$N = 834$。
:::

::: solution exr:smpl-bad-folding
1. 函数$\psi(\xi - k)$在$[k - \frac12, k + \frac12]$之外为$0$。因此，对于$k \ge 1$，$f_M$的变换在$[-\frac12, \frac12]$上（除一个零测集外）为$0$，且$P_1 f_M = 0$。这$M$块互不重叠，所以$\lVert f_M \rVert^2 = M\lVert \psi \rVert^2$。
2. 设函数$g$满足$\hat g = \psi$。则$f_M(t) = g(t) \sum_{k=1}^{M} e^{2\pi ikt}$，且对整数$n$有$f_M(n) = M g(n)$。由于$g \in \mathcal{B}_1$，其采样级数为$g$。因此$Sf_M = Mg$，其范数为$M\lVert \psi \rVert$。
3. $f_M$与$Mg$的谱不重叠，因此
$$ \lVert f_M - Sf_M \rVert^2 = M\lVert \psi \rVert^2 + M^2\lVert \psi \rVert^2 = (1 + M)\, \lVert f_M \rVert^2 . $$
$M$块折叠到同一位置，在那里相加的是它们的振幅，而不是能量。对于实函数，使用$k = \pm1, \dots, \pm M$和实的偶函数$\psi$。此时因子为$\sqrt{1 + 2M}$。
:::

::: hint exr:smpl-second-order
1. $u[n] = v[n] - v[n-1]$。取它在$n$处与在$n - 1$处的差。
2. 分部求和两次，分别使用$h = \frac1\lambda$和$G_n = g_1(Wt - nh)$。二阶差分$G_n - 2G_{n+1} + G_{n+2}$是$g_1''$与高度为$h$、长度为$2h$的区间上的三角形的积分。对所有$n$把这些三角形加起来得到常数$h$。因此，这些量之和至多为$h\int |g_1''|$。级数前的系数$\frac1\lambda$给出第二个$h$。
3. 把点对$(u[n], v[n])$看作平面上的点。只要比特不变且输入恒定，该点就沿抛物线移动。先借助常量输入的程序，寻找一个任何一步都不会离开的区域。
:::

::: hint exr:smpl-landau
设$A$是保持$T$中频率、在长度为$R$的区间$I$上保留时间，再保持$T$中频率的算子。它的迹是$|T|R$。证明其特征值的平方和等于$|T|R$减去一个相对于$R$很小的项。因此大约有$|T|R$个特征值接近$1$，而几乎所有其他特征值都接近$0$。如果在$I$附近取的采样时刻少于接近$1$的特征值的个数，则这些特征函数的某个组合在所有这些时刻上都为$0$。它的能量几乎全部集中在$I$，而样本的平方和很小，因为这些时刻至少相距$d$。这与稳定性矛盾。
:::

::: solution exr:smpl-sigma-delta-run
程序在`examples/C6/sampling/sigmadelta.go`中，@sec:smpl-sigma-delta中的表格给出了结果：$0.2126$、$0.0832$、$0.0264$、$0.0081$和$0.0051$。另一个时间网格$t$会改变最后一位数字。只取每个样本的符号而不保留记忆时，误差为$1.2207$、$1.2133$、$1.2113$、$1.2108$和$1.2105$。当速率增大时，这些误差不会变小。这时这些比特描述的函数在$f \ge 0$处取$1$，在其他地方取$-1$，它已经忘记了$f$有多大。
:::

::: solution exr:smpl-lean
```lean
import Mathlib

theorem smpl_sinc_le_one (x : ℝ) : |Real.sinc x| ≤ 1 :=
  Real.abs_sinc_le_one x

theorem smpl_sinc_zero : Real.sinc 0 = 1 :=
  Real.sinc_zero

theorem smpl_sinc_int (n : ℤ) (hn : n ≠ 0) : Real.sinc (Real.pi * n) = 0 := by
  have h : Real.pi * n ≠ 0 :=
    mul_ne_zero Real.pi_ne_zero (Int.cast_ne_zero.mpr hn)
  rw [Real.sinc_of_ne_zero h, mul_comm, Real.sin_int_mul_pi, zero_div]
```

Mathlib 从$|\sin x| \le |x|$证明了第一个界。第三个命题在远离$0$处使用了`Real.sinc`的定义。
:::
