---
title: 答案与解法
---

## 检查题的答案

::: answer chk:srch-guess
1. 最后应用的函数名称排在最前，因此$e^{\ln x} = x$是`Real.exp_log`。它的前提$0 < x$不在名称中。

```text
Real.exp_log {x : ℝ} (hx : 0 < x) : Real.exp (Real.log x) = x
```

2. 该引理得出$\ln 3 \le 3 - 1$，而`linarith`计算了$3 - 1 = 2$。

```lean
example : Real.log 3 ≤ 2 := by
  have h := Real.log_le_sub_one_of_pos (x := 3) three_pos
  linarith
```

3. 将`le`改为`lt`或恢复，再添加或移除一个尾部，例如`_of_pos`。同时检查命名空间：尝试使用前缀`Real.`和不使用前缀的情况。
:::

::: answer chk:srch-library-search
1. 引理`Nat.lt_two_pow_self`指出$n < 2^n$对所有$n$成立，无需任何假设。其结论与目标一致，且无新的目标遗留，因此搜索在不进行`h`的情况下关闭目标。
2. `apply?`只检查引理的结论是否与目标统一。它不检查新目标是否成立，所以给出的建议可能留下像`1 < 1`这样的假目标。
3. 启发式方法决定搜索尝试哪些项。它所保留的项会像其他各项一样通过内核，因此错误项会被拒绝。由`exact?`找到的证明与你手动输入的证明一样可靠。
:::

::: answer chk:srch-pattern
1. 查询`Real.sqrt (?x ^ 2) = |?x|`找到`Real.sqrt_sq_eq_abs`，它是含这些常量的 8 个声明中唯一的匹配（2026-12-15）。
2. 可以。每个`_`各自是一个占位符，所以这个模式也匹配$\ln a \le b - 1$与$a \ne b$。两个占位符`?x`必须取同一个项。2026-12-15 当天，两个查询都找到了同一个引理，因为 Mathlib 中没有更一般形式的引理。
3. 该服务使用的 Mathlib 版本比你项目中的版本更新，因此该引理可能是新版本或已重命名。或者你的文件未导入该引理所在的模块，而 Loogle 会在引理名称下显示该模块。
:::

::: answer chk:srch-words
1. 引擎把查询的含义与语言模型为每条引理撰写的自然语言陈述进行比较。引理的名称不参与比较。
2. 文件在引理之前打开`namespace Real`，因此该引理在其全名中获得前缀`Real.`。文档显示全名。
3. 在编辑器中使用的策略`exact?`、`apply?`和`rw?`，以及项目文件夹`.lake/packages/mathlib`中对 Mathlib 源码使用的`grep`。两者都在你的机器上运行。
:::

::: answer chk:srch-missing
1. 这个恒等式只用到单个元素$x$的幂，而幂在任何环中都可交换。所以数学上不需要交换律。但证明需要：`nlinarith`只在交换环中有效，配上`[Ring α]`时，在当前锁定版本`linarith failed to find a contradiction`下会失败。适用于`Ring`的版本需要手写证明。
2. 按命名惯例，名字是`sq_add_one_pos`。在锁定版本中，`#check sq_add_one_pos`给出`Unknown identifier`；2026-12-15 当天，Loogle 查询`⊢ 0 < _ ^ 2 + 1`在 447 个声明中没有找到匹配。策略`positivity`证明了这个事实。
3. 定义`nlinarith`的文件导入了序和环的低层文件。如果低层文件导入`nlinarith`，导入图就会形成循环，而 Lean 会拒绝循环。
:::

::: answer chk:srch-worked
1. 统一不会做代数运算。在`Real.log ?y < ?y - 1`中，左边给出`?y := 1 + x`，接着右边是项`1 + x - 1`，它不是项`x`。在第二个目标中，右边按原样就是`1 + x - 1`，所以两个项相同。
2. 它使用了假设`h3 : Real.log (1 + x) < 1 + x - 1`。它将`Real.log (1 + x)`视为一个未知量，且$1 + x - 1 = x$是线性算术。
3. 它陈述的是$\ln(1 + x) \le x$，用的是`≤`而不是`<`。目标需要严格不等式。而且锁定版本里也没有这个引理。
:::

## 解法

::: solution exr:srch-exact-ten
每个`exact?`在服务器上打印了一行，这些行会替换它。

```lean
example (a b : ℝ) : |a * b| = |a| * |b| := abs_mul a b
example (a : ℝ) : a ≤ |a| := le_abs_self a
example (x : ℝ) : 0 < Real.exp x := Real.exp_pos x
example (a b : ℝ) (h : a < b) : Real.exp a < Real.exp b := Real.exp_lt_exp.mpr h
example (x : ℝ) : 0 ≤ Real.sqrt x := Real.sqrt_nonneg x
example : Real.log 1 = 0 := Real.log_one
example (n : ℕ) : n < n + 1 := lt_add_one n
example (m n : ℕ) : Nat.gcd m n ∣ m := Nat.gcd_dvd_left m n
example (s t : Finset ℕ) (h : s ⊆ t) : s.card ≤ t.card := Finset.card_le_card h
example (a b : ℝ) : min a b ≤ a := Std.min_le_left
```

第(j)题的答案位于核心库的`Std`命名空间中，而非Mathlib。搜索会尝试所有导入的名称。
:::

::: solution exr:srch-loogle-five
2026年12月15日，该服务提供了这些答案。

| 事实 | 查询 | 第一步 | 名称 |
| --- | --- | --- | --- |
| (a) | `Real.exp (_ + _) = _` | 40 | `Real.exp_add` |
| (b) | `Real.log ?a < Real.log ?b ↔ _` | 25 | `Real.log_lt_log_iff` |
| (c) | `Nat.Prime ?p → ?p ∣ _ * _ → _` | 35 | `Nat.Prime.dvd_or_dvd` |
| (d) | `|?a - ?b| = |?b - ?a|` | 118 | `abs_sub_comm` |
| (e) | `?a ∣ ?b → 0 < ?b → ?a ≤ ?b` | 60 | `Nat.le_of_dvd`, `Int.le_of_dvd` |

在（b）中，引理的前提是$0 < x$和$0 < y$，而模式没有提到它们。在（e）中，前提顺序不同时模式也能找到该引理，因为 Loogle 可以在陈述的任何位置匹配前提。
:::

::: solution exr:srch-guess-family
```lean
#check Real.add_one_lt_exp
#check Real.exp_pos
#check Real.exp_le_exp
#check Real.exp_lt_exp
```

```text
Real.add_one_lt_exp {x : ℝ} (hx : x ≠ 0) : x + 1 < Real.exp x
Real.exp_pos (x : ℝ) : 0 < Real.exp x
Real.exp_le_exp {x y : ℝ} : Real.exp x ≤ Real.exp y ↔ x ≤ y
Real.exp_lt_exp {x y : ℝ} : Real.exp x < Real.exp y ↔ x < y
```

在（a）中，严格形式加上`lt`，名字里则没有这个前提。在（c）和（d）中，`↔`以左边的名称命名。
:::

::: solution exr:srch-rw-choose
在服务器上，`rw?`打印了如下内容：

```text
Try this:
  [apply] rw [NonUnitalNormedCommRing.mul_comm]
  -- no goals
```

这个引理是赋范环中的交换律。它适用是因为$\mathbb{R}$是赋范环，但范数与目标无关。一般交换律`mul_comm`做的是同样的改写：

```lean
example (a b c : ℝ) : (a + b) * c = c * (a + b) := by rw [mul_comm]
```

改写使左边变为`c * (a + b)`，随后`rw`通过`rfl`关闭目标。
:::

::: solution exr:srch-f1-steps
搜索`exact?`找到了五个引理中的四个。在第二个目标上失败，因为该事实需要在`Nat.factorial_pos`之后进行一步算术运算。

```lean
open Nat

example (n : ℕ) : 0 < n ! := factorial_pos n
example (n : ℕ) : n ! + 1 ≠ 1 := by have := factorial_pos n; omega
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := Nat.minFac_prime h
example (m : ℕ) : Nat.minFac m ∣ m := Nat.minFac_dvd m
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := dvd_factorial hp h
```

第三个目标是`exact?`打印出`Nat.minFac_prime_iff.mpr h`。名称`Nat.minFac_prime`遵循惯例，更简洁。
:::

::: solution exr:srch-missing-style
在锁定版本中，对目标运行`exact?`会报告无法关闭目标。2026-12-15 当天，Loogle 查询`⊢ 0 < _ ^ 2 + _ + 1`在 447 个声明中没有找到匹配。平方和是$2(x^2 + x + 1) = (x + 1)^2 + x^2 + 1$，`nlinarith`根据这两个提示找到了它。

```lean
example (x : ℝ) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

namespace F4

/-- In a strictly ordered commutative ring, `x ^ 2 + x + 1` is positive. -/
theorem sq_add_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

end F4
```

名字从左到右读出结论，如同第6.5节的`F4.sq_sub_self_add_one_pos`。
:::

::: solution exr:srch-apply-read
服务器上的前十条建议留下以下目标，其中含`a < b`：

| | 建议 | 剩余目标 | 正确吗 |
| --- | --- | --- | --- |
| 1 | `Nat.add_lt_add` | `a ^ 2 < b ^ 2`, `1 < 1` | 否 |
| 2 | `Nat.add_lt_add_right` | `a ^ 2 < b ^ 2` | 是 |
| 3 | `Nat.add_lt_add_iff_right.mpr` | `a ^ 2 < b ^ 2` | 是 |
| 4 | `Nat.add_lt_add_of_lt_of_le` | `a ^ 2 < b ^ 2`, `1 ≤ 1` | 是 |
| 5 | `Nat.add_lt_add_of_le_of_lt` | `a ^ 2 ≤ b ^ 2`, `1 < 1` | 否 |
| 6 | `Nat.add_lt_of_lt_sub` | `a ^ 2 < b ^ 2 + 1 - 1` | 是 |
| 7 | `Nat.add_lt_of_lt_sub'` | `1 < b ^ 2 + 1 - a ^ 2` | 是 |
| 8 | `Nat.lt_sub_iff_add_lt.mp` | `a ^ 2 < b ^ 2 + 1 - 1` | 是 |
| 9 | `Nat.add_lt_iff_lt_sub_right.mpr` | `a ^ 2 < b ^ 2 + 1 - 1` | 是 |
| 10 | `Nat.lt_sub_iff_add_lt'.mp` | `1 < b ^ 2 + 1 - a ^ 2` | 是 |

建议1和建议5留下假目标`1 < 1`。建议2留下最简单的真目标。

```lean
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by
  refine Nat.add_lt_add_right ?_ 1
  exact Nat.pow_lt_pow_left h two_ne_zero
```
:::

::: solution exr:srch-worked-exp
在$1 + x > 0$的背景下，并结合假设$1 + x < e^x$，`exact?`打印了`exact (Real.log_lt_iff_lt_exp h1).mpr h`。该引理说明了$\ln a < b \leftrightarrow a < e^b$对$a > 0$成立。

```lean
example {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h := Real.add_one_lt_exp h0
  exact (Real.log_lt_iff_lt_exp h1).mpr (by linarith)
```

证明分三步，比第 6.6 节的五步少，因为$x \ne 0$已经是`Real.add_one_lt_exp`的前提。`linarith`把$x + 1 < e^x$变成$1 + x < e^x$。
:::

::: solution exr:srch-unify
(a) `?a := a`, `?b := b`, `?c := c`.

(b) `?a := x`.

(c) 无。目标式的左边是和，结论式的左边是积。将两边互换后，目标式变为`2 * x = x + x`，结论式变为`?a := x`。

(d) `?a := x`, `?b := y`.

（e）没有。左边给出`?y := 1 + x`，然后`?y - 1`是项`1 + x - 1`，这并非项`x`。

只要上下文中有所需的前提，搜索就能关闭（a）、（b）和（d），以及交换后的（c）。它关不了（e）。
:::

::: solution exr:srch-words-translate
```lean
example {α β γ : Type*} (f : β → γ) (g : α → β) (hf : Function.Injective f)
    (hg : Function.Injective g) : Function.Injective (f ∘ g) :=
  Function.Injective.comp hf hg
example (p m n : ℕ) (hp : p.Prime) : p ∣ m * n ↔ p ∣ m ∨ p ∣ n :=
  Nat.Prime.dvd_mul hp
example (x : ℝ) : Real.sqrt (x ^ 2) = |x| := Real.sqrt_sq_eq_abs x
example (f g : ℝ → ℝ) (hf : Continuous f) (hg : Continuous g) :
    Continuous (fun x => f x + g x) :=
  Continuous.fun_add hf hg
```

四个名字都源自`exact?`。在（d）中，形式`fun x => f x + g x`给出了名字`Continuous.fun_add`。引理`Continuous.add`对`f + g`陈述了同样的事实。
:::

::: solution exr:srch-a1-fact
第一个查询`Function.Injective ⇑?f ↔ Function.Surjective ⇑?f`报错`cannot coerce to function ?f`：模式没有说明`?f`是什么。按常量查询`LinearMap, Function.Injective, Function.Surjective, FiniteDimensional`，在 2026-12-15 找到 10 个声明，其中第二个就是这个事实。对陈述运行搜索`exact?`找到了同一个引理。

```lean
example {K V : Type*} [Field K] [AddCommGroup V] [Module K V] [FiniteDimensional K V]
    (f : V →ₗ[K] V) : Function.Injective f ↔ Function.Surjective f :=
  LinearMap.injective_iff_surjective
```

这个引理只要求一个除环`K`，因此比A1的陈述更为一般。
:::

::: solution exr:srch-time-imports
下面的命令`#f4time`测量进程中一条命令的用时。我们把它放进一个含有三次搜索的文件，分别配合三种导入各用一次。

```text
import Mathlib.Order.Basic
open Lean Elab Command in
elab "#f4time " c:command : command => do
  let t0 ← IO.monoMsNow
  elabCommand c
  let t1 ← IO.monoMsNow
  logInfo m!"{t1 - t0} ms"

#f4time example (a b c : ℕ) (h : a ≤ b) : a + c ≤ b + c := by exact?
#f4time example (a b : ℕ) (h : a < b) : a ≤ b := by exact?
#f4time example (a b : ℕ) : a + b = b + a := by exact?
```

在服务器负载下，三次搜索所用时间如下：

| 导入 | 第一次搜索 | 第二次 | 第三次 |
| --- | --- | --- | --- |
| `Mathlib.Order.Basic` | 4.7 s | 0.08 s | 0.15 s |
| `Mathlib` | 120.9 s | 0.37 s | 2.6 s |

第一次搜索用所有导入的声明构建第 1 步的树，进程级的全局引用会保留这棵树。之后的搜索复用同一棵树，所以只需承担第 2、3 步的开销。第二个文件中的第三次搜索比第二次更耗时。一个可能的原因是，Mathlib 中许多引理的结论形如`_ + _ = _ + _`，搜索会逐一测试它们，还会把两边互换后再测试。
:::

::: solution exr:srch-generalize
对$\mathbb{R}$的搜索得到`two_mul_le_add_sq a b`。证明仅需$(a - b)^2 \ge 0$和环的运算法则，因此在严格有序交换环中成立。

```lean
theorem F4.two_mul_le_add_sq {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (a b : α) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  nlinarith [sq_nonneg (a - b)]

#check two_mul_le_add_sq
```

```text
two_mul_le_add_sq.{u} {R : Type u} [CommSemiring R] [LinearOrder R] [ExistsAddOfLE R] [MulPosStrictMono R]
  [AddLeftReflectLE R] [AddLeftMono R] (a b : R) : 2 * a * b ≤ a ^ 2 + b ^ 2
```

Mathlib 中有一个同名引理，但没有前缀`F4`。它的类比我们的弱：它是一个交换半环，因此没有负元，并且只有少数几个序类。因此它也适用于$\mathbb{N}$，但我们的证明在那里失效，因为$a - b$在那里不是差。Mathlib 的证明无法使用$(a - b)^2$。一般化的版本需要更多工作，这就是为什么该库对所有这些类型只陈述一次。
:::

::: solution exr:srch-discrimination-tree
搜索用`forallTelescope`展开每个导入声明的类型，使假设成为局部变量，并且只保留结论。函数`InitEntry.fromExpr`把结论转换成一个标签列表：先是头常量及其参数个数，然后按顺序是各参数的标签。每个变量或未知量都成为标签`*`，它可以匹配任意项。该树按需构建：首次搜索需要时才以每批 6500 个声明为单位构建，并由进程全局引用保存，供后续搜索使用。

结论只是`?p`的引理只有标签`*`，含三个未知数的方程标签为`Eq * * *`。这样的引理会成为每个目标的候选。源代码把这两种形式从树中删除，放到单独的列表中，只在第一轮没有找到任何结果时才尝试它们。

结论是`↔`的引理会进入树中三次。一次保持原样，用于目标是`↔`的情形；另外两次分别加上`Iff.mp`和`Iff.mpr`，用于目标是其某一边的情形。答案随后会显示`.mp`或`.mpr`，如@exr:srch-exact-ten中的`Real.exp_lt_exp.mpr h`所示。搜索还会排除已弃用的名字和元编程相关的名字。
:::

::: solution exr:srch-history
论文指出，Lean 3 中`tidy`和`simp`的变体可以列出它们使用的脚本和引理。轨迹比搜索更快、更不易出错，因此该调用可以在文件 [@mathlib2020] 中用自身打印出的结果替换自己。

在 Lean 4 中，这是所有搜索策略的规则。策略`exact?`打印一条`exact`行；`apply?`打印一条`refine`行，列出剩余的目标。策略`simp?`打印一条`simp only`调用，并附上它所用引理的列表：

```lean
example (a b : ℝ) : (a + b) * 0 + a = a := by simp?
```

```text
Try this:
  [apply] simp only [mul_zero, zero_add]
```

好处与 Lean 3 相同：打印出来的这一行检查起来很省力，而且不依赖搜索。以后库发生变化，也不会让你的文件因搜索选中别的引理而失效。局限在于，这一行与库中的引理名绑定。引理被改名或弃用时，这一行就会失效，而调用`simp`可能仍然有效。另外，`simp only`列表可能很长，难以阅读。Mathlib 在证明的最后一步保留不带列表中`simp`，在其他地方要求用`simp only`，这样简化引理集合变化时，受影响的证明会更少。
:::
