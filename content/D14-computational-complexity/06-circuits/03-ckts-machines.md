---
title: 从机器到电路
---

## 多带机器

@lem:ckts-table用$O(t^2)$个门实现$t$步的转换，尽管一步中只有读写头下方的单元格会改变。@sec:npcr-short中的时间表避免了复制其他所有单元格。

::: theorem thm:ckts-from-machines (机器产生的电路) {lean="none: Mathlib has neither machines with several tapes nor Boolean circuits"}
设$T(n) \geq n + 1$，且设$A \in \mathrm{DTIME}(T)$。则$A$可由一个有$O(T(n) \log T(n))$个门的电路族决定。
:::

这里$\log m$表示至少$1$，如@def:tihi-dtime中所定义。

::: proof
在时间$c \, T$内决定$A$的机器是一个非确定机器，其中$\delta_0 = \delta_1$。设$Z$是由@lem:npcr-timetable给出的那台机器。固定$n$，并令$L$为$Z$在前$c \, T(n)$轮中的步数。则$L = O(T(n) \log T(n))$，并且在$L$步之后，$Z$的状态保存着答案。对于$s = 1, \dots, L + 1$，令$K_s$为$Z$在第$s$步之前的快照，用$w$位编码：它包括状态和读写头下方的符号。

第$s$步之前读写头的位置只取决于$n$和$s$。对于$i = 1, 2$，令$p_i(s) < s$是在$s$之前最后一个使第$i$个读写工作头位于同一单元格的步。则$K_s$是一个至多由$3w + 1$位决定的函数：

1. 状态是$K_{s-1}$的函数；
2. 工作符号$i$是$Z$在第$p_i(s)$步写下的东西，所以它是$K_{p_i(s)}$的函数；如果没有这样的步，它就是空白；
3. 输入符号是带有固定 $j$ 的字母 $x_j$，或为空白。

快照$K_1$是$x_1$的函数，或在$n = 0$中为常量。因此存在一个常量$b$，使得至多$b$个门从先前的快照和输入计算出$K_s$。至多$b$个额外的门读取$K_{L+1}$中的答案。该电路至多有$b (L + 2)$个门。
:::

定理不要求$T$是可构造的，因为电路只需存在即可。写出电路的机器必须知道$T(n)$。

::: example ex:ckts-snapshots (一台三步的机器)
一台机器接受长度为$3$的字$x$，当且仅当$x_2 = 1$且$x_1 = x_3$成立。在第$1$步，它在工作带上写下$x_1$，并把工作头向右移动。在第$2$步，它把$x_2$保存在状态中，并把工作头移回。在第$3$步，它看到$x_3$和保存的$x_1$，然后作出判定。

所以，$K_3$需要来自$K_2$的状态和来自$K_1$的工作符号（因为$p(3) = 1$），以及字母$x_3$（@fig:ckts-snapshots）。快照里有许多这里用不到的信息，整个电路缩减为两个门：$x_2 \wedge (x_1 \leftrightarrow x_3)$。
:::

::: figure fig:ckts-snapshots {fig=d14-ckts-snapshots width=0.85}
@ex:ckts-snapshots中机器的电路。每个快照都由前一个快照、工作头位于同一单元格的最近快照，以及输入的一个字母计算得出。
:::

::: corollary cor:ckts-lower-bound (电路的下界能分离复杂度类) {lean="none: Mathlib has no Boolean circuits"}
$\mathrm{P} \subseteq \mathrm{P/poly}$。如果$\mathrm{NP}$中有某个集合不属于$\mathrm{P/poly}$，那么$\mathrm{P} \neq \mathrm{NP}$。
:::

由@prop:ckts-closure，我们可以对这个集合取$\mathrm{SAT}$。对每个$n$，函数“长度为$n$的公式$x$是否可满足”都是一个有限对象，不需要机器和时间。这就是人们寻找电路下界的一个原因。

## 电路值问题

::: definition def:ckts-cvp (电路值问题是 P-完全的) {lean="none: Mathlib has no Boolean circuits and no space classes"}
**电路值问题** $\mathrm{CVP}$是所有满足 $\langle C, x \rangle$的集合，使得 $C$是具有 $|x|$个输入和一个输出的电路的编码，且 $C(x) = 1$。一个集合 $B$是 **P完全集**，如果 $B \in \mathrm{P}$且 $A \leq_{\ell} B$对每个 $A \in \mathrm{P}$成立。
:::

这种归约可以在对数空间中进行（@def:spcx-log-reduction），因为根据$\leq_p$，在$\mathrm{P}$中，除$\emptyset$和$\{0, 1\}^*$以外的每个集合都会是完备的。

::: theorem thm:ckts-cvp (电路值问题属于P-完全问题。) {lean="none: Mathlib has no Boolean circuits and no space classes"}
$\mathrm{CVP}$是P-完全的。所以$\mathrm{CVP} \in \mathrm{L}$当且仅当$\mathrm{P} = \mathrm{L}$，并且$\mathrm{CVP} \in \mathrm{NL}$当且仅当$\mathrm{P} = \mathrm{NL}$。
:::

::: proof
一台机器逐个门评估电路，并在多项式时间内完成，所以 $\mathrm{CVP} \in \mathrm{P}$。设 $A \in \mathrm{P}$。一个具有单带的 F5 机器决定 $A$，最多在 $t = n^k + k$ 步内处理长度为 $n$ 的字。归约将 $x$ 映射到 $\langle C_{n,t}, x \rangle$，使用 @lem:ckts-table 的电路。代码在空间 $O(\log (n + t)) = O(\log n)$ 中计算，其中计数器至 $n$ 和 $t$ 分别代替了字 $1^n$ 和 $1^t$。然后机器复制 $x$。最后的结论来自 @prop:spcx-log-composition，因为 $\mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{P}$。
:::

证明特意使用了更大的电路。时间表中给出的小电路的一个门在$\log T$的多项式时间内。这并不能将空间限制在$O(\log T)$之内。在表格中，一个门的编号是其行和列的简单表达式。

## 用一个发电机代替硬币

一台装有硬币的机器有一个词$x$和一个随机词$r$。我们希望将$r$替换为$G(u)$，其中*种子*$u$非常短，以至于我们可以尝试所有可能的种子。机器必须无法察觉这种差异。对于固定的$x$，映射$r \mapsto M(x, r)$是一个电路，并且它依赖于$x$作为建议。因此，我们要求没有任何小规模电路能够察觉这种差异。

::: proposition prop:ckts-generator (一台发电机移除硬币) {lean="none: Mathlib has neither circuits nor machines with coins"}
设$c, n_0 \geq 1$为整数，对每个$n \geq 1$，设$G_n \colon \{0, 1\}^{s(n)} \to \{0, 1\}^n$为一个函数。假设：

1. $s(n) \leq c \log n + c$，并且机器从$1^n$计算出$1^{s(n)}$，从$1^n$和$u$计算出$G_n(u)$，所用时间关于$n$是多项式级的；
2. 对每一个$n \geq n_0$，以及每个具有$n$个输入且至多包含$n$个门的电路$C$
$$ \Bigl| \Pr_{u} \bigl[ C(G_n(u)) = 1 \bigr] - \Pr_{r} \bigl[ C(r) = 1 \bigr] \Bigr| \leq \frac{1}{10} , $$ {#eq:ckts-generator}
其中$u$在$\{0, 1\}^{s(n)}$中一致，$r$在$\{0, 1\}^n$中一致。

然后 $\mathrm{BPP} = \mathrm{P}$。
:::

::: proof
设$A \in \mathrm{BPP}$，使用机器$M$，它使用$p(n)$枚硬币（@def:bppr-machine，@def:bppr-classes）。所有满足$|r| = p(|x|)$且被$M(x, r)$接受的$\langle x, r \rangle$组成的集合属于$\mathrm{P}$。因此根据@lem:ckts-table，存在多项式$q$，使得一个至多$q(n)$个门的电路能从$x$和$r$计算出答案$M(x, r)$，其中$|x| = n$。固定$x$，也就是把$x$的输入替换成常数。这样就得到一个至多$q(n)$个门的电路，输入为$r$。

设$m = \max(q(n), p(n), n_0, 1)$。我们把这个电路看作具有$m$个输入的电路，它忽略除前$p(n)$个输入以外的所有输入。它至多有$m$个门，所以@eq:ckts-generator对它成立，其中用$m$代替$n$。确定型机器逐一尝试所有种子$u \in \{0, 1\}^{s(m)}$。对每个种子，它运行$M(x, r)$，其中$r$由$G_m(u)$的前$p(n)$个字母组成。如果超过一半的运行接受，它就接受。

若$x \in A$，则至少$\frac23$个所有$r$会导致接受，因此至少$\frac23 - \frac1{10} = \frac{17}{30} > \frac12$粒种子会接受。若$x \notin A$，这些至多为$\frac13 + \frac1{10} = \frac{13}{30} < \frac12$粒种子。种子的数量关于$m$是多项式，且$m$关于$n$是多项式。所以$A \in \mathrm{P}$。
:::

上述条件中的电路可以只有$n$个门。这已经够了，因为我们可以使用比$M$所需更长的字。

这样的生成器从哪里来？N. 尼桑和A. 维格德森发现，一个困难函数就够了。取$n$个种子字母的子集，使得任意两个子集只有少数几个字母相同。第$i$个字母是$G_n(u)$中的字母，它就是困难函数在$u$中第$i$个子集的字母上的值。这就是**尼桑-维格德森生成器**。我们不加证明地陈述这个定理[@nisanwigderson1994]。

::: theorem thm:ckts-nisan-wigderson (尼桑与威格德森) {lean="none: stated only; Mathlib has no Boolean circuits"}
设$A \in \mathrm{E}$和$\varepsilon > 0$。假设对于所有足够大的$n$，每个具有$n$个输入和至多$2^{\varepsilon n}$个门的电路，对“$x \in A$”问题最多在$\bigl( \frac12 + 2^{-\varepsilon n} \bigr) 2^n$个长度为$n$的词$x$上给出正确答案。那么存在一个具有@prop:ckts-generator性质的生成器。所以$\mathrm{BPP} = \mathrm{P}$。
:::

此处函数对大多数输入而言是困难的。Impagliazzo 和 Wigderson 用一个关于最坏输入的条件替代了这一点 [@impagliazzowigderson1997]。

::: theorem thm:ckts-impagliazzo-wigderson (因帕利亚佐和维格德森) {lean="none: stated only; Mathlib has no Boolean circuits"}
设$A \in \mathrm{E}$和$\varepsilon > 0$。假设对于所有足够大的$n$，每个决定$A$的长度为$n$的词的电路，其门数超过$2^{\varepsilon n}$。则$\mathrm{BPP} = \mathrm{P}$。
:::

“对所有足够大的$n$”这一点很重要。如果条件仅对无穷多个$n$成立，那么我们只知道生成器在无穷多个长度上是良好的，而@prop:ckts-generator无法用于其他情况。本书证明了对$\mathrm{E}$中的任意集合该条件都成立。下一节仅说明大多数函数需要如此多的门。

::: check chk:ckts-machines
1. 在@ex:ckts-snapshots中，$K_1$、$K_2$和$K_3$分别依赖哪些字母？
2. 为什么把$\frac{1}{10}$换成$\frac16$之后，@prop:ckts-generator的证明就失效了？如果先把$M$的误差变小，哪些常数可行？
3. 一个生成器对$2$的幂有$s(n) = 3 \log n$。对$m = 1024$，@prop:ckts-generator中的机器要运行多少次？
:::
