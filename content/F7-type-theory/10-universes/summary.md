---
title: 本章小结
---

- 若所有类型属于同一个类型，类型论就不一致，因此 Lean 构造了一塔宇宙，有`Prop : Type`、`Type : Type 1`等等（@sec:univ-why，@fig:univ-opening）。
- 累积宇宙将一个宇宙中的每种类型放入下一个宇宙（@def:univ-cumulative，@fig:univ-cumulative）。Lean 采用`ULift`和`PLift`来替代这一规则（@prop:univ-ulift）。
- Π 型位于其各部分层级$\mathrm{imax}$处，因此一个进入`Prop`的 Π 型是命题（@def:univ-level，@def:univ-imax，@fig:univ-imax，@prop:univ-imax-prop）。
- 层级之间的关系$l \le m$由分成$2^n$种情况判定（@alg:univ-levels，@thm:univ-level-decidable，@fig:univ-constraints）。带层级变量的声明在每个层级上都有一个实例（@prop:univ-polymorphism）。
- `Prop`是非直谓的（@prop:univ-prop-impredicative，@fig:univ-prop），这带回了系统 F 的编码。代价是`Or`和大多数其他命题没有大消除（@thm:univ-no-large-or）。
- 用`Type : Type`，Hurkens 的项证明了$\bot$（@thm:univ-hurkens，@fig:univ-hurkens）。任何同时具有$s : s$和$(s, s)$的系统都不一致，且该项没有范式（@thm:univ-girard，@alg:univ-hurkens，@fig:univ-loop）。
- 在 Lean 中，命题的任意两个证明都是定义相等的（@prop:univ-irrelevance）。只有没有构造子、或只有一个构造子且其参数为证明或索引的命题，才能消去到每一种类型（@def:univ-subsingleton-elim，@thm:univ-subsingleton，@alg:univ-subsingleton，@fig:univ-elimination）。因此`∃`隐藏了它的见证（@prop:univ-exists-truncated）。
- 在集合模型中，`Prop`是两个真值的集合，而`Type u`是不可达基数$V_\kappa$处的一个阶段（@fig:univ-sizes）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $*$, $\square$, $\triangle$ | Hurkens 的系统$\lambda U^-$的类型 | @sec:univ-girard-paradox |
| $\mathrm{El}$ | Tarski 式宇宙的解码 | @sec:univ-hierarchy |
| $\mathrm{imax}\,l\,m$ | 若$m$为 0 则为 0，否则为$l$和$m$的最大值的水平 | @sec:univ-levels |
| $[\![l]\!]_\rho$ | 水平表达式在赋值$\rho$下的值 | @sec:univ-levels |
| $l \le m$, $l \equiv m$ | 对所有赋值都成立的层级不等式和等价 | @sec:univ-levels |
| $\bot$, $\neg A$ | $\Pi q{:}*.\,q$和$A \to \bot$ | @sec:univ-girard-paradox |
| $\mathcal{P}X$ | $X \to *$在$X$上的谓词 | @sec:univ-girard-paradox |
