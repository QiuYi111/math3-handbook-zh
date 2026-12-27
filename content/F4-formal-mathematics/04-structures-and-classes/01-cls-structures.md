---
title: 结构
---

平面上的一个点是两个实数。分数是一个整数、一个自然数，以及一个证明该自然数非零。在 Lean 中，这些都是一种结构：具有一个构造函数的归纳类型，其参数有名称。

## 字段、构造子与投影

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
#check Point.mk
#check Point.x
end F4
```

```text
F4.Point.mk (x y : ℝ) : Point
F4.Point.x (self : Point) : ℝ
```

::: definition def:cls-structure (结构) {lean="none: a command of Lean that declares an inductive type"}
**结构**是只有一个构造子的归纳类型。构造子的参数就是结构的字段，每个字段有名称和类型。Lean为每个字段定义一个投影：从结构到该字段类型的函数。
:::

Lean用`F4.Point.mk`作为构造子，并为每个字段定义一个投影，即`F4.Point.x`和`F4.Point.y`。点有三种写法：用构造子、用尖括号，或用字段名。用点表示法时，`p.x`就是`Point.x p`。

```lean
namespace F4
def p₀ : Point := Point.mk 1 2
def p₁ : Point := ⟨3, -1⟩
def p₂ : Point := { x := 0, y := 5 }
example : p₀.x = 1 := rfl
example (p : Point) : p = ⟨p.x, p.y⟩ := rfl
end F4
```

最后一行由`rfl`成立。一个点与其投影还原出的点是相同的：这是结构的eta规则，内核把它用作定义相等。加上属性`@[ext]`后，Lean还会证明字段相等的两个结构相等，策略`ext`使用这个引理。

```lean
namespace F4
@[ext] structure Vec2 where
  x : ℝ
  y : ℝ
#check Vec2.ext
end F4
```

```text
F4.Vec2.ext {x y : Vec2} : x.x = y.x → x.y = y.y → x = y
```

## 字段中的证明

字段的类型可以在`Prop`中。这样，结构的每个值都携带一个证明，没有证明就构造不出这个值。

```lean
namespace F4
structure Frac where
  num : ℤ
  den : ℕ
  den_pos : 0 < den
#print Frac
def half : Frac := ⟨1, 2, by norm_num⟩
end F4
```

```text
structure F4.Frac : Type
number of parameters: 0
fields:
  F4.Frac.num : ℤ
  F4.Frac.den : ℕ
  F4.Frac.den_pos : 0 < self.den
constructor:
  F4.Frac.mk (num : ℤ) (den : ℕ) (den_pos : 0 < den) : Frac
```

第三个字段的类型取决于第二个字段：`self.den`就是值本身的`den`字段。所以结构就是带名字的依赖对，如第2章所述。@fig:cls-structure-box把`F4.Frac`和Lean的有理数画在一起，其`#print Rat`显示出两个数据字段和两个证明：

```text
structure Rat : Type
number of parameters: 0
fields:
  Rat.num : ℤ
  Rat.den : ℕ :=
    1
  Rat.den_nz : self.den ≠ 0 := by
    decide
  Rat.reduced : self.num.natAbs.Coprime self.den := by
    decide
constructor:
  Rat.mk' (num : ℤ) (den : ℕ) (den_nz : den ≠ 0 := by decide) (reduced : num.natAbs.Coprime den := by decide) : ℚ
```

::: figure fig:cls-structure-box {fig=f4-cls-structure-box width=0.85}
两个结构画成装着字段的盒子。数据在线上方，证明在线下方。在`Rat`中，字段`den`的默认值是`1`，两个证明的默认值是`by decide`；省略它们时，Lean会运行这些默认值。
:::

`Rat`的一个值是约分后的分数，所以两个相等的有理数字段也相等。这就是Mathlib把证明`reduced`放进结构的原因：这样有理数相等就是字段相等，程序可以检验。这些证明在运行时不占空间，因为Lean编译时会擦除命题的项。

## 扩展结构

一个结构可以扩展另一个结构。它得到父结构的字段，Lean再为父结构添加一个投影。

```lean
namespace F4
structure Point3 extends Point where
  z : ℝ
def q : Point3 := { x := 1, y := 2, z := 3 }
#check q.x
#check q.toPoint
end F4
```

```text
q.x : ℝ
q.toPoint : Point
```

一个结构可以扩展两个共享某个字段的父结构，这时该字段只出现一次。@fig:cls-extends展示了Mathlib首先遇到的情况：幺半群是半群，有结合的乘法，并且这个乘法有单位元。

```lean
namespace F4
structure Semigroup' (α : Type) where
  mul : α → α → α
  mul_assoc : ∀ a b c, mul (mul a b) c = mul a (mul b c)
structure Unital' (α : Type) where
  mul : α → α → α
  one : α
  one_mul : ∀ a, mul one a = a
  mul_one : ∀ a, mul a one = a
structure Monoid' (α : Type) extends Semigroup' α, Unital' α
#print Monoid'
end F4
```

```text
structure F4.Monoid' (α : Type) : Type
number of parameters: 1
parents:
  F4.Monoid'.toSemigroup' : Semigroup' α
  F4.Monoid'.toUnital' : Unital' α
fields:
  F4.Semigroup'.mul : α → α → α
  F4.Semigroup'.mul_assoc : ∀ (a b c : α), self.mul (self.mul a b) c = self.mul a (self.mul b c)
  F4.Unital'.one : α
  F4.Unital'.one_mul : ∀ (a : α), self.mul self.one a = a
  F4.Unital'.mul_one : ∀ (a : α), self.mul a self.one = a
constructor:
  F4.Monoid'.mk {α : Type} (toSemigroup' : Semigroup' α) (one : α) (one_mul : ∀ (a : α), toSemigroup'.mul one a = a)
    (mul_one : ∀ (a : α), toSemigroup'.mul a one = a) : Monoid' α
field notation resolution order:
  F4.Monoid', F4.Semigroup', F4.Unital'
```

::: figure fig:cls-extends {fig=f4-cls-extends width=0.9}
`Monoid'`扩展了`Semigroup'`和`Unital'`。字段`mul`在两个父结构里都有，在`Monoid'`中只出现一次。构造子接受一个完整的`Semigroup'`，以及`Unital'`中不在其中的字段。
:::

两个父结构的处理方式不同。第一个父结构是构造子的一个字段，所以`toSemigroup'`是投影。第二个父结构与第一个重叠，所以Lean存储它的其他字段，并把`toUnital'`定义为用这些字段构建`Unital'`的函数。证明`one_mul`和`mul_one`说的是第一个父结构的`mul`。这一点在第4.4节很重要：通往同一结构的两条路径必须给出相同的值。

::: check chk:cls-structures
1. 将`F4.Point`中的$(2, 3)$点用本节介绍的三种方法表示出来。
2. 为什么`example : (⟨1, 2⟩ : F4.Point).y = 2 := rfl`成立？
3. 你能否用`den := 0`构建出`F4.Frac`的值？什么阻止了你？
:::
