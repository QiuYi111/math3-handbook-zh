---
title: 按模式搜索
---

策略`exact?`需要一个目标，而且只能找到能闭合该目标的引理。你常常想要别的东西：关于`Real.log`和减法的所有引理，或者一个你写得出形式、但不知道其假设的引理。这时就按命题的形式来搜索。

::: definition def:srch-type-search (按模式搜索) {lean="none: a service and a command, not a declaration"}
**模式搜索**取一个带空位的项，返回类型中含有它的某个实例的声明。空位`_`可以匹配任何项。命名空位`?a`也可以匹配任何项，但模式中所有`?a`必须匹配同一个项。
:::

## 兰兰

Loogle 是 Joachim Breitner 开发的一个网络服务，可以按模式搜索 Mathlib [@breitner2026loogle]。一次查询是用逗号分隔的筛选条件列表，声明必须通过所有筛选条件。筛选条件共有四种。

| 筛选条件 | 示例 | 保留的声明 |
| ------------------- | ------------------------------- | -------------------------------------------- |
| 一个常数 | `Real.log` | 命题中用到`Real.log`的 |
| 名称的一部分 | `"sub_one"` | 名称中含有`sub_one`的 |
| 一个模式 | `Real.log ?x ≤ ?x - 1` | 命题中含有该模式的 |
| 一个结论 | `⊢ Real.log _ < _ - 1` | 结论与该模式匹配的 |

在最后一种中，符号`⊢`也可以输入为`|-`。以下是写作时该服务给出的答案，以及它打印的计数。

| 查询 | 答案 |
| --------------------------------- | ----------------------------------------------------- |
| `Real.log` | 710 个声明 |
| `Real.log, "sub_one"` | 7 个，从`Real.log_le_sub_one_of_pos`起 |
| `Real.log ?x ≤ ?x - 1` | 共 34 个，其中 1 个：`Real.log_le_sub_one_of_pos` |
| `⊢ Real.log _ < _ - 1` | 共 32 个，其中 1 个：`Real.log_lt_sub_one_of_pos` |
| `Nat.Prime ?p → 2 ≤ ?p` | 共 94 个，其中 1 个：`Nat.Prime.two_le` |
| `_ ∣ _ → _ ≤ _` | 共 354 个，其中 58 个，从`Nat.le_of_dvd`起 |

“共 34 个，其中 1 个”这种形式说明了搜索是怎么做的。第一步，它找出用到模式中所有常量的声明：对于`Real.log ?x ≤ ?x - 1`，这些常量是`Real.log`、`≤`、减法和`ℝ`上的`1`，共有 34 个声明用到了全部这些常量。这一步很快，因为 Loogle 为每个常量保存了用到它的声明列表。第二步，它像`exact?`那样，用合一逐个检验这 34 个声明是否匹配模式。@fig:srch-loogle-pattern展示了这两个步骤。

::: figure fig:srch-loogle-pattern {fig=f4-srch-loogle-pattern width=1.0}
Loogle 按模式`Real.log ?x ≤ ?x - 1`搜索的两个步骤，空位用颜色标出。在使用`Real.log`的 710 个声明中，有 34 个用到了模式中的所有常量。其中只有`Real.log_le_sub_one_of_pos`含有该模式。`Real.one_sub_inv_le_log_of_pos`用到了相同的常量，但形式不同，所以不匹配。
:::

## 写出好的查询

好的查询要有足够的常量，让第一步的候选不超过这个数，而且模式要足够宽松，能抓到 Mathlib 陈述该事实时用的形式。

- **用`?a`把各部分连起来。** 模式`Real.log ?x ≤ ?x - 1`要求两边是同一个项。如果把`?x`换成`_`，它也会匹配$\ln x \le y - 1$。
- **把结论写在`⊢`后面。** 不含`⊢`的模式可以匹配命题的任何部分。查询`_ ∣ _ → _ ≤ _`找到了 58 个声明。查询`⊢ _ ∣ _ → _ ≤ _`要求假设`_ ∣ _`和结论`_ ≤ _`，找到了 53 个。
- **按 Mathlib 的写法写。** Mathlib 写`a < b`，不写`b > a`，而且它针对最一般的类型陈述事实。模式中用`>`或用`ℝ`代替类型变量，可能会漏掉该引理。
- **给出一个常量。** 只含一般符号的模式候选太多。查询`?a * ?b = ?b * ?a`只用了乘法和相等，服务到达时间上限时仍没有答案，只能中止。

找不到任何结果的模式也在告诉你一件事：这种形式的事实不在 Mathlib 里。第 6.5 节正是从这样一个查询开始的。

## 在 Lean 中搜索

Mathlib 有库`LeanSearchClient`[@gadgil2024leansearchclient]，它从文件里向 Loogle 发送查询，并在信息视图中显示答案。它的命令`#loogle`接受同样的查询。以下是它的前三个答案，每个答案都带一个按钮，用来把行`#check`放入文件：

```text
#loogle Real.log, "sub_one"
```

```text
Loogle Search Results
  [apply] #check Real.log_le_sub_one_of_pos --  {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
  [apply] #check Real.log_lt_sub_one_of_pos --  {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
  [apply] #check Real.self_sub_one_le_mul_log --  {x : ℝ} (h0 : 0 ≤ x) : x - 1 ≤ x * Real.log x
```

这条命令把查询发给同一个网络服务，显示它的前 6 个答案；网页上显示了 7 个。所以`#loogle`搜索的是该服务运行的 Mathlib 版本，它比本书固定的版本新。这里有一个普遍的注意事项：网络服务显示的是它自己的 Mathlib 版本。它给出的名称在你的固定版本中可能不存在，或被改了名。例如，该服务列出了`Real.log_one_add_le_self`，以及$x > -1$的$\ln(1 + x) \le x$，但在固定版本下`#check`报告`Unknown constant`。使用前，请先在自己的项目中检查每个名称。

Mathlib 的命令`#find`在 Lean 内部按模式搜索，搜索范围是你导入的声明，所以它显示的总是你的版本。它的耗时随导入量增加。只有两个小导入时，它马上就给出了答案：

```text
import Mathlib.Tactic.Find
import Mathlib.Data.Nat.Prime.Defs

#find Nat.Prime _ → 2 ≤ _
```

```text
Nat.Prime.two_le: ∀ {p : ℕ}, Nat.Prime p → 2 ≤ p
```

用`import Mathlib`时，同一条命令在服务器上跑了 25 分钟也没有答案，直到时间上限把它停下。所以，如果要找的事实只需要少数导入，就在一个小文件里用`#find`；要搜索整个 Mathlib，就用 Loogle。

::: check chk:srch-pattern
1. 写一个 Loogle 查询，找出表示“平方的平方根是绝对值”的引理。
2. 模式`Real.log _ ≤ _ - 1`能比`Real.log ?x ≤ ?x - 1`匹配到更多的声明吗？为什么？
3. Loogle 给出了一个名称，而你的项目里`#check`报告`Unknown constant`。请给出两个原因。
:::
