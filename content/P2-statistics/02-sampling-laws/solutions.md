---
title: 答案与解法
---

## 自我检测

::: answer chk:sdist-statistics
1. $\overline{X}$、$\max_i X_i - \min_i X_i$和$\frac{\overline{X}}{S}$是统计量。$\overline{X} - \mu$不是，因为 $\mu$ 未知。
2. $\frac{12}{\sqrt n} \le 1.5$需要$\sqrt n \ge 8$，所以$n \ge 64$。
3. 他的统计值是$\frac{n-1}{n}S^2$，平均值为$\frac45 \cdot 10 = 8$。
:::

::: answer chk:sdist-mvn
1. $X_1 + X_2 + X_3 \sim \mathcal{N}(0, 3)$。数对为 $B\mathbf{X}$，其中两行分别是 $B$ 的第 $(1, 1, 0)$ 行和第 $(1, -1, 0)$ 行，且 $BB^{\mathsf T} = 2I_2$，所以该数对服从 $\mathcal{N}_2(\mathbf{0}, 2I_2)$。其分量是正态向量中互不相关的部分，因此相互独立（@thm:sdist-mvn-independence）。
2. 不对。根据$\mathbf{a} = (1, -1)^{\mathsf T}$、$\mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 1 - 4 + 1 = -2 < 0$，方差不可能为负数。
3. $\operatorname{Cov}(X_2 - bX_1, X_1) = 3 - 4b = 0$，取 $b = \frac34$。数对 $(X_1, X_2 - \frac34 X_1)$ 是 $\mathbf{X}$ 的仿射像，因此服从正态分布；不相关意味着独立。
:::

::: answer chk:sdist-orthogonal
1. 行向量为$(0.6, 0.8)$和$(0.8, -0.6)$的矩阵是正交矩阵，因此这一组仍是标准正态向量：两个相互独立的$\mathcal{N}(0, 1)$变量。
2. $H\mathbf{x} = (8, -\sqrt2, -\frac{2}{\sqrt6}, -\frac{8}{\sqrt{12}})^{\mathsf T}$。后三个分量的平方和为 $2 + \frac23 + \frac{16}{3} = 8$，且 $\sum_i (x_i - 4)^2 = 4 + 0 + 0 + 4 = 8$。
3. 不对。$Q\mathbf{X} = (-X_2, X_1)^{\mathsf T}$ 的协方差矩阵的对角线为 $(4, 1)$，而不是 $(1, 4)$。
:::

::: answer chk:sdist-chi-squared
1. $\chi^2(3)$，均值为 3，方差为 6。
2. 该平面是三维空间中的一个子空间，所以 $\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(3)$，且 $\operatorname{tr} P = 3$。
3. $\chi^2_{2,0.01} = -2\ln 0.01 = 9.210$，以及 $1.96^2 = 3.8416$，后者在取 $z_{0.025} = 1.95996$ 时四舍五入为 $3.841$。
:::

::: answer chk:sdist-normal-sample
1. $\overline{X} \sim \mathcal{N}(50, 4)$，$\frac{15S^2}{64} \sim \chi^2(15)$。由 $\mathbb{E}[S^2] = 64$ 和 $\operatorname{Var}(S^2) = \frac{2 \cdot 64^2}{15} \approx 546$。
2. $I - P = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$，其迹为$n - 1$。
3. 指数分布：均值为 1 时的 $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n} = \frac2n > 0$。
:::

::: answer chk:sdist-t
1. $\mathbb{P}(-2.228 \le T \le 2.228) = 0.95$和$\mathbb{P}(T < -2.228) = 0.025$，由对称性可知。
2. $t = \frac{3 \cdot 2.1}{2.4} = 2.625$。它大于 $2.306$。当 $\mu = 500$ 时，$|T|$ 如此大，其概率低于 0.05。
3. $\mathbb{E}[|T|^r]$仅在 $r < k = 2$ 时有限。因此均值存在，对应 $r = 1$，而 $\mathbb{E}[T^2] = \infty$。
:::

::: answer chk:sdist-f
1. $F_{1,20,0.05} = 2.086^2 = 4.351$.
2. $c = \frac{1}{F_{10,5,0.05}} = \frac{1}{4.735} = 0.211$.
3. $Y = \frac{U}{U + V}$中 $\frac m2 = 2$ 且 $\frac n2 = 3$，所以 $m = 4$、$n = 6$ 和 $\frac{3Y}{2(1 - Y)} = \frac{U/4}{V/6} \sim F(4, 6)$。
:::

::: answer chk:sdist-large-samples
1. $X_n + Y_n \xrightarrow{d} \mathcal{N}(3, 1)$ 和 $Y_nX_n \xrightarrow{d} \mathcal{N}(0, 9)$。
2. 已知 $g(y) = \sqrt y$、$g'(\mu) = \frac{1}{2\sqrt\mu}$ 和 $\sigma^2 = \mu$，极限为 $\mathcal{N}(0, \frac14)$。方差不依赖于 $\mu$：平方根使方差稳定。
3. 在 $\frac12$ 处 $f = 1$，因此渐近方差为 $\frac14$，是均值对应 $\frac{1}{12}$ 的三倍。
:::

## 练习题

::: solution exr:sdist-die-sample
1. 一颗骰子的 $\mu = 3.5$，且 $\sigma^2 = \frac{35}{12}$。因此有 $\mathbb{E}[\overline{X}] = 3.5$、$\operatorname{Var}(\overline{X}) = \frac{35}{48} \approx 0.729$ 和 $\mathbb{E}[S^2] = \frac{35}{12} \approx 2.917$。
2. $[1, 6]$ 中四个数的离差平方和，在两个数分别取两端时最大：$(1, 1, 6, 6)$，顺序任意，此时 $\overline{x} = 3.5$ 且 $S^2 = \frac{4 \cdot 2.5^2}{3} = \frac{25}{3}$。
3. 两个都不对。$\overline{X}$ 只取有限多个值，因此没有密度。$\frac{3S^2}{\sigma^2}$ 也只取有限多个值。@thm:sdist-normal-sample 需要正态样本。
:::

::: solution exr:sdist-t-table
1. $\mathbb{P}(T > 2.228) = 0.025$ 和 $\mathbb{P}(|T| \le 1.812) = 1 - 2 \cdot 0.05 = 0.90$。
2. $\mathbb{P}(T < -2.764) = 0.01$ 和 $\mathbb{P}(-1.812 < T < 2.764) = 1 - 0.05 - 0.01 = 0.94$。
3. $c = t_{10,0.025} = 2.228$.
:::

::: solution exr:sdist-chi-squared-mgf
1. $\mathbb{E}[e^{tZ^2}] = \int \frac{1}{\sqrt{2\pi}} e^{-(1 - 2t)z^2/2} \, dz = (1 - 2t)^{-1/2}$，通过代入$u = \sqrt{1 - 2t}\,z$。
2. 这些平方相互独立，因此和的矩生成函数是 $(1 - 2t)^{-k/2}$，如 @prop:sdist-chi-squared-mgf 所述。
3. $M'''(t) = k(k + 2)(k + 4)(1 - 2t)^{-k/2 - 3}$，所以 $\mathbb{E}[V^3] = k(k + 2)(k + 4)$。
:::

::: solution exr:sdist-pairs-variance
1. $\sum_{i<j} (X_i - X_j)^2 = \frac12 \sum_{i,j} (X_i - X_j)^2 = n\sum_i X_i^2 - (\sum_i X_i)^2 = n\big(\sum_i X_i^2 - n\overline{X}^2\big) = n\sum_i (X_i - \overline{X})^2$.
2. 对于 $i \ne j$，$X_i - X_j$ 的均值为 0，方差为 $2\sigma^2$，所以 $\mathbb{E}[(X_i - X_j)^2] = 2\sigma^2$。共有 $\frac{n(n - 1)}{2}$ 对，因此 $\mathbb{E}[S^2] = \frac{1}{n(n - 1)} \cdot \frac{n(n - 1)}{2} \cdot 2\sigma^2 = \sigma^2$。
:::

::: solution exr:sdist-t1-cauchy
1. $V = Z'^2 \sim \chi^2(1)$ 与 $Z$ 独立，且 $\sqrt{V/1} = |Z'|$。所以由 @def:sdist-t 得 $T$ 服从 $t(1)$。
2. 点 $(Z', Z)$ 的角 $\Theta$ 在 $(-\pi, \pi]$ 上均匀分布。由于 $\tan$ 的周期为 $\pi$，$\tan\Theta$ 与 $\tan\Theta'$ 同分布，且 $\Theta'$ 在 $(-\frac\pi2, \frac\pi2)$ 上均匀分布，这就是柯西分布。
3. $\frac{Z}{Z'} = \frac{\varepsilon Z}{|Z'|}$ 与 $\varepsilon$ 具有 $Z'$ 的符号。符号 $\varepsilon$ 与 $|Z'|$ 和 $Z$ 无关，因此 $\varepsilon Z$ 服从标准正态分布且与 $|Z'|$ 独立。所以 $\frac{Z}{Z'}$ 服从 $\frac{Z}{|Z'|}$ 的分布。
:::

::: solution exr:sdist-helmert-three
1. 行是$\frac{1}{\sqrt3}(1, 1, 1)$、$\frac{1}{\sqrt2}(1, -1, 0)$和$\frac{1}{\sqrt6}(1, 1, -2)$。每行的长度为1，不同行之间的乘积是$0$。
2. $\mathbf{y} = (7\sqrt3, -\frac{3}{\sqrt2}, -\frac{9}{\sqrt6})^{\mathsf T}$。于是 $y_2^2 + y_3^2 = 4.5 + 13.5 = 18$，且 $\sum_i (x_i - 7)^2 = 9 + 0 + 9 = 18$。
3. $Y_1, Y_2, Y_3$相互独立，$Y_1 \sim \mathcal{N}(\sqrt3\,\mu, \sigma^2)$和$Y_2, Y_3 \sim \mathcal{N}(0, \sigma^2)$。
:::

::: solution exr:sdist-delta-log
1. 这里 $\sigma = \mu$，$g = \ln$，且 $g'(\mu) = \frac1\mu$，所以极限方差为 $\frac{\mu^2}{\mu^2} = 1$。
2. 对于泊松分布，$\sigma^2 = \mu$，而$\ln$给出方差$\frac{\mu}{\mu^2} = \frac1\mu$。根号$g(y) = \sqrt y$得到$\frac{\mu}{4\mu} = \frac14$，它不依赖于$\mu$。
:::

::: hint exr:sdist-normal-sample-helmert
由@prop:sdist-orthogonal-invariance知，$Y_1, \ldots, Y_n$相互独立，方差为$\sigma^2$，且$Y_2, \ldots, Y_n$的均值为0。则$\overline{X} = \frac{Y_1}{\sqrt n}$，并由@eq:sdist-helmert-split得$(n - 1)S^2 = Y_2^2 + \cdots + Y_n^2$。
:::

::: hint exr:sdist-slutsky-quotient
1. 对于 $\varepsilon > 0$，选取 $\delta$，使得当 $|y - c| < \delta$ 时 $|h(y) - h(c)| < \varepsilon$。
2. 使用$h(y) = \frac1y$，在$c \ne 0$处连续。
3. $\mathbb{P}(|Y_n - c| > \varepsilon) \le \mathbb{P}(Y_n \le c - \varepsilon) + 1 - \mathbb{P}(Y_n \le c + \frac\varepsilon2)$，并且 $c \pm \varepsilon$、$c + \frac\varepsilon2$ 是常数 $c$ 的分布函数的连续点。
:::

::: hint exr:sdist-t-density-conditional
被积函数是 $\frac{1}{\sqrt{2\pi k}} \frac{1}{2^{k/2}\Gamma(k/2)} v^{(k+1)/2 - 1} e^{-v(1 + t^2/k)/2}$。它是 @prop:sdist-t-density 的证明中 $(T, W)$ 的联合密度，写成 $T$ 的条件密度乘以 $V$ 的密度。
:::

::: hint exr:sdist-var-s2
1. $\operatorname{Var}(\chi^2(n - 1)) = 2(n - 1)$.
2. 取$\mu = 0$，并使用$(n - 1)S^2 = \sum_j X_j^2 - n\overline{X}^2$。然后$\mathbb{E}[\overline{X}\sum_j X_j^2] = \mu_3$和$\mathbb{E}[\overline{X}^3] = \frac{\mu_3}{n^2}$。
3. 用$\mu = 0$展开$\mathbb{E}[(\sum_j X_j^2 - n\overline{X}^2)^2]$；只有每个下标至少出现两次的乘积才有非零均值。
:::

::: hint exr:sdist-median
对称分布的中位数是 $m$，极限的方差是 $\frac{1}{4f(m)^2}$。

1. 平均数 $\sigma^2$，中位数 $\frac\pi2\sigma^2$。
2. 均值为 2，中位数为 1：中位数更好。
3. 均值没有这种形式的极限定理，因为 $\overline{X}$ 仍是柯西分布。中位数有 $\frac{\pi^2}{4} \approx 2.47$。
4. 均值 $3$，中位数 $\frac{3\pi^2}{16} \approx 1.85$，由 $f_3(0) = \frac{2}{\pi\sqrt3}$ 得。
:::

::: hint exr:sdist-student-z
1. $s^2 = \frac{n-1}{n}S^2$。在 @eq:sdist-t-density 中作变量代换，取 $k = n - 1$ 和 $t = \sqrt{n - 1}\,z$。
2. $V = \frac{ns^2}{\sigma^2} \sim \chi^2(n - 1)$，其中 $\mathbb{E}[V^j] = k(k + 2)\cdots(k + 2j - 2)$ 且 $k = n - 1$，这是 $\operatorname{Gamma}(\frac k2, \frac12)$ 的矩。
3. 对于 $n = 4$，$|z| > 1$ 表示在 $t(3)$ 下 $|t| > \sqrt3$ 成立，概率为 $2\,\mathrm{TSF}(\sqrt3, 3) \approx 0.182$。在 750 个样本中，约有 136 个，标准差接近 11。
:::

::: hint exr:sdist-fisher-geometry
1. $\overline{X} - \mu = \frac{\lVert \mathbf{D} \rVert\cos\theta}{\sqrt n}$，偏差向量的长度为 $\lVert \mathbf{D} \rVert\sin\theta = \sqrt{n - 1}\,S$。
2. $\theta$的密度在$(0, \pi)$上为$c_n\sin^{n-2}\theta$。
3. $\frac{dt}{d\theta} = -\frac{\sqrt{n - 1}}{\sin^2\theta}$和$\sin^2\theta = \frac{1}{1 + t^2/(n - 1)}$，所以$t$的密度与$\sin^n\theta = (1 + \frac{t^2}{n - 1})^{-n/2}$成正比。
:::

::: solution exr:sdist-tables-compute
该包还提供了 $t_{10,0.025} = 2.228$、$t_{60,0.025} = 2.000$、$t_{120,0.025} = 1.980$；$\chi^2_{1,0.05} = 3.841$、$\chi^2_{2,0.05} = 5.991 = -2\ln 0.05$、$\chi^2_{4,0.95} = 0.711$；$F_{3,20,0.05} = 3.098$、$F_{m,10,0.05} = 4.965, 4.103, 3.708, 3.326, 2.978$ 用于 $m = 1, 2, 3, 5, 10$，以及 $F_{1,10,0.05} = 4.965 = 2.2281^2$。在第4部分中，$t_{k,0.025} < 1.965$ 先用于 $k = 473$，其中为 $1.96499$。差值 $t_{k,0.025} - z_{0.025}$ 接近 $\frac{2.37}{k}$，因此在30处停止表格的规则其精度约为 $0.08$。
:::
