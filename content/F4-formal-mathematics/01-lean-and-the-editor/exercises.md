---
title: 练习
---

::: exercise exr:ide-first-run {level=1 lean=true}
安装 Lean、VS Code 和一个带有 Mathlib 的项目，如@sec:ide-install所述，或者打开网页编辑器。输入下面的文件，把光标放在每一行上，记下信息视图显示的内容。

```lean
#eval 2 + 2
#eval 2 ^ 100
#check 2 ^ 100
#eval "Lean" ++ " " ++ "4"
```

`2 ^ 100`的结果有 31 位数字，为什么它还是精确的？
:::

::: exercise exr:ide-type-symbols {level=1 lean=true}
按@fig:ide-unicode中的缩写方式输入下面三行。你需要用到十二个不在键盘上的符号。把鼠标悬停在上面查看两个希腊字母，或者根据它们的名称猜一猜。

```lean
#check fun (f : ℝ → ℝ) (a : ℝ) ↦ ∀ ε > 0, ∃ δ > 0, ∀ x, |x - a| < δ → |f x - f a| < ε
#check ∀ s t : Set ℕ, s ∩ t ⊆ s ∪ t
#check fun (x : ℝ) ↦ x⁻¹
```

然后用文字写出第一行，把它写成关于函数$f$和点$a$的陈述。
:::

::: exercise exr:ide-predict {level=1 lean=true}
猜一猜每一行会输出什么。然后运行这些行，对照结果。

```lean
#eval (7 : ℕ) / 2
#eval (7 : ℚ) / 2
#eval (7 : ℤ) % 3
#eval (-7 : ℤ) % 3
#eval (2 : ℕ) - 3 + 3
#check (1 : ℚ) < 2
```

对于每一行你猜错的地方，说明是 Lean 的哪条规则你不知道。
:::

::: exercise exr:ide-goal-steps {level=1 lean=true}
在纸上写出下面证明中每一行之后的目标。然后输入这个证明，在信息视图中检查每一个目标。

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  obtain ⟨l, hl⟩ := h2
  use k * l
  rw [hl, hk]
  ring
```

在 Mathlib 中，`a ∣ b`表示存在一个`c`，使得`b = a * c`。
:::

::: exercise exr:ide-fix-five {level=2 lean=true}
下面每个文件都有一处错误，Lean 的错误信息写在虚线下方。先指出错误类型，再借助错误信息修改文件，然后运行。

1. 一个证明项。

   ```text
   example (a b : ℝ) (hab : a < b) : a ≤ b := hab
   ---
   Type mismatch
     hab
   has type
     a < b
   but is expected to have type
     a ≤ b
   ```

2. 一个引理。

   ```text
   example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add_distrib a b c
   ---
   Unknown identifier `mul_add_distrib`
   ```

3. 一次重写。

   ```text
   example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
     rw [h]
   ---
   Tactic `rewrite` failed: Did not find an occurrence of the pattern
     x + 0
   in the target expression
     x = 5
   ```

4. 两个目标。

   ```text
   example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
     constructor
     exact hq
   ---
   unsolved goals
   case right
   p q : Prop
   hp : p
   hq : q
   ⊢ p
   ```

5. 一个方框。

   ```text
   example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
     linarith
   ---
   linarith failed to find a contradiction
   x : ℝ
   hx : 2 ≤ x
   a✝ : x ^ 2 < 4
   ⊢ False
   failed
   ```
:::

::: exercise exr:ide-sorry-hunt {level=2 lean=true}
下面的文件中有一个`sorry`。在运行它之前，先说明哪些定理会给出警告，以及`#print axioms`的输出中哪些定理含有`sorryAx`。然后运行它，并用一个证明替换`sorry`。

```lean
theorem t1 (n : ℕ) : n ≤ n * n := by
  sorry

theorem t2 (n : ℕ) : n ≤ n * n + 1 := le_trans (t1 n) (Nat.le_succ _)

theorem t3 (n : ℕ) : 0 ≤ n := Nat.zero_le n

theorem t4 : 5 ≤ 5 * 5 + 1 := t2 5

#print axioms t2
#print axioms t3
#print axioms t4
```
:::

::: exercise exr:ide-bullets {level=2 lean=true}
下面的证明是正确的，但很难看出哪一行证明了哪一部分。用点`·`为每个目标分段，重写这个证明，让证明的结构显示出三个部分。检查 Lean 是否仍然接受它。

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  exact hp
  constructor
  exact hq
  exact hr
```
:::

::: exercise exr:ide-mwe {level=2 lean=true}
下面文件的最后一行报错。为这个错误构造一个最小可运行示例：一个不超过四行的文件，显示同类的错误，且不包含你自己的定义。然后找一个在@sec:ide-errors中介绍的策略来证明这个命题。

```text
import Mathlib

def u (n : ℕ) : ℕ := 3 * n + 1

theorem u_pos (n : ℕ) : 0 < u n := by
  unfold u
  omega

theorem u_le_sq (n : ℕ) : u n ≤ u n ^ 2 := by
  linarith
```
:::

::: exercise exr:ide-read-docs {level=2 lean=true}
运行下面三行指令，用文字写出每个引理的陈述。然后在 Mathlib 文档中找到第一个引理，并写出它所在的文件。

```lean
#check @Finset.sum_range_succ
#check @Nat.lt_two_pow_self
#check @Nat.lt_add_one_of_le
```
:::

::: exercise exr:ide-project {level=3 lean=true}
用 Mathlib 创建你自己的 Lake 项目，使用本书所用的版本：如果`lakefile.toml`和`lean-toolchain`中写的是其他版本，就修改它们，然后运行`lake update`和`lake exe cache get`。再添加两个文件。

1. `MyProject/Odd.lean`中包含`oddSum`的定义和@sec:ide-file中的定理`oddSum_eq`。
2. `MyProject/OddUse.lean`导入`MyProject.Odd`，并用`oddSum_eq`证明`oddSum 100 = 10000`，而不是靠计算。

在`MyProject.lean`中导入这两个文件，并运行`lake build`。当`Odd.lean`也导入`MyProject.OddUse`时，会发生什么？
:::

::: exercise exr:ide-twice-sum {level=3 lean=true}
在 Lean 中证明，数列$0 + 1 + \dots + n$的两倍等于$n(n + 1)$。以`oddSum_eq`的证明为范例，每写完一行都读一读目标。

```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  sorry
```

为什么这个陈述写成乘以 2，而不是写成除以 2？
:::

::: exercise exr:ide-source {level=3 lean=true}
点击引理`Finset.sum_range_succ`的名称（按住 Ctrl 或 Cmd）打开它在项目中的源码。它在 Mathlib 的哪个文件里？编辑器显示的那一行是关于乘积的，不是求和。读读它上面一行，猜猜原因。它正前面的定理是哪个？读读文件顶部的说明，用一句话说说这个文件讲的是什么。
:::

::: exercise exr:ide-release-notes {level=4 source=demoura2021}
Lean 在其语言参考文档`lean-lang.org`中为每个版本都提供了发布说明。选择两个相隔几个月的 Lean 版本。阅读它们之间每个版本的发布说明，列出可能让之前能正常运行的文件出错的变更：名称被重命名、某个策略的行为变了、某个选项的默认值变了。对于每项变更，说明用户如何发现文件受到了影响，以及如何修复文件。为什么证明助手不能永远保留所有旧名称和所有旧行为？
:::
