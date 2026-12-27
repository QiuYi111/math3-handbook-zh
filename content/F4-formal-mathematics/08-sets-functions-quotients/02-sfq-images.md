---
title: 像与原像
---

F1 第5.2节定义了函数下集合的像 $f(S)$ 和原像 $f^{-1}(T)$，并证明了它们的性质。本节给出这些内容在Lean中的写法，再次证明这些性质，并展示大多数定理所需的同一种证明模式。

## 两个定义

对于`f : α → β`、`s : Set α`和`t : Set β`，Mathlib用`f '' s`表示像，用`f ⁻¹' t`表示原像。记号`''`和`⁻¹'`使它们与函数值`f x`以及反函数区分开。以下是本节所依据版本中的定义：

```lean
#print Set.image
#print Set.preimage
```

```text
def Set.image.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set α → Set β :=
fun {α} {β} f s => {x | ∃ a ∈ s, f a = x}
@[implicit_reducible] def Set.preimage.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set β → Set α :=
fun {α} {β} f s => {x | f x ∈ s}
```

它们是 F1 中的@def:fun-image和@def:preimage。`s`的像是所有满足`f a = x`的`x`组成的集合，其中`a ∈ s`。`t`的原像是所有满足`f x ∈ t`的`x`组成的集合。@fig:sfq-image-preimage展示了两个小集合之间映射的像和原像。

::: figure fig:sfq-image-preimage {fig=f4-sfq-image-preimage width=1.0}
同一映射`f`下的像和原像。左图：集合`s = {1, 3}`及其像`f '' s = {a, b}`。右图：集合`t = {a, d}`及其原像`f ⁻¹' t = {1, 2}`。没有元素映射到`d`，所以原像的像是`{a}`，比`t`小。
:::

`f`的值域是`Set.range f`，即它的所有值组成的集合。它是整个类型上的像：`Set.image_univ`说明`f '' Set.univ = Set.range f`。

## 一种证明模式

要证明`y ∈ f '' s`，取`s`中的一个元素，并给出相应的等式。使用`hy : y ∈ f '' s`时，把它拆成一个元素`x`、一个关于`hx : x ∈ s`的证明，以及一个关于`f x = y`的证明。在`rintro`中，模式`rfl`做得更多：它把`y`处处替换为`f x`。以下是 F1 中@prop:fun-image-preimage的第一个包含关系：

```lean
example (α β : Type) (f : α → β) (t : Set β) : f '' (f ⁻¹' t) ⊆ t := by
  rintro y ⟨x, hx, rfl⟩
  exact hx
```

执行`rintro`之后，目标是`f x ∈ t`，而`hx : x ∈ f ⁻¹' t`根据原像的定义就是同一陈述。第二个包含关系构造一个元素属于像的证明：

```lean
example (α β : Type) (f : α → β) (s : Set α) : s ⊆ f ⁻¹' (f '' s) := by
  intro x hx
  exact ⟨x, hx, rfl⟩
```

目标`x ∈ f ⁻¹' (f '' s)`意味着`f x ∈ f '' s`，而三元组`⟨x, hx, rfl⟩`给出了元素`x`、它在`s`中的证明，以及`f x = f x`的证明。

## 定律

::: theorem thm:sfq-image-preimage (像与原像的法则)
设`f : α → β`，设`s s₁ s₂ : Set α`，设`t t₁ t₂ : Set β`。则：

1. `f '' (f ⁻¹' t) ⊆ t` 和 `s ⊆ f ⁻¹' (f '' s)`；
2. `f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂` 和 `f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂`；
3. `f ⁻¹' tᶜ = (f ⁻¹' t)ᶜ`;
4. `f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂`;
5. `f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂`.
:::

::: proof
第1部分已在上面证明。第2和第3部分由定义成立，F1 解释了原因：属于原像等价于`f x`属于目标集合，所以`∨`、`∧`和`¬`都能直接通过。Lean 接受`rfl`作为证明：

```lean
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂ := rfl
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂ := rfl
```

第四部分需要双向证明的模式：

```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂ := by
  ext y
  constructor
  · rintro ⟨x, hx | hx, rfl⟩
    · exact Or.inl ⟨x, hx, rfl⟩
    · exact Or.inr ⟨x, hx, rfl⟩
  · rintro (⟨x, hx, rfl⟩ | ⟨x, hx, rfl⟩)
    · exact ⟨x, Or.inl hx, rfl⟩
    · exact ⟨x, Or.inr hx, rfl⟩
```

第五部分是@exr:sfq-image-laws。∎
:::

在Mathlib中，各个部分为`Set.image_preimage_subset`、`Set.subset_preimage_image`、`Set.preimage_union`、`Set.preimage_inter`、`Set.preimage_compl`、`Set.image_union`和`Set.image_inter_subset`。名称遵循第5.5节的约定：名称读取命题的左侧部分，而`subset`表示包含关系。

第5部分是包含关系，不是等式。常值映射就能说明这一点：集合`{0}`和`{1}`的交集为空，但它们的像都是`{0}`。

```lean
example : ∃ (s₁ s₂ : Set ℕ),
    (fun _ : ℕ => 0) '' (s₁ ∩ s₂) ≠ (fun _ : ℕ => 0) '' s₁ ∩ (fun _ : ℕ => 0) '' s₂ := by
  refine ⟨{0}, {1}, ?_⟩
  intro h
  have : (0 : ℕ) ∈ (fun _ : ℕ => 0) '' ({0} ∩ {1}) := by
    rw [h]
    exact ⟨⟨0, rfl, rfl⟩, ⟨1, rfl, rfl⟩⟩
  obtain ⟨x, ⟨h0, h1⟩, -⟩ := this
  simp at h0 h1
  omega
```

证明先假设等式`h`成立，说明`0`因此在左边，再拆开这个属于关系。它得到一个`x`，满足`x = 0`和`x = 1`，然后由`omega`得出矛盾。

## 具体集合的图像

对于具体的映射和具体的集合，像是一个计算。区间$[0, 1]$在映射$x \mapsto 2x$下的像是$[0, 2]$：

```lean
example : (fun x : ℝ => 2 * x) '' Set.Icc 0 1 = Set.Icc 0 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y / 2, ⟨by linarith, by linarith⟩, by ring⟩
```

第一个方向检查各值都在$[0, 2]$中。第二个方向才是真正的工作：对每个`y`，给出映射到它的元素`y / 2`。这和证明映射满射到$[0, 2]$是同样的工作，而@exr:sfq-interval-images对此要求更多。

::: check chk:sfq-images
1. `rintro y ⟨x, hx, rfl⟩`如何处理目标`f '' s ⊆ t`？
2. 为什么`f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂`由`rfl`证明，而`f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂`不能？
3. 给出一个映射和两个集合，使得`f '' (s₁ ∩ s₂)`比`f '' s₁ ∩ f '' s₂`小。
:::
