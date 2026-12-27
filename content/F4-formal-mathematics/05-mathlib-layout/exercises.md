---
title: 练习
---

::: exercise exr:mlib-guess-ten {level=1 lean=true}
根据第5.5节的惯例，猜出这十个事实的名称，然后用`#check`：$a + b = b + a$；$a \cdot (b \cdot c) = (a \cdot b) \cdot c$；$a + 0 = a$；$a \cdot 0 = 0$；$a - a = 0$；$a < b \to b < c \to a < c$；$a \le b \to b \le a \to a = b$；$0 \le |a|$；$0 < a \to 0 < b \to 0 < a + b$；$\neg (a < a)$逐一验证每个猜测。
:::

::: exercise exr:mlib-find-files {level=1 lean=true}
使用第5.2节的函数`F4.moduleOf`，找出声明`Finset.card`、`Real.sqrt`、`Matrix.det`、`Nat.gcd`和`ZMod`的模块。对于每一个，说明顶层文件夹是否是预期的。
:::

::: exercise exr:mlib-read-header {level=1}
以下是采用 Mathlib 风格的文件标题。

```text
module

public import Mathlib.Algebra.Order.Ring.Lemmas
public import Mathlib.Data.Nat.Prime.Defs
import Mathlib.Tactic.NormNum

/-!
# Primes are at least two
-/
```

(a) 这个文件导入了哪些文件？(b) 文件`B`只导入这个文件，不导入其他文件。`B`可以使用这三个文件中的哪些？(c) 如果这三个被导入文件的深度分别为 40、30 和 55，这个文件的深度是多少？
:::

::: exercise exr:mlib-dot-read {level=1 lean=true}
设`h : a ≤ b`和`h' : b ≤ c`为实数，设`hp : p.Prime`为自然数`p`。说明每一项的含义，然后用`#check`验证：`h.trans h'`，`h.antisymm`，`hp.two_le`，`hp.pos`，`p.succ`。
:::

::: exercise exr:mlib-names-to-statements {level=2 lean=true}
写出下列五个定理的陈述，然后与`#check`：`mul_self_nonneg`，`Nat.lt_succ_iff`，`neg_add_cancel`，`abs_sub_comm`，`Nat.le_of_lt_succ`比较。
:::

::: exercise exr:mlib-import-chain {level=2 lean=true}
文件`Mathlib.LinearAlgebra.Dimension.Finrank`通过其他文件导入`Mathlib.Order.Basic`。通过阅读头文件，找出从第一个文件到第二个文件的导入链。你的导入链有多长？两个文件的深度允许的最短长度是多少？
:::

::: exercise exr:mlib-namespace-file {level=2 lean=true}
编写一个命名空间`F4.Seq`，其中通过递归定义`/-- The sum of the first n odd numbers. -/ def oddSum : ℕ → ℕ`，并证明`oddSum n = n ^ 2`为定理`oddSum_eq_sq`。在命名空间之外，分别以完整名称和经由`open F4.Seq in`后的形式使用该定理两次。
:::

::: exercise exr:mlib-section-variables {level=2 lean=true}
在一节中用`variable {α : Type*} [LinearOrder α] (a b c : α)`陈述关于线性序的三个事实：`min a b ≤ a`、`min a b = min b a`和`max a b ≤ c ↔ a ≤ c ∧ b ≤ c`。用 Mathlib 的一个定理证明每一个。然后在该节结束后，对每个定理用`#check`，并说明每个定理用到了哪些变量。
:::

::: exercise exr:mlib-lint-repair {level=2 lean=true}
此文件存在四个缺陷，会被 `#lint` 或 Lean 的 lint 工具检测到。找出这些缺陷，并修复文件，使其通过 `#lint` 检查。

```text
namespace F4

def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) (m : ℕ) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_add_zero (n : ℕ) : sq (n + 0) = n * n := rfl

theorem sq_le (n : ℕ) (h : 1 ≤ n) : n ≤ sq n := Nat.le_mul_self n

end F4
```
:::

::: exercise exr:mlib-folder-count {level=3 compute=true}
在 Mathlib 的一个检出版本上运行 `examples/F4/mathlibstats`，统计 `NumberTheory` 的文件数和行数。再统计每个顶层文件夹中以 `theorem` 或 `lemma` 开头的行数，列出每千行定理最多的五个文件夹。为什么这个数不是定理的条数？
:::

::: exercise exr:mlib-rename {level=3 lean=true}
这些定理是对的，但名称不符合第5.5节的命名惯例。给每个定理起一个 Mathlib 会用的名字，并用`#check`检查 Mathlib 里是否已经有了。

```text
theorem positive_product (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
theorem SquareNonneg (a : ℝ) : 0 ≤ a * a := mul_self_nonneg a
theorem le_from_lt (a b : ℕ) (h : a < b) : a ≤ b := le_of_lt h
theorem two_times (n : ℕ) : n + n = 2 * n := (two_mul n).symm
theorem prime_ge_2 (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
```
:::

::: exercise exr:mlib-reverse-closure {level=3 compute=true}
在 `examples/F4/mathlibstats` 中添加一个函数：给定文件 $b$，统计直接或经其他文件导入 $b$ 的文件数。在 `tiny`（第5.3节）上测试它，再在固定版本上的 `Mathlib.Order.Basic` 和 `Mathlib.LinearAlgebra.FiniteDimensional.Lemmas` 上测试；正文给出的结果是 7933 和 1673。为什么改动一个被很多文件导入的文件，比改动一个导入链很长的文件代价更大？
:::

::: exercise exr:mlib-depth-proof {level=3}
设$G$是无环有向图。（a）证明$G$有一个没有出边的顶点。（b）证明$G$的顶点可以排成一列，使每条边都从后面的顶点指向前面的顶点。（c）说明怎样用@alg:mlib-count得到这样的排列，并说明为什么按这个顺序可以编译文件。
:::

::: exercise exr:mlib-one-library {level=4 source=mathlib2020}
阅读2020年介绍 Mathlib 社区与设计的论文。写一页短文，给出用一个库代替核心库加多个独立项目的两个理由，以及这样做付出的两个代价。用本章的数据作为论据。
:::

::: exercise exr:mlib-port {level=4 source=baanen2025}
阅读2025年 Mathlib 维护论文中关于从 Lean 3 迁移到 Lean 4 的叙述。说明迁移为什么按导入图的顺序进行，以及@fig:mlib-import-depth对迁移所用时间的说明。说出随 Lean 4 而来的一项命名约定变化。
:::
