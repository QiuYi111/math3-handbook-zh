---
title: 补充阅读
---

## 历史

策略来自 20 世纪 70 年代 Milner 及其在爱丁堡的同事开发的 LCF 系统 [@gordon1979]。在 LCF 中，定理是某个抽象类型的值，只有推理规则才能生成这种类型的值。策略是一个从目标反向工作的程序：它把目标化为子目标，并返回一个函数，把子目标的证明变成目标的证明。组合子（tacticals）用来组合策略，就像 Lean 中的`<;>`和`all_goals`。ML 语言是为在 LCF 中编写策略而设计的，它的类型系统保护了定理的抽象类型。HOL、Isabelle 和 HOL Light 都遵循这一设计，Rocq 和 Lean 也从中借鉴了策略。

另一条路线始于 de Bruijn。在 20 世纪 60 年代末的 Automath 中，证明是一个项，一个小程序检查该项的类型是否就是其命题 [@debruijn1970]。没有策略，证明项都是手写的。Lean 把两条路线结合起来：它的证明是 Automath 风格的项，而它的策略以 LCF 风格构建这些证明。Barendregt 和 Wiedijk 2005 年的综述按 de Bruijn 标准 [@barendregt2005] 比较了当时的各种证明助手。

选择公理可以推出排中律这一结果，曾不止一次被发现。Bishop 在 1967 年的构造性分析著作中把它的一个形式列为问题。Diaconescu 于 1975 年对拓扑斯（topos）证明：在满足选择公理的拓扑斯中，逻辑是经典逻辑 [@diaconescu1975]。Goodman 和 Myhill 于 1978 年给出了构造集合论中的一个简短证明 [@goodman1978]。Lean 核心库中`Classical.em`的证明遵循同样的论证，用`propext`和`funext`代替集合的外延性。

Lean 4 的策略框架是用 Lean 自身编写的，因此用户可以用证明所用的语言编写新策略 [@demoura2021]。本章的几个策略，如`use`、`push`、`gcongr`和`positivity`，属于 Mathlib，而不属于核心库 [@mathlib2020]。

## 延伸阅读

第 4 章增加结构和类型类，以及随之而来的、由精化器在@fig:tac-pipeline中进行的实例搜索。第 6 章讲如何查找引理，`exact?`是多种工具之一。第 7 章介绍搜索类策略，如`simp`、`omega`、`linarith`和`positivity`，并展示它们的项是什么样子。本书之外，F2 逻辑证明了证明系统的可靠性，这是信任内核背后的定理。F7 类型理论给出内核检查的规则、Diaconescu 定理的证明，以及三条公理与该理论的一致性。

## 其他书目

《Lean 4 中的定理证明》[@avigad2024tpil]有一章介绍策略，详细说明其各种选项；还有一章讨论公理与计算，更深入地讲解`propext`、`Quot.sound`和`Classical.choice`。《证明的机制》[@macbeth2023]用一小组策略讲授初等课程中的证明，是练习@sec:tac-basic中所用策略的好地方。自然数游戏[@buzzard2023]在自然数上逐个关卡练习`rw`、`induction`和`intro`。关于证明助手的历史与设计，巴伦德雷格特和维德吉克的综述[@barendregt2005]简明清晰。
