---
title: 练习
---

所有练习都使用本书指定版本的 Lean 和 Mathlib。如果某道练习用到`LinMap`，请把它在第9.2节中的定义复制到你的文件里。

::: exercise exr:fla-state-five {level=1 lean=true}
写出五个类型为`Prop`的定义，作为形式化陈述，不写证明，并用`#check`逐一检查。(a) @prop:fibers：若$T\mathbf{v}_0 = \mathbf{w}$，则$T\mathbf{v} = \mathbf{w}$当且仅当$\mathbf{v} - \mathbf{v}_0$属于核。(b) @cor:dimension-bounds的前一半。(c) 以`Fin n`为索引的一组基对应的@prop:map-from-basis。(d) @prop:inverse-linear。(e) 只涉及迹的@prop:similar-trace。使用`def Name : Prop := ...`，并显式写出变量`K`、`V`和`W`。
:::

::: exercise exr:fla-read-statement {level=1 lean=true}
下面的 Lean 代码试图形式化 A1 中的哪条陈述？这条陈述是错误的。缺少哪个假设？给出一个映射，说明没有这个假设时它是错误的。

```text
theorem claim (T : V →ₗ[K] V) (h : Function.Injective T) : Function.Surjective T
```
:::

::: exercise exr:fla-eval-matrix {level=1 lean=true}
猜猜每行会打印什么。然后在它上面加上`open Matrix`运行，再作比较。

```text
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```
:::

::: exercise exr:fla-ker-member {level=1 lean=true}
设`M : (Fin 3 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)`为`Matrix.mulVecLin !![1, -1, 1; 0, 1, 1]`。按第9.3节的做法，证明`![2, 1, -1] ∈ LinearMap.ker M`和`![1, 0] ∈ LinearMap.range M`。
:::

::: exercise exr:fla-linear-map-rules {level=2 lean=true}
对`LinMap`，证明@prop:linear-map-rules中关于线性组合的法则。先对有限集`s`证明`T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i)`，用`Finset.induction_on`对`s`作归纳，只用到`map_add`和`map_zero`。然后对`c : Fin n → K`和`v : Fin n → V`证明`T (∑ i, c i • v i) = ∑ i, c i • T (v i)`。
:::

::: exercise exr:fla-projection-kernel {level=2 lean=true}
定义投影 `proj : LinMap K (K × K) (K × K)` 与 `proj (x, y) = (x, 0)`。证明其核（按 `{v | proj v = 0}` 的意义）为 `{p | p.1 = 0}`，其像为 `{p | p.2 = 0}`。
:::

::: exercise exr:fla-rotation {level=2 lean=true}
对矩阵`A`，定义`ofMatrix A : LinMap K (Fin n → K) (Fin m → K)`，其值取`A *ᵥ x`。然后定义平面的旋转`rot θ`，所用的矩阵以$(\cos\theta, -\sin\theta)$和$(\sin\theta, \cos\theta)$为行。证明`rot θ`把`![1, 0]`送到`![Real.cos θ, Real.sin θ]`，并且`rot θ (rot φ x) = rot (θ + φ) x`。
:::

::: exercise exr:fla-zero-map {level=2 lean=true}
把零映射定义为`LinMap K V W`。证明它的核是`Set.univ`，像为`{0}`。A1 的哪个例子包含了这两个事实？它们在秩-零度定理中给出了什么？
:::

::: exercise exr:fla-equiv-id {level=2 lean=true}
证明第9.2节中的`toLinearMap`把`LinMap.id`送到`LinearMap.id`，并且`ofLinearMap`把`S ∘ₗ T`送到`(ofLinearMap S).comp (ofLinearMap T)`。说明为什么`rfl`能同时证明这两点。
:::

::: exercise exr:fla-dimension-bounds {level=3 lean=true}
只用第9.6节的秩-零度定理，不用 Mathlib 中关于单射和满射映射的引理，证明@cor:dimension-bounds的两个方面：若`T`是单射，则`finrank K V ≤ finrank K W`；若`T`是满射，则`finrank K W ≤ finrank K V`。
:::

::: exercise exr:fla-map-from-basis {level=3 lean=true}
证明@prop:map-from-basis：给定基`b : Module.Basis (Fin n) K V`和向量组`w : Fin n → W`，对每个`i`，恰好存在一个`T : V →ₗ[K] W`使得`T (b i) = w i`。使用`Module.Basis.constr`、`Module.Basis.constr_basis`和`Module.Basis.ext`。
:::

::: exercise exr:fla-matrix-rank-nullity {level=3 lean=true}
对矩阵`A : Matrix (Fin m) (Fin n) K`，证明`A.rank + finrank K (LinearMap.ker A.mulVecLin) = n`。先用`#print`查看`Matrix.rank`的定义。这是 A1 第2章的哪个定理？
:::

::: exercise exr:fla-nonzero-kernel {level=3 lean=true}
证明：若`finrank K W < finrank K V`，则每个`T : V →ₗ[K] W`都把某个向量`v ≠ 0`送到`0`。使用秩-零度定理和`Submodule.exists_mem_ne_zero_of_ne_bot`。这对未知数多于方程的齐次方程组说明了什么？
:::

::: exercise exr:fla-inverse-linear {level=3 lean=true}
对`LinMap`，证明@prop:inverse-linear：给定`T : LinMap K V W`和`h : Function.Bijective T`，用`toFun := Function.surjInv h.2`构造`inverse T h : LinMap K W V`。应用单射性`h.1`来证明这两条法则。
:::

::: exercise exr:fla-change-of-basis {level=4 source=axler2024 lean=true}
形式化@thm:change-of-basis。设`V`有两组基`b`和`b'`，都以`Fin n`为索引，并设给定算子`T : V →ₗ[K] V`。设`A`为`T`在`b`下的矩阵，并设`P = b.toMatrix b'`。证明`T`在`b'`下的矩阵是`P⁻¹ A P`。用`LinearMap.toMatrix`表示`T`的矩阵。用第6章中的办法搜索所需的引理。
:::

::: exercise exr:fla-section-six {level=4 source=mathlib2020 lean=true}
完整地形式化 A1 第 6.6 节：@def:isomorphism、@prop:inverse-linear、@thm:isomorphic-iff-dimension，以及 A1 中用@cor:injective-iff-surjective证明的@thm:invertible-matrix的那部分。然后找出每个陈述在 Mathlib 中的形式，并与你的比较：名称、假设和一般性。
:::
