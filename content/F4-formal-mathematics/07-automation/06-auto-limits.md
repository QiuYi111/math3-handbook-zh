---
title: 自动化做不到的事
---

本章的每种策略都能解决一类问题，但也都有局限。有些局限来自数学本身：没有程序能判定所有命题。另一些局限来自时间，以及 Mathlib 变化时证明也会随之改变。本节展示这些局限，并说明如何应对。

## 没有策略能判定一切

第 7.2 节至 7.4 节的各类问题都是可判定的：交换环中的等式、有序域上的线性算术、普雷萨格尔算术。带乘法的算术不是，一般的一阶逻辑也不是。所以，没有策略能证明每个真命题，第 7.5 节的搜索策略也必须在某处停下。停下时，命题仍可能是真的。

策略在自己的问题类里也可能不完备。固定版本中`omega`的文档说：“它还不是完整的判定过程（没有‘暗影’或‘灰影’）。”下面这个方程组展示了这一缺口，它出现在`grind`的文档中：

```text
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  -10 ≤ 7*a - 9*b ≤ 4
  27 ≤ 11*a + 13*b ≤ 45
where
 a := x
 b := y
```

该方程组有有理解$x = y = 3/2$，所以`linarith`在`ℤ`和`ℚ`上也会失败。但它没有整数解。第 7.4 节的消元计算的是实影，即有理数解集的投影。在整数范围内，实影上的点未必能提升为整数点。Pugh [@pugh1991] 的 Omega 测试中的暗影是一个更小的集合，它的整数点总能提升。当暗影没有整数点而实影有整数点时，Omega 测试会搜索其余部分，即灰影。Lean 的`omega`在这些步骤之前就停下，并报告一个可能的反例。`grind`能证明该目标：

```lean
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by grind
```

## 原子

实践中大多数失败的原因更简单：策略把目标的一部分当作一个原子，也就是一个不可再分的整体。对`linarith`来说，`Real.log x`是一个原子，因此它无法证明$\ln x \le x - 1$。把这个引理给它，它就能证明：

```lean
example (x : ℝ) (h : 0 < x) : Real.log x ≤ x - 1 := by
  have := Real.log_le_sub_one_of_pos h
  linarith
```

对`omega`来说，`2 ^ n`是一个原子，因此它无法证明对$n \ge 2$成立的$2n \le 2^n$。在这里，归纳法给出了`omega`缺少的那一步：

```lean
example (n : ℕ) (h : 2 ≤ n) : 2 * n ≤ 2 ^ n := by
  induction n, h using Nat.le_induction with
  | base => norm_num
  | succ k hk ih => rw [pow_succ]; omega
```

在这一步中，目标为$2(k + 1) \le 2^k \cdot 2$，假设为$2k \le 2^k$。对`omega`来说，它在原子$2^k$上是线性的，因此成立。策略失败时，可以读它的错误信息来找原子：`omega`会在`where`之后列出它们，而`linarith`会显示它用到的假设。

## 时间

运行太久的策略会在达到限制时停下。Lean 用“心跳”来计算推导过程的工作量，它衡量分配的内存。该计数在任何机器上都相同，所以在某台机器上通过的证明，在所有机器上都能通过。选项`maxHeartbeats`为每个声明设置限制，单位是千；默认值为 200 000。限制较小时，`ring`会在$(a + b + c)^8$上停下：

```text
set_option maxHeartbeats 200 in
example (a b c : ℝ) : (a + b + c) ^ 8 = (c + b + a) ^ 8 := by ring
error: (deterministic) timeout at `«Mathlib.Tactic.Ring.Common.evalMulProd»`, maximum number of heartbeats (200) has been reached

Note: Use `set_option maxHeartbeats <num>` to set the limit.

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

@fig:auto-timing展示了四种策略在四类规模不断增大的目标上的用时（规模为$n$），在本节的服务器上测得。`ring`能证明$(a + b + c)^n = (c + b + a)^n$；它的标准形有$(n + 1)(n + 2)/2$个单项式，而且系数也会增大。`linarith`能由链$x_0 < x_1 < \dots < x_n$证明$x_0 < x_n$，`omega`能由`ℤ`上的同一条链证明$x_0 + n \le x_n$，`grind`则能再次证明第一个目标。

::: figure fig:auto-timing {fig=f4-auto-timing width=0.9}
四种策略在规模$n$的目标上的用时（对数刻度，取三次运行中的最短时间）。`ring`会展开$(a + b + c)^n$，它的用时从$n = 2$到$n = 16$约增长 70 倍。其余三种策略证明一条含有$n$个不等式的链，用时都不到四分之一秒。
:::

`ring`的用时随着标准形的大小增长，到$n = 16$时需要 10 秒。一个步骤就要花几秒的证明是个警告信号。通常，缩小问题会有帮助：这里，`congr 1`把目标化简为$a + b + c = c + b + a$，`ring`很快就证明了它。如果某一步很慢，就找出是哪条策略慢，并给它一个更小的问题。

## 脆弱的证明

如果改动别处的一小点，证明就会失败，那它就是脆弱的。自动化会带来两种脆弱性。

第一种是在证明中间调用`simp`。`simp`留下的目标取决于 simp 集，而 simp 集会随 Mathlib 改变。为旧目标写的下一步就会失败。Mathlib 有一个检查器专门查这类调用，它的规则就是第 7.1 节的规则：在证明中间，应使用`simp only [...]`（来自`simp?`），或`simpa`，它们必须关闭目标。`aesop?`和`grind?`也是同样情况，它们的脚本不依赖会变化的规则集。

第二种是碰巧成功的步骤，比如上下文中有很多假设时用`linarith`，它找到了一个你并不知道的证明，证书。重命名或删除假设时，这一步就会失败，而错误信息不会说明原因。用`linarith [h1, h2]`或`linarith only [h1, h2]`指明关键事实，证明就会写明它用了什么。

## 何时写出步骤

自动化最适合日常步骤，也就是有人读纸上的证明时也会说“由计算可知”的那些步骤。以下情况请自己写出步骤：

- 这一步是证明的关键思路。如果证明的主要步骤是`nlinarith [sq_nonneg (a - b), sq_nonneg (a + b)]`，思路就藏在提示参数里了；
- 该策略较慢，如上所述；
- 该策略失败，且失败表明一个缺失的事实。将该事实作为引理证明，如同第6.5节所示，然后用该引理调用该策略；
- 证明在 Mathlib 下次更新后仍应有效。

在Lean中，一个好的证明读起来就像纸上好的证明一样：主要步骤被明确写出，而常规步骤则留给`simp`、`ring`、`linarith`及其同伴处理。

::: check chk:auto-limits
1. 一种策略在你的目标上失败了。请列举三个不同的原因，并说明如何判断哪一个成立。
2. 为什么时间限制用心跳而不是用秒来计量？
3. 重写`a + 0 = b`下`by simp; exact h`的证明，改用`h : a = b`，使它不依赖 simp 集。
:::
