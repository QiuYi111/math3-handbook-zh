---
title: 直方图的收敛性
---

设 $S_n$ 为抛一枚正面概率为 $p$ 的硬币 $n$ 次时正面的次数，其中 $0 < p < 1$。标准化后的计数
$$ X_n = \frac{S_n - np}{\sqrt{np(1 - p)}} $$
取 $n + 1$ 个值 $(k - np)/\sqrt{np(1-p)}$，相邻间距为 $h_n = 1/\sqrt{np(1-p)}$。由棣莫弗-拉普拉斯定理（@thm:de-moivre-laplace），$X_n$ 依分布趋于标准正态变量 $Z$。本节讨论 $X_n$ 的分布在何种意义下收敛，并把这个答案定为定义。

## 有界函数的平均值

::: example ex:wconv-binomial-means (二项分布下的均值)
取 $p = 0.3$。Go 程序对 $X_n$ 的 $n + 1$ 个原子求和，得到精确均值。取 $f(x) = \cos x$ 时，结果为：

| $n$ | $5$ | $20$ | $100$ | $1000$ | 极限 |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\cos X_n]$ | $0.5989$ | $0.6046$ | $0.6062$ | $0.6065$ | $0.6065$ |
| $\mathbb{P}(X_n \le 1)$ | $0.8369$ | $0.8867$ | $0.8371$ | $0.8415$ | $0.8413$ |

第一行的极限是 $\mathbb{E}[\cos Z] = e^{-1/2}$，第二行的极限是 $\Phi(1)$。第二行并不稳定地趋近其极限。$(-\infty, 1]$ 的指示函数不连续，值 $\mathbb{P}(X_n \le 1)$ 取决于格点落在 $1$ 附近的位置。当 $n = 20$ 时，质量为 $0.1144$ 的原子位于 $0.976$，略在 $1$ 左侧，且被全部计入。
:::

第一行平稳收敛，因为 $\cos$ 连续，在相邻原子之间变化很小。集合的概率可能表现差得多。

::: proposition prop:wconv-lattice (逐集合收敛不成立)
设 $A$ 为所有值 $(k - np)/\sqrt{np(1-p)}$ 在 $n \ge 1$ 和 $0 \le k \le n$ 下的集合。则对每个 $n$ 有 $\mathbb{P}(X_n \in A) = 1$，但 $\mathbb{P}(Z \in A) = 0$。
:::

::: proof
每个 $X_n$ 的取值都在 $A$ 中。集合 $A$ 可数，而正态分布有密度，所以它给每个点和每个可数集都赋概率 $0$。
:::

所以 $X_n$ 的分布 $\mu_n$ 并不在 $\mu_n(B) \to \mu(B)$ 对所有博雷尔集 $B$ 的意义下收敛到正态分布 $\mu$。有界连续函数的均值才是正确的检验。

## 定义

设 $(S, d)$ 为度量空间，其博雷尔 σ-代数为 $\mathcal{B}(S)$。$S$ 上的分布是 $\mathcal{B}(S)$ 上的概率测度。记 $C_b(S)$ 为有界连续函数 $f : S \to \mathbb{R}$ 的集合。

::: definition def:wconv-weak (弱收敛)
$S$ 上的分布 $\mu_n$ 弱收敛到分布 $\mu$，记作 $\mu_n \Rightarrow \mu$，如果
$$ \int_S f \, d\mu_n \to \int_S f \, d\mu \qquad \text{for each } f \in C_b(S) . $$ {#eq:wconv-weak}
$X_n$和$X$是$S$的随机元，若其分布以弱收敛方式收敛，记为$X_n \Rightarrow X$，即对每个$f \in C_b(S)$有$\mathbb{E}[f(X_n)] \to \mathbb{E}[f(X)]$。
:::

变量$X_n$可能存在于不同的概率空间中，因为只有它们的分布才起作用。N6 以相同的方式定义有限测度的弱收敛（@def:rmk-weak-convergence）。名称“弱”来源于泛函分析：它是将$\mu_n$逐个与函数$f$进行测试时的收敛。

极限唯一。若 $\mu_n \Rightarrow \mu$ 且 $\mu_n \Rightarrow \nu$，则对每个 $f \in C_b(S)$ 有 $\int f \, d\mu = \int f \, d\nu$。对闭集 $F$，函数 $f_k(x) = \max(0, 1 - k \, d(x, F))$ 有界连续，且当 $k \to \infty$ 时递减到 $\mathbf{1}_F$。由控制收敛定理（@thm:mct-dominated），$\mu(F) = \nu(F)$。闭集构成生成 $\mathcal{B}(S)$ 的 π 系，所以由 @thm:pspace-law-unique 得 $\mu = \nu$。

## 在直线上就是依分布收敛

P1 用分布函数定义了 $X_n \xrightarrow{d} X$（@def:convergence-in-distribution）：在 $F$ 连续的每个点 $x$ 处，$F_n(x) \to F(x)$。两种定义一致。

::: proposition prop:wconv-cdf (直线上的弱收敛)
设 $\mu_n$ 和 $\mu$ 是 $\mathbb{R}$ 上的分布，分布函数分别为 $F_n$ 和 $F$。则 $\mu_n \Rightarrow \mu$ 当且仅当在 $F$ 连续的每个点 $x$ 处有 $F_n(x) \to F(x)$。
:::

::: proof
假设 $\mu_n \Rightarrow \mu$，且让 $F$在 $x$处连续。对于 $\delta > 0$，设 $f$在 $(-\infty, x]$上为 $1$，在 $[x + \delta, \infty)$上为 $0$，并在两者之间线性变化。则 $\mathbf{1}_{(-\infty, x]} \le f \le \mathbf{1}_{(-\infty, x + \delta]}$，所以
$$ \limsup_n F_n(x) \le \lim_n \int f \, d\mu_n = \int f \, d\mu \le F(x + \delta) . $$
设$\delta \downarrow 0$：$\limsup_n F_n(x) \le F(x)$由右连续性得出。设$g$在$(-\infty, x - \delta]$上为$1$，在$[x, \infty)$上为$0$，中间线性连接。同样地，$\liminf_n F_n(x) \ge F(x - \delta)$也如此，且$F(x - \delta) \to F(x)$与$\delta \downarrow 0$相同，因为$F$在$x$处连续。

反之，假设在集合 $D$ 的每一点上，$F_n(x) \to F(x)$ 成立，且 $F$ 连续。函数 $F$ 最多有可数个跳跃，因此 $D$ 是稠密的。令 $f \in C_b(\mathbb{R})$ 与 $|f| \le M$，且令 $\varepsilon > 0$。选择 $a < b$ 属于 $D$，满足 $F(a) < \varepsilon$ 且 $1 - F(b) < \varepsilon$。函数 $f$ 在 $[a, b]$ 上一致连续，因此存在 $a = x_0 < x_1 < \cdots < x_k = b$ 属于 $D$，使得对任意 $x_{i-1} < x \le x_i$，都有 $|f(x) - f(x_i)| \le \varepsilon$。令
$$ g = \sum_{i=1}^k f(x_i) \, \mathbf{1}_{(x_{i-1}, x_i]} , \qquad \int g \, d\mu_n = \sum_{i=1}^k f(x_i) \big( F_n(x_i) - F_n(x_{i-1}) \big) . $$
右边趋近于$\int g \, d\mu$，因为每个$x_i$都在$D$内。在$(a, b]$上，有$|f - g| \le \varepsilon$，在它之外，有$|f - g| = |f| \le M$。所以
$$ \Big| \int f \, d\mu_n - \int g \, d\mu_n \Big| \le \varepsilon + M \big( F_n(a) + 1 - F_n(b) \big) , $$
同样的结论也适用于$\mu$。当$n \to \infty$时，右边趋近于$\varepsilon + M(F(a) + 1 - F(b)) < \varepsilon + 2M\varepsilon$。因此$\limsup_n |\int f \, d\mu_n - \int f \, d\mu| \le 2\varepsilon(1 + 2M)$。由于$\varepsilon$是任意的，故有$\int f \, d\mu_n \to \int f \, d\mu$。
:::

所以，关于直线上的弱收敛，P1中的所有关于分布收敛的结果都成立，反之亦然。中心极限定理（@thm:clt）是关于弱收敛的一个陈述。在P1中，@prop:clt-polya证明了当$F$连续时，$F_n$的收敛是均匀的。这种均匀差距的大小，即柯尔莫哥洛夫距离，又出现在@sec:wconv-slutsky中。

::: pitfall pit:wconv-densities (弱收敛对测度为零的集合说 nothing。)
弱收敛允许概率分布$\mu_n$将质量赋予那些$\mu$忽略的集合，正如@prop:wconv-lattice所示。每一个$\mu_n$可以是离散型的，而$\mu$可能具有密度：在$\{1/n, 2/n, \ldots, 1\}$上的均匀分布弱收敛于在$[0, 1]$上的均匀分布。反过来的情况也存在：在$[0, 1/n]$上的均匀分布弱收敛于$\delta_0$。密度未必收敛，正如P1在@pit:clt-no-density中所指出的那样。
:::

::: check chk:wconv-histograms
1. 对于$p = \frac12$和$n$为偶数时，$X_n$在$0$处有一个原子。$\mathbb{P}(X_n \le 0) \to \frac12$能否由@prop:wconv-cdf推出？又如何关于$\mathbb{P}(X_n < 0)$？
2. 设$\mu_n$是定义在$[0, 1/n]$上的均匀分布。$\mu_n$弱收敛于何种分布？计算$\mu_n(\{0\})$，并求其在$\{0\}$处的极限值。
3. 为什么@prop:wconv-cdf的证明需要$D$中的点$x_i$？
:::
