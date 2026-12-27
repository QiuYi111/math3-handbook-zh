---
title: 本章小结
---

- 自应用使无类型演算不适合用来表示逻辑（@sec:stlc-why）；简单类型排除了自应用。
- 简单类型由原子通过 $\to$（@def:stlc-type）构造。规则 var、${\to}\mathrm{I}$ 和 ${\to}\mathrm{E}$ 推导出判断 $\Gamma \vdash M : A$（@def:stlc-context、@def:stlc-typing、@fig:stlc-rules），采用 Church 风格或 Curry 风格（@fig:stlc-church-curry），而 `Check` 构造推导（@alg:stlc-check）。
- 类型判断具有弱化、生成以及（在丘奇风格下）唯一类型（@prop:stlc-weakening，@prop:stlc-generation，@prop:stlc-unique-type）。没有项含$x x$是可类型的（@prop:stlc-no-omega）。β-步保持类型（@prop:stlc-substitution，@thm:stlc-subject-reduction）；β-展开则不一定。
- 纯项的类型是其类型方程的解（@prop:stlc-equations）。鲁滨逊合一求解这些方程，或在发生检查时失败（@alg:stlc-infer、@prop:stlc-unification、@fig:stlc-unification），因此每个可类型的项都有主类型（@def:stlc-unifier、@thm:stlc-principal）。
- 一步只生成阶数更小的重写项（@def:stlc-degree、@lem:stlc-created），因此每个带类型的项都有正规形（@thm:stlc-weak-normalization、@alg:stlc-normalize、@fig:stlc-degrees），但可能需要经过指数塔那么多步（@eq:stlc-tower-lower、@fig:stlc-tower）。
- 泰特的可归约项满足CR1到CR3（@def:stlc-reducible、@fig:stlc-reducibility、@prop:stlc-reducible-sn）；结合@lem:stlc-abstraction，每个带类型的项都是可归约的（@thm:stlc-tait），因此是强规范化的（@thm:stlc-strong-normalization）。
- 在$N$处，闭正规项是数词和$\lambda f.f$（@lem:stlc-closed-normal）。可定义的函数是扩展多项式（@fig:stlc-numerals，@thm:stlc-schwichtenberg），因此前驱函数不可定义（@prop:stlc-no-predecessor），且该演算在$N$处无法解释自身（@prop:stlc-no-interpreter）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $o$, $o'$ | 基本类型 | @sec:stlc-rules |
| $A \to B$ | 从$A$到$B$的函数类型 | @sec:stlc-rules |
| $\Gamma \vdash M : A$ | 兰兰在上下文$\Gamma$中，项$M$的类型是$A$ | @sec:stlc-rules |
| $\operatorname{dom}(\Gamma)$ | 上下文的变量 $\Gamma$ | @sec:stlc-rules |
| $\lvert M \rvert$ | 克里奇式项的消去，其纯项 | @sec:stlc-rules |
| $A \times B$, $A + B$ | 两种类型的乘积和和 | @sec:stlc-rules |
| $\tau(M)$, $E(M)$ | 含变量的类型与纯项的方程 | @sec:stlc-inference |
| $\delta(A)$ | 一个类型的度数，其高度 | @sec:stlc-weak |
| $N_A$ | $A$ 中 $(A \to A) \to A \to A$ 类型的数码；$N$ 是 $N_o$ | @sec:stlc-weak |
| $2 \uparrow\uparrow k$ | 二的塔 $k$ | @sec:stlc-weak |
| $\mathrm{Red}_A$ | 类型为$A$的可约项 | @sec:stlc-tait |
| $M[\vec{x} := \vec{N}]$ | 同时代入 | @sec:stlc-tait |
| $\overline{n}_A$ | $n$的教堂数在类型$A$中 | @sec:stlc-expressive |
