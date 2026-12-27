---
title: 补充阅读
---

## 历史

哥德尔于 1931 年证明：一个包含算术的一致形式系统不能证明自身的一致性 [@godel1931]。Aczel 把一个宇宙加 W 型的 Martin-Löf 类型论解释为构造性集合论，其中集合是良基树 [@aczel1978]。Martin-Löf 于 1980 年在帕多瓦的讲座中给出他的类型论，1984 年发表 [@martinlof1984]。Griffor 和 Rathjen 把带一个宇宙和 W 型的 Martin-Löf 类型论与二阶算术的子系统相比，衡量了它的强度 [@griffor1994]。Werner 从两个方向比较了归纳构造演算与 ZFC 加不可达基数，并在 Coq 中检查了集合论的编码 [@werner1997]。Carneiro 完整写出了 Lean 3 的类型论，并构建了它的集合模型，从而只要对每个$n$，带$n$个不可达基数的 ZFC 一致，Lean 就一致 [@carneiro2019]。

## 在哪里讨论

F13 以序数衡量理论的强度，并分析了@sec:tstr-weak中的谓词型理论。第11章的群胚模型是类型论的一个模型，其中类型不是集合。F11 接着讨论同伦类型论的模型，其中类型是空间。

## 其他参考资料

[@girard1989] 证明了系统 T 和系统 F 的规范化，由此得到@sec:tstr-ways的一致性证明。[@sorensen2006] 给出了把证明读作项的规范化证明，@sec:tstr-canonicity使用的正是这种读法。[@kunen2011] 构建了@sec:tstr-set-model和@sec:tstr-strength的集合模型背后的累积层次。[@carneiro2019] 给出了 Lean 3 的规则和@thm:tstr-carneiro的证明。
