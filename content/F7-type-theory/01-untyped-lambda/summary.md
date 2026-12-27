---
title: 本章小结
---

- 兰兰的$\lambda x.M$是取值为$M$的函数，在$x$处，而$F A$将$F$应用于$A$（@sec:ulc-rules）。一个多变量函数是一个一元函数，其值是函数。纯演算仅包含变量、应用和$\lambda$，其唯一的计算规则β将参数代入绑定变量。
- 纯λ项是由变量通过应用和抽象构造出的树（@def:ulc-term，@fig:ulc-tree）。$\operatorname{FV}(M)$是$M$的自由变量集合（@def:ulc-free-variables）。仅在绑定变量名称上不同的项称为α等价，并被视为相等（@def:ulc-alpha，@prop:ulc-alpha）。
- 代入$M[x := N]$把$x$的自由出现替换为$N$，并重命名$\lambda$，以免捕获$N$中的自由变量（@def:ulc-substitution，@fig:ulc-capture）。当$x \notin \operatorname{FV}(L)$（@thm:ulc-substitution-lemma）时，两个代入可以按代入引理交换顺序。
- 以德布鲁因索引表示时，一个绑定变量是它与绑定者之间的$\lambda$节点数量（@def:ulc-de-bruijn，@fig:ulc-de-bruijn）。索引的移位和代换无需重命名（@def:ulc-shift，@alg:ulc-subst，@prop:ulc-shift）。两个项在α等价当且仅当它们的翻译结果相等，且代换与翻译可交换（@alg:ulc-parse，@thm:ulc-de-bruijn）。Lean内核以这种方式存储绑定变量。
- β-归约在项中任意位置把$(\lambda x.M) N$归结为$M[x := N]$，η-归约在$x \notin \operatorname{FV}(M)$（@def:ulc-beta-eta）时把$\lambda x.M x$归结为$M$。如果一个项有正规形，就称它弱正规化；如果它没有无限归约，就称它强正规化（@def:ulc-normalizing）。$\Omega$没有正规形，而$(\lambda x.y)\,\Omega$既有正规形又有无限归约（@prop:ulc-omega，@fig:ulc-omega）。
- 一个关系的序列步具有菱形性质时，称它是合流的（@def:ulc-confluent）。β-步即使允许零步，也不具有菱形性质（@prop:ulc-diamond-fails，@fig:ulc-diamond）。并行归约具有这一性质（@def:ulc-parallel，@lem:ulc-parallel），因为$M$的每个并行归约结果都能通过一步并行归约到达完全展开$M^*$（@def:ulc-development，@thm:ulc-triangle，@fig:ulc-development，@fig:ulc-triangle）。利用铺砖引理（@lem:ulc-tiling），就证明了丘奇-罗瑟定理（@thm:ulc-church-rosser）。所以一个项至多有一个正规形，该演算是一致的（@prop:ulc-unique-normal-form）。η 也是合流的（@prop:ulc-eta-confluent）。
- 正常序约化最左边的可归约项，应用序约化最左边的最内层可归约项（@alg:ulc-reduce，@fig:ulc-strategies）。只要有正规形，正常序就能到达它（@thm:ulc-normalization）；而应用序在函数丢弃参数时可能永不终止。Lean 的`whnf`停在弱头正规形，`#reduce`则继续归约到正规形。
- 无类型演算借助丘奇数与不动点组合子$Y$，能计算所有可计算函数。所以有些项没有正规形，建立在该演算之上的逻辑（如丘奇 1932 年的系统）是不一致的（参见本章末尾的链接部分）。从第 2 章起，类型就是解决办法。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{FV}(M)$ | λ项的自由变量集合 | @sec:ulc-terms |
| $M[x := N]$ | $M$项中$N$代入$x$的自由出现处，通过重命名绑定变量以避免捕获 | @sec:ulc-substitution |
| $\ulcorner M \urcorner$ | 名词项到德布鲁因索引的翻译 | @sec:ulc-de-bruijn |
| $\mathrm{shift}^d_c(M)$ | 将$d$加到$M$中每个索引上，且该索引至少为$c$的项 | @sec:ulc-de-bruijn |
| $M \to_\beta N$ | 一次 β-归约 | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\beta N$ | 零步或更多步的β归约 | @sec:ulc-beta-eta |
| $M \to_\eta N$ | 一次 η-约简 | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\eta N$ | 零步或更多步的 η-归约 | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_{\beta\eta} N$ | 零步或更多步的βη归约 | @sec:ulc-beta-eta |
| $\mathrm{SN}$ | 强归约项的集合 | @sec:ulc-beta-eta |
| $\nu(M)$ | 强正则化项的最长归约长度 | @sec:ulc-beta-eta |
| $M \Rightarrow N$ | 并行归约，一次同时收缩任意一组红项 | @sec:ulc-confluence |
| $M^*$ | $M$的完全展开，包含$M$中每一个红化项的收缩 | @sec:ulc-confluence |
