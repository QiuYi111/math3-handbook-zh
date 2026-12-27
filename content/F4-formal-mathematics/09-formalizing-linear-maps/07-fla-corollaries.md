---
title: 推论与整个文件
---

有了秩-零度定理，A1 的推论都很简短。本节证明其中两个推论，以及维数相同的空间同构的定理。然后我们来看整个文件：它有多长，篇幅用在了哪里，以及把它与书对应起来需要做什么。

本节独立成篇，因此重复了第9.6节中秩-零度定理的五步证明。本章文件中已经包含该定理。

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega
```

## 单射等价于满射

::: corollary cor:fla-injective-iff-surjective (单射等价于满射（形式化）) {lean="none: the theorem injective_iff_surjective of this chapter, below"}
若`V`和`W`都是有限维的，且`finrank K V = finrank K W`成立，则每个`T : V →ₗ[K] W`是单射当且仅当它是满射。它形式化了@cor:injective-iff-surjective。
:::

```lean
theorem injective_iff_surjective [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (hd : finrank K V = finrank K W) :
    Function.Injective T ↔ Function.Surjective T := by
  have h := rank_nullity T
  rw [← LinearMap.ker_eq_bot, ← LinearMap.range_eq_top]
  constructor
  · intro hk
    rw [hk, finrank_bot] at h
    exact Submodule.eq_top_of_finrank_eq (by omega)
  · intro hr
    rw [hr, finrank_top] at h
    exact Submodule.finrank_eq_zero.mp (by omega)
```

第一个`rw`将目标改写为`LinearMap.ker T = ⊥ ↔ LinearMap.range T = ⊤`，并用到第9.3节的引理及其关于满射的对应引理。接下来是A1的证明。若核为零，方程`h`说明像的维数等于`V`的维数，即`W`的维数。由`Submodule.eq_top_of_finrank_eq`，维数等于全空间的子空间就是整个空间。若像是整个空间，则`h`说明核的维数为零，因此由`Submodule.finrank_eq_zero`，核是零子空间。在两种情况下，`omega`都证明了引理所要求的维数等式。

## 同构空间

A1 称双射线性映射为同构。Mathlib 把这样的映射与其逆打包成线性等价`V ≃ₗ[K] W`，正如第 8.3 节用`Equiv`打包双射一样。两个空间同构的陈述是`Nonempty (V ≃ₗ[K] W)`：至少存在一个线性等价。

::: theorem thm:fla-isomorphic-iff-dimension (同构空间，形式上) {lean="none: the theorem isomorphic_iff_dimension of this chapter, below"}
若`V`和`W`都是有限维的，则`Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W`。它形式化了@thm:isomorphic-iff-dimension。
:::

```lean
theorem isomorphic_iff_dimension [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W := by
  constructor
  · rintro ⟨e⟩
    exact e.finrank_eq
  · intro hd
    let b := Module.finBasis K V
    let c := Module.finBasisOfFinrankEq K W hd.symm
    let T : V →ₗ[K] W := b.constr K c
    have hs : Function.Surjective T := by
      rw [← LinearMap.range_eq_top, eq_top_iff, ← c.span_eq, Submodule.span_le]
      rintro _ ⟨i, rfl⟩
      exact ⟨b i, b.constr_basis K c i⟩
    have hi : Function.Injective T := (injective_iff_surjective T hd).mpr hs
    exact ⟨LinearEquiv.ofBijective T ⟨hi, hs⟩⟩

end F4
```

A1 的证明方法相同。其中一个方向用引理`LinearEquiv.finrank_eq`：同构保持维数。另一个方向中，A1 取$V$的一组基$\mathbf{v}_1, \dots, \mathbf{v}_n$，以及$W$的一组基$\mathbf{w}_1, \dots, \mathbf{w}_n$。在 Lean 中，`Module.finBasis K V`是`V`的一组基，以`Fin (finrank K V)`为索引；由于维数相等，`Module.finBasisOfFinrankEq`给出`W`的一组基，其索引类型相同。然后 A1 依据@prop:map-from-basis，取满足$T\mathbf{v}_i = \mathbf{w}_i$的线性映射。在 Mathlib 中，这个映射是`b.constr K c`，而`b.constr_basis`说明它把`b i`映到`c i`。它的像包含每个`c i`，而`c i`张成`W`，所以`T`是满射。本节的推论说明它是单射，于是`LinearEquiv.ofBijective`把它打包成同构。

## 整个文件

第9.2至9.7节的内容合成一个文件。@fig:fla-file-size把每一部分的长度与它所形式化的A1对应章节的长度做了比较。代码清单共244行Lean代码（不含空行），而它所形式化的A1第6章的五节共有约8500个单词。与原文相比最长的是第9.3节，有67行，对应约1300个单词。这一节定义了核与像，证明它们是子空间，并把它们重新构建为Mathlib中的子空间。第9.2节较长也是同样的原因。第9.4节的矩阵和本节的推论，相比原文较短，因为大部分工作由Mathlib完成。第9.5节没有对应的A1章节，因为它直接采用了Mathlib中A1第5章的维数理论。

::: figure fig:fla-file-size {fig=f4-fla-file-size width=1.0}
深色条形：本章文件中每一部分用Lean代码行数表示的长度。浅色条形：该部分所形式化的A1第6章对应章节的长度，以百个单词为单位。第9.5节没有形式化第6章的任何章节。有自己定义的部分，相比A1原文较长。依赖Mathlib的部分，则较短。
:::

Mathlib用更少的行数完成同样的工作，适用于更一般的环，而且分散在许多文件中：`LinearMap.ker`和`LinearMap.range`位于`Mathlib/Algebra/Module/Submodule/Ker.lean`和`Range.lean`中，矩阵相关内容在`Mathlib/LinearAlgebra/Matrix/ToLin.lean`中，秩-零度定理在`Mathlib/LinearAlgebra/FiniteDimensional/Lemmas.lean`中。我们的文件是读者自己写的推导。它有意重复Mathlib，是为了展示库隐藏起来的步骤。日常形式化时，会直接使用库中的形式，正如A1第6章的math3-lean文件那样。

## 把文件与书对应起来

一个形式化陈述，只有当读者能从书上的陈述找到它时，才对读者有用。本章的文件在每个陈述块中都写明了A1的标签。库math3-lean更进一步。书中陈述的每个定义和定理都带有一个属性`@[book "label"]`，例如`@[book "thm:rank-nullity-maps"]`。程序`lake exe bookexport`把这些属性收集到文件`book.json`中，其中包括陈述、证明所用的公理，以及证明是否完整。本书的构建过程读取这个文件，并在每个有关联的陈述后面加上一个Lean标记。如果证明使用了`sorry`，或使用了第3.7节三条公理以外的公理，库的检查`checkaxioms`就会失败。第11章展示了这一过程。

要把文件与书对应起来，我们应当给每个定理加上属性，把文件放进math3-lean，并让构建过程检查它。由于这个文件有意重复Mathlib，A1 的关联仍留在 math3-lean 文件中使用 Mathlib 名称的较短版本上。本章的文件用于学习，math3-lean 文件用于书。

::: check chk:fla-corollaries
1. 为什么“`V`和`W`同构”写作`Nonempty (V ≃ₗ[K] W)`，而不是`V ≃ₗ[K] W`？
2. 在`isomorphic_iff_dimension`中，为什么证明需要`Module.finBasisOfFinrankEq`，而不需要`Module.finBasis K W`？
3. 与 A1 中的原文相比，文件中哪一部分最长？为什么？
:::
