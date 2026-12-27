---
title: 有多少个刘维尔数
---

刘维尔常数是一个数。在本节中，$\mathcal{L}$ 是所有刘维尔数组成的集合。这个集合大还是小？贝尔定理和勒贝格测度给出相反的答案。

对$n \geq 1$，令
$$ U_n = \bigcup_{q \geq 2}\ \bigcup_{p \in \mathbb{Z}}\Bigl(\frac pq - \frac1{q^n}, \frac pq + \frac1{q^n}\Bigr) \setminus \Bigl\{\frac pq\Bigr\} . $$ {#eq:dliu-open-sets}
由定义，$\mathcal{L} = \bigcap_{n \geq 1}U_n$。当$n$增大时，这些集合越来越小，$U_{n+1} \subseteq U_n$。@fig:dliu-covering展示了这些区间收缩得有多快。

::: figure fig:dliu-covering {fig=t8-dliu-covering width=0.95}
以$q^{-n}$为半径、以$[0, 1]$中满足$2 \leq q \leq 8$的分数$p/q$为中心的区间（$n = 3$和$n = 4$）。它们一起覆盖了长度$0.792$和$0.338$。
:::

::: theorem thm:dliu-residual-null (贝尔纲意义下大，勒贝格意义下小) {lean="none: Mathlib has both halves, as eventually_residual_liouville and volume_setOfPred_liouville"}
集合$\mathcal{L}$在$\mathbb{R}$中是剩余集，它的勒贝格测度为零。
:::

剩余集包含可数个稠密开集的交。所以$\mathcal{L}$的补集是贫集，但几乎所有数都在补集里。

::: proof
每个$U_n$都是开集。每个分数都可以用分母$q \geq 2$表示，因为$p/1 = 2p/2$。所以给定分数附近的点，除该分数本身外，都属于$U_n$。分数是稠密的，所以$U_n$稠密。由@prop:baire-residual-dense-open，集合$\bigcap U_n = \mathcal{L}$是剩余集。

为估计测度，设$n \geq 4$和$x \in \mathcal{L} \cap [0, 1]$。存在$q \geq 2$和$p$满足$\lvert x - p/q\rvert < q^{-n} \leq 1/q$。那么$-1 < p < q + 1$，所以$p$是$0, \dots, q$中$q + 1$个数之一。这些区间的长度是$2q^{-n}$。所以它们覆盖$\mathcal{L} \cap [0, 1]$，总长度为
$$ \sum_{q=2}^{\infty}2(q+1)q^{-n} \leq 3\sum_{q=2}^{\infty}q^{1-n} \leq 3 \cdot 2^{2-n} . $$ {#eq:dliu-cover-sum}
我们用到了$q + 1 \leq \frac32q$，以及当$t \geq 3$时的界
$$ \sum_{q=2}^{\infty}q^{-t} \leq 2^{-t} + \int_2^{\infty}\frac{dx}{x^t} = 2^{-t} + \frac{2^{1-t}}{t-1} \leq 2^{1-t} . $$ {#eq:dliu-tail}
当$n \to \infty$时，@eq:dliu-cover-sum的右边趋于$0$。所以$\mathcal{L} \cap [0, 1]$的测度为零。若$x \in \mathcal{L}$且$k \in \mathbb{Z}$，则$x + k \in \mathcal{L}$的分母为$p/q + k$。所以$\mathcal{L}$是可数个$\mathcal{L} \cap [0, 1]$的平移之并，它的测度为零。
:::

在@fig:dliu-baire中，区间越来越短，但每个$U_n$都靠近每个点。同样的覆盖还能给出更多信息。N6的豪斯多夫维数在更细的尺度上衡量一个测度为零的集合（@def:haus-dimension）。

::: figure fig:dliu-baire {fig=t8-dliu-baire width=0.95}
图中画出了$U_3$、$U_4$和$U_6$在$[0, 1]$上的部分，分母取$q \leq 30$。每个完整的$U_n$都是开集且稠密，但画出的部分长度分别为$0.821$、$0.344$和$0.070$。
:::

::: theorem thm:dliu-dimension-zero (零维) {lean="none: Mathlib has dimH, but not this statement"}
集合$\mathcal{L}$的豪斯多夫维数为零。
:::

::: proof
设 $s > 0$。对于 $n$，其中 $ns \geq 4$，使用上一证明中的区间。这些区间覆盖 $\mathcal{L} \cap [0, 1]$，且其直径至多为 $2 \cdot 2^{-n}$，它趋近于 $0$。由 @eq:dliu-tail与 $t = ns - 1$，
$$ \sum_{q=2}^{\infty}(q+1)\bigl(2q^{-n}\bigr)^s \leq \tfrac32 \cdot 2^s\sum_{q=2}^{\infty}q^{1-ns} \leq \tfrac32 \cdot 2^s \cdot 2^{2-ns} \longrightarrow 0 \qquad (n \to \infty) . $$
由@def:haus-measure，得$\mathcal{H}^s(\mathcal{L} \cap [0, 1]) = 0$。这对每个$s > 0$都成立，因此$\mathcal{L} \cap [0, 1]$的维数为$0$。构成$\mathcal{L}$的可数多个平移具有相同的维数，且@prop:haus-countable-stability给出$\dim_H\mathcal{L} = 0$。
:::

所以，由覆盖可知$\mathcal{L}$至多是可数集。它不可数，因为它是余集，而可数集是微集。@exr:dliu-tree给出了一个直接证明。

## 两个刘维尔数的和

在贝尔纲意义下大的集合，与它的每个镜像都相交。由此可得到一个结论：对零维的集合来说，这听起来不可能。

::: theorem thm:dliu-erdos (埃尔德什) {lean="none: not in Mathlib"}
每一个实数都是两个刘维尔数的和。
:::

::: proof
设$x \in \mathbb{R}$。映射$t \mapsto x - t$是$\mathbb{R}$上的同胚。它把稠密开集映成稠密开集，所以把$\mathcal{L}$映成剩余集$x - \mathcal{L}$。剩余集和剩余集的交仍是剩余集，由@cor:baire-category可知它不是空集。取$u \in \mathcal{L} \cap (x - \mathcal{L})$。那么$u$和$v = x - u$是刘维尔数，且$u + v = x$。
:::

数$x$可能是有理数。证明并没有找到一对数。对于小数展开已知的数，我们通常能写出一对。

::: example ex:dliu-third (三分之一作为一个和)
我们将$\frac13 = 0.333\dots$的各位数字分成块。位于$i$位的数字若满足$(2k-1)! \leq i < (2k)!$对于某个$k \geq 1$，则归入$u$；若满足$(2k)! \leq i < (2k+1)!$对于某个$k \geq 1$，则归入$v$。$u$和$v$的其他各位数字均为$0$：
$$ u = 0.30000333333333333333333000\dots, \qquad v = 0.03333000000000000000000333\dots $$
每个位置恰好属于一个区块，所以 $u + v = \frac13$。

要看到$u$是一个刘维尔数，将其在$N = (2k)! - 1$位后截断，令$q = 10^N$。下一个数字$3$位于$(2k+1)!$位，所以
$$ 0 < u - \frac pq < 10^{1 - (2k+1)!} \leq q^{-2k}, \qquad\text{because}\quad (2k+1)! - 1 \geq 2k\bigl((2k)! - 1\bigr) . $$
这里$k$可以任意大。对于$v$，在位置$(2k+1)! - 1$之后截断。下一个数字$3$位于位置$(2k+2)!$，误差小于$q^{-(2k+1)}$。
:::

::: pitfall pit:dliu-generic
“几乎每一个数”和“残差集中的每一个数”是不同的说法。几乎每一个数都不是刘维尔数，但一个残差集中的数却包含刘维尔数。
:::

::: check chk:dliu-set
1. 为何$U_n$的定义将每个区间的中心$p/q$去掉？
2. 证明 $\mathcal{L}$ 不包含任何区间。给出两条理由。
3. 每一个实数是否可以表示为三个刘维尔数的和？每一个实数是否可以表示为两个刘维尔数的差？
:::
