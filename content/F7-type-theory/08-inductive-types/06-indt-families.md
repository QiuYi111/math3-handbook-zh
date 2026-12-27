---
title: 归纳家族与结构
---

一个向量以其长度来确定其类型：`Vec α 3`是长度为3的列表的类型，而`cons`将一个属于`Vec α n`的向量转换为一个属于`Vec α (n + 1)`的向量。所有`n`的类型`Vec α n`一次性声明，长度作为索引。

::: definition def:indt-family (归纳族)
一个**归纳族**是声明 `inductive T (p⃗ : P⃗) : (ı⃗ : I⃗) → Sort u`，其构造函数返回 $T\,\vec{p}\,\vec{e}$，索引项 $\vec{e}$在不同构造函数之间可能不同。每个构造函数及每个递归参数中的参数 $\vec{p}$都相同。索引 $\vec{\imath}$可以取任意值，且 $T$不会出现在其中。
:::

::: lean def:indt-family
:::

一个参数对整个声明固定，而索引是构造函数所构建内容的一部分：在`Vec α n`中，类型`α`是参数，`n`是索引。@def:indt-positive已经支持索引，而@def:indt-recursor的构造方式在以下两处发生变化。动机接受索引$\mathrm{motive} : (\vec{\imath} : \vec{I}) \to T\,\vec{p}\,\vec{\imath} \to \mathrm{Sort}\,v$，每个分支以$\mathrm{motive}\,\vec{e}\,(c\,\vec{a})$结束，其中带有该构造函数给出的索引。对于`Vec`，`cons`的分支在程序和`#check @Vec.rec`中都是`(a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)`。@fig:indt-families绘制出这个族。

::: figure fig:indt-families {fig=f7-indt-families width=1.0}
`Vec α n`作为ℕ上的类型族。每个自然数$n$上方是类型`Vec α n`；`nil`属于`Vec α 0`，而`cons a`把每个类型送到下一个自然数上方的类型。
:::

除`Vec`外，本章还使用了两个族。`Fin n`包含小于`n`的自然数：`zero`属于`Fin (n + 1)`，而`succ`把`Fin n`送到`Fin (n + 1)`，因此`Fin 0`是空的。偶性谓词`Ev n`是一个命题族，有一个证明`Ev 0`，并从`Ev n`推进一步到`Ev (n + 2)`。Lean 自带的`Vector`是数组上的结构，Mathlib 的`Even n`定义为`∃ r, n = r + r`，因此本章声明了自己的版本：

```lean
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons (a : α) {n : Nat} (v : Vec α n) : Vec α (n + 1)
def Vec.head {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons a _ => a

inductive Fin' : Nat → Type where
  | zero {n : Nat} : Fin' (n + 1)
  | succ {n : Nat} (i : Fin' n) : Fin' (n + 1)
example : Fin' 0 → False := fun i => nomatch i

inductive Ev : Nat → Prop where
  | zero : Ev 0
  | add_two (n : Nat) (h : Ev n) : Ev (n + 2)
example : Ev 4 := .add_two 2 (.add_two 0 .zero)
theorem not_ev_one : ¬ Ev 1 := fun h => nomatch h
```

函数`Vec.head`没有`nil`的情形，因为`nil`的索引是`0`，而参数的索引是`n + 1`。由`nomatch`进行的证明同理：`Fin'`的构造函数都不会给出索引 0，`Ev`的构造函数都不会给出索引 1。每个证明背后都是一个在不可能索引处失效的动机：`Ev.rec`使用动机`fun k _ => k ≠ 1`时，需要$0 \ne 1$来证明`zero`，需要$n + 2 \ne 1$来证明`add_two n h`。`Ev`到`Prop`的递归器就是逻辑中的归纳规则。

## 结构

结构是一种只有一个构造函数、没有递归参数的归纳类型，其参数称为字段。

::: proposition prop:indt-projection (投影) {lean="none: this library has only the case of two components, not the general number of components"}
设`S`只有一个构造函数$\mathrm{mk} : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to S$，没有递归参数。对每个$j = 1, \dots, m$，依次定义
$$ \mathrm{proj}_j = \lambda s.\,S.\mathrm{rec}\,(\lambda a_1 \cdots a_m.\,a_j)\,s : (s : S) \to A_j[a_1 := \mathrm{proj}_1\,s, \dots, a_{j-1} := \mathrm{proj}_{j-1}\,s], $$
并使用动机$\lambda s.\,A_j[a_i := \mathrm{proj}_i\,s]$。那么这个定义的类型是$\mathrm{proj}_j\,(\mathrm{mk}\,\vec{a}) \to_\iota a_j$，且对每个$s : S$以$\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$结束。
:::

::: proof
对$j$归纳。情形$\lambda \vec{a}.\,a_j$的类型是$(\vec{a} : \vec{A}) \to A_j$，而递归器要求的是$(\vec{a} : \vec{A}) \to A_j[a_i := \mathrm{proj}_i\,(\mathrm{mk}\,\vec{a})]$。对于$i < j$，前面各步给出$\mathrm{proj}_i\,(\mathrm{mk}\,\vec{a}) \to_\iota a_i$，所以两个类型按定义相等，$\mathrm{proj}_j$具有其类型。它的ι步是$S.\mathrm{rec}\,(\lambda \vec{a}.\,a_j)\,(\mathrm{mk}\,\vec{a}) \to (\lambda \vec{a}.\,a_j)\,\vec{a} \to_\beta a_j$。对于最后一条结论，使用到命题的递归器，动机为$\lambda s.\,\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$。在$s = \mathrm{mk}\,\vec{a}$处，左边通过ι步归约为$\mathrm{mk}\,\vec{a}$，所以该情形由自反性证明了$\mathrm{mk}\,\vec{a} = \mathrm{mk}\,\vec{a}$。
:::

F4 中的结构类型就是这些类型。Lean 把投影视为原始操作：`#print Point.x`显示`fun self => self.1`，内核把`(Point.mk x y).1`归约为`x`，与上面的 ι 步一样。@prop:indt-projection的最后一条结论在 Lean 中按定义成立，这条规则称为结构的 eta 规则：

```lean
structure Point where
  x : Nat
  y : Nat
example (p : Point) : Point.mk p.x p.y = p := rfl
```
