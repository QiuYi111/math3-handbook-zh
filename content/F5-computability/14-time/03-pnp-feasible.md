---
title: 可判定但不可行
---

没有可计算函数能界定停机运行的时间（@prop:halt-time-bound）。给定输入中的时间界限后，停机问题变得可判定，但只有当界限用一进制表示时才可行。

我们用在$\{ 0, 1 \}$上的字$\langle M \rangle$编码图灵机$M$，该字列出它的各行。对从未到达的状态的行做改动没有影响，所以每台机器都有任意长的编码。在$\{ 0, 1, \# \}$上的字每个符号用两位编码，时间只改变一个常数因子。$\mathrm{bin}(t)$是$t$的二进制表示。

::: definition def:pnp-bounded-halting (有界停机) {lean="none: the definition uses a coding of machines as words, which this library has not stated yet"}
**有界停机问题**是指集合
$$ \mathrm{BH} = \{ \langle M \rangle \# w \# 1^t : M \text{ halts on } w \text{ within } t \text{ steps} \} . $$
$\mathrm{BH}_2$是用$\mathrm{bin}(t)$代替$1^t$后的同一集合。
:::

::: proposition prop:pnp-bounded-halting-decidable (有界停机) {lean="none: the proof needs bounded halting, which this library has not stated yet"}
设$m$为输入的长度。

1. 一台三带的机器在$O(m^2)$步内判定$\mathrm{BH}$，因此$\mathrm{BH} \in \mathrm{P}$。
2. $\mathrm{BH}_2$是可判定的，但$\mathrm{BH}_2 \notin \mathrm{P}$。
:::

::: proof
1. 机器把$w$复制到带$2$，用它充当$M$的带；把$M$的状态记在带$3$上，并在带$1$上的$1^t$中移动指针。模拟$M$的每一步时，它在带$\langle M \rangle$中用$O(m)$步找到对应的行，在带$2$和$3$上执行该行，然后推进指针。如果$M$在指针离开该块之前停机，就回答$1$；否则回答$0$。最多要模拟$t \le m$步。
2. 取代指针的二进制计数器决定 $\mathrm{BH}_2$。假设某台机器 $D$ 在多项式 $q$ 所限定的时间 $q(m)$ 内判定 $\mathrm{BH}_2$。设 $z(u) = u \# u \# 1 0^{|u|}$ 为这样一个问题：判断由 $u$ 编码的机器是否在 $2^{|u|}$ 步内对 $u$ 停机。让 $N$ 在 $u$ 上写出长度为 $3|u| + 3$ 的 $z(u)$，并在其上运行 $D$。如果 $D$ 回答 $1$，$N$ 就永远运行；如果回答 $0$，它就停机，因此它停机时至多需要多项式 $p$ 所限定的 $p(|u|)$ 步。取带 $p(|u|) < 2^{|u|}$ 的 $N$ 的一个编码 $u$。如果 $D$ 在 $z(u)$ 上回答 $1$，那么 $z(u) \in \mathrm{BH}_2$ 且 $N$ 在 $u$ 上停机，但 $N$ 永远运行。如果 $D$ 回答 $0$，那么 $N$ 在 $p(|u|) < 2^{|u|}$ 步内对 $u$ 停机，因此 $z(u) \in \mathrm{BH}_2$。两种情况都不可能。
:::

该证明就是@thm:halt-halting的对角线论证加上一个时钟（@fig:pnp-hierarchy）。哈特曼尼斯和斯泰恩斯借由能记录自身步数的机器，把它变成了 D14 的时间层次定理 [@hartmanis1965]。

::: figure fig:pnp-hierarchy {fig=f5-pnp-hierarchy width=1.0}
证明$\mathrm{BH}_2 \notin \mathrm{P}$所用的机器$N$，画作@fig:halt-diagonal。$D$在$z(u)$上的两个回答，在$N$的编码$u$上都错了。
:::

P 之外的集合不一定显得人为构造。普雷斯伯格算术是可判定的（@thm:pa-presburger-complete），但它的每个判定过程都很慢。

::: theorem thm:pnp-fischer-rabin (菲舍尔和拉宾的结论) {lean="none: the book states this result without a proof"}
存在$c > 0$，使得对每个充分大的$n$，判定$\mathcal{L}_+$（@def:pa-presburger）中句子$\sigma$是否满足$\mathfrak{N}_+ \models \sigma$的每台图灵机，都在某个长度为$n$的句子上需要超过$2^{2^{c n}}$步 [@fischer1974]。
:::

## 猜测

可计算可枚举集要求某个$y$满足一个可判定关系（@thm:cenum-equivalent-forms，形式 4）。NP 要求找一个短的$y$并快速检查。

::: definition def:pnp-np (NP)
$A \subseteq \{ 0, 1 \}^*$的*验证器*是一台机器$V$和一个多项式$p$。它能在多项式时间内判定字集合$x \# y$，并且$x \in A$当且仅当对某个满足$|y| \le p(|x|)$的$y \in \{ 0, 1 \}^*$，$V$在$x \# y$上回答$1$。NP 是有验证器的集合类，coNP 是它们的补集的集合类。若一个多项式时间可计算的函数$f$满足$f(x) \in B$当且仅当$x \in A$，则记$A \le_p B$。若对每个$A \in \mathrm{NP}$都有$A \le_p B$，则集合$B \in \mathrm{NP}$是 *NP-完全的*；coNP-完全集合同样定义。
:::

::: lean def:pnp-np
:::

::: proposition prop:pnp-np-sigma-one (NP 是有界的$\Sigma_1$) {lean="none: the proof is long and is left to a later pass"}
对$A \subseteq \{ 0, 1 \}^*$，这些是等价的。

1. $A \in \mathrm{NP}$.
2. 存在一台单带机$M$和一个多项式$p$，使得$x \in A$当且仅当对某个满足$|y| = p(|x|)$的$y$，$M$在$x \# y$上至多$p(|x|)$步内停机。
:::

::: proof
(1 ⇒ 2) 设$V$和$p_0$是$A$的验证器。将证书$y = b_1 \cdots b_k$编码为词$y'$，它从$1 b_1 \cdots 1 b_k\,0 0$开始，后面有$0$个0，长度至多为一个固定的界$p(|x|) \ge 2 p_0(|x|) + 2$。$M$在$x \# y'$上最多读$p_0(|x|) + 1$对$y'$。如果它们成立某个$y$的编码，它就在$x \# y$上运行$V$，如果$V$回答$1$就停机。否则，或者如果$V$回答$0$，它就永远运行。$M$从不读过$y'$的单元$2 p_0(|x|) + 2$，因此由@thm:pnp-multitape，一个足够大的多项式$p$可界它在一条磁带上的步数。

(2 ⇒ 1) 若$|y| \ne p(|x|)$，$V(x, y)$回答$0$。否则它在$x \# y$上运行$M$，用一个计数器计$p(|x|)$步；若$M$已停机，就回答$1$。
:::

::: check chk:pnp-feasible
1. 为什么$1^t \mapsto \mathrm{bin}(t)$可在多项式时间内计算，而逆映射却不行？
2. 在证明$\mathrm{BH}_2 \notin \mathrm{P}$时，是否使用了任意长的码？
3. 第2部分的证明显示停机问题是不可判定的吗？
:::
