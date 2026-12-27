---
title: 计划
---

形式化在Lean的第一行之前就开始了。我们必须选定数学内容，给这些命题排出顺序，并决定哪些自己构建、哪些取自库中。本节为A1第6章作出这些选择。

## 什么是形式化

::: definition def:fla-formalization (形式化与形式陈述) {lean="none: a notion about Lean files, not a Lean object"}
数学内容的**形式化**是用形式语言写成的文本，包含其定义、各结果的命题及其证明，并且能被证明检查器接受。一个**形式化命题**是该语言中一个结果的命题：一个类型为`Prop`的项，检查器在任何人证明之前就能读取它并检查类型。
:::

本书的形式语言是Lean和Mathlib。形式化可能在三个地方出错：定义可能与书中的定义不一致；命题可能与书中说的不同；证明可能不成立。检查器能发现第三种错误，却永远发现不了前两种：它检查的是证明是否证明了该命题，而不是该命题是否是我们想要的那个。所以形式化需要人来审阅其定义和命题，也需要检查器来检验证明。为此，本章把每个形式化命题与其所形式化的A1命题并排放置，并标注A1的编号。

## 陈述及其顺序

A1第6章有七节。本章形式化了前四节和第六节的核心内容：即下表中的命题。第6.5节（基的变换）和第6.6节的全部内容是习题（@exr:fla-change-of-basis和@exr:fla-section-six）。第6.7节（计算机图形学）略去。

| A1 的陈述 | 它说明的内容 | 这里 |
| --- | --- | --- |
| @def:linear-map | 保持和与数乘的映射 | 9.2 |
| @prop:linear-map-rules | $T\mathbf{0} = \mathbf{0}$、$T(-\mathbf{v}) = -T\mathbf{v}$、组合 | 9.2、@exr:fla-linear-map-rules |
| @prop:composition-linear | 线性映射的复合仍是线性映射 | 9.2 |
| @def:kernel, @def:image | 映为零的向量，取值 | 9.3 |
| @prop:kernel-image-subspaces | 核与像都是子空间 | 9.3 |
| @prop:kernel-injective | 单射当且仅当核为零 | 9.3 |
| @thm:matrix-of-map | 每个从$K^n$到$K^m$的线性映射都是一个矩阵 | 9.4 |
| @thm:composition-matrix | 合成的矩阵是乘积 | 9.4 |
| @def:rank-of-map, @def:nullity | 像与核的维数 | 9.5 |
| @thm:rank-nullity-maps | $\dim V = \dim \ker T + \dim \operatorname{im} T$ | 9.6 |
| @cor:dimension-bounds | 维数的界 | @exr:fla-dimension-bounds |
| @cor:injective-iff-surjective | 单射就是满射 | 9.7 |
| @thm:isomorphic-iff-dimension | 同构当且仅当维数相等 | 9.7 |

顺序来自证明。一个命题只有在其证明所用到的命题都证明之后才能证明，所以我们从每个命题向它证明中用到的每个命题画箭头。这些箭头构成一个无环有向图，如@fig:fla-opening所示。任何遵循这些箭头的顺序都可以作为文件的顺序。本章采用A1的顺序，只改一处：第6.3节的推论放在第6.4节的矩阵之后，因为它们需要秩-零度定理，别的都不需要。

## 我们构建什么，取用什么

本章自己构建A1第6章的数学内容，即线性映射、核和像的定义，映射的矩阵，以及表中所有定理的证明。它从Mathlib中取用A1第4章和第5章提供的一切：域、向量空间、子空间、基和维数。A1第5章的形式化自成一章，第9.5节对此有更多说明。一条好原则是：想弄懂的自己构建，想用的直接取用。

文件从 Mathlib 中向量空间的假设开始。域`K`上的向量空间是一个类型`V`，带有加法类`AddCommGroup V`和标量乘法类`Module K V`。第 4 章解释了这样用类来表述假设的方法。

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]
```

## 先写陈述

好的开始方式是先写出文件中的所有形式化陈述，每条陈述后面附上证明`sorry`。然后 Lean 检查每条陈述是否是类型`Prop`的正确项，其名称已知且类型匹配，并对每个`sorry`发出警告。下面这样写出秩-零度定理，并采用 Mathlib 中核、像和维数的名称。

```text
open Module

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  sorry
```

```text
warning: declaration uses `sorry`
```

在这个阶段，关于`sorry`的警告是好消息：这条陈述讲得通。当文件中的所有陈述都只给出这个警告时，计划就完成了，随后的证明可以按任意顺序进行，只要顺着箭头的方向。

::: pitfall pit:fla-missing-hypothesis (书中只说明一次的假设)
A1 在 6.3 节开头说$V$是有限维的，此后不再重复。形式化陈述必须把它写进去。没有`[FiniteDimensional K V]`，上面的陈述就是假的，不可能有证明。在 Mathlib 中，当`V`是无限维时，`Module.finrank K V`是$0$，依据引理`Module.finrank_of_not_finite`。取`V`为`K × (ℕ → K)`，取`T`为到第二个分量的投影。它的核`K × {0}`有`finrank`$1$，它的像`ℕ → K`有`finrank`$0$，而`V`有`finrank`$0$。陈述就会是$0 = 1 + 0$。
:::

`sorry`阶段只有在我们将每条陈述与书本对照时，才能发现此类错误。检查器会接受带有`sorry`的假陈述，也会接受真陈述。

## 文件的排版

第 11 章介绍的 math3-lean 库为书中每一章都设有一个 Lean 文件。A1 第 6 章的文件是`Math3/A1/Ch06LinearMaps.lean`。我们的文件沿用它：顶部注释列出主要定义，所有名称放在一个命名空间里，本章的每一节有一个标题。

```lean
/-!
# Linear maps

The definitions and theorems of A1, Chapter 6, built on the vector spaces of Mathlib.
-/

open Module

namespace F4

/-! ### Linear maps (Section 9.2) -/

/-! ### Kernel and image (Section 9.3) -/

/-! ### Matrices (Section 9.4) -/

/-! ### The rank-nullity theorem (Section 9.6) -/

/-! ### Corollaries (Section 9.7) -/

end F4
```

注释`/-! ... -/`是模块的文档，Lean 的文档工具把它们显示为标题。每个定义和定理都有一条注释`/-- ... -/`，用文字重述 A1 中的陈述。在 math3-lean 中，每条还带有书中的标签，第 11 章对此有说明。本章的每一节展示文件中的相应部分。每一部分在顶部加上`import Mathlib`后也能单独编译，所以会重复`variable`行。

::: check chk:fla-plan
1. 检查器能发现形式化中的哪些错误，不能发现哪些错误？
2. A1 用@thm:rank-nullity-maps和@prop:kernel-injective证明@cor:injective-iff-surjective。这在@fig:fla-opening中给出哪些箭头？
3. 秩-零度定理的陈述为何需要`[FiniteDimensional K V]`，而不需要`[FiniteDimensional K W]`？
:::
