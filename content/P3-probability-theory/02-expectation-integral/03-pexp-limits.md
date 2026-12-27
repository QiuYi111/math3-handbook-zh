---
title: 极限与期望
---

开头的例子中，几乎必然有$X_n \to 0$，且对每个$n$都有$\mathbb{E}[X_n] = 1$。包含多条路径的模拟显示了这两点，以及第三点：均值收敛，但收敛到$1$，而非极限的均值$0$。在极限情况下，质量会丢失，但不会增加。

::: example ex:pexp-spike-paths (许多路径上的尖峰)
绘制$20\,000$个$U$的取值，种子为$20$，观察每条路径上的尖峰$X_n = n \, \mathbf{1}\{U < 1/n\}$。表格给出了每个$k$从$n$到$4n$时，具有$X_n > \frac12$的路径比例、$X_n$的样本均值，以及具有$X_k = 0$的路径比例。

| $n$ | $\mathbb{P}(X_n > \frac12)$ | $X_n$的均值 | $X_k = 0$在$[n, 4n]$上的比例 |
| --- | --- | --- | --- |
| $16$ | $0.0652$ | $1.0432$ | $0.9348$ |
| $64$ | $0.0151$ | $0.9664$ | $0.9849$ |
| $256$ | $0.0037$ | $0.9600$ | $0.9962$ |

第一列像$1/n$那样下降，最后一列上升到$1$，所以几乎每条路径从某一项起都是$0$。样本均值保持在$1$附近。只有$X_n \neq 0$的少数路径承载了全部均值，其数值是$n$。
:::

## 三个收敛定理

N6 证明了三个交换极限与积分的定理。对于随机变量 $X_1, X_2, \ldots$ 和 $X$，其内容如下。

- 单调收敛（@thm:mct-monotone）。若 $0 \le X_1 \le X_2 \le \cdots$ 且 $X_n \to X$ 几乎必然成立，则 $\mathbb{E}[X_n] \to \mathbb{E}[X]$ 在 $[0, \infty]$ 中成立。
- 法图引理（@thm:mct-fatou）。若$X_n \ge 0$，则$\mathbb{E}[\liminf_n X_n] \le \liminf_n \mathbb{E}[X_n]$。
- 控制收敛（@thm:mct-dominated）。如果 $X_n \to X$ 几乎必然成立，且对每个 $n$ 当 $\mathbb{E}[Y] < \infty$ 时有 $|X_n| \le Y$，则 $\mathbb{E}|X_n - X| \to 0$，因此 $\mathbb{E}[X_n] \to \mathbb{E}[X]$。

法图引理解释了@ex:pexp-spike-paths中的第三点：极限时可以有质量逃出，但不会有质量凭空出现。尖峰没有均值有限的控制变量$Y$：最小的候选是$\sup_n X_n$，它约为$1/U$，而$\mathbb{E}[1/U] = \infty$。

单调收敛给出非负项级数的期望乘积与求和可交换，即$\mathbb{E}\big[\sum_n X_n\big] = \sum_n \mathbb{E}[X_n]$（N6，@prop:mct-series）。用它可证明 P1 中沃尔德恒等式的一个强形式（@thm:wald-identity）。这一形式不要求$N$有矩。各项不必与$N$独立，只需与决定是否用到它们的事件独立。

::: proposition prop:pexp-random-sum (非负项情形的沃尔德恒等式)
设$X_1, X_2, \ldots \ge 0$为具有共同均值$\mu \in [0, \infty]$的随机变量，设$N$为取值于$\{0, 1, 2, \ldots\}$的随机变量。假设对每个$i \ge 1$，$X_i$与事件$\{N \ge i\}$相互独立。则
$$ \mathbb{E}\Big[\sum_{i=1}^N X_i\Big] = \mu \, \mathbb{E}[N] \quad \text{in } [0, \infty] , $$
依照规则$0 \cdot \infty = 0$。
:::

::: proof
将随机和表示为非负项的级数，$\sum_{i=1}^N X_i = \sum_{i \ge 1} X_i \mathbf{1}\{N \ge i\}$。由级数的单调收敛性及独立性（@thm:expectation-product-independent，对非负变量的形式），
$$ \mathbb{E}\Big[\sum_{i=1}^N X_i\Big] = \sum_{i \ge 1} \mathbb{E}\big[X_i \mathbf{1}\{N \ge i\}\big] = \mu \sum_{i \ge 1} \mathbb{P}(N \ge i) = \mu \, \mathbb{E}[N] , $$
其中最后一步是对整数值变量使用尾部公式（@prop:tail-formula）。
:::

当$N$与整个序列独立时，该条件成立，P1 中就是如此。当各$X_i$相互独立，且是否用到第$X_i$项的决策$N \ge i$只依赖于$X_1, \ldots, X_{i-1}$时，该条件也成立。此时$N$是停时（第十章）。取$N$为均值为$3$的泊松变量，$X_i$为均值为$1$的指数变量，用种子$6$做$200\,000$次模拟，得到随机和的均值$2.9996$，精确值为$3$。

## 有多少质量逃逸

在极限情况下，尖峰的所有均值都消失。下一个命题衡量每一序列的这种损失。

::: proposition prop:pexp-escape (逃逸的质量)
设$X_n \ge 0$，且几乎必然有$X_n \to X$，并设$\mathbb{E}[X] < \infty$。则
$$ \limsup_{n \to \infty} \mathbb{E}[X_n] - \mathbb{E}[X] = \lim_{K \to \infty} \limsup_{n \to \infty} \mathbb{E}\big[(X_n - K)^+\big] , $$
该量在$[0, \infty]$中取值，并且$K$中的极限存在，因为这个表达式关于$K$不增。特别地，$\mathbb{E}[X_n] \to \mathbb{E}[X]$当且仅当右边为$0$。
:::

::: proof
对每一个$K > 0$，$X_n = \min(X_n, K) + (X_n - K)^+$。有界部分几乎必然趋于$\min(X, K)$，且被常数$K$支配，所以$\mathbb{E}[\min(X_n, K)] \to \mathbb{E}[\min(X, K)]$。因此
$$ \limsup_n \mathbb{E}[X_n] = \mathbb{E}[\min(X, K)] + \limsup_n \mathbb{E}\big[(X_n - K)^+\big] . $$
当$K \to \infty$时，由单调收敛得$\mathbb{E}[\min(X, K)] \uparrow \mathbb{E}[X]$，又由$\mathbb{E}[X] < \infty$。所以第二项收敛到$\limsup_n \mathbb{E}[X_n] - \mathbb{E}[X]$，而且它对$K$不增，因为$(x - K)^+$不增。由法图引理，左边$\ge 0$。若右边为$0$，那么再次由法图引理得$\limsup_n \mathbb{E}[X_n] = \mathbb{E}[X] \le \liminf_n \mathbb{E}[X_n]$，从而均值收敛。
:::

对尖峰和$n > K$，有$\mathbb{E}[(X_n - K)^+] = (n - K)/n \to 1$，所以每个$K$逃出的质量是$1$，即$\limsup \mathbb{E}[X_n] - \mathbb{E}[X] = 1 - 0$。由于当$x \ge 0$时$x \mathbf{1}\{x > 2K\} \le 2 (x - K)^+ \le 2x \mathbf{1}\{x > K\}$，所以逃逸的极限是$0$，当且仅当尾部均值$\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$在$K$大且$n$大时很小。下一节把这一点变成一族随机变量的性质，即一致可积性。

::: pitfall pit:pexp-fatou-direction (法图不等式只有一个方向)
Fatou引理需要$X_n \ge 0$，或一个可积变量的下界。对于$X_n = -n \, \mathbf{1}\{U < 1/n\}$，$\liminf_n X_n = 0$几乎必然成立，因此$\mathbb{E}[\liminf_n X_n] = 0 > -1 = \liminf_n \mathbb{E}[X_n]$。逃向$-\infty$的质量使得不等式失效。
:::

::: check chk:pexp-limits
1. 设 $X_n = n^2 \, \mathbf{1}\{U < 1/n\}$。求几乎必然极限和 $\mathbb{E}[X_n]$。哪一收敛定理失效，为什么？
2. 设$N$在$\{1, 2, \ldots\}$上服从几何分布，期望为$4$，且每个$X_i$在$[0, 1]$上服从均匀分布，与$N$相互独立。求$X_1 + \cdots + X_N$的期望。
3. 对于这些尖峰，当$n > K$以及当$n \le K$时，分别计算$\mathbb{E}[X_n \mathbf{1}\{X_n > K\}]$。
:::
