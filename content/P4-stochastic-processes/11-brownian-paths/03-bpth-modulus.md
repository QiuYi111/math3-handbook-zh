---
title: Lévy连续模
---

令
$$ g(h) = \sqrt{2 h \log(1/h)} , \qquad 0 < h < 1 . $$ {#eq:bpth-g}
在$(0, 1/e)$上，函数$g$递增，因为$h \log(1/h)$的导数为$\log(1/h) - 1$。我们需要从两侧估计高斯尾部。

::: lemma lem:bpth-tails (双侧高斯尾部)
设$Z \sim N(0, 1)$的密度为$\varphi$。对$x > 0$，
$$ \frac{x}{1 + x^2} \, \varphi(x) \le \mathbb{P}(Z \ge x) \le \frac{\varphi(x)}{x} . $$
特别地，对于$x \ge 1$我们有$\mathbb{P}(Z \ge x) \ge \varphi(x) / (2x)$和$2 \, \mathbb{P}(Z \ge x) \le e^{-x^2/2}$。
:::

::: proof
上界是@prop:brown-gaussian-tail。$\varphi(u)/u$的导数是$-\varphi(u) (1 + u^{-2})$，所以
$$ \frac{\varphi(x)}{x} = \int_x^\infty \varphi(u) \Big(1 + \frac{1}{u^2}\Big) \, du \le \Big(1 + \frac{1}{x^2}\Big) \, \mathbb{P}(Z \ge x) , $$
这就是下界。对于$x \ge 1$使用$1 + x^2 \le 2x^2$和$2 / \sqrt{2\pi} < 1$。
:::

::: lean lem:bpth-tails
:::

@sec:bpth-opening中第一个问题的答案是**Lévy连续模定理**。

::: theorem thm:bpth-levy-modulus (Lévy连续模) {lean="none: Lévy's modulus needs a long dyadic argument on top of the Gaussian tail bounds, which is not in Lean yet"}
设$B$为布朗运动。几乎必然地
$$ \lim_{h \downarrow 0} \; \sup_{0 \le t \le 1 - h} \frac{\lvert B_{t+h} - B_t \rvert}{g(h)} = 1 \qquad \text{and} \qquad \lim_{h \downarrow 0} \; \sup_{\substack{0 \le s < t \le 1 \\ t - s \le h}} \frac{\lvert B_t - B_s \rvert}{g(h)} = 1 . $$
:::

::: proof
令$\omega(h)$为$\lvert B_t - B_s \rvert$在$s, t \in [0, 1]$且$\lvert t - s \rvert \le h$时的最大值，令$M(h)$为$\lvert t - s \rvert = h$时的最大值。于是$M(h) \le \omega(h)$。令$0 < \varepsilon < 1$。我们证明，几乎必然地，对所有小的$h$都有$\omega(h) \le (1 + 2\varepsilon) g(h)$和$M(h) \ge (1 - 2\varepsilon) g(h)$。只要不在某个零概率事件中，取$\varepsilon = \frac1k$，$k = 2, 3, \ldots$，两个极限就由这些结论推出。

*第一步：网格上的时间。* 选取$\delta \in (0, \frac12)$，使得$(1 - \delta)(1 + \varepsilon)^2 > 1 + \delta$成立。对$n \ge 2$，令$K_n$为满足$0 \le i < j \le 2^n$和$k = j - i \le 2^{n\delta}$的数对集合，最多有$2^n \cdot 2^{n\delta}$个数对。对其中一个数对，@lem:bpth-tails给出
$$ \begin{aligned} \mathbb{P}\Big( \lvert B_{j 2^{-n}} - B_{i 2^{-n}} \rvert > (1 + \varepsilon) \, g(k 2^{-n}) \Big) &= 2 \, \mathbb{P}\Big( Z > (1 + \varepsilon) \sqrt{2 \log(2^n / k)} \Big) \\ &\le \Big(\frac{k}{2^n}\Big)^{(1 + \varepsilon)^2} \le 2^{-n (1 - \delta)(1 + \varepsilon)^2} . \end{aligned} $$
该引理可以应用，因为$2 \log(2^n/k) \ge 2 n (1 - \delta) \log 2 \ge n \log 2 \ge 1$。这些界在$K_n$上求和至多为$2^{n (1 + \delta) - n (1 - \delta)(1 + \varepsilon)^2}$，而这个和关于$n$收敛。由@thm:borel-cantelli-first可知，几乎必然存在$N$，使得
$$ \lvert B_{j 2^{-n}} - B_{i 2^{-n}} \rvert \le (1 + \varepsilon) \, g\big((j - i) 2^{-n}\big) \qquad \text{for all } n \ge N \text{ and } (i, j) \in K_n . $$ {#eq:bpth-grid-pairs}
情形$j = i + 1$用$2 g(2^{-l})$来界定第$l \ge N$层的每一步。

*第二步：所有时刻。* 固定一条满足@eq:bpth-grid-pairs的路径。令$0 \le s < t \le 1$，令$h = t - s$很小，并选取$n$使得
$$ 2^{-(n+1)(1 - \delta)} \le h < 2^{-n (1 - \delta)} . $$
令$i 2^{-n}$为不早于$s$的最小网格时刻，$j 2^{-n}$为不晚于$t$的最大网格时刻。若$h$很小，则$n \ge N$和$h 2^n \ge 2^{n\delta - 1} \ge 2$，从而$i < j$和$j - i \le h 2^n < 2^{n\delta}$。所以$(i, j) \in K_n$。由于$g$在$0$附近递增，两个网格时刻之间的增量不超过$(1 + \varepsilon) g(h)$。

对$l \ge n$，令$s_l$为满足$s_l \ge s$的$2^{-l}$的最小倍数。则$s_n = i 2^{-n}$，$s_l \downarrow s$，且$s_l - s_{l+1}$是$0$或$2^{-(l+1)}$。由路径的连续性
$$ \lvert B_{s_n} - B_s \rvert \le \sum_{l > n} 2 g(2^{-l}) \le 14 \, g(2^{-n}) . $$
最后一步注意，对$l \ge 2$有$g(2^{-l-1}) / g(2^{-l}) = \sqrt{(l+1)/(2l)} \le \sqrt{3/4}$，因此$g(2^{-l})$关于$l > n$求和至多为$7 g(2^{-n})$。在终点$t$处也有同样的界。所以
$$ \lvert B_t - B_s \rvert \le (1 + \varepsilon) \, g(h) + 28 \, g(2^{-n}) . $$
现在$g(2^{-n})^2 = 2 n 2^{-n} \log 2$，且$g(h)^2 = 2h \log(1/h) \ge 2^{-n(1 - \delta)} \, n (1 - \delta) \log 2$，因为$h \ge \frac12 2^{-n(1 - \delta)}$。所以$g(2^{-n})^2 / g(h)^2 \le 2 \cdot 2^{-n\delta} / (1 - \delta)$，当$h \downarrow 0$时它趋于$0$。这就给出了：对$[0, 1]$中所有满足$t - s \le h_0$的$s < t$，有$\lvert B_t - B_s \rvert \le (1 + 2\varepsilon) g(t - s)$，其中$h_0$依赖于路径。由于$g$在$0$附近递增，对所有小的$h$有$\omega(h) \le (1 + 2\varepsilon) g(h)$。

*步骤3：$h = \frac1m$的下界。* $m$个增量$B_{(k+1)/m} - B_{k/m}$（$0 \le k < m$）独立，且都服从$N(0, \frac1m)$分布。设$x_m = (1 - \varepsilon) \sqrt{2 \log m}$，$p_m = \mathbb{P}(Z > x_m)$。若$m$较大，则$x_m \ge 1$，且@lem:bpth-tails给出
$$ m \, p_m \ge \frac{m}{2 \sqrt{2\pi} \, x_m} \, m^{-(1 - \varepsilon)^2} \ge m^{\varepsilon/2} , $$
因为$1 - (1 - \varepsilon)^2 \ge \varepsilon$。所以
$$ \mathbb{P}\Big( M\big(\tfrac1m\big) \le (1 - \varepsilon) \, g\big(\tfrac1m\big) \Big) \le (1 - p_m)^m \le e^{-m p_m} \le e^{-m^{\varepsilon/2}} . $$
这些数的和有限。由第一Borel-Cantelli引理，几乎必然地，对所有足够大的$m$，从$\frac{k}{m}$到$\frac{k+1}{m}$的某一步大于$(1 - \varepsilon) g(\frac1m)$。

*步骤4：所有$h$的下界。* 设$\frac{1}{m+1} < h \le \frac1m$，并对这个$m$取第3步中的那一步。由$t = \frac{k}{m}$有$t + h \le 1$，且$t + h$与$\frac{k+1}{m}$相差至多$\frac1m - \frac{1}{m+1} \le \frac{1}{m^2}$。由第2步，对所有足够大的$m$，
$$ M(h) \ge \lvert B_{t+h} - B_t \rvert \ge (1 - \varepsilon) \, g\big(\tfrac1m\big) - \omega\big(\tfrac{1}{m^2}\big) \ge (1 - \varepsilon) \, g(h) - 3 \, g\big(\tfrac{1}{m^2}\big) . $$
这里$g(m^{-2}) = 2 \sqrt{\log m} / m$，且$g(h) \ge g(\frac{1}{m+1}) = \sqrt{2 \log(m+1) / (m+1)}$。所以对所有足够大的$m$，最后一项小于$\varepsilon g(h)$。
:::

上界是统一的：一个随机$h_0$适用于所有配对$s, t$。针对每一对固定配对，仅需考虑大小$\sqrt h$即可。因子$\sqrt{\log(1/h)}$是选择约$1/h$个位置中最差情况所付出的代价。

@fig:bpth-modulus将定理与五条模拟路径作比较。该商趋近于$1$并不快。

::: figure fig:bpth-modulus {fig=p4-bpth-modulus width=1.0 panels=2}
由numpy种子$1$到$5$的$2^{20}$步、共五条模拟路径，在$h = 2^{-j}$（$j = 2, \ldots, 20$）时，网格时间上的最大增量$M(h)$。(a)$M(h) / \sqrt h$对$j$作图，预测$\sqrt{2 \log(1/h)}$用虚线表示。(b)商$M(h) / g(h)$。对$10 \le j \le 18$，所有值都介于$0.93$与$1.23$之间。
:::

::: example ex:bpth-disjoint (极限有多慢？)
只取$n = 1/h$个互不相交的步。最大$\lvert \text{step} \rvert / \sqrt h$至多为$x$，其概率为$(1 - 2 \, \mathbb{P}(Z > x))^n$。在$\frac12$处（$n = 2^{20}$）这等于$x = 4.972$，而预测为$\sqrt{2 \log n} = 5.266$。商为$0.944$，接近@sec:bpth-opening中表格最后一行的$0.933$。对$n = 2^{100}$，商仍为$0.983$。误差只按$\log \log n / \log n$（@exr:bpth-median）减小。对$h = 2^{-16}$和重叠窗口，Go测试在$100$条$2^{20}$步的路径上得到介于$0.952$与$1.147$之间的商。
:::

存在随机时刻，路径沿序列$h \downarrow 0$（@exr:bpth-levy1948）以$g$的速率移动。在固定时刻它较慢，下一节说明此时它有多快。

::: check chk:bpth-modulus
1. 计算$g(10^{-6})$，并把它与增量的典型大小$10^{-3}$作比较。
2. 为什么该定理说明：在零概率事件之外，不存在路径$B$在$[0, 1]$上关于$\frac12$阶Hölder连续？
3. 哪一步证明使用了独立增量，哪一步使用了路径的连续性？
:::
