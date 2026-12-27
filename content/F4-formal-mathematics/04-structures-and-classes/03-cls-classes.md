---
title: 类型类
---

你用`a + b`表示自然数、整数、实数、向量和矩阵的加法，每次的加法都是另一个函数。Lean 根据`a`和`b`的类型选出正确的加法。这种机制叫类型类：一种由 Lean 自行查找其值的结构。

## 类与实例

```lean
namespace F4
class Double (α : Type) where
  double : α → α
instance : Double ℕ where
  double n := 2 * n
instance : Double String where
  double s := s ++ s
#eval Double.double 21
#eval Double.double "ab"
end F4
```

```text
42
"abab"
```

::: definition def:cls-type-class (类型类) {lean="none: a command of Lean that declares a structure"}
**类型类**是用`class`代替`structure`声明的结构。它的投影把结构的值作为实例参数，写在方括号里，由 Lean 自动填入。
:::

::: definition def:cls-instance (实例) {lean="none: a command of Lean that declares a value"}
类型类`C`的**实例**是类型为`C α`的值，用`instance`声明。Lean 把实例保存在一张表中，填充每个实例参数时都会搜索这张表。
:::

投影`Double.double`把类型类的值作为参数，写在方括号里：

```lean
namespace F4
#check @Double.double
def quad {α : Type} [Double α] (a : α) : α := Double.double (Double.double a)
#eval quad 5
end F4
```

```text
@Double.double : {α : Type} → [self : Double α] → α → α
20
```

像`quad`这样的函数适用于每种有实例的类型。参数`[Double α]`表示：调用者不会提供它，由Lean自行查找。对于`quad 5`，Lean看到`α`是`ℕ`，于是去查找表中`Double ℕ`的值。若找不到，就会报错：

```text
error: failed to synthesize instance of type class
  Double Float

Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
```

类型类也可以保存证明。Mathlib 的大多数类型类保存运算及其公理，就像第 4.1 节的结构一样。与结构相比，唯一的区别是 Lean 会自己找到这个值。

## 通过类型类使用记号

Lean 中的`+`是某个类型类函数的记号。设置`pp.notation false`时，Lean 显示它；设置`pp.explicit true`时，Lean 显示实例：

```lean
set_option pp.notation false in
#check fun a b : ℕ => a + b
set_option pp.explicit true in
#check fun a b : ℕ => a + b
```

```text
fun a b => HAdd.hAdd a b : Nat → Nat → Nat
fun a b => @HAdd.hAdd Nat Nat Nat (@instHAdd Nat instAddNat) a b : Nat → Nat → Nat
```

@fig:cls-notation和 `a + b` 一样，都归结到自然数的加法。`HAdd α β γ` 是`α`与`β`相加、结果为`γ`的类型类；它允许两种不同类型相加，例如点和向量。实例 `instHAdd` 由`Add α`得到`HAdd α α α`。`instAddNat` 是核心库中的`Add ℕ`，其字段是第 2 章的函数 `Nat.add`。

::: figure fig:cls-notation {fig=f4-cls-notation width=1.0}
从`a + b`到`Nat.add a b`的路径。记号给出 `HAdd.hAdd a b`。实例搜索把`HAdd ℕ ℕ ℕ`的参数填为`instHAdd`，这需要一个`Add ℕ`，然后由表给出`instAddNat`。展开实例就得到第 2 章的函数。
:::

你用自己的类型通过`Add`的一个实例来定义`+`。这里是以第4.1节的点为例：

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
instance : Add Point where
  add p q := ⟨p.x + q.x, p.y + q.y⟩
instance : Zero Point where
  zero := ⟨0, 0⟩
example (p q : Point) : (p + q).x = p.x + q.x := rfl
end F4
```

证明是 `rfl`：`p + q`经实例展开为匿名构造器，其投影 `x` 是 `p.x + q.x`。

## 数字与默认实例

数也是记号。`(2 : ℝ)` 是 `OfNat.ofNat 2`，其中用到类型类 `OfNat ℝ 2` 的一个实例：

```lean
set_option pp.explicit true in
#check (2 : ℝ)
```

```text
@OfNat.ofNat Real (nat_lit 2) (@instOfNatAtLeastTwo Real (nat_lit 2) Real.instNatCast ⋯) : Real
```

当数的类型不确定时，Lean 使用默认实例，数的默认实例是 `ℕ`：

```lean
#check 2
#check 2 + 2
#check fun n => n + 1
#check (1 : ℝ) + 2
```

```text
2 : ℕ
2 + 2 : ℕ
fun n => n + 1 : ℕ → ℕ
1 + 2 : ℝ
```

在最后一行，`1`的类型被确定，而`2`通过`HAdd`获得相同的类型。没有类型的数值常常引发意外。在下面的陈述中，这些数是自然数，该陈述为真，因为对`ℕ`的减法在`0`处停止：

```lean
example : 2 - 3 = 0 := rfl
```

::: check chk:cls-classes
1. 在`def quad {α : Type} [Double α] (a : α)`中，调用者提供了哪些参数，Lean又找到了哪些参数？
2. 兰兰对`#eval F4.quad (1.5 : Float)`报告了什么，以及原因是什么？
3. `x`在`fun x => x * 3 + 1`中的类型是什么，如果没有任何其他信息来确定它？
:::
