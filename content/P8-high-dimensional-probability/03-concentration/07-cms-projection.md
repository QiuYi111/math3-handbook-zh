---
title: 随机投影
---

一个数据集包含$N$个点，位于高维空间$n$中。能否将其映射到一个维度远小的$m$维空间，并近似保持所有距离？固定投影可能表现很差，因为它会将两个相差核空间向量的点映射到同一个点。随机投影到$m$维，再乘以$\sqrt{n/m}$，能以至少$1 - 2e^{-c\varepsilon^2m}$（@thm:cms-projection）的概率，使每个单个距离的误差控制在$[1 - \varepsilon, 1 + \varepsilon]$以内。

先说明什么是随机子空间。设$1 \le m \le n$，令$P$为到$m$维随机子空间的正交投影。若对每个正交$n \times n$矩阵$Q$，$QPQ^{\mathsf T}$与$P$同分布，则称$P$的分布关于旋转不变。一个例子是$m$个相互独立的$\mathbb{R}^n$中的标准高斯向量$g_1, \ldots, g_m$的张成空间。以概率$1$它们线性无关，因为少于$n$个向量张成的空间，其勒贝格测度为$0$。向量$Qg_1, \ldots, Qg_m$具有相同的联合分布，而到它们张成空间的投影为$QPQ^{\mathsf T}$。

::: theorem thm:cms-projection (随机投影的长度) {lean="none: Mathlib has no law of a random subspace"}
存在一个通用常数$c > 0$，具有这一性质。设$1 \le m \le n$，令$P$为$\mathbb{R}^n$到一个随机子空间的投影，该子空间维度为$m$，其分布关于旋转不变。对于每个固定的$x \in \mathbb{R}^n$和每个$\varepsilon > 0$
$$ (1 - \varepsilon) \sqrt{\frac mn} \, \lvert x \rvert \le \lvert Px \rvert \le (1 + \varepsilon) \sqrt{\frac mn} \, \lvert x \rvert $$ {#eq:cms-projection}
以至少$1 - 2e^{-c\varepsilon^2m}$的概率。常数$c = \frac1{36\pi^2}$是足够的。
:::

想法是交换角色：一个固定向量和一个随机子空间，相对于一个随机向量和一个固定子空间处于相同的位置。随机点$\theta$到固定子空间的投影长度是$\theta$的$1$-Lipschitz函数，因此@thm:cms-sphere适用。

::: proof
对于$x = 0$，该命题是显然的，因此由齐次性可假设$\lvert x \rvert = 1$。设$P_0$为到前$m$个坐标的投影。

一个随机点与一个固定子空间。设 $a \ge 0$。对每个 $\xi \in S^{n-1}$，存在一个正交矩阵 $Q$，满足 $Qx = \xi$。由于 $\lvert P\xi \rvert = \lvert PQx \rvert = \lvert Q^{\mathsf T}PQx \rvert$，且 $Q^{\mathsf T}PQ$服从 $P$的分布，可得 $\mathbb{P}(\lvert Px \rvert \le a) = \mathbb{P}(\lvert P\xi \rvert \le a)$。对 $\xi$取关于测度 $\sigma_{n-1}$的平均值，并交换积分顺序（@thm:fub-tonelli）。
$$ \mathbb{P}(\lvert Px \rvert \le a) = \mathbb{E} \, \sigma_{n-1}\big( \{ \xi : \lvert P\xi \rvert \le a \} \big) = \sigma_{n-1}\big( \{ \xi : \lvert P_0\xi \rvert \le a \} \big) . $$
最后一步写出 $P = QP_0Q^{\mathsf T}$ 与正交 $Q$，所以 $\lvert P\xi \rvert = \lvert P_0Q^{\mathsf T}\xi \rvert$。测度 $\sigma_{n-1}$ 在 $Q$（@thm:cvar-polar）下不变，因此对于每个 $P$ 的取值，集合的测度相同。因此 $\lvert Px \rvert$ 服从 $f(\theta) = \lvert P_0\theta \rvert$ 的分布。

*均值。* 设 $b = \sqrt{m/n}$。由于 $\lvert g \rvert$ 和 $\theta = g/\lvert g \rvert$ 相互独立，故有 $\mathbb{E} \lvert P_0g \rvert = \mathbb{E} \lvert g \rvert \cdot \mathbb{E} f(\theta)$。这里 $P_0g$ 是 $\mathbb{R}^m$ 中的标准高斯向量。因此 $\mathbb{E} \lvert P_0g \rvert \ge \sqrt{m - 1}$（@exr:rvd-variance-half；对于 $m = 1$ 这是显然的），且 $\mathbb{E} \lvert g \rvert \le \sqrt n$。这给出了 $\mathbb{E} f(\theta)$ 的一个下界。上界为 $(\mathbb{E} f(\theta)^2)^{1/2} = b$。所以
$$ 0 \le b - \mathbb{E} f(\theta) \le \frac{\sqrt m - \sqrt{m-1}}{\sqrt n} \le \frac1{\sqrt{mn}} = \frac bm . $$ {#eq:cms-projection-mean}

*尾部。* 设 $\varepsilon \ge \frac2m$。若 $\lvert f(\theta) - b \rvert > \varepsilon b$，则 $\lvert f(\theta) - \mathbb{E} f(\theta) \rvert > \varepsilon b - \frac bm \ge \frac{\varepsilon b}2$。函数 $f$ 是 $1$-Lipschitz 的，因此由 @thm:cms-sphere 且带入 $t = \frac{\varepsilon b}2$，该事件的概率至多为 $2 e^{-\varepsilon^2m/(36\pi^2)}$。设 $\varepsilon < \frac2m$。则 $\varepsilon^2m < \frac4m \le 4$，且 $2e^{-4/(36\pi^2)} > 1$。所以该界限是平凡的。
:::

@fig:cms-projection展示了$n = 1{,}000$以及$m$的三个取值对应的长度。当$m$相对于$n$较小时，它们的标准差接近$1/\sqrt{2m}$。

::: figure fig:cms-projection {fig=p8-cms-projection width=0.85}
单位向量$x$在$n = 1{,}000$维时$\sqrt{n/m} \, \lvert Px \rvert$的长度，以及$m = 10$、$50$和$250$的情况：每组$20{,}000$个值的直方图。它们的标准差分别为$0.220$、$0.097$和$0.039$。
:::

## 所有距离同时呈现

失败的概率在$m$上呈指数级很小，因此我们可以对所有点对使用并集界限。

::: corollary cor:cms-few-dimensions (很少的维度就足够了) {lean="none: it follows from the theorem on random projections"}
存在一个通用常数$C$，具有这一性质。设$x_1, \ldots, x_N \in \mathbb{R}^n$且$N \ge 2$，设$0 < \varepsilon < 1$，并设$m$为整数，使得
$$ C \varepsilon^{-2} \log N \le m \le n . $$ {#eq:cms-dimension}
设$P$如@thm:cms-projection及$A = \sqrt{n/m} \, P$所述，以至少$1 - \frac1N$的概率有
$$ (1 - \varepsilon) \lvert x_i - x_j \rvert \le \lvert Ax_i - Ax_j \rvert \le (1 + \varepsilon) \lvert x_i - x_j \rvert \qquad \text{for all } i, j . $$ {#eq:cms-distances}
:::

::: proof
将@thm:cms-projection应用于每个向量$x_i - x_j$与$i < j$。其中一个界限以至多概率$\frac{N(N-1)}2 \cdot 2e^{-c\varepsilon^2m} \le N^2e^{-c\varepsilon^2m}$失效。若$c\varepsilon^2m \ge 3 \log N$成立，则此概率至多为$\frac1N$，因此$C = 3/c$是足够的。
:::

$A$的像是一个维数为$m$的子空间，因此可以使用$m$个坐标来表示这些像。一个阶为$\varepsilon^{-2} \log N$的$m$对每一个$n$都足够。

::: example ex:cms-million (一百万个点)
设 $N = 10^6$ 和 $\varepsilon = \frac1{10}$，则 $\varepsilon^{-2} \log N = 1{,}382$，对于任意维度的点有 $n$。我们证明中的常数 $C = 108\pi^2 = 1{,}066$ 仅给出 $m = 1.5 \cdot 10^6$。

直接计算效果更好。将$P$替换为一个$m \times n$矩阵$G$，其元素为相互独立的标准正态随机变量。对于单位向量$x$，向量$Gx$是$\mathbb{R}^m$中的标准高斯向量，且$\lvert Gx \rvert^2$是$m$个平方项之和。若$\big\lvert \frac1m \lvert Gx \rvert^2 - 1 \big\rvert \le \varepsilon$成立，则$\big\lvert \frac1{\sqrt m} \lvert Gx \rvert - 1 \big\rvert \le \varepsilon$成立。因此，由@eq:sgv-chi-squared可知，至少有一个向量不满足条件的概率至多为$2e^{-\varepsilon^2m/8}$。于是，对于矩阵$\frac1{\sqrt m} G$，在@eq:cms-dimension中$C = 24$就足够，且$m = 33{,}158$成立。
:::

@exr:cms-signs对独立随机符号构成的矩阵也成立，这种矩阵更易于存储。

::: check chk:cms-projection
1. @thm:cms-projection对$m = n$说了什么？
2. 一个固定集合有 $N = 1{,}000$ 个点。点的数量增长到 $10^6$。$m$ 的上界以什么倍数增长？
3. 该推论对固定的点成立，随机$A$也满足。是否存在一个矩阵$A$，满足$m < n$和@eq:cms-distances，对任意$N$个点都成立？
:::
