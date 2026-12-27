---
title: 子类型与打包数据
---

一个结构可以装一个值和一个关于它的证明。这种情况很常见，所以Lean为此提供了记号：子类型。Mathlib在更大范围上使用同样的想法：线性映射是一个结构，装着函数和该函数是线性的证明。

## 子类型

对于一个类型`α`和一个谓词`p : α → Prop`，类型`{x : α // p x}`的值是`x : α`与`p x`的证明组成的对。

::: definition def:cls-subtype (亚型)
**子类型**`{x : α // p x}`就是结构`Subtype p`，有两个字段：`val : α`和`property : p val`。一个值写作`⟨a, h⟩`，其中`h : p a`。
:::

```lean
#check ({n : ℕ // n.Prime})
def F4.seven : {n : ℕ // n.Prime} := ⟨7, by norm_num⟩
#check F4.seven.val
#check F4.seven.property
#eval F4.seven.val
```

```text
{ n // Nat.Prime n } : Type
↑F4.seven : ℕ
F4.seven.property : Nat.Prime ↑F4.seven
7
```

Lean把`F4.seven.val`显示为`↑F4.seven`。箭头是强制转换：需要自然数时，Lean在子类型的值外加`val`，用向上箭头标出位置（第4.6节）。子类型不是子集。子集`{n | n.Prime}`是`ℕ`上的谓词，是类型`Set ℕ`的项，其元素是自然数。子类型是新类型，其元素是数对。Mathlib两者都用，并在需要时把集合变成类型：对`S : Set α`，类型`↥S`就是`{x : α // x ∈ S}`。

Mathlib的一些类型是子类型。正自然数就是其中一个：

```lean
#print PNat
```

```text
def PNat : Type :=
{ n // 0 < n }
```

子类型上的函数必须把证明连同值一起给出。两个偶数的和仍是偶数，证明会放进结果里：

```lean
def F4.addEven (m n : {k : ℕ // Even k}) : {k : ℕ // Even k} :=
  ⟨m.val + n.val, m.property.add n.property⟩
#eval (F4.addEven ⟨4, by decide⟩ ⟨6, by decide⟩).val
```

```text
10
```

## 打包与拆包

从$V$到$W$的线性映射是一个具有两条性质的函数。Mathlib可以用两种方式表述。拆包形式中，映射是一个函数`f : V → W`，另有一个假设`hf : IsLinearMap ℝ f`说明这两条性质。打包形式中，映射是结构`V →ₗ[ℝ] W`的一个值，这个结构装着函数和两个证明。

::: definition def:cls-bundled (捆绑与拆分) {lean="none: a design of definitions, not a declaration"}
当一种结构同时包含数据和其性质的证明时，这一概念是**捆绑的**；当数据是普通值、性质是彼此独立的假设时，这一概念是不捆绑的。
:::

```lean
#print LinearMap
```

```text
structure LinearMap.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] (σ : R →+* S)
  (M : Type u_16) (M₂ : Type u_17) [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂] :
  Type (max u_16 u_17)
number of parameters: 11
parents:
  LinearMap.toAddHom : M →ₙ+ M₂
  LinearMap.toMulActionHom : M →ₑ[⇑σ] M₂
fields:
  AddHom.toFun : M → M₂
  AddHom.map_add' : ∀ (x y : M), self.toFun (x + y) = self.toFun x + self.toFun y
  MulActionHom.map_smul' : ∀ (m : R) (x : M), self.toFun (m • x) = σ m • self.toFun x
constructor:
  LinearMap.mk.{u_14, u_15, u_16, u_17} {R : Type u_14} {S : Type u_15} [Semiring R] [Semiring S] {σ : R →+* S}
    {M : Type u_16} {M₂ : Type u_17} [AddCommMonoid M] [AddCommMonoid M₂] [Module R M] [Module S M₂]
    (toAddHom : M →ₙ+ M₂) (map_smul' : ∀ (m : R) (x : M), toAddHom.toFun (m • x) = σ m • toAddHom.toFun x) : M →ₛₗ[σ] M₂
field notation resolution order:
  LinearMap, AddHom, MulActionHom
```

这个结构比A1所需的内容更一般。它包含一个从`M`的标量到`M₂`的标量的环映射`σ`，而`V →ₗ[ℝ] W`是`σ`为`ℝ`的单位元的情况。这三个域正是A1对线性映射所要求的：一个函数，以及两条规则。@fig:cls-bundled将两个形式并列摆放。

::: figure fig:cls-bundled {fig=f4-cls-bundled width=0.95}
线性映射的两种形式。拆包时，函数和关于它的假设是两个独立的值。打包时，`V →ₗ[ℝ] W`的一个值装着函数和两个证明；应用它时，Lean会把它强制转换为函数。
:::

Mathlib 经常打包它要复合的映射：线性映射、环映射、连续映射，以及它们之间的同构。这样，`f.comp g`和`f + g`也都是打包的映射，证明只需在库中写一次。需要 `f : V →ₗ[ℝ] W` 的引理只需一个参数，而未打包形式需要两个。代价是：每种新的映射类型都需要一个新结构，引理必须在这些结构之间转换。与复合无关的性质，如 `Continuous f` 或 `Injective f`，仍不打包。@exr:cls-bundled 在线性映射的和上比较了这两种形式。

::: check chk:cls-subtypes
1. `F4.seven`的类型是什么？`F4.seven.val`的类型是什么？
2. `{n : ℕ // n.Prime}`是`Set ℕ`的一个项吗？它与`{n : ℕ | n.Prime}`有什么区别？
3. 为何`F4.addEven`不能仅返回`m.val + n.val`？
:::
