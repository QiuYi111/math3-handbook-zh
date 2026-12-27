---
title: 单字集与指数时间
---

$\mathrm{NP}$中哪些集合的词很少？极端情形是每个长度至多有一个词的集合。

::: definition def:npcr-tally (单字集与稀疏集) {lean="none: not in Mathlib"}
一个集合$U \subseteq \{0, 1\}^*$是**计数集合**，当且仅当其中每个词的形式为$1^m$。一个集合$S$是**稀疏集合**，当且仅当存在一个多项式$p$，使得对每个$n$，集合$S$中长度不超过$n$的词的数量至多为$p(n)$。
:::

单字集是自然数集合$m$，用$m$个笔画写出。这些数的二进制写法要短得多，约$\log m$位。所以多项式时间的$1^m$对应指数时间的$\operatorname{bin}(m)$。这个观察来自R. V. Book [@book1974]。

::: theorem thm:npcr-tally (NP中的单字集) {lean="none: not in Mathlib"}
$\mathrm{E} = \mathrm{NE}$当且仅当$\mathrm{NP}$中的每个单字集都属于$\mathrm{P}$。
:::

::: proof
*第一方向。* 设$\mathrm{E} = \mathrm{NE}$，并设$U$是$\mathrm{NP}$中的单字集。非确定性机器$N$在时间$q(m)$内判定$U$，其中$q$是多项式（@sec:tihi-ntime）。设$A = \{ \operatorname{bin}(m) : m \geq 1, \ 1^m \in U \}$。判定$A$的非确定性机器会拒绝不是这种数词的词。如果$w = \operatorname{bin}(m)$的长度为$n$，它就写出$1^m$并运行$N$。由于$m < 2^n$，这需要$2^{O(n)}$步。所以$A \in \mathrm{NE} = \mathrm{E}$，从而确定性机器$M$至多用$c \, 2^{cn}$步判定$A$。对于$U$，我们拒绝每个含有$0$的词，空词则查表回答。对$1^m$，当$m \geq 1$时，我们计数求出$\operatorname{bin}(m)$，它有$n \leq 1 + \log m$位，然后运行$M$。这至多需要$c \, 2^{cn} \leq c \, (2m)^c$步，因此$U \in \mathrm{P}$。

*第二方向。* 设$\mathrm{NP}$中的每个单字集都在$\mathrm{P}$中，并设$A \in \mathrm{NE}$。为了不丢掉词开头的零，我们在它前面写一个$1$。对词$x$，设$m(x)$是以$1x$为数词的数。不同的词得到不同的数，并且$2^{|x|} \leq m(x) < 2^{|x| + 1}$。设
$$ U_A = \{ 1^{m(x)} : x \in A \} . $$ {#eq:npcr-tally-set}
非确定性机器在$2^{O(|x|)}$步内判定$A$。对$1^m$，当$m \geq 1$时，我们求出满足$m(x) = m$的$x$，并运行这台机器。所用时间是关于$m$的多项式。所以$U_A$属于$\mathrm{NP}$，由假设它也属于$\mathrm{P}$。现在判定$A$：对$x$，用$2^{O(|x|)}$步写出$1^{m(x)}$，然后运行$U_A$的机器，所需时间是关于$2^{|x| + 1}$的多项式。所以$A \in \mathrm{E}$。
:::

假设$\mathrm{E} \neq \mathrm{NE}$。那么$\mathrm{NP}$中有单字集不属于$\mathrm{P}$。如果$\mathrm{P} = \mathrm{NP}$，那么$\mathrm{E} = \mathrm{NE}$。这是@prop:tihi-padding那一步的加强形式，而且对单字集来说反方向也成立。两个方向都可以相对化：证明只是在更长或更短的词上运行机器。

::: example ex:npcr-tally (用笔画写出的合数)
设$U$为所有满足$m$是合数的词$1^m$组成的集合。在关于$m$的多项式时间内，可以检验所有$d < m$，所以$U \in \mathrm{P}$。于是证明说明，合数的数词集属于$\mathrm{E}$：对一个长$n$位的数词，至多检验$2^n$个因数。根据M. Agrawal、N. Kayal和N. Saxena的定理[@agrawal2004]，这个集合甚至属于$\mathrm{P}$，但单字集无法表明这一点。
:::

$\mathrm{NP}$中不属于$\mathrm{P}$的单字集，既不属于$\mathrm{P}$，也不是NP完全的，因为除非$\mathrm{P} = \mathrm{NP}$（@sec:npcr-sparse），否则没有稀疏集是NP困难的。所以$\mathrm{E} \neq \mathrm{NE}$给出了介于两者之间的具体集合。

::: check chk:npcr-tally
1. 哪个词$x$满足$m(x) = 13$？哪个词$x$满足$m(x) = 1$？
2. 第一方向在哪里用到了$M$是确定性的？
3. 稀疏集的每个子集都是稀疏集吗？稀疏集的补集也是稀疏集吗？
:::
