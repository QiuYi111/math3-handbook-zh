---
title: 单射、满射与等价
---

在 Lean 中，函数是一个类型 `α → β` 的项，如第一章所述。本节陈述了 Lean 中 F1 第 5.4 节的性质，然后介绍结构 `Equiv`，F1 第 10.9 节曾使用该结构将双射作为数据表示。新的要点是从双射函数到 `Equiv` 的步骤：这需要选择公理。

## 三个性质

Mathlib 在命名空间 `Function`中定义了三个性质：

```lean
#print Function.Injective
#print Function.Surjective
#print Function.Bijective
```

```text
def Function.Injective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ ⦃a₁ a₂ : α⦄, f a₁ = f a₂ → a₁ = a₂
def Function.Surjective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ (b : β), ∃ a, f a = b
def Function.Bijective.{u₁, u₂} : {α : Sort u₁} → {β : Sort u₂} → (α → β) → Prop :=
fun {α} {β} f => Function.Injective f ∧ Function.Surjective f
```

它们是 F1 中的@def:injective、@def:surjective和@def:bijective。括号`⦃a₁ a₂⦄`使两个参数成为严格的隐式参数：只有当等式`f a₁ = f a₂`的证明能随之给出时，Lean 才会填入它们。因此，对于`hf : Function.Injective f`和`h : f x = f y`，项`hf h`证明了`x = y`。

这里是 F1 中的@prop:comp-injective：单射函数的复合仍是单射。

```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (f ∘ g) := by
  intro a₁ a₂ h
  exact hg (hf h)
```

假设`h : (f ∘ g) a₁ = (f ∘ g) a₂`根据定义就是`f (g a₁) = f (g a₂)`。于是`hf h : g a₁ = g a₂`，而对它应用`hg`得到`a₁ = a₂`。Mathlib 把这个引理称为`Function.Injective.comp`。

要证明具体映射是单射，先假设等式成立，再求解。要证明满射，就指出对应的输入，正如 F1 在@ex:fun-surjective-linear中所做的那样：

```lean
example : Function.Injective (fun x : ℤ => x + 1) := by
  intro a b h
  simpa using h

example : Function.Surjective (fun x : ℤ => x + 1) := by
  intro b
  exact ⟨b - 1, by simp⟩

example : ¬ Function.Surjective (fun n : ℕ => n + 1) := by
  intro h
  obtain ⟨n, hn⟩ := h 0
  simp at hn
```

在上一个证明中，`h 0`给出一个`n`，使得`n + 1 = 0`成立，而`simp`知道这个等式在`ℕ`中不成立。同一个映射在`ℤ`上是满射，在`ℕ`上不是：映射的类型是命题的一部分，正如 F1 的@pit:fun-domain-codomain-matter所说。

## 等价

证明`Function.Bijective f`说明每个`b`都有输入，但没有把输入作为一个函数给出。Mathlib 把双射保存为一个结构，其中包含两个方向。

::: definition def:sfq-equiv (打包的双射) {lean="none: the structure Equiv of Mathlib, printed below"}
对于类型`α`和`β`，一个**打包的双射**`e : α ≃ β`是结构`Equiv α β`的一个项。它包含一个映射`e.toFun : α → β`、一个映射`e.invFun : β → α`，以及证明`left_inv`和`right_inv`，说明每个映射都能撤销另一个映射的作用。
:::

```lean
#print Equiv
```

```text
structure Equiv.{u_1, u_2} (α : Sort u_1) (β : Sort u_2) : Sort (max (max 1 u_1) u_2)
number of parameters: 2
fields:
  Equiv.toFun : α → β
  Equiv.invFun : β → α
  Equiv.left_inv : Function.LeftInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
  Equiv.right_inv : Function.RightInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
constructor:
  Equiv.mk.{u_1, u_2} {α : Sort u_1} {β : Sort u_2} (toFun : α → β) (invFun : β → α)
    (left_inv : Function.LeftInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl)
    (right_inv : Function.RightInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl) :
    α ≃ β
```

`:=`之后的字段有默认证明：如果省略它们，Lean 会尝试用`rfl`。

```lean
def F4.shift : ℤ ≃ ℤ where
  toFun x := x + 1
  invFun x := x - 1
  left_inv x := by simp
  right_inv x := by simp

#eval F4.shift 5
#eval F4.shift.symm 5
#eval (F4.shift.trans F4.shift) 5
```

```text
6
4
7
```

一个`Equiv`可以自动转换为函数，所以`F4.shift 5`作用于`toFun`。逆映射是`F4.shift.symm`，而`F4.shift.trans F4.shift`是复合。@fig:sfq-equiv画出了两个映射和两个证明。

::: figure fig:sfq-equiv {fig=f4-sfq-equiv width=1.0}
等价`F4.shift : ℤ ≃ ℤ`。实线箭头是`toFun`，它加 1；虚线箭头是`invFun`，它减 1。字段`left_inv`说明先向右再返回会回到起点，`right_inv`说明先返回再向右也一样。
:::

一个`Equiv`是数据，不是命题。`α ≃ β`的两个项可以不同：`ℤ ≃ ℤ`包含恒等、平移和取负，它们都是不同的等价。引理`Equiv.ext`说明：如果两个等价的映射`toFun`在每一点上都相等，那么这两个等价相等。

## 从双射到等价

F1 证明了@thm:bijective-iff-inverse：一个函数是双射，当且仅当它有逆映射。在 Lean 中，从逆映射到双射的方向是对给定映射的证明。另一个方向必须构造出逆映射。

::: theorem thm:sfq-bijective-equiv (双射给出一个等价)
设`f : α → β`是双射。则存在一个`e : α ≃ β`，使得对所有`a`都有`e a = f a`。
:::

::: proof
对每个`b`，满射性给出一个`∃ a, f a = b`的证明。选择公理，以`Classical.choose`的形式，从这个证明中取出一个输入。设`invFun b`就是这个输入。那么由`Classical.choose_spec`可得`f (invFun b) = b`，这正是`right_inv`。对于`left_inv`，输入`invFun (f a)`与`a`有相同的像，所以由单射性可知它是`a`。∎
:::

在Lean中，证明就是定义：

```lean
noncomputable def F4.ofBij {α β : Type} (f : α → β) (hf : Function.Bijective f) :
    α ≃ β where
  toFun := f
  invFun b := Classical.choose (hf.2 b)
  left_inv a := hf.1 (Classical.choose_spec (hf.2 (f a)))
  right_inv b := Classical.choose_spec (hf.2 b)

example {α β : Type} (f : α → β) (hf : Function.Bijective f) (a : α) :
    F4.ofBij f hf a = f a := rfl

#print axioms F4.ofBij
```

```text
'F4.ofBij' depends on axioms: [Classical.choice]
```

`noncomputable`这个词是必要的。没有它，Lean会拒绝这个定义：

```text
error(lean.dependsOnNoncomputable): failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Classical.choose', which is 'noncomputable'
```

命题`∃ a, f a = b`是一个命题，根据证明无关性（第3.7节），它的所有证明都相等。因此没有程序能从中读出见证元素，`Classical.choose`也没有可供`#eval`运行的代码。Mathlib 中有这一构造，名为`Equiv.ofBijective`。当能把逆映射写成公式时，例如`F4.shift`，就手动写出`Equiv`：这样它就能计算，且`#eval`可以正常工作。

Mathlib 也有单射函数在其值域上的逆，名为`Function.invFun`，同样用选择公理构造。对于非空类型`α`和单射`f`，引理`Function.leftInverse_invFun`说明`Function.invFun f (f a) = a`。

类型`Fin 2 × Fin 3`和`Fin 6`都有六个项。一个显式等价把一对`(a, b)`写成数`3a + b`，把数`k`写成它除以 3 的商与余数组成的对：

```lean
def F4.e : Fin 2 × Fin 3 ≃ Fin 6 where
  toFun p := ⟨3 * p.1.val + p.2.val, by omega⟩
  invFun k := (⟨k.val / 3, by omega⟩, ⟨k.val % 3, by omega⟩)
  left_inv p := by
    obtain ⟨⟨a, ha⟩, ⟨b, hb⟩⟩ := p
    ext <;> simp <;> omega
  right_inv k := by
    obtain ⟨k, hk⟩ := k
    ext
    simp
    omega

#eval F4.e (1, 2)
#eval F4.e.symm 4
```

```text
5
(1, 1)
```

每个`by omega`都证明一个界，例如由`a < 2`和`b < 3`推出`3 * a + b < 6`。Mathlib 对所有大小都有同样的等价，名为`finProdFinEquiv`。

::: check chk:sfq-functions
1. 对于`hf : Function.Injective f`和`h : f 2 = f 5`，`hf h`证明了什么？
2. 为什么`F4.ofBij`必须是`noncomputable`，而`F4.shift`不是？
3. 这个映射`fun n : ℕ => 2 * n`是单射吗？是满射吗？给出一个满射性证明所需的输入，或说明哪个值没有对应的输入。
:::
