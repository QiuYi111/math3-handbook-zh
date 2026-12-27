---
title: 本章小结
---

- 从$A$到$B$的关系是$R$的子集$A \times B$，$a \mathrel{R} b$表示$(a, b) \in R$（@def:relation）。有限集上的关系是一个零一表或有向图。函数的关系图是这样一个关系：定义域中的每个元素恰好对应一对。每个关系都有一个逆$R^{-1}$。
- $A$上的关系可以是自反的、对称的、反对称的和传递的（@def:reflexive、@def:rel-symmetric、@def:antisymmetric、@def:transitive）。证明某个性质成立时，取任意元素；否定它时，举一个反例。
- 等价关系是自反的、对称的且传递的（@def:equivalence-relation）。它的等价类$[a]$非空，且两个类要么相等，要么不相交；$[a] = [b]$当且仅当$a \sim b$（@prop:class-equal-or-disjoint）。模$n$同余是主要例子。
- $A$的一个划分是由若干非空、两两不相交的子集组成的集合，这些子集的并集是$A$（@def:partition）。等价关系与划分是同一份数据（@thm:equivalence-partition）。
- 商集 $A/{\sim}$是各个等价类（@def:quotient-set）组成的集合。如果等价的两个代表元算出的值相同，那么它上面的一个规则就是良定义的；这时这个规则就是一个函数（@prop:well-defined-quotient-map）。$\mathbb{Z}_n$ 上的加法和乘法都是良定义的，而整数就是自然数对组成的等价类（@def:int-pair，@prop:int-from-pairs）。
- 偏序满足自反性、反对称性和传递性（@def:partial-order）。全序是这样的偏序：其中任意两个元素都可以比较（@def:total-order）。哈斯图用覆盖关系画出一个有限偏序。
- 最大元大于等于一切元素；极大元之上没有元素。$S$的上界大于等于$S$的每个元素，最小上界$\sup S$是所有上界中最小的一个（@def:least-upper-bound）。最小上界存在时是唯一的（@prop:lub-unique），但在$\mathbb{Q}$中它可能不存在。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $a \mathrel{R} b$ | $a$ 与 $b$ 之间的关系由关系式 $R$ 给出 | @sec:relations-as-pairs |
| $R^{-1}$ | $R$的反关系 | @sec:relations-as-pairs |
| $\Delta_A$ | $A$的对角线，相等关系 | @sec:relations-as-pairs |
| $a \sim b$ | $a$ 等价于 $b$ | @sec:equivalence-classes |
| $a \equiv b \pmod{n}$ | $a$同余于$b$模$n$ | @sec:equivalence-classes |
| $[a]$ | $a$的等价类 | @sec:equivalence-classes |
| $A/{\sim}$ | $A$对$\sim$的商集 | @sec:quotient-sets |
| $\mathbb{Z}_n$ | 整数模 $n$ | @sec:quotient-sets |
| $a \preceq b$ | $a$ 在偏序中位于 $b$ 之下 | @sec:orders-hasse |
| $a \prec b$ | $a \preceq b$和$a \neq b$ | @sec:orders-hasse |
| $\sup S$ | $S$的上确界 | @sec:upper-bounds |
| $\inf S$ | $S$的下确界 | @sec:upper-bounds |
