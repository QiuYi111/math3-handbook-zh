---
title: 链接：矩与收敛模式
---

概率空间是总质量为$1$的测度空间。因此，本章的每一个结论也都是关于随机变量的结论。本节将其表述为P1的语言。

## $L^p$中的随机变量 {#sec:lsp-probability link=P1}

随机变量$X$属于$L^p(\mathbb{P})$当且仅当$\mathbb{E}[|X|^p] < \infty$，此时$\lVert X \rVert_p = (\mathbb{E}[|X|^p])^{1/p}$。由于$\mathbb{P}(\Omega) = 1$，@prop:lsp-inclusions的第 1 部分给出$\lVert X \rVert_p \le \lVert X \rVert_r$，对所有$1 \le p \le r$成立。因此，阶为$r$的有限矩可推出所有阶$p$的有限矩，且满足$1 \le p \le r$。这推广了@prop:exp-lower-moments。对于$\mu = \mathbb{P}$，@prop:lsp-jensen是 P1 中的 Jensen 不等式（@thm:jensen）。

方差是$L^2$中的平方距离：$\operatorname{Var}(X) = \lVert X - \mathbb{E}[X] \rVert_2^2$。常数构成$L^2(\mathbb{P})$的一个闭子空间，且$\langle X - c, 1 \rangle = \mathbb{E}[X] - c$。因此由@thm:lsp-projection可知，最接近$X$的常数是$\mathbb{E}[X]$。P1 求出了最佳预测量$\mathbb{E}[Y \mid X]$（@thm:best-predictor），并把它画成投影（@rem:ce-link-a1）。在$L^2(\mathbb{P})$中，只要知道$X$的函数构成闭子空间，这个图示就成为对每个$X$的证明。

P1 的收敛模式就是@sec:lsp-modes中的收敛模式。几乎必然收敛（@def:almost-sure-convergence）是关于$\mathbb{P}$的几乎处处收敛。依概率收敛（@def:convergence-in-probability）是关于$\mathbb{P}$的依测度收敛。@prop:lsp-modes的第 2 部分是@prop:as-implies-probability，@fig:lsp-typewriter的序列是@ex:lln-typewriter的打字机。@prop:lsp-riesz-subsequence指出，依概率收敛的序列有一个子列几乎必然收敛。

弱大数定律是$L^2$中的一个命题。设$X_1, X_2, \dots$独立同分布，均值为$a$，方差为$\sigma^2$，令$\overline{X}_n$为它们的均值。由@thm:variance-of-sum知，$\lVert \overline{X}_n - a \rVert_2 = \sigma / \sqrt{n} \to 0$。因此$\overline{X}_n \to a$在$L^2$中成立，@prop:lsp-modes的第 1 部分给出依概率收敛。这正是@thm:weak-law。对子列$n = k^2$，切比雪夫不等式（@thm:chebyshev-inequality）给出$\sum_k \mathbb{P}(|\overline{X}_{k^2} - a| > \varepsilon) \le \sum_k \frac{\sigma^2}{k^2 \varepsilon^2} < \infty$。对$\varepsilon = \frac1j$，@prop:mct-borel-cantelli给出一个零测集$N_j$，在它之外，所有充分大的$k$都满足$|\overline{X}_{k^2} - a| \le \frac1j$。在零测集$N_1 \cup N_2 \cup \cdots$之外，这对每个$j$都成立，因此$\overline{X}_{k^2} \to a$几乎必然成立。

::: check chk:lsp-link-p1
1. 设$X$在$[0, 1]$上服从均匀分布。求$\lVert X \rVert_1$、$\lVert X \rVert_2$和$\lVert X \rVert_\infty$，并验证它们是递增的。
2. 设$X_n = \mathbf{1}_{A_n}$，其中$\mathbb{P}(A_n) = \frac1n$。无论怎样选取事件$A_n$，$X_n \to 0$在哪些收敛模式下成立？
3. 对于一枚公平硬币的投掷，取值为$0$和$1$，求$\lVert \overline{X}_n - \frac12 \rVert_2$。
:::
