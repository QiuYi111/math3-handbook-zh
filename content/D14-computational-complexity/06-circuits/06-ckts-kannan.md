---
title: 由坍缩得到的下界
---

Karp-Lipton 定理讨论的是一种可能不会发生的情形。但可以用它来证明无条件的定理。首先，我们把这一思想推广到指数时间。

::: theorem thm:ckts-meyer (梅耶) {lean="none: Mathlib has no Boolean circuits and no time classes"}
如果 $\mathrm{EXP} \subseteq \mathrm{P/poly}$，那么 $\mathrm{EXP} = \Sigma_2^p$。
:::

机器的$\mathrm{EXP}$表有指数多个条目。如果一台小电路能计算这些条目，那么我们可以猜出电路，并用一个量词“对所有”测试所有条目。Karp 和 Lipton 在论文中发表了 A. R. Meyer 的这个定理。

::: proof
*表格。* 设$A \in \mathrm{EXP}$。由@prop:tihi-one-tape可知，一台单带 F5 机器$M$至多用$t = 2^{n^k + k}$步判定$A$，其中$k \geq 1$。设$R(i, j)$为它在$x$上的表格条目，其中$0 \leq i \leq t$、 $|j| \leq t$，用$w$位编码。设$F$为从上方三个条目求出一个条目的函数，如@lem:ckts-table的证明中那样。

*所有比特的集合。* 设$B$是所有$\langle x, i \, j \, v \rangle$组成的集合，其中$R(i, j)$的第$v$个比特为$1$。这里$i$、$j + t$和$v$都写成固定位数，位数只依赖于$n$。这些字词的长度为$m$，是$n$的多项式，且只依赖于$n$。一台运行$M$共$i$步的机器能判定$B$，所用时间为$2^{n^{k'} + k'}$（$k'$），所以$B \in \mathrm{EXP}$。由假设，存在多项式$p$，使得门数至多为$p(n)$的电路在长度为$m$时判定$B$。

*公式。* 一个有$m$个输入的电路$C$声称给出了一张表：设$R_C(i, j)$为由$w$个值$C(\langle x, i \, j \, v \rangle)$组成的字。那么$x \in A$当且仅当存在一个电路$C$，门数至多为$p(n)$，使得对所有$i$和$j$：

1. $R_C(0, j)$是输入$x$时第$0$行的正确条目；
2. 若$i \geq 1$，则$R_C(i, j) = F \big( R_C(i - 1, j - 1), R_C(i - 1, j), R_C(i - 1, j + 1) \big)$，其中表格外的条目为空；
3. $R_C(t, j)$的读写头不处于表示“否”的状态，也不在表示“否”的符号上。

若$x \in A$，则$B$的电路能通过所有测试。反之，设$C$通过它们。由 1、2 及对$i$的归纳，可得$R_C = R$。运行在$t$步后已停止，所以第$t$行中读写头位于一个格子里，由 3 可知答案为“是”。对于给定的$C$、$i$和$j$，这些测试只需多项式时间。所以$A \in \Sigma_2^p$。

另一个包含关系无需假设成立：$\Sigma_2^p \subseteq \mathrm{PSPACE} \subseteq \mathrm{EXP}$（@exr:phie-ph-pspace，@thm:spcx-space-time）。
:::

::: corollary cor:ckts-meyer (一个算法给出一个下界) {lean="none: Mathlib has no Boolean circuits and no time classes"}
若$\mathrm{P} = \mathrm{NP}$，则$\mathrm{EXP}$中的某些集合不在$\mathrm{P/poly}$中。
:::

::: proof
如果$\mathrm{P} = \mathrm{NP}$，那么$\mathrm{PH} = \mathrm{P}$（@exr:phie-p-np）。如果还有$\mathrm{EXP} \subseteq \mathrm{P/poly}$，那么$\mathrm{EXP} = \Sigma_2^p = \mathrm{P}$，与@cor:tihi-p-exp矛盾。
:::

所以，一个问题的快速算法表明另一个问题没有小电路。@exr:ckts-exp-hard将这一结论改进为指数规模。

## 一个超越固定多项式的集合

R. Kannan 发现了一个不需要任何假设的定理 [@kannan1982]。

::: theorem thm:ckts-kannan (坎南) {lean="none: Mathlib has no Boolean circuits and no polynomial hierarchy"}
对于每一个$k \geq 1$，都存在一个集合$A \in \Sigma_2^p$，具有以下性质：对任意常数$c$，$A$都不能由至多包含$c \, n^k + c$个门的电路族决定。
:::

若使用足够的量词，我们可以命名给定规模下的第一个函数。如果$\mathrm{SAT}$具有小规模电路，则层级会坍塌，两个量词就足够了。如果它没有，则$\mathrm{SAT}$本身是困难的。

::: proof
*用四个量词的难集合。* 固定$k$。对每个$n$，称一个有$n$个输入、门数至多为$n^{k+1}$的电路为*小电路*，门数至多为$n^{k+1} + n$的电路为*大电路*。所有大电路的编码长度相同，所以可以把它们按字词排序。如果一个小电路不能计算同一个函数，就称这个大电路是*难的*。设$C^*_n$为第一个难的大电路（如果存在）。设$L_k$为所有这样的$x$组成的集合：存在$C^*_{|x|}$，它在$x$处的值为$1$。

由@thm:ckts-shannon，最大规模$S_n$大于$2^n / (2n)$，而对所有足够大的$n$，这又大于$n^{k+1}$。于是在$s = n^{k+1}$时用@thm:ckts-size-hierarchy就得到一个难的大电路。所以对所有足够大的$n$，$L_k$的电路需要多于$n^{k+1}$个门。对每个常数$c$，只要$n > 2c$且$n \geq 1$，这个数就大于$c \, n^k + c$。

我们来数量词。字$x$属于$L_k$当且仅当存在一个大电路$C$，满足$C(x) = 1$并有两个性质。它是难的：对每个小电路$D$，存在$a$，使得$D(a) \neq C(a)$。而且在$C$之前没有难的大电路$C'$：存在小电路$D'$，使得对所有$a'$都有$D'(a') = C'(a')$。合起来：
$$ \exists C \; \forall (D, C') \; \exists (a, D') \; \forall a' \; \bigl[ C(x) = 1 \wedge D(a) \neq C(a) \wedge ( C' \geq C \vee D'(a') = C'(a') ) \bigr] . $$ {#eq:ckts-kannan}
所有词的长度都是关于$n$的多项式，因此$L_k \in \Sigma_4^p$。

*两种情况。* 若$\mathrm{NP} \not\subseteq \mathrm{P/poly}$，取$A = \mathrm{SAT}$。它属于$\mathrm{NP} \subseteq \Sigma_2^p$，由@prop:ckts-closure可知，它根本没有多项式规模的电路族。若$\mathrm{NP} \subseteq \mathrm{P/poly}$，则由@thm:ckts-karp-lipton得$\mathrm{PH} = \Sigma_2^p$。所以$L_k \in \Sigma_4^p = \Sigma_2^p$，我们取$A = L_k$。
:::

证明给出了两个集合，却没有说明哪个成立。它也没有给出一个能超越所有多项式的集合，因为$L_k$随$k$而变化。本书不判定$\mathrm{NEXP}$中是否有集合不在$\mathrm{P/poly}$中。

::: check chk:ckts-kannan
1. 为什么@thm:ckts-meyer证明中条件 1 只需多项式时间，尽管第$0$行有$2t + 1$个条目？
2. 在@eq:ckts-kannan中，电路$D'$可能依赖于$C'$。哪种量词的顺序使这种情况成为可能？
3. 如果$\mathrm{P} = \mathrm{NP}$成立，那么@thm:ckts-kannan的哪一个情形是正确的？
:::
