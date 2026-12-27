---
title: 证明无关性与子单例消去
---

兰兰保持证明无关性，并将这一特性融入转换机制。本节陈述该规则，找出可能消解为每种类型的命题，并说明`∃`隐藏了其证物。

## 转换中的无关性

Lean 的转换检查有一条查看类型的规则：若`p : Prop`且`h₁ h₂ : p`，则`h₁ ≡ h₂`。这条规则是**定义性证明无关性**。F4 把证明无关性陈述为定理（@prop:typ-proof-irrelevance）；在 Lean 中，它由`rfl`成立。

::: proposition prop:univ-irrelevance (在 Lean 中的证明无关性)
1. 如果 `p : Prop` 且 `h₁ h₂ : p`，那么 `rfl : h₁ = h₂`。定理 `proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂` 表述了这一点。
2. 对于类`Subsingleton α`的每个类型`α`，有`Subsingleton.elim : ∀ (a b : α), a = b`；每个命题都属于这个类。
:::

::: proof
第一部分，`rfl : h₁ = h₁`，类型`h₁ = h₁`根据规则定义等于`h₁ = h₂`，因此转换规则得出`rfl : h₁ = h₂`。第二部分，类`Subsingleton α`包含一个字段，即任意两个`α`项相等的证明，且`Subsingleton.elim`返回该字段。对于命题`p`，第一部分提供了该字段。
:::

::: lean prop:univ-irrelevance
:::

对于`Eq`，该规则使`a = a`的每一个证明等于`rfl`，沿其传递毫无影响（@exr:univ-subsingleton-proof）。第11章再次提及这一规则，类型论称之为K。

## 哪些命题可以消去到 Type

::: definition def:univ-subsingleton-elim (子单例消去)
在`Prop`（@def:indt-declaration）中的归纳声明，若不属于互递归块，且没有构造子，或只有一个构造子且其参数全是证明或索引，则允许**子单例消去**。这里，证明是其类型为命题的参数，索引是构造子结果类型的索引之一。Lean 为这样的命题提供递归子，其动机指向`Sort u`，对每一层级`u`都如此。其他所有归纳命题只得到动机指向`Prop`的递归子。
:::

::: lean def:univ-subsingleton-elim
:::

所以`False`（没有构造子）、`True`、`And`（两个证明）、`Eq`（没有参数）和`Acc`允许大消去。对于`Acc.intro (x : α) (h : ∀ y, r y x → Acc r y) : Acc r x`，参数`x`是结果的索引，`h`是证明。这正是@prop:indt-acc用来按良基递归定义函数的大消去。`Or`有两个构造子。在`Exists.intro (w : α) (h : p w)`中，见证`w`是数据，不是索引，因为`Exists p`没有索引。@fig:univ-elimination给出了表格。

::: figure fig:univ-elimination {fig=f7-univ-elimination width=1.0}
哪些归纳命题可以消去到`Type`。每行给出一个命题、它的构造子数、构造子参数中属于数据而非索引的部分，以及结论。前五行（蓝色）可以消去到任何泛型。后四行（橙色）只能消去到`Prop`。
:::

::: theorem thm:univ-subsingleton (子单例消去是安全的) {lean="none: the terms and the definitional equality of inductive propositions are not defined in Lean"}
一个归纳命题$T$允许子单例消去，且有一个构造函数$c$。如果$c\,\vec{a}$和$c\,\vec{b}$具有相同的类型$T\,\vec{p}\,\vec{\imath}$，那么对每个$k$都有$a_k \equiv b_k$。因此，$T.\mathrm{rec}\,\vec{f}\,(c\,\vec{a})$和$T.\mathrm{rec}\,\vec{f}\,(c\,\vec{b})$的ι-约简是定义相等的。
:::

::: proof
我们通过对$k$的归纳证明$a_k \equiv b_k$。如果$a_k$是一个证明，那么它的类型是代入$a_1, \dots, a_{k-1}$后第$k$个参数的类型，而$b_k$的类型代入$b_1, \dots, b_{k-1}$后相同。这些类型由归纳假设相等，所以由无关性得$a_k \equiv b_k$。否则$a_k$是结果的第$j$个索引，所以$c\,\vec{a}$的类型的第$j$个索引是$a_k$，而$c\,\vec{b}$的是$b_k$。两个类型都是$T\,\vec{p}\,\vec{\imath}$，所以$a_k \equiv \imath_j \equiv b_k$。这里我们用到：当应用相等时，常量$T$的参数相等；对正规形这由 Church–Rosser 定理成立。ι 归约结果是$f\,\vec{a}$，随后对每个递归参数各作一次递归调用（@def:indt-recursor）。$\vec{a}$的每一段都等于$\vec{b}$的对应段，所以归约结果相等。
:::

无关性导致$c\,\vec{a} \equiv c\,\vec{b}$，定理指出归纳子项一致。对于`Or`，@thm:univ-no-large-or中的两个归约分别是`true`和`false`，且这种一致性不成立。该条件是一种语法检验，因此会拒绝一些安全的声明。`Ev n`对每个`n`至多有一个证明，但它有两个构造函数，而Lean不支持其大消去。`Acc`的大消去也有代价：在定义性证明无关性的前提下，它使Lean的转换变得不可判定[@carneiro2019]。

这一检验是`LargeElim`，位于`examples/F7/univ`，作用于`examples/F7/indt`中的声明：

::: algorithm alg:univ-subsingleton (子单例检验)
输入：一个归纳声明。输出：它是否可以消去到任何泛型，以及理由。

1. 如果声明不在`Prop`中，回答“是”。
2. 若没有构造子，回答“是”。若有两个或更多构造子，回答“否”。
3. 对唯一构造子的每个参数：若其类型是命题，继续；若它是结果的某个索引，继续；否则回答“否”，并指出该参数。
4. 回答“是”。
:::

::: lean alg:univ-subsingleton
:::

第3步是`LargeElim`的循环。当参数类型的头部属于`props`时，该参数算作证明：其类型的参数最终以`Prop`结尾，或类型为`True`、`False`或`Eq`。

```go file=examples/F7/univ/subsingleton.go region=univ-subsingleton
args, res := d.Args(d.Ctors[0])
idx := res.Args[len(d.Params):]
for _, a := range args {
    if _, r := indt.Spine(a.Ty); props[r.Head] {
        continue // a proof: its type is a proposition
    }
    if !occursIn(a.Name, idx) {
        return false, fmt.Sprintf("the argument %s : %s is data, not an index", a.Name, a.Ty)
    }
}
return true, "one constructor, every argument a proof or an index"
```

`univ -sub`打印

```text
True      every sort  one constructor, every argument a proof or an index
False     every sort  no constructor
Eq        every sort  one constructor, every argument a proof or an index
And       every sort  one constructor, every argument a proof or an index
Acc       every sort  one constructor, every argument a proof or an index
Or        Prop only   2 constructors
Exists    Prop only   the argument w : α is data, not an index
Nonempty  Prop only   the argument val : α is data, not an index
Ev        Prop only   2 constructors
```

Lean 对每一行都一致：`True.rec`、`False.rec`、`Eq.rec`、`And.rec`和`Acc.rec`的动机落入`Sort u_1`，其余四个的动机落入`Prop`。

## Exists 被截断

::: proposition prop:univ-exists-truncated (Exists 隐藏它的见证)
设 `α : Sort u`、`p : α → Prop` 和 `β : Sort v`。每一个 `f : (∃ x, p x) → β` 都满足 `f h₁ ≡ f h₂`，对所有 `h₁ h₂ : ∃ x, p x` 成立。因此，若 `p a` 和 `p b` 在 `a ≠ b` 下成立，则不存在函数 `w : (∃ x, p x) → α` 使得 `w ⟨x, h⟩ = x` 对每个 `x` 和 `h : p x` 成立。
:::

::: proof
类型`∃ x, p x`是命题，因此由无关性有`h₁ ≡ h₂`，由同余得`f h₁ ≡ f h₂`。如果`w`存在，那么`a = w ⟨a, h_a⟩`、`w ⟨a, h_a⟩ ≡ w ⟨b, h_b⟩`和`w ⟨b, h_b⟩ = b`，所以`a = b`。
:::

::: lean prop:univ-exists-truncated
:::

所以`∃ x, p x`记录见证存在，而 Lean 中没有任何项读回这个见证。它是子类型`{x // p x}`截断为命题的结果，而`Nonempty α`是`α`的截断。第12章的公理`Classical.choice : Nonempty α → α`是唯一回去的路。

::: check chk:univ-irrelevance
1. `Nonempty α`允许子单例消去吗？这对从`Nonempty α`到`α`的函数意味着什么？
2. 设 `f : (∃ n : ℕ, n > 3) → ℕ`，其中包含 `h₄ : 4 > 3` 和 `h₅ : 5 > 3`。@prop:univ-exists-truncated 对 `f ⟨4, h₄⟩` 和 `f ⟨5, h₅⟩` 说了什么？
:::
