---
title: 命名空间与点号写法
---

Mathlib 的全名很长，例如`LinearMap.finrank_range_add_finrank_ker`、`Nat.Prime.two_le`。这类名称的开头部分说明声明是关于什么的。Lean 有三种工具可以省去这些部分：命名空间、`open`命令和点号写法。

## 命名空间

::: definition def:mlib-namespace (命名空间) {lean="none: a part of the names of Lean, not a declaration"}
**命名空间**是名称的前缀。在`namespace N`和`end N`之间，声明`x`的完整名称是`N.x`，形如`N.y`的名称可以写作`y`。
:::

命名空间可以嵌套：`Nat.Prime.two_le`是在命名空间`Nat`内的命名空间`Nat.Prime`中的声明`two_le`。带点的名称也可以声明在其命名空间之外：`theorem Nat.foo`在`Nat`中声明`foo`。本书将其自身的声明放在命名空间`F4`中，以免与 Mathlib 中的名称冲突。

```lean
namespace F4

/-- Twice a natural number. -/
def double (n : ℕ) : ℕ := 2 * n

theorem double_add (m n : ℕ) : double (m + n) = double m + double n := by
  unfold double
  ring

#check double_add

end F4

#check F4.double_add
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
F4.double_add (m n : ℕ) : F4.double (m + n) = F4.double m + F4.double n
```

在命名空间内，Lean 输出`double`并接受`double_add`。在命名空间外，则需要写全名。命名空间内的名称可以遮蔽外部的同名名称。Mathlib 为每个预序关系都有`lt_irrefl`，而在`F4`中声明的`lt_irrefl`会在`F4`内遮蔽它。前缀`_root_`用来指明外部的那个名称：

```lean
namespace F4

theorem lt_irrefl (n : ℕ) : ¬ n < n := Nat.lt_irrefl n

#check lt_irrefl
#check _root_.lt_irrefl

end F4
```

```text
F4.lt_irrefl (n : ℕ) : ¬n < n
_root_.lt_irrefl.{u_1} {α : Type u_1} [Preorder α] (a : α) : ¬a < a
```

## 打开命名空间

命令`open N`允许你在本节或文件结束前，不写前缀就可使用`N`的名称。形式`open N in`只对下一条命令生效，而`open N (x y)`只打开名称`x`和`y`。命名空间还可以包含记号和实例，它们只在命名空间打开时生效。这些称为*有作用域的*。表示`Real.pi`的符号`π`是`Real`中的有作用域记号，`open scoped Real`会开启该记号，而不打开任何名称。

```lean
open F4 in
#check double_add

open Nat (succ_le_iff) in
#check succ_le_iff

open scoped Real in
#check π
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
Nat.succ_le_iff {m n : ℕ} : m.succ ≤ n ↔ m < n
π : ℝ
```

在你自己的文件中尽量少打开命名空间。两个打开的命名空间可能含有相同的短名称，这时短名称就有歧义。

## 节与变量

带`end`的`section`会限制其中命令的作用范围：`open`、`variable`和选项只在到`end`为止的范围内有效。命令`variable`为本节的所有定理一次性声明参数。一个定理会把其陈述或证明中用到的变量作为参数，顺序和括号都与变量声明时相同。

```lean
section

variable {α : Type*} [LinearOrder α] (a b : α)

theorem F4.max_comm' : max a b = max b a := max_comm a b

end

#check F4.max_comm'
```

```text
F4.max_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : max a b = max b a
```

Mathlib 几乎每个文件都使用`variable`，所以定理所在的源代码只显示了它陈述的一部分。用`#check`可以看到完整的陈述。

## 点记法

::: definition def:mlib-dot-notation (点记法) {lean="none: a rule of the elaborator, not a declaration"}
设`e`是一个项，其展开后的类型形式为`C a₁ a₂ ... aₖ`，其中`C`为常量。则`e.f`表示`C.f`，其中`e`是`C.f`的第一个显式参数，其类型以`C`为头。这称为*点记法*。
:::

一个证明 `h` of `a < b` 的类型是 `LT.lt a b`，所以 `h.le` 是 `LT.lt.le h`，且 `h.trans h'` 是 `LT.lt.trans h h'`。一个线性映射 `f : V →ₗ[ℝ] W` 的类型是 `LinearMap (RingHom.id ℝ) V W`，所以 `f.ker` 是 `LinearMap.ker f`。@fig:mlib-dot-notation 展示了这两个步骤。

::: figure fig:mlib-dot-notation {fig=f4-mlib-dot-notation width=0.9}
Lean 是这样理解点记法的：取点前那个项的类型头部，加上点后的名称，再把那个项作为参数放进去。下面以`rfl`结尾的例子同时验证了这两个结果。
:::

```lean
section

variable (a b c : ℕ) (h : a < b) (h' : b < c)

#check h.le
#check h.trans h'
example : h.trans h' = LT.lt.trans h h' := rfl

end

section

variable {V W : Type} [AddCommGroup V] [Module ℝ V] [AddCommGroup W] [Module ℝ W]
variable (f : V →ₗ[ℝ] W)

#check f.ker
example : f.ker = LinearMap.ker f := rfl

end
```

```text
LT.lt.le h : a ≤ b
LT.lt.trans h h' : a < c
f.ker : Submodule ℝ V
```

Lean 把`h.le`打印成`LT.lt.le h`，即它展开后的形式，但会把`f.ker`打印回带点的形式。证明`rfl`由记法的含义成立：两边是同一个项。在 Mathlib 中，`LT.lt.le`是`le_of_lt`的别名，在`Mathlib/Order/Basic.lean`中由下面这行声明

```text
@[to_dual self] alias LT.lt.le := le_of_lt
```

所以`h.le`和`le_of_lt h`是相同的证明。

::: proposition prop:mlib-dot-notation (`h.le`是`le_of_lt h`)
设`a b`是预序中的元素且`h : a < b`。则`h.le`是项`le_of_lt h`。
:::

::: proof
由@def:mlib-dot-notation可知，`h`的类型是`LT.lt a b`，其头为`LT.lt`，因此`h.le`是`LT.lt.le h`。别名是同一声明的第二个名称：`LT.lt.le`展开为`le_of_lt`。所以`h.le`展开为`le_of_lt h`。
:::

```lean
example {α : Type*} [Preorder α] {a b : α} (h : a < b) : h.le = le_of_lt h := rfl
```

这里`rfl`对`a ≤ b`的任意两个证明也都成立（由证明无关性，@prop:typ-proof-irrelevance），所以这个例子检查的内容比命题所说的要少；上面`LT.lt.le h`的输出显示了第一步。这种形式的别名让点记法也能用于关于序的通用引理。证明`h : a ≤ b`的类型是`LE.le a b`，所以`h.trans_lt h'`是`LE.le.trans_lt h h'`，它是`lt_of_le_of_lt`的别名。这个名字告诉了你`h`的类型，而在`h`后加一个点就不用再去找通用名称了。

```lean
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := h.trans_lt h'
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := lt_of_le_of_lt h h'
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
example (n : ℕ) : n.succ ≤ n + 1 := le_refl n.succ
```

最后两行展示了不是证明的项上的点记法。`p.Prime`是`Nat.Prime p`，因为`p`的类型是`ℕ`，也就是`Nat`。而`hp.two_le`是`Nat.Prime.two_le hp`，因为`hp`的类型是`Nat.Prime p`。

::: check chk:mlib-namespaces
1. 在命名空间`F4`中，名称`double`表示什么？在命名空间外，同一个名称该怎么写？
2. 设 `hf : Function.Injective f`。`hf.comp hg`代表什么？
3. 为什么`h.trans h'`不需要名称`lt_trans`？
:::
