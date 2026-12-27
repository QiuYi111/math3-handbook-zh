---
title: 寻找一个引理
---

数学库包含数十万条定理。在莱恩（Lean）中，一个十行的证明通常会使用五条定理，而困难的部分在于找到这些定理。本节介绍四种方法：猜测名称、用`exact?`和`apply?`向莱恩提问、阅读文档，以及根据命题的形式进行搜索。@fig:mathlib-search展示了从一个命题到一个引理的路径。

::: figure fig:mathlib-search {fig=f1-mathlib-search width=1.0}
从一个命题到 Mathlib 引理。从你需要的命题开始。根据命名规则猜测其名称，并用 `#check`进行测试。如果猜测失败，就在证明中询问 `exact?`。如果仍失败，则通过关键词或命题形式在文档中搜索，然后测试找到的引理。
:::

## 引理的名称

Mathlib 为引理命名时，会根据其结论中的主要符号，从左到右以文字形式列出，然后加上`of`以及前提条件。一些符号对应的词语如下：

| 符号 | 对应词 | 符号 | 对应词 |
| --- | --- | --- | --- |
| $+$ | `add` | $\leq$ | `le` |
| $\cdot$ | `mul` | $<$ | `lt` |
| $-$（二元运算） | `sub` | $\mid$ | `dvd` |
| $-$（一元运算） | `neg` | $0$、$1$ | `zero`、`one` |
| $/$ | `div` | $x^n$ | `pow` |
| $\lvert x \rvert$ | `abs` | $\neq$ | `ne` |

所以`Nat.le_of_dvd`说：对于自然数，$\leq$可由$\mid$推出。其陈述为`0 < n → m ∣ n → m ≤ n`，是@prop:divides-rules中第4部分针对$\mathbb{N}$的内容。引理`add_comm`说明$a + b = b + a$，`mul_pos`说明正数的乘积为正，而`Nat.Prime.two_le`说明素数至少为2。名称的前一部分，例如`Nat.`或`Int.`，是命名空间：即该引理所涉及的类型。一个在类型后带点的名称，例如`Nat.Prime.two_le`，可以使用点记法：若`hp : p.Prime`，则`hp.two_le`是`2 ≤ p`的证明。

名字会变更。当 Mathlib 发现更合适的名称时，它会重命名引理，并在几个月内保留旧名称作为已弃用的别名，同时附带警告。如果本书中的某个名称引发此类警告，警告中会提供新的名称。

## 检验一个猜测

命令 `#check`打印一个名字的声明。如果该名字不存在，Lean 会指出这一点。

```lean
#check Nat.Prime.two_le
#check @Nat.le_of_dvd
#check @Nat.exists_infinite_primes
```

兰兰打印：

```text
Nat.Prime.two_le {p : ℕ} : Nat.Prime p → 2 ≤ p
@Nat.le_of_dvd : ∀ {m n : ℕ}, 0 < n → m ∣ n → m ≤ n
Nat.exists_infinite_primes : ∀ (n : ℕ), ∃ p, n ≤ p ∧ Nat.Prime p
```

符号`@`显示了Lean在使用引理时自行发现的所有参数，包括花括号内的参数。最后一行是Mathlib中素数无穷多的形式：对每个$n$，存在一个素数$p$，使得$n \leq p$。

## 精确？并应用？

策略`exact?`在Mathlib中搜索一个能利用上下文中的假设闭合目标的引理。找到后，它会打印出`Try this:`以及要使用的那行内容。

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact?
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact?
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact?
```

为这三个目标，莱恩打印：

```text
Try this:
  [apply] exact Nat.Prime.two_le hp
Try this:
  [apply] exact Nat.le_of_dvd hb h
Try this:
  [apply] exact abs_add_le x y
```

标记`[apply]`是编辑器中的一个按钮：点击它会使该行加入文件。代入`exact?`中的引理后，各行内容为：

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact Nat.Prime.two_le hp
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact Nat.le_of_dvd hb h
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact abs_add_le x y
```

复制建议的语句替换`exact?`。搜索会遍历整个Mathlib库，因此可能需要一分钟或更长时间，且在电脑较慢时会更久。一旦你知道了名称，用`exact`加上名称即可立刻查找。它仅在目标完全符合该引理结论时才能找到该引理。如果失败，请修改目标：证明一个更一般的命题，或使用`constructor`或`have`将目标拆分为若干部分。

策略`apply?`寻找结论与目标匹配的引理，并列出每个引理留下哪些目标。当没有引理能立即关闭目标时使用它。

## 说明书

数学库文档是一个网站，每个数学库文件对应一个页面，并提供名称搜索框@mathlib2026。每个页面列出该文件中的定义与定理及其陈述。要查找关于素数的引理，可打开素数文件页面并阅读名称列表。这也能让你了解数学库已有的内容，有助于下次使用时参考。

两个搜索引擎通过陈述的形式来查找引理。Loogle采用一个模式，例如`_ ∣ _ → _ ≤ _`，并列出其陈述中包含该模式的引理。LeanSearch则接受一段普通的英文陈述，例如“一个正数的因数至多等于该数”。两者都会提供一个名称，你随后用`#check`进行测试。

## 当没有引理时

有时你需要的事实不在 Mathlib 中，或者虽然存在但形式不符合。这时，你可以自己证明它，作为证明中的一个`have`，或作为一个独立的`theorem`提前提出。当某个事实具有自身意义时，最好将其作为独立定理，因为这样就可以再次使用它。这与纸面上的规则相同：长证明在被分解为引理时更容易阅读。

::: check chk:lp-find
1. 猜出引理$a \cdot b = b \cdot a$的名称，以及引理“$a < b$蕴涵$a \leq b$”的名称。
2. LEMMA `Nat.succ_le_of_lt`说些什么？
3. `exact?`在你的目标上失败了。接下来你可以做三件事。
:::
