---
title: 本章小结
---

- 一个陈述是或真或假、但不会同时既真又假的句子（@def:statement）。它的真值是 T 或 F。疑问句、命令句，以及含有自由字母（如$x + 1 = 3$）的句子，都不是陈述。
- 连接词$\neg$、$\wedge$、$\vee$构建新命题，结果的真值仅取决于各部分的真值（@def:connective）。数学中的“或”是包含性的。
- 一个包含$n$个字母的公式，其真值表有$2^n$行，每行对应字母的一种真值组合。
- 蕴含$p \Rightarrow q$只在$p$为真且$q$为假时是假的（@def:implication）。前提为假的蕴含是真的。“$p$仅当$q$”和“$q$是$p$的必要条件”都表示$p \Rightarrow q$。
- 双条件$p \Leftrightarrow q$在$p$和$q$真值相同时为真。它等价于$(p \Rightarrow q) \wedge (q \Rightarrow p)$。
- 如果两个公式在真值表的每一行都相同，它们就逻辑等价，记作$A \equiv B$（@def:logical-equivalence）。我们通过真值表或一串定律来证明等价。
- 德摩根定律：$\neg(p \wedge q) \equiv \neg p \vee \neg q$和$\neg(p \vee q) \equiv \neg p \wedge \neg q$（@prop:de-morgan-logic）。还有$p \Rightarrow q \equiv \neg p \vee q$和$\neg(p \Rightarrow q) \equiv p \wedge \neg q$（@prop:implication-as-or）。
- 一个蕴含等价于它的逆否命题 $\neg q \Rightarrow \neg p$（@prop:contrapositive），但不等价于它的逆命题 $q \Rightarrow p$或它的否命题 $\neg p \Rightarrow \neg q$。
- 永真式在每一行都为真，永假式在每一行都为假（@def:tautology）。如果一个论证在所有前提都为真的每一行中结论都为真，它就是有效的。肯定前件、否定后件和假言三段论都是有效的推理。肯定后件和否定前件则不是。
- 在Lean中，`theorem name : statement := proof`陈述一个结论并证明它，Lean仅在证明正确时接受该行内容。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\neg p$ | 不是 $p$，$p$的否定 | @sec:not-and-or |
| $p \wedge q$ | $p$ 和 $q$，$p$与$q$的合取 | @sec:not-and-or |
| $p \vee q$ | $p$ 或 $q$（或两者），$p$与$q$的析取 | @sec:not-and-or |
| $p \Rightarrow q$ | 若$p$，则$q$；从$p$到$q$的蕴含关系 | @sec:if-then |
| $p \Leftrightarrow q$ | $p$ 当且仅当 $q$；充分必要条件 | @sec:if-then |
| $A \equiv B$ | 公式$A$与公式$B$逻辑等价 | @sec:equivalence |
| `¬ ∧ ∨ → ↔` | 值得注意的连接词在Lean中 | @sec:lean |
