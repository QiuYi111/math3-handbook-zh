---
title: 单值性与Lean
---

第11.6节数出从`Bool`到自身有两个等价。在搭配Mathlib的Lean中，这个计数是一条定理。设`notEquiv`是两个函数都为`not`的等价。

::: proposition prop:idty-bool-equivs (Bool的等价)
类型`Bool ≃ Bool`恰好有两个元素，`Equiv.refl Bool`和`notEquiv`，且二者不同。
:::

::: proof
由`Equiv.ext`，两个等价在每一点的函数值都相同时就相等。等价`e`是单射，所以`e true`与`e false`不同；这两个取值的四种情形中只剩下两种。若`e true = true`且`e false = false`，则`e`在两个点上都与恒等函数一致。若`e true = false`且`e false = true`，则`e`与`not`一致。二者不同，因为它们在`true`处取值不同。∎
:::

::: lean prop:idty-bool-equivs
:::

Lean 4.36.0搭配Mathlib检验了这个证明：

```lean
def notEquiv : Bool ≃ Bool := ⟨not, not, Bool.not_not, Bool.not_not⟩

theorem refl_ne_not : Equiv.refl Bool ≠ notEquiv := fun h =>
  Bool.noConfusion (congrArg (fun e : Bool ≃ Bool => e true) h)

theorem bool_equivs (e : Bool ≃ Bool) : e = Equiv.refl Bool ∨ e = notEquiv := by
  cases ht : e true <;> cases hf : e false
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
  · exact Or.inr (Equiv.ext fun b => by cases b <;> simp [notEquiv, ht, hf])
  · exact Or.inl (Equiv.ext fun b => by cases b <;> simp [ht, hf])
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
```

Mathlib还计算了数量：`Fintype.card (Bool ≃ Bool) = 2`由`rfl`成立。由单值性，这两个等价给出从$\mathrm{Bool}$到自身的两条路径$\mathrm{ua}(\mathrm{id})$和$\mathrm{ua}(\mathrm{not})$，它们不同，因为$\mathrm{idtoeqv}$把它们送到不同的等价。@fig:idty-bool画出了它们。

::: figure fig:idty-bool {fig=f7-idty-bool width=1.0}
$\mathrm{Bool}$的两个等价以及它们给出的两个环路。左侧是两个$\{\mathrm{false}, \mathrm{true}\}$副本之间的箭头：恒等和否定。右侧是$\mathrm{Bool}$附近的宇宙，其中有环路$\mathrm{ua}(\mathrm{id})$，即$\mathrm{refl}$，以及环路$\mathrm{ua}(\mathrm{not})$。
:::

在Lean中，`Bool = Bool`是命题，所以它不能有两个不同的证明。Lean有`Equiv.cast : α = β → α ≃ β`，即映射$\mathrm{idtoeqv}$；而`Equiv.cast rfl`按定义就是`Equiv.refl`。所以`Equiv.cast`在`Bool`处有逆就与Lean矛盾。

::: theorem thm:idty-not-lean (单值性与Lean不一致)
设`ua : (Bool ≃ Bool) → Bool = Bool`对每个`e`都满足`Equiv.cast (ua e) = e`。则`False`。
:::

::: proof
由证明无关性，`ua notEquiv`和`rfl`是`Bool = Bool`的同一个证明（@prop:idty-lean-uip）。所以在`notEquiv`处的假设断言`Equiv.cast rfl = notEquiv`，即`Equiv.refl Bool = notEquiv`，与@prop:idty-bool-equivs矛盾。在Lean中：

```lean
theorem not_univalence_bool (ua : (Bool ≃ Bool) → Bool = Bool)
    (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  refl_ne_not ((proof_irrel (ua notEquiv) rfl ▸ h notEquiv : Equiv.cast rfl = notEquiv))
```

∎
:::

::: lean thm:idty-not-lean
:::

这条定理只需要单值性的一半：使$\mathrm{idtoeqv}$在`Bool`上是满射的那一半。命令`#print axioms not_univalence_bool`列出`propext`、`Classical.choice`和`Quot.sound`，这是Lean的三条公理，第12章将研究它们。证明的论证没有用到其中任何一条：关键的一步是证明无关性，这是核的一条规则。@fig:idty-lean标出了`Eq`所在的位置。

::: figure fig:idty-lean {fig=f7-idty-lean width=1.0}
Lean的`Eq`所在的位置。宇宙`Prop`对每一对项都包含`a = b`，其项是不含内容的证明，所以`Eq`按定义满足UIP和公理K。在它之上的宇宙`Type u`包含`α ≃ β`，这是一个有许多项的类型。单值性会把`Prop`中的`Bool = Bool`与`Type`中的`Bool ≃ Bool`等同起来，而二者的规模不同。
:::

所以，Lean 和同伦类型理论在第11.4节中选择了第一种方式。Lean 将 `Eq` 放入 `Prop`，从而得到 UIP、由商类型得到函数扩展性，以及更简洁的内核。同伦类型理论保留了路径，并由此得到单值性。Mathlib 通过其他方式实现了单值性的部分效果。关于一个类型的陈述会被手动移到与之等价的类型上，数据为 `Equiv`。Mathlib 有一些把结构沿等价关系搬运的函数，例如 `Equiv.group`，它利用 `β` 上的群结构，赋予 `α` 群结构，所用数据为 `α ≃ β`。若采用单值性，所有这类搬运都能通过传输自动完成。

::: check chk:idty-lean
1. 为何@thm:idty-not-lean的证明对关于`ua (Equiv.refl Bool)`的假设失效？
2. `Fintype.card (Bool ≃ Bool) = 2`是否与单值性相容？
:::
