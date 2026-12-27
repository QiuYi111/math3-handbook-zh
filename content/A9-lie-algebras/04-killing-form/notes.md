---
title: 补充阅读
---

## 历史注记

Killing 研究了$\operatorname{ad} x$的特征方程及其系数给出的不变量[@killing1888]。当$L = [L, L]$时，第二个系数是$-\tfrac12\kappa(x, x)$（@exr:kill-char-poly）。嘉当 1894 年的论文为 Killing 的单代数分类给出了完整的证明。该文用这个二次型得到了本章的两个判别准则[@cartan1894]。后来，嘉当还分类了实形式[@hawkins2000]。

## 后续内容

第 5 章用其他模的迹形式构造 Casimir 元素，并证明 Weyl 定理。第 6 章把$\kappa$限制到嘉当子代数上，得到根的欧几里得空间。

在 Mathlib [@mathlib2026] 中，这些形式是`LieModule.traceForm`和`killingForm`。定理`LieModule.isNilpotent_derivedSeries_of_traceForm_eq_zero`与@thm:kill-cartan-solvable很接近。它假设整个迹形式为$0$，并得出$[L, L]$以幂零映射作用。@cor:kill-solvable-killing就是`LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero`。类`LieAlgebra.IsKilling`表示$\kappa$非退化，且@thm:kill-cartan-semisimple就是`LieAlgebra.hasTrivialRadical_iff_isKilling`。@thm:kill-derivations-inner就是`LieDerivation.IsKilling.exists_eq_ad`。@prop:kill-sl-n和@prop:kill-solvable-converse尚未收入 Mathlib。

## 其他参考书

[@humphreys1972，第 II 章]在其第 4 节和第 5 节中用同一个迹引理证明了第 4.4 至 4.7 节的结果。[@erdmannwildon2006，第 9 章]用复共轭在$\mathbb{C}$上给出嘉当判别准则，如@exr:kill-trace-lemma所述。[@jacobson1962，第 III 章]在特征$0$的任意域上讨论。
