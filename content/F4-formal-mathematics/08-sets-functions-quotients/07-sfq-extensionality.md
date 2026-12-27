---
title: 外延性
---

在F1中，两个函数如果在每一点上取值相同，就是相等的（@prop:fun-equal-functions）；两个互相蕴含的命题是等价的。在类型论中，这两个事实都不是自动成立的：只有当两个项归约到同一个项时，它们才通过计算相等；而两个取相同值的函数可能是不同的项。本节介绍弥合这一差距的两个原理，以及Lean为什么有它们。

## 函数外延性

项`fun x : ℕ => 0 + x`和`fun x => x`在每一个数上取值相同，但它们并不通过计算相等。如@sec:typ-defeq所示，`ℕ`的加法对其第二个参数递归，所以当`x`是变量时，`0 + x`不会化简：

```text
example : (fun x : ℕ => 0 + x) = (fun x => x) := rfl
```

```text
error: Type mismatch
  rfl
has type
  ?m.11 = ?m.11
but is expected to have type
  (fun x => 0 + x) = fun x => x
```

::: definition def:sfq-funext (函数外延性) {lean="none: the theorem funext of Lean core, printed below"}
**函数外延性**是这样的原理：两个函数`f g : (x : α) → β x`相等，只要`f x = g x`对每个`x : α`成立。
:::

在Lean中，它是定理`funext`，而策略`funext x`应用它：

```lean
example : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
```

在`funext x`之后，目标是`0 + x = x`，其中`x`是单个变量；`simp`用引理`zero_add`证明它。@fig:sfq-funext展示了这两个项及其取值。

::: figure fig:sfq-funext {fig=f4-sfq-funext width=1.0}
两个项和一个函数。项`fun x => 0 + x`和`fun x => x`不同，`rfl`不能证明它们相等。它们在每个数上的取值表一致，`funext`由此得出这两个项相等。
:::

在许多类型理论中，函数扩展性是一个公理。在 Lean 中，它是一个定理，其证明使用了第 8.6 节的商类型：

```lean
#print funext
```

```text
theorem funext.{u, v} : ∀ {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}, (∀ (x : α), f x = g x) → f = g :=
fun {α} {β} {f g} h =>
  let eqv := fun f g => ∀ (x : α), f x = g x;
  let extfunApp := fun f x => f.liftOn (fun f => f x) fun x_1 x_2 h => h x;
  congrArg extfunApp (Quot.sound h)
```

::: proposition prop:sfq-funext-from-quot (由商类型得到函数外延性)
`Quot.sound`以及`Quot.lift`的计算规则证明了函数扩展性。
:::

::: proof
`f` 与 `g` 在每个点上都相等。设 `r` 为“在每个点上相等”的函数类型上的关系，并构造商类型 `Quot r`。通过 `app q x = Quot.lift (fun h => h x) _ q` 定义 `app : Quot r → (x : α) → β x`。提升是被允许的，因为相关的函数在 `x` 处具有相同的值。根据计算规则，`app (Quot.mk r f) = fun x => f x`，Lean 通过计算（规则 η）将该项与 `f` 视为相等。同样地，`app (Quot.mk r g)` 等于 `g`。现在，`Quot.sound` 给出 `Quot.mk r f = Quot.mk r g`，因为 `f` 与 `g` 相关，因此两边的 `app` 给出 `f = g`。∎
:::

证明使用了`Quot.sound`，且未使用其他公理。因此，一个使用`funext`的定理的`#print axioms`会列出`Quot.sound`，就像第8.6节中的`F4.lift_unique`一样。@exr:sfq-funext要求在Lean中给出证明。

## 命题外延性

第二个原理是关于命题的。

::: definition def:sfq-propext (命题外延性) {lean="none: the axiom propext of Lean core, checked by #check in Section 3.7"}
**命题外延性**是这样的原理：两个命题`a b : Prop`若满足`a ↔ b`，则相等：`a = b`。
:::

在Lean中，它是公理`propext`，即第3.7节三条公理中的第一条。有了它，可以在任何上下文中用等价的命题替换另一个命题：

```lean
theorem F4.and_true' (p : Prop) : (p ∧ True) = p :=
  propext ⟨fun h => h.1, fun h => ⟨h, trivial⟩⟩
```

策略`rw`在用等价式重写时使用`propext`。在下面的例子中，`not_lt`就是命题`¬ a < b ↔ b ≤ a`：

```lean
theorem F4.rw_iff (a b : ℕ) (h : b ≤ a) : ¬ a < b := by
  rw [not_lt]
  exact h

#print axioms F4.rw_iff
```

```text
'F4.rw_iff' depends on axioms: [propext]
```

第8.1节中`Set.ext`的证明用了这两个原理。两个成员相同的集合，其谓词在每个`x`处都相差一个`↔`。`propext`把每个`↔`换成`=`，而`funext`把每个点上的等式变成谓词的等式。由于`Set`是只有一个字段的结构，两个集合相等。`#print axioms Set.ext`列出的正是这两条公理。

## 为什么这两个原理不是免费的

在第2章的无公理类型论中，函数外延性不可证明。在马丁-洛夫的内涵类型论@martinlof1984中也是如此。该理论存在模型，其中两个取值相同的函数并不相等。所以每个证明助手都必须做出选择。Lean 在内核中加入带`Quot.sound`的商类型，于是函数外延性随之成立。其他系统把函数外延性作为公理加入，或者采用一种出于其他原因能证明它的理论。

代价是失去可计算性。使用了`Quot.sound`或`propext`的等式证明无法归约到`rfl`，所以在极少数情况下，`decide`和`#reduce`遇到这样的证明会卡住。对数学而言，这个代价很小，Mathlib 到处都在使用这两个原理。例如，`Equiv.ext`由两个等价在映射上的取值证明它们相等，对映射用`funext`，对证明用证明无关性。

::: check chk:sfq-extensionality
1. 为什么`rfl`能证明`(fun x : ℕ => x + 0) = (fun x => x)`却不能证明`(fun x : ℕ => 0 + x) = (fun x => x)`？
2. 一个定理的证明使用了`funext`且没有其他公理，`#print axioms`会列出哪些公理？
3. `Set.ext`的证明如何使用了`propext`？
:::
