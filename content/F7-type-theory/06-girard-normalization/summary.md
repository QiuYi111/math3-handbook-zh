---
title: 本章小结
---

- Tait 对$\forall X.A$的条款，会根据一个类型各实例的集合来定义该类型的集合；这些实例包括该类型本身（@eq:girsn-tait-forall，@fig:girsn-circle）。只需按 Curry 的方式（@lem:girsn-erasure）处理纯项就够了。
- 可约性候选集是满足 CR1、CR2 和 CR3 的项集（@def:girsn-neutral，@def:girsn-candidate）。SN 是最大的候选集，$\mathrm{N}_0$是最小的；候选集对箭头运算封闭，并对非空交集封闭（@prop:girsn-sn-candidate，@prop:girsn-arrow，@prop:girsn-forall，@fig:girsn-lattice）。`Least`在有限项集中找出$\mathrm{N}_0$。
- 一个类型被解读为一个候选集：$\forall X$取遍所有候选集的交集（@def:girsn-interpretation，@thm:girsn-candidates）；类型中的代换与这种解读一致（@prop:girsn-substitution）。
- 每个类型化项都属于其类型的解释（@thm:girsn-adequacy），所以系统F的每个项都强正规化（@thm:girsn-girard，@fig:girsn-opening）。`Longest`计算$\nu$，即最长归约的长度。
- 没有闭项具有类型$\forall X.X$，所以二阶命题逻辑是一致的（@thm:girsn-consistency）。证明中量化了所有项集，而二阶算术无法证明该定理（@thm:girsn-unprovable，@fig:girsn-strength）。
- 系统F定义了二阶算术能证明其为全函数的那些函数（@thm:girsn-representable），其中包括 Ackermann–Péter 函数；它的正规化需要的步数不是原始递归可界定的（@prop:girsn-ackermann）。
- 在 Lean 中，候选集是谓词`T → Prop`；所有这类谓词的交仍是这样的谓词，因为`Prop`是非直谓的（@sec:girsn-lean）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Lambda(M)$ | 一个项中符号 $\Lambda$ 的个数 | @sec:girsn-failure |
| $\mathcal{C}$ | 所有可约性候选集合 | @sec:girsn-candidates |
| $R \to S$ | 两组项的箭头 | @sec:girsn-candidates |
| $\mathrm{N}_0$ | 最小候选者 | @sec:girsn-candidates |
| $\rho[X \mapsto R]$ | 一个估值在 $X$ | @sec:girsn-interpretation |
| $[\![A]\!]\rho$ | 类型的候选解释 | @sec:girsn-interpretation |
| $\mathsf{PA}_2$ | 二阶算术 | @sec:girsn-consistency |
