---
title: 分布收敛
---

中心极限定理是关于依分布收敛的命题（@def:convergence-in-distribution）。回顾定义：$X_n \xrightarrow{d} X$，即对 $F_X$ 的每个连续点 $x$，都有 $F_{X_n}(x) \to F_X(x)$。这些随机变量不必定义在同一个概率空间上，因为用到的只有它们的分布函数。本节汇集本章其余部分要用到的关于这一收敛方式的事实。

## 为何仅考虑连续点

常数 $X_n = \frac1n$ 收敛到 0，但对每个 $n$ 都有 $F_{X_n}(0) = 0$，而极限的分布函数满足 $F(0) = 1$。分布函数序列可以在除去极限函数跳跃点之外的所有点收敛，因此定义必须允许这种情形。对中心极限定理来说，极限 $\Phi$ 是连续的，所以条件在每个 $x$ 处都成立。但 $Z_n$ 的分布本身可能有跳跃，例如抛硬币次数之和。下一个例子中，序列是离散的，但极限是连续的。

::: example ex:clt-geometric-exponential (几何等待时间变为指数分布。)
设 $\lambda > 0$。对 $n > \lambda$，设 $G_n$ 服从成功概率为 $p_n = \frac{\lambda}{n}$ 的几何分布（@def:geometric），于是对 $k = 0, 1, 2, \ldots$ 有 $\mathbb{P}(G_n > k) = (1 - p_n)^k$。把每个长度为 $\frac1n$ 的时间步看成一个试验。实际的等待时间是 $T_n = \frac{G_n}{n}$。对 $x \ge 0$，
$$ \mathbb{P}(T_n > x) = \mathbb{P}(G_n > nx) = \Big(1 - \frac{\lambda}{n}\Big)^{\lfloor nx \rfloor} . $$
指数是 $nx - \theta$ 与 $0 \le \theta < 1$ 的乘积。因子 $(1 - \frac{\lambda}{n})^{-\theta}$ 趋于 1，而根据 @prop:elem-exp-limit 有 $(1 - \frac{\lambda}{n})^{nx} \to e^{-\lambda x}$。所以对每个 $x$，$\mathbb{P}(T_n \le x) \to 1 - e^{-\lambda x}$，并且 $T_n$ 依分布收敛于速率为 $\lambda$ 的指数随机变量（@prop:exponential-geometric-limit）。每个 $T_n$ 都是离散的，但极限有密度。
:::

::: example ex:clt-maximum (许多等待时间中的最大值)
设$X_1, X_2, \ldots$是相互独立同分布的指数随机变量，速率均为1，且设$M_n = \max(X_1, \ldots, X_n)$。当每个$X_i$满足时，最大值至多为$x$，因此$\mathbb{P}(M_n \le x) = (1 - e^{-x})^n$对$x \ge 0$成立。最大值的增长趋势约为$\ln n$。进行平移：对每个实数$x$和每个$n > e^{-x}$，
$$ \mathbb{P}(M_n - \ln n \le x) = \Big(1 - \frac{e^{-x}}{n}\Big)^n \to \exp(-e^{-x}) . $$
极限$G(x) = \exp(-e^{-x})$连续且从0增加到1，因此是一个分布函数，它是**Gumbel定律**。此处正确的中心化是$\ln n$，且无需缩放。$X_i$的和需要中心化$n$和缩放$\sqrt n$。每个问题都有其自身的归一化，而极限分布依赖于它。
:::

## 一致收敛

函数点态收敛通常较弱。对于极限连续的分布函数，其收敛是自动一致的。波利亚于1920年在其命名中心极限定理的论文中证明了这一点[@polya1920]。

::: proposition prop:clt-polya (波利亚定理)
设$F_1, F_2, \ldots$和$F$为分布函数。假设$F$连续，且对每个实数$x$有$F_n(x) \to F(x)$。则
$$ \sup_{x \in \mathbb{R}} |F_n(x) - F(x)| \to 0 . $$
:::

::: proof
设$k \ge 1$为整数。由于$F$是连续且从0增加到1的，根据中间值定理（@thm:intermediate-value），存在点$x_1 \le x_2 \le \cdots \le x_{k-1}$使得$F(x_j) = \frac{j}{k}$成立。令$x_0 = -\infty$和$x_k = +\infty$，并采用约定$F_n(-\infty) = F(-\infty) = 0$和$F_n(+\infty) = F(+\infty) = 1$。

每个实数$x$都位于一个区间$[x_j, x_{j+1}]$内。$F_n$和$F$都是递增的，所以
$$ F_n(x) - F(x) \le F_n(x_{j+1}) - F(x_j) = F_n(x_{j+1}) - F(x_{j+1}) + \frac1k , $$
$$ F_n(x) - F(x) \ge F_n(x_j) - F(x_{j+1}) = F_n(x_j) - F(x_j) - \frac1k . $$
设 $m_n = \max_{0 \le j \le k} |F_n(x_j) - F(x_j)|$。两条直线对每个 $x$ 给出 $|F_n(x) - F(x)| \le m_n + \frac1k$。最大值 $m_n$ 是在有限个点上取到，且每一项趋于 0，因此 $m_n \to 0$。于是对所有足够大的 $n$ 有 $\sup_x |F_n(x) - F(x)| \le \frac2k$。由于 $k$ 是任意的，上确界趋于 0。
:::

::: lean prop:clt-polya
:::

对于中心极限定理，这意味着$|\mathbb{P}(Z_n \le x) - \Phi(x)|$对所有$x$都变得很小。因此，即使$a$和$b$随着$n$变化，$\mathbb{P}(a < Z_n \le b) \to \Phi(b) - \Phi(a)$依然成立。正态近似@eq:clt-approx利用了这一点。@sec:clt-berry-esseen给出了上确界的速率。

@fig:clt-cdf展示了硬币抛掷次数之和的上确界。阶梯状图形在跳跃处离$\Phi$很远。最大的跳跃出现在 0 处，此时$\mathbb{P}(S_n = 0) \approx \sqrt{\frac{2}{\pi n}}$对偶数$n$成立。因此距离至少约为$\frac{0.4}{\sqrt n}$，并且不能比$\frac{1}{\sqrt n}$更快地减小。

::: figure fig:clt-cdf {fig=p1-clt-cdf width=1}
$Z_n = \frac{S_n}{\sqrt n}$的分布函数，其中$S_n$是$n$个独立符号$\pm 1$的和，每个符号取正负值的概率各为$\frac12$，图中为$n = 4, 16, 64$，虚线表示$\Phi$。到$\Phi$的最大距离为$0.1875$、$0.098$和$0.050$。这些最大距离都出现在 0 处的跳跃上，等于该跳跃高度的一半，即$\frac12 \mathbb{P}(S_n = 0)$。
:::

## 仿射变换

我们常常已知一个数列的极限，又想求缩放后数列的极限。例如，关于$Z_n$的定理给出了$n$很大时$\overline{X}_n$的分布，而@sec:clt-general使用了随$n$变化的缩放因子。规则与我们的预期一致，证明中用一个关于分布函数的事实。

分布函数$F$至多有可数多个跳跃。确实，这些跳跃是$[0, 1]$中互不相交的部分，因此对于每个$k$，至多有$k$个跳跃的大小超过$\frac1k$。因此，$F$的连续点在每个区间中都有一个，即它们是稠密的。

::: proposition prop:clt-affine (仿射变换保持分布收敛)
设 $Z_n \xrightarrow{d} Z$。设 $a_n \to a$ 和 $b_n \to b$ 为实数，满足 $a_n > 0$ 和 $a > 0$。则 $a_n Z_n + b_n \xrightarrow{d} aZ + b$。
:::

::: proof
设$F_n$和$F$分别为$Z_n$和$Z$的分布函数。则$\mathbb{P}(a_n Z_n + b_n \le y) = F_n(y_n)$其中$y_n = \frac{y - b_n}{a_n}$，且$\mathbb{P}(aZ + b \le y) = F(x)$其中$x = \frac{y - b}{a}$。设$y$是第二个函数的连续点，于是$F$在$x$处连续。设$\varepsilon > 0$。

由于$F$在$x$处连续，且$F$的连续点是稠密的，所以存在$F$的连续点$x' < x < x''$，满足$F(x'') - F(x') < \varepsilon$。我们有$y_n \to x$，因此对所有充分大的$n$有$x' < y_n < x''$。由于$F_n$递增，
$$ F_n(x') \le F_n(y_n) \le F_n(x'') . $$
左边趋向于 $F(x') > F(x) - \varepsilon$，右边趋向于 $F(x'') < F(x) + \varepsilon$。因此 $|F_n(y_n) - F(x)| < 2\varepsilon$ 对所有大的 $n$ 成立。
:::

::: lean prop:clt-affine
:::

当$a_n = \frac{\sigma}{\sqrt n}$时，该因子趋于 0，所给命题不适用。这是正确的：$\overline{X}_n = \mu + \frac{\sigma}{\sqrt n} Z_n$收敛于常数$\mu$，这就是弱大数定律（@thm:weak-law）。中心极限定理则用大小为$\sqrt n$的放大镜来考察同样的误差。

::: pitfall pit:clt-no-density (分布函数的收敛不等于密度的收敛)
依分布收敛并不说明密度或单点概率的情况。硬币抛掷次数之和没有密度，而$\mathbb{P}(Z_n = 0) \approx \sqrt{\frac{2}{\pi n}}$，但在正态极限下$\mathbb{P}(Z = 0) = 0$。关于单个取值的概率的陈述需要局部极限定理，例如@thm:de-moivre-laplace的局部形式。即使每个$Z_n$都有密度，这些密度也不一定收敛到$\varphi$。
:::

::: check chk:clt-distribution
1. 设$X_n$在$\{\frac1n, \frac2n, \ldots, \frac nn\}$上服从均匀分布。证明$X_n \xrightarrow{d} U$，其中$U$在$[0, 1]$上服从均匀分布。
2. 第1部分中的收敛对$x$一致吗？请结合@prop:clt-polya并给出直接的界来回答。
3. 若$Z_n \xrightarrow{d} Z$，其中$Z$服从标准正态分布，则$3 - 2Z_n$依分布收敛于什么？
:::
