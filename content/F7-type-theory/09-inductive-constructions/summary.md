---
title: 本章小结
---

- 归纳构造演算是带类$\mathrm{Sort}\,u$、公理和归纳声明的全局环境，以及δ步和ι步（@fig:cic-opening，@fig:cic-family）的构造演算。Coq 和 Lean 是它的两个版本。
- 判断$\mathcal{E}; \Gamma \vdash t : A$有环境和上下文（@def:cic-environment）。Π型具有层级$\mathrm{imax}(u, v)$，所以`Prop`是非直谓的，转换由β、δ、ι和η生成（@def:cic-judgement，@fig:cic-conversion）。
- 声明在类型正确、对其参数一致、严格正，且适合其宇宙时是可容许的（@def:cic-inductive）。互类型是带一个索引的一族（@prop:cic-mutual），嵌套类型是互类型（@def:cic-nested，@thm:cic-nested-reduction，@fig:cic-nested）。
- Coq 通过守卫条件检查不动点（@def:cic-guard，@fig:cic-guard），而 Lean 只认识递归子。二者可以互相表示（@prop:cic-recursor-guard）。
- 归约是合流的（@thm:cic-confluence）并保持类型（@thm:cic-subject-reduction），且类型在转换意义下唯一（@prop:cic-unique-type）。Werner 的规范化（@thm:cic-sn）使类型检查可判定（@thm:cic-decidable）。
- Go 内核推断类型，归约到弱头正规形，并用惰性δ归约检验转换（@alg:cic-kernel，@alg:cic-whnf，@alg:cic-defeq，@fig:cic-kernel）。它按转换接受$n + 0 = n$，拒绝$0 + n = n$（@prop:cic-nat-add，@fig:cic-trace），且它是可靠的（@prop:cic-kernel-sound）。
- 在 Lean 中，定义相等不具传递性（@prop:cic-transitivity，@fig:cic-transitivity），且一个带类型的项没有正规形（@prop:cic-abel-coquand）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{E}$ | 公理、定义和归纳声明的全局环境 | @sec:cic-rules |
| $\mathcal{E}; \Gamma \vdash t : A$ | $t$ 在环境 $\mathcal{E}$ 中，结合上下文 $\Gamma$，具有类型 $A$ | @sec:cic-rules |
| $\mathrm{Sort}\,u$ | $u$层级上的排序，带有$\mathrm{Prop} = \mathrm{Sort}\,0$和$\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$ | @sec:cic-rules |
| $\mathrm{imax}(u, v)$ | Π型的层级：若$v = 0$则为0，否则为$\max(u, v)$ | @sec:cic-rules |
| $c \to_\delta t$ | δ步展开定义 $c := t$ | @sec:cic-rules |
