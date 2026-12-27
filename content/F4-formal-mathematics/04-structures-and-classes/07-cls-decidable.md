---
title: 可判定命题
---

一个程序可以对布尔值进行分支，但不能对命题进行分支。在 Lean 中，`Prop`和`Bool`是不同的类型：命题是一种证明的类型，而布尔值是两种可能的值之一。然而你却会写`if n % 2 = 0 then ... else ...`，其中`if`后接一个命题。本节将展示使这种写法成立的类，以及当没有实例存在时会发生的情况。

## 可判定类

```lean
#check @ite
#print Decidable
```

```text
@ite : {α : Sort u_1} → (c : Prop) → [h : Decidable c] → α → α → α
class Decidable (p : Prop) : Type
number of parameters: 1
fields:
  Decidable.decide : Bool
  Decidable.reflects_decide : (decide p).Reflects p
constructor:
  Decidable.intro {p : Prop} (decide : Bool) (reflects_decide : decide.Reflects p) : Decidable p
```

函数`ite`是兰兰的`if`。其条件`c`是一个命题，它接受一个`Decidable c`的实例。该实例包含一个布尔值`decide`，以及一个证明该布尔值反映`p`：当`p`成立时为`true`，当`p`不成立时为`false`。它根据该布尔值进行`if`分支。

::: definition def:cls-decidable (可判定命题) {lean="none: the class Decidable of the core library"}
如果一个命题$p$存在一个`Decidable p`的实例：一个布尔值，并且有证明表明该布尔值为`true`当且仅当$p$成立，那么该命题是**可判定**的。当谓词的每一个取值都是可判定时，该谓词就是可判定的。
:::

核心库和 Mathlib 为程序可以测试的命题提供了实例。自然数的相等性和顺序是可判定的，可判定命题的联结词也是如此：

```lean
#synth DecidableEq ℕ
#print instDecidableEqNat
#check @instDecidableAnd
#synth Decidable (3 < 5 ∧ 2 ∣ 8)
#synth Decidable (Nat.Prime 97)
```

```text
instDecidableEqNat
@[instance_reducible] def instDecidableEqNat : DecidableEq ℕ :=
Nat.decEq
@instDecidableAnd : {p q : Prop} → [dp : Decidable p] → [dq : Decidable q] → Decidable (p ∧ q)
instDecidableAnd
Nat.decidablePrime 97
```

`Nat.decEq`是用于比较两个自然数的函数，`instDecidableAnd`根据$p$和$q$的决策结果做出$p \land q$的决策。实例搜索通过这些规则构建复合命题的决策，正如它在第4.4节中构建模块一样。@fig:cls-decidable展示了从一个命题到布尔值的转换方式。

::: figure fig:cls-decidable {fig=f4-cls-decidable width=1.0}
从一个命题到布尔值。实例搜索得到一个`Decidable p`的实例，其字段`decide`是布尔值，第二个字段将该布尔值连接到`p`。一个`if`根据该布尔值进行分支；策略`decide`检查它是否为`true`，并获得`p`的证明。对于`∀ x : ℝ, x = x`，搜索失败，这两个步骤都无法进行。
:::

函数`decide`将可判定命题转化为布尔值，而`#eval`则自行完成这一过程：

```lean
#eval (10 : ℕ) ∣ 30
#eval decide ((7 : ℕ) < 3)
#eval decide (∃ n, n < 5 ∧ n * n = 9)
#eval decide (∀ n < 20, n * n ≠ 50)
def F4.parity (n : ℕ) : String := if n % 2 = 0 then "even" else "odd"
#eval F4.parity 7
```

```text
true
false
true
true
"odd"
```

第三和第四行有量词。对所有自然数的量词通常不可判定，但带界限的量词是可以判定的：实例会测试每个$n$低于该界限。

## 策略 decide

策略`decide`通过计算证明一个可判定的命题。它求值该实例的布尔值，若布尔值为`true`，则字段`reflects_decide`提供证明。使用`show_term`时，Lean 会打印该策略生成的项：

```lean
example : Nat.Prime 97 := by show_term decide
```

```text
Try this:
  [apply] exact of_decide_eq_true (id (Eq.refl true))
```

证明是`Eq.refl true`，即`true = true`的证明。核接受它作为`decide (Nat.Prime 97) = true`的证明，因为两边通过计算相等。引理`of_decide_eq_true`则给出`Nat.Prime 97`。因此，核本身运行素性测试，进行`Nat.decidablePrime`的试除法。这很安全，因为核会检查每一步。大数较慢；第 3 章介绍了`native_decide`，它用编译代码代替核，并添加了一个公理。

## 无决策

实数的相等性无法由程序判定。在 Mathlib 中，实数是有理数柯西序列的类。没有程序能检验两个这样的序列是否有相同的极限，因为程序必须考察无限多个项。因此，实例搜索失败：

```text
#eval ∀ x : ℝ, x = x
```

```text
error: failed to synthesize
  Decidable (∀ (x : ℝ), x = x)

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

不过，Mathlib 按经典逻辑陈述每个命题都是可判定的：

```lean
#check @Classical.propDecidable
```

```text
Classical.propDecidable : (a : Prop) → Decidable a
```

本实例使用了选择公理。它给出了一个没有程序的`Decidable p`值：布尔值存在，但无法计算它。Mathlib 由此得到`Real.decidableEq`，因此关于实数的分情况定义可以类型检查，但无法运行：

```text
def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1
```

```text
error: failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Real.decidableEq', which is 'noncomputable'
```

```lean
noncomputable def F4.g (x : ℝ) : ℕ := if x = 0 then 0 else 1
#check F4.g
```

```text
F4.g (x : ℝ) : ℕ
```

`noncomputable`这个词告诉 Lean 不要为`F4.g`生成代码。这个定义仍然是一个函数，你可以证明它的一些事实，例如`F4.g 0 = 0`。Mathlib 的大部分分析都是这样非计算性的。可判定命题是数学中证明与计算交汇的部分，而策略`decide`正是在那里发挥作用。

::: check chk:cls-decidable
1. 一个`Decidable p`实例的两个字段是什么？
2. 为什么`#eval decide (∀ n < 20, n * n ≠ 50)`成立，而对所有`ℕ`的量词却不成立？
3. 为什么`def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1`失败，而`noncomputable`改变了什么？
:::
