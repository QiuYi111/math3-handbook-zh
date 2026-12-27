---
title: 补充阅读
---

## 历史背景

de Bruijn设计了Automath，让一个小型检查器能够通读每一个证明；他对该语言的阐述提出了F4称为de Bruijn准则的思想[@debruijn1970]。Diaconescu于1975年证明，满足选择公理的拓扑斯是布尔代数[@diaconescu1975]，Goodman和Myhill把这一论证推广到构造性集合论[@goodman1978]。De Moura、Kong、Avigad、van Doorn和von Raumer在2015年介绍了第一个Lean，它有一个与推导器分开的小内核[@demoura2015]。De Moura和Ullrich介绍了Lean 4，这是一个新的实现，其中系统的大部分用Lean本身编写[@demoura2021]。Carneiro完整地写下了Lean 3的类型论，并在集合论中构建了它的模型[@carneiro2019]，后来又用Lean重新实现了Lean 4的内核，即`lean4lean`[@carneiro2024]。

## 本章的后续

第13章衡量本章所读内核的类型论的强度：它的主题是Lean相对于带不可达基数的集合论的一致性，这里用@thm:lkern-carneiro表述。

## 其他书籍

[@leanreference2026]给出了Lean的公理、导出格式和外部内核，并提供了验证证明的建议。[@avigad2024tpil]从用户的角度介绍了Lean的公理和商类型。[@carneiro2019]给出了Lean 3内核的全部规则，以及@thm:lkern-carneiro中结论的证明。
