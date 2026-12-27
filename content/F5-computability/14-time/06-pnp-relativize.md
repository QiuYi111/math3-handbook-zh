---
title: 对角化无法做到的事
---

对角线论证把可判定集与 c.e. 集分开，把 P 与$\mathrm{BH}_2$分开，但它无法把 P 与 NP 分开。

一个*预言机*是配备第二磁带（即查询磁带）以及三个额外状态 $q_?$、$q_{\mathrm{yes}}$ 和 $q_{\mathrm{no}}$ 的图灵机。一次运行带有一个预言 $A \subseteq \{ 0, 1 \}^*$。从 $q_?$ 出发，如果查询磁带上的字符串属于 $A$，机器一步进入 $q_{\mathrm{yes}}$，否则进入 $q_{\mathrm{no}}$。这是将 $\mathrm{ask}$ 替换为查询磁带的 @def:ahier-oracle 的预言机。$\mathrm{P}^A$ 和 $\mathrm{NP}^A$ 是拥有预言 $A$ 的预言机上的 P 和 NP。

::: theorem thm:pnp-baker-gill-solovay (巴克尔、吉尔和索洛维提出) {lean="none: the book states this result without a proof"}
存在集合$A$和$B$，使得$\mathrm{P}^A = \mathrm{NP}^A$且$\mathrm{P}^B \ne \mathrm{NP}^B$[@baker1975]。
:::

我们简述这些预言机（@fig:pnp-oracles）。对于$A$，取$\mathrm{BH}_2$。一台判定某个集合的机器，可以用停机来代替回答$1$，用死循环来代替回答$0$。由于$\mathrm{bin}(2^{n^k})$有$n^k + 1$位，一次查询就能决定一条$2^{n^k}$步的运行，因此$\mathrm{P}^A$包含所有能在时间$2^{n^k}$内判定的集合。带有预言$A$的验证器至多进行多项式次查询，每次查询的回答耗时指数级，穷举所有证书也耗时指数级。所以$\mathrm{NP}^A \subseteq \mathrm{P}^A$。

对于$B$，设$L_B = \{ 1^n : B \text{ has a word of length } n \}$，它属于$\mathrm{NP}^B$，只需一次查询。$B$是分阶段构造的，针对带时钟$n^i$的预言机$M_i$。在第$i$阶段，选取$n$，它大于此前查询过的所有词，且满足$n^i < 2^n$，然后在$1^n$上运行$M_i$。如果它回答$1$，那么$B$中不放入任何长度为$n$的词。如果它回答$0$，则放入一个长度为$n$、它未曾查询过的词。无论哪种情况，$M_i$在$1^n$上都出错，所以$L_B \notin \mathrm{P}^B$（@exr:pnp-baker1975）。

::: figure fig:pnp-oracles {fig=f5-pnp-oracles width=1.0}
一台机器搭配@thm:pnp-baker-gill-solovay的两个预言机。用$A = \mathrm{BH}_2$时，一次查询就能决定一条指数级运行，且$\mathrm{P}^A = \mathrm{NP}^A$。用$B$时，$1^n \in L_B$的见证藏在$2^n$个词之中，且$\mathrm{P}^B \ne \mathrm{NP}^B$。
:::

一个证明若在其中每台机器都获得相同oracle的情况下仍然正确，则称该证明是相对化的。模拟和对角化是相对化的，因为通用机将查询原封不动地传递出去。$\mathrm{P} \ne \mathrm{NP}$的一个相对化证明将证明$\mathrm{P}^A \ne \mathrm{NP}^A$，而$\mathrm{P} = \mathrm{NP}$的一个相对化证明将证明$\mathrm{P}^B = \mathrm{NP}^B$。因此，模拟和对角化无法解决P与NP的问题。

::: check chk:pnp-relativize
1. 为什么$\mathrm{P}^{\mathrm{BH}_2}$包含$\mathrm{BH}_2$，而 P 不包含？
2. 在构建$B$时，为何$n$必须大于之前各阶段查询到的每一个词？
:::
