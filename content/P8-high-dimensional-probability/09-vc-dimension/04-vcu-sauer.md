---
title: 萨乌尔与谢拉的引理
---

当达到VC维$d$时，增长函数小于$2^N$。它仍可能达到$2^N - 1$。事实上，增长函数至多是$N$的$d$次多项式，原因在于对被打碎集合的计数。

::: lemma lem:vcu-pajor (帕约引理) {lean="none: Mathlib has it as Finset.card_le_card_shatterer; the tie is planned"}
设$\mathcal{A}$是有限集$F$的子集类。则$\mathcal{A}$至少能破碎$F$的$\lvert \mathcal{A} \rvert$个子集。
:::

证明是对$F$（@exr:vcu-pajor）大小进行归纳。将$\mathcal{A}$分为不含点$x$的成员和含$x$的成员。若两部分都破碎同一集合$B$而不含$x$，则$\mathcal{A}$破碎$B$和$B \cup \{x\}$，因此在两部分计数之和中没有损失。

::: theorem thm:vcu-sauer (萨乌尔-谢拉引理) {lean="none: in Mathlib the first bound for finite families follows from Finset.card_le_card_shatterer and Finset.card_shatterer_le_sum_vcDim; the tie is planned"}
设$\mathcal{A}$的有限VC维数为$d$。则对任意$N \ge 1$
$$ \Pi(N) \le \sum_{k=0}^d \binom Nk , \qquad \text{and} \qquad \Pi(N) \le \Big( \frac{eN}{d} \Big)^d \quad \text{if } N \ge d \ge 1 . $$ {#eq:vcu-sauer}
:::

::: proof
设$x_1, \ldots, x_N \in S$，并设$F$是这些点组成的集合，共有$m \le N$个成员。向量$(\mathbf{1}_A(x_i))_{i \le N}$的个数等于集合$A \cap F$的个数。由@lem:vcu-pajor可知，这些集合组成的类至少打碎$F$的这么多个子集。被这个类打碎的子集也被$\mathcal{A}$打碎，所以它至多有$d$个点。至多含$d$个点的子集有$\sum_{k \le d} \binom mk \le \sum_{k \le d} \binom Nk$个（@thm:choose-counts-subsets）。

对于第二个界，令$N \ge d \ge 1$。由于$d/N \le 1$，当$k \le d$时有$1 \le (N/d)^d (d/N)^k$。所以
$$ \sum_{k=0}^d \binom Nk \le \Big( \frac Nd \Big)^d \sum_{k=0}^N \binom Nk \Big( \frac dN \Big)^k = \Big( \frac Nd \Big)^d \Big( 1 + \frac dN \Big)^N \le \Big( \frac{eN}{d} \Big)^d . $$ {#eq:vcu-binomial}
:::

所以，对所有$N$，$\Pi(N)$都等于$2^N$；否则它至多是$N$的多项式。这就是 **Sauer-Shelah 引理**。第一个界不能改进：无限集中所有至多含$d$个点的集合组成的类，其维数为$d$，并且对每个$N$都取等号。

对于特殊的类，增长函数可能更小。我们计算半平面在平面上一般位置的$N$个点（即没有三点共线）中截出的子集个数。

::: example ex:vcu-count (半平面)
设这个数为$c(N)$，带有$c(1) = 2$。在$N$个点上添加一个点$p$，使得位置保持一般性。旧点的子集$B$给出新点的两个子集，当且仅当两个半平面分别截出$B$和$B \cup \{p\}$。这恰好发生在一条通过$p$的直线，且不经过任何旧点，使得$B$位于一侧，其余旧点位于另一侧时。（设$f$和$g$分别为两个半平面的函数$\langle a, x \rangle - b$，且在点处无零值。$f$与$g$的某种加权平均在$p$处为$0$，并且在旧点处具有与$f$和$g$相同的符号。）

将一条有向直线绕$p$旋转一周。它经过$N$个旧点各两次，出现在$2N$个不同方向上。这些方向之间共有$2N$段弧。这些弧在直线左侧形成$2N$个不同的点集。事实上，从一段弧到另一段弧的两条路径中，总有一条不超过半圈。沿这条路径，直线恰好经过某个旧点一次，而这个点只在两段弧中的一段位于左侧。因此$c(N + 1) = c(N) + 2N$，并且
$$ c(N) = N^2 - N + 2 = 2 \sum_{k=0}^2 \binom{N-1}{k} . $$ {#eq:vcu-count}
当$N = 3, 4, 10$时，这分别是$8$、$14$和$92$。@thm:vcu-sauer在$d = 3$时的界给出$8$、$15$和$176$。缺少的两个四点子集，是@fig:vcu-four-points中的实心点集和空心点集。
:::

@fig:vcu-growth比较这些数字。

::: figure fig:vcu-growth {fig=p8-vcu-growth width=0.75}
所有子集的数量$2^N$、上界$\sum_{k \le 3} \binom Nk$和半平面的数量$c(N) = N^2 - N + 2$（其中$N \le 20$），都以对数尺度表示。这三个数在$N = 3$时相等。当$N = 20$时，它们分别为$1{,}048{,}576$、$1{,}351$和$382$。
:::

在维度$n$时，计数为$2 \sum_{k \le n} \binom{N-1}{k}$。托马斯·科弗为线性决策规则推导出了这一结果[@cover1965]。

::: check chk:vcu-sauer
1. 一个类满足$\Pi(10) = 200$。它的VC维最小可能是多少？
2. 写出$F = \{1, \ldots, 7\}$中至多含一个点的全部$8$个集合。这个类能打碎$F$的多少个子集？
3. 设$\mathcal{A}$的维数为$5$。$\Pi(6) = 63$可能吗？$\Pi(7) = 127$可能吗？
:::
