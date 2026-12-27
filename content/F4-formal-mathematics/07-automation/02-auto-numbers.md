---
title: 数
---

纸上的证明会说“因为$2^{10} = 1024$”或“因为 97 是质数”，然后继续往下写。在 Lean 中，像`1024`这样的数也是一个普通的项，数之间的等式同样需要证明。本节介绍能计算这类证明的策略，以及能判定整数上线性算术的`omega`。

## 范数数值

策略`norm_num`计算由数和算术运算构成的表达式，只要能定义这些运算的类型都可以：

```lean
example : (2 : ℝ) ^ 10 = 1024 := by norm_num
example : (3 : ℚ) / 4 + 1 / 4 = 1 := by norm_num
example : (17 : ℤ) ∣ 289 := by norm_num
example : Nat.Prime 97 := by norm_num
example : ¬ Nat.Prime 91 := by norm_num
```

它用引理证明计算的每一步，并且按机器存储数字的方式计算，而不是按零的后继计算。内核对这种数有快速的內建运算，所以检查证明也很快。Mathlib 为更多函数添加了扩展。对`Nat.Prime`，这个扩展会计算出该数大于 1 的最小因数，并附带证明。当这个因数等于该数本身时，该数是质数。对$91 = 7 \cdot 13$，因数是 7。有了这个扩展，`norm_num`在本书的服务器上证明了 1 000 003 是质数，用时不超过 1000 个心跳，这是第 7.6 节中衡量工作量的单位。

`norm_num`也会用 simp 集合运行`simp`，所以能关闭许多数与变量混合的目标，例如`x + 0 * 3 = x`。用`norm_num [h]`可以给它更多引理，用法和`simp`一样。

## 决定

第 4.7 节介绍了类`Decidable`。`Decidable p`的一个实例是一个算法，它返回`p`的证明或`¬ p`的证明。策略`decide`在内核中运行这个算法。当答案是“真”时，结果就是`p`的证明：

```lean
example : 2 ^ 10 = 1024 := by decide
example : ∀ n < 10, n * n < 100 := by decide
example : Nat.Prime 97 := by decide
```

第二个目标在有界范围内量化，实例会逐一检查这十种情况。内核通过展开定义来计算，速度很慢，而且`decide`有上限。对`Nat.Prime 1009`，它失败并报出`maximum recursion depth has been reached`。变体`decide +kernel`跳过推演器的第一次求值，直接询问内核；它证明了`Nat.Prime 1009`，没有碰到上限。对大数来说，`norm_num`是更好的工具。

`decide`需要一个没有自由变量的目标，还需要一个可判定的实例。含有类型为`ℝ`的自由变量的目标两样都没有：

```text
example (x : ℝ) : x ^ 2 = 4 → x = 2 := by decide
error: Expected type must not contain free variables
  x ^ 2 = 4 → x = 2
```

这两种策略体现了两种自动化思路。`norm_num`从引理一步步构建证明。`decide`运行一个正确性已由定理保证的算法，内核因为有这个定理而信任结果。下一个定义讲的就是第二种思路。

::: definition def:auto-decision-procedure (判定过程) {lean="none: a notion about algorithms and classes of statements, not one declaration"}
一类语句的**判定过程**是一个算法：它接受这类语句中的一条，在有限步后停止，并且恰好在该语句为真时回答“真”。在 Lean 中，判定过程是一个策略，它在回答“真”时还会返回一个证明。
:::

## 欧米伽

策略`omega`能判定`ℕ`和`ℤ`上的线性算术。它的目标和前提是整数变量的线性表达式之间的等式、不等式和常数整除关系。线性表达式是常数与变量的乘积之和。`omega`还认识`/`、被常数`%`取模运算，以及`ℕ`上的减法，这种减法结果小于零时取零：

```lean
example (n : ℕ) (h : n % 2 = 1) : (n + 1) % 2 = 0 := by omega
example (a b : ℕ) (h : a ≤ b) : b - a + a = b := by omega
example (a b : ℕ) (h : a - b = 3) : a = b + 3 := by omega
example (x y : ℤ) (h1 : 2 * x + 3 * y = 7) (h2 : x - y = 1) : x = 2 := by omega
example (x : ℤ) (h : 3 * x = 5) : False := by omega
```

最后一个结论在`ℚ`上不成立，因为那里$x = 5/3$，但在`ℤ`上成立，`omega`能分辨其中的差别。在`ℕ`中做减法`b - a`时，`omega`会分成两种情况：$a \le b$和$b < a$，这时`b - a`是$b - a$或$0$。

当`omega`失败时，它会打印出满足它能读懂的前提、但不满足目标的变量取值。两个变量的乘积，或任何其他非线性项，对`omega`来说都是一个原子：一个新变量，它对它一无所知。这里它就把`a * b`当作这样的原子来读：

```text
example (a b : ℕ) (h : a * b = 6) : a ≤ 6 := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  c ≥ 7
where
 c := ↑a
```

在`ℝ`上，`omega`什么也读不到，只说`No usable constraints found`。要处理实数，请用第 7.4 节的`linarith`。

整数上的线性算术有判定过程。这是逻辑学中的一个古老定理。

::: proposition prop:auto-presburger (普雷斯伯格) {lean="none: a theorem about a first-order theory; its proof by quantifier elimination belongs to F8"}
关于整数的一阶语句，如果只由变量、常量$0$和$1$、加法、序$<$、逻辑联结词和量词构成，就存在判定过程。不允许两个变量相乘。
:::

普雷斯伯格在 1929 年通过逐个消去量词证明了这一点 [@presburger1929]。如果允许乘法，就不存在判定过程，这是由 F2 陈述、F5 证明的不完备性定理给出的。`omega`能处理内部不含量词的语句，这类语句在证明中很常见。第 7.6 节说明，Lean 的`omega`还不能判定所有这类语句。

## 类型转换

数`n : ℕ`和数`(n : ℤ)`是不同的项。第二个是把`n`转换成`ℤ`的结果，在目标显示中写作`↑n`。证明常要在`ℕ`、`ℤ`、`ℚ`和`ℝ`之间转换，而转换会妨碍其他策略。策略`push_cast`用`Nat.cast_add`这样的引理把转换往里推，让转换落到变量上：

```lean
example (n : ℕ) : ((n + 1 : ℕ) : ℤ) = (n : ℤ) + 1 := by push_cast; ring
```

策略`norm_cast`把转换往外推，而`exact_mod_cast h`可以用一个只在转换上与目标不同的假设`h`来关闭目标：

```lean
example (a b : ℕ) (h : (a : ℤ) + 2 = b) : a + 2 = b := by exact_mod_cast h
example (a b : ℕ) (h : a + 2 = b) : (a : ℝ) + 2 = b := by exact_mod_cast h
```

从`ℕ`到`ℤ`的转换保持加法和乘法。减法不同：`((5 - 7 : ℕ) : ℤ)`等于$0$，而不是$-2$。所以，只有当能证明$b \le a$时，`push_cast`才会把转换推进`a - b`。请给出这个前提，或者用`omega`，它知道自然数减法的规则：

```lean
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by push_cast [h]; ring
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by omega
```

没有`[h]`，`push_cast`会把转换留在`a - b`上，于是`ring`在目标`↑(a - b) = ↑a - ↑b`上失败。

::: check chk:auto-numbers
1. 为什么`decide`能证明`Nat.Prime 97`却在`Nat.Prime 1009`处停止，而`norm_num`却能证明两者？
2. `omega`是否证明了`∀ x : ℤ, 2 * x ≠ 1`？是否证明了`(x : ℤ) * x ≥ 0`？为什么？
3. `((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ)`对所有`a b : ℕ`都成立吗？
:::
