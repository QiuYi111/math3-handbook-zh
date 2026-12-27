---
title: 练习
---

::: exercise exr:auto-one-tactic {level=1 lean=true}
用本章中的一个策略证明每个目标。对每个目标说明选用的策略及其原因。

```text
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := sorry
example : (7 : ℝ) / 2 - 1 / 2 = 3 := sorry
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := sorry
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := sorry
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := sorry
example (p q : Prop) : p ∧ q → q ∧ p := sorry
example : Continuous (fun x : ℝ => Real.exp x * x) := sorry
example : Nat.Prime 101 := sorry
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := sorry
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := sorry
```
:::

::: exercise exr:auto-simp-question {level=1 lean=true}
在这些目标上运行`simp?`之前，先猜猜它会打印哪些引理。然后运行并比较。变量都是自然数，`xs`是自然数列表，`s`是集合。

```text
example (xs : List ℕ) : xs ++ [] = xs := by simp?
example (a : ℕ) : (a * 1 + 0) ^ 1 = a := by simp?
example (n : ℕ) : 0 < n + 1 := by simp?
example {α : Type*} (s : Set α) : s ∩ s = s := by simp?
example (a b : ℕ) : ¬ (a ≠ b) ↔ a = b := by simp?
```
:::

::: exercise exr:auto-which-tactic {level=2 lean=true}
对每个目标，说明`ring`、`linarith`、`omega`、`positivity`中哪一个能证明它，并给出理由。然后在 Lean 中验证你的答案。如果某个目标它们都证明不了，请找一条能证明它的策略。

```text
(a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2
(x y : ℝ) (h : x ≤ y) : 2 * x ≤ x + y
(n : ℕ) : n - 3 ≤ n
(x y : ℝ) : 0 ≤ x ^ 2 + y ^ 2
(n : ℤ) : n % 2 = 0 ∨ n % 2 = 1
(x : ℤ) (h : x < 3) : x ≤ 2
(n : ℕ) : 0 < 2 ^ n
(a : ℝ) : a / 2 + a / 2 = a
(x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1
(n : ℕ) : n * 0 + 5 = 5
```
:::

::: exercise exr:auto-simp-lemma {level=2 lean=true}
定义 `F4.triple (n : ℕ) : ℕ := 3 * n`。陈述并证明引理 `F4.triple_add`：它说明 `F4.triple (a + b) = F4.triple a + F4.triple b`成立，并将其标注为 `@[simp]`。然后用 `simp`证明 `F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c`，并查看 `simp?` 打印出的那一行。为什么这个引理的这一方向适合`simp`？如果在同一组 simp 引理中采用相反方向，会出什么问题？
:::

::: exercise exr:auto-linear-combination {level=2 lean=true}
求出系数，并用 `linear_combination` 证明每个目标。 (a) 由 $x + 2y = 5$ 和 $3x - y = 1$，证明 $x = 1$。 (b) 由 $a = b + 1$ 和 $b^2 = 4$，证明 $a^2 - 2a + 1 = 4$。在 (b) 中，系数不是数。
:::

::: exercise exr:auto-casts {level=2 lean=true}
对任意 `n : ℕ`，证明下列命题。(a) `((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n`。(b) 在假设 `1 ≤ n` 下证明 `((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1`，先用 `push_cast` 证明一次，再用 `omega` 证明一次。(c) 说明去掉该假设后 (b) 不成立。(d) 由 `h : ((n : ℝ) - 1) ^ 2 = 0` 证明 `n = 1`。
:::

::: exercise exr:auto-gcongr {level=2 lean=true}
用 `gcongr` 证明：(a) 由 $0 \le x$ 和 $x \le y$ 证明 $x^3 + 1 \le y^3 + 1$；(b) 由 $0 < b$ 和 $b \le c$ 证明 $1/c \le 1/b$；(c) 由 $x \le y$ 证明 $e^x \le e^y$。在 (b) 中，去掉假设 $0 < b$，然后查看 `gcongr` 留下的目标。去掉该假设后，该命题还成立吗？
:::

::: exercise exr:auto-congruence-by-hand {level=2 lean=true}
设 $f : \mathbb{N} \to \mathbb{N}$，且 $f(f(f(a))) = a$ 和 $f(f(f(f(f(a))))) = a$ 成立。在纸上只用“相等的论元得到相等的值”这一规则证明 $f(a) = a$。然后用 `grind` 证明，再用两次重写证明一次。
:::

::: exercise exr:auto-farkas-two {level=3 lean=true}
(a) 找出非负系数，使 $2x \ge 3$ 和 $x \le 1$ 组合后得到矛盾 $c \le 0$，并与 $c > 0$ 对照。(b) 对 $x + y \ge 4$、$x - y \le 0$ 和 $y \le 1$ 做同样的事。(c) 用手算，按傅里叶-莫茨基方法从 (b) 的方程组中消去 $y$，并找出 $x$ 中的矛盾。用 `linarith` 检验 (a) 和 (b)。
:::

::: exercise exr:auto-simp-loop {level=3 lean=true}
引理 `add_comm` 把 `a + b` 改写为 `b + a`，所以看起来会让 `simp [add_comm]` 循环。请验证 `simp [add_comm]` 能对自然数证明 `a + b = b + a`，并解释它为什么会停下来。然后说明为什么这不能解决 7.1 节中的 `F4.f_eq` 和 `F4.g_eq`，并用 `simp` 和一组不会循环的引理证明 `F4.f n = n`。
:::

::: exercise exr:auto-omega-linarith {level=3 lean=true}
对每个自然数目标 $a, b$，尝试 `omega` 和 `linarith`：(a) $a \le (a - b) + b$；(b) $(a - b) + b = a$，前提为 $b \le a$；(c) $a - (a - b) = \min(a, b)$。根据每种策略对自然数减法的了解，解释结果。Mathlib 中哪个引理能一步证明 (b)？
:::

::: exercise exr:auto-ringnf-compute {level=3 compute=true}
使用第7.3节的程序`examples/F4/ringnf`，计算$(x_1 + \dots + x_k)^n$在$1 \le k \le 4$和$1 \le n \le 6$情况下的标准形式中的单项式个数以及系数之和。猜测公式，并证明它们。这些结果说明了`ring`在$(a + b + c)^n$上于@fig:auto-timing中的运行时间吗？
:::

::: exercise exr:auto-fm-compute {level=3 compute=true}
取第7.6节的方程组：$27 \le 11x + 13y \le 45$和$-10 \le 7x - 9y \le 4$。通过傅里叶-莫茨金消元法（使用程序`examples/F4/fm`或手动计算）消去$y$，求出$x$的有理数解区间。然后检查该区间内每一个整数$x$，是否对应一个整数$y$。这说明了什么？为什么`linarith`无法找到它？
:::

::: exercise exr:auto-nlinarith-hints {level=3 lean=true}
证明下列不等式，对实数成立，使用`nlinarith`并尽可能少的提示。写出每个提示背后的恒等式。（a）$ab \le ((a + b)/2)^2$。（b）$ab + bc + ca \le a^2 + b^2 + c^2$。（c）$a^3 + b^3 \ge a^2 b + a b^2$对于$a, b \ge 0$。验证在没有提示的情况下（b）不成立。
:::

::: exercise exr:auto-aesop-rule {level=3 lean=true}
将奇数定义为一个归纳谓词：

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)
```

说明 `aesop` 不能证明 `F4.Od 5`，并查看它的提示信息。加入子句 `(add safe constructors F4.Od)` 后，使其成功，并阅读 `aesop?` 打印出的脚本。为什么这个谓词的构造规则是安全的？
:::

::: exercise exr:auto-omega-shadows {level=4 source=pugh1991}
阅读 Pugh 的论文中关于深影（dark shadow）和灰影（grey shadow）的描述。对于下界 $l \le a y$、上界 $b y \le u$，且 $a, b > 0$ 时，实影满足不等式 $b l \le a u$，深影满足 $a u - b l \ge (a - 1)(b - 1)$。为 @exr:auto-fm-compute 中的方程组计算这两种影。说明这个方程组为什么需要灰影，以及为什么本书所固定版本的 Lean 中的 `omega` 在它上面失败。
:::

::: exercise exr:auto-grind-congruence {level=4 source=nelson1980}
阅读Nelson与Oppen的同余闭包算法。手动运行该算法于@exr:auto-congruence-by-hand：列出各项，每项初始作为一个类，每次合并后写出新的类。然后证明该算法是正确的：同一类中两个项之间的每一个等式，均可由假设通过自反性、对称性、传递性和同余性推导得出。
:::
