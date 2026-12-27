---
title: 强制转换
---

在纸上，自然数是实数，且$\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} \subseteq \mathbb{C}$。在 Lean 中，这是五种类型，没有任何项同时属于两种类型。自然数`3 : ℕ`和实数`3 : ℝ`是不同的项。当一个类型的项被用在期望另一个类型的地方时，Lean 会在两个类型之间插入一个函数。本节展示这些函数，以及在陈述中移动它们的策略。

## 箭头

```lean
#check fun (n : ℕ) => (n : ℝ)
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℝ)
#check @Nat.cast
```

```text
fun n => ↑n : ℕ → ℝ
fun n => n.cast : ℕ → ℝ
@Nat.cast : {R : Type u_1} → [NatCast R] → ℕ → R
```

类型标注`(n : ℝ)`要求一个实数。项`n`是自然数，因此 Lean 插入`Nat.cast`，并把它显示为上箭头`↑n`。借助`pp.coercions false`，Lean 显示出该函数。`Nat.cast`是类`NatCast R`的投影，因此每个具有`NatCast`实例的类型都有自己的、来自`ℕ`的转换。

::: definition def:cls-coercion (强制转换) {lean="none: a step of the elaborator, not a declaration"}
从类型$\alpha$到类型$\beta$的**强制转换**是一个函数$\alpha \to \beta$：当需要类型$\beta$的项时使用了类型$\alpha$的项，Lean 会自行插入它。Lean 通过实例搜索，在`Coe α β`和`NatCast β`等类中找到它，并把它显示为`↑`。
:::

Mathlib 中的数构成一连串这样的转换。借助`pp.coercions false`，Lean 为每个转换命名：

```lean
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℤ)
set_option pp.coercions false in
#check fun (z : ℤ) => (z : ℚ)
set_option pp.coercions false in
#check fun (q : ℚ) => (q : ℝ)
set_option pp.coercions false in
#check fun (x : ℝ) => (x : ℂ)
#check fun (n : ℕ) => ((n : ℤ) : ℚ)
```

```text
fun n => n.cast : ℕ → ℤ
fun z => z.cast : ℤ → ℚ
fun q => q.cast : ℚ → ℝ
fun x => Complex.ofReal x : ℝ → ℂ
fun n => ↑↑n : ℕ → ℚ
```

前三个是`Nat.cast`、`Int.cast`和`Rat.cast`，分别是类`NatCast`、`IntCast`和`RatCast`的投影。最后一行有两个箭头：一个自然数先到`ℤ`，再到`ℚ`。还有一个从`ℕ`直接到`ℚ`的转换，@fig:cls-coercion-arrows表明这两种方式一致。

::: figure fig:cls-coercion-arrows {fig=f4-cls-coercion-arrows width=1.0}
Mathlib 中各数值类型之间的转换，以及 Lean 在每个箭头上插入的函数。上方弯曲的箭头是直接从`ℕ`到`ℚ`的转换，下方的是直接从`ℤ`到`ℝ`的转换。引理`Int.cast_natCast`表明前者等于经过`ℤ`的路径，引理`Rat.cast_intCast`表明后者等于经过`ℚ`的路径。
:::

```lean
#check @Int.cast_natCast
#check @Rat.cast_intCast
example (n : ℕ) : ((n : ℤ) : ℝ) = n := Int.cast_natCast n
```

```text
@Int.cast_natCast : ∀ {R : Type u_1} [inst : AddGroupWithOne R] (n : ℕ), ↑↑n = ↑n
@Rat.cast_intCast : ∀ {α : Type u_1} [inst : DivisionRing α] (n : ℤ), ↑↑n = ↑n
```

这些是等式，而不是定义，因此证明中必须使用它们。在纸上你从来看不到这一步，因为$\mathbb{N} \subseteq \mathbb{Z}$使两边是同一个数。

一般类是`Coe`，类`CoeFun`使一个项充当函数：

```lean
#check @Coe
#check @CoeFun
```

```text
Coe : semiOutParam (Sort u_1) → Sort u_2 → Sort (max (max 1 u_1) u_2)
CoeFun : (α : Sort u_1) → outParam (α → Sort u_2) → Sort (max (max 1 u_1) u_2)
```

线性映射`f : ℝ →ₗ[ℝ] ℝ`是一个结构，如第 4.2 节所示，但你可以像函数一样书写`f 3`。Lean 插入强制转换`DFunLike.coe`，把函数从结构中取出：

```lean
set_option pp.coercions false in
#check fun (f : ℝ →ₗ[ℝ] ℝ) => f 3
```

```text
fun f => DFunLike.coe f (OfNat.ofNat 3) : (ℝ →ₗ[ℝ] ℝ) → ℝ
```

同样的机制把子类型转换为其基类型：对于`x : {n : ℕ // Even n}`，项`(x : ℕ)`就是`x.val`。

## 类型转换与运算

关于自然数的命题，其证明中常常需要实数，以便做除法或开方。这时命题中的每个运算都必须经过类型转换。加法就是这样：

::: proposition prop:cls-cast-add (类型转换保持加法) {lean="none: Mathlib's Nat.cast_add"}
设$R$是具有加法、零元和单位元的类型，它们构成带单位元的加法幺半群。对所有自然数$m$和$n$，在$R$中有$\uparrow(m + n) = \uparrow m + \uparrow n$。
:::

::: proof
类型转换由递归定义：$\uparrow 0 = 0$和$\uparrow(n + 1) = \uparrow n + 1$。对$n$用归纳法。当$n = 0$时，两边都是$\uparrow m$，因为$\uparrow 0 = 0$，且$0$是加法的右单位元。对于归纳步，有$\uparrow(m + (n + 1)) = \uparrow((m + n) + 1) = \uparrow(m + n) + 1 = \uparrow m + \uparrow n + 1 = \uparrow m + \uparrow(n + 1)$，用到了第三条中的归纳假设和最后一步的结合律。
:::

Mathlib 将其表述为 `Nat.cast_add`：

```lean
#check @Nat.cast_add
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := Nat.cast_add m n
```

```text
@Nat.cast_add : ∀ {R : Type u_1} [inst : AddMonoidWithOne R] (m n : ℕ), ↑(m + n) = ↑m + ↑n
```

对乘法、乘方、序以及其他类型转换也有这样的引理。你很少直接写出它们。策略`push_cast`用这些引理把类型转换向内移，移向变量。策略`norm_cast`把它们向外移，如果可能就关闭目标；`exact_mod_cast h`关闭与`h`在类型转换意义下相等的目标。

```lean
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := by push_cast; ring
example (a b : ℕ) : ((a * b : ℕ) : ℝ) = (a : ℝ) * b := by norm_cast
example (m n : ℕ) (h : (m : ℝ) < n) : m < n := by exact_mod_cast h
```

第三个例子是常见情形：把在`ℝ`中证明的事实带回`ℕ`。自然数的类型转换保持序且是一一的，因此`exact_mod_cast`可以把它从两边去掉。

## 减法

有一个运算不能穿过类型转换。在`ℕ`上，减法到零就停住，因此`5 - 7 = 0`：

```lean
#eval ((5 - 7 : ℕ) : ℤ)
#eval (5 - 7 : ℤ)
```

```text
0
-2
```

`b - a`的角色是`↑b - ↑a`当且仅当`a ≤ b`。`push_cast`在你给出假设的情况下使用了这一事实。

```lean
example (a b : ℕ) (h : a ≤ b) : ((b - a : ℕ) : ℝ) = b - a := by push_cast [h]; ring
```

没有这个假设，类型转换就不会移动，因为命题可能为假。对于$n = 0$，下面左边是$-1$，右边是$0$：

```text
example (n : ℕ) : (n - 1 : ℤ) = ((n - 1 : ℕ) : ℤ) := by
  push_cast
```

```text
error: unsolved goals
n : ℕ
⊢ ↑n - 1 = ↑(n - 1)
```

剩下的目标是原陈述，其中`n`的类型转换已移动，而`n - 1`的类型转换保持原样。当含有类型转换的目标无法关闭时，先找找有没有自然数的减法或除法。

::: check chk:cls-coercions
1. Lean 在`n : ℕ`中为`((n : ℤ) : ℚ)`插入了什么函数？
2. 为什么`f 3`对作为结构的线性映射`f`也能工作？
3. 对于`a b : ℕ`，`((b - a : ℕ) : ℝ) = b - a`在什么情况下成立？
:::
