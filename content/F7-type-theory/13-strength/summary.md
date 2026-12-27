---
title: 本章小结
---

- 一致性证明需要更强的理论（@prop:tstr-second-incompleteness）。相对一致性与一致性强度对理论进行排序（@fig:tstr-opening）。
- 一致性源于归一化以及闭合归一化项的形态（@thm:tstr-normalization-consistency），或源于模型（@fig:tstr-two-ways）。
- 没有公理时，每个类型`Nat`的闭合项恰好等于一个数（@def:tstr-canonicity，@thm:tstr-canonicity）。Lean的公理打破了这一点（@prop:tstr-choice-breaks-canonicity，@fig:tstr-canonicity），而@alg:tstr-canonical则找出其所在之处。
- 集合模型把 Π 解释为集合的乘积（@def:tstr-set-model，@fig:tstr-set-model）。它是可靠的（@thm:tstr-set-model），并且 Lean 的公理在它之中成立（@prop:tstr-axioms-sound）。在有限集合上，它是可计算的（@alg:tstr-finite-model，@fig:tstr-finite，@prop:tstr-finite-model）。
- Lean 的集合模型需要不可达基数（@fig:tstr-universes）。Lean 超过 ZFC，但低于拥有足够不可达基数的 ZFC（@thm:tstr-werner、@fig:tstr-werner、@thm:tstr-carneiro、@prop:tstr-lean-zfc）。
- 带有宇宙和W型的马丁-洛夫类型论解释了CZF（@thm:tstr-aczel，@fig:tstr-aczel）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{Con}_T$ | 算术中的一个命题，指出理论$T$是一致的 | @sec:tstr-ways |
| $\underline{k}$ | $k$在归纳构造演算中的数值，$\mathrm{Nat.succ}$对$\mathrm{Nat.zero}$应用了$k$次 | @sec:tstr-canonicity |
| $[\![A]\!]\gamma$ | 兰兰为类型$A$在环境$\gamma$中所提供的集合模型 | @sec:tstr-set-model |
| $\mathsf{ZFC}_n$ | ZFC 加上“存在$n$个不可达基数”的公理 | @sec:tstr-strength |
| $\mathrm{CIC}_n$ | 形式化归纳构造的微积分，包含$n$宇宙$\mathrm{Type}_1$至$\mathrm{Type}_n$，依Werner的编号 | @sec:tstr-strength |
