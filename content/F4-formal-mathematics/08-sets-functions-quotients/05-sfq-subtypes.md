---
title: 集合作为类型
---

一个集合`s : Set α`是一个谓词，但许多陈述需要类型：函数的定义域、`Equiv`中项的类型，或结构的载体。第4.2节介绍了子类型`{x : α // p x}`（@def:cls-subtype）。本节说明Mathlib将每个集合转化为这样的子类型，并阐述这对函数及其证明的意义。

## 从集合到类型的强制转换

当出现Lean期望类型的集合时，Lean会插入转换`↥s`。它是子类型`{x : α // x ∈ s}`，其元素是一对元素及其属于该集合的证明：

```lean
def F4.nonneg : Set ℝ := {x | 0 ≤ x}

def F4.two : F4.nonneg := ⟨2, by norm_num [F4.nonneg]⟩

#check F4.two
#check (F4.two : ℝ)
```

```text
F4.two : ↑F4.nonneg
↑F4.two : ℝ
```

`F4.two`的类型打印为`↑F4.nonneg`：箭头表示将集合转换为类型。第二行进行反向转换：从子类型的项转换为其在`ℝ`中的值，该值是`Subtype.val`。对于`x : ↥s`，其值是`x.val`或`(x : α)`，成员关系的证明是`x.property`或`x.2`。@fig:sfq-subtype展示了两个方向。

::: figure fig:sfq-subtype {fig=f4-sfq-subtype width=1.0}
`↥s`类型的`s`非负实数集合的子集。其每一项都是一个实数与一个证明`h`，该证明表明此数属于`s`，而`Subtype.val`将这一对映射到该实数。实数`-1`是一个实数，但`↥s`中的任何一项都不映射到它。
:::

该转换对每个集合都成立。整个集合`Set.univ`成为一个类型，函数可以接受一个集合及其元素：

```lean
#check ((Set.univ : Set ℕ) : Type)
#check fun (s : Set ℕ) (x : s) => x.val + 1
```

```text
↑Set.univ : Type
fun s x => ↑x + 1 : (s : Set ℕ) → ↑s → ℕ
```

第二种是依赖函数类型，如第二章所述：论元`x`的类型依赖于论元`s`。

## 一个集合上的函数

F1 时常将一个函数限制在其定义域的一部分上。平方运算在`ℝ`上不是单射的，但在非负实数上是单射的。在 Lean 中，有两种方式来表达这一点。第一种方法是定义在子类型上的函数。其值必须仍属于该子类型，因此每个值都伴随一个证明：

```lean
def F4.sq : F4.nonneg → F4.nonneg := fun x => ⟨(x : ℝ) ^ 2, by
  show (0 : ℝ) ≤ (x : ℝ) ^ 2
  positivity⟩

example : Function.Injective F4.sq := by
  intro x y h
  have hx : (0 : ℝ) ≤ x := x.2
  have hy : (0 : ℝ) ≤ y := y.2
  have h' : (x : ℝ) ^ 2 = (y : ℝ) ^ 2 := congrArg Subtype.val h
  apply Subtype.ext
  nlinarith [sq_nonneg ((x : ℝ) - y), sq_nonneg ((x : ℝ) + y)]
```

`show`线展开成员`(x : ℝ) ^ 2 ∈ F4.nonneg`为一个不等式，该不等式`positivity`得以证明。在单射性的证明中，`h`是数对的方程。项`congrArg Subtype.val h`将其转化为值的方程，而`Subtype.ext`将目标`x = y`简化为`(x : ℝ) = y`，方式相同。成员性的证明在方程中不起作用，因为证明无关性。

第二种方法保持函数在`ℝ`上，并在集合上说明单射性，伴随`Set.InjOn`：

```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x} := by
  intro x hx y hy h
  have hx' : 0 ≤ x := hx
  have hy' : 0 ≤ y := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : ¬ Function.Injective (fun x : ℝ => x ^ 2) := by
  intro h
  have := @h (-1) 1 (by norm_num)
  norm_num at this
```

第二种方法通常更简便，因为无需证明值的正确性。Mathlib 将分析中的命题使用了这种方法：`Set.InjOn f s`、`Set.MapsTo f s t`和`Set.SurjOn f s t`。第一种方法在结果必须是类型时是必需的，例如在定义一个`Equiv`时。单射映射会将其等价于其像集，而像集是一个集合被转化为一个类型：

```lean
#check Equiv.ofInjective (fun n : ℕ => 2 * n) (fun a b h => by simpa using h)
```

```text
Equiv.ofInjective (fun n => 2 * n) ⋯ : ℕ ≃ ↑(Set.range fun n => 2 * n)
```

这是从自然数到偶数的映射F1，形式为@def:sfq-equiv。

::: check chk:sfq-subtypes
1. 对于`x : ↥s`与`s : Set ℝ`，`x.val`和`x.2`是什么？
2. 为什么需要对`F4.sq`进行证明，而`fun x : ℝ => x ^ 2`不需要？
3. 哪个陈述是正确的：`Function.Injective (fun x : ℝ => x ^ 2)`或`Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x}`？
:::
