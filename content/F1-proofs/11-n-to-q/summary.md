---
title: 本章小结
---

- 皮亚诺系统是一个带有起点$z$和一个单射步骤$s$的集合，使得$z$不是$s$的取值，并且满足归纳公理（@def:peano-system）。每一个公理都是必需的：去掉其中任何一个公理，就会允许@ex:nq-not-peano这类系统存在。
- 递归定理（@thm:recursion-theorem）说明，对于每一个$a \in X$和每一个$g \colon X \to X$，都存在唯一的$f \colon \mathbb{N} \to X$，满足$f(0) = a$和$f(s(n)) = g(f(n))$。其证明取两个规则所强制的最小的点对集合，并表明该集合构成一个函数的图。
- $\mathbb{N}$上的加法与乘法来自递归定理：$m + s(n) = s(m + n)$和$m \cdot s(n) = mn + m$（@eq:nq-add，@eq:nq-mul）。它们的规则，例如交换律与消去律，通过归纳法得出（@prop:nat-add-comm，@prop:nq-add-cancel，@prop:nq-mul-rules）。序关系$m \leq n$，即表示$n = m + k$，是一个没有$m$与$s(m)$之间任何数的全序（@prop:nq-nat-order）。
- 整数就是自然数对$(a, b)$在关系$a + d = b + c$下所在的等价类。乘法$[(a, b)] \cdot [(c, d)] = [(ac + bd, ad + bc)]$是良定义的（@prop:nq-int-mul），并且$\mathbb{Z}$是一个没有零因子的交换环，还有全序关系（@prop:nq-int-rules）。按照这个定义，负负得正。
- 有理数是$\mathbb{Z} \times \mathbb{Z}^{*}$中在$ad = bc$下的等价类（@def:rat-pair）。分数的运算规则有明确定义，且$\mathbb{Q}$是一个有序域（@prop:rat-pair-field-ops）。每个有理数恰有一个最简形式的数对（@prop:nq-lowest-terms）。根据鸽巢原理，它的十进制展开是循环的（@prop:nq-decimal-repeats）。
- 有理数中平方小于2的集合是有上界的。它没有最大元素，其上界也没有最小元素，因此在$\mathbb{Q}$（@prop:rationals-gap）中没有最小上界。映射$N(b) = \frac{b^2 + 2}{2b}$给出了趋近于$\sqrt2$的有理数上界。
- 实数必须构成一个完备有序域，且包含$\mathbb{Q}$。N1 将此作为公理，它可以通过戴德金分割或柯西序列的类从$\mathbb{Q}$中构建出来。链式结构$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$的每一步都获得一个运算或一个性质，同时失去另一个。
- 在Lean中，具有构造函数`zero`和`succ`的归纳类型是一个皮亚诺系统，递归定义是通过模式匹配定义的函数，归纳法证明是使用战术`induction`。Mathlib的`ℚ`将每个有理数以最简形式存储。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{N}$ | 自然数集合：0，1，2，依此类推 | @sec:peano-axioms |
| $\mathbb{Z}$ | 整数集合：……，-2，-1，0，1，2，等等 | @sec:integer-pairs |
| $\mathbb{Z}^{*}$ | 非零整数的集合 | @sec:rationals |
| $\mathbb{Q}$ | 有理数域 | @sec:rationals |
