---
title: 从纸笔证明到 Lean
---

第1、2、3、5、7、10、11章都在 Lean 中做过一个证明。本节把这些内容合在一起：列出短证明需要的策略，并说明纸上的证明每一步怎样变成一个策略。

::: definition def:tactic (策略) {lean="none: a tactic is not a declaration"}
**策略**是 Lean 证明中的一个命令，它会改变目标：或者关闭目标，或者把目标换成一个或多个更容易证的新目标。策略模式的证明由`by`开始，后面跟一串策略；没有剩余目标时，证明就完成了。
:::

策略不是定理，证明结束后 Lean 不会保留它。它只生成证明项，再由 Lean 检查。所以两种不同的策略序列可以生成同一个证明。

## 信息窗口

在 Lean 编辑器里写证明时，代码旁边有一个面板，显示光标处的上下文和目标。这个面板叫信息窗口。@fig:lean-infoview展示了它在一个证明的三个位置上的样子。每次把光标下移一行，都看一下信息窗口。这是读 Lean 证明的最好办法，也是写 Lean 证明的最好办法。

::: figure fig:lean-infoview {fig=f1-lean-infoview width=1.0}
$a \mid b$和$b \mid c$推出$a \mid c$的证明中，信息窗口的三个位置。(a) 开始时：三个数、两个假设和目标。(b) 对两个假设都用了`rcases`之后：见证$k$和$l$，以及两个等式。(c) 用了`use k * l`之后：目标是等式，由`rw`和`ring`来证明。
:::

## 常用策略

下表中的每个策略，对应纸上证明的一个步骤。中间一栏写出了这一步的话。

| 策略|纸上的说法|对证明目标的影响 |
| --- | --- | --- |
| `intro x h`|“设$x$是……；假设……”|把$\forall$或$\Rightarrow$的前提移入上下文 |
| `apply t`|“由定理$t$，只需证明……”|把目标换成$t$的假设 |
| `exact e`|“这就是$e$。”|用证明$e$关闭目标 |
| `rw [h]`|“把$h$的左边替换为右边。”|用等式$h$改写目标 |
| `simp`|“化简可得……”|用许多已知等式化简目标 |
| `induction n with`|“对$n$做归纳。”|把目标分成基例和归纳步 |
| `rcases h with ...` | “让$k$满足……”，“在第一种情况下……” | 将假设中的一个$\exists$、一个$\wedge$或一个$\vee$拆解开来 |
| `use a` | “取$a$。” | 为目标中的$\exists$提供具体例子 |
| `constructor` | “我们分别证明这两部分。” | 将目标中的$\wedge$或$\Leftrightarrow$拆成两部分 |
| `left`, `right` | “我们证明‘或’命题的前一部分（后一部分）。” | 选择目标中$\vee$的一边 |
| `omega` | “由算术可得。” | 证明$\mathbb{N}$和$\mathbb{Z}$上的线性方程与不等式 |
| `decide` | “逐一检验所有情况。” | 通过有限种情况判断一个命题的真假 |

前面章节中的策略`ring`、`norm_num`和`by_contra`依然适用。策略`ring`通过代数法则证明等式，策略`norm_num`证明关于给定数字的事实，策略`by_contra h`通过反证法开始证明。

@fig:tactic-goals展示了这些策略中三种如何改变目标。策略`intro`将目标的一部分移入上下文。策略`apply`从目标倒推，形成新的目标。策略`rcases`从假设出发，推导出新的假设。

::: figure fig:tactic-goals {fig=f1-tactic-goals width=1.0}
三种策略如何改变上下文（线上方）和目标（线下方）。(a) `intro`把蕴含式的假设移入上下文。(b) `apply`把目标换成定理的假设。(c) `rcases`把含"或"的假设换成两种情况，每种情况各有一个目标。
:::

## 四种平移

下面每个例子都从纸上的证明开始，并给出步骤相同的Lean证明。

::: example ex:lp-set-distributive (集合)
*主张.* $A \cap (B \cup C) \subseteq (A \cap B) \cup (A \cap C)$

*证明.* 设 $x \in A \cap (B \cup C)$。则 $x \in A$，且 $x \in B$或$x \in C$。若 $x \in B$，则 $x \in A \cap B$。若 $x \in C$，则 $x \in A \cap C$。在两种情况下，$x$都在并集中。

```lean
example {α : Type} (A B C : Set α) :
    A ∩ (B ∪ C) ⊆ (A ∩ B) ∪ (A ∩ C) := by
  intro x hx
  rcases hx with ⟨hA, hB | hC⟩
  · left
    exact ⟨hA, hB⟩
  · right
    exact ⟨hA, hC⟩
```

第一行是"设$x \in A \cap (B \cup C)$"。模式`⟨hA, hB | hC⟩`一步拆开"且"，然后拆开"或"，所以第二行是"那么$x \in A$，并且$x \in B$或$x \in C$"。两个圆点代表两种情况。在每种情况下，`left`或`right`选择并集的那一边，`exact`给出交集中的两个事实。
:::

::: example ex:lp-dvd-trans (整除)
*命题。* 如果$a \mid b$且$b \mid c$，那么$a \mid c$。这是@prop:divides-rules的第 2 部分。

*证明.* 设 $b = ak$ 和 $c = bl$。则 $c = (ak)l = a(kl)$，所以 $a \mid c$，其证人为 $kl$。

```lean
theorem dvd_trans' (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  rcases h1 with ⟨k, hk⟩
  rcases h2 with ⟨l, hl⟩
  use k * l
  rw [hl, hk]
  ring
```

在 Lean 中，`a ∣ b`表示存在一个`k`，具有`b = a * k`。因此，`rcases`得出`hk : b = a * k`和`hl : c = b * l`。在`use k * l`之后，目标是`c = a * (k * l)`。这些替换将`b * l`代入`c`的位置，然后将`a * k`代入`b`的位置，而`ring`证明了`a * k * l = a * (k * l)`。符号`∣`输入方式为`\mid`，它不是键盘上的横线`|`。该名称以撇号结尾，因为 Mathlib 已经有`dvd_trans`。
:::

::: example ex:lp-two-pow (归纳法)
*主张.* $n + 1 \leq 2^n$ 对每个自然数 $n$.

*证明.* 归纳法对 $n$进行证明。对于 $n = 0$：$1 \leq 1$。步骤：假设 $k + 1 \leq 2^k$。则 $2^{k+1} = 2^k \cdot 2 \geq 2(k + 1) \geq k + 2$。

```lean
theorem two_pow_ge (n : ℕ) : n + 1 ≤ 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

改写`pow_succ`将$2^{k+1}$变为$2^k \cdot 2$。然后`omega`完成其余步骤。它将$2^k$视为一个未知数$t$，并从$k + 1 \leq t$推出$k + 2 \leq t \cdot 2$。纸上的证明使用了相同的事实。
:::

::: example ex:lp-decide (有限次检查)
有些断言涉及有限多个情形，Lean 可以通过计算来验证每一个情形。

```lean
example : 2 ∣ 10 ∧ 3 ∣ 12 := by
  constructor
  · decide
  · decide

example : ∀ n < 20, n * n % 4 = 0 ∨ n * n % 4 = 1 := by
  decide

example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := by
  omega
```

第一个例子在`constructor`处拆分“且”，并在`decide`中逐一检验。第二个例子检验了20种情况。它并未证明对所有$n$成立；这需要使用除法算法并分四种情况，如@thm:division-algorithm所示。第三个例子涉及所有$n$，而`omega`证明了它，因为这是带余数的线性算术的一个事实。
:::

## 撰写一个Lean证明

要写出一个Lean证明，先在纸上写出证明。然后一步步进行：

1. 写下这条陈述，并以`:= by sorry`结尾。`sorry`这个词代表缺少的证明。Lean 接受这个文件，但会给出一个警告。因此你能知道这条陈述是正确的 Lean 陈述。
2. 将第一个策略放在`sorry`之前，然后在信息视图中阅读新的目标。
3. 重复直到目标被关闭，然后删除 `sorry`。

当一种策略失败时，Lean 会将其用红色下划线标出，并给出一条消息。最常见的消息是“类型不匹配”，即`exact`被提供了一个不同的陈述的证明。另一种是“未找到模式的实例”，即`rw`未能找到任何可替换的内容。在两种情况下，都请重新阅读目标：目标往往并不是你原本设想的那样。

::: check chk:lp-lean
1. 在@ex:lp-set-distributive中，`left`行之后的目标是什么？
2. 在@ex:lp-dvd-trans中，顺序`rw [hk, hl]`不成立。为什么？
3. 这个证明步骤“取$x = 3$”属于本节表格中的哪种策略？
:::
