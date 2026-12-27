---
title: 阿尔泽拉–阿斯科利定理
---

本节找出集合$C(K)$的紧集。紧集是闭集，因此许多函数集合缺乏紧性，仅仅是因为它们不闭。以下概念涵盖这些情况。

::: definition def:asc-relatively-compact (相对紧集)
度量空间 $X$ 的一个子集 $A$ 在 $X$ 中是**相对紧致**的，当且仅当它的闭包 $\overline{A}$ 是紧致的。
:::

::: lean def:asc-relatively-compact
:::

::: proposition prop:asc-relatively-compact (相对紧致性的判别准则)
设$A$是度量空间$X$的一个子集。

1. 集合$A$相对紧致，当且仅当$A$中的每个序列都有一个在$X$中收敛的子列。
2. 若$X$完备，则$A$相对紧致当且仅当它全有界。
:::

::: proof
1. 若$\overline{A}$紧致，则它序列紧致（@thm:cpt-sequential-equivalence），且$A$中的序列是$\overline{A}$中的序列。反之，设$(y_n)$是$\overline{A}$中的序列。选取$a_n \in A$使$d(a_n, y_n) < \tfrac1n$成立。子列$a_{n_k}$收敛于某个$x \in X$，于是$y_{n_k} \to x$也收敛。由于$\overline{A}$是闭集，故$x \in \overline{A}$。所以$\overline{A}$序列紧致，因而是紧致的。
2. 全有界集的子集全有界，所以相对紧致集全有界。反之，设$A$全有界。$A$的有限$\varepsilon$-网也是$\overline{A}$的有限$2\varepsilon$-网，所以$\overline{A}$全有界。它在完备空间$X$中闭，因此完备（@thm:cmpl-closed-subspace），再由@cor:cpt-closed-totally-bounded知它紧致。
:::

::: lean prop:asc-relatively-compact
:::

## 对角线论证

主要定理的证明首先使一个子列在可数多个点上收敛。所用的工具是对角线论证法，该方法@thm:cpt-countable-product曾用于可数积的情况。

::: proposition prop:asc-diagonal (对角线论证)
设$D = \{ d_1, d_2, d_3, \dots \}$为可数集，设$(f_n)$为定义在$D$上的实值函数序列，且对每个$d \in D$有$\sup_n |f_n(d)| < \infty$。则存在一个子列$(f_{n_k})$，它在$D$的每一点上收敛。
:::

::: proof
我们选取无穷指标集链$S_1 \supseteq S_2 \supseteq S_3 \supseteq \cdots$。序列$(f_n(d_1))$有界，因此由@thm:bolzano-weierstrass，它沿某个无穷指标集$S_1$收敛。设$j \ge 2$，再取$S_{j-1}$。有界序列$(f_n(d_j))_{n \in S_{j-1}}$沿某个无穷指标集$S_j \subseteq S_{j-1}$收敛。于是对每个$i \le j$，$(f_n(d_i))_{n \in S_j}$收敛，因为$S_j \subseteq S_i$。

设$n_k$为$S_k$的第$k$个元素。由于$S_{k+1} \subseteq S_k$，$S_k$的第$k$个元素不超过$S_{k+1}$的第$k$个元素，而后者小于它的第$(k+1)$个元素。因此$n_k < n_{k+1}$。固定$j$。对$k \ge j$，有$n_k \in S_k \subseteq S_j$。所以$(n_k)_{k \ge j}$是$S_j$中的递增序列，且$(f_{n_k}(d_j))_{k \ge j}$是收敛序列的子列，因而收敛。
:::

@fig:asc-diagonal说明了指标的选取。

::: figure fig:asc-diagonal {fig=n3-asc-diagonal width=0.75}
集合$S_k = \{ 2^k j - 1 : j \ge 1 \}$的对角线论证。第$k$行沿序列在$d_1, \dots, d_k$处收敛。第$k$行圈出的第$k$个元素给出对角子列的指标$1, 7, 23, 63, 159, \dots$。从第$k$项起，这些指标落在第$k$行中，因此在每个点$d_k$处数值收敛。
:::

## 从一个稠密集合到整个 K

在稠密集上的收敛并不能说明一般序列的性质。对于等度连续的序列，它意味着一致收敛。

::: lemma lem:asc-dense-convergence (在稠密集上收敛)
设$(f_n)$是$C(K)$中的等度连续序列，且在稠密集$D \subseteq K$的每一点上收敛。则$(f_n)$在$K$上一致收敛到一个关于$C(K)$的函数。
:::

::: proof
设$\varepsilon > 0$。由@thm:asc-uniform-equicontinuity，该序列一致等度连续，故存在$\delta > 0$，使对所有$n$，当$d(x, x') < \delta$时成立$|f_n(x) - f_n(x')| < \varepsilon/3$。因$D$稠密，开球$B(d, \delta)$（$d \in D$）覆盖$K$，由紧致性其中有限多个即可覆盖，中心为$d_1, \dots, d_m$。取$N$，使对所有$n, k \ge N$和所有$i \le m$有$|f_n(d_i) - f_k(d_i)| < \varepsilon/3$。令$x \in K$，取$i$满足$d(x, d_i) < \delta$。对$n, k \ge N$，
$$ |f_n(x) - f_k(x)| \le |f_n(x) - f_n(d_i)| + |f_n(d_i) - f_k(d_i)| + |f_k(d_i) - f_k(x)| < \varepsilon . $$ {#eq:asc-three-steps}
所以$(f_n)$是$C(K)$中的柯西序列。这个空间是完备的（@thm:nsp-ck-banach），因此该序列在其中收敛。
:::

@fig:asc-grid-proof展示了@eq:asc-three-steps的三个步骤。

::: figure fig:asc-grid-proof {fig=n3-asc-grid-proof width=0.65}
@lem:asc-dense-convergence的证明。以$d_1, \dots, d_5$中各点为中心、$\delta$为半径的区间覆盖$[0, 1]$，如轴上方的条块所示。在每个$d_i$处，函数$f_n$和$f_m$都很接近。在$d_5$附近的点$x$处，虚线依次连接$f_n(x)$到$f_n(d_5)$、到$f_m(d_5)$、到$f_m(x)$。每一步的长度都小于$\varepsilon/3$。
:::

## 定理

::: theorem thm:asc-arzela-ascoli (阿泽拉-阿斯科利定理)
设$K$为紧度量空间，$\mathcal{F} \subseteq C(K)$。下列条件等价。

1. $\mathcal{F}$在$C(K)$中是相对紧致的。
2. $\mathcal{F}$是有界的且等连续的。
3. $\mathcal{F}$逐点有界且等度连续。

特别地，$C(K)$中的函数集紧致，当且仅当它闭、有界且等度连续。
:::

::: proof
假设 1。紧集$\overline{\mathcal{F}}$有界（@prop:cpt-closed-bounded），所以$\mathcal{F}$有界。令$\varepsilon > 0$。集合$\mathcal{F}$全有界，故它在$C(K)$中有有限$\varepsilon/3$-网$g_1, \dots, g_m$。每个$g_i$由@thm:mcont-heine-cantor一致连续，故存在$\delta > 0$，使对所有$i$，当$d(x, x') < \delta$时成立$|g_i(x) - g_i(x')| < \varepsilon/3$。对$f \in \mathcal{F}$，取$i$使$\lVert f - g_i \rVert_\infty < \varepsilon/3$成立。若$d(x, x') < \delta$，则
$$ |f(x) - f(x')| \le |f(x) - g_i(x)| + |g_i(x) - g_i(x')| + |g_i(x') - f(x')| < \varepsilon . $$
所以$\mathcal{F}$一致等度连续，这就得到 2。

$C(K)$中的有界集是逐点有界的，所以 2 蕴含 3。

假设 3，设$(f_n)$是$\mathcal{F}$中的序列。紧空间$K$有可数稠密子集$D$（@prop:cpt-separable）。对$D$上的限制应用@prop:asc-diagonal，某个子列在每个点$D$处收敛。该子列等度连续，故由@lem:asc-dense-convergence在$C(K)$中收敛。由@prop:asc-relatively-compact的第 1 部分，$\mathcal{F}$相对紧致。

对于最后一个结论，紧集是闭集且相对紧的。一个满足条件2的闭集是相对紧的，并且等于其闭包，因此是紧集。
:::

::: lean thm:asc-arzela-ascoli
:::

该定理及其证明适用于映射$K \to \mathbb{R}^m$，其中$\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$是对$\mathbb{R}^m$上范数$|\cdot|$所取的范数。唯一的变化是@prop:asc-diagonal用@prop:cpt-rm-sequential代替了@thm:bolzano-weierstrass。

::: example ex:asc-compact-sets (函数的紧集)
1. 设 $L, R \ge 0$。满足 $f \in C[a, b]$且对所有 $x, x'$有 $|f(a)| \le R$和 $|f(x) - f(x')| \le L|x - x'|$的函数集是紧致的。它由 @prop:asc-lipschitz-family知是一致连续的，由于 $|f(x)| \le R + L(b - a)$知是有界的。它是闭集，因为一致极限保持这两个不等式。
2. 满足 $|f| \le 1$ 且 $|f'| \le 1$ 的 $f \in C^1[0, 1]$ 构成的集合是相对紧的，由第 1 部分及 $L = R = 1$，它不是闭的。函数 $f_n(x) = \sqrt{(x - \frac12)^2 + n^{-2}}$ 对于 $n \ge 2$ 属于其中，并且它们一致收敛到 $|x - \tfrac12|$，该函数在 $\tfrac12$ 处没有导数。
3. $C[0, 1]$中的闭单位球闭且有界，但不等度连续，因为它包含函数$x^n$（@ex:asc-equicontinuous）。所以它不紧致，正如@cor:nsp-compact-ball所述。
:::

@fig:asc-opening展示了两种情况：函数$\sin(nx)$没有公共$\delta$，而函数$\sin(x + n)$的斜率至多为$1$，因此存在一个收敛的子列。

::: pitfall
该定理需要一个紧致空间 $K$。在 $\mathbb{R}$ 上，设 $f$ 为一个在 $[0, 1]$ 外部消失且具有 $f(\tfrac12) = 1$ 的连续函数，其斜率至多为 $2$。其平移形式 $f_n(x) = f(x - 2n)$ 构成空间 $C_b(\mathbb{R})$ 中的有界且一致等连续族，其中 @thm:nsp-ck-banach。但 $\lVert f_n - f_m \rVert_\infty = 1$ 对于 $n \ne m$，因此不存在收敛于一致意义的子列。这些“突起”逃逸至无穷远，且不存在有限个点能控制它们。
:::

::: check chk:asc-theorem
1. $\{ \sin(x + c) : c \in \mathbb{R} \}$在$C[0, 2\pi]$中是否是紧集？
2. 集合$\{ \sin(cx) : c \in \mathbb{R} \}$在$C[0, 1]$中是否相对紧？
3. 在@lem:asc-dense-convergence的证明中，集合$\{ d_1, \dots, d_m \}$是有限的这一点在哪里重要？
:::
