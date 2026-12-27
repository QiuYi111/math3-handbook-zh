---
title: 答案与解法
---

## 检查题的答案

::: answer chk:fla-plan
1. 跳棋发现了一个无法证明其命题的证明。它找不到与书中定义不同的定义，也找不到表达与书中内容不同的命题，因为它不知道书中的含义。
2. 有两条箭头：一条从@cor:injective-iff-surjective指向@thm:rank-nullity-maps，另一条从它指向@prop:kernel-injective。
3. 该定理计算了`V`、核与像的维数。核是`V`的一个子空间，像则是`V`的像，因此当`V`有有限维时，核与像均有有限维。空间`W`不起作用，它可以有无限维，正如A1在定理之后所指出的。
:::

::: answer chk:fla-maps
1. 函数`toFun : V → W`未提及`K`；只有法则`map_smul`提及。同一个群可以是多个域上的向量空间。例如，`ℂ`是`ℂ`和`ℝ`上的向量空间。一个映射可以在`ℝ`上是线性的，但在`ℂ`上不是，复共轭就是一个例子。
2. `map_add`和`map_smul`是证明。同一命题的两个证明根据证明无关性是相等的，因此`congr`无需帮助便闭合了这些等式。
3. `σ`是从`V`的标量到`W`的标量的环映射。在`V →ₗ[K] W`中，它为`RingHom.id K`，且`σ m`化为`m`。
:::

::: answer chk:fla-kernel-image
1. `LinearMap.ker T`以`{v | T v = 0}`为载体，与`kernel T`相同集合，因此两个结构通过计算一致。`LinearMap.range T`是`⊤`在`T`作用下的像，其载体是集合`{w | ∃ v, v ∈ ⊤ ∧ T v = w}`。它包含与`image T`相同的成员，但属于不同的表达式，因此证明需比较成员。
2. 向量 `![1, 0, 0]`。每个向量 $(x, y, z)$ 满足 $x + y = 1$，例如 `![0, 1, 7]`。
3. Mathlib 中的引理 `map_sub`。它替代了第 9.2 节中的 `LinMap.map_sub`。
:::

::: answer chk:fla-matrices
1. 它打印`![3, 7]`。向量`![1, 1]`是$\mathbf{e}_0 + \mathbf{e}_1$，与单位向量相乘得到一列，因此结果是两列$(1, 3)$和$(2, 4)$的和。
2. 一个普通的`rw [hx]`取代了目标中的每个`x`，也取代了`matrixOf T *ᵥ x`右侧的`x`。然后右边也变成一个长和式，最后的`simp`无法看到`matrixOf T *ᵥ x`的坐标。`conv_lhs`将重写限制在左边。
3. `matrix_of_map`的唯一性部分。它将命题归结为映射在向量上的取值，而`Matrix.mulVec_mulVec`完成其余部分。
:::

::: answer chk:fla-dimension
1. 它是`0`。空间`ℕ → ℝ`具有无限维，而`finrank`为这样的空间给出了垃圾值`0`。
2. 每条不位于平面$x + y = 0$内的通过$\mathbf{0}$的直线，例如通过$(0, 1, 0)$的直线或通过$(1, 1, 1)$的直线。
3. 每个域都是除环。Mathlib 提供了一个从`Field K`到`DivisionRing K`的实例，当引理需要除环时，实例搜索会找到它。
:::

::: answer chk:fla-rank-nullity
1. 步骤 `hspan : C.map T = LinearMap.range T`。
2. 子空间上的序`≤`是包含关系，因此目标转化为`∀ w, w ∈ LinearMap.range T → w ∈ C.map T`。战术`rintro`引入了`w`以及`∃ v, T v = w`的证明，而模式`⟨v, rfl⟩`则将该证明拆解，并将`w`替换为`T v`。
3. 它知道方程`hdim`和`hCdim`，其中`finrank K C`是一个额外的未知数。目标通过线性运算从两个方程得出，而`omega`确实做到了这一点。
:::

::: answer chk:fla-corollaries
1. 类型`V ≃ₗ[K] W`是数据：其项是线性等价关系。一个陈述必须是命题，而`Nonempty (V ≃ₗ[K] W)`是该类型有项的命题。
2. `Module.finBasis K W`以`Fin (finrank K W)`为索引，而`Module.Basis.constr`需要`W`的向量，其索引类型与`V`的基相同，即`Fin (finrank K V)`。这两种类型仅在假设`hd`下相等，而非通过计算得出，因此该证明请求Mathlib提供`W`的一个具有合适索引类型的基。
3. 第九节第3段的内容，共67行，约1300词，属于A1水平。该部分内容手动构建了Mathlib中提供的核与像作为集合、证明它们是子空间，并再次以Mathlib中的子空间形式呈现这些集合。A1水平只需几行代码即可完成这些定义及证明。
:::

## 解法

::: solution exr:fla-state-five
所有解法的Lean代码合并为一个文件。它首先定义通用变量，以及第9.2节中`LinMap`的定义及其共轭。

```lean
open Module Matrix

variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4.Sol

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

每一句话都是类型为`Prop`的定义。Lean 检查其类型和名称，而`#check`表明它是一个命题。

```lean
section
variable (K V W)

def FibersStatement : Prop :=
  ∀ (T : V →ₗ[K] W) (v₀ v : V) (w : W), T v₀ = w → (T v = w ↔ v - v₀ ∈ LinearMap.ker T)

def DimensionBoundStatement : Prop :=
  FiniteDimensional K V → FiniteDimensional K W →
    ∀ T : V →ₗ[K] W, Function.Injective T → finrank K V ≤ finrank K W

def MapFromBasisStatement : Prop :=
  ∀ (n : ℕ) (b : Module.Basis (Fin n) K V) (w : Fin n → W),
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i

def InverseLinearStatement : Prop :=
  ∀ T : V →ₗ[K] W, Function.Bijective T →
    ∃ S : W →ₗ[K] V, (∀ w, T (S w) = w) ∧ ∀ v, S (T v) = v

def SimilarTraceStatement : Prop :=
  ∀ (n : ℕ) (A P : Matrix (Fin n) (Fin n) K), IsUnit P → (P⁻¹ * A * P).trace = A.trace

end

#check FibersStatement
```

```text
F4.Sol.FibersStatement.{u_1, u_2, u_3} (K : Type u_1) (V : Type u_2) (W : Type u_3) [Field K] [AddCommGroup V]
  [Module K V] [AddCommGroup W] [Module K W] : Prop
```

在（b）中，有限维性的假设作为蕴含语句的前提出现，因为类型为`Prop`的定义不能在`:=`之后接受实例参数。另一种方法是将其放在`variable`行中。
:::

::: solution exr:fla-read-statement
它试图形式化@cor:injective-iff-surjective的后半部分，即算子的情形。它缺少假设`[FiniteDimensional K V]`。在所有序列构成的空间`ℕ → K`上，右移算子`fun f n => if n = 0 then 0 else f (n - 1)`是线性的且单射的。它不是满射的，因为每个值在`n = 0`处都有入口`0`。A1在推论之后给出了这个例子。
:::

::: solution exr:fla-eval-matrix
```lean
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```

```text
![0, 2]
!![2, 1; 4, 3]
![12, 26]
```

第一个是$2$乘以第一列减去第二列。与交换两个坐标的矩阵相乘，会交换这两列。最后一个是$2 (1, 3) + 5 (2, 4)$。
:::

::: solution exr:fla-ker-member
```lean
example : ![2, 1, -1] ∈ LinearMap.ker (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> norm_num

example : ![1, 0] ∈ LinearMap.range (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) :=
  ⟨![1, 0, 0], by
    ext i
    fin_cases i <;> simp⟩
```

向量`![1, 0]`是第一列，因此`![1, 0, 0]`被映射到它。
:::

::: solution exr:fla-linear-map-rules
```lean
theorem LinMap.map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem LinMap.map_finsum (T : LinMap K V W) {ι : Type*} (s : Finset ι) (f : ι → V) :
    T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i) := by
  classical
  induction s using Finset.induction_on with
  | empty => simpa using T.map_zero
  | insert a s ha ih => rw [Finset.sum_insert ha, Finset.sum_insert ha, T.map_add, ih]

theorem LinMap.map_combination (T : LinMap K V W) {n : ℕ} (c : Fin n → K) (v : Fin n → V) :
    T (∑ i, c i • v i) = ∑ i, c i • T (v i) := by
  rw [T.map_finsum]
  simp only [T.map_smul]
```

对有限集的归纳分两种情况。对于空有限集，两边都是`T 0`和`0`。对于`insert a s`且`a ∉ s`的情况，两个和都拆出位于`a`的项，再由`map_add`和归纳假设完成其余部分。
:::

::: solution exr:fla-projection-kernel
```lean
def proj : LinMap K (K × K) (K × K) where
  toFun p := (p.1, 0)
  map_add p q := by simp
  map_smul c p := by simp

example : {p | proj (K := K) p = 0} = {p | p.1 = 0} := by
  ext p
  show (p.1, (0 : K)) = 0 ↔ p.1 = 0
  simp [Prod.ext_iff]

example : {w | ∃ p, proj (K := K) p = w} = {p | p.2 = 0} := by
  ext w
  constructor
  · rintro ⟨p, rfl⟩
    exact rfl
  · intro hw
    have hw' : w.2 = 0 := hw
    exact ⟨w, Prod.ext rfl hw'.symm⟩
```

参数`(K := K)`指定了字段，Lean无法仅凭集合自行推断该字段。
:::

::: solution exr:fla-rotation
```lean
def ofMatrix {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) : LinMap K (Fin n → K) (Fin m → K) where
  toFun x := A *ᵥ x
  map_add x y := Matrix.mulVec_add A x y
  map_smul c x := Matrix.mulVec_smul A c x

noncomputable def rot (θ : ℝ) : LinMap ℝ (Fin 2 → ℝ) (Fin 2 → ℝ) :=
  ofMatrix !![Real.cos θ, -Real.sin θ; Real.sin θ, Real.cos θ]

example (θ : ℝ) : rot θ ![1, 0] = ![Real.cos θ, Real.sin θ] := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix]

example (θ φ : ℝ) (x : Fin 2 → ℝ) : rot θ (rot φ x) = rot (θ + φ) x := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix, Real.cos_add, Real.sin_add] <;> ring
```

在用`simp`和加法公式之后，每个坐标都是关于$\cos\theta$、$\sin\theta$、$\cos\varphi$、$\sin\varphi$以及$\mathbf{x}$的坐标的多项式方程，而`ring`证明了这一点。
:::

::: solution exr:fla-zero-map
```lean
def zeroMap : LinMap K V W where
  toFun _ := 0
  map_add _ _ := by simp
  map_smul _ _ := by simp

example : {v | (zeroMap : LinMap K V W) v = 0} = Set.univ := by
  ext v
  simp only [Set.mem_univ, iff_true]
  exact rfl

example : {w | ∃ v, (zeroMap : LinMap K V W) v = w} = {0} := by
  ext w
  simp only [Set.mem_singleton_iff]
  constructor
  · rintro ⟨v, rfl⟩
    exact rfl
  · rintro rfl
    exact ⟨0, rfl⟩
```

@ex:kernel-image的第4部分说明了这两个事实。像为零子空间，所以秩为$0$；核是整个$V$，所以零度为$\dim V$。秩-零度定理变为$\dim V = \dim V + 0$。
:::

::: solution exr:fla-equiv-id
```lean
def LinMap.id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def LinMap.comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]

def LinMap.toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def LinMap.ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

example : (LinMap.id : LinMap K V V).toLinearMap = LinearMap.id := rfl

example (S : W →ₗ[K] U) (T : V →ₗ[K] W) :
    LinMap.ofLinearMap (S ∘ₗ T) = (LinMap.ofLinearMap S).comp (LinMap.ofLinearMap T) := rfl
```

两边都是由同一个函数（`fun v => v`或`fun v => S (T v)`）以及证明构成的结构。通过展开定义可知函数一致，通过证明无关性可知证明一致，核在检查定义相等时用到了这一点。
:::

::: solution exr:fla-dimension-bounds
```lean
theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

theorem le_of_injective [FiniteDimensional K V] [FiniteDimensional K W] (T : V →ₗ[K] W)
    (h : Function.Injective T) : finrank K V ≤ finrank K W := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  rw [LinearMap.ker_eq_bot.mpr h, finrank_bot] at h1
  omega

theorem le_of_surjective [FiniteDimensional K V] (T : V →ₗ[K] W)
    (h : Function.Surjective T) : finrank K W ≤ finrank K V := by
  have h1 := rank_nullity T
  rw [LinearMap.range_eq_top.mpr h, finrank_top] at h1
  omega
```

对于单射映射，核是`⊥`，维数为$0$，所以$\dim V = \dim \operatorname{im} T \le \dim W$。对于满射映射，像是`⊤`，维数为$\dim W$，所以$\dim V = \dim \ker T + \dim W$。后半部分不需要`W`是有限维的：它由方程推出。
:::

::: solution exr:fla-map-from-basis
```lean
theorem map_from_basis {n : ℕ} (b : Module.Basis (Fin n) K V) (w : Fin n → W) :
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i := by
  refine ⟨b.constr K w, fun i => b.constr_basis K w i, ?_⟩
  intro S hS
  apply b.ext
  intro i
  rw [hS, b.constr_basis]
```

`b.constr K w`是A1中的映射：它把$\sum c_i \mathbf{b}_i$映到$\sum c_i \mathbf{w}_i$。唯一性方面，`Module.Basis.ext`说明：如果两个线性映射在一组基上取值相同，则它们相等。
:::

::: solution exr:fla-matrix-rank-nullity
`#print Matrix.rank`表明，`A.rank`等于`finrank R ↥A.mulVecLin.range`，即列空间的维数。

```lean
theorem matrix_rank_nullity {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) :
    A.rank + finrank K (LinearMap.ker A.mulVecLin) = n := by
  rw [Matrix.rank, LinearMap.finrank_range_add_finrank_ker, Module.finrank_fin_fun]
```

这就是A1第2章中方程组$A\mathbf{x} = \mathbf{0}$有$n$个未知数时的计数。秩加上自由变量的个数等于$n$，自由变量构成零空间的一组基。
:::

::: solution exr:fla-nonzero-kernel
```lean
theorem exists_ne_zero_of_lt [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (h : finrank K W < finrank K V) : ∃ v, v ≠ 0 ∧ T v = 0 := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  have h3 : LinearMap.ker T ≠ ⊥ := by
    intro hk
    rw [hk, finrank_bot] at h1
    omega
  obtain ⟨v, hv, hne⟩ := Submodule.exists_mem_ne_zero_of_ne_bot h3
  exact ⟨v, hne, hv⟩
```

设矩阵有$m$行、$n > m$列，取`T = A.mulVecLin`为从`Kⁿ`到`Kᵐ`的映射。那么方程组$A\mathbf{x} = \mathbf{0}$有解$\mathbf{x} \neq \mathbf{0}$。
:::

::: solution exr:fla-inverse-linear
```lean
noncomputable def LinMap.inverse (T : LinMap K V W) (h : Function.Bijective T) :
    LinMap K W V where
  toFun := Function.surjInv h.2
  map_add u w := by
    apply h.1
    rw [T.map_add]
    simp only [Function.surjInv_eq h.2]
  map_smul c w := by
    apply h.1
    rw [T.map_smul]
    simp only [Function.surjInv_eq h.2]
```

`Function.surjInv h.2`利用选择公理，为每个`w`选取一个向量，使`T`把它映到`w`，因此该定义是`noncomputable`。要证明`V`的向量方程，`apply h.1`要求`T`后方程仍成立。此时两边都变为`u + w`，由`map_add`和所选向量的性质`Function.surjInv_eq`可得。这就是A1中的证明。
:::

::: solution exr:fla-change-of-basis
```lean
theorem change_of_basis {n : ℕ} (b b' : Module.Basis (Fin n) K V) (T : V →ₗ[K] V) :
    LinearMap.toMatrix b' b' T =
      (b.toMatrix b')⁻¹ * LinearMap.toMatrix b b T * b.toMatrix b' := by
  have hinv : (b.toMatrix b')⁻¹ = b'.toMatrix b :=
    Matrix.inv_eq_left_inv (b'.toMatrix_mul_toMatrix_flip b)
  rw [hinv, basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix]
```

矩阵`b.toMatrix b'`的第`j`列是`b' j`在基`b`下的坐标，它就是A1中的矩阵$P$。它的逆矩阵是反方向的矩阵`b'.toMatrix b`，因为二者之积由`Module.Basis.toMatrix_mul_toMatrix_flip`可知是单位阵。引理`basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix`是两空间之间映射的基变换引理，我们这一情形是四个基都在`V`中的特例。用`rw?`或Loogle搜索`LinearMap.toMatrix, Module.Basis.toMatrix`可以找到它。
:::

::: solution exr:fla-section-six
在A1中，同构是双射的线性映射。在Lean中，我们把它写成一个谓词，逆映射来自`LinearEquiv.ofBijective`，它把映射与逆映射打包在一起。

```lean
def IsIsomorphism (T : V →ₗ[K] W) : Prop := Function.Bijective T

noncomputable def inverseOf (T : V →ₗ[K] W) (h : IsIsomorphism T) : W →ₗ[K] V :=
  (LinearEquiv.ofBijective T h).symm.toLinearMap

example (T : V →ₗ[K] W) (h : IsIsomorphism T) (w : W) : T (inverseOf T h w) = w :=
  (LinearEquiv.ofBijective T h).apply_symm_apply w

theorem isomorphic_iff_finrank [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W :=
  FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq

theorem invertible_matrix {n : ℕ} (A : Matrix (Fin n) (Fin n) K) :
    (Function.Injective A.mulVecLin ↔ Function.Surjective A.mulVecLin) ∧
      (Function.Injective A.mulVec ↔ IsUnit A) ∧ (IsUnit A ↔ IsUnit A.det) :=
  ⟨LinearMap.injective_iff_surjective_of_finrank_eq_finrank rfl,
    Matrix.mulVec_injective_iff_isUnit, Matrix.isUnit_iff_isUnit_det A⟩

end F4.Sol
```

第9.7节通过手工方式证明了@thm:isomorphic-iff-dimension。Mathlib将其表述为`FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq`，适用于具有强秩条件的环上的有限秩自由模。关于单射与满射映射的部分，@thm:invertible-matrix在除环上被证明为`LinearMap.injective_iff_surjective_of_finrank_eq_finrank`，其证明`rfl`表明两边的维数相等，因为两者都是`finrank K (Fin n → K)`。Mathlib将矩阵的可逆性表述为`IsUnit A`。该定理A1的其他陈述来自`Matrix.mulVec_injective_iff_isUnit`和`Matrix.isUnit_iff_isUnit_det`，而行列式仅出现在A1第7章。Mathlib将这些事实推广到交换环，不仅限于域，并且将索引类型替换为任意有限类型`Fin n`。
:::
