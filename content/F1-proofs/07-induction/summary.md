---
title: 本章小结
---

- 本书中自然数$\mathbb{N} = \{0, 1, 2, \dots\}$从0开始。它们的最后一条性质是归纳公理，它说：包含0且对后继$n \mapsto n + 1$封闭的$\mathbb{N}$的子集，就是整个$\mathbb{N}$（@def:natural-numbers）。
- 归纳法证明先证明$P(0)$，即基础情形；再对每个$k$证明$P(k) \Rightarrow P(k + 1)$，即归纳步骤；于是对每个$n$，$P(n)$成立（@thm:induction）。起点可以用任意$m$代替0（@cor:ind-start-at-m）。
- 归纳法可以证明求和式，如$1 + 2 + \dots + n = n(n + 1)/2$（@prop:gauss-sum）和等比数列求和（@prop:finite-geometric-sum）；也可以证明不等式，如伯努利不等式（@prop:bernoulli-inequality），还可以证明整除性质和用L形三格骨牌铺砖的问题。更强的命题可能更容易证明，因为它给出更强的归纳假设。
- 错误的归纳证明，常常在第一次用到论证的那一步就错了，比如@pit:ind-horses中的马，或者是漏掉了基础情形。
- 强归纳法假设$P(0), \dots, P(k)$来证明$P(k + 1)$（@thm:strong-induction）。它可以由普通归纳法推出，而且能证明每个$n \geq 2$都是素数的乘积。基础情形有几个，取决于这一步向前推多远。
- $\mathbb{N}$的每个非空子集都有最小元素（@thm:well-ordering），反过来，这条原理也给出了归纳法。它是“最小反例法”的基础，比如通过最小分母证明$\sqrt{2}$是无理数。
- 递归定义给出一个初始值以及从前面值推导出下一个值的规则；它至多定义一个序列（@prop:recursion-unique）。求和与乘积符号、幂、阶乘和斐波那契数都具有这种定义形式，其中空和为0，空积为1。
- 按兰兰写的$F_n$的递推关系运行，会产生$2F_{n+1} - 1$次调用；本写的@alg:fib-iter的循环会做$n$次加法。归纳法可以证明循环不变式。
- 帕斯卡法则定义二项式系数（@def:binomial-coefficient）。它们等于$n!/(k!(n - k)!)$，也数出具有$k$个元素的子集个数，并且是$(a + b)^n = \sum_{k} \binom{n}{k} a^k b^{n-k}$（@thm:binomial-theorem）中的数。
- 在 Lean 中，`induction n with | zero => ... | succ k ih => ...`给出基础情形和归纳步骤及其假设 `ih`；`Finset.sum_range_succ`是求和的递归规则。

## 记号

| 记号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{N}$ | 自然数集合：0，1，2，等等 | @sec:natural-numbers |
| $\sum_{i=1}^{n} a_i$ | $a_i$从1到$n$的和，其中指标为$i$，空和为0 | @sec:recursive-definitions |
| $\prod_{i=1}^{n} a_i$ | $a_i$从1到$n$的积，其中指标为$i$，空积为1 | @sec:recursive-definitions |
| $n!$ | $n$的阶乘，即从1到$n$的整数的乘积，其中$0! = 1$ | @sec:recursive-definitions |
| $F_n$ | 第$n$项斐波那契数 | @sec:recursive-definitions |
| $\binom{n}{k}$ | 二项式系数：$n$选$k$ | @sec:binomial-theorem |
