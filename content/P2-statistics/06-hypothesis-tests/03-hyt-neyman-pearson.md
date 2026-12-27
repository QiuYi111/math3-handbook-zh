---
title: 奈曼-皮尔逊引理
---

在水平为 $\alpha$ 的所有检验中，哪一个功效最大？本节回答两个假设都是简单假设时的这个问题：$H_0 : \theta = \theta_0$ 对 $H_1 : \theta = \theta_1$。记 $f_0$ 和 $f_1$ 为数据 $X$ 在两种分布下的概率密度或概率质量函数，$E_0$ 和 $E_1$ 为相应的期望。

对于离散数据，@def:hyt-test的检验无法覆盖所有情形，正如@sec:hyt-p-values中的二项分布例子所示。抛硬币填补了这一空白。

::: definition def:hyt-randomized (随机测试)
一个**随机化检验**是将样本空间映射到 $[0, 1]$ 的函数 $\phi$。在数据 $x$ 上，它以概率 $\phi(x)$ 拒绝 $H_0$，通过独立抽样实现。其功效函数为 $\beta(\theta) = E_\theta \phi(X)$，其大小是 $\beta$ 在 $\Theta_0$ 上的上确界。
:::

::: lean def:hyt-randomized
:::

一个@def:hyt-test的检验是情况$\phi = \mathbf 1_R$。

## 引理内容

可以把这看成一个预算问题。检验把显著性水平 $\alpha$ 分配给样本空间中的点：每个点 $x$ 花费 $f_0(x)$，换来 $f_1(x)$。最好的做法是先选比值 $\frac{f_1(x)}{f_0(x)}$ 最大的点，直到预算用完。

::: theorem thm:hyt-neyman-pearson (奈曼-皮尔逊)
设 $0 < \alpha < 1$，并设 $L(x) = \frac{f_1(x)}{f_0(x)}$，其中当 $f_0(x) = 0 < f_1(x)$ 时 $L(x) = \infty$。

1. 存在 $k \ge 0$ 和 $\gamma \in [0, 1]$，使得检验
$$ \phi^*(x) = \begin{cases} 1 & \text{if } L(x) > k , \\ \gamma & \text{if } L(x) = k , \\ 0 & \text{if } L(x) < k \end{cases} $$
大小为$E_0 \phi^*(X) = \alpha$。
2. 设 $\phi^*$ 是水平为 $\alpha$ 的任意检验，满足：对某个 $k \ge 0$，当 $f_1 > k f_0$ 时 $\phi^* = 1$，当 $f_1 < k f_0$ 时 $\phi^* = 0$。则对每个满足 $E_0 \phi(X) \le \alpha$ 的检验 $\phi$，都有 $E_1 \phi^*(X) \ge E_1 \phi(X)$。
:::

::: proof
先证第二部分。对每个 $x$，乘积 $(\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$ 都不小于 0。在 $f_1 > k f_0$ 处，$\phi^* = 1 \ge \phi$，两个因数都不小于 0。在 $f_1 < k f_0$ 处，$\phi^* = 0 \le \phi$，两个因数都不大于 0。在 $f_1 = k f_0$ 处，乘积为 0。对 $x$ 积分（或求和）：
$$ E_1 \phi^* - E_1 \phi \ge k\,(E_0 \phi^* - E_0 \phi) = k\,(\alpha - E_0 \phi) \ge 0 . $$

第一部分。在 $f_0$ 下，事件 $\{L = \infty\}$ 的概率为 0，所以 $L(X)$ 几乎必然取值于 $[0, \infty)$。设 $G(c) = P_0(L(X) > c)$。它是非增且右连续的，并且当 $c \to \infty$ 时 $G(c) \to 0$。设 $k = \inf\{c \ge 0 : G(c) \le \alpha\}$。由右连续性，$G(k) \le \alpha$。若 $k > 0$，则当 $c < k$ 时 $G(c) > \alpha$，所以 $P_0(L(X) \ge k) = \lim_{c \uparrow k} G(c) \ge \alpha$。若 $k = 0$，则 $P_0(L(X) \ge 0) = 1 \ge \alpha$。两种情形都有 $G(k) \le \alpha \le G(k) + P_0(L(X) = k)$。若分母为正，令 $\gamma = \frac{\alpha - G(k)}{P_0(L(X) = k)}$，否则令 $\gamma = 0$。于是 $E_0 \phi^* = G(k) + \gamma P_0(L(X) = k) = \alpha$。
:::

::: lean thm:hyt-neyman-pearson
:::

奈曼和皮尔逊在 1933 年的论文中证明了这个结果，用来寻找简单假设检验的最优区域[@neyman1933]。论文中没有叫它引理。奈曼从 1938 年开始称它为引理，到 1945 年，**奈曼-皮尔逊引理**这一名称已经公开出版[@miller2026n]。

检验 $\phi^*$ 是似然比检验：当备择假设比原假设更能解释数据，且似然比大于 $k$ 时，它拒绝原假设。在各水平为 $\alpha$ 的检验中，水平为 $\alpha$ 且功效最大的检验，称为水平为 $\alpha$ 的最优检验。该引理说明似然比检验就是这样的检验。@prop:hyt-no-two-sided-ump 的证明还说明：每个最优检验都与 $\phi^*$ 在集合 $\{L = k\}$ 之外一致，只差一个概率为 0 的集合。

## 三个例子

::: example ex:hyt-np-normal (正态分布的均值)
设 $X_1, \ldots, X_n$ 相互独立，服从分布 $\mathcal N(\mu, 1)$，检验 $\mu = 0$ 对 $\mu = \mu_1$，其中 $\mu_1 > 0$。似然比为
$$ L(x) = \prod_{i=1}^n \frac{e^{-(x_i - \mu_1)^2/2}}{e^{-x_i^2/2}} = \exp\Bigl(n \mu_1 \bar x - \frac{n \mu_1^2}{2}\Bigr) , $$
它是关于 $\bar x$ 的增函数。因此，当且仅当存在 $c$ 使 $\bar x > c$ 时，有 $L(x) > k$，而水平 $\alpha$ 确定了 $c = \frac{z_\alpha}{\sqrt n}$。最优检验就是 @prop:hyt-power-normal 中的 z 检验。$\mu_1$ 的值消去了：同一个检验对每个 $\mu_1 > 0$ 都是最优的。
:::

::: example ex:hyt-np-scale (平面上的两个正态分布)
设 $X = (X_1, X_2)$ 的两个坐标独立，每个坐标服从 $\mathcal N(0, \sigma^2)$，检验 $\sigma = 1$ 对 $\sigma = 2$。记 $r^2 = x_1^2 + x_2^2$，则
$$ L(x) = \frac{\frac{1}{8\pi} e^{-r^2/8}}{\frac{1}{2\pi} e^{-r^2/2}} = \frac14 e^{3 r^2 / 8} , $$
它是关于 $r^2$ 的增函数。$L$ 的等值线是以原点为心的圆，最优检验在圆盘外拒绝。在 $H_0$ 下，$r^2$ 服从 $\chi^2(2)$，其中 $P(r^2 > c) = e^{-c/2}$。水平 0.05 给出 $c = \chi^2_{2, 0.05} = 5.991$，即半径为 2.448 的圆盘。在 $H_1$ 下，$\frac{r^2}{4}$ 服从 $\chi^2(2)$，所以功效为 $e^{-5.991/8} = 0.473$。@fig:hyt-np-region 画出了这个区域。
:::

::: figure fig:hyt-np-region {fig=p2-hyt-np-region width=0.6}
@ex:hyt-np-scale 在 $(x_1, x_2)$ 的平面内。虚线圆是似然比 $L$ 的等高线。大小为 0.05 的最佳检验接受位于半径为 2.45 的阴影圆盘内的 $\sigma = 1$，拒绝圆盘外的点。
:::

::: example ex:hyt-np-binomial (二项分布的参数)
设$X$服从二项分布，参数为10和$p$，检验$p = \frac12$对$p = 0.8$。比值$L(x) = \frac{0.8^x \, 0.2^{10-x}}{0.5^{10}}$随$x$增大而增大，所以最优检验在$x$较大时拒绝。显著性水平$P(X \ge c)$在$c = 8$时为0.0547，在$c = 9$时为0.0107，没有$c$能使其等于0.05（@fig:hyt-randomized）。引理的第1部分取$k = L(8)$，在$X \ge 9$时拒绝，并且以概率
$$ \gamma = \frac{0.05 - 0.0107}{P(X = 8)} = \frac{0.0393}{0.04395} = 0.893 $$
当$X = 8$时拒绝。功效为$P_{0.8}(X \ge 9) + \gamma P_{0.8}(X = 8) = 0.3758 + 0.893 \cdot 0.3020 = 0.646$。
:::

::: figure fig:hyt-randomized {fig=p2-hyt-randomized width=1}
检验$c = 6, \ldots, 10$的显著性水平$P(X \ge c)$，检验对象是参数为$n = 10$和$p = \frac12$的二项分布计数。点与点之间的线段是随机化检验的显著性水平：当$X > c$时拒绝，当$X = c$时以概率$\gamma$拒绝。0.05处的虚线与连接$c = 9$和$c = 8$的线段交于$\gamma = 0.893$。
:::

::: pitfall pit:hyt-randomization (实际应用中的随机化检验)
实际中很少有人会因为骰子掷得好就拒绝原假设；两位分析者拿到同样的数据，也可能得出相反的结论。实际应用中，应报告p值，或者使用显著性水平为0.0107的非随机化检验，并说明这一点。随机化检验是理论上的工具：它让每一个$\alpha$都有最优检验存在，它的功效是非随机化检验功效的上界。
:::

::: check chk:hyt-neyman-pearson
1. 设$X$在$(0, 1)$上的密度为$f_\theta(x) = \theta x^{\theta - 1}$。根据一个观测值，求$\theta = 1$对$\theta = 2$的显著性水平为0.05的最佳检验及其功效。
2. 在@ex:hyt-np-binomial中，当满足$X \ge 9$时，非随机化检验的大小和功效分别是多少？
3. 为什么引理第2部分的证明需要$k \ge 0$？
:::
