---
title: 核函数
---

在一阶自回归（AR(1)）链中，下一个状态是$aX_n + \varepsilon_{n+1}$，其噪声与过去无关。已知$X_0, \ldots, X_n$时，$X_{n+1}$的分布为$\mathcal{N}(aX_n, 1)$，且仅依赖于$X_n$。规则“从$x$转移到由$\mathcal{N}(ax, 1)$抽取的点”是一个从$\mathbb{R}$到$\mathbb{R}$的概率核（@def:cexp-kernel）。它相当于转移矩阵的作用。

::: definition def:mkv-kernel (马尔可夫核)
设$(E, \mathcal{E})$为一个可测空间。$E$上的**马尔可夫核**是一个从$E$到$E$的概率核$P$。若取值于$E$、关于滤子$(\mathcal{F}_n)$适配的序列$(X_n)_{n \ge 0}$满足下式，则称它是具有核$P$的马尔可夫链：
$$ \mathbb{P}(X_{n+1} \in B \mid \mathcal{F}_n) = P(X_n, B) \quad \text{almost surely, for each } n \ge 0 \text{ and } B \in \mathcal{E} . $$ {#eq:mkv-chain}
$X_0$的分布称为初始分布。
:::

在可数集$S$上，所有子集都可测时，核就是转移矩阵：$P(x, y) = P(x, \{y\})$，且$P(x, B) = \sum_{y \in B} P(x, y)$。取$\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$时，@eq:mkv-chain就是 P1 中的马尔可夫性质，@def:markov-chain。

核从右边作用于有界可测函数$f$，从左边作用于分布$\mu$：
$$ Pf(x) = \int_E f(y) \, P(x, dy) , \qquad \mu P(B) = \int_E P(x, B) \, \mu(dx) . $$
这里$Pf(x)$是从$x$出发走一步后$f$的均值，$\mu P$是从分布$\mu$出发走一步后的分布。在可数集上，它们分别是列向量$Pf$和行向量$\mu P$。两个核的复合为
$$ PQ(x, B) = \int_E Q(y, B) \, P(x, dy) , $$
先走一步$P$，再走一步$Q$。在可数集上，$PQ$就是矩阵乘积。

::: example ex:mkv-ar1 (一阶自回归链的核)
对于$P(x, \cdot) = \mathcal{N}(ax, 1)$和$f(y) = y$，$Pf(x) = ax$。对于$f(y) = y^2$，$Pf(x) = a^2 x^2 + 1$，这是$\mathcal{N}(ax, 1)$的二阶矩。从$x$出发，链经$n$步后位于$a^n x + \sum_{k=1}^{n} a^{n-k} \varepsilon_k$，所以
$$ P^n(x, \cdot) = \mathcal{N}\Big( a^n x, \, \frac{1 - a^{2n}}{1 - a^2} \Big) \quad \text{for } a^2 \ne 1 . $$
当$\lvert a \rvert < 1$时，对每个$x$，它都趋于$\pi = \mathcal{N}\big(0, \frac{1}{1 - a^2}\big)$。当$a = 0.5$时，$\pi$的方差是$\frac43$，即开篇表中的值。分布$\pi$是平稳的：若$X_0 \sim \pi$，则$aX_0 + \varepsilon_1$服从均值为$0$、方差为$\frac{a^2}{1 - a^2} + 1 = \frac{1}{1 - a^2}$的正态分布。因此，$\pi P = \pi$。
:::

@fig:mkv-kernel画出这个核及其各次幂。

::: figure fig:mkv-kernel {fig=p3-mkv-kernel width=1.0 panels=2}
参数$a = 0.5$的一阶自回归（AR(1)）链的核。（a）$P(x, \cdot) = \mathcal{N}(x / 2, 1)$在$x = -4, -2, 0, 2, 4$处的密度。（b）从$X_0 = 3$出发时$X_n$的分布$\delta_3 P^n$，其中$n = 1, 2, 4, 8$，平稳分布$\mathcal{N}(0, \frac43)$用虚线表示。由$n = 8$可知，两条曲线之差小于$0.01$。
:::

::: proposition prop:mkv-kernel-compose (核的复合)
设$P$和$Q$是$E$上的马尔可夫核，$f$是有界可测函数，$\mu$是$E$上的分布。

1. $Pf$有界且可测，且$PQ$是马尔可夫核。
2. $(PQ) f = P(Qf)$，$\mu(PQ) = (\mu P) Q$，和$\int Pf \, d\mu = \int f \, d(\mu P)$。
3. 若$(X_n)$是具有核$P$的马尔可夫链，则$\mathbb{E}[f(X_{n+m}) \mid \mathcal{F}_n] = P^m f(X_n)$对$m \ge 0$成立。
:::

::: proof
第一部分中，$P\mathbf{1}_B(x) = P(x, B)$由核的定义可知是可测的。由线性性，对每个简单函数$f$，$Pf$都是可测的。有界可测函数$f \ge 0$是简单函数的递增极限（N6，@thm:mfn-simple-approx），所以由单调收敛定理（N6，@thm:mct-monotone），$Pf$是可测的。一般情形记作$f = f^+ - f^-$。现在$PQ(x, B) = P(Q\mathbf{1}_B)(x)$关于$x$可测，并由单调收敛定理关于$B$可数可加，且$PQ(x, E) = 1$。

第二部分中，每个恒等式的两边关于$f$都是线性的，并且可过渡到递增极限。因此只需在$f = \mathbf{1}_B$时验证，此时$(PQ)\mathbf{1}_B = P(Q\mathbf{1}_B)$就是$PQ$的定义。恒等式$\int Pf \, d\mu = \int f \, d(\mu P)$以同样的方式得到，结合$f = Q(\cdot, B)$便得$\mu(PQ) = (\mu P)Q$。

第三部分中，@eq:mkv-chain说明$\mathbb{E}[\mathbf{1}_B(X_{n+1}) \mid \mathcal{F}_n] = P\mathbf{1}_B(X_n)$。由简单函数和条件期望的单调收敛，可将其推广到$\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = Pf(X_n)$。再由塔式法则和对$m$的归纳，
$$ \mathbb{E}[f(X_{n+m+1}) \mid \mathcal{F}_n] = \mathbb{E}\big[ \mathbb{E}[f(X_{n+m+1}) \mid \mathcal{F}_{n+m}] \bigm| \mathcal{F}_n \big] = \mathbb{E}[Pf(X_{n+m}) \mid \mathcal{F}_n] = P^m (Pf)(X_n) . $$
由第2部分可知，$P^m(Pf) = P^{m+1} f$。
:::

在可数集上取$f = \mathbf{1}_{\{y\}}$，第3部分给出$\mathbb{P}(X_{n+m} = y \mid X_n = x) = P^m(x, y)$，而$P^{m+k} = P^m P^k$是 Chapman-Kolmogorov 方程（P1，@thm:chapman-kolmogorov）。Go 函数`KernelApply`、`MeasureApply`和`Compose`作用于有限集。对于下面矩阵给出的随机游走，取$f = (1, 2, 4)$，它们给出$Pf = (1.5, 2.25, 3)$和$P^2 f = P(Pf) = (1.875, 2.25, 2.625)$：
$$ P = \begin{pmatrix} 0.5 & 0.5 & 0 \\ 0.25 & 0.5 & 0.25 \\ 0 & 0.5 & 0.5 \end{pmatrix} , \qquad P^2 = \begin{pmatrix} 0.375 & 0.5 & 0.125 \\ 0.25 & 0.5 & 0.25 \\ 0.125 & 0.5 & 0.375 \end{pmatrix} . $$

::: check chk:mkv-kernels
1. 对于参数$a = 0.5$的 AR(1) 核，用两种方法求$f(y) = y^2$时的$P^2 f(x)$：一是对$P$应用两次，二是由分布$P^2(x, \cdot)$求得。
2. 对于上面的矩阵$P$，验证$\pi = (\frac14, \frac12, \frac14)$满足$\pi P = \pi$。
3. 为什么核 $P(x, \cdot) = \delta_{2x}$ 在 $\mathbb{R}$ 上是一个马尔可夫核？它对应哪个链？
:::
