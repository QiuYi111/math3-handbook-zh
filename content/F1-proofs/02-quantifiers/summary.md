---
title: 本章小结
---

- 谓词$P(x)$在定义域$D$上，对$D$中的每个对象$a$都给出一个陈述$P(a)$（@def:predicate）。它的真值集由使$P(a)$为真的对象$a$组成，并且它取决于定义域。
- 当$P(a)$对定义域中的每个$a$都为真时，陈述$\forall x \, P(x)$为真；当$P(a)$对至少一个$a$为真时，$\exists x \, P(x)$为真（@def:universal-quantifier，@def:existential-quantifier）。在有限定义域上，它们分别是一个长“且”和一个长“或”。
- 量词会约束它的字母，被约束的字母可以换一个名字。条件放在$\forall$后面时写成蕴含，放在$\exists$后面时写成“且”。
- 要证明$\exists x \, P(x)$，给出一个见证。要证明$\forall x \, P(x)$，任取一个对象，证明$P$对它成立。一个反例就能否定$\forall x \, P(x)$。
- 交换法则：$\neg \forall x \, P(x)$表示$\exists x \, \neg P(x)$，$\neg \exists x \, P(x)$表示$\forall x \, \neg P(x)$（@prop:negate-forall，@prop:negate-exists）。量词的条件保持不变。
- 在嵌套量词中，一个$\forall$和一个$\exists$的顺序很重要。$\exists y \, \forall x \, P(x, y)$蕴含$\forall x \, \exists y \, P(x, y)$，而逆命题不成立（@prop:exists-forall-implies-forall-exists）。
- 嵌套语句就像一场游戏：怀疑者在$\forall$处选择，证明者在$\exists$处选择。如果证明者有必胜策略，这个语句就为真。极限的定义就是这样一个有三步选择的游戏。
- $\exists! \, x \, P(x)$指出恰好有一个对象具有$P$（@def:unique-existence）。其证明分为两个部分：存在性与唯一性。
- 在Lean中，`∀`的证明是一个函数，`∃`的证明由一个见证和它的一个证明组成，`push Not`应用交换规则。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\forall x \, P(x)$ | 对所有 $x$，$P(x)$ | @sec:for-all-there-exists |
| $\exists x \, P(x)$ | 存在 $x$ 满足 $P(x)$ | @sec:for-all-there-exists |
| $\exists! \, x \, P(x)$ | 恰好存在一个 $x$ 满足 $P(x)$ | @sec:unique-existence |
| `∀ ∃ ∃!` | Lean 中的量词 | @sec:quantifiers-in-lean |
