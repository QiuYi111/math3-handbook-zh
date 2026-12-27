---
title: 本章小结
---

- Kuratowski 对是$(a, b) = \{\{a\}, \{a, b\}\}$（@def:zrel-kuratowski-pair）。它满足$(a, b) = (c, d)$当且仅当$a = c$且$b = d$（@thm:zrel-pair）。坐标可由集合还原：$\bigcap p = \{a\}$，以及$\bigcup p = \{a, b\}$。
- 乘积$A \times B$是一个集合，由分离公理从$\mathcal{P}(\mathcal{P}(A \cup B))$中截出（@prop:zrel-product-set，@def:zrel-product）。关系是若干有序对构成的集合。它的定义域和值域都在$\bigcup \bigcup R$中，其逆关系、复合、限制和像也都是集合。
- 一个函数是这样的关系：定义域中的每个元素恰好有一个值（@def:zrel-function）。从$A$到$B$的函数构成集合$B^A \subseteq \mathcal{P}(A \times B)$（@prop:zrel-functions-set）。族、它们的并集与积都是集合。
- 后继是$S(x) = x \cup \{x\}$（@def:zrel-successor），当集合的元素都是它自身的子集时，该集合是传递的（@def:zrel-transitive）。冯·诺伊曼自然数是$0 = \emptyset$、$1 = \{0\}$、$2 = \{0, 1\}$，而$\omega$是最小的归纳集（@def:zrel-omega）。每个自然数和$\omega$都是传递的（@prop:zrel-nat-transitive）。
- 对$\omega$的归纳法由$\omega$的定义推出（@thm:zrel-omega-induction）。$(\omega, 0, s)$是一个皮亚诺系统（@thm:zrel-omega-peano），且递归定理在 ZF 中成立（@thm:zrel-recursion）；当函数值不落在某个给定集合内时，该定理要用到替换公理。
- $\omega$上的加法和乘法由递归定义，F1 的规则成立。序关系就是成员关系：$m < n$当且仅当$m \in n$，此时$m \subsetneq n$（@prop:zrel-order-membership）。每个非空的自然数集合都有最小元（@prop:zrel-omega-well-ordered）。
- $\mathbb{Z}$和$\mathbb{Q}$是数对集合的商集，而$\mathbb{R}$是$\mathcal{P}(\mathbb{Q})$中的割集。每个数系都是ZF公理体系中的一个集合，且每个数系都包含前一个数系的副本。
- @alg:zrel-pair和@alg:zrel-nat计算数对与自然数的阿克曼码。$S(n)$的码是$c(n) + 2^{c(n)}$。
- 在 Mathlib 中，`ZFSet.pair`是库拉托夫斯基对，`ZFSet.prod`和`ZFSet.funs`分别是$A \times B$和$B^A$，`Ordinal.toZFSet`将每个自然数映射到其冯·诺伊曼集合。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $(a, b)$ | 兰兰对 $\{\{a\}, \{a, b\}\}$ | @sec:zrel-pairs |
| $A \times B$ | 配对集合 $(a, b)$ 与 $a \in A$ 和 $b \in B$ | @sec:zrel-relations |
| $\operatorname{dom} R$ | 关系$R$的定义域 | @sec:zrel-relations |
| $\operatorname{ran} R$ | 关系 $R$ 的值域 | @sec:zrel-relations |
| $R^{-1}$ | 关系 $R$ 的反关系 | @sec:zrel-relations |
| $S \circ R$ | 关系 $R$ 与 $S$ 的合成 | @sec:zrel-relations |
| $R \restriction C$ | $R$在集合$C$上的限制 | @sec:zrel-relations |
| $R[C]$ | 集合 $C$ 在 $R$ 作用下的像 | @sec:zrel-relations |
| $A/E$ | 等价关系$E$在$A$上的等价类集合 | @sec:zrel-relations |
| $B^A$ | 从$A$到$B$的函数集合 | @sec:zrel-functions |
| $\prod_{i \in I} A_i$ | 家族 $(A_i)_{i \in I}$ 的乘积 | @sec:zrel-functions |
| $S(x)$ | 后继 $x \cup \{x\}$ | @sec:zrel-von-neumann |
| $\omega$ | 最小归纳集，ZF 中的自然数集合 | @sec:zrel-von-neumann |
| $s$ | 后继函数 $n \mapsto S(n)$ 在 $\omega$ | @sec:zrel-recursion |
