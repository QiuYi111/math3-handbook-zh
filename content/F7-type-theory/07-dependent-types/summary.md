---
title: 本章小结
---

- Π 型$\Pi x{:}A.B$是函数类型，其结果的类型以参数命名（@def:dept-pi）。箭头和$\forall$都是它的特例（@prop:dept-arrow，@prop:dept-forall-rules）。
- Σ 型$\Sigma x{:}A.B$由对组成，其中第二部分的类型依赖于第一部分（@def:dept-sigma）。`Exists`只能消去为命题，所以它没有第一投影（@prop:dept-exists）。
- 纯类型系统（@def:dept-pts）满足主归约性质（@thm:dept-subject-reduction）。λ-立方体中有八个这样的系统（@thm:dept-cube），而系统 F 是$\lambda 2$（@prop:dept-system-f）。
- 构造演算$\lambda C$包含全部四条规则（@def:dept-coc），可编码高阶逻辑，并且是强正规化的（@thm:dept-coc-sn）。
- 转换比较正规形（@thm:dept-decidable），正规形由正规化求值计算（@prop:dept-nbe）。双向检查只在改变模式时使用它（@thm:dept-bidirectional）。
- 在 Lean 中，展开器填入隐式参数，内核检查完整的项（@fig:dept-elaboration）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $\Pi x{:}A.B$ | 将每个 $a : A$ 送到 $B[x := a]$ 中一个项的函数的 Π 型 | @sec:dept-pi |
| $\Sigma x{:}A.B$ | 由 $a : A$ 和 $b : B[x := a]$ 组成的对的 Σ 型 | @sec:dept-sigma |
| $\mathrm{fst}$ | 一对元素的第一投影 | @sec:dept-sigma |
| $\mathrm{snd}$ | 一对元素的第二个投影 | @sec:dept-sigma |
| $*$ | 纯类型系统中类型的种类 | @sec:dept-cube |
| $\square$ | 纯类型系统中种类的种类 | @sec:dept-cube |
| $(s_1, s_2, s_3)$ | 纯类型系统的规则 | @sec:dept-cube |
| $\lambda C$ | 构造演算，λ-立方体中四条规则全部启用的角 | @sec:dept-coc |
| $A \equiv B$ | 转换 | @sec:dept-checking |
| $\Gamma \vdash t \Rightarrow A$ | $t$ 推断出类型 $A$ | @sec:dept-checking |
| $\Gamma \vdash t \Leftarrow A$ | $t$检验类型$A$ | @sec:dept-checking |
| $(c : A)$ | 一个注释 | @sec:dept-checking |
