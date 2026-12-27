---
title: 秩-零度定理
---

本节对 A1 第 6 章的核心定理给出两次证明。第一种证明逐步沿用 A1 的证明。第二种证明使用 A2 第 2 章的商空间，只有五行。最后我们把两种证明与 Mathlib 的定理作比较。

::: theorem thm:fla-rank-nullity (秩-零度，形式化) {lean="none: the theorem rank_nullity of this chapter, below"}
对于有限维向量空间 `V` 和每个 `T : V →ₗ[K] W`，有 `finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T)`。这是对 @thm:rank-nullity-maps 的形式化。
:::

## A1 的证明，逐步说明

A1 的证明分三部分。它用新向量 $\mathbf{v}_1, \dots, \mathbf{v}_r$ 把核的基 $\mathbf{k}_1, \dots, \mathbf{k}_q$ 延拓为 $V$ 的基。它证明 $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ 张成像空间。它证明这些向量线性无关。于是它们是像空间的一个基，因此 $\dim \operatorname{im} T = r$ 且 $\dim V = q + r$。

第9.5节将新向量替换为它们张成的子空间$C$。A1的三个部分则变为关于$C$的陈述，且不再涉及下标。

- 延拓：$C$ 是核的补空间，且 $\dim \ker T + \dim C = \dim V$。
- 像张成像空间：$T$ 将 $C$ 映满 $T$ 的像。
- 像线性无关：$T$ 在 $C$ 上是单射。

最后两部分说明：限制在 $C$ 上的 $T$ 是从 $C$ 到像的双射。因此 $C$ 与像的维数相同，定理得证。@fig:fla-images-basis 展示了第 9.3 节的映射 `T3` 的情形。下面是在 Lean 中的证明，每一步对应一个 `have`。

::: figure fig:fla-images-basis {fig=f4-fla-images-basis width=1.0}
映射 `T3` 限制在补空间 $C$ 上。左图：$\mathbb{R}^3$，其中有核（一个平面）和过 $\mathbf{v}_1 = (1, 0, 0)$ 的直线 $C$。右图：$\mathbb{R}^2$，其中有像，即过 $T\mathbf{v}_1 = (1, 2)$ 的直线。该平面映到 $\mathbf{0}$。直线 $C$ 映满像，且 $C$ 中没有两个点映到同一点。因此 $\dim C = \dim \operatorname{im} T = 1$，且 $3 = 2 + 1$。
:::

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  -- extend a basis of the kernel: the new vectors span a complement `C`
  obtain ⟨C, hC⟩ := Submodule.exists_isCompl (LinearMap.ker T)
  have hdim : finrank K (LinearMap.ker T) + finrank K C = finrank K V :=
    Submodule.finrank_add_eq_of_isCompl hC
  -- the images of the new vectors span the image
  have hspan : C.map T = LinearMap.range T := by
    apply le_antisymm
    · exact LinearMap.map_le_range
    · rintro w ⟨v, rfl⟩
      have hv : v ∈ LinearMap.ker T ⊔ C := by
        rw [hC.sup_eq_top]
        exact Submodule.mem_top
      obtain ⟨k, hk, c, hc, rfl⟩ := Submodule.mem_sup.mp hv
      refine ⟨c, hc, ?_⟩
      rw [map_add, LinearMap.mem_ker.mp hk, zero_add]
  -- the images of the new vectors are independent
  have hinj : Function.Injective (T.domRestrict C) := by
    rw [← LinearMap.ker_eq_bot, LinearMap.ker_eq_bot']
    intro c hc
    have h2 : (c : V) ∈ LinearMap.ker T ⊓ C := ⟨hc, c.2⟩
    rw [hC.inf_eq_bot] at h2
    exact Subtype.ext ((Submodule.mem_bot K).mp h2)
  -- so `C` and the image have the same dimension
  have hCdim : finrank K C = finrank K (LinearMap.range T) := by
    rw [← hspan, ← LinearMap.range_domRestrict]
    exact (LinearMap.finrank_range_of_inj hinj).symm
  omega
```

我们按步骤反向代入 A1。

*延拓。* `Submodule.exists_isCompl` 给出 `C` 和证明 `hC : IsCompl (LinearMap.ker T) C`。第 9.5 节的引理把 `hC` 变成计数 `hdim`。

*像张成像空间。* 目标 `C.map T = LinearMap.range T` 断言：在 `T` 下 `C` 的像等于 `T` 的像。一个包含关系是引理 `LinearMap.map_le_range`。对于另一个包含关系，取一个值 `T v`。由于核与 `C` 一起张成 `V`，引理 `Submodule.mem_sup` 把 `v` 写成 `k + c`，其中 `k` 在核中，`c` 在 `C` 中。于是 `T v = T k + T c = T c`。这就是 A1 的计算，其中 $T\mathbf{v} = \sum a_i T\mathbf{k}_i + \sum b_j T\mathbf{v}_j = \sum b_j T\mathbf{v}_j$。

*像线性无关。* 映射 `T.domRestrict C` 是 `T` 的定义域缩小到 `C` 上。第 9.3 节证明了：核为零时映射是单射；而 `LinearMap.ker_eq_bot'` 用元素表述了核的条件。于是取 `C` 中的 `c`，满足 `T c = 0`。那么 `c` 既在核中又在 `C` 中，而由 `hC` 知二者的交是 `⊥`，所以 `c = 0`。这就是 A1 的论证：核中的组合 $\sum b_j \mathbf{v}_j$ 也是 $\mathbf{k}_i$ 的组合，由线性无关可知所有 $b_j = 0$。

*计数。* 单射映射保持定义域的维数，这由 `LinearMap.finrank_range_of_inj` 得出。`T.domRestrict C` 的值域由 `LinearMap.range_domRestrict` 等于 `C.map T`，而由 `hspan`，这正是 `T` 的像。最后，`omega` 结合两个自然数等式 `hdim` 和 `hCdim`。

@fig:fla-proof-outline 用树形展示了证明的结构。证明约有二十行，与 A1 中的证明长度相当。A1 的每一行在 Lean 中变成一到两步，只做了一处视角的转换：用子空间代替向量列表。

::: figure fig:fla-proof-outline {fig=f4-fla-proof-outline width=1.0}
`rank_nullity` 的证明，以树形表示。根节点是目标。其最后一步 `omega` 使用两个计数 `hdim` 和 `hCdim`。计数 `hCdim` 依靠 `hspan`（像张成像空间）和 `hinj`（像线性无关）。每个节点标出该步骤所用的 Mathlib 引理。颜色对应 A1 证明的三个部分。
:::

该证明用到了核的三条公理，如第 3.7 节所述。公理 `Classical.choice` 来自补空间：Mathlib 通过选取一组基来构造它。

```lean
#print axioms rank_nullity
```

```text
'F4.rank_nullity' depends on axioms: [propext, Classical.choice, Quot.sound]
```

## 用商空间的证明

A2 第 2 章构造了空间关于子空间的商空间 $V/U$，并证明了两个事实。第一个是 @thm:quo-dimension，即维数公式 $\dim V/U + \dim U = \dim V$。第二个是 @thm:quo-first-isomorphism，即第一同构定理：$V/\ker T$ 同构于 $T$ 的像。有了这两个事实，秩-零度定理就只是一小段计算，@fig:fla-quotient-proof 展示了它的思路。

::: figure fig:fla-quotient-proof {fig=f4-fla-quotient-proof width=1.0}
用商空间的证明。左图：$V$，被切成陪集 $\mathbf{v} + \ker T$，即平行于核的平面。中图：商空间 $V \mathbin{/} \ker T$，每个陪集对应一个点。右图：$T$ 的像。商映射把每个平面映到一个点，`LinearMap.quotKerEquivRange T` 则把商空间的点一一映到像上。
:::

```lean
theorem rank_nullity' [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

end F4
```

假设 `h1` 是关于子空间 `LinearMap.ker T` 的维数公式，`h2` 说明同构的空间维数相同。Mathlib 把商空间写作 `V ⧸ LinearMap.ker T`，用的是第 8.6 节的商类型。策略 `omega` 把两个等式和目标看成三个未知自然数构成的线性方程组，并求解。

简短的证明并不是免费的。它把工作转移到了 A2 的两个定理中，而 A2 和 A1 一样，靠基的延拓来证明维数公式。证明的长短取决于它所依赖的库。形式化会结合库来选择证明；当库有基而没有商空间时，A1 的证明就是合适的。

## 数学库的定理

Mathlib 中这条定理的名字是 `LinearMap.finrank_range_add_finrank_ker`。

```lean
#check @LinearMap.finrank_range_add_finrank_ker
```

```text
@LinearMap.finrank_range_add_finrank_ker : ∀ {K : Type u_4} {V : Type u_5} [inst : Ring K] [HasRankNullity.{u_5, u_4} K]
  [StrongRankCondition K] [inst_3 : AddCommGroup V] [inst_4 : Module K V] {V₂ : Type u_6} [inst_5 : AddCommGroup V₂]
  [inst_6 : Module K V₂] [Module.Finite K V] (f : V →ₗ[K] V₂), finrank K ↥f.range + finrank K ↥f.ker = finrank K V
```

有三处明显差别。和的次序相反，秩在前；等式的方向也相反。对标量的假设更弱：只要求环具有 `HasRankNullity` 和 `StrongRankCondition` 两个类，而每个域以及某些其他环都满足这些条件。有限维用的是类 `Module.Finite`，对域来说它等同于 `FiniteDimensional`。因此，用 `omega` 或 `add_comm` 就能把 Mathlib 的定理变成我们的定理，而 Mathlib 的定理涵盖更多情形。当书中的陈述在 Mathlib 中有更一般的形式时，第 11 章那样与 Mathlib 建立对应关系的做法，就指向这个一般形式。

::: check chk:fla-rank-nullity
1. 在第一个证明中，`have`对应于A1的断言，即向量$T\mathbf{v}_j$张成像空间吗？
2. 为什么`rintro w ⟨v, rfl⟩`能用于目标`LinearMap.range T ≤ C.map T`？
3. 在第一种证明中，`omega` 对 `finrank K C` 知道什么？为什么这就足够了？
:::
