---
title: 完备性
---

N3 已表明，$[0, 1]$ 上的连续函数在距离 $\int |f - g|$（@prop:cmpl-l1-incomplete）下不完备。它们的柯西序列需要不连续的极限，而勒贝格积分正好提供这样的极限。证明的思路是：取一个收敛得很快的子列，并让它的所有项都由同一个函数控制。

## 一个快速的柯西序列

设 $h_1, h_2, \dots$ 是 $L^1$ 中的函数，满足 $\lVert h_{k+1} - h_k \rVert_1 \le 2^{-k}$。则 $h_k = h_1 + \sum_{j < k} (h_{j+1} - h_j)$，且每个 $|h_k|$ 都在包络之下：
$$ G = |h_1| + \sum_{j=1}^{\infty} |h_{j+1} - h_j| . $$ {#eq:lsp-envelope}
由 @prop:mct-series，$\int G \le \int |h_1| + \sum_j 2^{-j} < \infty$。所以 $G$ 几乎处处有限，且在有限处级数绝对收敛。@fig:lsp-fast-cauchy 展示了这样的序列。

::: figure fig:lsp-fast-cauchy {fig=n6-lsp-fast-cauchy width=0.95}
左图：阶梯函数 $h_1, \dots, h_4$，其中 $h_{k+1} - h_k = \pm \mathbf{1}_{I_k}$ 所在的区间 $|I_k| = 2^{-k-1}$ 符号交替。每一步都在更短的区间上使 $h_k$ 改变 $1$。右图：包络 $G_4 = |h_1| + \sum_{j < 4} |h_{j+1} - h_j|$（虚线）位于 $|h_4|$ 上方。
:::

## 里斯-菲舍尔定理

::: theorem thm:lsp-riesz-fischer (Riesz–Fischer 定理)
设 $1 \le p \le \infty$。则 $L^p(\mu)$是完备的，因此是一个巴拿赫空间（@def:nsp-banach-space）。若 $\lVert f_n - f \rVert_p \to 0$，则 $(f_n)$的一个子列几乎处处收敛于 $f$。
:::

::: proof
设 $p < \infty$，且设 $(f_n)$是 $L^p$中的柯西序列。选取 $n_1 < n_2 < \cdots$满足 $\lVert f_m - f_n \rVert_p \le 2^{-k}$对 $m, n \ge n_k$，并定义 $h_k = f_{n_k}$。设 $G$如 @eq:lsp-envelope所述，其部分和为 $G_K = |h_1| + \sum_{j < K} |h_{j+1} - h_j|$，如 @fig:lsp-fast-cauchy所示。由闵可夫斯基不等式，得 $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$。由于 $G_K^p \uparrow G^p$，单调收敛定理给出 $\lVert G \rVert_p \le \lVert h_1 \rVert_p + 1 < \infty$。因此，$G < \infty$几乎处处成立。

当$G$为有限值时，级数$h_1 + \sum_j (h_{j+1} - h_j)$绝对收敛，因此$h_k(x)$有极限$f(x)$。将$f = 0$置于测度为零的集合上，即$G = \infty$。则$f$是可测的（@thm:mfn-limits），且$|f| \le G$，因为每个$|h_k| \le G$。所以$f \in L^p$，且$|h_k - f|^p \le (2G)^p$，这是可积的。由控制收敛定理，得$\lVert h_k - f \rVert_p \to 0$。最后，对于$n \ge n_k$，
$$ \lVert f_n - f \rVert_p \le \lVert f_n - h_k \rVert_p + \lVert h_k - f \rVert_p \le 2^{-k} + \lVert h_k - f \rVert_p , $$
所以$f_n \to f$在$L^p$中。如果$f_n \to f$在$L^p$中成立，那么$(f_n)$是柯西序列，且上面的子列$(h_k)$几乎处处收敛于一个极限，该极限等于$f$在$L^p$中，即几乎处处成立。

设 $p = \infty$。集合 $\{|f_n| > \lVert f_n \rVert_\infty\}$ 和 $\{|f_m - f_n| > \lVert f_m - f_n \rVert_\infty\}$ 为空集，其并集 $N$ 也是空集。在 $N$ 外部，该序列是均匀柯西序列，因此它均匀收敛到一个有界函数 $f$。将 $f = 0$ 放在 $N$ 上。则 $f$ 是可测的（@thm:mfn-limits），且 $\lVert f_n - f \rVert_\infty \le \sup_{x \notin N} |f_n(x) - f(x)| \to 0$。若 $f_n \to f$ 在 $L^\infty$ 中一开始成立，则对每个 $n$，有 $|f_n - f| \le \lVert f_n - f \rVert_\infty$ 几乎处处成立，因此整个序列几乎处处收敛到 $f$。
:::

需要子列。@sec:lsp-modes给出一个具有$\lVert f_n \rVert_p \to 0$的序列，该序列在任何点都不收敛。对于$\mathbb{N}$上的计数测度，该定理说明每个$\ell^p$都是完备的，N3已证明了$\ell^2$（@prop:cmpl-l2-complete）。

在@sec:lsp-dense中，我们使用步函数的稠密性定理来证明N3中的@thm:leb-l1-complete。

::: check chk:lsp-complete
1. 设$h_k = \sum_{j < k} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$在$[0, 1]$上，满足$h_1 = 0$。求$\lVert h_{k+1} - h_k \rVert_1$以及包络线$G$。
2. 在证明中，为什么是$\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$？
3. 一个有界函数的均匀柯西序列是否在$L^\infty$中是柯西序列？
:::
