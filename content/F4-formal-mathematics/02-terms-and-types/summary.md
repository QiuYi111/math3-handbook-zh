---
title: 本章小结
---

- Lean 中每个项都有一个类型，`#check`会显示它（@def:typ-typed-term）。类型不是集合：`3 : ℕ`是一个判断，不是命题。不同类型的数字字面量是不同的项，强制转换`↑`把一个项移到另一个类型。
- 类型为`α → β`的函数写作`fun x => t`，通过将其置于参数前进行应用（@def:typ-function-type）。有两个参数的函数类型为`α → β → γ`，读作`α → (β → γ)`。
- 在依赖函数类型`(x : α) → β x`中，值的类型依赖于参数（@def:typ-dependent-function-type）。`∀ x, P x`就是这样的类型，其值是证明。花括号中的参数是隐式的，Lean 通过合一推断它们。
- 类型存在于宇宙中：`Prop : Type`、`Type : Type 1`，以此类推（@def:typ-universe）。不存在包含所有类型的类型，因为具有`U : U`的类型理论是不一致的（@prop:typ-no-type-in-type）。
- 命题是`Prop`中的类型，其证明是该类型的项（@def:typ-propositions-as-types）。蕴含和`∀`是函数类型，`∧`和`∃`是积类型，`∨`有两个构造器，`False`没有构造器，而`¬p`是`p → False`。同一命题的任意两个证明都相等（@prop:typ-proof-irrelevance）。
- 检查一个证明就是通过每种项形式的一条规则来计算一个项的类型（@alg:typ-type-check）。
- 归纳类型由其构造器给出，它的项是构造器构成的有限树（@def:typ-inductive-type）。`ℕ`、`List`、`Option`、`Or`、`And`、`False`、`Exists`和`Eq`都是归纳类型。从这些类型出发的函数按情况定义。
- 归纳类型的递归器给出它能定义的所有结构递归（@def:typ-recursor）。对`ℕ`而言，它就是 F1 的递归定理，并且它给出的函数是唯一的（@thm:typ-nat-rec）。对`Prop`的递归就是归纳。非结构递归需要一个递减的测度。
- 两个项在计算使它们化为同一个项时是定义相等的，这时`rfl`证明它们的等式（@def:typ-definitional-equality）。`n + 0 = n`由计算成立，但`0 + n = n`需要归纳（@prop:typ-zero-add）。
