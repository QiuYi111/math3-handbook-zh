---
title: 本章小结
---

- 结构是只有一个构造子的归纳类型，其参数是命名的字段（@def:cls-structure）。Lean 为每个字段定义一个投影。值可以用构造子写出，也可以用尖括号或用字段名写出；eta 规则由`rfl`保证。
- 字段可以存放证明，因此结构的值携带它的证明。`Rat`包含一个分子、一个分母，以及该分数是最简分数的证明。`extends`复制父结构的字段，两个父结构共有的字段只出现一次。
- 子类型`{x : α // p x}`包含一个值，以及`p`对该值成立的证明（@def:cls-subtype）。子类型是一种类型，集合`{x | p x}`是一个谓词。
- 捆绑的概念把数据及其证明放在同一个结构中，例如线性映射`V →ₗ[ℝ] W`（@def:cls-bundled）。Mathlib 捆绑它所复合的映射，而像`Continuous f`这样的性质则不捆绑。
- 类型类是 Lean 自己寻找其值的结构（@def:cls-type-class）。实例是声明为某个类的一个值（@def:cls-instance）。方括号中的参数由实例搜索找到。`+` 这样的记法和数字都通过类`HAdd`、`Add`和`OfNat`。
- 实例搜索把实例连成链，把实例参数作为新目标，目标失败时就回溯（@def:cls-instance-search，@alg:cls-instance-search）。`#synth` 显示结果。通向同一实例的两条路径构成菱形，Mathlib 用`rfl`使两个值相等。
- 代数层次是由`extends`连接的类的图（@def:cls-algebraic-hierarchy）。`Group.ofLeftAxioms`用三条公理构造出群（@prop:cls-group-from-monoid）。`Module K V`连同`Field K`和`AddCommGroup V`给出向量空间的八条公理（@prop:cls-module-is-vector-space）。
- 强制转换是 Lean 自动插入的函数，显示为`↑`（@def:cls-coercion）。转换`Nat.cast`、`Int.cast`和`Rat.cast`把`ℕ`、`ℤ`、`ℚ`和`ℝ`连接起来。它们与加法相容（@prop:cls-cast-add），也与其他运算相容，`push_cast`、`norm_cast`和`exact_mod_cast`都用到了这一点。它们与`ℕ`的减法不相容。
- 如果某个 `Decidable p` 的实例给出一个反映该命题的布尔值（@def:cls-decidable），那么这个命题就是可判定的。`if` 和 `decide` 需要这样的实例。实数相等性只有在经典逻辑中才是可判定的，因此测试它的定义必须是 `noncomputable`。
