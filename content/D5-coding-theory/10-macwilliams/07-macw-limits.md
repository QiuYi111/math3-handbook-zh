---
title: 权以外的内容
---

完全权枚举式为$\mathbb{F}_q$的每个字母设一个变量，联合权枚举式统计来自两个码的词对。两者都有类似@eq:macw-identity的恒等式，证明也相同 [@macwilliams1977]。P. Delsarte 把距离为$0, 1, \dots, n$的词对纳入关联方案的一般理论，其中用别的数代替$K_k(i)$ [@delsarte1973]。

在Lean中，Mathlib将加法特征表示为`AddChar`，@prop:macw-character-sum的陈述是`AddChar.sum_eq_zero_iff_ne_zero`。对于$\mathbb{Z}/n$，有`ZMod.stdAddChar`。两个求和的交换是`Finset.sum_comm`。在2026年12月，我们在此未发现权重枚举子和克劳特丘克多项式。

本章未证明格莱森定理或渐近界限。本章未涉及环上的码，也未讨论来自半定规划的界限。

## 权重作为一个随机变量 {#sec:macw-link-p1 link=P1}

等概率选择一个码字。其权是随机变量，其阶为$r$的矩为$\sum_i i^r A_i / |C|$。由@prop:macw-pless可知，前$r$个矩服从参数为$n$和$1 - 1/q$的二项分布，若对偶码中不存在权不超过$r$的非零码字。
