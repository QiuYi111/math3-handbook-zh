---
title: 谱型
---

$\mathbb{R}$ 上的有限 Borel 测度 $\mu$ 分成三部分。由 @thm:radn-lebesgue-decomposition，$\mu = \mu_{ac} + \mu_s$，其中 $\mu_{ac}$ 关于勒贝格测度绝对连续，$\mu_s$ 与勒贝格测度奇异。$\mu$ 的原子集合 $C$ 可数，因为测度大于 $\frac1n$ 的点至多有 $n \mu(\mathbb{R})$ 个。令 $\mu_{pp}(\Omega) = \mu(\Omega \cap C)$ 和 $\mu_{sc} = \mu_s - \mu_{pp}$。则 $\mu_{sc}$ 是奇异的，且没有原子。
$$ \mu = \mu_{pp} + \mu_{ac} + \mu_{sc} . $$ {#eq:spbd-three-parts}
$\mathcal{H}$ 中各向量的谱测度把 $\mathcal{H}$ 以同样方式分解。设 $E$ 是自伴算子 $A \in B(\mathcal{H})$ 的投影值测度，使得 $\mu_x(\Omega) = \lVert E(\Omega) x \rVert^2$，并设
$$ \begin{aligned} \mathcal{H}_{pp} &= \{ x : E(C) x = x \text{ for some countable } C \} , \\ \mathcal{H}_{ac} &= \{ x : E(N) x = 0 \text{ for every Lebesgue null set } N \} , \\ \mathcal{H}_{sc} &= \{ x : E(N) x = x \text{ for some null set } N, \text{ and } E(\{t\}) x = 0 \text{ for every } t \} . \end{aligned} $$
所以$x \in \mathcal{H}_{pp}$当$\mu_x$是原子之和时，$x \in \mathcal{H}_{ac}$当$\mu_x$是绝对连续时，$x \in \mathcal{H}_{sc}$当$\mu_x$是无原子的奇异时。

::: theorem thm:spbd-spectral-subspaces (谱子空间)
$\mathcal{H}_{pp}$、$\mathcal{H}_{ac}$ 和 $\mathcal{H}_{sc}$ 是约化 $A$ 的闭子空间，并且
$$ \mathcal{H} = \mathcal{H}_{pp} \oplus \mathcal{H}_{ac} \oplus \mathcal{H}_{sc} . $$
$x$的三个组成部分具有谱测度$(\mu_x)_{pp}$、$(\mu_x)_{ac}$和$(\mu_x)_{sc}$。
:::

::: proof
*子空间。* $\mathcal{H}_{ac}$ 是若干核的交。若 $E(C) x = x$ 且 $E(C') y = y$，则 $E(C \cup C')$ 固定 $x$ 和 $y$，因为 $E(C \cup C') E(C) = E(C)$。若 $x_n \to x$，其中 $E(C_n) x_n = x_n$，则 $C = \bigcup_n C_n$ 可数且 $E(C) x = x$。所以 $\mathcal{H}_{pp}$ 是闭子空间；同理，$\mathcal{H}_{sc}$ 也是闭子空间，因为可数个零测集的并仍是零测集。

*正交性。* 设 $E(C) x = x$，其中 $C$ 可数。若 $y \in \mathcal{H}_{ac}$，则 $\langle x, y \rangle = \langle x, E(C) y \rangle = 0$，因为 $C$ 是零测集。若 $y \in \mathcal{H}_{sc}$，则由 @eq:spbd-pvm 得 $E(C) y = \sum_{t \in C} E(\{t\}) y = 0$，从而也有 $\langle x, y \rangle = 0$。若 $x \in \mathcal{H}_{ac}$ 且 $E(N) y = y$，其中 $N$ 为零测集，则 $\langle x, y \rangle = \langle E(N) x, y \rangle = 0$。

*分解。* 设 $x \in \mathcal{H}$，设 $C$ 是 $\mu_x$ 的原子集合，并设 $N$ 为零测集，满足 $(\mu_x)_s(\mathbb{R} \setminus N) = 0$。把 $N$ 替换为 $N \setminus C$，并令 $R = \mathbb{R} \setminus (C \cup N)$。则 $x = E(C) x + E(N) x + E(R) x$，且 $E(\Omega') x$ 的谱测度为 $\Omega \mapsto \mu_x(\Omega \cap \Omega')$。所以 $E(C) x$ 的测度为 $(\mu_x)_{pp}$，从而属于 $\mathcal{H}_{pp}$。$E(N) x$ 的测度为 $(\mu_x)_{sc}$，由零测集 $N$ 承载，且没有原子，所以属于 $\mathcal{H}_{sc}$。$E(R) x$ 的测度为 $(\mu_x)_{ac}$，所以属于 $\mathcal{H}_{ac}$。

*约化。* $E(\Omega)$ 与 $A$ 可交换，所以 $A$ 把这三个子空间各自映射到自身。自伴算子的闭不变子空间会约化它，正如 @sec:spbd-multiplication 中 $\mathcal{H}_x$ 的情形。
:::

::: definition def:spbd-spectral-types (谱型)
**纯点谱** $\sigma_{pp}(A)$、**绝对连续谱** $\sigma_{ac}(A)$ 和 **奇异连续谱** $\sigma_{sc}(A)$ 分别是 $A$ 限制在 $\mathcal{H}_{pp}$、$\mathcal{H}_{ac}$ 和 $\mathcal{H}_{sc}$ 上的谱，其中 $\sigma(A|_{\{0\}}) = \emptyset$。
:::

于是 $\sigma(A) = \sigma_{pp}(A) \cup \sigma_{ac}(A) \cup \sigma_{sc}(A)$，因为 $z - A$ 可逆当且仅当它的三个限制都可逆。若 $E(C) x = x$，则 $x = \sum_{t \in C} E(\{t\}) x$，即由 @prop:spbd-support 得到的特征向量之和。所以 $\mathcal{H}_{pp}$ 是特征向量的闭张成，$\sigma_{pp}(A)$ 是特征值集合的闭包。当 $\mathcal{H} = \mathcal{H}_{ac}$ 时，算子 $A$ 具有纯绝对连续谱；另外两种类型也类似。@fig:spbd-types 的三个分布函数展示了三种测度类型。

::: figure fig:spbd-types {fig=n12-spbd-types width=0.95}
$[0, 1]$ 上三种类型测度的分布函数 $\lambda \mapsto \mu((-\infty, \lambda])$。（a）纯点型：$\frac14 (\delta_{0.2} + 2 \delta_{0.5} + \delta_{0.8})$，一个阶梯函数。（b）绝对连续型：密度 $6 \lambda (1 - \lambda)$，一条光滑曲线。（c）奇异连续型：康托尔函数，连续且在康托尔集外取常值。
:::

::: example ex:spbd-types-examples
$M_x$ 在 $L^2[0, 1]$ 和 $-\Delta$ 在 $\ell^2(\mathbb{Z})$ 上具有完全的绝对连续谱。对于 $M_x$，对应的是 $d\mu_u = |u|^2 \, dx$。对于 $-\Delta$，$\mu_u$ 是 $|U u|^2 \, d\theta / 2\pi$ 在 $g = 2 - 2 \cos \theta$ 作用下的像，而当 $N$ 为零时，$g^{-1}(N)$ 也为零，因为 $g' \ne 0$ 与 $\{0, \pi\}$ 无关。@ex:spbd-diagonal 的对角算子具有纯点谱 $\{0\} \cup \{\frac1n\}$，该谱包含点 $0$，但该点不是特征值。
:::

::: example ex:spbd-cantor
设$\mu_c$为$[0, 1]$上的康托测度，其分布函数是康托函数；设$A$为$L^2(\mu_c)$上乘以$x$的乘法算子。同@ex:spbd-position，有$d\mu_u = |u|^2 \, d\mu_c$。测度$\mu_c$不含原子，支集为康托集，而康托集是零测集（@exr:spbd-cantor-singular）。因此$A$具有纯奇异连续谱，即康托集。$\mu_c$的傅里叶系数$\hat\mu_c(n) = \int e^{-2\pi i n t} \, d\mu_c(t)$也体现了这种奇异性。由于$t = \sum_k 2 \varepsilon_k 3^{-k}$，其中各位数字$\varepsilon_k \in \{0, 1\}$独立且等概率，
$$ |\hat\mu_c(n)| = \prod_{k \ge 1} \Big| \cos \frac{2 \pi n}{3^k} \Big| . $$ {#eq:spbd-cantor-product}
当$n = 3^m$时，前$m$个因子都是$1$，因此对每个$m$都有$|\hat\mu_c(3^m)| = |\hat\mu_c(1)| \approx 0.3714$（@fig:spbd-cantor）。由@thm:ftr-riemann-lebesgue，绝对连续测度的系数趋于$0$，所以$\mu_c$不是绝对连续的。
:::

::: figure fig:spbd-cantor {fig=n12-spbd-cantor width=0.9}
$|\hat\mu_c(n)|$为康托测度傅里叶系数的模，$1 \le n \le 250$，由@eq:spbd-cantor-product得到。点$n = 1, 3, 9, 27, 81, 243$（较大的点）的值都是$0.3714$，这些系数不趋于$0$。
:::

::: example ex:spbd-rank-one
秩一扰动可能改变谱型。设$c > 0$，并在$L^2[0, 1]$上定义$B_c u = x u + c \langle 1, u \rangle 1$。对$\lambda > 1$，令$u(x) = 1/(\lambda - x)$。则$(B_c - \lambda) u = -1 + c \langle 1, u \rangle$，且$\langle 1, u \rangle = \log \frac{\lambda}{\lambda - 1}$。所以当$c \log \frac{\lambda}{\lambda - 1} = 1$时，$\lambda$是特征值，即
$$ \lambda = \frac{1}{1 - e^{-1/c}} > 1 . $$
因此$B_c$有非零的纯点谱部分，而$M_x = B_0$没有。@exr:spbd-rank-one表明这个特征值是唯一的，并处理了$c < 0$的情形。
:::

::: pitfall
三种谱未必互不相交，且$\sigma_{pp}(A)$不是特征值集合。对$M_x \oplus A$，若$A$取@ex:spbd-diagonal，则$\sigma_{pp} = \{0\} \cup \{\frac1n\}$包含在$\sigma_{ac} = [0, 1]$内。
:::

::: check chk:spbd-types
1. 为什么每一个特征向量都位于$\mathcal{H}_{pp}$？
2. 求$\operatorname{diag}(1, 2) \oplus M_x$在$\mathbb{C}^2 \oplus L^2[0, 1]$上的$\mathcal{H}_{pp}$、$\mathcal{H}_{ac}$和$\mathcal{H}_{sc}$。
:::
