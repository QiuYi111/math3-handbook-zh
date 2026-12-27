---
title: Lean中的对、函数与ω
---

第1.8节把公理表述为关于Mathlib中类型`ZFSet`的定理。本节展示本章中的构造：库拉托夫斯基对、积集、函数集，以及作为冯·诺依曼序数的自然数。与之前一样，不运行Lean也能阅读本节。所有示例代码都用Lean 4和Mathlib验证过。

## 配对与乘积

```lean
example (a b : ZFSet) : ZFSet.pair a b = {{a}, {a, b}} :=
  rfl

example (a b c d : ZFSet) : ZFSet.pair a b = ZFSet.pair c d ↔ a = c ∧ b = d :=
  ZFSet.pair_inj

example (A B z : ZFSet) : z ∈ ZFSet.prod A B ↔ ∃ a ∈ A, ∃ b ∈ B, z = ZFSet.pair a b :=
  ZFSet.mem_prod

example (A B : ZFSet) :
    ZFSet.prod A B = ZFSet.pairSep (fun _ _ => True) A B :=
  rfl
```

第一行说明，Mathlib的对是@def:zrel-kuratowski-pair中的库拉托夫斯基对。证明`rfl`表示两边按定义相等，无需再证。第二行是@thm:zrel-pair。第三行说明，`ZFSet.prod A B`的元素是第一个坐标在`A`中、第二个坐标在`B`中的有序对，如@def:zrel-product所示。

最后一行说明了 Mathlib 如何构造乘积：集合`ZFSet.pairSep p A B`是$\{(a, b) : a \in A, b \in B, p(a, b)\}$，而 Mathlib 通过从`ZFSet.powerset (ZFSet.powerset (A ∪ B))`（即$\mathcal{P}(\mathcal{P}(A \cup B))$）中分离出元素来定义它，这是@prop:zrel-product-set的证明，乘积就是性质`p`始终成立的情形。

## 函数

```lean
example (A B f : ZFSet) :
    f ∈ ZFSet.funs A B ↔ f ⊆ ZFSet.prod A B ∧ ∀ z ∈ A, ∃! w, ZFSet.pair z w ∈ f :=
  ZFSet.mem_funs

example (A B : ZFSet) : ZFSet.funs A B = ZFSet.sep (ZFSet.IsFunc A B) (ZFSet.powerset (ZFSet.prod A B)) :=
  rfl

example (B : ZFSet) : (∅ : ZFSet) ∈ ZFSet.funs ∅ B := by
  rw [ZFSet.mem_funs]
  constructor
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
```

集合`ZFSet.funs A B`是$B^A$。第一段代码说明，它的元素是$A \times B$的子集`f`，其中每个`z ∈ A`都恰好有一个`w`满足$(z, w) \in f$。这就是@def:zrel-function，其中指明了定义域和值域。该性质是`ZFSet.IsFunc A B f`。第二行说明`ZFSet.funs A B`是用它从$\mathcal{P}(A \times B)$中分离出来的，正如@prop:zrel-functions-set的证明中那样。

第三段代码是@ex:zrel-small-exponents的第2部分：空集是从$\emptyset$到$B$的函数。证明是一段简短的策略证明。`rw`把成员关系换成性质`IsFunc`，`constructor`把它分成两部分。每一部分都是关于$\emptyset$的元素`z`的陈述，而`ZFSet.notMem_empty z`说明其中没有这样的元素。

## 自然数

Mathlib有一个序数类型`Ordinal`，第三章会研究它；还有一个映射`Ordinal.toZFSet`，把每个序数映到它的冯·诺依曼集合。在自然数上，它给出第2.4节的集合。

```lean
example : Ordinal.toZFSet 0 = ∅ :=
  Ordinal.toZFSet_zero

example : Ordinal.toZFSet 1 = {∅} := by
  rw [show (1 : Ordinal) = 0 + 1 by simp, Ordinal.toZFSet_add_one, Ordinal.toZFSet_zero]
  rfl

example (o : Ordinal) : Ordinal.toZFSet (o + 1) = insert o.toZFSet o.toZFSet :=
  Ordinal.toZFSet_add_one o

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ZFSet.IsOrdinal (Ordinal.toZFSet 3) :=
  ZFSet.isOrdinal_toZFSet 3

example : (Ordinal.toZFSet 3).IsTransitive :=
  (ZFSet.isOrdinal_toZFSet 3).isTransitive
```

前三行是自然数的定义：$0 = \emptyset$，$1 = \{\emptyset\}$，以及$o + 1$的集合是`insert o o`，即$o \cup \{o\} = S(o)$。对$1$的证明先把$1$改写为$0 + 1$，再用前面两行。第四行是@prop:zrel-order-membership的第1部分，对所有序数成立：$a < b$当且仅当$a$的集合是$b$的集合的元素。

最后两行说明，集合$3 = \{0, 1, 2\}$在Mathlib的`ZFSet.IsOrdinal`意义下是序数，因此它是传递的，正如@prop:zrel-nat-transitive所述。第三章定义序数，它的Lean部分完整展示了`ZFSet.IsOrdinal`。第1.8节的集合`ZFSet.omega`是$\omega$，也就是这些自然数的集合。

::: check chk:zrel-lean
1. 写出Lean语句：$(a, b) \in A \times B$当且仅当$a \in A$且$b \in B$。Mathlib把它证为`ZFSet.pair_mem_prod`。
2. 除幂集公理外，定义`ZFSet.funs`还用了第一章的哪个公理？
3. 把`Ordinal.toZFSet 2`只用`∅`和花括号写出来，它等于什么？
:::
