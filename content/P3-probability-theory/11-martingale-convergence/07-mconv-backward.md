---
title: 逆鞅与强定律
---

抛一枚公平硬币三次，用$X_k = 1$表示正面，假设你只知道$S_3 = 2$。三个序列$110$、$101$和$011$的概率都是$\frac18$，其中$X_1 = 1$在两个序列中出现。因此$\mathbb{E}[X_1 \mid S_3 = 2] = \frac23 = S_3 / 3$。相同的对称性给出每个$n$的$\mathbb{E}[X_1 \mid S_n] = S_n / n$。当$n$增大时，条件$S_n$会逐渐忘记$X_1$，猜测$S_n / n$应趋近于均值。此处σ-代数递减，鞅则逆时间运行。@fig:mconv-backward以四枚硬币和长序列展示了这一现象。

::: figure fig:mconv-backward {fig=p3-mconv-backward width=1.0 panels=2}
反向过滤$\mathcal{G}_n = \sigma(S_n, X_{n+1}, X_{n+2}, \ldots)$公平硬币。（a）四枚硬币的$16$结果。在第$n$列中，当两个结果具有相同的$S_n$以及后续相同的硬币时，它们共享一个单元格，每个单元格显示$\mathbb{E}[X_1 \mid \mathcal{G}_n] = S_n / n$。单元格随$n$而扩展。（b）来自 numpy 随机种子$12$的五轮运行的$S_n / n$，对应于$n \le 10^4$，均值以$\frac12$虚线表示。
:::

::: definition def:mconv-backward (逆向鞅)
设$\mathcal{G}_0 \supseteq \mathcal{G}_1 \supseteq \mathcal{G}_2 \supseteq \cdots$为σ-代数，且设$\mathcal{G}_\infty = \bigcap_n \mathcal{G}_n$。一个可积变量序列$(X_n)_{n \ge 0}$是**逆向鞅**，如果每个$X_n$都是$\mathcal{G}_n$-可测的，并且
$$ \mathbb{E}[X_n \mid \mathcal{G}_{n+1}] = X_{n+1} \qquad \text{for each } n \ge 0 . $$
:::

由塔性质，$X_n = \mathbb{E}[X_0 \mid \mathcal{G}_n]$对每个$n$成立。因此，反向鞅在$X_0$下闭合，并由@prop:mconv-cexp-ui知其一致可积。对每个$N$，有限序列$X_N, X_{N-1}, \ldots, X_0$是$\mathcal{G}_N \subseteq \cdots \subseteq \mathcal{G}_0$的鞅。

::: theorem thm:mconv-backward (逆鞅收敛)
设$(X_n)$为一个倒向鞅。则$X_n \to \mathbb{E}[X_0 \mid \mathcal{G}_\infty]$几乎必然且在$L^1$中成立。
:::

::: proof
固定有理数$a < b$。设$V_N$为鞅$X_N, X_{N-1}, \ldots, X_0$上穿$[a, b]$的次数。由@thm:mconv-upcrossing知$(b - a) \, \mathbb{E}[V_N] \le \mathbb{E}[(X_0 - a)^+]$。当$N$增大时，$V_N$递增，趋于次数$V_\infty$，即序列$(X_n)$从大$n$到小$0$读取时，由低于$a$变为高于$b$的次数。由单调收敛性$\mathbb{E}[V_\infty] < \infty$，故$V_\infty < \infty$几乎必然成立。在$\{\liminf_n X_n < a < b < \limsup_n X_n\}$上，$V_\infty = \infty$。如同证明@thm:mconv-doob中所示，$X_n$几乎必然在$[-\infty, \infty]$中收敛至$X_\infty$。

由Fatou引理知，$\mathbb{E}\lvert X_\infty \rvert \le \liminf_n \mathbb{E}\lvert X_n \rvert \le \mathbb{E}\lvert X_0 \rvert$，所以$X_\infty$几乎必然有限。族$(X_n)$一致可积，因此$X_n \to X_\infty$在$L^1$中收敛（由@thm:pexp-vitali）。对每个$m$，$X_\infty$是$X_n$的极限，其中$n \ge m$，这些项都是$\mathcal{G}_m$可测的，所以$X_\infty$是$\mathcal{G}_\infty$可测的。对$A \in \mathcal{G}_\infty \subseteq \mathcal{G}_n$，$\mathbb{E}[X_n ; A] = \mathbb{E}[X_0 ; A]$；由$L^1$中的收敛可得$\mathbb{E}[X_\infty ; A] = \mathbb{E}[X_0 ; A]$。所以$X_\infty = \mathbb{E}[X_0 \mid \mathcal{G}_\infty]$。
:::

与@thm:mconv-doob不同，此定理无需附加条件：终止变量$X_0$从一开始就已给出。

## 强定律的第三种证明

第四章用截断证明了强定律（@thm:slaw-kolmogorov），N6用Fubini定理证明了它（N6，@thm:fub-strong-law）。逆鞅给出第三种证明，同时也给出$L^1$中的收敛性。

::: proposition prop:mconv-slln (用逆鞅证明强定律)
设$X_1, X_2, \ldots$独立同分布且可积，均值为$\mu$，设$S_n = X_1 + \cdots + X_n$。则$S_n / n \to \mu$几乎必然成立，且在$L^1$中成立。
:::

::: proof
设$\mathcal{G}_n = \sigma(S_n, X_{n+1}, X_{n+2}, \ldots)$。由于$S_{n+1} = S_n + X_{n+1}$，这些σ-代数递减。由分组引理（@thm:indep-grouping），σ-代数$\sigma(X_{n+1}, X_{n+2}, \ldots)$与$\sigma(X_1, S_n)$独立，所以@prop:cexp-independent的第2部分给出$\mathbb{E}[X_1 \mid \mathcal{G}_n] = \mathbb{E}[X_1 \mid S_n]$。

对$k \le n$，配对$(X_k, S_n)$和$(X_1, S_n)$有相同的分布律，因为交换$X_1$与$X_k$不改变序列的分布律，也不改变和。所以$\mathbb{E}[X_k \mid S_n] = g(S_n)$对每个$k \le n$都成立，其中只有一个函数$g$。把$k \le n$上的这些等式相加，得$\mathbb{E}[S_n \mid S_n] = S_n$，所以$\mathbb{E}[X_1 \mid \mathcal{G}_n] = S_n / n$。

由@thm:mconv-backward知，$S_n / n \to L$几乎必然成立，且在$L^1$中成立。对每个$k$，$L = \lim_n (X_{k+1} + \cdots + X_n)/n$，所以$L$是该序列的尾变量。由@prop:indep-tail-constant知它是常数$c$，而$c = \mathbb{E}[L] = \lim_n \mathbb{E}[S_n / n] = \mu$由$L^1$中的收敛得到。
:::

$\mathcal{G}_\infty$的每个事件都是可交换的（@def:indep-exchangeable），因为$X_1, \ldots, X_n$的任意排列不改变$S_n$或后面的变量。所以Hewitt-Savage定理（@thm:indep-hewitt-savage）也表明$\mathcal{G}_\infty$是平凡的，并由此得到$L = \mu$。

同样的方法证明了de Finetti的一个定理[@definetti1937]。Pólya罐子不是独立同分布序列，但它的抽取是可交换的：由@eq:mconv-mixture，在给定$M_\infty = \theta$的条件下，这些抽取是独立的硬币，掷出红球的概率为$\theta$。de Finetti定理指出，每个无限的可交换$0$和$1$序列都具有这种形式。

::: proposition prop:mconv-de-finetti (de Finetti定理)
设$X_1, X_2, \ldots$为取值于$\{0, 1\}$的随机变量，其联合分布在有限项的排列下不变。则存在一个取值于$[0, 1]$的随机变量$\Theta$，使得在给定$\Theta = \theta$的条件下，$X_k$相互独立且服从$\mathbb{P}(X_k = 1) = \theta$。
:::

这里只简述证明。设$\mathcal{E}_n$为在$X_1, \ldots, X_n$的排列下不变的事件所成的σ-代数。$\mathcal{E}_n$递减，对称性给出$\mathbb{E}[X_1 \mid \mathcal{E}_n] = S_n / n$。证明对它们应用@thm:mconv-backward，并得到$\Theta = \lim_n S_n / n$。第九章中偏差随机的硬币（@prop:cexp-random-bias）就是$\Theta$服从均匀分布的情形，它与由一红一蓝两球构成的罐子有相同的分布律。

::: check chk:mconv-backward
1. 检查三枚公平硬币的$\mathbb{E}[X_1 \mid S_3 = 1] = \frac13$，通过列出所有可能结果。
2. 为什么逆鞅总是一致可积的，而前向鞅不一定？
3. 在@prop:mconv-slln的证明中，$X_k$的相同分布律用在哪里？
:::
