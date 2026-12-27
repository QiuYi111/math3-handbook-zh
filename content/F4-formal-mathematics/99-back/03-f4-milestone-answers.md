---
title: 里程碑自测题答案
---

这些是@sec:f4-milestone-check的答案。Lean 答案已按本书指定的版本核对。每个答案后的方括号中注明需要重读的章节。Lean 接受的另一个证明也是正确的。

## 语言

1. 信息视图显示了上下文`x : ℕ`和`hx : x > 0`，然后是转向符号和目标：`⊢ x ≠ 0`。策略`intro`在证明项中写入了一个`fun`，每个名称对应一个`fun`。（@sec:ide-infoview和@sec:tac-basic。）
2. `ℕ`上的加法通过第二个参数的递归定义，因此`n + 0`化简为`n`，两边在定义上相等。项`0 + n`无法化简，因为`n`是变量，递归无法对其执行步骤。因此`0 + n = n`需要通过归纳法证明，即`Nat.zero_add`。（@sec:typ-recursion和@sec:typ-defeq。）
3. 类型`¬p`是`p → False`。`p → ¬¬p`的项证明是`fun hp hnp => hnp hp`：它接受证明`hp : p`和证明`hnp : p → False`，并把`hnp`应用于`hp`，得到一个类型为`False`的项。（@sec:typ-propositions和@sec:tac-terms。）
4. 这里给出两组证明。

    ```lean
    example : ∀ (p q : Prop), p ∧ q → q ∧ p := by
      intro p q h
      obtain ⟨hp, hq⟩ := h
      exact ⟨hq, hp⟩

    example : ∀ (p q : Prop), p ∧ q → q ∧ p :=
      fun _ _ ⟨hp, hq⟩ => ⟨hq, hp⟩
    ```

    这个项就是那些策略构造出的证明项，只是手写出来的。（@sec:tac-basic、@sec:tac-terms和@sec:tac-translate。）
5. 捆绑的线性映射是结构的一个值，该结构包含函数和两条性质的证明。Mathlib 捆绑它经常复合的映射。因此，`f.comp g`和`f + g`又是捆绑的映射，证明在库中只写一次；一个引理只需一个参数，而未捆绑的形式需要两个。参数`[Module K V]`要求 Lean 通过实例搜索找到类`Module K V`的一个实例。（@sec:cls-subtypes、@sec:cls-classes和@sec:cls-search。）

## 数学库

6. 名称为 `le_of_lt` 和 `add_comm`：结论先行，然后是 `_of_` 和假设。术语 `h.le` 指代 `LT.lt.le h`。`h` 类型的头部是 `LT.lt`，因此点记法会在命名空间 `LT.lt` 中查找 `le`，而 Mathlib 会将其放在 `le_of_lt` 处并命名为 `LT.lt.le`。（@sec:mlib-naming 和 @sec:mlib-namespaces。）
7. 查询`⊢ ?f '' (?s ∪ ?t) = ?f '' ?s ∪ ?f '' ?t`要求得出这一结论，所有地方均使用相同的映射和相同的集合。其答案之一是`Set.image_union`。请在你的项目中用`#check`核对名称。（@sec:srch-pattern和@sec:srch-guess。）
8. 这些策略证明并关闭了全部五个目标。（@sec:auto-numbers、@sec:auto-algebra和@sec:auto-inequalities。）
    1. `ring`，因为在交换环中，等式两边具有相同的正规形。
    2. `omega`，它能处理`ℕ`上的减法。
    3. `linarith`.
    4. `norm_num`.
    5. `positivity`.
9. 否定目标是$x + y \ge 5$。加上$1$乘以$2 - x \ge 0$、$1$乘以$3 - y > 0$和$1$乘以$x + y - 5 \ge 0$。它们的和是$0 > 0$，矛盾。因此系数分别是$1$、$1$和$1$。（@sec:auto-inequalities。）
10. 预像由`f x`的成员关系定义，因此等式两边都是由两个相同的证明组成的数对。

    ```lean
    example {α β : Type*} (f : α → β) (s t : Set β) :
        f ⁻¹' (s ∩ t) = f ⁻¹' s ∩ f ⁻¹' t := by
      ext x
      constructor
      · intro h
        exact ⟨h.1, h.2⟩
      · rintro ⟨hs, ht⟩
        exact ⟨hs, ht⟩
    ```

    （@sec:sfq-sets和@sec:sfq-images。）
11. Lean 要求证明该函数在两个相关元素上取相同的值。没有这个证明，函数在类上的值就会取决于我们从类中选取的元素，函数就不是良定义的。`Quotient.sound`来自`Quot.sound`，这是 Lean 的三条公理之一。（@sec:sfq-quotients和@sec:tac-kernel。）

## 一章的形式化

12. 取`V`为无限维的乘积`K × (ℕ → K)`，取`T`为到第二个因子的投影。在 Mathlib 中，对无限维空间，`Module.finrank`是$0$。核`K × {0}`的`finrank`是$1$，像`ℕ → K`的`finrank`是$0$，而`V`的`finrank`是$0$，因此该命题说的是$0 = 1 + 0$。检查器接受每一个证明为`sorry`的命题，无论真假。只有将命题与 A1 对照的读者才能发现错误。（@sec:fla-plan和@sec:fla-dimension。）
13. Mathlib 的定理给出`finrank (range T) + finrank (ker T) = 3`。像是`Fin 2 → ℝ`的子空间，因此`Submodule.finrank_le`把它的`finrank`限制在 2 以内。然后用`omega`就能完成证明。

    ```lean
    example (T : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ)) :
        1 ≤ Module.finrank ℝ (LinearMap.ker T) := by
      have h := LinearMap.finrank_range_add_finrank_ker T
      have h2 := Submodule.finrank_le (LinearMap.range T)
      simp only [Module.finrank_fin_fun] at h h2
      omega
    ```

    所以核不为零，因此没有从$\mathbb{R}^3$到$\mathbb{R}^2$的单射线性映射。（@sec:fla-rank-nullity和@sec:fla-corollaries。）

## 大型项目

14. 一种拓扑顺序是 A、B、C、D、E。节点 C 已就绪，因为它只用到 A，而 A 已被证明。节点 D 和 E 未就绪，因为 D 用到 C，E 用到 D。所以只有一个节点就绪，现在只有一个人能工作。C 被证明后，D 就就绪了。（@sec:blue-blueprint）
15. 该属性将声明与手册的标签`thm:fla-rank-nullity`关联起来，并检查标签是否具有形式`kind:slug`。`bookexport`会写入一个条目，包含标签、名称、文件、行号、命题、公理、类型和状态。`checkaxioms`只接受`propext`、`Classical.choice`和`Quot.sound`。证明中使用`sorry`会添加`sorryAx`，而通过`native_decide`给出的证明会添加一条信任编译器的公理。它们中的任何一个都会使`checkaxioms`拒收该定理。（@sec:m3l-attribute和@sec:m3l-checks。）
