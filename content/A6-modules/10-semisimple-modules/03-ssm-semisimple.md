---
title: 半单模
---

## 一个性质的三种形式

向量空间是一组基所确定的各条直线的直和。每个子空间都有补空间，每个空间都是若干条直线的和。对于任意环，具有这些性质的模是半单模。

::: definition def:ssm-semisimple-module (半单模)
一个左 $R$-模 $M$是 **半单模**，当它是由简单子模构成的和：存在一个族 $(S_i)_{i \in I}$ 的简单子模，满足 $M = \sum_{i \in I} S_i$。
:::

::: lean def:ssm-semisimple-module
:::

这个族可以是空的，所以$M = 0$是半单的。这类的和不一定是直和。群$\mathbb{Z}/2 \oplus \mathbb{Z}/2$是它的三个阶为$2$的子群的加和，其中任意两个子群的和已经是直和，且等于整个群。

主定理的证明依赖于一个引理。和$N + \sum_{j \in J} S_j$是直和，当且仅当每个元素都能唯一地写成$n + \sum_j s_j$，其中只有有限个$s_j \neq 0$。等价地，只有当$n = 0$且所有$s_j = 0$时，才有$0 = n + \sum_j s_j$。

::: lemma lem:ssm-complement (从加项得到补模) {lean="none: this library has a complement, but not one that is a sum of members of the family"}
设$M = \sum_{i \in I} S_i$，其中各$S_i$是单子模，又设$N$是$M$的子模。则存在子集$J \subseteq I$，使得
$$ M = N \oplus \bigoplus_{j \in J} S_j . $$ {#eq:ssm-complement}
:::

::: proof
设$P$为所有满足和$N + \sum_{j \in J} S_j$是直和的子集$J \subseteq I$的集合，按包含关系排序。该集合包含$\varnothing$。设$\mathcal{C}$是$P$中的一个链，$U$为其并集。一个关系$0 = n + s_{j_1} + \dots + s_{j_r}$满足$j_1, \dots, j_r \in U$仅涉及有限多个下标。这些下标都位于该链的一个成员中，其中和是直和，因此所有项都是$0$。所以$U \in P$，且它是$\mathcal{C}$的上界。由Zorn引理（@thm:fld-zorn），$P$存在一个极大元$J$。

设$Q = N \oplus \bigoplus_{j \in J} S_j$。对$i \in I$，$S_i \cap Q$是单模$S_i$的子模，因此它要么是$0$，要么是$S_i$。如果它等于$0$，则$i \notin J$，且由$N$、$S_i$以及各$S_j$（其中$j \in J$）构成的和是直和。事实上，由$0 = q + s_i$（其中$q \in Q$）得到$s_i = -q \in Q \cap S_i = 0$，所以$q = 0$，于是所有项都是$0$，因为和$Q$是直和。从而$J \cup \{i\} \in P$，这与$J$的选择矛盾。所以对每个$i$，都有$S_i \subseteq Q$，并且$Q = M$。
:::

@fig:ssm-complement展示了平面$k^2$中域$k$上的半单模块的证明，其简单子模为直线。

::: figure fig:ssm-complement {fig=a6-ssm-complement width=0.95}
@lem:ssm-complement在$M = k^2 = S_1 + S_2 + S_3$中的证明，其中$N$是一条直线。左图：$N$以及三条直线$S_i$。中图：$N \cap S_1 = 0$，所以$S_1$加入进来，而$N \oplus S_1$是整个平面。右图：$S_2$和$S_3$已经包含在$N \oplus S_1$中，所以$J = \{1\}$是极大的，而$S_1$是$N$的补空间。
:::

::: theorem thm:ssm-equivalent (半单性的三种形式)
对于一个左 $R$-模 $M$，下列条件等价。

1. $M$是若干个简单子模的和。
2. $M$是若干单子模的直和。
3. $M$的每个子模$N$都有补子模：即存在子模$N'$，满足$M = N \oplus N'$。
:::

::: proof
由 1 推出 2。取@lem:ssm-complement，并令$N = 0$。

由 2 推出 1。直和也是一种和。

由 1 推出 3。由@lem:ssm-complement，$N' = \bigoplus_{j \in J} S_j$是补子模。

由 3 推出 1。首先，性质 3 对$M$的每个子模$L$都成立。设$K \subseteq L$是子模，且$M = K \oplus C$。每个$x \in L$都可写作$x = a + c$，其中$a \in K$，$c \in C$，并且$c = x - a \in L$。因此$L = K \oplus (L \cap C)$。

其次，若$L \neq 0$满足 3，则$L$有单子模。设$x \in L$非零。由@cor:ssm-simple-quotient，$Rx$有子模$K$，使$Rx/K$为单模。由第一步，$Rx = K \oplus K'$，于是$K' \cong Rx/K$是$L$的单子模。

现在设$N$是$M$的所有单子模的和，并设$M = N \oplus N'$。若$N' \neq 0$，由第二步它有一个单子模。这个单子模同时位于$N$和$N'$中，而这两者的交为$0$。这不可能，所以$N' = 0$，从而$M = N$。
:::

::: lean thm:ssm-equivalent
:::

对于除环$D$上的向量空间$V$，直线$Dv$都是单模，且$V$是它们的和。于是该定理给出了$V$的一组基：从直和的每条直线中各取一个非零向量。当$N$是线性无关族的张成时，@lem:ssm-complement可将该族扩充为一组基。这就是@thm:fld-basis-exists中的论证，只是现在是在除环上进行的。

## 例子与稳定性

群$\mathbb{Z}/6 = \mathbb{Z}/2 \oplus \mathbb{Z}/3$是半单的。群$\mathbb{Z}/4$不是：它唯一的单子模是$2\mathbb{Z}/4$（@fig:ssm-simple），所以它所有单子模的和并不是整个$\mathbb{Z}/4$。在第三种形式中，子模$2\mathbb{Z}/4$没有补模。群$\mathbb{Z}$不是半单的，因为它根本没有单子模（@pit:ssm-no-simple-quotient）。

::: example ex:ssm-infinite-sum (所有素数上的和与积)
设$M = \bigoplus_p \mathbb{Z}/p$，对所有素数$p$，以及$P = \prod_p \mathbb{Z}/p$。和$M$依定义是半单的，且不是有限生成的。积$P$包含$M$，即那些仅有有限个非零项的序列。元素$u = (1, 1, 1, \dots)$属于$P$，具有无限阶，因为$nu$在素数$p > n$处不是$0$。因此$\mathbb{Z}u \cong \mathbb{Z}$属于$P$。半单模块的子模也是半单的（见@prop:ssm-sub-quotient），而$\mathbb{Z}$不是，所以$P$不是半单的。此处$P$的简单子模是其在各个素数位置上的$\mathbb{Z}/p$，它们的和为$M$，而非$P$。
:::

::: proposition prop:ssm-sub-quotient (子模、商模与和模)
半单模块的子模、商模以及直和都是半单的。
:::

::: proof
设$M = \sum_i S_i$是半单的，$f : M \to M'$是满同态。则$M' = \sum_i f(S_i)$。$f$在$S_i$上的核是$0$或$S_i$，所以$f(S_i)$是单模或$0$。因此$M'$是若干单子模的和。这涵盖了商模。一个子模$N$有补子模$N'$由@thm:ssm-equivalent得到，且$N \cong M/N'$是商模。若干单子模的和的直和是单子模的和。
:::

::: lean prop:ssm-sub-quotient
:::

::: check chk:ssm-semisimple
1. $\mathbb{Z}/30$是否是半单的？$\mathbb{Z}/12$是否是半单的？
2. 找出$\mathbb{Z}/2 \oplus 0$在$\mathbb{Z}/2 \oplus \mathbb{Z}/2$中的两个不同的补模。
3. $\mathbb{Q}$是半单$\mathbb{Z}$-模吗？
:::
