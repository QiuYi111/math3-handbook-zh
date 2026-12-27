---
title: 本章小结
---

- 系统F在简单类型λ演算（@def:sysf-types，@def:sysf-typing）基础上增加了类型变量、类型$\forall X.A$，以及项$\Lambda X.M$和$M\,[A]$。每个类型对应一个项（@fig:sysf-opening），检查器为每种项形式遵循一条规则（@alg:sysf-check）。
- 替换、主体约简以及Church–Rosser定理与第2章相同（@prop:sysf-substitution，@thm:sysf-subject-reduction，@thm:sysf-church-rosser）。以Curry风格表述，可类型性与类型检查是不可判定的（@thm:sysf-wells）。
- 系统F按行为编码布尔值、数、积、和、列表和空类型（@def:sysf-encoding）。这些编码的闭正规项正是预期的项（@prop:sysf-booleans），算术运算成立（@prop:sysf-numerals），并且前驱函数可定义，时间为$n$的线性时间（@prop:sysf-predecessor，@fig:sysf-pred）。
- 以逻辑角度理解，系统F是二阶命题逻辑，它定义了$\wedge$、$\vee$、$\bot$和$\exists$及其规则（@prop:sysf-connectives）。
- 量词$\forall X$遍历所有类型，包括自身。这种非直谓性排除了集合模型（@thm:sysf-reynolds）；在Lean中，它只允许用于`Prop`。
- 类型的关系解释给出了抽象定理：每个项都与自身相关（@def:sysf-relation，@lem:sysf-relation，@thm:sysf-abstraction，@fig:sysf-relation）。它的自由定理说明，$\forall X.X \to X$类型的项是恒等项，而$\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$类型的项与$\mathrm{map}$可交换（@thm:sysf-identity，@prop:sysf-map，@fig:sysf-free-theorem），这即是自然变换的平方。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\forall X.A$ | 工作于每个类型的项的类型 $X$ | @sec:sysf-rules |
| $\Lambda X.M$ | 一个项对类型变量的抽象 | @sec:sysf-rules |
| $M\,[A]$ | 一个项对一个类型的运用 | @sec:sysf-rules |
| $\operatorname{FTV}(A)$ | 一个类型的自由类型变量，或一个环境的自由类型变量 | @sec:sysf-rules |
| $\lvert M \rvert$ | 一个项的消去，其类型被移除 | @sec:sysf-rules |
| $\mathrm{Bool}$, $\mathrm{Nat}$, $\mathrm{List}\,A$ | 编码的布尔值、数字和列表 | @sec:sysf-encodings |
| $A \times B$, $A + B$ | 编码后的乘积和和 | @sec:sysf-encodings |
| $\bot$ | 空类型，$\forall X.X$，在系统F中 | @sec:sysf-encodings |
| $\exists Y.A$ | 编码的存在量词 | @sec:sysf-logic |
| $R : B \leftrightarrow C$ | 两个类型之间闭合项之间的关系 | @sec:sysf-parametricity |
| $[\![A]\!]\rho$ | 在环境中的类型的关系解释 | @sec:sysf-parametricity |
| $\rho_1 A$, $\rho_2 A$ | 一个环境下的类型两个实例 | @sec:sysf-parametricity |
