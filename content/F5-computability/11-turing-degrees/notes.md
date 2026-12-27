---
title: 补充阅读
---

## 历史

Post 在 1944 年的演讲中问：是否存在一个位于$K$之下的不可判定可枚举集？他在这一探索中引入了创造性集、简单集和超简单集[@post1944]。Kleene 和 Post 在 1954 年把图灵度定义为一个结构，并通过有限扩张构造了位于$\mathbf{0}'$之下的不可比较的度[@kleenepost1954]。Myhill 在 1955 年证明：创造性集是$1$-完全的，且$1$-等价的集合可计算同构[@myhill1955]。Muchnik 在 1956 年、Friedberg 在 1957 年各自独立地用优先方法回答了 Post 的问题[@muchnik1956；@friedberg1957]。Sacks 在 1963 年证明了分裂定理，在 1964 年证明了密度定理[@sacks1963；@sacks1964]。Lachlan 和 Yates 在 1966 年各自独立地发现了极小对[@lachlan1966；@yates1966]。

## 后续章节

第12章讨论不可压缩字符串，它们的集合是余可枚举的，但不可判定。第13章表明：对某个多项式$p$，每个可枚举集都是使$p(a, x_1, \dots, x_k) = 0$在自然数中有解的参数$a$所组成的集合。因此，本章的度出现在数论中。无限损伤方法和可枚举度的结构属于研究生卷中的可计算性理论。

## 其他书籍

[@rogers1967] 详细讨论了 m-度、创造性集和 Myhill 的定理。[@odifreddi1989] 涵盖了 m 与$T$之间的各种归约。[@soare1987] 和 [@soare2016] 从有限损伤出发，一直发展到密度定理。[@mathlib2026] 包含带偏序`TuringDegree.instPartialOrder`的`TuringDegree`、`TuringEquivalent`，以及`partrec_iff_forall_turingReducible`。它还有`ManyOneEquiv`和`ManyOneDegree`，其中并作为加法，以及`ManyOneDegree.add_le`。
