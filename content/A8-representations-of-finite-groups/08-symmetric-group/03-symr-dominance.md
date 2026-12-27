---
title: 支配序
---

$\xi^\lambda$可能有哪些成分？答案要用到分拆上的一个偏序。一个分拆的图的上方各行较长时，它在这个偏序中较大。

::: definition def:symr-dominance (支配序)
设$\lambda$和$\mu$是$n$的划分。若$\mu$支配$\lambda$，记作$\mu \trianglerighteq \lambda$，则
$$ \mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i \qquad \text{for all } i \ge 1 . $$
这种关系称为**支配序**。当$\mu \trianglerighteq \lambda$且$\mu \ne \lambda$时，我们写$\mu \triangleright \lambda$。
:::

::: lean def:symr-dominance
:::

这个关系是自反且传递的。它也是反对称的，因为部分和决定了各个部分。所以这是一个偏序。划分$(n)$支配所有其他划分，而所有其他划分都支配$(1^n)$。当$n \le 5$时，任意两个划分都是可比的；但取$n = 6$时，$(4, 1, 1)$的部分和是$4, 5, 6$，而$(3, 3)$的部分和是$3, 6, 6$，两者互不支配。对$(4, 1^{n - 4})$和$(3, 3, 1^{n - 6})$也是如此，所以当$n \ge 6$时，这个序不是全序。@fig:symr-dominance展示了$6$的$11$个划分上的这个序。

::: figure fig:symr-dominance {fig=a8-symr-dominance width=0.95}
$6$的划分上支配序的Hasse图，左边是$(6)$，右边是$(1^6)$。当$\mu \triangleright \lambda$且两者之间没有别的划分时，一条边连接左边的$\mu$和右边的$\lambda$。$(4, 1, 1)$与$(3, 3)$、$(3, 1^3)$与$(2^3)$这两对分别上下排列，因为它们不可比较。共轭把图左右翻转。
:::

字典序扩展了支配序。事实上，设$\mu \triangleright \lambda$，令$i$是第一个满足$\mu_i \ne \lambda_i$的指标。在$i$之前，部分和相等；且$\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$，因此$\mu_i > \lambda_i$。下一个结果是@fig:symr-dominance的对称性。

::: proposition prop:symr-dominance-transpose (支配与共轭) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
设$\lambda$和$\mu$是$n$的划分。则$\mu \trianglerighteq \lambda$当且仅当$\lambda' \trianglerighteq \mu'$。
:::

::: proof
按行数图$\lambda$中前$j$列的方块，得到$\lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j)$。因为$\min(a, j) = a - \max(a - j, 0)$中把$\lambda_i$换成$n$，下列关系仍成立：
$$ \lambda'_1 + \dots + \lambda'_j = n - \sum_i \max(\lambda_i - j, 0) . $$
这些数$\lambda_i - j$随$i$递减，所以它们的正部之和是部分和$\sum_{i \le r}(\lambda_i - j)$在$r \ge 0$上的最大值。记$\Lambda_r$和$M_r$分别为$\lambda$和$\mu$前$r$项之和，则
$$ \sum_i \max(\lambda_i - j, 0) = \max_{r \ge 0}(\Lambda_r - rj) , $$
对$\mu$也一样。若$\mu \trianglerighteq \lambda$，则对所有$r$有$\Lambda_r \le M_r$，所以$\lambda$的最大值不超过$\mu$的最大值。因此对所有$j$有$\lambda'_1 + \dots + \lambda'_j \ge \mu'_1 + \dots + \mu'_j$，即$\lambda' \trianglerighteq \mu'$。反过来，对$\lambda'$和$\mu'$应用这个结论，并用$\lambda'' = \lambda$和$\mu'' = \mu$。
:::

本章的核心引理比较两种填充方式。@fig:symr-row-column展示了该引理适用的情况。

::: lemma lem:symr-row-column (行对列) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
设$t$是$\lambda$的一个填充，$s$是$\mu$的一个填充，两者所用的数字都是$1, \dots, n$。假设$t$同一行中的任意两个数，都不会出现在$s$的同一列中。

1. 则$\mu \trianglerighteq \lambda$。
2. 若$\mu = \lambda$，则对每个$i$，表$t$中第$i$行的数恰好位于表$s$的第$1, \dots, \lambda_i$列，每列一个数。
:::

::: figure fig:symr-row-column {fig=a8-symr-row-column width=0.95}
左侧是一个 $t$ 对 $(3, 2, 1)$ 的填充，右侧是一个 $s$ 对 $(3, 2, 1)$ 的填充，$t$ 的行用三种颜色表示。$s$ 的每一列中，每种颜色的数字至多出现一次。正如引理第二部分所述，$t$ 中 $i$ 的数字位于 $s$ 的前 $\lambda_i$ 列中，且每列各有一个。
:::

::: proof
固定$i$。$t$的前$i$行共有$\lambda_1 + \dots + \lambda_i$个数。$s$的第$c$列至多含$t$每一行中的一个数，所以至多含这些数中的$i$个。它也至多含$\mu'_c$个数。按列数$\mu$前$i$行的格子，得$\sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i$。所以
$$ \lambda_1 + \dots + \lambda_i \le \sum_c \min(\mu'_c, i) = \mu_1 + \dots + \mu_i . $$ {#eq:symr-row-column}
这证明了第一部分。现在设$\mu = \lambda$。那么对每个$i$，@eq:symr-row-column的两端都相等。因此对每个$i$，$s$的第$c$列恰好含$t$前$i$行中的$\min(\lambda'_c, i)$个数。减去情形$i - 1$：$c$列含有$t$第$i$行中的一个数，当且仅当$\min(\lambda'_c, i) - \min(\lambda'_c, i - 1) = 1$，即$i \le \lambda'_c$。这当且仅当$c \le \lambda_i$时成立。
:::

::: check chk:symr-dominance
1. $(3, 3) \trianglerighteq (4, 1, 1)'$吗？先计算$(4, 1, 1)'$。
2. 找出$s$填入$(2, 2)$，以及$t$填入$(3, 1)$的方法，使得在$t$的每一行中，没有两个数出现在$s$的同一列里，或证明不存在这样的填法。
3. 证明$(n - 1, 1)$支配除$(n)$外的所有$n$的划分。
:::
