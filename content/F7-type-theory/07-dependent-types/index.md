---
title: 依赖类型：Π、Σ 与 λ-立方体
---

在系统 F 中，类型可以依赖另一个类型。本章让类型依赖于项。长度为$n$的向量的类型$\mathrm{Vec}\,n$随$n$变化，而拼接的类型会算出结果的长度（@fig:dept-opening）。有两类类型构造子承载这种依赖：结果类型依赖于参数的 Π-型函数，以及第二个类型依赖于第一个分量的 Σ-型对。

::: figure fig:dept-opening {fig=f7-dept-opening width=1.0}
把长度为$2$的向量拼接到长度为$3$的向量上。$\mathrm{append}$的类型是关于这两个长度的 Π-型，其结果类型$\mathrm{Vec}\,(n + m)$写出了它们。取$n = 2$和$m = 3$时，它是$\mathrm{Vec}\,(2 + 3)$，计算后得到$\mathrm{Vec}\,5$。
:::

Barendregt 把依赖的三个方向放在立方体的三条轴上，简单类型演算在一个角上，构造演算在对面的角上。依赖类型的检查器必须做计算，因为$\mathrm{Vec}\,(2 + 3)$和$\mathrm{Vec}\,5$是同一类型。Go 包`examples/F7/dept`就是这样一个检查器。本书以 Lean 为实例，因为它基于依赖类型理论。

## 目标

学完本章后，你可以：

- 写出 Π-型和 Σ-型的规则，其中箭头和$\forall$是 Π 型的情形；
- 解释为什么 Lean 中的`Exists`没有第一投影；
- 定义纯类型系统，把系统放进 λ-立方体，并证明主体归约；
- 陈述构造演算（Calculus of Constructions），并在其中编码高阶逻辑和莱布尼茨相等；
- 用双向规则和归约求值来做项的检查；
- 把带隐式参数的 Lean 项读成内核项。

## 先决条件

来自 F4：依赖函数类型（@def:typ-dependent-function-type）、定义相等（@def:typ-definitional-equality）和命题即类型（@def:typ-propositions-as-types）。来自 F2：量词的规则（@def:fnd-forall-rules）。来自第 2 章：类型规则与生成（@def:stlc-typing、@prop:stlc-generation）。来自第 5 章：系统 F（@def:sysf-typing）。第 6 章给出了@sec:dept-coc的归约定理的证明方法（@thm:girsn-girard）。
