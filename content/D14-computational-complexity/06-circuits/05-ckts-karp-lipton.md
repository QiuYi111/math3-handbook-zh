---
title: 硬币与坍缩
---

建议只依赖于输入的长度。本节从两种意义使用这类词：一次指硬币的抛掷结果，一次指量词的回答。

## 所有输入都适用的好硬币

::: theorem thm:ckts-adleman (阿德莱曼) {lean="none: Mathlib has neither circuits nor machines with coins"}
$\mathrm{BPP} \subseteq \mathrm{P/poly}$.
:::

这就是**阿德莱曼定理**[@adleman1978]。如果误差小于$2^{-n}$，那么一个硬币序列的结果对所有长度为$n$的$2^n$个输入都适用。这个序列就是建议。

::: proof
设$A \in \mathrm{BPP}$。其机器的误差对所有$n \geq 2$至多为$\frac13 \leq \frac12 - n^{-3}$。由@thm:bppr-amplification取$c = 3$和$d = 1$可知，存在一台运行时间为多项式的机器$M$，它在每个长度为$n \geq 2$的单词上出错的概率小于$2^{-n}$。它使用$p(n)$次硬币抛掷。

固定$n \geq 2$，并随机选取$r \in \{0, 1\}^{p(n)}$。由并集界可知，$M(x, r)$在至少一个长度为$n$的$x$上出错的概率小于$2^n \cdot 2^{-n} = 1$。所以存在一个串$r_n$，使得对所有长度为$n$的$x$，$M(x, r_n)$都成立。取$r_n$作为建议。所有使$M(x, r)$接受的$\langle x, r \rangle$组成的集合属于$\mathrm{P}$。对长度小于$2$的两个串，该机器查一张表。所以由@thm:ckts-advice可得$A \in \mathrm{P/poly}$。
:::

这个证明没有给出快速找到合适硬币结果的途径。像@prop:ckts-generator中那样的生成器能做到更多。

## SAT 的小回路

Advice 也能帮助$\mathrm{SAT}$吗？R. M. Karp 和 R. J. Lipton 证明了，如果能，那么层次结构会终止于@karplipton1980。这就是 **Karp-Lipton 定理**。

::: theorem thm:ckts-karp-lipton (卡普与利普顿) {lean="none: Mathlib has no Boolean circuits and no polynomial hierarchy"}
如果 $\mathrm{NP} \subseteq \mathrm{P/poly}$，那么 $\mathrm{PH} = \Sigma_2^p$。
:::

$\Pi_2^p$中的一个集合表示：对每个$y$，都存在一个$z$。小回路可以逐个字母地由$y$找出$z$。因此，我们先猜测回路，然后在回路找到的$z$是好的（@fig:ckts-karp-lipton）时，再要求给出所有$y$。错误的回路不会造成危害，因为我们直接检验的是$z$本身。

::: figure fig:ckts-karp-lipton {fig=d14-ckts-karp-lipton width=0.85}
图中，单词$z$在$y$之后才被猜出。而在其下方，回路$C$在$y$之前就被猜出，并由$x$和$y$计算出$z$。
:::

::: proof
设$\mathrm{NP} \subseteq \mathrm{P/poly}$和$A \in \Pi_2^p$。则存在多项式$q$和集合$D \in \mathrm{P}$，使得当$q = q(|x|)$时，
$$ x \in A \iff \forall y \in \{0, 1\}^q \; \exists z \in \{0, 1\}^q \; \langle x, yz \rangle \in D . $$
*单一长度的问题。* 对于满足$|u| = i \leq q$的词$u$，我们问$u$是否是一个好词$z$的开头。设$B$为所有这类词的集合。
$$ \langle x, \; y \, u \, 1 \, 0^{q - i} \rangle \qquad \text{such that } \langle x, yz \rangle \in D \text{ for some } z \in \{0, 1\}^q \text{ that begins with } u . $$
于是$B \in \mathrm{NP}$。对于固定的$n = |x|$，无论$i$是什么，所有这些词的长度都是$m = 2n + 2q + 3$。因此存在多项式$p$，使得对于长度$m$，一个具有$m$个输入、至多$p(n)$个门的回路可以判定$B$。

*搜索。* 取任意一个具有$m$个输入、至多$p(n)$个门的回路$C$。从空字$u$开始。对$i = 1, \dots, q$，给$u$添加一个字母：若$C(\langle x, y \, u 1 \, 1 \, 0^{q - i} \rangle) = 1$成立，就添加字母$1$，否则添加字母$0$。设最后得到的长度为$q$的字为$z_C(x, y)$。它由$C$、$x$和$y$在多项式时间内计算得到。

*断言。* 有
$$ x \in A \iff \exists C \; \forall y \; \; \langle x, \, y \, z_C(x, y) \rangle \in D , $$ {#eq:ckts-karp-lipton}
其中$C$取遍有$m$个输入、至多$p(n)$个门的电路。如果右边成立，那么对每个$y$，字$z_C(x, y)$都是好的$z$，因此$x \in A$。反过来，设$x \in A$，并设$C$判定长度为$m$的$B$。固定$y$。有一个好的$z$，空字是它的开头。如果$u$是好的$z$的开头，那么再多加一个字母得到的字也是。如果$C$回答是，它就是$u1$。如果$C$回答否，那么所有以$u$开头的好字都以$u0$开头。所以$z_C(x, y)$是好的。

*层次。* 这些回路的编码长度相同，且该长度可由$n$在多项式时间内算出。所以根据@prop:phie-rules的第 1 部分，@eq:ckts-karp-lipton具有@def:phie-hierarchy中$\exists \forall$的形式。这表明$\Pi_2^p \subseteq \Sigma_2^p$，而由@thm:phie-collapse可得$\mathrm{PH} = \Sigma_2^p$。
:::

也可以就$\mathrm{SAT}$询问回路，并逐个固定变量。这样公式会变短，但每种长度都需要一个回路。集合$B$避免了这一点。

::: example ex:ckts-karp-lipton (一个输入，四对字母)
设$x$为公式的编码，并设：若$y_1 y_2 z_1 z_2$满足它，则$\langle x, yz \rangle \in D$。对于
$$ (y_1 \vee z_1) \wedge (\neg y_1 \vee \neg z_1 \vee z_2) \wedge (y_2 \vee \neg z_2) $$
一个正确的回路$C$为$y = 00, 01, 10, 11$找出$z = 10, 11, 00, 11$。对于$y = 10$，它对$u = 1$回答“否”，因为$z_1 = 1$强制$z_2 = 1$，而最后一个子句禁止这种情况。所以所有$y$都通过，并且$x \in A$。

总是回答“是”的回路对所有$y$都给出$z = 11$。当$y = 00$时，最后子句为假。因此，这个回路不能作为$x \in A$的证明。
:::

所以，如果层次结构不在第$2$层终止，那么$\mathrm{SAT}$没有多项式规模的回路。结合@thm:ckts-adleman，由$\mathrm{NP} \subseteq \mathrm{BPP}$也能得到$\mathrm{PH} = \Sigma_2^p$。

::: check chk:ckts-karp-lipton
1. 为什么每个$x$的误差为$\frac13$还不足以在@thm:ckts-adleman的证明中使用并界？
2. 在@ex:ckts-karp-lipton中，搜索针对$y = 01$询问了哪些问题？正确的回路如何作答？
3. 在@thm:ckts-karp-lipton的证明中，如果猜测$C$并相信它对“$z$是否存在”的回答，而不做$D$中的检验，会出什么问题？
:::
