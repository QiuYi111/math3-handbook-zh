---
title: 本章小结
---

- 集合`s : Set α`是类型`α`（@def:sfq-set-as-predicate）上的谓词，而`x ∈ s`是该谓词在`x`处的值。先用`ext`证明集合的等式，再用`rintro`和匿名构造子，或者用`simp`和`tauto`。
- 像`f '' s`和原像`f ⁻¹' t`是由`∃`和以`f x`为成员关系定义的集合。模式`⟨x, hx, rfl⟩`拆开并重新构造像中的成员关系（@thm:sfq-image-preimage）。
- `Function.Injective`、`Function.Surjective`和`Function.Bijective`是命题。`Equiv`（@def:sfq-equiv）是数据：一个映射、它的逆映射和两个证明。双射只有借助`Classical.choice`（@thm:sfq-bijective-equiv）才给出`Equiv`，其结果为`noncomputable`。
- `Finset`（@def:sfq-finset）是不含重复的多重集，而多重集是列表的商。有限集可以计算，并带有和、大小和鸽巢原理（@prop:sfq-pigeonhole）。`Fintype`是带有一个由全部元素组成的有限集的类型，而`Set.Finite`是一个命题。
- 集合通过强制转换`↥s`变成类型，其中的项是值与成员证明的配对。用`Set.InjOn`和`Set.MapsTo`陈述集合上的性质，在需要类型的地方使用子类型。
- 一个setoid（@def:sfq-setoid）给出带有`Quotient.mk`和`Quotient.sound`的商类型（@def:sfq-quotient-type）。商类型上的函数是一个提升（@def:sfq-quotient-lift），Lean要求证明它是良定义的。提升是唯一在各等价类上取这些值的映射（@thm:sfq-lift）。
- 函数外延性（@def:sfq-funext）是Lean中的一个定理，由`Quot.sound`（@prop:sfq-funext-from-quot）证明。命题外延性（@def:sfq-propext）是公理`propext`。`Set.ext`两者都用到了。
