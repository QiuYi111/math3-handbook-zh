---
title: Lean 中的集合：类型、Set、Cardinal、Ordinal 和 ZFSet
---

本书每章都以一节 Lean 内容收尾。本章汇集这些内容，并解释它们背后的基础。Lean 并不建立在 ZFC 之上。Lean 的对象是项，每个项都有一个类型。因此，本卷关于集合、大小和良序的问题，在 Lean 中有四种不同的形式，@fig:stl-opening展示了它们。

::: figure fig:stl-opening {fig=f3-stl-opening width=0.95}
本章在 Lean 中讨论大小的四种方式。一个`Set α`是类型上的谓词。一个`Cardinal`是等价意义下的类型。一个`Ordinal`是同构意义下的良序。一个`ZFSet`是外延相等意义下的预集。
:::

第11.1节解释`Set α`，即类型上的谓词类型，以及它与 ZFC 中的集合有何不同。第11.2节和第11.3节把基数和序数构造成商，并涉及 Lean 的宇宙。第11.4节讲选择，这是 Lean 的一条公理。第11.5节在 Lean 中构造`ZFSet`，即 ZFC 的一个模型。第11.6节在 Lean 中再次证明本卷的重要成果。第11.7节比较 ZFC 中的类与 Lean 的宇宙。

本章的所有代码清单都已用 Lean 4 和 Mathlib 核对。每道练习是一段待补全的 Lean 代码，每个解答都能编译。

## 目标

学完本章后，你可以：

- 把`Set α`理解为`α`上的谓词类型，并用`ext`和`simp`证明关于集合的简单事实；
- 解释 Mathlib 如何把`Cardinal`和`Ordinal`构造为商，以及它们为什么位于高一级的宇宙中；
- 把 Burali-Forti 悖论表述为关于宇宙的命题`not_small_ordinal`；
- 用`#print axioms`找出 Lean 的三条公理，并指出哪个证明用到了选择；
- 解释预集及其商`ZFSet`如何给出 ZFC 的一个模型，并在 Mathlib 中找到 ZFC 的公理，把它们作为定理；
- 逐步理解 Lean 中$2^{\aleph_0} \ne \aleph_\omega$的证明；
- 比较 ZFC 中的真类与 Lean 中的宇宙。

## 先决条件

你需要第一章的公理，包括类和“不存在全集”的定理（@def:zfc-class、@thm:zfc-no-universal-set、@def:zfc-zfc）。你需要第三章的序型和 Burali-Forti 悖论（@def:wo-order-type、@thm:wo-burali-forti），第六章的基数（@def:crd-cardinal、@thm:crd-hessenberg），以及第七章的 Zorn 引理（@thm:cho-zorn）。第11.6节用到第八章的 König 定理及其推论（@thm:cof-konig、@cor:cof-continuum-not-aleph-omega）。你还需要会阅读简短的 Lean 证明，F1 第十二章会教你怎样读。
