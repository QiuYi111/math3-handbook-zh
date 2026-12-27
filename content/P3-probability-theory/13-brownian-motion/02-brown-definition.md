---
title: 高斯过程与定义
---

@prop:brown-walk-fdd中的极限是协方差为$\min(t_i, t_j)$的高斯向量。一族随机变量，如果它的任意有限子族都是高斯向量，就有一个名称。

::: definition def:brown-gaussian-process (高斯过程)
设$T$为一个集合。在同一个概率空间上的随机变量族$(X_t)_{t \in T}$称为**高斯过程**，当且仅当对所有$t_1, \ldots, t_m \in T$，向量$(X_{t_1}, \ldots, X_{t_m})$是高斯向量（@def:lind-gaussian-vector）。其均值函数为$\mu(t) = \mathbb{E} X_t$，协方差函数为$c(s, t) = \operatorname{Cov}(X_s, X_t)$。
:::

高斯向量的分布由均值和协方差决定。因此，$\mu$和$c$决定了所有分布$\mathbb{P}\big((X_{t_1}, \ldots, X_{t_m}) \in A\big)$，即该过程的有限维分布。协方差函数是半正定的：对$a_1, \ldots, a_m \in \mathbb{R}$，
$$ \sum_{i, j} a_i a_j \, c(t_i, t_j) = \operatorname{Var}\Big( \sum_i a_i X_{t_i} \Big) \ge 0 . $$
反过来，设$\mu$为一个函数，$c$为定义在$T \times T$上的正定对称函数。对于$t_1, \ldots, t_m$，取分布$N\big((\mu(t_i)), (c(t_i, t_j))\big)$，由@prop:lind-gaussian-linear的第一部分可知该分布存在。这些分布是一致的，因为高斯向量的子向量仍服从高斯分布，其协方差矩阵为对应的子矩阵。对于可数集$T$，由柯尔莫哥洛夫扩展定理（@thm:indep-kolmogorov-extension）可得一个均值为$\mu$、协方差为$c$的高斯过程。同样的证明对任意集合$T$也成立@durrett2019。

当$T = [0, \infty)$且$c(s, t) = \min(s, t)$时，半正定性有一个简短的证明。由于$\min(s, t) = \int_0^\infty \mathbf{1}_{[0, s]}(u) \mathbf{1}_{[0, t]}(u) \, du$，
$$ \sum_{i, j} a_i a_j \min(t_i, t_j) = \int_0^\infty \Big( \sum_i a_i \mathbf{1}_{[0, t_i]}(u) \Big)^2 du \ge 0 . $$ {#eq:brown-min-psd}
@fig:brown-covariance绘制函数$\min(s, t)$，并将其与路径进行对比。

::: figure fig:brown-covariance {fig=p3-brown-covariance width=1.0 panels=2}
协方差$\min(s, t)$，numpy 随机种子为$2$。（a）正方形$[0, 1]^2$按$\min(s, t)$着色，数值越大颜色越深，等值线取$\frac14$、$\frac12$和$\frac34$。每条等值线在对角线上有一个折角。（b）取$s = \frac14, \frac12, \frac34$时的截面$t \mapsto \min(s, t)$。点是$W_{64}(s)$与$W_{64}(t)$在$20\,000$条游走上、在$t = k/8$处的样本协方差。
:::

## 布朗运动

::: definition def:brown-brownian (布朗运动)
一个随机变量族 $(B_t)_{t \ge 0}$ 是**布朗运动**当且仅当

1. 它是一个均值为$0$、协方差为$\operatorname{Cov}(B_s, B_t) = \min(s, t)$的高斯过程，且
2. 对几乎每一个$\omega$，路径$t \mapsto B_t(\omega)$在$[0, \infty)$上连续。
:::

由于$\operatorname{Var} B_0 = 0$，我们几乎必然有$B_0 = 0$。标准的等价定义使用增量。

::: proposition prop:brown-increments (用增量定义的布朗运动)
设$(B_t)_{t \ge 0}$是一族随机变量。则@def:brown-brownian的第1部分成立，当且仅当几乎必然有$B_0 = 0$，且对所有$0 = t_0 < t_1 < \cdots < t_m$，增量$B_{t_i} - B_{t_{i-1}}$相互独立，并服从分布$N(0, t_i - t_{i-1})$。
:::

::: proof
假设第1部分成立。增量向量是$(B_{t_0}, \ldots, B_{t_m})$的线性像，因此由@prop:lind-gaussian-linear的第2部分，它是高斯向量。其方差为$t_i - 2 t_{i-1} + t_{i-1} = t_i - t_{i-1}$。当$i < j$时，$t_{i-1} < t_i \le t_{j-1} < t_j$，所以
$$ \operatorname{Cov}(B_{t_i} - B_{t_{i-1}}, B_{t_j} - B_{t_{j-1}}) = t_i - t_i - t_{i-1} + t_{i-1} = 0 . $$
由@prop:lind-uncorrelated-independent可知，增量是相互独立的。

反之，相互独立的正态变量构成高斯向量，因为该向量的特征函数是各因子的乘积$e^{-u_i^2 (t_i - t_{i-1})/2}$。对$0 < t_1 < \cdots < t_m$，向量$(B_{t_1}, \ldots, B_{t_m})$是增量经对角线以下全为1的矩阵作用得到的像。因此由@prop:brown-walk-fdd证明末尾的计算，它服从高斯分布，协方差为$\min(t_i, t_j)$。任意有限个时刻排序后都可以写成这种形式，并加上$B_0 = 0$。
:::

所以当$s < t$时，$B_t - B_s \sim N(0, t - s)$。时间$h$内的增量大小约为$\sqrt{h}$，当$h$很小时，它远大于$h$。这已经暗示路径是粗糙的。在 Mathlib 中，定义的第1部分是`ProbabilityTheory.IsPreBrownianReal`，而`IsBrownianReal`增加了路径连续的要求。

## 连续性是一个独立的要求

有限维分布并不能决定路径是否连续。设$B$为布朗运动，设$U$在$[0, 1]$上均匀分布且与$B$独立。定义
$$ B'_t = B_t + \mathbf{1}_{\{t = U\}} . $$
对每个固定的$t$，$\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$。因此任何有限族$(B'_{t_1}, \ldots, B'_{t_m})$几乎必然等于$(B_{t_1}, \ldots, B_{t_m})$，且$B'$满足第1部分。但$B'$几乎没有连续路径，因为每条路径都在$U$处跳跃了$1$。

柯尔莫哥洛夫定理构造的过程定义在$\mathbb{R}^{[0, \infty)}$上，配以乘积σ-代数。该σ-代数中的每个事件都由可数多个时刻上的取值决定，因为这类事件构成一个包含所有柱集的σ-代数。连续函数的集合不是这种形式。因此，这一构造无法给出连续路径。我们需要直接构造，而@sec:brown-levy给出了这样一种构造。

::: check chk:brown-definition
1. 设$B$为布朗运动。求$B_3 - B_1$的分布以及$B_1$与$B_3 - B_1$的协方差。
2. $c(s, t) = \max(s, t)$在$[0, \infty)$上是否半正定？用$a = (1, -1)$检验时刻$1$和$2$。
3. 设$X_t = tZ$，其中$Z \sim N(0, 1)$。$X$是高斯过程吗？求它的协方差，并说明它为什么不是布朗运动。
:::
