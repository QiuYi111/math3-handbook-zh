---
title: 丘奇定理
---

1928 年，希尔伯特与阿克曼提出：是否存在一种方法，可以判定一阶逻辑的一个句子是否有效？他们称之为数理逻辑的主要问题，即 *Entscheidungsproblem*。F2 以**丘奇定理**（@thm:henk-church）的形式叙述了这种不存在的方法，并把证明留给了本书。该证明把一台机器的运行写成一句话。

## 把运行写成句子

设$M$是一个单向机器，它使用的格子是$0, 1, 2, \dots$，并且在格子$0$处向左移动时让读写头留在原处。由@thm:turm-one-way，每台机器都有一台在相同输入上停机情况相同的单向机器。语言$\mathcal{L}_M$有一个常数$0$和一个一元函数符号$S$。对每个状态$q$和每个纸带符号$a$，它都有二元关系符号$\mathsf{Q}_q$和$\mathsf{C}_a$。在预期结构中，论域是$\mathbb{N}$，且$S$是映射$n \mapsto n + 1$。在该结构中，$\mathsf{Q}_q(t, x)$表示“经过$t$步后，状态是$q$，读写头在格子$x$”，$\mathsf{C}_a(t, x)$表示“经过$t$步后，格子$x$上写着$a$”。数词$\bar{n}$是把$S$对$0$作用$n$次，与 F2 中相同。

对于输入$w = a_0 \cdots a_{n - 1}$，句子$\sigma_w$为$(\alpha \wedge \iota \wedge \rho) \to \eta$，由四个部分组成。

1. $\alpha$指出$S$是单射且永不$0$：
$$ \forall x \, \forall y \, (S(x) = S(y) \to x = y) \wedge \forall x \, \neg (S(x) = 0). $$
2. $\iota$描述初始状态：$\mathsf{Q}_{q_0}(0, 0)$，以及$\mathsf{C}_{a_j}(0, \bar{j})$这些公式（对每个$j < n$）。
$$ \forall y \, (\neg (y = \bar{0}) \wedge \cdots \wedge \neg (y = \overline{n - 1}) \to \mathsf{C}_{\sqcup}(0, y)). $$
3. $\rho$是$M$的每一行所对应的公式的合取。设$F(t, x)$表示除$x$上的格子外，每个格子都保持原来的符号：
$$ F(t, x) = \forall y \, \Bigl( \neg (y = x) \to \bigwedge_{c} \bigl( \mathsf{C}_c(t, y) \to \mathsf{C}_c(S(t), y) \bigr) \Bigr), $$
其中$c$取遍纸带符号。一行$q, a \mapsto b, \mathrm{R}, p$给出
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x) \to \mathsf{Q}_p(S(t), S(x)) \wedge \mathsf{C}_b(S(t), x) \wedge F(t, x) \bigr). $$
一行 $q, a \mapsto b, \mathrm{L}, p$ 给出
$$ \forall t \, \forall x \, \bigl( \mathsf{Q}_q(t, S(x)) \wedge \mathsf{C}_a(t, S(x)) \to \mathsf{Q}_p(S(t), x) \wedge \mathsf{C}_b(S(t), S(x)) \wedge F(t, S(x)) \bigr), $$
以及读写头位于格子$0$并留在原处的第二条公式：
$$ \forall t \, \bigl( \mathsf{Q}_q(t, 0) \wedge \mathsf{C}_a(t, 0) \to \mathsf{Q}_p(S(t), 0) \wedge \mathsf{C}_b(S(t), 0) \wedge F(t, 0) \bigr). $$
4. $\eta$指出机器会在某个时间停止运行：它是$\exists t \, \exists x \, \bigvee (\mathsf{Q}_q(t, x) \wedge \mathsf{C}_a(t, x))$，针对那些$q, a$中$M$没有对应行的配对。

句子$\sigma_w$可由$M$和$w$写出这些部分而得到。@fig:rice-tableau把它所描述的运行画成表格，每个时间占一行。

::: figure fig:rice-tableau {fig=f5-rice-tableau width=1.0}
作为单向机器的两状态忙碌海狸的运行过程，用一个表格表示：第$t$行显示经过$t$步后的格子，状态写在读写头的上方。在预期结构中，当第$t$行第$x$列的格子写着$a$时，$\mathsf{C}_a(t, x)$成立；当读写头在那里且处于状态$q$时，$\mathsf{Q}_q(t, x)$成立。作为单向机器，它在$4$步后停机，不是$6$步，因为它在格子$0$处向左移动时读写头留在原处。箭头表示$\rho$中关于读写头位于格子$0$的公式对从$t = 2$到$t = 3$这一步所作的说明。在第$4$行，状态$H$没有对应的行，所以$\eta$成立。
:::

::: proposition prop:rice-tableau-sentence (机器停机时恰好有效) {lean="none: the proof needs a first order sentence that describes the runs of a machine, and it is long"}
$\sigma_w$成立当且仅当$M$在$w$上的运行会终止。
:::

::: proof
设运行在$T$步后停机。设经过$t$步后的状态、纸带和读写头位置分别为$q_t$、$\tau_t$和$i_t$。设$\mathfrak{A}$是$\mathcal{L}_M$的一个模型，且满足$\alpha$、$\iota$和$\rho$。由$\alpha$，当$m \ne n$时，$\bar{m}$与$\bar{n}$在$\mathfrak{A}$中的值不同（对两者中较小的数作归纳）。我们对$t \le T$作归纳，证明
$$ \mathfrak{A} \models \mathsf{Q}_{q_t}(\bar{t}, \bar{i_t}) \quad \text{and} \quad \mathfrak{A} \models \mathsf{C}_{\tau_t(x)}(\bar{t}, \bar{x}) \text{ for every cell } x. $$
当$t = 0$时这是$\iota$，因为$\bar{x}$的值在$x \ge n$上与$\bar{0}, \dots, \overline{n - 1}$的值都不同。对于从$t$到$t + 1$这一步，取$\rho$中$M$所用的那一行的公式，把$t$取为$\bar{t}$，并取读写头位置对应的数词。由此得到新的状态和读写头位置、读写头处的新符号；再通过$F$和各个数词取不同值，得到其他每个格子上的旧符号。在$t = T$时，二元组$q_T, \tau_T(i_T)$没有对应的行，所以$\eta$成立，其中$\bar{T}$和$\bar{i_T}$。【因此】每个模型都满足$\sigma_w$。

设运行不停机。取预期结构：论域为$\mathbb{N}$，$\mathsf{Q}_q$和$\mathsf{C}_a$直接从运行过程中读出，而运行对所有$t$都持续下去。它满足$\alpha$和$\iota$。它满足$\rho$的每条公式：如果$\mathsf{Q}_q(t, x)$和$\mathsf{C}_a(t, x)$成立，那么经过$t$步后，机器处于状态$q$，在格子$x$上，读着$a$，而$q, a$对应的那一行描述了第$t + 1$步。它不满足$\eta$，因为机器在任何时刻都不会遇到没有对应行的二元组。所以$\sigma_w$在该模型中为假，因而无效。
:::

::: theorem thm:rice-church (丘奇，图灵) {lean="none: the statement uses a numbering of first order sentences, which Mathlib does not have"}
存在一个有限语言$\mathcal{L}$，使得$\mathcal{L}$的有效句子集合不可判定，并且$K$m-归约到它。这证明了@thm:henk-church。
:::

::: proof
设$M$是一台单向机器，它恰在$1^e$时停机，当且仅当$e \in K$成立；它由@thm:rice-pcp和@thm:turm-one-way中的机器$M_K$得到。把句子用数编码后，映射$e \mapsto \sigma_{1^e}$是可计算的；由@prop:rice-tableau-sentence，它把$K$归约到有限语言$\mathcal{L}_M$的有效句子集合。
:::

这个语言只需要二元关系符号、一个一元函数符号和一个常数。丘奇自己在 1936 年的证明用的是 λ 演算，图灵同年的证明则用他的机器。

## 证明及如何寻找证明

丘奇定理并不意味着证明难以检验。由@prop:henk-listable，一个程序可以列出所有有效句子：只要对每个字符串都运行一个检验程序。检验一个给定的证明是可判定的，像 Lean 这样的证明助手正是这样做的。困难的是找到证明。一个搜索$\sigma$的证明的程序，在$\sigma$有效时会停机；但如果它还没停机，就无法知道是$\sigma$无效，还是证明太长。结合@prop:henk-listable，这个定理表明无效的句子无法被列出。第 8 章给出了这两类集合的名称。

::: check chk:rice-church
1. 为什么$\alpha$需要$\neg (S(x) = 0)$？给出一个只有一个元素的结构，使它满足$\alpha$的其余部分。
2. 写出繁忙海狸$A, \sqcup \mapsto 1, \mathrm{R}, B$行的$\rho$公式。
3. 没有$F$，对于一台会停止运行的机器，$\sigma_w$是否仍然有效？对于一台不会停止运行的机器，它是否仍然无效？
:::
