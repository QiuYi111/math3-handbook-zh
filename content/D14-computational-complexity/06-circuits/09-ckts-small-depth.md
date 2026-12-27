---
title: 浅深度电路方面已知的结果
---

本书未证明关于$\mathrm{SAT}$的电路的下界，该下界大于常数乘以$n$。对于更弱的电路，存在强的下界。本节陈述其中两个下界。《电路与证明》卷（D24）证明了这些下界，《布尔函数》卷（D9）提供了来自傅里叶分析的工具。

## 奇偶性需要的深度超过常数。

本节中，$\mathrm{AC}^0$和$\mathrm{NC}^1$也表示不加均匀性条件的类。因此，这些下界对每个电路族都成立。

先考虑输入变量及其否定的合取式之析取。一个不含$x_i$的合取式在$x_i$改变时取值不变，但奇偶性会改变。所以，每一个曾经为真的合取式都包含全部$n$个变量，且只在一种$x$上为真。因此，$n \geq 1$位的奇偶性需要$2^{n-1}$个合取式。增加层数能省很多，但仍不够。

::: theorem thm:ckts-parity (奇偶性不属于AC⁰) {lean="none: stated only; Mathlib has no Boolean circuits"}
设 $d \geq 2$，并允许门 $\neg$ 和门 $\wedge$ 以及门 $\vee$，其节点数量可任意。存在一个常数 $\varepsilon > 0$，使得对所有足够大的 $n$，深度为 $d$ 的计算$n$位奇偶性的电路，其门的数量超过 $2^{\varepsilon n^{1/(d-1)}}$。因此，奇偶性不属于 $\mathrm{AC}^0$。
:::

M. Ajtai，以及 M. Furst、J. Saxe 和 M. Sipser 证明了多项式规模是不可能的 [@ajtai1983; @furstsaxesipser1984]。定理中的界归功于 J. Håstad [@hastad1986]。思路是随机固定大部分输入。这样以高概率，最下面两层会变得非常简单，以至于可以交换$\wedge$和$\vee$，并把两层合并。经过$d - 2$轮之后，电路几乎不剩什么，但剩余输入的奇偶性仍是奇偶性。

由于奇偶性属于$\mathrm{NC}^1$，所以有$\mathrm{AC}^0 \neq \mathrm{NC}^1$。对深度$3$，定理的界是$2^{\varepsilon \sqrt n}$。一份日期为2026年9月23日、2026年12月25日尚未经过同行评审的手稿中，OpenAI 声称存在一个属于$\mathrm{P}$的集合，其界更大 [@openai2026ao]。据称，对该集合的一个“析取的合取之析取”需要超过$2^{c \sqrt n}$个门，对每个常数$c$和所有充分大的$n$都成立。

## 不含否定的电路

若输入从$0$变为$1$时，输出从不会从$1$变为$0$，则称该函数是*单调的*。门只由$\wedge$和$\vee$组成的电路恰好计算单调函数。问题“这个图是否有$k$个顶点的团”关于边是单调的。

::: theorem thm:ckts-clique (拉兹博尔夫) {lean="none: stated only; Mathlib has no Boolean circuits"}
存在一些数$k(n)$和一个常数$c > 0$，具有如下性质：当$n$很大时，若一个仅包含门$\wedge$和$\vee$的电路判断一个具有$n$个顶点的图是否包含一个大小为$k(n)$的团，则该电路的门数超过$n^{c \log n}$。
:::

A. A. Razborov 于1985年证明了这一点 [@razborov1985]。如果对带否定的电路也成立，那么$\mathrm{P} \neq \mathrm{NP}$就会随之成立。但否定是有帮助的。Razborov 的方法还对二分图中的完美匹配给出了大于任何多项式的下界，而这个问题有多项式时间的算法 [@razborov1985a]。所以该定理不能推广到所有电路。

## 全貌

@fig:ckts-classes展示了本章的各类内容：
$$ \mathrm{AC}^0 \subseteq \mathrm{NC}^1 \subseteq \mathrm{L} \subseteq \mathrm{NL} \subseteq \mathrm{AC}^1 \subseteq \mathrm{NC}^2 \subseteq \mathrm{NC} \subseteq \mathrm{P} \subseteq \mathrm{BPP} \subseteq \mathrm{P/poly} . $$ {#eq:ckts-chain}
这里的除最后一类外，其余都是均匀类。第一个包含关系由@thm:ckts-parity严格成立。最后一个包含关系由于$\mathrm{P/poly}$中的不可判定集（@prop:ckts-tally）而严格成立。本书并未对$\mathrm{NC}^1$到$\mathrm{BPP}$之间的任一包含关系是否严格作出判断。

::: figure fig:ckts-classes {fig=d14-ckts-classes width=0.95}
链 @eq:ckts-chain。两个符号 $\neq$ 表示的包含关系由 @thm:ckts-parity 和 @prop:ckts-tally 严格成立。
:::

::: check chk:ckts-small-depth
1. 给出一个计算$3$位奇偶性、深度为$2$的电路，输入的否定可以免费使用。它有多少个合取？
2. 证明一个仅包含$\wedge$和$\vee$的电路计算的是单调函数。
3. 如果$\mathrm{CVP} \notin \mathrm{NC}$，@eq:ckts-chain中的哪个包含关系会是严格的？
:::
