---
title: 效率
---

秩检验对每一个连续分布都保持其显著性水平。当数据服从正态分布时，它在功效上有什么损失？当数据不服从正态分布时，它又有什么优势？本节用样本量的比值来量度这种损失，并证明：对于 Wilcoxon 检验相对于 $t$ 检验的情况，这个比值永远不会很大。

## 渐近相对效率

考虑一个单样本问题，其密度为 $f(x - \theta)$，其中 $f$ 关于 0 对称，方差为 $\sigma^2$；检验 $H_0 : \theta = 0$ 对 $\theta > 0$。两个水平为 $\alpha$ 的检验，可以按在同一备择假设下达到相同功效所需的样本量来比较。对于固定的备择假设，两者的功效都趋于 1，因此这种比较使用的是当 $n$ 增大时趋近于 $H_0$ 的备择假设。

::: definition def:perm-are (渐近相对效率) {lean="none: a limit of the least sample sizes over all levels, powers and sequences of alternatives; the module has no families of tests with their power functions"}
固定 $\alpha$ 和功效 $\beta \in (\alpha, 1)$。对于备择假设 $\theta_\nu \to 0$，令 $n_1(\nu)$ 和 $n_2(\nu)$ 分别为水平为 $\alpha$ 的检验 1 和检验 2 在 $\theta_\nu$ 处达到功效 $\beta$ 所需的最小样本量。检验 2 相对于检验 1 的**渐近相对效率**是 $\frac{n_1(\nu)}{n_2(\nu)}$ 的极限，前提是该极限存在，且不依赖于 $\alpha$、$\beta$ 和序列 $\theta_\nu$。
:::

效率为 0.9 意味着，检验 2 所需的观测次数约是检验 1 的 $\frac{1}{0.9} = 1.11$ 倍。Pitman 方法根据统计量的均值和方差来计算它 [@vandervaart1998，第 14 章]。假设某检验在 $T_n$ 较大时拒绝原假设，并且在 $\theta = 0$ 附近，$\sqrt n \, (T_n - \mu(\theta))/\tau(\theta)$ 趋于标准正态分布，且对 $\theta$ 一致地成立；其中 $\mu$ 可导，$\tau$ 连续。该检验的效能为 $e = \frac{\mu'(0)^2}{\tau(0)^2}$，检验 2 相对于检验 1 的效率为 $\frac{e_2}{e_1}$。我们直接使用这一结果，不给出证明。

::: proposition prop:perm-are-sign (符号检验的效率) {lean="none: rests on def:perm-are"}
设$f$在0处连续且满足$f(0) > 0$。符号检验相对于t检验的效率（@prop:hyt-t-test）为$4 \sigma^2 f(0)^2$。对于正态分布，其值为$\frac{2}{\pi} = 0.637$。
:::

::: proof
对于 $t$ 检验，取 $T_n = \bar X$：$\mu(\theta) = \theta$ 和 $\tau = \sigma$，所以 $e_t = \frac{1}{\sigma^2}$。由 Slutsky 定理（@thm:sdist-slutsky），把 $\sigma$ 换成样本标准差不会改变极限。对于符号检验，取 $T_n = \frac Sn$，即指示变量 $1\{X_i > 0\}$ 的均值：$\mu(\theta) = P_\theta(X > 0) = \int_{-\theta}^\infty f(x) \, dx$，所以 $\mu'(0) = f(0)$，且 $\tau(0) = \frac12$。因此 $e_s = 4 f(0)^2$，比值为 $4 \sigma^2 f(0)^2$。对于正态分布，$f(0) = \frac{1}{\sigma \sqrt{2\pi}}$ 给出 $\frac{4}{2\pi}$。
:::

所以对于正态数据，符号检验所需的观测次数约为 $t$ 检验的 $\frac{\pi}{2} = 1.57$ 倍。对于拉普拉斯分布 $f(x) = \frac12 e^{-|x|}$，当 $\sigma^2 = 2$ 且 $f(0) = \frac12$ 时，效率为 2。

对于符号秩检验，同样的方法给出效能 $12 \bigl(\int f^2\bigr)^2$，它相对于 $t$ 检验的效率为
$$ e_{W, t}(f) = 12 \, \sigma^2 \Bigl( \int_{-\infty}^\infty f(x)^2 \, dx \Bigr)^2 . $$ {#eq:perm-are-wilcoxon}
相同的值也适用于秩和检验与两样本t检验（@prop:hyt-two-sample）[@hodges1956]。对于正态分布$\int f^2 = \frac{1}{2 \sigma \sqrt \pi}$，有$e_{W,t} = \frac{3}{\pi} = 0.955$。对于拉普拉斯分布，其值为1.5；而对于柯西分布，$t$检验失效，效率为无穷大。

## 霍奇斯与莱曼的界

::: theorem thm:perm-hodges-lehmann-bound (威尔科克森检验的效率至少为0.864)
对于每一个方差 $\sigma^2 > 0$ 有限的密度 $f$，
$$ 12 \, \sigma^2 \Bigl(\int f^2\Bigr)^2 \ge \frac{108}{125} = 0.864 , $$
当且仅当 $f(x) = \frac{3}{20\sqrt5} (5 - x^2)$ 在 $[-\sqrt5, \sqrt5]$ 上，且在其他地方为 0 时，等号成立。
:::

::: proof
平移 $f$ 不会改变 $\int f^2$ 或 $\sigma^2$，而 $f_c(x) = \frac1c f(\frac xc)$ 的 $\int f_c^2 = \frac1c \int f^2$ 和方差 $c^2 \sigma^2$ 也保持不变。因此，在这些变换下左端不变，我们可以假设 $f$ 的均值为 0、方差为 1。于是 $\int f = 1$ 且 $\int x^2 f = 1$。

设 $a = \frac{3}{20\sqrt5}$，$g(x) = a(5 - x^2)$ 对所有 $x$ 成立，且 $h = \max(g, 0)$（即该命题中的密度）。对每一个 $x$，$(f - h)^2 \ge 0$ 给出 $f^2 \ge 2fh - h^2$，而由 $f \ge 0$ 和 $h \ge g$ 得到 $fh \ge fg$。因此
$$ \int f^2 \ge 2 \int f g - \int h^2 = 2a(5 - 1) - \int h^2 = \frac{6}{5\sqrt5} - \int h^2 . $$
直接积分可得 $\int h^2 = a^2 \int_{-\sqrt5}^{\sqrt5} (5 - x^2)^2 \, dx = a^2 \cdot \frac{80\sqrt5}{3} = \frac{3}{5\sqrt5}$。因此 $\int f^2 \ge \frac{3}{5\sqrt5}$，且 $12 (\int f^2)^2 \ge 12 \cdot \frac{9}{125} = \frac{108}{125}$。当 $f = h$ 时，每一步都取等号，且 $h$ 的方差为 1。
:::

::: lean thm:perm-hodges-lehmann-bound
:::

霍奇斯和莱曼于1956年证明了这个界 [@hodges1956]。在最坏情况下，Wilcoxon 检验所需的观测次数是 $t$ 检验的 $\frac{125}{108} = 1.16$ 倍；对于重尾分布，它所需的观测次数可以少得多。符号检验没有这样的下限：对于均匀分布，$4 \sigma^2 f(0)^2 = \frac13$。

## 通过模拟计算功效

效率是小位移、大样本极限下的性质。@fig:perm-power 通过模拟计算 $n = 20$ 时的功效。对于正态数据，$t$ 检验与 Wilcoxon 检验很接近（位移为 0.5 时功效分别为 0.56 和 0.54），而符号检验落后（0.39）。对于柯西数据，次序颠倒：位移为 1 时，$t$ 检验的功效为 0.18，Wilcoxon 检验为 0.51，符号检验为 0.62。柯西分布下，对于 Wilcoxon 检验，$12 (\int f^2)^2 = \frac{3}{\pi^2}$ 是 $4 f(0)^2 = \frac{4}{\pi^2}$，因此符号检验是两者中更好的一个。

::: figure fig:perm-power {fig=p2-perm-power width=0.82}
在水平 0.05 下，当 $n = 20$、位移为 $\theta$ 时双侧单样本检验的功效。（a）正态数据。（b）柯西数据。每个 $\theta$ 处使用 2000 个样本（随机种子 85）。曲线分别为 $t$ 检验（实线）、Wilcoxon 符号秩检验（虚线）和符号检验（点线）。
:::

数据服从正态分布时，秩检验损失很小，还能防范重尾。本节的数据正说明了这一点。

::: check chk:perm-efficiency
1. 如果测试2相对于测试1的效率是0.637，当测试1需要100个观测值时，测试2大约需要多少个观测值？
2. 求对数密度 $f(x) = \frac{e^{-x}}{(1 + e^{-x})^2}$（方差为 $\frac{\pi^2}{3}$）下，符号检验相对于 $t$ 检验的效率。
3. 为什么@thm:perm-hodges-lehmann-bound的证明需要$h \ge g$而不仅仅依赖于$h = g$在$[-\sqrt5, \sqrt5]$上？
:::
