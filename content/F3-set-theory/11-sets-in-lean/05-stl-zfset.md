---
title: ZFSet：Lean 中 ZFC 的模型
---

Lean 的类型并非 ZFC 集合论的集合。但 Lean 可以将 ZFC 集合论的集合作为对象构建出来，Mathlib 也实现了这一点。其结果是一个类型 `ZFSet`，该类型的成员满足 ZFC 的公理。这是第一章、第二章和第十章中 Lean 部分所使用的类型。

## 预集

一个ZFC集合由其成员决定，而这些成员本身也是集合。一棵树可以描述这样的集合：根节点是该集合，一个节点的子节点是它的成员。Mathlib将此作为定义。

::: definition def:stl-pre-set (预集)
宇宙`u`中的一个**预集**是`PSet.mk α A`，其中`α`是`Type u`中的类型，`A : α → PSet`为每个索引给出一个预集。预集`A a`是它的成员。两个预集`PSet.mk α A`和`PSet.mk β B`外延相等，记作$\approx$，是指每个`A a`都与某个`B b`外延相等，并且每个`B b`都与某个`A a`外延相等。
:::

::: lean def:stl-pre-set
:::

$\approx$的定义是对树做递归，因为树没有向下的无限分支，所以这个递归是良基的。@fig:stl-pset-tree展示了两个树不同但外延相等的预集。

::: figure fig:stl-pset-tree {fig=f3-stl-pset-tree width=0.7}
把预集看作一棵树，其子节点由某个类型索引。左边的索引类型是`Bool`，两个子节点都是空预集。右边的索引类型是`Unit`，只有一个子节点。两者外延相等，因此给出同一个`ZFSet`，即$\{\emptyset\}$。
:::

```lean
example : PSet.{0} := PSet.mk PEmpty (fun e => e.elim)
example (α : Type) (A : α → PSet.{0}) : PSet.{0} := PSet.mk α A
example (x : PSet) : PSet.mk x.Type x.Func = x := PSet.eta x
example : PSet.{0} := PSet.omega
```

第一个例子是空预集：它的索引类型`PEmpty`没有成员，所以没有子节点。第三个例子说明，每个预集都是它的索引类型`x.Type`和它的族`x.Func`的`PSet.mk`。`PSet.omega`是以自然数为索引的$\omega$的预集。

## 商

预集还不完全是 ZFC 中的集合，因为成员相同的两个预集可能不同，例如@fig:stl-pset-tree所示。类型`ZFSet`是所有预集关于$\approx$的商。

```lean
example (α β : Type) (A : α → PSet.{0}) (B : β → PSet.{0}) :
    PSet.Equiv (PSet.mk α A) (PSet.mk β B) ↔
      (∀ a, ∃ b, PSet.Equiv (A a) (B b)) ∧ (∀ b, ∃ a, PSet.Equiv (A a) (B b)) := Iff.rfl
example : Type 1 := ZFSet.{0}
example (x y : PSet) : ZFSet.mk x = ZFSet.mk y ↔ PSet.Equiv x y := ZFSet.eq

example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = ZFSet.mk (PSet.mk Unit (fun _ => ∅)) :=
  ZFSet.sound ⟨fun _ => ⟨(), PSet.Equiv.rfl⟩, fun _ => ⟨true, PSet.Equiv.rfl⟩⟩
```

`PSet.Equiv`是关系$\approx$，第一个例子是它的定义。`ZFSet.mk`把预集映到它的类。最后一个例子是在 Lean 中表示的@fig:stl-pset-tree。这个证明对一边的每个子节点，都给出另一边取值相同的子节点。

## 作为定理的公理

::: theorem thm:stl-zfset-axioms (ZFSet 是 ZFC 的模型)
借助预设的成员关系，类型`ZFSet.{u}`满足ZFC的所有公理（@def:zfc-zfc）。Mathlib将每个公理作为关于`ZFSet`的定理来证明。
:::

::: proof
我们描述这些构造；下面的列表给出了定理的名称。外延性成立，因为`ZFSet`是模外延相等关系所作的商。空集是空预集。$x$与$y$的配对由一个有两个元素的类型索引，`PSet.mk α A`的并由`A`的索引与其成员的索引组成的对索引。`PSet.mk α A`的幂集由`Set α`索引：每个索引子集对应一个预集。分离公理保留那些其成员具有该性质的索引。无穷公理对`ZFSet.omega`成立。对于替换公理，集合在函数$f$下的像由该集合的索引索引。Mathlib 对每个可传输到预集的函数$f$陈述了这一性质，而在选择公理下，每个函数都满足这一条件。基础公理由对树的归纳推出。选择公理由`Classical.choice`推出。
:::

::: lean thm:stl-zfset-axioms
:::

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y := ZFSet.ext h
example (x : ZFSet) : x ∉ (∅ : ZFSet) := ZFSet.notMem_empty x
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b := ZFSet.mem_pair
example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z := ZFSet.mem_sUnion
example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A := ZFSet.mem_powerset
example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y := ZFSet.mem_sep
```

这些是外延性、空集、配对、并集、幂集和分离公理，按第1章的顺序排列。它们就是第1.8节中再次列出的内容。

```lean
example : ∅ ∈ ZFSet.omega := ZFSet.omega_zero
example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega := ZFSet.omega_succ h
example (f : ZFSet → ZFSet) [ZFSet.Definable₁ f] (x y : ZFSet) :
    y ∈ ZFSet.image f x ↔ ∃ z ∈ x, f z = y := ZFSet.mem_image
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h
example (x : ZFSet) (h : ∅ ∉ x) : ZFSet.IsFunc x x.sUnion (ZFSet.choice x) :=
  ZFSet.choice_isFunc x h
```

前两个例子说明`ZFSet.omega`是归纳的（@def:zfc-inductive），即无穷公理。第三个是替换公理；实例`Definable₁ f`表明`f`来自预集上的一个函数。第四个是基础公理，第五个是选择公理：如果$x$没有空元素，则`ZFSet.choice x`是从$x$到$\bigcup x$的函数，它为每个成员选取一个元素。

## 类和序数

```lean
example : ZFClass.{0} = Set ZFSet.{0} := rfl
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example (o : Ordinal) : o.toZFSet.IsOrdinal := ZFSet.isOrdinal_toZFSet o
example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b := Ordinal.toZFSet_mem_toZFSet_iff
```

ZFC中的一个类是由一个公式给出的集合族（@def:zfc-class）。Mathlib 取所有这些： `ZFClass`是`Set ZFSet`。当`A`是`B`中某个集合的成员类时，类 A 是类 B 的成员，记作`A ᶜ∈ B`。第二个例子说明，所有集合构成的类不是自身的成员。映射`Ordinal.toZFSet`把第11.3节中的每个序数映射到它在`ZFSet`中的冯·诺伊曼集合。最后两个例子说明，所得结果是第3章意义下的序数，并且它把序数的顺序转化为成员关系。因此，两种序数的定义是一致的。

::: check chk:stl-zfset
1. 画出两个预集，用树表示，它们给出`ZFSet`$\{\emptyset, \{\emptyset\}\}$。
2. 为什么`ZFSet`是商，而不是预集本身的类型？
3. `ZFSet.regularity`给出的是 ZFC 的哪一条公理？
:::
