---
title: 练习
---

::: exercise exr:fejr-kernels-at-zero {level=1}
用两种方法证明$D_N(0) = 2N + 1$和$F_N(0) = N + 1$：由指数和直接求，以及取@prop:fejr-dirichlet-formula和@prop:fejr-fejer-formula的闭式在$t \to 0$时的极限。
:::

::: exercise exr:fejr-grandi {level=1}
计算格兰迪级数$1 - 1 + 1 - 1 + \dots$的部分和$s_N$及切萨罗平均$\sigma_0, \sigma_1, \sigma_2, \sigma_3$。求$\sigma_N$在$N$为偶数和$N$为奇数时的闭式，并证明$\sigma_N \to \frac12$。
:::

::: exercise exr:fejr-abel-sum {level=1}
对$\sum_{n \ge 0} (-1)^n r^n = \frac{1}{1 + r}$求导，证明当$0 \le r < 1$时$\sum_{n \ge 0} (-1)^n n r^n = -\frac{r}{(1 + r)^2}$成立。由此推出级数$\sum (-1)^n n = 0 - 1 + 2 - 3 + \dots$阿贝尔可和到$-\frac14$。
:::

::: exercise exr:fejr-square-quarter {level=1}
在$\theta = \frac{\pi}{4}$处使用@ex:fejr-pointwise-waves，证明$1 + \frac13 - \frac15 - \frac17 + \frac19 + \frac{1}{11} - \dots = \frac{\pi}{2\sqrt2}$，其中符号按$+ + - -$重复。
:::

::: exercise exr:fejr-cesaro-trig {level=1}
设$P(\theta) = \cos \theta + \cos 2\theta$。对每个$N \ge 0$，@eq:fejr-fejer-mean由$\sigma_N P$计算，并求$N \ge 2$时的$\lVert \sigma_N P - P \rVert_\infty$。为什么$N \ge 2$时$S_N P = P$，而对每个$N$都有$\sigma_N P \ne P$？
:::

::: exercise exr:fejr-fejer-square {level=2}
证明$\big| \sum_{k=0}^{N} e^{ikt} \big|^2 = \sum_{n=-N}^{N} (N + 1 - |n|) e^{int}$，并推出$F_N(t) = \frac{1}{N + 1} \big| \sum_{k=0}^{N} e^{ikt} \big|^2$。再推出$F_N \ge 0$，以及$F_N$的均值为$1$；并由等比数列求和重新得到@prop:fejr-fejer-formula第3部分的闭式。
:::

::: exercise exr:fejr-poisson-lebesgue {level=2}
1. 证明当$|t| \le \pi$时$1 - \cos t \ge \frac{2t^2}{\pi^2}$，并推出当$\frac12 \le r < 1$和$0 < |t| \le \pi$时$P_r(t) \le \min \big( \frac{2}{1 - r}, \frac{\pi^2 (1 - r)}{t^2} \big)$。
2. 仿照@cor:fejr-lebesgue-points，用$a = 1 - r$证明在每个勒贝格点$\theta$处有$A_r f(\theta) \to f(\theta)$，其中$f \in L^1(\mathbb{T})$。
:::

::: exercise exr:fejr-holder {level=2}
设$f$在圆上可积，且$|f(\theta + t) - f(\theta)| \le K |t|^\alpha$对$|t| \le \eta$成立，其中常数为$K$、$\eta > 0$和$0 < \alpha \le 1$。证明迪尼判别法（@thm:fejr-dini）在$\theta$处对$c = f(\theta)$成立，因此$S_N f(\theta) \to f(\theta)$成立。将其应用于$f(\theta) = \sqrt{|\theta|}$在$[-\pi, \pi]$上的$\theta = 0$处。
:::

::: exercise exr:fejr-abel-not-cesaro {level=2}
对于级数 $\sum_{n \ge 0} (-1)^n n$，证明 $s_{2k} = k$ 和 $s_{2k+1} = -(k + 1)$，以及 $\sigma_{2k} = 0$ 和 $\sigma_{2k+1} = -\frac12$。因此，该级数没有 Cesàro 和，尽管其 Abel 和为 $-\frac14$（@exr:fejr-abel-sum）。@prop:fejr-cesaro-abel 中哪一个假设对逆命题不成立？
:::

::: exercise exr:fejr-vallee-poussin {level=2}
设$T_N = 2 F_{2N+1} - F_N$为德·拉·瓦莱·普桑核。

1. 证明 $\hat T_N(n) = 1$ 对于 $|n| \le N + 1$，因此 $T_N * P = P$ 对于每一个次数不超过 $N + 1$ 的三角多项式 $P$ 成立。
2. 证明（$(T_N)$）是一列好核，其上界为$A = 3$，尽管$T_N$会取负值。
3. 设$f$连续且$P$的次数至多为$N$。证明$\lVert T_N * f - f \rVert_\infty \le 4 \lVert f - P \rVert_\infty$。
:::

::: exercise exr:fejr-rate {level=3}
设$f$在圆上满足利普希茨条件：$|f(x) - f(y)| \le K |x - y|$对$|x - y| \le \pi$成立，其中距离取圆上的弧长距离。

1. 证明 $\lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \int_0^\pi t F_N(t) \, dt$。
2. 在$a = \frac{1}{N + 1}$处分开，并用@prop:fejr-fejer-formula的第 4 部分得到
$$ \lVert \sigma_N f - f \rVert_\infty \le \frac{K}{\pi} \Big( \frac{1}{2(N + 1)} + \frac{\pi^2 \log (\pi (N + 1))}{N + 1} \Big) . $$
3. 对于$f = \cos \theta$，证明$\lVert \sigma_N f - f \rVert_\infty = \frac{1}{N + 1}$成立于$N \ge 1$。因此，顺序$\frac{1}{N}$无法改进，无论$f$的光滑程度如何。
:::

::: exercise exr:fejr-jordan-tauber {level=3}
本题给出@thm:fejr-jordan的第二种证明，其中函数$f$在$[-\pi, \pi]$上有界变差，总变差为$V$。

1. 用$f = f(-\pi) + p - q$表示$p$，其中$q$递增，且$p(-\pi) = q(-\pi) = 0$（@thm:bv-jordan）。利用@thm:fejr-jordan证明中的层蛋糕公式，证明$|\hat f(n)| \le \frac{V}{\pi |n|}$对$n \ne 0$成立。
2. 哈代陶伯定理：设$\sum a_n$可切萨罗求和为$s$，且对所有$n \ge 1$有$n |a_n| \le C$。对$M > N$，证明
$$ s_N - \sigma_M = \frac{N + 1}{M - N} (\sigma_M - \sigma_N) - \frac{1}{M - N} \sum_{k=N+1}^{M} (s_k - s_N) , $$
并由$M = \lfloor (1 + \varepsilon) N \rfloor$推导出$\limsup_N |s_N - s| \le C \varepsilon$。所以$s_N \to s$。
3. 结合第 1 部分、第 2 部分和@thm:fejr-fejer的第 3 部分，证明对这样的$f$有@thm:fejr-jordan。
:::

::: exercise exr:fejr-gibbs-sawtooth {level=3}
设$Q_N(x) = \sum_{k=1}^{N} \frac{\sin kx}{k}$为@ex:cip-sawtooth中锯齿波$\frac{\pi - x}{2}$的部分和。

1. 证明 $Q_N(x) = \frac12 \int_0^x D_N(t) \, dt - \frac{x}{2}$。
2. 沿用@lem:fejr-dirichlet-integrals证明中的记号$h$。证明$Q_N(x) = \operatorname{Si} \big( (N + \frac12) x \big) - \frac{x}{2} + R_N(x)$，其中$R_N(x) = \frac12 \int_0^x h(t) \sin \big( (N + \frac12) t \big) \, dt$。分部积分，证明对$0 \le x \le \pi$有$|R_N(x)| \le \frac{C}{N}$，其中$C$与$x$和$N$无关。
3. 由此推出$\max_{[0, \pi]} Q_N \to \operatorname{Si}(\pi)$；对每个$\delta > 0$，$Q_N \to \frac{\pi - x}{2}$在$[\delta, \pi]$上一致成立；超调量为跃变$\pi$的$(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$。
:::

::: exercise exr:fejr-tauber {level=3 source=tauber1897}
陶伯于1897年证明：若一个阿贝尔可和级数的项值很小，则该级数收敛。设$\sum a_n$阿贝尔可和于$s$，且$n a_n \to 0$。证明
$$ \Big| s_N - \sum_n a_n r^n \Big| \le (1 - r) \sum_{n \le N} n |a_n| + \frac{1}{N (1 - r)} \sup_{n > N} n |a_n| , $$
取$r = 1 - \frac1N$，可得$s_N \to s$。再利用@exr:fejr-abel-not-cesaro说明条件$n a_n \to 0$不可省略。
:::

::: exercise exr:fejr-lebesgue-fejer-1900 {level=4 source=fejer1900}
费耶尔证明：在单侧极限存在的每一点，这些平均值收敛于$\frac12 (f(\theta+) + f(\theta-))$。下面为无界函数证明一个更强的形式。设$f \in L^1(\mathbb{T})$，设$c$为一个数，并设
$$ \int_0^h |f(\theta + t) + f(\theta - t) - 2c| \, dt = o(h) \qquad (h \to 0+) . $$

1. 利用@cor:fejr-lebesgue-points证明中的拆分，证明$\sigma_N f(\theta) \to c$。
2. 对可积函数$f$在$\theta$处有单侧极限的情形，推出费耶尔的结果，不论该函数在远离$\theta$处是否有界。
3. 设$f(\theta) = \log |\theta|$在$[-\pi, \pi]$上定义，且$\theta_0 = \frac{\pi}{2}$。迪尼判别法、狄利克雷-乔丹判别法和第 1 部分在$\theta_0$处是否适用？在$0$处是否适用？
:::

::: exercise exr:fejr-dense-divergence {level=4 source=duboisreymond1876}
杜布瓦-雷蒙构造了一个傅里叶级数在某一点发散的连续函数。本题把这种发散推广到稠密集上。设$x_1, x_2, \dots$为圆上的一列点，其中$\pi$的每个有理倍数都出现无穷多次；设$f(\theta) = \sum_q \frac{1}{q^2} B_{m_q, n_q}(\theta - x_q)$，其中的块取自@thm:fejr-divergent。

1. 证明$f$连续，并且平移的$S_N$等于$S_N$的平移。
2. 证明 $S_{m_q} f(x_q) \ge q \log 2 - 2 (1 + \pi) \sum_{p \ge 1} \frac{1}{p^2}$。
3. 由此得出：$f$的部分和在$\pi$的每个有理倍数处都无界。
:::

::: exercise exr:fejr-gibbs-compute {level=2 compute=true}
用@alg:fejr-gibbs计算$S_N w$在$(0, \pi)$上的最大值，分别取$N = 9$、$99$和$999$，并求出取到最大值的点。检验$1.18233$、$1.17901$和$1.17898$以及相应的点$\frac{\pi}{N + 1}$。再用辛普森法则计算$\frac{2}{\pi} \operatorname{Si}(\pi)$，并估计这些峰值趋近它的速度。
:::

::: exercise exr:fejr-lean-summable {level=2 lean=true}
在 Lean 中使用 Mathlib，设`f : C(AddCircle T, ℂ)`是长度为`T`的圆上的连续函数，其傅里叶系数`fourierCoeff f`可求和。证明其傅里叶级数在每一点`x`处收敛于`f x`，形式为`HasSum (fun n : ℤ => fourierCoeff f n * fourier n x) (f x)`。使用`has_pointwise_sum_fourier_series_of_summable`，并与第 2.5 节中费耶尔定理的第二个推论比较。
:::

## 讨论一下

- 傅里叶声称，任意函数都是其傅里叶级数的和。本章发现：对连续函数，这个说法可能不成立；而取平均值的做法可以成立。讨论"级数的和"应当指什么，以及切萨罗和、阿贝尔和是否配得上"和"这个名字。
- 当$N$增大时，吉布斯的超调并不缩小，但级数在每一点都收敛。借助@fig:fejr-gibbs以及点态收敛与一致收敛的区别，向同学解释这两件事为什么可以同时成立。
- 向只了解平均值的人讲解好核的思想：为什么当权重集中在$0$附近、总和为$1$时，加权平均能还原连续函数的值？使用@fig:fejr-good-kernel和一个公式。
- 项目：编写一个短程序，对你选定的一个带有跳跃和拐角的函数，在$N$最大取到$200$时，画出$S_N f$和$\sigma_N f$。测量跳跃附近和远离跳跃处的最大误差，并说明你得到的两种速度。
