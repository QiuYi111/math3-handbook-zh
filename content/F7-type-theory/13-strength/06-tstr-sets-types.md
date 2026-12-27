---
title: 链接：集合论与类型论
---

本节比较F3的集合论与类型论。后面的章节不依赖本节。

## 集合论与类型论 {#sec:tstr-link-f3 link=F3}

F3 陈述了 ZFC 的公理，并构建了累积层次，它的各个阶段$V_\alpha$包含所有集合（@def:cum-stage）。它定义了不可达基数（@def:cum-inaccessible），并证明：当$\kappa$不可达时，$V_\kappa$是 ZFC 的一个模型（@thm:cum-inaccessible-model）。因此，如果 ZFC 一致，那么由@thm:inc-second可知，它不能证明不可达基数存在，而每个不可达基数都会增加一致性强度。

Lean 的宇宙与不可达基数处的阶段相对应，正如@sec:univ-sizes所说，但只是部分对应。在 ZFC 中，∈ 关系是任意两个集合之间的关系，命题$x \in y$可以为假。在 Lean 中，$a : A$ 是由内核检查的判断，并且每个项在定义相等意义下只有一个类型。一个集合可以是许多集合的元素，但 `Nat` 的项不是 `Int` 的项，必须由强制转换来转换。ZFC 的层次按定义就是累积的，因为当$\alpha < \beta$时，有$V_\alpha \subseteq V_\beta$。在 Lean 中，`Type u` 不是 `Type (u + 1)` 的子类型，需要 `ULift` 把类型提升上去。

依据 Werner 的定理、他预料的定理 20 以及 Carneiro 在@sec:tstr-strength中的断言，这两个基础相互交错：每个$\mathsf{ZFC}_n$都在某个$\mathrm{CIC}_m$之下，每个$\mathrm{CIC}_m$也都在某个$\mathsf{ZFC}_n$之下。因此，从整体看，这两个层级都不比另一个更强，如何选择主要取决于证明工作的形式。

集合论适合研究集合的宇宙：大基数、力迫（forcing）以及 F3 的独立性结果。类型论适合给出可由机器验证的证明。Mathlib 两者都用：它用类型论书写，而`ZFSet`在类型论内部给出了一个集合论模型。

::: check chk:tstr-link-f3
1. 为什么Lean的宇宙层级不具有F3意义上的累积性？
2. 在 ZFC 中的证明用到不可达基数时，能否在 Lean 中写出它，而不引入新的公理？
:::
