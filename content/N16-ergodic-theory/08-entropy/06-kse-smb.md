---
title: 香农、麦克米伦和布雷曼定理
---

熵$h_\mu(T, \xi)$是各点平均值的极限。第8.1节问的是单个词：长度为$n$的典型词应具有概率$e^{-hn}$，指数上可以有小误差。对伯努利移位，这就是强大数定律，因为$-\log \mu(\xi_0^{n-1}(x))$是独立项$-\log p_{x_j}$的和。一般情况下它也是和，但各项依赖于$n$。我们需要一个能界定所有项的函数。

::: lemma lem:kse-maximal (信息的上确界)
设$H(\xi) < \infty$，设$\mathcal{A}_1 \subseteq \mathcal{A}_2 \subseteq \dots$为$\mathcal{B}$上的σ-代数，设$\mathcal{A}_\infty$是它们生成的σ-代数。则
$$ \int \sup_n I(\xi \mid \mathcal{A}_n) \, d\mu \le H(\xi) + 1 , $$ {#eq:kse-chung}
且$I(\xi \mid \mathcal{A}_n) \to I(\xi \mid \mathcal{A}_\infty)$几乎处处成立，并在$L^1(\mu)$中成立。
:::

::: proof
设$A \in \xi$和$f_n = -\log \mu(A \mid \mathcal{A}_n)$。在$A$处，这是$I(\xi \mid \mathcal{A}_n)$。对于$t \ge 0$，设$B_n$为满足$f_n > t$和$f_1, \dots, f_{n-1} \le t$的集合。则$B_n \in \mathcal{A}_n$，且
$$ \mu(A \cap B_n) = \int_{B_n} \mu(A \mid \mathcal{A}_n) \, d\mu \le e^{-t} \mu(B_n) . $$
集合$B_1, B_2, \dots$两两不交，且它们的并集是$\{ \sup_n f_n > t \}$。所以$\mu(A \cap \{ \sup_n f_n > t \})$至多为$e^{-t}$，也至多为$\mu(A)$。令$a = \mu(A)$，则
$$ \int_A \sup_n f_n \, d\mu = \int_0^\infty \mu\big( A \cap \{ \sup_n f_n > t \} \big) \, dt \le \int_0^\infty \min(a, e^{-t}) \, dt = -a \log a + a . $$
$A$的和是@eq:kse-chung。

由莱维定理（@thm:mconv-levy-upward），$\mu(A \mid \mathcal{A}_n) \to \mu(A \mid \mathcal{A}_\infty)$几乎处处成立，且极限在$A$上几乎处处为正。所以取对数后，在$A$上几乎处处收敛。上确界可积，由控制收敛定理，极限在$L^1(\mu)$中成立。
:::

::: theorem thm:kse-smb (香农、麦克米伦和布雷曼)
设$(X, \mathcal{B}, \mu, T)$为一个遍历系统，$\xi$为一个划分，且具有$H(\xi) < \infty$。则
$$ -\frac1n \log \mu\big( \xi_0^{n-1}(x) \big) \to h_\mu(T, \xi) $$ {#eq:kse-smb}
对几乎每个$x$成立，并在$L^1(\mu)$中成立。这就是**香农-麦克米伦-布雷曼定理**。
:::

::: proof
设$g_0 = I(\xi)$，对$k \ge 1$有$g_k = I(\xi \mid \xi_1^k)$，并设$g = I(\xi \mid \xi_1^\infty)$。由@lem:kse-maximal，$g_k \to g$几乎处处成立，且$\sup_k g_k$可积。$g$的积分由@prop:kse-rate的第2部分等于$h_\mu(T, \xi)$。信息的链式法则给出
$$ I(\xi_0^{n-1}) = I(\xi \mid \xi_1^{n-1}) + I(\xi_1^{n-1}) = g_{n-1} + I(\xi_0^{n-2}) \circ T , $$
其中@thm:kse-entropy-rules的第6部分给出了最后一项。重复这一过程：
$$ -\log \mu\big( \xi_0^{n-1}(x) \big) = \sum_{j=0}^{n-1} g_{n-1-j}(T^j x) = \sum_{j=0}^{n-1} g(T^j x) + \sum_{j=0}^{n-1} (g_{n-1-j} - g)(T^j x) . $$ {#eq:kse-breiman}
第一个和除以 $n$ 几乎处处趋于 $h_\mu(T, \xi)$，且在 $L^1(\mu)$ 中由 @thm:bkh-birkhoff 得出。我们证明第二个和除以 $n$ 趋于 $0$。

设 $G_N = \sup_{k \ge N} \lvert g_k - g \rvert$。这些函数是可积的，并且几乎处处递减至 $0$，因此 $\int G_N \, d\mu \to 0$。对于 $n > N$，我们将和在 $j = n - N$处拆分。在第一部分中，索引 $n - 1 - j$至少为 $N$，所以
$$ \frac1n \sum_{j=0}^{n-1} \lvert g_{n-1-j} - g \rvert \circ T^j \le \frac1n \sum_{j=0}^{n-N-1} G_N \circ T^j + \frac1n \sum_{j=n-N}^{n-1} G_0 \circ T^j . $$ {#eq:kse-breiman-split}
右边的第一个和几乎处处趋于$\int G_N \, d\mu$。第二个和有$N$项，每一项$\frac1n G_0(T^{n-i}x)$几乎处处趋于$0$（@exr:bkh-next-term）。因此左边上极限至多为$\int G_N \, d\mu$，对每一个$N$，且它趋于$0$。右边的积分至多为$\int G_N \, d\mu + \frac Nn \int G_0 \, d\mu$，这给出了$L^1(\mu)$中的收敛性。
:::

@fig:kse-smb展示了马尔可夫移位的极限情况。如果$T$不是遍历的，相同的证明可得极限$\mathbb{E}[g \mid \mathcal{I}]$，其中$\mathcal{I}$是不变的σ代数。它可能依赖于$x$。

::: figure fig:kse-smb {fig=n16-kse-smb width=0.85}
每个符号的信息量 $-\frac1n \log_2 \mu(\xi_0^{n-1}(x))$，对应 $n \ge 32$，在 @ex:kse-rate 的马尔可夫变换的十个随机序列中的表现。十条曲线中有一条较粗。水平线表示熵，单位为 $0.5575$ 比特。
:::

::: corollary cor:kse-typical (典型词)
设系统是遍历的，设$H(\xi) < \infty$，设$h = h_\mu(T, \xi)$，且$0 < \varepsilon < 1$。如果$\xi_0^{n-1}$的一个格子$C$满足，则称它为典型的。
$$ e^{-n(h + \varepsilon)} \le \mu(C) \le e^{-n(h - \varepsilon)} . $$ {#eq:kse-typical}

1. 如果$n$很大，典型细胞的总测度超过$1 - \varepsilon$。它们的数量至少为$(1 - \varepsilon) \, e^{n(h - \varepsilon)}$，至多为$e^{n(h + \varepsilon)}$。
2. 如果$n$足够大，任何至多$e^{n(h - 2\varepsilon)}$个格子合起来的测度都小于$2\varepsilon$。
:::

@exr:kse-typical要求证明。设$N_n$为长度为$n$且总质量至少为$0.99$的单词的最小个数。则$\frac1n \log N_n \to h$成立，且对每个介于$0$与$1$之间的质量也成立。因此大约需要$nh / \log 2$比特来编号典型单词，更少的比特是不够的。

::: check chk:kse-smb
1. 对硬币$(0.9, 0.1)$，设$-\frac1n \log \mu(\xi_0^{n-1}(x))$，其中$x_0 \dots x_{n-1}$是单词中1所占的比例。哪条定律给出极限？
2. 设$\mu$是$(\frac12, \frac12)$和$(0.9, 0.1)$的伯努利测度的平均。随机$x$在@eq:kse-smb中的极限是什么？
:::
