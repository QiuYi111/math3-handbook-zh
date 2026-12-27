---
title: 本章小结
---

- 序列$\Gamma \Rightarrow C$的左侧是公式的多重集，右侧只有一个公式（@def:cutel-sequent）。演算 LJ 为每个联结词设有一条右规则和一条左规则，没有结构规则（@def:cutel-lj，@alg:cutel-lj）。
- 弱化和收缩都是可容许的，并保持高度；大多数规则都可以逆向应用（@lem:cutel-weaken，@prop:cutel-inversion，@thm:cutel-admissible）。削除规则使用一个引理（@def:cutel-cut）。
- LJ + Cut 中的证明项与推导可以相互转换；主要部分是变量的消去式会变成一条削除，而无削除的推导给出规范项（@thm:cutel-translation）。
- 每条削除都可以去掉（@thm:cutel-hauptsatz，@lem:cutel-cut，@fig:cutel-principal，@alg:cutel-eliminate），但规模可能指数增长（@prop:cutel-growth，@fig:cutel-growth）。
- 无削除的推导具有子公式性质（@prop:cutel-subformula），由此可得一致性、析取性质（@prop:cutel-disjunction）、可判定性（@prop:cutel-decidable）和克雷格插值（@thm:cutel-interpolation）。
- LJ 的搜索可能循环（@fig:cutel-loop）。演算 G4ip 的前提在多重集序下都小于各自的结论，所以它的搜索会停止（@def:cutel-g4ip，@thm:cutel-g4ip-terminates，@alg:cutel-g4ip）。它推出的序列与 LJ 相同（@prop:cutel-g4ip-equivalent），而 Lean 的`itauto`会运行它。
- LK 允许右侧有多个公式，能推出经典重言式。它的规则都可以逆向应用，所以它的搜索能判定真假，而 LK 的削除可以去掉也由此可知（@alg:cutel-lk，@thm:cutel-lk）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Gamma \Rightarrow C$ | 左边是$\Gamma$、右边是$C$的序列 | @sec:cutel-sequents |
| $h^*(\Gamma \Rightarrow C)$ | 一个序列的推导的最小高度 | @sec:cutel-consequences |
| $\top$ | 公式$\bot \to \bot$ | @sec:cutel-consequences |
| $w(A)$ | 公式的权重 | @sec:cutel-g4ip |
| $N \prec M$ | 按权重定义的多重集序 | @sec:cutel-g4ip |
| $\Gamma \Rightarrow \Delta$ | LK 的序列，右侧是多重集 | @sec:cutel-lk |
