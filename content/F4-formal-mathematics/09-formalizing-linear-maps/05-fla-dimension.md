---
title: 维度
---

秩-零度定理计算维数。A1 在第五章中构建维数：线性无关列表、基、交换引理，以及所有空间的基长度都相同的定理。本节说明为什么该章从 Mathlib 取用这些内容，列出它用到的名称，并定义映射的秩与零度。

## 为什么要取用

形式化 A1 第五章本身就是一个项目。它的核心证明，即两个基长度相同，需要交换引理、向量的有限列表及其组合，以及对长度作归纳。每一项都要几页 Lean 代码。第六章的形式化就得等待这些全部完成，而它们都与线性映射无关。Mathlib 有整套理论，适用于任意维数的向量空间，也适用于非域环。所以我们直接使用它，把注意力留在第六章。这又是第9.1节的规则：用得上就取用。

代价是我们必须学会这些名称。其中有四个名称支撑本章。

- `Module.Basis ι K V`是以类型`ι`为索引的`V`的基的类型。基`b`是从`ι`到`V`的函数，所以`b i`是一个向量。它的字段`repr`给出向量在基下的坐标。
- `FiniteDimensional K V`是一个类，它表示`V`有有限生成集。
- 若`V`是有限维的，则`Module.finrank K V : ℕ`是`V`的维数；否则为`0`。@pit:fla-missing-hypothesis指出了这种垃圾值的危险。
- `Submodule K V`是子空间的类型，如第9.3节所述。子空间`S`变为类型`↥S`，如第8.5节所述，而`Module.finrank K S`是它的维数。

下面是两个实际应用的例子。`Pi.basisFun K (Fin n)`是`Kⁿ`的标准基，`Module.finrank_fin_fun`说明`Kⁿ`的维数是`n`。

```lean
open Module

example : finrank ℝ (Fin 3 → ℝ) = 3 := Module.finrank_fin_fun ℝ

example : Pi.basisFun ℝ (Fin 3) 1 = ![0, 1, 0] := by
  ext i
  fin_cases i <;> simp
```

有基的向量空间，其维数就是基向量的个数。在 Mathlib 中，这就是引理`Module.finrank_eq_card_basis`，它形式化了 A1 中的@def:dimension，同时包含使该定义合理的定理。

## 秩与零度

有了`finrank`，A1 中的两个数@def:rank-of-map和@def:nullity各自只需一行。两者都是`noncomputable`，因为 Mathlib 通过基数定义`finrank`，而基数不进行计算。

```lean
open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

noncomputable def rankOf (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.range T)

noncomputable def nullity (T : V →ₗ[K] W) : ℕ := finrank K (LinearMap.ker T)

end F4
```

对于第9.3节中的映射`T3`，零度是$2$，秩是$1$。

## 基的扩展

A1 中秩-零度定理的证明从核的一个基 $\mathbf{k}_1, \dots, \mathbf{k}_q$ 开始，并用 @thm:basis-exists 将其延拓为 $V$ 的一个基 $\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$。Mathlib 把这一延拓写作 `Module.Basis.extend`，并写作 `Module.Basis.sumExtend`，用于以函数形式给出的列表。@fig:fla-basis-extension 展示了 `T3` 的情形：核是一个平面，基为 $\mathbf{k}_1 = (1, -1, 0)$ 和 $\mathbf{k}_2 = (0, 0, 1)$，再添加一个新向量 $\mathbf{v}_1 = (1, 0, 0)$，就构成 $\mathbb{R}^3$ 的一个基。

::: figure fig:fla-basis-extension {fig=f4-fla-basis-extension width=0.8}
这是兰兰对第 9.3 节中映射 `T3` 的基的延拓。核是平面 $x + y = 0$，基为 $\mathbf{k}_1 = (1, -1, 0)$ 和 $\mathbf{k}_2 = (0, 0, 1)$。新向量 $\mathbf{v}_1 = (1, 0, 0)$ 不在该平面上，这三个向量构成 $\mathbb{R}^3$ 的一个基。由 $\mathbf{v}_1$ 张成的直线 $C$ 与该平面只在 $\mathbf{0}$ 处相交，该平面和这条直线一起张成 $\mathbb{R}^3$。
:::

新的向量张成一个子空间 $C$，即图中的直线。它有两个性质：$C$ 只在 $\mathbf{0}$ 处与核相交，且核与 $C$ 一起张成 $V$。这样的子空间是核的一个补空间。在 Lean 中，通常使用子空间 $C$ 比使用向量 $\mathbf{v}_j$ 更方便，因为子空间不带下标。Mathlib 对补空间的存在性表述如下。

```lean
#check @Submodule.exists_isCompl
```

```text
@Submodule.exists_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] (p : Submodule K V), ∃ q, IsCompl p q
```

命题 `IsCompl p q` 来自格理论。它说的是 `p ⊓ q = ⊥` 和 `p ⊔ q = ⊤`：两个子空间的交是零子空间，它们的并是整个空间。这正是 $C$ 的两个性质。Mathlib 证明 `Submodule.exists_isCompl` 时，用的是 `p` 到 `V` 的包含映射的左逆，而构造这个左逆靠的是基的延拓。因此，A1 的证明和下一节的证明依赖同一个事实。子空间与其补空间的维数之和为：

```lean
#check @Submodule.finrank_add_eq_of_isCompl
```

```text
@Submodule.finrank_add_eq_of_isCompl : ∀ {K : Type u_4} {V : Type u_5} [inst : DivisionRing K] [inst_1 : AddCommGroup V]
  [inst_2 : Module K V] [FiniteDimensional K V] {U W : Submodule K V},
  IsCompl U W → finrank K ↥U + finrank K ↥W = finrank K V
```

这是 A1 的证明中的计数 $\dim V = q + r$：空间 $V$ 的基由核的 $q$ 个向量和 $C$ 的 $r$ 个向量组成。

这两个引理都要求一个 `DivisionRing`，而不是一个 `Field`。除环是不满足法则 $ab = ba$ 的域。Mathlib 用证明所需的最弱假设来表述每个引理，而域是除环，因此这些引理适用于我们的 `K`。第 4 章解释了实例搜索如何从域中找到除环。

::: check chk:fla-dimension
1. `Module.finrank ℝ (ℕ → ℝ)` 是什么？为什么？
2. 给出 `T3` 的核的一个补空间，要求它不同于过 $(1, 0, 0)$ 的直线。
3. 为什么关于 `DivisionRing` 的引理也能用于 `Field`？
:::
