---
title: 答案与解法
---

## 检查题的答案

::: answer chk:auto-simp
1. 它将目标替换为正规形，然后停止。证明接着针对新的目标继续。`simp`只有在完全无法重写任何东西时才失败，此时会出现`simp made no progress`。
2. 它将`2 * n`改写为`F4.double n`，而`F4.double_eq`又将`F4.double n`改写回`2 * n`，所以这两个引理形成了循环。它的右边也不比左边更简单。
3. `simp?`打印出的`simp only [...]`这一行。它写明了所用的引理，因此更改 simp 集合不会改变它的行为。
:::

::: answer chk:auto-numbers
1. `decide`通过在内核中展开定义来计算`Decidable (Nat.Prime n)`的实例；对于 1009，这会达到递归上限。`norm_num`用最小因数和内核对数值的快速算术来证明素性，因此数字大小的影响要小得多。
2. 第一个：是。方程$2x = 1$没有整数解，因为$2x$是偶数，这是`ℤ`上的线性推理。第二个：否。对`omega`，`x * x`是一个原子$a$，它报告了可能的反例$a \le -1$。请改用`nlinarith`或`positivity`。
3. 不对。对$a = 5$和$b = 7$，左边是$0$，右边是$-2$。当$b \le a$时，等式成立。
:::

::: answer chk:auto-algebra
1. 第一个：是，因为它在任何交换环中都成立。第二个：否，因为`ring`推得出`a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2`：它的正规形不涉及`ZMod 2`中的等式$2 = 0$。`grind`可以证明这一点。
2. 把两式相减：得到`linear_combination h1 - h2`，其中`h1 : 2 * x + y = 3`和`h2 : x + y = 2`。
3. 在 Lean 中，$x / 0 = 0$，因此`x * (x + 1) / x = x + 1`在$x = 0$时是假的。策略无法证明一个假的目标。`field_simp`使用上下文中的假设，并证明像$2 \ne 0$这样关于数值的附带条件，但它无法计算事实$x \ne 0$。
:::

::: answer chk:auto-inequalities
1. 把假设写成$x - 2 \le 0$、$y - 3 \le 0$和$6 - x - y \le 0$。以系数$1, 1, 1$相加，得到$1 \le 0$。
2. 点$x = 8/7$、$y = 10/7$满足$x + 2y = 4$和$3x - y = 2$，且满足$x > 1$。若有`x ≤ 1`的证书，就能证明$x \le 1$在该集合的每一点都成立，所以这样的证书不存在。
3. `0 < x ^ 2`在$x = 0$时不成立，而平方的符号只能是$\ge 0$。在`x ^ 2 + 1`中，平方为$\ge 0$且$1 > 0$，所以和是$> 0$。
:::

::: answer chk:auto-search
1. 不对。当$p$为假、$q$为真时，$p \to q$和$\neg p$成立，而$\neg q$不成立。`tauto`会失败，其消息会显示目标。
2. 这些类是$\{b, f(a)\}$、$\{c, f(b)\}$、$\{a\}$和$\{f(c)\}$，取反的目标$f(c) \ne c$不会导出矛盾。该目标不可证：取$f(n) = n + 1$、$a = 0$、$b = 1$和$c = 2$即可。
3. 命题逻辑是可判定的，`tauto`对它是完备的。`aesop`在一种不存在完备搜索的逻辑中，用有限的一组规则和限制来搜索，所以它可能在找到证明之前就停下。
:::

::: answer chk:auto-limits
1. 原因有三种：目标为假；目标超出该策略的范围，例如出现了原子；或者该策略不完备或超时。`omega`打印的反例可以说明第一种。错误信息中的原子可以说明第二种。更简单的情形或更大的`maxHeartbeats`可以说明第三种。
2. 心跳数统计已分配的内存，在各台机器上相同。秒数取决于机器及其负载，所以用秒作限制时，证明可能在一台机器上通过，在另一台上失败。
3. 请写出引理名，或者让`simpa`来关闭目标：

```lean
example (a b : ℕ) (h : a = b) : a + 0 = b := by rw [add_zero]; exact h
example (a b : ℕ) (h : a = b) : a + 0 = b := by simpa using h
```

第二种写法仍然使用 simp 集合，但它会关闭目标，因此更改 simp 集合不会给下一行留下不同的目标。
:::

## 解答

::: solution exr:auto-one-tactic
`ring`证明了恒等式，`norm_num`证明了数值与质数，`omega`证明了余数，`linarith`证明了链，`positivity`证明了指数与平方的和。`tauto`证明了逻辑，`fun_prop`证明了连续性，`field_simp`用`hx`证明了分数，`gcongr`证明了和。

```lean
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := by ring
example : (7 : ℝ) / 2 - 1 / 2 = 3 := by norm_num
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by omega
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := by linarith
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := by positivity
example (p q : Prop) : p ∧ q → q ∧ p := by tauto
example : Continuous (fun x : ℝ => Real.exp x * x) := by fun_prop
example : Nat.Prime 101 := by norm_num
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := by field_simp
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by gcongr
```
:::

::: solution exr:auto-simp-question
在本书的固定版本中，`simp?`按顺序打印了以下几行：

```text
simp only [List.append_nil]
simp only [mul_one, add_zero, pow_one]
simp only [lt_add_iff_pos_left, Order.lt_add_one_iff, zero_le]
simp only [Std.le_refl, inf_of_le_left]
simp only [ne_eq, Decidable.not_not]
```

第三条和第四条较难猜。对`0 < n + 1`，simp 集合通过一个关于序的引理来重写目标，而`s ∩ s`是集合格中的下确界`s ⊓ s`。Mathlib 的其他版本可能会打印别的名称。
:::

::: solution exr:auto-which-tactic
表格给出本书固定版本下的结果；有标记表示该策略证明了目标。

| 目标 | `ring` | `linarith` | `omega` | `positivity` |
| --- | --- | --- | --- | --- |
| $(a + b)^2 = a^2 + 2ab + b^2$ | 是 | 是 | | |
| $2x \le x + y$ | | 是 | | |
| $n - 3 \le n$ 在 `ℕ` | | | 是 | |
| $0 \le x^2 + y^2$ | | | | 是 |
| $n \% 2 = 0 \lor n \% 2 = 1$ | | | 是 | |
| $x < 3 \to x \le 2$ 在 `ℤ` | | 是 | 是 | |
| $0 < 2^n$ | | | | 是 |
| $a/2 + a/2 = a$ | | 是 | | |
| $0 \le x^2 - 2x + 1$ | | | | |
| $n \cdot 0 + 5 = 5$ | 是 | 是 | 是 | |

`omega`只在`ℕ`和`ℤ`上成立，`positivity`只对形如`0 < e`、`0 ≤ e`或`e ≠ 0`的目标有效。有两个结果出人意料。`linarith`证明了第一个等式，因为它会先把乘积和幂展开成单项式，再开始工作。每个二次单项式都成为一个原子，然后等式两边成了这些原子的同一个线性表达式。`linarith`也证明了第六个目标，因为它在`ℤ`上把$x < 3$替换为$x + 1 \le 3$。目标$0 \le x^2 - 2x + 1$需要用到平方$(x - 1)^2$：`positivity`看到的只是差，其他策略看不到平方。

```lean
example (x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1 := by nlinarith [sq_nonneg (x - 1)]
```
:::

::: solution exr:auto-simp-lemma
```lean
def F4.triple (n : ℕ) : ℕ := 3 * n

@[simp] theorem F4.triple_add (a b : ℕ) :
    F4.triple (a + b) = F4.triple a + F4.triple b := by
  unfold F4.triple; ring

example (a b c : ℕ) :
    F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c := by
  simp only [F4.triple_add]
```

`simp?`打印出`simp only [F4.triple_add, Nat.add_left_cancel_iff]`。运行那一行时，未使用的 simp 参数检查器会指出`Nat.add_left_cancel_iff`是不必要的，因此上面的证明只保留`F4.triple_add`。这个引理把`F4.triple`向内推到变量上，就像`Nat.cast_add`把类型转换推入一样。然后其他 simp 引理就能处理这些和。如果把反方向的引理也放进同一个 simp 集合，两个引理就会来回重写，就像`F4.f_eq`和`F4.g_eq`这样。
:::

::: solution exr:auto-linear-combination
(a) $(x + 2y - 5) + 2(3x - y - 1) = 7x - 7$，所以目标$x - 1 = 0$是除以 7 的和。(b) 目标是$(a - 1)^2 - 4 = 0$。由$a - b - 1 = 0$乘以$a - 1 + b$可得$(a - 1)^2 - b^2$，而$b^2 - 4$是第二个假设。

```lean
example (x y : ℝ) (h1 : x + 2 * y = 5) (h2 : 3 * x - y = 1) : x = 1 := by
  linear_combination (h1 + 2 * h2) / 7
example (a b : ℝ) (h1 : a = b + 1) (h2 : b ^ 2 = 4) : a ^ 2 - 2 * a + 1 = 4 := by
  linear_combination (a - 1 + b) * h1 + h2
```
:::

::: solution exr:auto-casts
```lean
example (n : ℕ) : ((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n := by push_cast; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by push_cast [h]; ring
example (n : ℕ) (h : 1 ≤ n) : ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by omega
example : ¬ ∀ n : ℕ, ((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1 := by
  intro h
  have h0 := h 0
  norm_num at h0
example (n : ℕ) (h : ((n : ℝ) - 1) ^ 2 = 0) : n = 1 := by
  have : (n : ℝ) = 1 := by nlinarith [sq_nonneg ((n : ℝ) - 1)]
  exact_mod_cast this
```

对 (c)，$n = 0$在`ℕ`中得到$0 - 1 = 0$，所以左边是$0$，右边是$-1$。对 (d)，`nlinarith`由两个不等式在`ℝ`上证明了该等式，`exact_mod_cast`去掉了类型转换。
:::

::: solution exr:auto-gcongr
```lean
example (x y : ℝ) (hx : 0 ≤ x) (h : x ≤ y) : x ^ 3 + 1 ≤ y ^ 3 + 1 := by gcongr
example (b c : ℝ) (hb : 0 < b) (h : b ≤ c) : 1 / c ≤ 1 / b := by gcongr
example (x y : ℝ) (h : x ≤ y) : Real.exp x ≤ Real.exp y := by gcongr
```

没有`hb`时，`gcongr`留下目标`0 < b`。此时该命题为假：取$b = -1$和$c = 1$，它说的是$1 \le -1$。
:::

::: solution exr:auto-congruence-by-hand
记$f^k(a)$为把$f$应用$k$次的结果。由第一个假设和同余关系，$f^5(a) = f^2(f^3(a)) = f^2(a)$，所以第二个假设给出$f^2(a) = a$。然后$f^3(a) = f(f^2(a)) = f(a)$，再由第一个假设得到$f(a) = a$。

```lean
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by grind
example (f : ℕ → ℕ) (a : ℕ) (h1 : f (f (f a)) = a)
    (h2 : f (f (f (f (f a)))) = a) : f a = a := by
  have h3 : f (f a) = a := by rw [h1] at h2; exact h2
  rw [h3] at h1; exact h1
```

第一条`rw`把`h2`中内层的`f (f (f a))`换成`a`，第二条则把`h1`中内层的`f (f a)`换成`a`。
:::

::: solution exr:auto-farkas-two
(a) $1 \cdot (3 - 2x) + 2 \cdot (x - 1) = 1$，所以$3 - 2x \le 0$与两倍的$x - 1 \le 0$之和为$1 \le 0$。(b) 对$4 - x - y \le 0$、$x - y \le 0$和$y - 1 \le 0$分别取系数$1, 1, 2$，和为$2 \le 0$。(c) 上界是$y \le 1$，下界是$y \ge 4 - x$和$y \ge x$。这两对给出$4 - x \le 1$和$x \le 1$，即$x \ge 3$和$x \le 1$。消去$x$可得$3 \le 1$。这一步消去所用的乘数仍然是$1, 1, 2$。

```lean
example (x : ℝ) (h1 : 2 * x ≥ 3) (h2 : x ≤ 1) : False := by linarith
example (x y : ℝ) (h1 : x + y ≥ 4) (h2 : x - y ≤ 0) (h3 : y ≤ 1) : False := by linarith
```
:::

::: solution exr:auto-simp-loop
`add_comm`只交换它的变量，而`simp`只有在结果的项按固定顺序更小时才使用这类引理。因此它会把`b + a`重写成`a + b`，或反过来，但绝不会再改回去。`F4.f_eq`和`F4.g_eq`不是置换：它们改变了函数，两个结果一样大，所以`simp`每次都会用上它们。请保留一个方向，展开另一个函数：

```lean
example (a b : ℕ) : a + b = b + a := by simp [add_comm]

def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl

example (n : ℕ) : F4.f n = n := by simp [F4.f_eq, F4.g]
```
:::

::: solution exr:auto-omega-linarith
`omega`证明了全部三个目标。`linarith`在 (a) 和 (b) 上失败，即使加上假设$b \le a$也一样：对它来说，`a - b`是一个原子，是跟$a$和$b$都没有关系的新变量。`omega`知道`ℕ`的减法规则：它分两种情形，当$b \le a$时，$a - b$是通常的差，而当$a < b$时，$a - b = 0$。在`ℝ`上，`linarith`立刻证明了$(a - b) + b = a$。(b) 用到的引理是`Nat.sub_add_cancel`。

```lean
example (a b : ℕ) : a ≤ a - b + b := by omega
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := by omega
example (a b : ℕ) : a - (a - b) = min a b := by omega
example (a b : ℝ) : a - b + b = a := by linarith
example (a b : ℕ) (h : b ≤ a) : a - b + b = a := Nat.sub_add_cancel h
```
:::

::: solution exr:auto-ringnf-compute
包中用于测试的函数`counts`计算关于变量$a, b, c, d$的幂，测试`TestCounts`会打印它的结果：

```go file=examples/F4/ringnf/ringnf_test.go region=count
// counts returns the number of monomials and the sum of the coefficients
// of the normal form of (x1 + ... + xk)^n, with the variables a, b, c, d.
func counts(k, n int) (int, *big.Int) {
    vars := []string{"a", "b", "c", "d"}
    sum := variable(vars[0])
    for _, v := range vars[1:k] {
        sum = Add(sum, variable(v))
    }
    p := Pow(sum, n)
    total := new(big.Int)
    for _, c := range p {
        total.Add(total, c)
    }
    return len(p), total
}
```

对$k = 3$，它打印计数$3, 6, 10, 15, 21, 28$和总和$3, 9, 27, 81, 243, 729$；对$k = 4$，它打印计数$4, 10, 20, 35, 56, 84$和总和$4^n$。单项式的个数是$\binom{n + k - 1}{k - 1}$，系数之和是$k^n$。

关于$k$个变量的$n$次单项式是一串指数$e_1 + \dots + e_k = n$，满足$e_i \ge 0$。排一行，放$n$个星号和$k - 1$个竖线；第一个竖线前的星号给出$e_1$，前两个竖线之间的星号给出$e_2$，依此类推。这是一个一一对应，这样的排列共有$\binom{n + k - 1}{k - 1}$种。求和时，令每个变量都等于$1$：幂变成$k^n$，每个单项式变成它的系数。

对$(a + b + c)^n$，计数为$(n + 1)(n + 2)/2$，在$n = 2$到$n = 16$之间从 6 增长到 153，系数按$3^n$增长。`ring`会构建两边的正规形，因此它的耗时随两者增长，而且比计数增长得更快：在@fig:auto-timing时，它增长了约 70 倍。
:::

::: solution exr:auto-fm-compute
测试`TestPugh`把每个边界写成一个`Ineq`，求解这个方程组，消去$y$，并在影子附近搜索整数点：

```go file=examples/F4/fm/fm_test.go region=pugh
sys := []Ineq{
    ineq(false, -27, -11, -13), // 27 <= 11x + 13y
    ineq(false, 45, 11, 13),    // 11x + 13y <= 45
    ineq(false, 10, -7, 9),     // -10 <= 7x - 9y
    ineq(false, 4, 7, -9),      // 7x - 9y <= 4
}
x, _ := Solve(sys, 2)
t.Logf("rational solution %v", x)
// eliminate y and print the inequalities without y
rows := make([]row, len(sys))
for i, q := range sys {
    rows[i] = row{Ineq: q}
}
for _, r := range eliminate(rows, 1) {
    t.Logf("%v x <= %v", r.A[0], r.B)
}
// search the integer points with x in [0, 3] and y in [-5, 5]
found := 0
for i := int64(0); i <= 3; i++ {
    for j := int64(-5); j <= 5; j++ {
        if Satisfies(sys, []*big.Rat{rat(i), rat(j)}) {
            found++
        }
    }
}
t.Logf("integer solutions: %d", found)
```

```text
rational solution [3/2 3/2]
0/1 x <= 234/1
190/1 x <= 457/1
-190/1 x <= -113/1
0/1 x <= 126/1
integer solutions: 0
```

有理数解为 $113/190 \le x \le 457/190$，约为 $0.59 \le x \le 2.41$。该区间内的整数是 $1$ 和 $2$。对于 $x = 1$，$y$ 的界限为 $16/13 \le y \le 17/9$，约为 $1.23$ 到 $1.89$；对于 $x = 2$，其界限为 $10/9 \le y \le 23/13$，约为 $1.11$ 到 $1.77$。这两个区间都不含整数，所以该方程组没有整数解。`linarith` 在有序域上成立，而且根据 Farkas 引理，只有不存在有理数解时才有证明。这里 $(3/2, 3/2)$ 是一个有理数解，所以不存在证明。
:::

::: solution exr:auto-nlinarith-hints
(a) $((a + b)/2)^2 - ab = (a - b)^2/4$. (b) $a^2 + b^2 + c^2 - ab - bc - ca = \frac{1}{2}((a - b)^2 + (b - c)^2 + (c - a)^2)$. (c) $a^3 + b^3 - a^2 b - a b^2 = (a + b)(a - b)^2$，两个非负因数的乘积。没有提示时，`nlinarith`在 (b) 中失效。

```lean
example (a b : ℝ) : a * b ≤ ((a + b) / 2) ^ 2 := by nlinarith [sq_nonneg (a - b)]
example (a b c : ℝ) : a * b + b * c + c * a ≤ a ^ 2 + b ^ 2 + c ^ 2 := by
  nlinarith [sq_nonneg (a - b), sq_nonneg (b - c), sq_nonneg (c - a)]
example (a b : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) : a ^ 3 + b ^ 3 ≥ a ^ 2 * b + a * b ^ 2 := by
  nlinarith [mul_nonneg (add_nonneg ha hb) (sq_nonneg (a - b))]
```
:::

::: solution exr:auto-aesop-rule
没有`F4.Od`的规则，`aesop`立刻失效：

```text
error: Tactic `aesop` failed, made no progress
Initial goal:
  ⊢ F4.Od 5
```

借助该语句，可证明目标，且`aesop?`打印出步骤：

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)

example : F4.Od 5 := by aesop (add safe constructors F4.Od)
example : F4.Od 5 := by
  apply F4.Od.step
  apply F4.Od.step
  apply F4.Od.one
```

一个规则是安全的，是指它不会把可证明的目标变成不可证明的目标。构造规则`step`只适用于目标`F4.Od (n + 2)`，并留下`F4.Od n`。如果`F4.Od (n + 2)`可证明，那么它的证明必须以`step`结尾，因为`one`只能证明`F4.Od 1`，所以`F4.Od n`也可证明。构造规则`one`不留下任何目标。
:::

::: solution exr:auto-omega-shadows
在本题的记号下，该系统对$y$、$27 - 11x \le 13y$和$7x - 4 \le 9y$有兩個下界，对$13y \le 45 - 11x$和$9y \le 7x + 10$有兩個上界。这四组配对得到：

| 配对 | 实影 | 暗影 |
| --- | --- | --- |
| $27 - 11x \le 13 y$, $13 y \le 45 - 11x$ | $234 \ge 0$ | $234 \ge 144$ |
| $27 - 11x \le 13 y$, $9 y \le 7x + 10$ | $190x \ge 113$ | $190x \ge 209$ |
| $7x - 4 \le 9 y$, $13 y \le 45 - 11x$ | $190x \le 457$ | $190x \le 361$ |
| $7x - 4 \le 9 y$, $9 y \le 7x + 10$ | $126 \ge 0$ | $126 \ge 64$ |

实影是$113/190 \le x \le 457/190$，包含整数 1 和 2。暗影是$209/190 \le x \le 361/190$，大约在 $1.1$ 到 $1.9$ 之间，不含整数。如果暗影中有整数点，就能证明存在解；如果实影为空，就证明无解。这里两种情况都不成立，所以 Omega 测试必须搜索灰影：这是一组有限个更小的问题，每个问题都有一个关于$y$的方程，测试都能精确求解。Lean 在该版本（pin）的`omega`既没有暗影也没有灰影，正如它的文档所说。它在实影中没有发现矛盾，因此报告可能存在反例。
:::

::: solution exr:auto-grind-congruence
这些项是$a, f(a), f^2(a), f^3(a), f^4(a), f^5(a)$，开始时各自单独成一类。

1. 假设$f^3(a) = a$合并$\{a, f^3(a)\}$。
2. 同余：$f^3(a)$与$a$在同一类，所以$f^4(a)$与$f(a)$也在同一类：$\{f(a), f^4(a)\}$。
3. 同余：$f^4(a)$与$f(a)$在同一类，所以$f^5(a)$与$f^2(a)$也在同一类：$\{f^2(a), f^5(a)\}$。
4. 假设$f^5(a) = a$合并$\{a, f^2(a), f^3(a), f^5(a)\}$。
5. 同余：$f^2(a)$与$a$在同一类，所以$f^3(a)$与$f(a)$也在同一类。六个项现在都在同一类，所以$f(a) = a$。

可靠性：我们用归纳法证明，任意两个同一类中的项都由假设和四条规则推出相等。开始时每类只有一个项，且$t = t$由自反性成立。由假设$s = t$进行的合并，把$s$所在的类与$t$所在的类合并。对于$u$在第一个类中、$v$在第二个类中，$u = s$和$t = v$由归纳法成立，$u = v$由传递性得出。由同余进行的合并，把$f(s)$所在的类与$f(t)$所在的类合并，其中$s = t$由归纳法成立；同余给出$f(s) = f(t)$，其余部分同上。对称性给出相反方向的等式。
:::
