---
title: 补充阅读
---

## 历史

Mac Lane 于1963年定义了乘积满足结合的范畴，要求满足五边形以及关于单位的一长串方程[@maclane1963natural]。一年后，Kelly 证明这串方程中的一部分可由其余方程推出[@kelly1964]。Eilenberg 和 Kelly 在他们关于闭范畴的论文中给出了单态函子和单态变换的定义[@eilenbergkelly1966]。

关于两个乘积的论证见于 Eckmann 和 Hilton 关于一般范畴中带乘法对象的论文[@eckmannhilton1962]。他们心中已有拓扑学中的例子（@exr:mnct-topological-group）。Kelly 于1974年研究了带结构的范畴之间的伴随函子[@kelly1974]。单态范畴的情形就是@thm:mnct-adjoint。

方程@eq:mnct-cocycle比单态范畴出现得更早。Eilenberg 和 Mac Lane 在关于群上同调的工作中写下了它[@eilenbergmaclane1947]。带3-上循环的分次空间是 Etingof、Gelaki、Nikshych 和 Ostrik 的书[@etingof2015，第2章]中的标准例子。

## 它去了哪里

第二章证明关于映射$\alpha$、$\lambda$和$\rho$的每个形式图都是交换的，并且每个单态范畴都等价于一个严格范畴。第三章把态射画成图。第五章讨论哪些带3-上循环的分次空间具有辫子结构。第十章从范畴$\operatorname{Rep}_K(G)$及其到$\mathsf{Vect}_K$的遗忘函子恢复出群。

A10有一章讲群的上同调，并计算了循环群在所有次数上的这些群。在次数$3$时，结果与@exr:mnct-cyclic-classes一致。

## Mathlib（玛斯利布）

在 Mathlib [@mathlib2026] 中，单子范畴是 `MonoidalCategory` 的一个实例。单位对象是 `𝟙_ C`，结合态射是 `α_ X Y Z`，（左和右）单位态射分别是 `λ_ X` 和 `ρ_ X`。引理 `unitors_equal` 是 @eq:mnct-kelly-unit。

函子 `F` 上的结构是类型类 `F.LaxMonoidal`、`F.OplaxMonoidal` 和 `F.Monoidal`，而 `NatTrans.IsMonoidal` 表示一个变换是单子变换。对于伴随，`Adjunction.rightAdjointLaxMonoidal` 给出右伴随上的松弛单子结构，如 @thm:mnct-adjoint 的第 1 部分所示。范畴等价下 @prop:mnct-transport 的搬运（transport）是 `Monoidal.transport`。@thm:mnct-eckmann-hilton 中的论证位于命名空间 `EckmannHilton` 中。

## 其他书籍

@maclane1998的第 VII 章介绍了单子范畴，并证明了相干定理。在那里，$\alpha$ 则沿相反方向，从 $a \otimes (b \otimes c)$ 到 $(a \otimes b) \otimes c$。@etingof2015的第 2 章讨论了单子范畴、函子和自然变换，主要例子之一是分次空间和上循环。该书中单位的定义不同：单位是对象 $1$，带有同构 $1 \otimes 1 \to 1$，使得函子 $1 \otimes -$ 和 $- \otimes 1$ 都是等价函子。
