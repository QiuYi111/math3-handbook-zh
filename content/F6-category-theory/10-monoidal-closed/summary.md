---
title: 本章小结
---

- 一个单子（monoidal）范畴有对象与态射的乘积$A \otimes B$、一个单位对象$I$，以及满足五边形与三角形（@def:mcc-monoidal）的自然同构$\alpha$、$\lambda$和$\rho$。集合、向量空间、自函子和矩阵都是它的实例。
- 根据相干定理，由$\alpha$、$\lambda$和$\rho$构成的所有图都可交换（@thm:mcc-coherence）。松弛单子函子有一个自然映射$\varphi \colon F(A) \otimes F(B) \to F(A \otimes B)$，而自由向量空间函子是强单子函子（@prop:mcc-free-strong）。
- 辫子是自然同构$\sigma_{A, B} \colon A \otimes B \to B \otimes A$，它满足两个六边形；当$\sigma_{B, A} \sigma_{A, B} = 1$时（@def:mcc-braided），辫子是对称的。在分次向量空间上，符号规则是一种对称，但不是交换（@prop:mcc-graded-symmetric）。
- 单子对象有$\mu \colon M \otimes M \to M$和$\eta \colon I \to M$，并把单子法则作为态射的方程来满足（@def:mcc-monoid-object）。在四个范畴中，单子对象分别是单子群、环、代数和拓扑单子群（@thm:mcc-monoid-objects）；在自函子范畴中，它们是单子（@thm:mcc-endofunctor-monads）。
- 如果每个$- \otimes A$都有右伴随$[A, -]$（@def:mcc-closed），则称单子范畴是闭的。向量空间范畴是闭的，其中$[V, W] = \operatorname{Hom}(V, W)$（@thm:mcc-vect-closed）。
- 笛卡尔闭范畴以$B^A$为指数对象，并带有$\operatorname{ev} \colon B^A \times A \to B$（@def:mcc-cartesian-closed）。集合、小范畴和预层构成笛卡尔闭范畴（@thm:mcc-set-ccc、@thm:mcc-presheaf-ccc）。空间不具备这一性质（@prop:mcc-top-not-ccc），但局部紧豪斯多夫空间是可指数化的（@prop:mcc-exponential-law）。
- 在笛卡尔闭范畴中，积对和满足分配律（@prop:mcc-distributive）。因此，既有零对象又有非零对象的范畴不是笛卡尔闭的。
- 简单类型$\lambda$演算的项是每个笛卡尔闭范畴中的态射，其中抽象对应转置（@eq:mcc-interpretation），并且$\beta$和$\eta$规则成立（@prop:mcc-beta-eta）。这些项构成自由笛卡尔闭范畴。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A \otimes B$ | 一个单子范畴中两个对象或两个态射的单子积 | @sec:mcc-monoidal |
| $I$ | 一个单子范畴的单位对象 | @sec:mcc-monoidal |
| $\alpha_{A, B, C}$ | 一个单子范畴的结合子，从 $(A \otimes B) \otimes C$ 到 $A \otimes (B \otimes C)$ | @sec:mcc-monoidal |
| $\lambda_{A}$ | 一个单子范畴的左单位态射，从 $I \otimes A$ 到 $A$ | @sec:mcc-monoidal |
| $\rho_{A}$ | 一个单子范畴的右单位态射，从 $A \otimes I$ 到 $A$ | @sec:mcc-monoidal |
| $\sigma_{A, B}$ | 兰兰对一个辫子单畴的辫操作，从 $A \otimes B$ 到 $B \otimes A$ | @sec:mcc-braided |
| $[A, B]$ | 两个对象$A$和$B$在闭合单子范畴中的内部同构 | @sec:mcc-closed |
| $B^{A}$ | 在笛卡尔闭范畴中，$A$与$B$的指数对象 | @sec:mcc-closed |
| $\operatorname{ev}$ | 内积对象的评价值态射 | @sec:mcc-closed |
