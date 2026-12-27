---
title: 核与像
---

A1 把$T$的核定义为$T$映到$\mathbf{0}$的向量组成的集合，把像定义为$T$取到的值组成的集合（@def:kernel和@def:image）。然后证明两者都是子空间，并证明$T$是单射当且仅当它的核是$\{\mathbf{0}\}$。本节在 Lean 中做同样的事，并与 Mathlib 的`LinearMap.ker`和`LinearMap.range`比较。

## 核与像作为集合

我们遵循A1，先将核与像定义为集合。第八章说明，一个集合是一个谓词，符号`{v | ...}`用于构建它。

::: definition def:fla-kernel (核，形式上) {lean="none: the definition kernel of this chapter, below"}
对`T : V →ₗ[K] W`，集合`kernel T : Set V`定义为`{v | T v = 0}`。它形式化了@def:kernel。
:::

::: definition def:fla-image (像，形式上) {lean="none: the definition image of this chapter, below"}
对于`T : V →ₗ[K] W`，集合`image T : Set W`是`{w | ∃ v, T v = w}`。它形式化了@def:image。
:::

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

def kernel (T : V →ₗ[K] W) : Set V := {v | T v = 0}

def image (T : V →ₗ[K] W) : Set W := {w | ∃ v, T v = w}
```

## 两者都是子空间

A1 用子空间判别法@thm:subspace-test证明一个集合是子空间：它包含$\mathbf{0}$，并且对加法与数乘封闭。我们把这三个条件写成一个谓词`IsSubspace K S`，并用它表述@prop:kernel-image-subspaces。

::: theorem thm:fla-kernel-image-subspaces (核与像都是子空间（形式化版本）) {lean="none: the theorem kernel_image_subspaces of this chapter, below"}
对每一个`T : V →ₗ[K] W`，`IsSubspace K (kernel T)`和`IsSubspace K (image T)`均成立。它形式化了@prop:kernel-image-subspaces。
:::

```lean
variable (K) in
def IsSubspace {X : Type*} [AddCommGroup X] [Module K X] (S : Set X) : Prop :=
  (0 : X) ∈ S ∧ (∀ u v, u ∈ S → v ∈ S → u + v ∈ S) ∧ ∀ (c : K) v, v ∈ S → c • v ∈ S

theorem kernel_image_subspaces (T : V →ₗ[K] W) :
    IsSubspace K (kernel T) ∧ IsSubspace K (image T) := by
  refine ⟨⟨map_zero T, ?_, ?_⟩, ⟨⟨0, map_zero T⟩, ?_, ?_⟩⟩
  · intro u v hu hv
    have hu' : T u = 0 := hu
    have hv' : T v = 0 := hv
    show T (u + v) = 0
    rw [map_add, hu', hv', add_zero]
  · intro c v hv
    have hv' : T v = 0 := hv
    show T (c • v) = 0
    rw [map_smul, hv', smul_zero]
  · rintro _ _ ⟨u, rfl⟩ ⟨v, rfl⟩
    exact ⟨u + v, map_add T u v⟩
  · rintro c _ ⟨v, rfl⟩
    exact ⟨c • v, map_smul T c v⟩
```

证明对应 A1 的四种情况：和与倍，分别在核和像里。对核而言，`have hu' : T u = 0 := hu`这几行经计算展开成员关系，策略`show`对目标做同样的事。对像而言，8.2 节的模式`⟨u, rfl⟩`拆开一个成员关系`∃ u, T u = w`，并把`w`替换为`T u`。

## 从集合到子空间

谓词`IsSubspace`是我们自己定义的。在 Mathlib 中，`V`的一个子空间是结构`Submodule K V`的一项：一个集合`carrier`连同三个封闭性证明。我们的定理恰好给出这些证明，所以核就成为一个`Submodule`。

```lean
def kerSub (T : V →ₗ[K] W) : Submodule K V where
  carrier := kernel T
  zero_mem' := (kernel_image_subspaces T).1.1
  add_mem' := (kernel_image_subspaces T).1.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).1.2.2

def rangeSub (T : V →ₗ[K] W) : Submodule K W where
  carrier := image T
  zero_mem' := (kernel_image_subspaces T).2.1
  add_mem' := (kernel_image_subspaces T).2.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).2.2.2

example (T : V →ₗ[K] W) : kerSub T = LinearMap.ker T := rfl

example (T : V →ₗ[K] W) : rangeSub T = LinearMap.range T := by
  ext w
  rfl
```

第一个`example`说明，通过计算可得，我们的核就是 Mathlib 中的核。两个子空间相等当且仅当它们的载体相等，两个载体都展开为`{v | T v = 0}`。第二个结论需要先用`ext`，因为 Mathlib 把`LinearMap.range T`定义为整个空间`⊤`在`T`下的像，这是另一个写法不同、元素相同的项。从现在起，该文件使用`LinearMap.ker T`和`LinearMap.range T`，Mathlib 中关于它们有许多引理。

## 一个例子

@fig:fla-kernel-image展示了映射$T \colon \mathbb{R}^3 \to \mathbb{R}^2$，其中$T(x, y, z) = (x + y,\, 2x + 2y)$。它的核是平面$x + y = 0$，它的像是一条经过$(1, 2)$的直线。Lean 可以验证这两个集合中的元素。该映射是矩阵乘以向量，如第9.4节所述，而`fin_cases`逐坐标检查向量方程。

::: figure fig:fla-kernel-image {fig=f4-fla-kernel-image width=1.0}
映射$T(x, y, z) = (x + y, 2x + 2y)$。左图：在$\mathbb{R}^3$中，平面$x + y = 0$是`LinearMap.ker T`，向量$(1, -1, 5)$位于其中。右图：在$\mathbb{R}^2$中，过点$(1, 2)$的直线是`LinearMap.range T`。左边的点$(1, 0, 0)$映射到右边的点$(1, 2)$。整个平面映射到原点。
:::

```lean
noncomputable def T3 : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ) :=
  Matrix.mulVecLin !![1, 1, 0; 2, 2, 0]

example : ![1, -1, 5] ∈ LinearMap.ker T3 := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> simp [T3]

example : ![1, 2] ∈ LinearMap.range T3 := ⟨![1, 0, 0], by
  ext i
  fin_cases i <;> simp [T3]⟩
```

该定义是`noncomputable`，因为 Mathlib 中的实数不进行计算。证明无需计算：`simp`通过重写逐个求出每个坐标。

## 单射映射

本部分的最后一个定理是@prop:kernel-injective。在 Lean 中，`{0}`是只含一个元素`0`的集合。

::: theorem thm:fla-kernel-injective (单射当且仅当核为零，形式上成立。) {lean="none: the theorem kernel_injective of this chapter, below"}
对每个`T : V →ₗ[K] W`，有`Function.Injective T ↔ kernel T = {0}`。它形式化了@prop:kernel-injective。
:::

```lean
theorem kernel_injective (T : V →ₗ[K] W) :
    Function.Injective T ↔ kernel T = {0} := by
  constructor
  · intro h
    ext v
    constructor
    · intro hv
      have hv' : T v = T 0 := by rw [map_zero]; exact hv
      exact h hv'
    · intro hv
      rw [Set.mem_singleton_iff] at hv
      rw [hv]
      exact map_zero T
  · intro h u v huv
    have hk : u - v ∈ kernel T := by
      show T (u - v) = 0
      rw [map_sub, huv, sub_self]
    rw [h, Set.mem_singleton_iff] at hk
    exact sub_eq_zero.mp hk

end F4
```

证明逐行遵循 A1。若$T$是单射且$T\mathbf{v} = \mathbf{0} = T\mathbf{0}$，则$\mathbf{v} = \mathbf{0}$。反之，若$T\mathbf{u} = T\mathbf{v}$，则$\mathbf{u} - \mathbf{v}$属于核，因此它是$\mathbf{0}$。Mathlib 以`LinearMap.ker_eq_bot : LinearMap.ker f = ⊥ ↔ Function.Injective f`的形式给出了同一定理。其中零子空间是`⊥`，即子空间格中的最小元素。

::: check chk:fla-kernel-image
1. 为什么`rangeSub T = LinearMap.range T`需要`ext`，而`kerSub T = LinearMap.ker T`是`rfl`？
2. 在第二个`example`中，Lean 需要`ℝ³`中的哪个向量来证明`![1, 2]`在像中？再给出另一个可行的向量。
3. 在`kernel_injective`中，Mathlib 中哪个引理将`T (u - v)`转化为`T u - T v`？它替代了第9.2节中的哪个引理？
:::
