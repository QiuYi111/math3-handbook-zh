---
title: Kan 扩张
---

设$H$是群$G$的子群。忘掉$H$之外的元素后，每个$G$-集都成为$H$-集。换个方向，一个$H$-集$X$给出两个$G$-集：诱导的$G$-集$G \times_H X$和余诱导的$G$-集$\operatorname{Hom}_H(G, X)$。它们分别是限制到$H$的左伴随和右伴随。用函子的语言说，一个$G$-集就是函子$\mathsf{B}G \to \mathsf{Set}$，而限制就是与包含映射$\mathsf{B}H \to \mathsf{B}G$复合。

@fig:kan-induced展示了$S_3$中一个阶为$2$的子群所诱导的$G$-集。

::: figure fig:kan-induced {fig=f6-kan-induced width=0.95}
取$H = \{e, s\}$且$s = (1\,2)$，并取$X = \{0, 1\}$，其中$s$的作用是交换，诱导出的$S_3$-集为$G \times_H X$。左图：用$12$个对$(g, x)$表示，每列对应一个$g \in S_3$，每个左陪集$g H$的各列并排放置。一条线段连接同一类中的两个对$(g s, x)$和$(g, s \cdot x)$。右图：$6$个类$[g, x]$排成$3$块，每个陪集$g H$对应一块，并展示$t = (1\,2\,3)$的作用，它把每块移到下一块。程序找到$6$个类，每个类含$2$个对，因此$|G \times_H X| = [G : H] \, |X| = 3 \cdot 2$。对于$H$在$X$上的平凡作用，它找到$2$个轨道中的$6$个类。
:::

Kan 扩张推广了这种构造。设$K \colon \mathcal{C} \to \mathcal{D}$和$F \colon \mathcal{C} \to \mathcal{E}$为函子。左 Kan 扩张$\operatorname{Lan}_K F$是一个函子$\mathcal{D} \to \mathcal{E}$，连同一个变换$F \Rightarrow (\operatorname{Lan}_K F) \circ K$，它在所有这样的对中是万有的，而右 Kan 扩张$\operatorname{Ran}_K F$是对偶的。余极限、极限、伴随函子和 Yoneda 引理都是它的例子，因此 Mac Lane 写道：所有概念都是 Kan 扩张。

本章通过逗号范畴上的逐点公式计算 Kan 扩张。它把每个预层写成可表预层的余极限，并沿 Yoneda 嵌入扩张函子，由此得到神经和几何实现。余端使该公式多了一种形式。

Go 程序包`kan`计算逗号范畴、到有限集的函子的 Kan 扩张以及诱导的$G$-集，并验证万有性质。

## 目标

学完本章，你可以：

- 构建一个$H$-集的诱导和余诱导$G$-集，并统计它们的元素个数；
- 定义左、右 Kan 扩张，并证明它们是沿一个函子的限制的伴随；
- 按逗号范畴上的逐点公式计算一个Kan扩张；
- 证明伴随函子、余极限、极限和可表函子都是 Kan 扩展；
- 把一个预层写成可表对象的余极限，并沿 Yoneda 嵌入扩张一个函子；
- 定义终点（end）和余终点（coend），并将自然变换写成一个终点；
- 用程序计算有限范畴间函子的Kan扩张。

## 先决条件

本章使用 A3 中的群作用与陪集（@def:act-action、@def:cos-left-coset、@def:cos-index），以及把作用看作函子（@prop:fnt-actions）。它使用函子范畴与 whiskering（@def:fnt-functor-category、@def:fnt-horizontal），以及余极限与极限（@def:lim-limit、@prop:lim-set、@thm:lim-pointwise）。它使用带泛箭头的伴随（@def:adj-adjunction、@thm:adj-universal-arrows）。它还使用逗号范畴（@def:aft-comma）、Yoneda 引理（@thm:yon-lemma）和元素范畴（@def:yon-elements）。
