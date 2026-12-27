---
title: 答案与解法
---

## 自我检测

::: answer chk:fwrk-examples
1. $\frac{\pi}{3} \cot \frac{\pi}{3} = \frac{\pi}{3\sqrt3} = 0.60460$。边长为$s$的三角形有$L = 3s$和$A = \frac{\sqrt3}{4} s^2$，所以再次得到$4\pi A/L^2 = \frac{\pi\sqrt3}{9} = 0.60460$。
2. 三人：$0.41421$、$0.24264$和$0.07107$。
3. 只有$\hat f(\pm 1) = \frac12$非零，因此$u(\theta, t) = e^{-t} \cos\theta$。
:::

::: answer chk:fwrk-wirtinger
1. $\lVert \sin 2\theta \rVert_2^2 = \frac12$和$f' = 2 \cos 2\theta$有$\lVert f' \rVert_2^2 = 2$。所以$\frac12 \le 2$，且范数之比是$\frac12$。
2. 它的期望是$1$，不是$0$。事实上$\lVert f \rVert_2^2 = 1 + \frac12$大于$\lVert f' \rVert_2^2 = \frac12$。
3. 当$\ell = 1$为常数时，该常数是$\frac{1}{4\pi^2}$。
:::

::: answer chk:fwrk-isoperimetric
1. 只有$c_{-1} = 1$非零，因此$\mathcal{A}(z) = \pi \cdot (-1) \cdot 1 = -\pi$。这条曲线是单位圆顺时针运行，符号记录了方向。
2. $z = (1 + \varepsilon) \cos\theta + i (1 - \varepsilon) \sin\theta$，其半轴为$1 + \varepsilon$和$1 - \varepsilon$。@eq:fwrk-area给出$\pi (1 - \varepsilon^2)$，它是半轴乘积的$\pi$倍。
3. 在步骤$n(n - 1) \ge 0$中，对于$0 < n < 1$，乘积会是负数。没有整数严格位于$0$和$1$之间。
:::

::: answer chk:fwrk-weyl
1. 各项只取 $0, 0.1, \dots, 0.9$ 模 $1$ 的十个值。区间 $[0.01, 0.1)$ 的长度为 $0.09$，但其中没有包含任何项，因此比例为 $0$。
2. 使用 @thm:fwrk-weyl-criterion 的条件（3）。$x_n + c$ 的平均值是 $x_n$ 乘以 $e^{2\pi i k c}$，其绝对值为 $1$，因此它们仍然趋于 $0$。
3. $\log_{10} 3 = 0.47712 \le 0.50515 < 0.60206 = \log_{10} 4$，所以这个数字是 $3$。确实 $2^5 = 32$。
:::

::: answer chk:fwrk-heat
1. 这里 $\hat f(0) = 2$ 和 $\hat f(\pm 1) = \pm \frac{1}{2i}$，所以 $u = 2 + e^{-t} \sin\theta$。它趋近于均值 $2$。
2. 在$u$的内部极大值点处，我们仅得到$u_t \ge 0$和$u_{\theta\theta} \le 0$。当$u_t = u_{\theta\theta}$同时为零时，这与之相符，因此无矛盾。项$-\varepsilon t$使$v_t - v_{\theta\theta} = -\varepsilon$严格为负。
:::

::: answer chk:fwrk-heat-kernel
1. $\hat H_t(n) = e^{-n^2 t}$. 由@thm:fser-convolution可知，$H_s * H_t$的系数为$e^{-n^2 s} e^{-n^2 t} = e^{-n^2 (s + t)}$。两边具有相同的系数且连续，因此由@thm:fser-uniqueness可知二者相等。
2. 证明中使用了$1 - \cos\theta \ge 1 - \cos\delta$来处理尾部，并舍去了$|\theta| < \delta$上的积分。这两步都需要非负被积函数。它们还给出了$|H_t|$的尾部，正如@def:fejr-good-kernel所要求的，但这只是因为$|H_t| = H_t$。
3. $\cos 2\theta$的$\pm 2$项系数为$\frac12$，因此$H_t * f = e^{-4t} \cos 2\theta$。
:::

::: answer chk:fwrk-nowhere
1. 由@eq:fwrk-vallee-poussin与$N = 2$，得$\hat T_2(n) = 1$对于$|n| \le 3$，然后$\frac23$，$\frac13$和$0$对于$|n| = 4, 5, 6$，以及$0$以上。所以$T_2(0) = \sum_n \hat T_2(n) = 7 + 2 = 9$。由@prop:fejr-fejer-formula、$F_N(0) = N + 1$和$2 F_5(0) - F_2(0) = 12 - 3 = 9$。
2. 频率$m$满足$b^n < |m| < 2b^n$。函数$g$的级数在那里没有对应的频率，因为$b^{n+1} \ge 2b^n$。所以这些频率只在零系数处相遇。
3. 两个界$C_1 (1 + b) n (ab)^{-n}$和$2 C_1 n (ab)^{-n}$都在增大，并不产生矛盾。N3 表明，此时导数列一致收敛，且$W$在每一点都可导。
:::

## 解法

::: solution exr:fwrk-ellipse
1. $2 \cos\theta + i \sin\theta = \frac32 e^{i\theta} + \frac12 e^{-i\theta}$，所以$c_1 = \frac32$，$c_{-1} = \frac12$，其他系数是$0$。然后$A = \pi (\frac94 - \frac14) = 2\pi$。
2. $\frac{1}{2\pi} \int |z'|^2 = \frac94 + \frac14 = \frac52$。由柯西-施瓦茨不等式，$L = \int |z'| \le \sqrt{2\pi} \big( \int |z'|^2 \big)^{1/2} = 2\pi \sqrt{5/2} = 9.93459$。要取等号，需要速率不变，但$|z'|^2 = 4 \sin^2\theta + \cos^2\theta$是变化的。
3. $4\pi A/L^2 = 8\pi^2/9.68845^2 = 0.84117$位于$1$之下，正如@thm:fwrk-isoperimetric所述。
:::

::: solution exr:fwrk-third
这些数$e^{2\pi i k n/3}$以周期$3$在$n$中重复。若$3$整除$k$，则它们都是$1$，其平均值为$1$。否则，一个周期内的和为$1 + \omega + \omega^2 = 0$，带有$\omega = e^{2\pi i k/3} \ne 1$，因此$N = 3, 6, 9, \dots$的平均值为$0$。条件（3）恰好在非零的$3$的倍数时失效。它们的分数部分是$0$、$\frac13$和$\frac23$，区间$[0.1, 0.3)$不包含其中任何一项。
:::

::: solution exr:fwrk-cos3
只有$\hat f(\pm 3) = \frac12$非零，因此$u = e^{-9t} \cos 3\theta$，其最大值为$e^{-9t}$。它低于$0.01$，持续时间为$t > \frac{\log 100}{9} = 0.51169$。对于$\cos\theta$，解为$e^{-t} \cos\theta$，需要$t > \log 100 = 4.60517$，是原来的九倍长。快波衰减得很快。
:::

::: solution exr:fwrk-digit-seven
与@cor:fwrk-benford的证明一样，$2^n$以$7$开头，当且仅当$n \log_{10} 2$的小数部分落在$[\log_{10} 7, \log_{10} 8)$中。由@thm:fwrk-equidistribution可知，该比例趋于$\log_{10} \frac87 = 0.05799$。对于$n \ge 4$，$2^n$以$12$开头，当且仅当$2^n = y \cdot 10^m$，其中$1.2 \le y < 1.3$。这发生在小数部分落在$[\log_{10} 1.2, \log_{10} 1.3)$时，极限为$\log_{10} \frac{13}{12} = 0.03476$。
:::

::: solution exr:fwrk-deltoid
1. $c_1 = 2$ 和 $c_{-2} = 1$，所以 $A = \pi (1 \cdot 4 + (-2) \cdot 1) = 2\pi$。
2. $z' = 2i (e^{i\theta} - e^{-2i\theta}) = 2i e^{-i\theta/2} (e^{3i\theta/2} - e^{-3i\theta/2}) = -4 e^{-i\theta/2} \sin \frac{3\theta}{2}$，所以 $|z'| = 4 |\sin \frac{3\theta}{2}|$。函数 $|\sin \frac{3\theta}{2}|$ 的周期为 $\frac{2\pi}{3}$，其在一个周期上的积分是 $\frac23 \int_0^\pi \sin u \, du = \frac43$。所以 $L = 4 \cdot 3 \cdot \frac43 = 16$。
3. $4\pi A/L^2 = 8\pi^2/256 = \frac{\pi^2}{32} = 0.30843$. 证明需要速度非零，以使弧长参数化$\gamma$属于类$C^1$。在尖点处，单位切向量会反转，因此在这里$\gamma$仅为连续且分段$C^1$。这已经足够。@prop:fwrk-area和@eq:fwrk-deficit的证明对于连续的分段$C^1$$z$同样成立，面积部分使用 N2（@thm:green-general）的格林公式。
:::

::: solution exr:fwrk-wirtinger-neumann
将$F(x) = f(|x|)$放在$[-\pi, \pi]$上，再以周期$2\pi$延拓。两部分在$0$处相接，在$\pm\pi$处的值都是$f(\pi)$。因此$F$在$\mathbb{T}$上连续，且分段$C^1$，在$0$和$\pi$处可能有角点。其平均值为$\frac1\pi \int_0^\pi f = 0$。$F^2$和$(F')^2$在$[-\pi, \pi]$上的积分，是$f^2$和$(f')^2$在$[0, \pi]$上积分的两倍；由@thm:fwrk-wirtinger得到该不等式。取等号时，$F = a \cos x + b \sin x$，且$F$是偶函数，所以$b = 0$和$f = a \cos x$。若两端为零，常数也是$1$，但极值函数是$\sin x$。在$[0, \pi]$上，满足$f'(0) = f'(\pi) = 0$的函数$\cos nx$是对应的特征函数，平均条件去掉了$\cos 0x$。
:::

::: solution exr:fwrk-squares
1. 设$x_n = n^2 \alpha$，$h \ge 1$。则$x_{n+h} - x_n = 2h\alpha \, n + h^2 \alpha$。数$2h\alpha$是无理数，所以由@thm:fwrk-equidistribution，$2h\alpha \, n$模$1$均匀分布。由@chk:fwrk-weyl的第2部分，将它平移$h^2 \alpha$后，也均匀分布。范德科普特定理给出结论。
2. 设$P(d)$表示：对每个次数为$d$、首项系数为无理数的实系数多项式$p$，$p(n)$模$1$均匀分布。基础情形$d = 1$：$p(n) = \alpha n + \beta$，由@thm:fwrk-equidistribution和@chk:fwrk-weyl的第2部分，它均匀分布，与第1部分相同。归纳步骤：假设$P(d)$，设$p$的次数为$d + 1$，首项系数为$\alpha$。对$h \ge 1$，$p(n + h) - p(n)$是$n$的多项式，次数为$d$，首项系数为$(d + 1) h \alpha$，是无理数。由$P(d)$，这些差分均匀分布，范德科普特定理给出$P(d + 1)$。
:::

::: solution exr:fwrk-log
$\log n$的小数部分恰好落在$[0, \frac12)$内，当且仅当$e^j \le n < e^{j + 1/2}$成立，其中$j \ge 0$为整数。该区间包含$e^{j + 1/2} - e^j + r_j$个整数，其中$|r_j| \le 1$。

1. 当$N = \lfloor e^M \rfloor$时，满足$j = 0, \dots, M - 1$的区间计入个数，因为$N < e^M$。所以$c(N) = (\sqrt e - 1) \frac{e^M - 1}{e - 1} + O(M)$，且$N = e^M + O(1)$。因此$c(N)/N \to \frac{\sqrt e - 1}{e - 1} = \frac{1}{1 + \sqrt e} = 0.37754$。
2. 当$N = \lfloor e^{M + 1/2} \rfloor$时，满足$j = 0, \dots, M$的区间计入个数，最后一个区间的误差为$O(1)$。所以$c(N) = (\sqrt e - 1) \frac{e^{M+1} - 1}{e - 1} + O(M)$，且$c(N)/N \to \frac{(\sqrt e - 1) \sqrt e}{e - 1} = \frac{\sqrt e}{1 + \sqrt e} = 0.62246$。两个极限不同，所以$c(N)/N$没有极限，特别地，极限不是$\frac12$。
:::

::: solution exr:fwrk-energy
1. 由@thm:fser-convolution可知，$u(\cdot, t)$的系数为$e^{-n^2 t} \hat f(n)$。由帕塞瓦尔恒等式得，$\lVert u(\cdot, t) - \hat f(0) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 t} |\hat f(n)|^2 \le e^{-2t} \sum_{n \ne 0} |\hat f(n)|^2 = e^{-2t} \lVert f - \hat f(0) \rVert_2^2$。
2. $\lVert u(\cdot, t) \rVert_2^2 = \sum_n e^{-2n^2 t} |\hat f(n)|^2$。当$t \ge t_0 > 0$时，导数$-2n^2 e^{-2n^2 t} |\hat f(n)|^2$被可和的$2n^2 e^{-2n^2 t_0} \lVert f \rVert_2^2$所控制。所以由@thm:weierstrass-m-test，导数级数一致收敛，而@thm:uniform-limit-derivative允许逐项求导，导数为$-2 \sum n^2 e^{-2n^2 t} |\hat f(n)|^2 = -2 \lVert u_\theta \rVert_2^2$。设$v = u - \hat f(0)$。它的平均值为$0$，且$v_\theta = u_\theta$，并有$\lVert v \rVert_2^2 = \lVert u \rVert_2^2 - |\hat f(0)|^2$。维廷格不等式给出$\frac{d}{dt} \lVert v \rVert_2^2 = -2 \lVert v_\theta \rVert_2^2 \le -2 \lVert v \rVert_2^2$。所以$e^{2t} \lVert v(\cdot, t) \rVert_2^2$在$(0, \infty)$上单调递减。当$s \to 0$时，由单调收敛定理得$\lVert v(\cdot, s) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 s} |\hat f(n)|^2 \to \lVert f - \hat f(0) \rVert_2^2$，这就证明了第1部分。
:::

::: solution exr:fwrk-block
@thm:fwrk-nowhere的证明表明，对每个$n \ge 0$，$T_{b^n - 1} * g = s_n$成立。对$n \ge 1$，差为$s_n - s_{n-1} = a^n \cos(b^n \theta)$。一般地，逐项卷积得$T_N * g = \sum_k a^k \hat T_N(b^k) \cos(b^k \theta)$。由@eq:fwrk-vallee-poussin，$\hat T_N(b^k)$在$b^k \le N + 1$时为$1$，在$b^k \ge 2N + 2$时为$0$，在$N + 1 < b^k < 2N + 2$时严格介于$0$和$1$之间。若$b$的幂都不在$(N + 1, 2N + 2)$中，则$T_N * g = s_m$，其中$b^m \le N + 1 < b^{m+1}$。若$b^k$在其中，则$T_N * g$在$b^k$处的系数为$\frac12 a^k \hat T_N(b^k)$。它既不是$0$也不是$\frac12 a^k$，所以由@thm:fser-uniqueness，$T_N * g$不是部分和。
:::

::: solution exr:fwrk-discrete-wirtinger
1. 设$\omega = e^{2\pi i/n}$，并对$m = 0, \dots, n - 1$设$X_m = \sum_{k} x_k \omega^{-km}$。离散帕塞瓦尔恒等式为$\sum_k |x_k|^2 = \frac1n \sum_m |X_m|^2$，且$X_0 = \sum_k x_k = 0$。差分$y_k = x_{k+1} - x_k$满足$Y_m = (\omega^m - 1) X_m$，且$|\omega^m - 1|^2 = 4 \sin^2 \frac{\pi m}{n}$。对$1 \le m \le n - 1$，这至少是$4 \sin^2 \frac{\pi}{n}$，所以$\sum_k y_k^2 = \frac1n \sum_{m \ge 1} 4 \sin^2 \frac{\pi m}{n} |X_m|^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_k x_k^2$。等号成立当且仅当对$m \ne 1, n - 1$有$X_m = 0$，即$x_k = a \cos \frac{2\pi k}{n} + b \sin \frac{2\pi k}{n}$。
2. 取$h = \frac{2\pi}{n}$，减去$x_k$的平均值$\bar x$，它趋于$f$的平均值$0$。于是$\sum (x_{k+1} - x_k)^2$接近$h \int f'^2$，$4 \sin^2 \frac{\pi}{n} \sum (x_k - \bar x)^2$接近$h^2 \cdot \frac1h \int f^2$。除以$h$并令$n \to \infty$：$\int f'^2 \ge \int f^2$，因为$4 \sin^2(\pi/n)/h^2 \to 1$。
:::

::: solution exr:fwrk-stability
1. 对于一个整数 $n \ge 2$, $n(n - 1) \ge 2 \cdot 1$。对于 $n \le -1$, $n(n - 1) = |n| (|n| + 1) \ge 2$。由 @eq:fwrk-deficit, $\sum_{n \ne 0, 1} |c_n|^2 \le \frac12 \sum_n (n^2 - n) |c_n|^2 = \frac{L^2 - 4\pi A}{8\pi^2}$。
2. $\frac{1}{n(n - 1)} = \frac{1}{n - 1} - \frac1n$，对$n \ge 2$求和后相消得$1$。对$n = -m \le -1$，$\frac{1}{n(n - 1)} = \frac{1}{m(m + 1)}$，对$m \ge 1$求和也相消得$1$。
3. 由柯西-施瓦茨不等式及第1、2部分可知，
$$ \sum_{n \ne 0, 1} |c_n| \le \Big( \sum_{n \ne 0, 1} (n^2 - n) |c_n|^2 \Big)^{1/2} \Big( \sum_{n \ne 0, 1} \frac{1}{n^2 - n} \Big)^{1/2} = \Big( \frac{L^2 - 4\pi A}{4\pi^2} \Big)^{1/2} \sqrt2 . $$
所以$z$的系数可和，由@thm:fser-absolute-convergence，$z$是其级数之和。因此$|z(\theta) - c_0 - c_1 e^{i\theta}| \le \sum_{n \ne 0, 1} |c_n| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$。
:::

::: solution exr:fwrk-two-dimensions
1. @thm:fwrk-weyl-criterion的证明可以照搬。由一致连续性和方框网格上的阶梯函数，方框蕴含每个变量都是周期$1$的连续函数。连续函数蕴含波。由波到连续函数：乘积$K_N(x, y) = F_N(2\pi x) F_N(2\pi y)$非负，在$[0, 1)^2$上平均值为$1$，且它在$(0, 0)$的邻域外的质量趋于$0$。所以如@thm:fejr-good-kernel的证明中那样，$K_N * f \to f$一致成立，且$K_N * f$是二元三角多项式。由连续函数到方框：把$[a, b) \times [c, d)$的指示函数夹在证明中一维函数所构成的乘积$g_-(x) h_-(y)$和$g_+(x) h_+(y)$之间，它们都取值于$[0, 1]$。
2. 若$(k, l) \ne (0, 0)$，则$k\alpha + l\beta$是无理数，否则$1$、$\alpha$、$\beta$线性相关。$e^{2\pi i n (k\alpha + l\beta)}$的平均值是几何平均，由@eq:fwrk-geometric趋于$0$。
3. 由$k = 1$和$l = -1$可知，$n\sqrt2 - n(\sqrt2 + 1) = -n$为整数，因此每一项均为$1$，平均值为$1$。这些点在模$1$意义下位于直线$y = x$上。
:::

::: solution exr:fwrk-backward
1. $u(\cdot, t)$的系数$a_n(t)$必须满足$a_n' = n^2 a_n$，因为$-u_{\theta\theta}$的系数为$n^2 a_n$。结合$a_n(0) = \hat f(n)$得$a_n(t) = e^{n^2 t} \hat f(n)$。
2. $|f_N| \le \frac1N$，因此 $f_N \to 0$ 一致地成立。反向解为 $\frac1N e^{N^2 t} \cos N\theta$，最大值为 $\frac1N e^{N^2}$，出现在 $t = 1$。数据的微小变化会导致解的巨大变化。
3. 设$g = u(\cdot, T)$。由第1部分，$\hat g(n) = e^{n^2 T} \hat f(n)$，且由贝塞尔不等式，$|\hat g(n)| \le \lVert g \rVert_2$。所以$|\hat f(n)| \le \lVert g \rVert_2 e^{-n^2 T}$。于是对每个$k$，$\sum |n|^k |\hat f(n)| < \infty$。所以连续的初始温度$f$是其级数之和，由@thm:fser-absolute-convergence得；且由@thm:uniform-limit-derivative，该级数可逐项求导任意多次。对$|\theta|$，奇数$n$的系数$-\frac{2}{\pi n^2}$不是$O(e^{-n^2 T})$，事实上$|\theta|$在$0$处没有导数。
:::

::: solution exr:fwrk-weyl-differencing
1. 展开$\big| \sum_n u_n \big|^2 = \sum_{n, m} u_n \overline{u_m}$。满足$n = m$的项给出$\sum |u_n|^2 \le N$。满足$n - m = h \ne 0$的项给出$\sum_{h=1}^{N-1} 2 \operatorname{Re} \sum_{m=1}^{N-h} u_{m+h} \overline{u_m}$，且每个实部不超过其绝对值。
2. $u_{n+h} \overline{u_n} = e^{2\pi i k ((n + h)^2 - n^2) \alpha} = e^{2\pi i k h^2 \alpha} r^n$，其中$r = e^{4\pi i k h \alpha}$。内层求和至多有$N$项，每项绝对值为$1$。由于$r \ne 1$，它至多为$\frac{2}{|1 - r|} = \frac{1}{|\sin 2\pi k h \alpha|}$。
3. 设$0 < \delta \le 1$，$c = \frac1\pi \arcsin \delta$。则除端点外，$|\sin 2\pi k h \alpha| < \delta$当且仅当$2kh\alpha$的小数部分落在$[0, c) \cup (1 - c, 1)$中。对无理数$2k\alpha$，由@thm:fwrk-equidistribution，这样的$h \le N$的比例趋于$2c$，当$\delta$时它趋于$0$。把坏的$h$用$N$估计，其余的用$\frac1\delta$估计。第1部分给出$\frac{1}{N^2} \big| \sum_{n \le N} u_n \big|^2 \le \frac1N + 2 \cdot \frac{\#\{\text{bad } h\}}{N} + \frac{2}{N\delta}$。对每个$\delta$，上极限至多为$4c$，所以平均值趋于$0$，并可用@thm:fwrk-weyl-criterion。
:::

::: solution exr:fwrk-hurwitz
1. 速度是$\frac{L}{2\pi}$，因此$\frac{1}{2\pi} \int (x'^2 + y'^2) = \frac{L^2}{4\pi^2}$。对实级数应用帕塞瓦尔恒等式，得到$\frac{1}{2\pi} \int x'^2 = \frac12 \sum n^2 (a_n^2 + b_n^2)$；对$y'$也一样。至于面积，由@prop:area-line-integral得到$A = \int x y' \, d\theta$。函数$y'$的系数为：$\cos n\theta$的系数是$n d_n$，$\sin n\theta$的系数是$-n c_n$；极化恒等式给出$\frac{1}{2\pi} \int x y' = \frac12 \sum n (a_n d_n - b_n c_n)$。
2. 展开右边。平方项给出$n^2 (a_n^2 + b_n^2) - 2n (a_n d_n - b_n c_n) + c_n^2 + d_n^2$，最后一项再加上$(n^2 - 1)(c_n^2 + d_n^2)$。总和是$n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2) - 2n (a_n d_n - b_n c_n)$，由第1部分可得$L^2 - 4\pi A$。
3. 取等号迫使$c_n = d_n = 0$对$n \ge 2$成立，然后$a_n = b_n = 0$对$n \ge 2$成立，并且$d_1 = a_1$，$c_1 = -b_1$。于是$x = \frac{a_0}{2} + a_1 \cos\theta + b_1 \sin\theta$，$y = \frac{c_0}{2} - b_1 \cos\theta + a_1 \sin\theta$，这正是圆。在@eq:fwrk-deficit中，同样的条件写为$c_n = 0$对$n \ne 0, 1$成立。复形式需要每一项对应一个$n$，实形式只需要三个平方项。
:::

::: solution exr:fwrk-counts-compute
1. 计数结果是$501$和$500002$。整数检验统计使$\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$为偶数且具有精确整数平方根的$n$，得到相同的数。
2. 差异为$0.0147186$、$0.0016944$、$0.000264698$、$3.17697 \cdot 10^{-5}$和$3.76123 \cdot 10^{-6}$。$N D_N / \log N$的值是$0.3196$、$0.2453$、$0.2874$、$0.2759$和$0.2722$。它们保持有界：对于$\sqrt2$，其连分数是$[1; 2, 2, \dots]$，差异的量级为$\log N / N$ [@kuipers1974，第2章]。
:::

::: solution exr:fwrk-lean
Mathlib 中的引理给出了$f$的系数，并带有边界项$f(b) - f(a)$。假设$f(b) = f(a)$消去了这一边界项，`field_simp`则借助$n \ne 0$和$\pi \ne 0$消去了分母。

```lean
import Mathlib.Analysis.Fourier.AddCircle

open Complex Real Set MeasureTheory
open scoped Interval

example {a b : ℝ} (hab : a < b) {f f' : ℝ → ℂ} {n : ℤ} (hn : n ≠ 0)
    (hf : ∀ x, x ∈ [[a, b]] → HasDerivAt f (f' x) x)
    (hf' : IntervalIntegrable f' volume a b) (hper : f b = f a) :
    fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n := by
  have hn' : (n : ℂ) ≠ 0 := Int.cast_ne_zero.mpr hn
  have hpi : (π : ℂ) ≠ 0 := ofReal_ne_zero.mpr pi_ne_zero
  rw [fourierCoeffOn_of_hasDerivAt hab hn hf hf', hper, sub_self, mul_zero, zero_sub]
  field_simp
```

当$b - a = 2\pi$时，该因子为$\frac{1}{in}$；它就是把规则$\widehat{f'}(n) = in \hat f(n)$解出$\hat f(n)$的结果。代码已用 Lean 4.36.0 和 Mathlib 检验过。
:::
