---
title: 集合运算的定律
---

数字遵循诸如$a + b = b + a$和$a(b + c) = ab + ac$这样的规律。集合也遵循相同类型的规律，适用于$\cup$、$\cap$以及补集。每个集合的规律都源自逻辑规律，因为$\cup$基于“或”，$\cap$基于“且”，而补集基于“非”。证明方法是元素追踪，借助@prop:extensionality。

::: proposition prop:sets-basic-laws (并集与交集的运算律)
设$A$、$B$和$C$为集合。则：

1. $A \cup B = B \cup A$ 和 $A \cap B = B \cap A$；
2. $(A \cup B) \cup C = A \cup (B \cup C)$ 和 $(A \cap B) \cap C = A \cap (B \cap C)$；
3. $A \cup A = A$ 和 $A \cap A = A$；
4. $A \cup \varnothing = A$ 和 $A \cap \varnothing = \varnothing$；
5. $A \cap B \subseteq A \subseteq A \cup B$.
:::

::: proof
我们证明第二组中的第一条定律。其余定律也像这样，由逻辑中相应的定律推出。对每个 $x$，
$$ \begin{aligned} x \in (A \cup B) \cup C &\iff (x \in A \text{ or } x \in B) \text{ or } x \in C \\ &\iff x \in A \text{ or } (x \in B \text{ or } x \in C) \\ &\iff x \in A \cup (B \cup C) . \end{aligned} $$
第一步和最后一步是并集的定义，各使用了两次。中间一步是第一章的法则$(P \lor Q) \lor R \iff P \lor (Q \lor R)$。因此，两个集合具有相同的元素，它们相等。
:::

这个证明是一连串的充要条件，它同时证明了两个包含关系。这种连锁结构在每一步都是逻辑法则时，是最短的证明。当某一步需要更多思考时，分开证明两个包含关系会更清晰。下一个证明展示了这两种风格。

::: proposition prop:distributive-sets (分配律)
设$A$、$B$和$C$为集合。则
$$ A \cap (B \cup C) = (A \cap B) \cup (A \cap C) \quad\text{and}\quad A \cup (B \cap C) = (A \cup B) \cap (A \cup C) . $$
:::

::: proof
我们通过两个包含关系来证明第一定律。

设 $x \in A \cap (B \cup C)$。则 $x \in A$，且 $x \in B$或$x \in C$。我们考虑两种情况。若 $x \in B$，则 $x \in A$和$x \in B$，所以 $x \in A \cap B$。若 $x \in C$，则同样地 $x \in A \cap C$。在两种情况下都得到 $x \in (A \cap B) \cup (A \cap C)$。

现在设 $x \in (A \cap B) \cup (A \cap C)$。则 $x \in A \cap B$ 或 $x \in A \cap C$。第一种情况有 $x \in A$ 和 $x \in B$。于是有 $x \in B \cup C$，所以有 $x \in A \cap (B \cup C)$。第二种情况把 $B$ 换成 $C$，道理相同。所以这两个集合相等。

对于第二定律，我们使用一条链条。对于每一个$x$，
$$ x \in A \cup (B \cap C) \iff P \lor (Q \land R) \iff (P \lor Q) \land (P \lor R) \iff x \in (A \cup B) \cap (A \cup C), $$
其中$P$、$Q$和$R$是陈述$x \in A$、$x \in B$和$x \in C$。中间步骤是第一章中“或”对“且”的分配律。
:::

维恩图能帮你猜出一条定律，并检验它。在@fig:venn-three中，$B \cup C$是区域 2 到 7 组成的集合，所以$A \cap (B \cup C)$由区域 4、5 和 7 组成。在右边，$A \cap B$由区域 4 和 7 组成，$A \cap C$由区域 5 和 7 组成，所以它们的并由区域 4、5 和 7 组成。两边一致。这个检验其实就是一个证明，因为这八个区域覆盖了全部八种属于关系。集合有四个或更多时，圆盘画不出所有情况，这时还是用上面的逻辑证明更可靠。

## 德摩根定律

第一章说明了，“不是（$P$或$Q$）”就是“不是$P$，并且不是$Q$”；“不是（$P$且$Q$）”就是“不是$P$，或者不是$Q$”。这些是命题的德摩根定律。对于集合，它们说明补集如何作用于并集和交集。

::: theorem thm:de-morgan-sets (集合的德摩根律)
设$A$和$B$是全集$U$的子集。则
$$ (A \cup B)^{c} = A^{c} \cap B^{c} \quad\text{and}\quad (A \cap B)^{c} = A^{c} \cup B^{c} . $$
:::

::: proof
对于每一个$x \in U$，
$$ x \in (A \cup B)^{c} \iff \text{not } (x \in A \text{ or } x \in B) \iff x \notin A \text{ and } x \notin B \iff x \in A^{c} \cap B^{c} . $$
中间一步是命题的德摩根定律。第二条定律把“和”与“或”对调，证明方法相同。
:::

::: lean thm:de-morgan-sets
:::

@fig:de-morgan-sets画出了第一条定律。同样的证明，把$U$换成任意集合$C$，就得到$C \setminus (A \cup B) = (C \setminus A) \cap (C \setminus B)$。

::: figure fig:de-morgan-sets {fig=f1-de-morgan-sets width=1.0}
德摩根定律 $(A \cup B)^{c} = A^{c} \cap B^{c}$。(a) $A$与$B$的并集。(b) 它在$U$中的补集。(c) $A$的补集和$B$的补集，分别用浅色表示。两种浅色重叠的地方颜色最深，就是 (b) 中的区域。
:::

## 包含关系下的定律

::: proposition prop:sets-subset-intersection (包含与交集)
对于集合$A$和$B$，$A \subseteq B$当且仅当$A \cap B = A$。
:::

::: proof
假设 $A \subseteq B$。由 @prop:sets-basic-laws的第5部分可知，$A \cap B \subseteq A$。对于另一个包含关系，设 $x \in A$。则 $x \in B$，因为 $A \subseteq B$，所以 $x \in A \cap B$。因此 $A \cap B = A$。

反之，假设$A \cap B = A$，且设$x \in A$。则$x \in A \cap B$，所以$x \in B$。因此$A \subseteq B$。
:::

同样的事实也适用于并集：$A \subseteq B$当且仅当$A \cup B = B$。你将在@exr:sets-union-subset中证明它。

## 一条不成立的定律

并非每一个看起来正确的公式都是定律。$(A \cup B) \setminus B = A$对所有集合都成立吗？试取 $A = B = \{1\}$。左边是 $\{1\} \setminus \{1\} = \varnothing$，右边是 $\{1\}$。所以这个公式不成立，一个反例就能证明。正确的定律是 $(A \cup B) \setminus B = A \setminus B$：去掉 $B$，也就去掉了 $A$ 中落在 $B$ 里的部分。

::: check chk:sets-laws
1. 用@fig:venn-three中的区域来验证$A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$。
2. 用一系列等价关系，证明 $U$ 的子集 $A$ 和 $B$ 满足 $A \setminus B = A \cap B^{c}$。
3. $A \setminus (B \setminus C) = (A \setminus B) \setminus C$对所有集合都成立吗？验证$A = B = C = \{1\}$。
:::
