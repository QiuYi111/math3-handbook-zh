---
title: 类、宇宙以及 Lean 增加的东西
---

ZFC 与 Lean 以两种不同方式遇到同一个问题：有些集合大到不能作为对象。在 ZFC 中是所有集合的类，在 Lean 中是所有类型的类型。

## 真类与宇宙

在ZFC中，类是一个公式，而真类是那些不是集合的类（@def:zfc-class）。所有集合构成的类$V$是真类（@thm:zfc-no-universal-set），所有序数构成的类也是真类（@thm:wo-burali-forti）。ZFC 中没有代表真类的对象。关于$V$的陈述是关于一个公式的陈述，而关于所有序数的证明是一套证明模式。

Lean 用@def:stl-universe-level中的宇宙取代真类。所有`Type 0`类型的集合是一个对象，即`Type 0`本身，但它位于更高一层，在`Type 1`中。`Type 0`的序数构成类型`Ordinal.{0}`，也在`Type 1`中，而@prop:stl-not-small说明它不能降到`Type 0`中。这样，布拉利-福尔蒂悖论和罗素悖论就变成了关于层级的事实。

```lean
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example : Type 1 := Type 0
example (x : ZFSet.{0}) : ZFClass.{0} := {y | y ∈ x}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

第三个例子从每个`ZFSet`集合构造一个类，即其成员构成的类，这与 ZFC 中的做法一样。最后一个例子考察`Cardinal.{0}`的基数，把它看作`Cardinal.{1}`中的元素。Mathlib 证明这个基数在@def:cum-inaccessible的意义下是不可达的。根据第10.5节，如果 ZFC 一致，那么 ZFC 不能证明不可达基数存在。所以，Lean 加 Mathlib 证明了一个 ZFC 不能证明的关于基数的命题。我们在这里不再比较这两个系统，因为这需要仔细研究 Lean 的逻辑，而本书没有这方面的来源。

## 类型所隐藏的内容与它们所展现的内容

类型隐藏了ZFC中的某些问题。在ZFC中，$3 \in 4$成立，而$3 \in \pi$的答案依赖于实数的编码方式。在Lean中，这两个问题都无法被写出，因为`3 : ℕ`和`π : ℝ`不是集合。大部分数学并不需要这些问题，类型将它们拒之门外。

类型还显示出ZFC中隐含的一些结构。Lean 中的每个对象都带有其类型，所以函数、集合和数永远不会混淆。类型的基数用商对一切类型统一给出，而第6章则需要选择公理来为每个集合选取一个初始序数。当某个命题确实需要 ZFC 的集合时，比如在第1、2、10章中，第11.5节的模型`ZFSet`就在那里。

两套基础在本卷的数学内容上是一致的。从良序的比较到柯尼希定理，第3章至第9章中 Lean 部分所陈述的每个定理，都以本章的形式在 Mathlib 中成立。

::: check chk:stl-comparison
1. 在 Lean 中，哪个对象起了`Type 0`中所有序数构成的真类的作用？
2. 为何Lean无法形成陈述`3 ∈ π`？
3. 用文字说，`Cardinal.IsInaccessible.univ`说明了什么？
:::
