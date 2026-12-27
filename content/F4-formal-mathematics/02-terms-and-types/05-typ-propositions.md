---
title: 命题即类型
---

命题是`Prop`中的一种类型，而证明是该类型的一个项。本节用这种方式解读逻辑中的每个连接词。于是，逻辑规则变成了构造项的规则，检查一个证明变成了检查一个类型。

## 蕴涵是函数类型

$p \to q$的一个证明把$p$的一个证明变成$q$的一个证明。在 Lean 中，这就是一个函数，命题`p → q`是从`p`到`q`的函数类型。要使用这个证明，就应用它；要构造一个证明，就写一个`fun`。

```lean
example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
example (p q r : Prop) : (p → q) → (q → r) → p → r :=
  fun hpq hqr hp => hqr (hpq hp)
```

第一行是肯定前件式：应用`hpq hp`的类型是`q`。第二行是蕴涵的链式规则，它的证明是两个函数的复合。这里的箭头同时表示“蕴涵”和“函数”，Lean 并不区分这两种含义。

::: definition def:typ-propositions-as-types (命题即类型) {lean="none: a way to read the logic of Lean, not a declaration"}
**命题即类型**是这样一种解读：每个命题$p$是一个类型，$p$的证明是类型$p$的一个项。当这个类型有项时，该命题为真；当存在类型$p \to$`False`的项时，该命题为假。检查$p$的一个证明，就是检查某个项具有类型$p$。
:::

这种解读也叫 Curry-Howard 对应。Curry 在20世纪30年代就看出了它对蕴涵公理的对应，Howard 在1969年的一份手稿中把它推广到整个直觉主义逻辑 [@howard1980]。在 Lean 中，它不是两个系统之间的对应：只有一个系统，逻辑是其中的一部分。

## 连接词

每个连接词都是一种类型，有构造它的项的规则（*引入*）和使用它的项的规则（*消去*）。@fig:typ-connectives-table列出了它们。

::: figure fig:typ-connectives-table {fig=f4-typ-connectives-table width=1.0}
连接词作为类型。对于每个连接词，表格给出了它在 Lean 中的形式、证明它的项（引入）以及使用它的证明的方法（消去）。蕴涵和`∀`是函数类型，`∧`是二元组的类型。类型`∨`有两个构造子，类型`False`没有项。类型`¬p`就是`p → False`，`∃`是一个见证和一个证明的二元组的类型。
:::

$p \wedge q$的证明是一对证明：一个证明$p$，一个证明$q$。你可以用`And.intro hp hq`，或者用括号`⟨hp, hq⟩`来构造它；用`h.1`和`h.2`来拆开它。

```lean
#check @And.intro
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

```text
@And.intro : ∀ {a b : Prop}, a → b → a ∧ b
```

$p \vee q$的证明是带“左”标签的$p$的证明，或是带“右”标签的$q$的证明：`Or.inl hp`或`Or.inr hq`。要用它，你就在每种情况下给出目标的证明。这就是规则`Or.elim`，即 F1 中的分情况证明。

```lean
#check @Or.elim
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  h.elim (fun hp => Or.inr hp) (fun hq => Or.inl hq)
```

```text
@Or.elim : ∀ {a b c : Prop}, a ∨ b → (a → c) → (b → c) → c
```

命题`False`是一个没有项的类型，所以它没有证明。从`False`的一个证明可以推出任何结论：`False.elim h`的类型可以是任何你想要的类型。否定不是一种新的连接词。命题`¬p`定义为`p → False`，它是一个函数，把$p$的证明变成`False`的证明。

```lean
#print Not
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) (hp : p) (hnp : ¬p) : q := (hnp hp).elim
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun h => ⟨h.2, h.1⟩, fun h => ⟨h.2, h.1⟩⟩
```

```text
@[implicit_reducible] def Not : Prop → Prop :=
fun a => a → False
```

标签`@[implicit_reducible]`设定 Lean 展开这个定义有多容易，而不改变它的含义。从$p$证明$\neg\neg p$时，先取$\neg p$的一个证明`hnp`，再把它应用于`hp`。反过来，$\neg\neg p \to p$在本节的规则下无法证明，因为驶向`False`的函数里没有一个$p$的证明可以取出。Lean 用`Classical.em`（排中律）来证明它，而排中律可由选择公理推出（第3章）。等价`p ↔ q`是两个蕴涵构成的二元组。

$\exists x, P\,x$的证明是一个二元组，包含一个见证$a$和一个证明$P\,a$。要使用它，就在策略证明中用`match`或`obtain`从二元组中取出见证和证明。

```lean
example : ∃ n : ℕ, n + n = 6 := ⟨3, rfl⟩
example (P : ℕ → Prop) (h : ∃ n, P n ∧ P (n + 1)) : ∃ n, P n :=
  match h with
  | ⟨n, hn, _⟩ => ⟨n, hn⟩
```

最后一个连接词是`∀`。`∀ x, P x`的证明是一个依赖函数（@sec:typ-dependent），通过应用来使用它。

## 策略构造项

F1 中的策略证明也会构造项。每个策略都加上项的一部分，最后 Lean 会按照命题检查整个项。命令`#print`打印出这个项。

```lean
theorem F4.and_swap (p q : Prop) (h : p ∧ q) : q ∧ p := by
  constructor
  · exact h.2
  · exact h.1

#print F4.and_swap
```

```text
theorem F4.and_swap : ∀ (p q : Prop), p ∧ q → q ∧ p :=
fun p q h => ⟨h.right, h.left⟩
```

策略`constructor`选择了`And.intro`，每个`exact`填入一个参数。第3章从这个角度研究策略。

## 证明无关性

一个类型`Type`可以有多个不同的项，而且这些差异很重要：`2 : ℕ`和`3 : ℕ`不是同一个数。一个命题也可以有多个证明，但在Lean中这些证明都相等。这称为**证明无关性**：对于`p : Prop`，任意两个项`h₁ h₂ : p`都相等。

::: proposition prop:typ-proof-irrelevance (证明无关性)
对每一个`p : Prop`和所有`h₁ h₂ : p`，都有`h₁ = h₂`。
:::

::: proof
证明是`rfl`。内核把同一命题的任意两个证明都看作同一个项，所以这个等式按定义成立。

```lean
example (p : Prop) (h₁ h₂ : p) : h₁ = h₂ := rfl
#check @proof_irrel
```

```text
@proof_irrel : ∀ {a : Prop} (h₁ h₂ : a), h₁ = h₂
```
:::

这条规则有用处。`Fin 3`的项由两部分组成：一个数，以及一个证明——证明这个数小于3。根据证明无关性，如果两个这样的数对中的数相等，那么无论证明是什么，这两个数对都相等。没有这条规则，`Fin 3`可能有超过三个项。

## 类型检查器

检查一个证明，就是计算一个项的类型，再把它和命题比较。对于由变量、`fun`和应用构成的项，计算遵循三条规则，每种形式对应一条。*上下文*$\Gamma$列出当前作用域内的变量及其类型。

::: algorithm alg:typ-type-check (检查简单项的类型)
1. 给定一个上下文$\Gamma$和一个项$t$
2. 如果$t$是变量$x$，返回$x$在$\Gamma$中的类型；如果$x$不在$\Gamma$中，就失败
3. 如果$t$是`fun (x : A) => b`
4. | 验证 $b$ 在 $\Gamma$ 中加上 $x : A$ 后的结果，并得到其类型 $B$
5. | 返回 $A \to B$
6. 如果$t$是应用$f\,u$
7. | 检查 $f$，并获得其类型 $F$；检查 $u$，并获得其类型 $A$
8. | 若$F$是$A \to B$对于此$A$，则返回$B$；否则失败
:::

程序`examples/F4/stlc`用 Go 语言实现这一点，处理这些简单类型：基本类型$p, q, r, \dots$、箭头、积$\times$和和$+$。对、投影、`inl`、`inr`和`case`的规则形式与此相同。上述三条规则就是下面这几行。

```go file=examples/F4/stlc/stlc.go region=fun-app
case "var": // a variable has the type that the context gives it
    if a, ok := g[t.Name]; ok {
        return a, nil
    }
    return nil, fmt.Errorf("unknown variable %s", t.Name)
case "fun": // fun (x : A) => body has type A -> B if body : B when x : A
    b, err := Check(g.with(t.Name, t.Ann), t.A)
    if err != nil {
        return nil, err
    }
    return Arrow(t.Ann, b), nil
case "app": // f u has type B if f : A -> B and u : A
    f, err := Check(g, t.A)
    if err != nil {
        return nil, err
    }
    u, err := Check(g, t.B)
    if err != nil {
        return nil, err
    }
    if f.Kind != "->" {
        return nil, fmt.Errorf("%s is not a function type", f)
    }
    if !Equal(f.Left, u) {
        return nil, fmt.Errorf("argument has type %s but %s is expected", u, f.Left)
    }
    return f.Right, nil
```

把基本类型看作命题，检查器就在由$\to$、$\wedge$和$\vee$构成的逻辑中检查证明。项`fun (x : p) => fun (y : q) => x`的类型是$p \to q \to p$，所以它是该重言式的证明。程序中的测试检查五个这样的证明和五个错误的项，每个错误项都会被拒绝，并给出一条消息。Lean 的内核做同样的工作，但支持的项形式更多，还支持宇宙和归纳类型。第3章说明内核检查什么。

::: check chk:typ-propositions
1. 给出一个类型为`(p → q) → ¬q → ¬p`的项。
2. `fun (h : p ∧ q) => h.1`的类型是什么？
3. 为什么`Prop`中没有任何项能区分同一命题的两个证明？
:::
