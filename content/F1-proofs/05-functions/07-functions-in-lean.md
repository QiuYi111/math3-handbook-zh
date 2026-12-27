---
title: Lean 中的函数
---

本节展示证明助手 Lean 及其库 Mathlib 如何表示本章的内容。阅读时无需运行 Lean。每段代码都很短，正文会解释每一行。第12章会再次使用 Lean，写更长的证明。

## 函数的类型

在 Lean 中，每个对象都有一个类型，如同@sec:russell-paradox所示。自然数构成类型`ℕ`，实数构成类型`ℝ`。对于两个类型`α`和`β`，从`α`到`β`的函数构成一个新类型，记作`α → β`。所以，函数和数一样，也有类型。Lean 用单词`fun`来写一条规则，并把参数直接写在函数后面（不加括号）来应用函数：

```lean
def double : ℕ → ℕ := fun n => 2 * n

#eval double 7          -- 14
#eval (fun n : ℕ => n ^ 2) 7   -- 49
```

第一行定义了一个从`ℕ`到`ℕ`的函数`double`，其规则为$n \mapsto 2n$。第`#eval double 7`行要求Lean计算$\operatorname{double}(7)$。`--`之后的文字是给读者的注释。

由于 Lean 中每个函数都有类型`α → β`，所以每个函数都有定义域和陪域（codomain），正如@def:function所要求的。Lean 中的函数是全定义的：它在定义域中的每个元素上都有值。例如，Lean 定义了`ℕ`上的减法，使其结果永不超出`ℕ`，而`2 - 5`给出`0`。这不是整数的减法，@ex:fun-not-functions解释了原因：在$\mathbb{N}$上，通常的规则$x \mapsto x - 5$在$\mathbb{N}$中当$x = 2$时没有值。

复合的符号是`∘`，复合的次序与@def:composition中相同：从`(g ∘ f) x`读出`g (f x)`。恒等函数记作`id`。

## Mathlib 中的单射与满射

Mathlib 对@sec:injective-surjective的性质几乎逐字定义。简化后，这些定义如下：

```lean
def Function.Injective (f : α → β) : Prop :=
  ∀ a₁ a₂, f a₁ = f a₂ → a₁ = a₂

def Function.Surjective (f : α → β) : Prop :=
  ∀ b, ∃ a, f a = b

def Function.Bijective (f : α → β) : Prop :=
  Function.Injective f ∧ Function.Surjective f
```

类型`Prop`是命题的类型。所以，`Function.Injective f`是关于`f`的一个命题；证明它，就是证明“对所有`a₁`和`a₂`，若`f a₁ = f a₂`，则`a₁ = a₂`”。符号`∀`、`∃`、`→`和`∧`分别是第1章和第2章中的“对所有”、“存在”、“蕴含”和“且”。

下面是函数`double`是单射的一个证明：

```lean
example : Function.Injective double := by
  intro a b h
  have h2 : 2 * a = 2 * b := h
  omega
```

`by`这个词开启了一种证明策略。每一种策略都是一步，Lean 会显示每一步前后的目标。战术 `intro a b h`是《@sec:injective-surjective》中每一个关于单射性的证明的第一行：“设 $a$ 和 $b$ 是自然数，且满足 $\operatorname{double}(a) = \operatorname{double}(b)$。” 假设 `h`表示 `double a = double b`。第 `have` 行将其重述为 `2 * a = 2 * b`，这正是 `double`的含义。随后，战术 `omega`完成了证明。它是一种用于整数和自然数线性方程与不等式的决策程序，能够推导出 $2a = 2b$ 蕴含 $a = b$。

## 多个单射的复合

现在我们在Lean中证明@prop:comp-injective。该命题是：对任意三种类型`α`、`β`、`γ`，以及任意函数`f : α → β`和`g : β → γ`：

```lean
example {α β γ : Type} (f : α → β) (g : β → γ)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (g ∘ f) := by
  intro a b h      -- h : (g ∘ f) a = (g ∘ f) b
  apply hf         -- goal: f a = f b
  apply hg         -- goal: g (f a) = g (f b)
  exact h
```

与@prop:comp-injective的证明逐行对比。

- `intro a b h`表示：设$a, b \in A$，满足$(g \circ f)(a) = (g \circ f)(b)$。
- 现在的目标是 `a = b`。假设 `hf`说 `f a = f b`蕴含 `a = b`。策略 `apply hf`是反向使用它：要证明 `a = b`，只需证明 `f a = f b`。
- 同样地，`apply hg`将目标`f a = f b`化为`g (f a) = g (f b)`。
- 这个目标就是假设`h`，因为由`∘`的定义，`(g ∘ f) a`就是`g (f a)`。策略`exact h`结束证明。

书中的证明向前推进，从$g(f(a)) = g(f(b))$到$f(a) = f(b)$，再到$a = b$。Lean 的证明则从目标$a = b$倒推回假设。两个方向都对，Lean 用户经常用`apply`从后往前做。Mathlib 把这个结果命名为`Function.Injective.comp`，所以实际上证明只有一行：`hg.comp hf`。Mathlib 也有用于@prop:comp-surjective的`Function.Surjective.comp`，而@exr:fun-lean-surjective-comp要你写出它的证明。

## 像、原像与逆

对于集合`S : Set α`，Mathlib 把它的像写作`f '' S`，把`T : Set β`的原像写作`f ⁻¹' T`。这些写法带有撇号，以便与函数作用于元素`f x`区分开。规则“$a \in f^{-1}(T)$表示$f(a) \in T$”按定义成立，Mathlib 称它为`Set.mem_preimage`。

左逆是一个陈述`Function.LeftInverse g f`，它表示`∀ x, g (f x) = x`。@prop:left-inverse-injective的第一部分就是引理`Function.LeftInverse.injective`。@thm:bijective-iff-inverse是`Function.bijective_iff_has_inverse`。Mathlib 还能为单射构造函数中的左逆，如@sec:inverse-functions所示。这个构造是`Function.invFun`，它用选择公理来选取元素。

::: check chk:fun-lean
1. 函数`fun n : ℕ => n + 1`的类型是什么？`#eval (fun n : ℕ => n + 1) 4`会打印什么？
2. 在 Lean 中写出命题“从$\mathbb{N}$到$\mathbb{N}$的函数$n \mapsto n + 1$是单射的”，用`Function.Injective`表示。
3. 在单射复合的证明中，如果从目标`a = b`开始，执行`apply hf`之后的目标是什么？
:::
