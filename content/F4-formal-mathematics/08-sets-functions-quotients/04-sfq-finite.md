---
title: 有限集
---

一个`Set α`的项是一个谓词，Lean 无法计算谓词中元素的个数。为了计数和求和，Mathlib 使用第二种集合概念：由元素直接给出的有限集。本节介绍这个概念、有限类型的类型类，以及 F1 中的鸽巢原理@cor:card-pigeonhole。

## 有限集（Finset）

::: definition def:sfq-finset (有限集) {lean="none: the structure Finset of Mathlib, printed below"}
对于一种类型`α`，一个**有限集合**`s : Finset α`是`α`中元素的多重集，且其中没有元素出现两次。多重集是其元素列表，忽略元素顺序。
:::

```lean
#print Finset
#print Multiset
```

```text
structure Finset.{u_3} (α : Type u_3) : Type u_3
number of parameters: 1
fields:
  Finset.val : Multiset α
  Finset.nodup : self.val.Nodup
constructor:
  Finset.mk.{u_3} {α : Type u_3} (val : Multiset α) (nodup : val.Nodup) : Finset α
def Multiset.{u} : Type u → Type u :=
fun α => Quotient (List.isSetoid α)
```

一个有限集合是通过两个步骤构建的。例如，像 `[3, 1, 4]` 这样的列表具有顺序。类型 `Multiset α` 是列表的商：当一个列表是另一个列表的排列时，这两个列表构成同一个多重集。第8.6节解释了商的概念。然后，一个有限集合是一个没有重复元素的多重集。@fig:sfq-finset 展示了这两个步骤。

::: figure fig:sfq-finset {fig=f4-sfq-finset width=1.0}
从列表到有限集合。列表`[3, 1, 4]`、`[1, 4, 3]`和`[4, 3, 1]`互为排列，因此生成同一个多重集和同一个有限集合`{3, 1, 4}`。列表`[3, 1, 3]`重复了某个元素，因而无法生成有限集合。底部：对有限集合的求和，等价于对任意一个列表的折叠运算，所有顺序的结果均为8。
:::

一个有限集是数据，因此在Lean中可以对其进行计算：

```lean
#eval ({1, 2, 2, 3} : Finset ℕ)
#eval ({1, 2, 2, 3} : Finset ℕ).card
#eval Finset.range 5
#eval ∑ i ∈ Finset.range 5, i
#eval (Finset.range 10).filter (fun n => n % 3 = 0)
```

```text
{1, 2, 3}
3
{0, 1, 2, 3, 4}
10
{0, 3, 6, 9}
```

符号`{1, 2, 2, 3}`逐个插入元素，符号`2`不产生任何变化。`Finset.range n`包含`0`，……，`n - 1`。和`∑ i ∈ s, f i`是将`+`对元素进行折叠的结果，由于`+`具有交换性和结合性，结果与顺序无关。当`α`中的相等关系可判定时，有限集合的相等也是可判定的。

```lean
example : ({1, 2, 3} : Finset ℕ) = {3, 2, 1} := by decide
example : (2 : ℕ) ∈ ({1, 2, 3} : Finset ℕ) := by decide
```

## 归纳法求和

引理`Finset.sum_range_succ`把在`range (n + 1)`上求和所得的最后一个项拆出来。借助它，用归纳法可以证明 F1 第 7 章中的求和公式。这里给出$0 + 1 + \dots + n$的求和式，其形式不含除法：

```lean
open Finset in
theorem F4.gauss (n : ℕ) : 2 * ∑ i ∈ range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [sum_range_succ, mul_add, ih]
    ring
```

改写将目标化为 `n * (n + 1) + 2 * (n + 1) = (n + 1) * (n + 1 + 1)`，而 `ring`证明了这一点。因子 2 使陈述在 `ℕ`中避免了除法，其中 `/`向下取整。

## 有限类型与有限集合

具有有限多个项的类型是 `Fintype` 类的一个实例。该实例包含一个所有项的有限集合 `Finset.univ`，并附有一个证明，说明每个项都属于该集合。那么 `Fintype.card α` 就是该有限集合的大小。

```lean
#eval (Finset.univ : Finset Bool)
example : Fintype.card Bool = 2 := rfl
example (n : ℕ) : Fintype.card (Fin n) = n := Fintype.card_fin n
```

```text
{true, false}
```

对于一个项`s : Set α`，命题`s.Finite`表示`s`有有限多个元素，且未列出这些元素。命题`s.Finite`的证明通过`Set.Finite.toFinset`构造出一个有限集合，然后给出其大小：

```lean
example : (Set.finite_lt_nat 10).toFinset = Finset.range 10 := by
  ext
  simp
example : (Set.finite_lt_nat 10).toFinset.card = 10 := by simp
example : (Set.univ : Set ℕ).Infinite := Set.infinite_univ
```

Mathlib 有三个 F1 所谓的有限集合的概念：finset，这是一种数据；finite type，这是一种带有数据的类；以及一个带有证明 `Set.Finite` 的集合。使用 finset 进行计算和求和，使用 `Set.Finite` 来表述一个已经是一个谓词的集合。F1 的 @def:finite-set 指出，当一个集合与 $\{1, \dots, n\}$ 建立双射时，它是有限的；在 Mathlib 中，类型情形下的这一事实表现为一个 `Equiv` 与 `Fin n`。

## 抽屉原理

::: proposition prop:sfq-pigeonhole (鸽巢原理用于有限集合)
设`s : Finset α`和`t : Finset β`与`t.card < s.card`，且设`f : α → β`将`s`中的每一个元素映射到`t`。则`s`中有`x ≠ y`个满足`f x = f y`。
:::

::: proof
如果`f`在`s`上是单射的，那么`s`的像将有`s.card`个元素，全部位于`t`中，因此`s.card ≤ t.card`。这是F1的@cor:card-pigeonhole。在Mathlib中，该命题表述为`Finset.exists_ne_map_eq_of_card_lt_of_maps_to`。∎
:::

余数的用途如下：在五个自然数中，必有两个数除以4的余数相同，因为余数有四种可能：

```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 5) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ x % 4 = y % 4 := by
  have hc : (range 4).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 4 ∈ range 4 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  exact exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
```

证明给出了引理所需的两个事实：孔的有限集合`range 4`小于`s`，且`s`中的每一个元素都进入一个孔。对于有限类型，有形式`Fintype.exists_ne_map_eq_of_card_lt`。它不需要有限集合，因为整个类型就是鸽子和孔：

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

::: check chk:sfq-finite
1. `#eval ({3, 1, 3} : Finset ℕ).card`会打印什么，以及原因是什么？
2. 有限集合上的求和是良定义的，尽管该有限集合没有顺序。
3. `Finset ℕ`、`Fintype ℕ`和`Set.Finite s`中哪一个属于数据，哪一个属于命题？
:::
