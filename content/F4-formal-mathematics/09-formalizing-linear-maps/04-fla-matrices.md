---
title: 矩阵与映射
---

A1 在@thm:matrix-of-map中证明：每个线性映射$T \colon K^n \to K^m$都是乘以唯一一个$m \times n$矩阵$A$，即第$j$列为$T\mathbf{e}_j$的矩阵。本节在 Lean 中陈述并证明该定理，然后证明复合映射的矩阵是两个矩阵的乘积。

## Mathlib 中的矩阵

在 Mathlib 中，矩阵是双下标函数。

```lean
#print Matrix
```

```text
def Matrix.{u, u', v} : Type u → Type u' → Type v → Type (max u u' v) :=
fun m n α => m → n → α
```

所以`Matrix (Fin m) (Fin n) K`是类型`Fin m → Fin n → K`，而`A i j`是第`i`行第`j`列的元素，下标从0开始。`Kⁿ`中的向量是函数`Fin n → K`。矩阵与向量的乘积是`A *ᵥ x`，其第`i`个元素是`j`对`A i j * x j`求和。记号`!![1, 2; 3, 4]`按行书写矩阵，记号`![1, 0]`书写向量。

```lean
open Matrix

#eval !![1, 2; 3, 4] *ᵥ ![1, 0]
#eval !![1, 2; 3, 4] *ᵥ ![0, 1]
```

```text
![1, 3]
![2, 4]
```

两个结果是矩阵的列。本节的核心思想是：矩阵乘以单位向量$\mathbf{e}_j$得到第$j$列。在Lean中，单位向量$\mathbf{e}_j$是`Pi.single j 1`：在`1`处为`j`，其余位置为`0`的函数。

映射$\mathbf{x} \mapsto A\mathbf{x}$是线性的，Mathlib 将它与证明打包为`Matrix.mulVecLin A : (Fin n → K) →ₗ[K] (Fin m → K)`。它的值就是这些乘积，可以直接计算：

```lean
example (A : Matrix (Fin 2) (Fin 3) ℚ) (x : Fin 3 → ℚ) : A.mulVecLin x = A *ᵥ x := rfl
```

## 一个映射的矩阵

我们像 A1 那样逐个元素定义线性映射的矩阵：元素`(i, j)`是$T\mathbf{e}_j$的坐标`i`。

```lean
open Matrix

variable {K : Type*} [Field K] {m n p : ℕ}

namespace F4

def matrixOf (T : (Fin n → K) →ₗ[K] (Fin m → K)) : Matrix (Fin m) (Fin n) K :=
  fun i j => T (Pi.single j 1) i
```

::: theorem thm:fla-matrix-of-map (映射的矩阵，形式上) {lean="none: the theorem matrix_of_map of this chapter, below"}
对每个`T : (Fin n → K) →ₗ[K] (Fin m → K)`，有`T x = matrixOf T *ᵥ x`对所有`x`成立；每个满足`T x = A *ᵥ x`对所有`x`成立的矩阵`A`，就是`matrixOf T`。它形式化了@thm:matrix-of-map。
:::

```lean
theorem matrix_of_map (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    (∀ x, T x = matrixOf T *ᵥ x) ∧
      ∀ A : Matrix (Fin m) (Fin n) K, (∀ x, T x = A *ᵥ x) → A = matrixOf T := by
  constructor
  · intro x
    have hx : x = ∑ j, x j • Pi.single j 1 := by
      ext i
      simp [Finset.sum_apply, Pi.single_apply]
    conv_lhs => rw [hx]
    rw [map_sum]
    ext i
    simp [Matrix.mulVec, dotProduct, matrixOf, Finset.sum_apply, mul_comm]
  · intro A hA
    ext i j
    simp [matrixOf, hA]
```

存在性的证明就是 A1 的证明。向量$\mathbf{x}$是单位向量的组合$\sum_j x_j \mathbf{e}_j$，即`hx`。策略`conv_lhs => rw [hx]`只把目标左边的`x`改写成这种形式，因为普通的`rw [hx]`也会改动右边的`x`。然后`map_sum`和`simp`配合`map_smul`得到$T\mathbf{x} = \sum_j x_j\, T\mathbf{e}_j$。这个和的坐标`i`是$\sum_j T(\mathbf{e}_j)_i\, x_j$，也就是`matrixOf T *ᵥ x`的坐标`i`。最后的`simp`在展开`mulVec`和`dotProduct`后能看出这一点，其中`mul_comm`用于调整因子的顺序。

唯一性的证明取`A`的元素`(i, j)`。由于`A *ᵥ Pi.single j 1`是`A`的第`j`列，假设`hA`取单位向量时说明这一列是$T\mathbf{e}_j$。Mathlib 有关于列的这一事实，可作为`simp`的引理，由`simp`找到。@fig:fla-matrix-map展示了这两部分。

::: figure fig:fla-matrix-map {fig=f4-fla-matrix-map width=1.0}
映射的矩阵$T(x, y, z) = (x + 2y,\, y + 3z)$。左：$\mathbb{Q}^3$的单位向量`Pi.single 0 1`、`Pi.single 1 1`和`Pi.single 2 1`。中：矩阵`matrixOf T`，其第$j$列是$T\mathbf{e}_j$。右：向量$\mathbf{x}$变为$T\mathbf{x}$，这是各列按权重$x_0, x_1, x_2$组合而成。
:::

用`#eval`做个检验：矩阵映射的矩阵就是该矩阵本身。

```lean
def A0 : Matrix (Fin 2) (Fin 3) ℚ := !![1, 2, 0; 0, 1, 3]

#eval matrixOf A0.mulVecLin
#eval A0 *ᵥ ![1, 1, 1]
```

```text
!![1, 2, 0; 0, 1, 3]
![3, 4]
```

第一行对每个$j$计算$T\mathbf{e}_j$，并从结果构建矩阵。此处使用`#eval`是可行的，因为这些数是有理数。

## 复合映射的矩阵

A1 对任意空间的基证明了@thm:composition-matrix。这里我们针对$K^n$的单位向量证明它，并在下面从 Mathlib 得到一般形式。证明用到@thm:fla-matrix-of-map的唯一性部分：要证明一个矩阵是某个映射的矩阵，只需证明它给出了这个映射的取值。

```lean
theorem matrixOf_comp (S : (Fin m → K) →ₗ[K] (Fin p → K))
    (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    matrixOf (S ∘ₗ T) = matrixOf S * matrixOf T := by
  symm
  apply (matrix_of_map (S ∘ₗ T)).2
  intro x
  rw [LinearMap.comp_apply, (matrix_of_map T).1 x, (matrix_of_map S).1, Matrix.mulVec_mulVec]

end F4
```

在`symm`和`apply`之后，目标是$S(T\mathbf{x}) = (AB)\mathbf{x}$，其中$A$和$B$分别是$S$和$T$的矩阵。重写先把$T\mathbf{x}$换成$B\mathbf{x}$，再把$S(B\mathbf{x})$换成$A(B\mathbf{x})$，引理`Matrix.mulVec_mulVec`把$A(B\mathbf{x})$变成$(AB)\mathbf{x}$。A1 通过计算乘积的第$j$列证明同一事实。这里的证明不需要逐元素计算，因为上一部分的定理已经完成了这项工作。

## Mathlib 的形式

在 Mathlib 中，`matrixOf`名为`LinearMap.toMatrix'`，其逆是`Matrix.toLin'`。它们构成从`Fin n → K`到`Fin m → K`的映射与矩阵之间的线性等价。对于`V`的基`b`与`W`的基`c`，映射`LinearMap.toMatrix b c`给出 A1 中的矩阵@def:matrix-of-map，引理`LinearMap.toMatrix_comp`正是完整的@thm:composition-matrix。@exr:fla-change-of-basis将它们用于基变换。

::: check chk:fla-matrices
1. `#eval !![1, 2; 3, 4] *ᵥ ![1, 1]`会打印什么？为什么它是两列之和？
2. 为什么`matrix_of_map`的证明使用`conv_lhs => rw [hx]`而不使用`rw [hx]`？
3. `matrixOf_comp`的证明从不计算乘积的任何元素。是哪个定理替它完成了这项工作？
:::
