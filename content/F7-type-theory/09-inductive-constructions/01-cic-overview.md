---
title: 从立方体到Lean
---

@def:dept-coc的构造演算有两个种类：$*$和$\square$，它仅有的类型是种类、变量、应用和Π类型。自然数、列表和相等性必须像在系统F中那样，用它通过不可谓词编码表示，而这些编码没有归纳原理。第8章把归纳类型作为带有自身规则的新常量加入Lean。**归纳构造演算**是构造演算加上三样东西：一个在`Prop`之上的宇宙层级，一个保存定义和归纳声明的全局常量环境，以及转换中的ι-步和δ-步。

Coquand和Huet定义了构造演算 [@coquand1988]。Coquand和Paulin给它加上了归纳类型 [@coquand1990]，Lean有着相同的核心 [@demoura2021]。@fig:cic-family画出了这个家族。

::: figure fig:cic-family {fig=f7-cic-family width=1.0}
演算的家族。构造演算是λ立方体的一个角。归纳类型和宇宙给出归纳构造演算，Coq和Lean是它的两个版本。
:::

两个系统在四处不同。首先，Coq有种类`Prop`、`Set`和`Type i`，带有$\mathrm{Type}\,i \subseteq \mathrm{Type}\,(i+1)$，所以一个宇宙中的类型也是更大宇宙中的类型；这就是累积性。Lean有种类$\mathrm{Sort}\,u$，但没有累积性：每个类型只有一个种类。其次，递归。在Coq中，递归函数是带模式匹配的不动点`fix`，内核检查其递归调用的守卫条件。在Lean中，内核只认识递归子（@prop:indt-compile）。第三，证明。在Lean中，同一命题的两个证明按定义相等，而在Coq中不是。第四，Lean在内核中加入商类型，这是第12章的内容。

在两者不同之处，本章遵循Lean，Coq的守卫条件放在@sec:cic-recursion中。宇宙和证明无关性在第10章讨论。这里宇宙是一个数，正如本章的内核中那样；Lean还有宇宙变量。
