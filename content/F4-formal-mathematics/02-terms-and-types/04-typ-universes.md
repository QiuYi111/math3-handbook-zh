---
title: 宇宙层级
---

每一项都有一个类型，而类型本身也是一个项。所以类型也有类型。本节说明类型的类型是什么，以及为什么不存在一个包含所有类型的类型。

## 类型的类型

`#check ℕ`在@sec:typ-terms中的答案是`ℕ : Type`。类型`Type`包含日常对象的类型：`ℕ`、`ℝ`、`Bool`、`List ℕ`、`ℕ → ℝ`。但`Type`也是一个项。

```lean
#check Type
#check Type 1
#check Prop
#check Type → Type
#check List
```

```text
Type : Type 1
Type 1 : Type 2
Prop : Type
Type → Type : Type 1
List.{u} (α : Type u) : Type u
```

::: definition def:typ-universe (宇宙) {lean="none: the universes Sort u are primitives of the type theory"}
一个**宇宙**是项为类型的类型。Lean 有宇宙`Sort u`，每个层级$u = 0, 1, 2, \dots$对应一个，并且`Sort u : Sort (u + 1)`。宇宙`Sort 0`写作`Prop`，`Sort (u + 1)`写作`Type u`，所以`Type`是`Type 0`，也就是`Sort 1`。
:::

@fig:typ-universe-ladder把宇宙画成一个堆叠。每个宇宙都是它上方宇宙中的一个项。函数类型`Type → Type`比`Type`高一层，因为它是以类型为参数的函数的类型。定义`List`接受任意宇宙`Type u`中的类型`α`，并给出同一宇宙中的类型；名称`u`是一个*宇宙变量*，`List.{u}`展示了这一点。

::: figure fig:typ-universe-ladder {fig=f4-typ-universe-ladder width=1.0}
Lean 的宇宙画成一叠带状层。每一层是一个宇宙，左边写着它的名称：`Prop`是`Sort 0`，`Type`是`Sort 1`，依此类推。带状层`Prop`包含命题`2 + 2 = 4`和`∀ n : ℕ, n + 0 = n`，它们的证明在下面。带状层`Type`包含`ℕ`、`ℝ`和`ℕ → ℝ`，项`3`和`2.5`在下面。每个层名都用虚线连到它上面那一层，上面那一层把该名称作为一个项包含在内。
:::

## 性质

最底层的宇宙`Prop`是**命题的类型**。它的项是命题，例如`2 + 2 = 4`、`∀ n : ℕ, n + 0 = n`和`False`。命题是一个类型，它的项就是它的证明。所以有三个层次：一个证明`h`，它所证明的命题`p`，以及`Prop`。

```lean
example : Prop := 2 + 2 = 4
example : 2 + 2 = 4 := rfl
#check (rfl : 2 + 2 = 4)
```

```text
rfl : 2 + 2 = 2 + 2
```

第一行给出了`Prop`的一个项，即命题。第二行给出了该命题的一个项，即证明。第三行显示`rfl`的类型是`2 + 2 = 2 + 2`，因为`rfl`证明了`a = a`；Lean 接受它作为`2 + 2 = 4`的证明，因为`4`和`2 + 2`计算出相同的值（@sec:typ-defeq）。下一节会用这种方式解读逻辑中的每个连接词。`Prop`与`Type`在两条规则上不同。值在`Prop`中的函数类型也在`Prop`中，无论它的参数来自哪里：`∀ α : Type, α = α`是一个命题，尽管它对所有类型进行量化。并且，同一命题的两个证明相等（@prop:typ-proof-irrelevance）。

## 没有包含所有类型的类型

为什么不设一个宇宙`Type`，使`Type : Type`成立？那样每个类型都会在它里面，堆叠就只有一层。马丁-洛夫1971年的第一种类型论就有这条规则。吉拉德在1972年证明了，这种理论因此是不一致的：存在一个类型为`False`的项。论证沿用了关于所有良序的全体所构成的类别的 Burali-Forti 悖论，它是罗素悖论的一个近亲，后者讨论的是所有不属于自身的集合所构成的集合。

::: proposition prop:typ-no-type-in-type (没有包含所有类型的类型) {lean="none: a fact about type theories, not a statement inside Lean"}
具有依赖函数类型以及满足`U : U`的宇宙`U`的类型论是不一致的：它有一个空类型的闭项。
:::

::: proof
F7 给出了证明。这个想法源自吉拉德，用胡肯斯 [@hurkens1995] 的简短形式表述如下。有了`U : U`，就可以构造出所有良基序的类型，用“是初始部分”这一关系来排序，并证明这个序本身是良基的。于是它就成了自己的一个真初始部分，而这在良基序中是不可能的。每一步都是一个项，最后一步是一个类型为`False`的项。
:::

Lean 保留了层级的堆叠，而 Lean 中没有类型为`Type : Type`的项。试一下`example : Type := Type`，就会得到类型不匹配：`Type`的类型是`Type 1`，而不是`Type`。罗素在1908年遇到了同样的问题，他的答案也是类型层级 [@russell1908]。

这些层级在实际中代价很小。Mathlib 的大多数定义都把类型放在`Type u`中，用宇宙变量`u`，就像`List.{u}`那样，因此它们在每个层级上都能用。你很少需要自己写出层级。

::: check chk:typ-universes
1. `ℕ → Prop`、`Prop → Prop`和`Type → Prop`的类型是什么？
2. `∀ α : Type, α → α`是`Prop`的项还是`Type 1`的项？那么`(α : Type) → α → α`呢？
3. Lean 为什么拒绝`example : Type := Type`？
:::
