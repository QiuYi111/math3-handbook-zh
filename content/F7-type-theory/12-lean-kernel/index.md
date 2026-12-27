---
title: Lean的内核及其三条公理
---

F4通过一个小内核和三条公理来信任Lean，第9章为归纳构造演算构建了一个内核。本章介绍Lean 4自身的内核：它的表达式、它的定义相等性检查和它的商。然后介绍三条公理，证明Diaconescu定理以及`#print axioms`的含义，并列出经Lean检查的证明仍然要求我们信任的东西。@fig:lkern-opening展示了声明在Lean中的旅程。

::: figure fig:lkern-opening {fig=f7-lkern-opening width=1.0}
一个声明从源文本到环境的路径。解析器和推导器，连同策略和类型类，构建出一个不含元变量的声明，内核（阴影部分）对它进行检查。独立的检查器再次检查它的导出内容。只有阴影部分必须被信任。
:::

Go包`examples/F7/lkern`读取Lean 4的导出格式，计算`#print axioms`，并用第9章的内核检查导出内容的一个片段。本章中关于Lean的每一条论断都用Lean 4.36.0验证过，关于Mathlib的论断则用math3-lean所用的版本验证过。

## 本章目标

学完本章后，你可以：

- 说出内核表达式的构造子，以及Lean中各类常量的种类；
- 跟踪Lean的定义相等性检查，包括按高度的惰性展开；
- 把结构的η规则和证明无关性表述为内核的规则，并说明字面量代表什么；
- 给出商的四个常量，并在内核中追踪函数外延性；
- 证明Diaconescu定理，并逐行读懂`Classical.em`；
- 说明`#print axioms`计算什么，并证明它列出的公理已经足够；
- 读懂导出格式，并说明经Lean检查的证明仍然要求我们信任什么。

## 预备知识

从F4部分你需要：内核与推导器（@def:tac-proof-kernel、@def:tac-elaboration），标准公理（@def:tac-standard-axioms），以及商和函数外延性（@def:sfq-quotient-type、@prop:sfq-funext-from-quot）。从第1章你需要de Bruijn索引（@def:ulc-de-bruijn），从第8章你需要递归子（@def:indt-recursor）。从第9章你需要全局环境（@def:cic-environment），以及带弱头规范形和转换规则的内核（@alg:cic-kernel、@alg:cic-whnf、@alg:cic-defeq）。从第10章你需要证明无关性（@prop:univ-irrelevance），从第11章你需要理解为什么Lean有唯一的恒等证明（@prop:idty-lean-uip）。
