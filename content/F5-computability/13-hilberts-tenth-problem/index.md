---
title: 希尔伯特第十问题
---

1900年，希尔伯特提出了一个问题：是否存在一种方法，可以判断一个具有整数系数的多项式方程是否有整数解。七十年后，人们给出了否定的答案。本章证明了这一结论背后的定理：第8章中的递归可枚举集，恰好就是由多项式方程定义的集合。

::: figure fig:mrdp-opening {fig=f5-mrdp-opening width=1.0}
证明的思路。佩尔序列像幂一样增长，因此指数运算具有丢番图性质。有界全称量词可以用中国剩余定理合并成一个数。两者合起来，把每一个$\Sigma_1$公式转化为一个方程。第1章的寄存器机给出了第二条路线（图中用虚线表示），它省去了有界量词这一步，但仍需要指数运算。
:::

证明汇集了四位学者二十多年的工作：Davis、Putnam、Julia Robinson 和 Matiyasevich。这使全书首尾相扣：程序、$\Sigma_1$公式和多项式现在定义同一类集合。Go 包是`examples/F5/dioph`。

## 目标

学完本章后，你能够：

- 定义丢番图集，并证明合数集等集合是丢番图集；
- 证明证明所需的佩尔序列性质，其中包括降阶引理；
- 证明$m = n^k$是丢番图集；
- 用中国剩余定理消去有界全称量词；
- 用两种方法证明 MRDP 定理，并推出希尔伯特第十问题没有算法；
- 构造素数多项式和一个通用丢番图方程。

## 预备知识

寄存器机与配对函数（@def:rgm-program、@def:rgm-configuration、@alg:rgm-pair），递归可枚举集（@def:cenum-ce、@thm:cenum-equivalent-forms、@prop:cenum-k-ce），$\Sigma_1$公式（@def:ginc-sigma-one、@thm:ginc-ce-sigma-one）和有界公式（@def:pa-delta-zero）。T1 的佩尔方程（@def:pell-equation）有帮助，但不是必需的。
