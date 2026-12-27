---
title: 柯尔莫哥洛夫极大不等式
---

切比雪夫不等式限制单个部分和：当$S_n$的均值为$0$时，$\mathbb{P}(|S_n| \ge \lambda) \le \operatorname{Var}(S_n) / \lambda^2$。对于独立项，同样的界对$|S_1|, \ldots, |S_n|$中的最大值也成立。本章的所有定理都基于这一点。我们先数一数三个公平符号的路径。

::: example ex:slaw-maximal-three (三个符号)
设三个公平符号满足$S_k = \varepsilon_1 + \cdots + \varepsilon_k$。八条路径的概率各为$\frac18$，且$\operatorname{Var}(S_3) = 3$。

- $\max_{k \le 3} |S_k| \ge 2$成立当且仅当$\varepsilon_1 = \varepsilon_2$，因为此时$|S_2| = 2$。若$\varepsilon_1 \ne \varepsilon_2$，则$S_2 = 0$且$|S_3| = 1$。因此概率为$\frac12$，且界$3 / 2^2 = \frac34$成立。
- $\max_{k \le 3} |S_k| \ge 3$只在三条符号都相同的两条路径上成立。因此概率为$\frac14$，不超过界$\frac13$。

对于$\lambda = 2$，最大值达到该水平的概率为$\frac12$，而$\mathbb{P}(|S_3| \ge 2) = \frac14$。两者都低于界$\frac34$。对于十个符号和$\lambda = 5$，程序数出$2^{10}$条路径，得到$\mathbb{P}(\max_{k \le 10} |S_k| \ge 5) = 0.2188$，低于界$10/25 = 0.4$。
:::

## 不等式

::: theorem thm:slaw-maximal (柯尔莫哥洛夫极大不等式)
设$X_1, \ldots, X_n$相互独立，均值为$0$，方差有限，并设$S_k = X_1 + \cdots + X_k$。则对每个$\lambda > 0$，
$$ \mathbb{P}\Big( \max_{k \le n} |S_k| \ge \lambda \Big) \le \frac{\operatorname{Var}(S_n)}{\lambda^2} = \frac{1}{\lambda^2} \sum_{k \le n} \operatorname{Var}(X_k) . $$
:::

证明的思路是：路径第一次离开带状区域$(-\lambda, \lambda)$时，在时刻$\tau$停下，如@fig:slaw-maximal所示。此时$|S_\tau| \ge \lambda$；此后路径继续前进，其增量与过去独立。所以在平均意义下，$S_n^2$至少为$S_\tau^2$。

::: figure fig:slaw-maximal {fig=p3-slaw-maximal width=0.8}
$S_k$的一条路径，由$40$个公平符号生成，带状区域$[-\lambda, \lambda]$对应$\lambda = 6$。图中标出了首次满足$|S_k| \ge \lambda$的时刻$\tau$。事件$\{\tau = k\}$只依赖前$k$步，而$\tau$之后的各步与它独立。
:::

::: proof
设$\tau$为第一个$k \le n$满足$|S_k| \ge \lambda$的情况，若不存在这样的$k$，则$\tau = \infty$。设$A_k = \{\tau = k\} = \{|S_1| < \lambda, \ldots, |S_{k-1}| < \lambda, |S_k| \ge \lambda\}$。事件$A_1, \ldots, A_n$互不相交，且其并集为$A = \{\max_{k \le n} |S_k| \ge \lambda\}$。每个$A_k$都在$\sigma(X_1, \ldots, X_k)$中。

对于$k \le n$写出$S_n = S_k + (S_n - S_k)$。然后
$$ S_n^2 \ge S_k^2 + 2 S_k (S_n - S_k) . $$
乘以$\mathbf{1}_{A_k}$后取平均。变量$S_k \mathbf{1}_{A_k}$是$X_1, \ldots, X_k$的函数，$S_n - S_k$是$X_{k+1}, \ldots, X_n$的函数。由@thm:indep-grouping知它们相互独立，再由@prop:indep-mean-product得
$$ \mathbb{E}[S_k \mathbf{1}_{A_k} (S_n - S_k)] = \mathbb{E}[S_k \mathbf{1}_{A_k}] \, \mathbb{E}[S_n - S_k] = 0 . $$
所以$\mathbb{E}[S_n^2 \mathbf{1}_{A_k}] \ge \mathbb{E}[S_k^2 \mathbf{1}_{A_k}] \ge \lambda^2 \mathbb{P}(A_k)$，因为在$A_k$上$|S_k| \ge \lambda$。对$k$求和：
$$ \operatorname{Var}(S_n) = \mathbb{E}[S_n^2] \ge \sum_{k \le n} \mathbb{E}[S_n^2 \mathbf{1}_{A_k}] \ge \lambda^2 \sum_{k \le n} \mathbb{P}(A_k) = \lambda^2 \, \mathbb{P}(A) . $$
:::

这个不等式就是**柯尔莫哥洛夫极大不等式**。变量$\tau$是停时，见第2章：事件$\{\tau = k\}$只由前$k$项决定。第10章研究这类时刻，其中的Doob不等式把@thm:slaw-maximal推广到鞅。

::: pitfall pit:slaw-maximal-dependent (极大不等式需要独立性)
设$\varepsilon$为一个公平符号，并令$X_1 = \varepsilon$和$X_2 = -\varepsilon$。两者均值都为$0$。则$S_2 = 0$，因此$\operatorname{Var}(S_2) = 0$，但对每个结果都有$|S_1| = 1$。界$\mathbb{P}(\max_{k \le 2} |S_k| \ge 1) \le 0$不成立。在证明中，$S_2 - S_1 = -\varepsilon$与$S_1$不独立。
:::

## 级数的尾部

对级数来说，这个不等式限制了某一项$m$之后所有部分和的波动。把@thm:slaw-maximal用于$X_{m+1}, \ldots, X_n$：
$$ \mathbb{P}\Big( \max_{m < k \le n} |S_k - S_m| \ge \lambda \Big) \le \frac{1}{\lambda^2} \sum_{m < k \le n} \operatorname{Var}(X_k) . $$

::: example ex:slaw-tail-harmonic (带符号的调和级数的尾部)
取$X_k = \varepsilon_k / k$、$m = 100$和$n = 10^4$。方差之和为$\sum_{100 < k \le 10^4} 1/k^2 = 0.00985$。程序用种子$5$运行$10^4$条路径，统计其中满足$\max_{100 < k \le 10^4} |S_k - S_{100}| \ge \lambda$的路径数。

| $\lambda$ | 路径所占比例 | 界$0.00985 / \lambda^2$ |
| --- | --- | --- |
| $0.1$ | $0.6158$ | $0.985$ |
| $0.2$ | $0.0874$ | $0.246$ |
| $0.3$ | $0.0040$ | $0.109$ |

这个界远不精确，但它对所有$n$同时成立。当$m \to \infty$时，界趋于$0$，这就证明了@sec:slaw-variance-series中的收敛性。
:::

## 另外两个极大不等式

若随机变量$X$满足$X$和$-X$同分布，则称它是对称的。

::: proposition prop:slaw-levy-inequality (莱维不等式)
设$X_1, \ldots, X_n$相互独立且对称。则对每个实数$\lambda$，
$$ \mathbb{P}\Big( \max_{k \le n} S_k \ge \lambda \Big) \le 2 \, \mathbb{P}(S_n \ge \lambda) , \qquad \mathbb{P}\Big( \max_{k \le n} |S_k| \ge \lambda \Big) \le 2 \, \mathbb{P}(|S_n| \ge \lambda) . $$
:::

::: proof
设$\tau$是第一个满足$S_k \ge \lambda$的$k \le n$。在$\{\tau = k\} \cap \{S_n - S_k \ge 0\}$上，有$S_n \ge \lambda$。事件$\{\tau = k\}$只依赖$X_1, \ldots, X_k$，而$T = S_n - S_k$只依赖其余各项，因此二者相互独立。变量$T$是对称的，所以$\mathbb{P}(T \ge 0) = \mathbb{P}(T \le 0)$，二者之和至少为$1$。因此$\mathbb{P}(T \ge 0) \ge \frac12$，并且
$$ \mathbb{P}(S_n \ge \lambda) \ge \sum_{k \le n} \mathbb{P}(\tau = k) \, \mathbb{P}(S_n - S_k \ge 0) \ge \frac12 \, \mathbb{P}\Big(\max_{k \le n} S_k \ge \lambda\Big) . $$
第二个不等式用第一个$k$，取$|S_k| \ge \lambda$，并考虑$S_n - S_k$与$S_k$同号或为$0$的事件。
:::

::: example ex:slaw-levy-signs (十六个符号的莱维不等式)
对于$16$个公平符号，程序计算$2^{16}$条路径。对于$\lambda = 2, 4, 6$，程序得到$\mathbb{P}(\max_{k \le 16} S_k \ge \lambda) = 0.6291, 0.3323, 0.1435$，对应的上界为$2 \, \mathbb{P}(S_{16} \ge \lambda) = 0.8036, 0.4545, 0.2101$。在公平符号情形下，证明中在时间$\tau$之后对路径作反射，得到$\mathbb{P}(\max_{k \le n} S_k \ge \lambda) = \mathbb{P}(S_n \ge \lambda) + \mathbb{P}(S_n > \lambda)$，这对整数$\lambda \ge 1$成立，因此该上界只损失了项$\mathbb{P}(S_n = \lambda)$。
:::

下一个引理给出同一概率的下界。对于方差较大的有界项，路径不太可能在狭窄范围内长时间停留。

::: lemma lem:slaw-lower-maximal (下界形式的极大不等式)
设$X_1, \ldots, X_n$相互独立，均值为$0$，且对所有$k$满足$|X_k| \le c$，并满足$\operatorname{Var}(S_n) > 0$。则对每个$\lambda > 0$，
$$ \mathbb{P}\Big( \max_{k \le n} |S_k| \le \lambda \Big) \le \frac{(\lambda + c)^2}{\operatorname{Var}(S_n)} . $$
等价地，$\mathbb{P}(\max_{k \le n} |S_k| > \lambda) \ge 1 - (\lambda + c)^2 / \operatorname{Var}(S_n)$。
:::

::: proof
设$\tau$为第一个满足$|S_k| > \lambda$的$k \le n$，若不存在则为$\tau = \infty$，并令$T = \min(\tau, n)$。则$S_T = \sum_{k \le n} X_k \mathbf{1}\{\tau \ge k\}$。事件$\{\tau \ge k\}$由$X_1, \ldots, X_{k-1}$决定，因此$X_k$与它独立。

平方 $S_T$ 并取平均值。对于 $j < k$，项 $X_j \mathbf{1}\{\tau \ge j\} \mathbf{1}\{\tau \ge k\}$ 是 $X_1, \ldots, X_{k-1}$ 的函数，而 $X_k$ 的平均值为 $0$，因此交叉项消失。所以
$$ \mathbb{E}[S_T^2] = \sum_{k \le n} \mathbb{E}[X_k^2] \, \mathbb{P}(\tau \ge k) \ge \operatorname{Var}(S_n) \, \mathbb{P}(\tau > n) . $$
若$\tau > n$，则$|S_T| = |S_n| \le \lambda$。若$\tau = k \le n$，则$|S_{k-1}| \le \lambda$且$|X_k| \le c$，所以$|S_T| \le \lambda + c$。所以$\mathbb{E}[S_T^2] \le (\lambda + c)^2$，而$\{\tau > n\}$是引理的事件。
:::

::: example ex:slaw-stay-band (停留在带状区域内)
对于公平符号，$c = 1$且$\operatorname{Var}(S_n) = n$，因此该引理给出：对所有$k \le n$都有$|S_k| \le \lambda$的概率不超过$(\lambda + 1)^2 / n$。程序通过对停留在带状区域内的路径上$S_k$的分布作递推，精确计算该概率。

| $n$ | $\lambda$ | 精确值 | 上界 $(\lambda + 1)^2 / n$ |
| --- | --- | --- | --- |
| $10$ | $2$ | $0.3164$ | $0.9$ |
| $100$ | $2$ | $7.55 \times 10^{-7}$ | $0.09$ |
| $100$ | $5$ | $0.0388$ | $0.36$ |
| $1000$ | $20$ | $0.0775$ | $0.441$ |

这个上界较弱，但当方差趋于无穷大而带状区域保持不变时，它趋于$0$。这正是三系列定理必要性部分所需要的。
:::

::: check chk:slaw-maximal
1. 对于四个公平的符号，计算 $\mathbb{P}(\max_{k \le 4} |S_k| \ge 2)$ 并与柯尔莫哥洛夫界进行比较。
2. 在@thm:slaw-maximal的证明中，独立性用在哪里？平均值$0$又用在哪里？
3. 对于公平符号和$n = 100$，@lem:slaw-lower-maximal对所有$k \le 100$满足$|S_k| \le 4$的概率给出了什么上界？
:::
