---
title: 本章小结
---

- 有限集上的一个排列是该集合到自身的一个双射（@def:permutation），$n$ 元集有 $n!$ 个排列（@thm:count-permutations）。从 $k$ 元集到 $n$ 元集的单射，或从 $n$ 个元素中取出 $k$ 个的排列，共有 $n^{\underline{k}} = n (n-1) \cdots (n-k+1)$ 个（@def:falling-factorial，@thm:count-injections）。
- 程序以字典序列出排列：找出最后一个上升点，将其与最后一个更大的元素交换，然后反转尾部（@alg:next-permutation）。
- $n$ 元集的 $k$元子集就是一个 $k$元组合（@def:combination），共有 $\binom{n}{k} = n^{\underline{k}}/k! = n!/(k!(n-k)!)$ 个（@thm:count-combinations）。其证明是双重计数数对（排列，排列中的字母集合）。到达 $(m, n)$ 的格路有 $\binom{m+n}{m}$ 条。
- 允许重复的选取就是多重集（@def:multiset-selection）。星与条法给出 $n$ 个元素上的 $k$元多重集的个数，也给出方程 $x_1 + \dots + x_n = k$ 的非负解个数，共 $\binom{n+k-1}{k}$ 个（@thm:stars-and-bars）；正整数解有 $\binom{k-1}{n-1}$ 个。
- 字母 $i$ 各出现 $k_i$ 次的词共有 $\binom{n}{k_1, \dots, k_m} = n!/(k_1! \cdots k_m!)$ 个（@def:multinomial-coefficient，@thm:multinomial-count），这些数是多项式定理的系数。
- 除法法则：若 $N$ 个物体分成若干个大小均为 $d$ 的类，则共有 $N/d$ 个类（@prop:sel-division-rule）。因此，$n$ 个人围坐在圆桌旁有 $(n-1)!$ 种坐法。当各类大小不等时（如项链问题）除法法则失效，此时要用 Burnside 引理来修正。
- 十二重计数法用三个问题对把 $k$ 个球放入 $n$ 个盒子的计数方式分类：球是否彼此不同？盒子是否彼此不同？每个盒子是可放任意多个球、至多放一个球，还是至少放一个球？

## 符号

| 符号 | 含义 | 所在节 |
| --- | --- | --- |
| $n^{\underline{k}}$ | 降阶乘 $n (n-1) \cdots (n-k+1)$，共 $k$ 个因子 | @sec:arrangements |
| $n!$ | $n$ 的阶乘，即 1 到 $n$ 各数的乘积，其中 $0! = 1$ | @sec:arrangements |
| $\binom{n}{k}$ | 二项式系数 $n$ 选 $k$，即 $n$ 元集的 $k$元子集个数 | @sec:selections |
| $\binom{n}{k_1, \dots, k_m}$ | 多项式系数 $n!/(k_1! \cdots k_m!)$ | @sec:multinomial-coefficients |
