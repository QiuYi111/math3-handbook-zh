---
title: 答案与解法
---

## 自我检测

::: answer chk:fpax-opening
1. 不。文件是正确的。它证明了连续统假设（CH）无法仅依靠公理推出，因此CH不是纯粹逻辑的真理。这是正确的，且与ZFC无关。一个人必须阅读`ZFC`的定义。
2. 分离公理和替换公理都有无穷多条。文件必须用一条规则定义公理集合：这条规则以一个公式为输入，返回一条公理。
3. 不。该定理说明，如果ZFC一致，则ZFC无法证明它。Lean的类型理论强于ZFC。
:::

::: answer chk:fpax-sets
1. 有$2 \cdot 2 = 4$棵树，因为两条分支各有两种树可选。它们给出三个集合：$\{0\}$、$\{\{0\}\}$，以及出现两次的$\{0, \{0\}\}$。
2. 不对。有两个空分支的树与有一个空分支的树是同一个集合$\{0\}$，但它们的分支数量不同。
3. $(x_i)_{i : \alpha}$的幂集的树，其索引类型是`Set α`。定义关于$\mathcal{U}$的树时，要求索引类型属于$\mathcal{U}$。
:::

::: answer chk:fpax-syntax
1. 从外部看：$\exists\, \forall\, \neg\, 1 \in 0$。从内部看：$\exists\, \forall\, \neg\, 0 \in 1$。
2. 策梅洛-弗兰克尔集合论的公式是有限文本。若使用无限列表，一个公式可以说“所有ZFC公理”，这样就会有不可数多个公式。紧致性定理将不再成立。
3. 我们可以从$\{x \in x\}$推出$\forall x\, x \in x$。前提说的是一个元素，结论说的是所有元素。若有某个结构，其中一个元素属于自身而另一个不属于自身，这就说明上述推理是错的。
4. 直线`ax`，具有$\Gamma = \{\varphi\}$。这里给出了第12.5节的健全性定理，适用于每个其相等性和成员关系在完备布尔代数中取值的结构`BModel`。最后一项定理说明：如果$T$的值为$1$，而$\varphi$的值不是，则$\varphi$无法从$T$推出。

```lean
import Mathlib.Data.Fin.VecNotation
import Mathlib.Order.CompleteBooleanAlgebra

inductive Fml : ℕ → Type
  | fls {n} : Fml n
  | mem {n} (i j : Fin n) : Fml n
  | eq {n} (i j : Fin n) : Fml n
  | imp {n} (φ ψ : Fml n) : Fml n
  | all {n} (φ : Fml (n + 1)) : Fml n

namespace Fml

def neg {n} (φ : Fml n) : Fml n := imp φ fls

def map : {n m : ℕ} → (Fin n → Fin m) → Fml n → Fml m
  | _, _, _, fls => fls
  | _, _, f, mem i j => mem (f i) (f j)
  | _, _, f, eq i j => eq (f i) (f j)
  | _, _, f, imp φ ψ => imp (φ.map f) (ψ.map f)
  | _, _, f, all φ => all (φ.map (Fin.cons 0 fun i => (f i).succ))

/-- The variable 0 becomes `i`, and each variable `k + 1` becomes `k`. -/
def inst {n} (φ : Fml (n + 1)) (i : Fin n) : Fml n := φ.map (Fin.cons i id)

end Fml

open Fml

inductive Prf : {n : ℕ} → Set (Fml n) → Fml n → Prop
  | ax {n} {Γ : Set (Fml n)} {φ} : φ ∈ Γ → Prf Γ φ
  | impI {n} {Γ : Set (Fml n)} {φ ψ} : Prf (insert φ Γ) ψ → Prf Γ (imp φ ψ)
  | impE {n} {Γ : Set (Fml n)} {φ ψ} : Prf Γ (imp φ ψ) → Prf Γ φ → Prf Γ ψ
  | raa {n} {Γ : Set (Fml n)} {φ} : Prf (insert (neg φ) Γ) fls → Prf Γ φ
  | allI {n} {Γ : Set (Fml n)} {φ} : Prf (map Fin.succ '' Γ) φ → Prf Γ (all φ)
  | allE {n} {Γ : Set (Fml n)} {φ} (i) : Prf Γ (all φ) → Prf Γ (inst φ i)
  | eqI {n} {Γ : Set (Fml n)} (i) : Prf Γ (eq i i)
  | eqE {n} {Γ : Set (Fml n)} {i j} (φ) :
      Prf Γ (eq i j) → Prf Γ (inst φ i) → Prf Γ (inst φ j)

def Independent (T : Set (Fml 0)) (φ : Fml 0) : Prop :=
  ¬ Prf T φ ∧ ¬ Prf T (neg φ)

/-- If no set is a member of itself, then no set contains all sets. -/
theorem no_universal_set :
    Prf (n := 0) {all (neg (mem 0 0))} (all (neg (all (mem 0 1)))) :=
  .allI (.impI (.impE
    (.allE (φ := neg (mem 0 0)) 0 (.ax (.inr ⟨_, rfl, rfl⟩)))
    (.allE (φ := mem 0 1) 0 (.ax (.inl rfl)))))

/-- A structure whose equality and membership have values in `B`. -/
structure BModel (B : Type*) [CompleteBooleanAlgebra B] where
  M : Type*
  E : M → M → B
  R : M → M → B
  refl : ∀ x, E x x = ⊤
  symm : ∀ x y, E x y ≤ E y x
  trans : ∀ x y z, E x y ⊓ E y z ≤ E x z
  left : ∀ x y z, E x y ⊓ R x z ≤ R y z
  right : ∀ x y z, E x y ⊓ R z x ≤ R z y

namespace BModel

variable {B : Type*} [CompleteBooleanAlgebra B] (V : BModel B)

def val : {n : ℕ} → Fml n → (Fin n → V.M) → B
  | _, fls, _ => ⊥
  | _, mem i j, v => V.R (v i) (v j)
  | _, eq i j, v => V.E (v i) (v j)
  | _, imp φ ψ, v => val φ v ⇨ val ψ v
  | _, all φ, v => ⨅ x, val φ (Fin.cons x v)

theorem val_map {n} (φ : Fml n) : ∀ {m} (f : Fin n → Fin m) (v : Fin m → V.M),
    V.val (φ.map f) v = V.val φ (v ∘ f) := by
  induction φ with
  | fls | mem | eq => intros; rfl
  | imp φ ψ h₁ h₂ => intro m f v; simp only [Fml.map, val, h₁, h₂]
  | all φ h =>
    intro m f v
    simp only [Fml.map, val, h]
    refine iInf_congr fun x => congrArg _ (funext fun i => ?_)
    refine Fin.cases rfl (fun i => rfl) i

theorem val_inst {n} (φ : Fml (n + 1)) (i : Fin n) (v : Fin n → V.M) :
    V.val (inst φ i) v = V.val φ (Fin.cons (v i) v) := by
  rw [inst, val_map]
  exact congrArg _ (funext fun k => Fin.cases rfl (fun _ => rfl) k)

theorem val_congr {n} (φ : Fml n) : ∀ (b : B) (v w : Fin n → V.M),
    (∀ i, b ≤ V.E (v i) (w i)) → b ≤ V.val φ v → b ≤ V.val φ w := by
  induction φ with
  | fls => exact fun _ _ _ _ h => h
  | mem i j =>
    intro b v w h hv
    exact (le_inf (h j) ((le_inf (h i) hv).trans (V.left _ _ _))).trans (V.right _ _ _)
  | eq i j =>
    intro b v w h hv
    exact (le_inf ((le_inf ((h i).trans (V.symm _ _)) hv).trans (V.trans _ _ _)) (h j)).trans
      (V.trans _ _ _)
  | imp φ ψ h₁ h₂ =>
    intro b v w h hv
    refine le_himp_iff.2 (h₂ _ v w (fun i => inf_le_left.trans (h i)) ?_)
    have := h₁ (b ⊓ V.val φ w) w v
      (fun i => inf_le_left.trans ((h i).trans (V.symm _ _))) inf_le_right
    exact (le_inf (inf_le_left.trans hv) this).trans himp_inf_le
  | all φ ih =>
    intro b v w h hv
    refine le_iInf fun x => ih b (Fin.cons x v) (Fin.cons x w) (fun i => ?_)
      (hv.trans (iInf_le _ x))
    exact Fin.cases (le_top.trans (V.refl x).ge) h i

theorem soundness {n} {Γ : Set (Fml n)} {φ} (h : Prf Γ φ) : ∀ (b : B) (v : Fin n → V.M),
    (∀ ψ ∈ Γ, b ≤ V.val ψ v) → b ≤ V.val φ v := by
  induction h with
  | ax h => exact fun b v H => H _ h
  | impI _ ih =>
    intro b v H
    refine le_himp_iff.2 (ih _ v fun ψ hψ => ?_)
    rcases hψ with rfl | hψ
    · exact inf_le_right
    · exact inf_le_left.trans (H ψ hψ)
  | impE _ _ h₁ h₂ =>
    exact fun b v H => (le_inf (h₁ b v H) (h₂ b v H)).trans himp_inf_le
  | @raa n Γ φ _ ih =>
    intro b v H
    have := ih (b ⊓ (V.val φ v)ᶜ) v fun ψ hψ => ?_
    · exact (disjoint_compl_right_iff.1 (disjoint_iff_inf_le.2 this))
    · rcases hψ with rfl | hψ
      · exact inf_le_right.trans (himp_bot _).ge
      · exact inf_le_left.trans (H ψ hψ)
  | allI _ ih =>
    intro b v H
    refine le_iInf fun x => ih b (Fin.cons x v) ?_
    rintro _ ⟨ψ, hψ, rfl⟩
    rw [val_map]
    exact H ψ hψ
  | allE i _ ih =>
    intro b v H
    rw [val_inst]
    exact (ih b v H).trans (iInf_le _ (v i))
  | eqI i => exact fun b v _ => le_top.trans (V.refl _).ge
  | @eqE n Γ i j φ _ _ h₁ h₂ =>
    intro b v H
    have := h₂ b v H
    rw [val_inst] at this ⊢
    refine V.val_congr φ b _ _ (fun k => ?_) this
    exact Fin.cases (h₁ b v H) (fun k => le_top.trans (V.refl _).ge) k

theorem independent {T : Set (Fml 0)} {φ : Fml 0} (hT : ∀ ψ ∈ T, V.val ψ ![] = ⊤)
    (h : V.val φ ![] ≠ ⊤) : ¬ Prf T φ := fun p =>
  h (top_le_iff.1 (V.soundness p ⊤ _ fun ψ hψ => (hT ψ hψ).ge))

end BModel
```
:::

::: answer chk:fpax-boolean
1. $\lVert \emptyset \in \sigma \rVert = a \wedge \lVert \emptyset = \emptyset \rVert = a$。对于第二个值，$\lVert \check{1} \subseteq \tau \rVert = \lVert \emptyset \in \tau \rVert = 1$。进一步，$\lVert \tau \subseteq \check{1} \rVert = (1 \Rightarrow 1) \wedge (b \Rightarrow \lVert \check{1} \in \check{1} \rVert) = (b \Rightarrow 0) = a$。所以$\lVert \tau = \check{1} \rVert = a$。
2. $\rho = \{(\emptyset, 0)\}$。这个条目的值是 $0$，所以它什么也没说。
3. 取值为$0$的项不算数。所以一个名称递归地表示由其取值为$1$的项所代表的所有集合所成的集合。这些名称就是 12.2 节的树，只是多了一些无用的分支。
4. 后半部分交换$\sigma$和$\rho$。于是较小三元组的第一个名称来自$\rho$，它的层级不必小于$\sigma$的层级。在两个半部分中，三个层级里的最大层级都会变小。
:::

::: answer chk:fpax-bvm-zfc
1. 规则 raa：由$z \wedge \neg v = 0$得出$z \le v$，这需要$\neg \neg v = v$。对于没有这条律的代数，比如空间的开集，其他规则仍然可靠。这样我们失去反证法证明，得到一个直觉逻辑模型。
2. 它们是$\{(\emptyset, v)\}$，其中$v = 0, a, b, 1$。在$v = 0$和$v = a$时，$\chi \subseteq \sigma$的值为$v \Rightarrow a$，即$1$。
3. 有确定的最小序数，但在这一层上可以有多个取值为$v$的名称，甚至有无穷多个。我们不必在它们之间做选择，因为我们取某层以下的全部名称。
4. 该推论以“如果ZFC一致”开始。ZFC证明了$\lVert \bot \rVert = 0 \ne 1$，也当ZFC不一致时，因为它会证明一切。对于$\varphi = \bot$，该推论仅说：如果ZFC一致，那么ZFC不能证明$\bot$。
:::

::: answer chk:fpax-cohen
1. “存在$n$，使得$(\alpha, n)$和$(\beta, n)$都不在$\operatorname{dom}(p)$中”这一步不成立。行$\alpha$与行$\beta$一致的表的集合既开又闭且非空，因此$\lVert c_\alpha = c_\beta \rVert \ne 0$。这必定如此，因为集合$5$只有$32$个子集。
2. 值是$U_{\alpha, 0} \cup U_{\beta, 0}$。这个集合既开又闭，所以它就是并。一张满足$x(\alpha, 0) = 0$且$x(\beta, 0) = 1$的表属于它。
3. $2^{\aleph_0} \ge \aleph_5$的值是$1$。取$\mathbf{V}$中的单射$h: \omega_5 \to \mathcal{P}(\omega)$。由@lem:fpax-check，$\check{h}$以值$1$为单射，且它的值都是$\check{\omega}$的子集。$\mathbf{V}$中的所有基数都保持值$1$。
4. @lem:fpax-ccc不成立：$\omega_1$个条件$\{(0, \alpha)\}$两两不相容。泛型函数把$\omega$满射到$\omega_1$上，因为对每个$\alpha < \omega_1$，值域中含$\alpha$的条件都是稠密的。所以“$\check{\omega}_1$是可数的”这一句的值是$1$。
:::

::: answer chk:fpax-ctm
1. $\neg$CH 谈论的是$\omega_2$。证明需要$\aleph_1$和$\aleph_2$在$M$和$M[G]$中都存在，并且$M$能数可数集合的并。这些都用到了序型。
2. 布尔值是在集合的完整类型上计算的。它对所有函数都满足替换公理，所以程序从不要求单个实例。
3. 在下路中。在上路中有$\omega_2$，它是$\mathbf{V}$的名字，名字是$\check{\omega}_2$。句子“$\check{\omega}_2$是第二个不可数基数”的值为$1$。
:::

::: answer chk:fpax-library
1. 从$p$经$d \le p$到$d \in D$，再从$d$经$e \le d$到$e \in E$。由于$D$是开集，$e \in D$。

```lean
theorem IsDense.inter {P : Type*} [Preorder P] {D E : Set P} (hD : IsDense D) (hE : IsDense E)
    (open' : ∀ p ∈ D, ∀ q ≤ p, q ∈ D) : IsDense (D ∩ E) := fun p =>
  let ⟨d, hd, hdp⟩ := hD p
  let ⟨e, he, hed⟩ := hE d
  ⟨e, ⟨open' d hd e hed, he⟩, hed.trans hdp⟩
```

2. $p$的定义域有限，$I$无限，所以定义域外有$i$。加入配对$(i, j)$，并加入条件$j \ne g(i)$。下面的第二个定理把它与`exists_generic`合起来：对可数的$I$，存在从$I$到$J$的函数$g$，其有限片段构成某个滤子的一组条件。

```lean
namespace Fn

variable {I J : Type*}

open Classical in
theorem dense_differs [Infinite I] [Nontrivial J] (g : I → J) :
    IsDense {p : Fn I J | ∃ i j, (i, j) ∈ p.graph ∧ j ≠ g i} := by
  intro p
  obtain ⟨i, hi⟩ := Infinite.exists_notMem_finset (p.graph.image Prod.fst)
  obtain ⟨j, hj⟩ := exists_ne (g i)
  exact ⟨p.add i j fun k hk => hi (Finset.mem_image_of_mem Prod.fst hk),
    ⟨i, j, mem_add .., hj⟩, add_le ..⟩

theorem exists_generic_function [Countable I] [Nonempty J] (p : Fn I J) :
    ∃ g : I → J, ∃ G : Set (Fn I J), IsFilter G ∧ p ∈ G ∧
      ∀ i j, g i = j ↔ ∃ q ∈ G, (i, j) ∈ q.graph := by
  obtain ⟨G, hG, hp, h⟩ := exists_generic p _ (dense_dom (J := J))
  choose d hd hdG using h
  choose g hg using hd
  refine ⟨g, G, hG, hp, fun i j => ⟨?_, ?_⟩⟩
  · rintro rfl
    exact ⟨d i, hdG i, hg i⟩
  · rintro ⟨q, hq, hj⟩
    obtain ⟨s, -, hs, hs'⟩ := hG.common _ (hdG i) q hq
    exact s.func i _ _ (hs (hg i)) (hs' hj)

end Fn
```

3. 首先证明Δ-系统引理。

```lean
theorem delta_system_card {α : Type*} [DecidableEq α] (n : ℕ) :
    ∀ F : Set (Finset α), ¬ F.Countable → (∀ A ∈ F, A.card = n) →
      ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  induction n with
  | zero =>
    intro F hF hn
    exact absurd ((Set.countable_singleton ∅).mono fun A hA =>
      Finset.card_eq_zero.1 (hn A hA)) hF
  | succ n ih =>
    intro F hF hn
    by_cases h : ∃ x, ¬ {A ∈ F | x ∈ A}.Countable
    · -- Case 1: one point `x` is in uncountably many members.
      obtain ⟨x, hx⟩ := h
      have inj : Set.InjOn (fun A => A.erase x) {A ∈ F | x ∈ A} := fun A hA B hB e => by
        rw [← Finset.insert_erase hA.2, ← Finset.insert_erase hB.2]
        exact congrArg (insert x) e
      obtain ⟨R, D, hD, hDu, hR⟩ := ih ((fun A => A.erase x) '' {A ∈ F | x ∈ A})
        (fun hc => hx (Set.countable_of_injective_of_countable_image inj hc))
        (by rintro _ ⟨A, hA, rfl⟩; simp [Finset.card_erase_of_mem hA.2, hn A hA.1])
      have back : ∀ B ∈ D, x ∉ B ∧ insert x B ∈ F := fun B hB => by
        obtain ⟨A, hA, rfl⟩ := hD hB
        exact ⟨Finset.notMem_erase x A, by simpa [Finset.insert_erase hA.2] using hA.1⟩
      refine ⟨insert x R, insert x '' D, ?_, fun hc => hDu ?_, ?_⟩
      · rintro _ ⟨B, hB, rfl⟩
        exact (back B hB).2
      · refine Set.countable_of_injective_of_countable_image (fun A hA B hB e => ?_) hc
        rw [← Finset.erase_insert (back A hA).1, ← Finset.erase_insert (back B hB).1]
        exact congrArg (fun C => C.erase x) e
      · rintro _ ⟨A, hA, rfl⟩ _ ⟨B, hB, rfl⟩ hAB
        rw [← Finset.insert_inter_distrib, hR A hA B hB fun e => hAB (e ▸ rfl)]
    · -- Case 2: each point is in countably many members. Take a maximal disjoint family.
      have h : ∀ x, {A ∈ F | x ∈ A}.Countable := fun x => not_not.1 fun hx => h ⟨x, hx⟩
      obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
        ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
          (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
          fun s => Set.subset_sUnion_of_mem⟩
      refine ⟨∅, D, hD.prop.1, fun hDc => ?_, fun A hA B hB hAB =>
        Finset.disjoint_iff_inter_eq_empty.1 (hD.prop.2 hA hB hAB)⟩
      have hU : (⋃ A ∈ D, ⋃ x ∈ A, {B ∈ F | x ∈ B}).Countable :=
        hDc.biUnion fun A _ => A.countable_toSet.biUnion fun x _ => h x
      obtain ⟨A, hA, hAU⟩ := Set.not_subset.1 fun hs => hF (hU.mono hs)
      have disj : ∀ B ∈ D, ∀ x ∈ B, x ∉ A := fun B hB x hxB hxA =>
        hAU (Set.mem_biUnion hB (Set.mem_biUnion hxB ⟨hA, hxA⟩))
      have hAD : A ∈ D := hD.le_of_ge ⟨Set.insert_subset hA hD.prop.1,
        hD.prop.2.insert fun B hB _ => Finset.disjoint_right.2 (disj B hB)⟩
        (Set.subset_insert A D) (Set.mem_insert A D)
      obtain ⟨x, hx⟩ := Finset.card_pos.1 (by rw [hn A hA]; exact n.succ_pos)
      exact disj A hAD x hx hx

theorem delta_system {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable) :
    ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  obtain ⟨n, hn⟩ : ∃ n : ℕ, ¬ {A ∈ F | A.card = n}.Countable := by
    by_contra! h
    exact hF ((Set.countable_iUnion h).mono fun A hA =>
      (Set.mem_iUnion (s := fun n => {A ∈ F | A.card = n})).2 ⟨A.card, hA, rfl⟩)
  obtain ⟨R, D, hD, h⟩ := delta_system_card n {A ∈ F | A.card = n} hn fun A hA => hA.2
  exact ⟨R, D, fun A hA => (hD hA).1, h⟩
```

不可数集$D$是无限的，所以它有三个不同的元素，并且所有交集都是根。

```lean
example {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable) :
    ∃ A ∈ F, ∃ B ∈ F, ∃ C ∈ F, A ≠ B ∧ A ≠ C ∧ B ≠ C ∧ A ∩ B = A ∩ C := by
  obtain ⟨R, D, hD, hc, h⟩ := delta_system F hF
  have hinf : D.Infinite := fun hf => hc hf.countable
  obtain ⟨t, ht, h3⟩ := hinf.exists_subset_card_eq 3
  obtain ⟨A, B, C, hAB, hAC, hBC, rfl⟩ := Finset.card_eq_three.1 h3
  have hA := ht (show A ∈ _ by simp)
  have hB := ht (show B ∈ _ by simp)
  have hC := ht (show C ∈ _ by simp)
  exact ⟨A, hD hA, B, hD hB, C, hD hC, hAB, hAC, hBC, by rw [h A hA B hB hAB, h A hA C hC hAC]⟩
```

4. 先证明`same`成立。若一侧每个起作用的项在另一侧都有对应项，则两个名字的值相同。

```lean
theorem Name.same_iff {P : Type} (G : P → Bool) :
    ∀ σ τ : Name P, σ.same G τ ↔ σ.value G = τ.value G
  | mk _ s p, mk _ t q => by
    simp only [same, value, decide_eq_true_eq, same_iff G (s _) (t _)]
    constructor
    · rintro ⟨h₁, h₂⟩
      ext z
      simp only [ZFSet.mem_range, Subtype.exists]
      constructor
      · rintro ⟨i, hi, rfl⟩
        obtain ⟨j, hj, e⟩ := h₁ i hi
        exact ⟨j, hj, e.symm⟩
      · rintro ⟨j, hj, rfl⟩
        obtain ⟨i, hi, e⟩ := h₂ j hj
        exact ⟨i, hi, e⟩
    · intro h
      simp only [ZFSet.ext_iff, ZFSet.mem_range, Subtype.exists] at h
      refine ⟨fun i hi => ?_, fun j hj => ?_⟩
      · obtain ⟨j, hj, e⟩ := (h _).1 ⟨i, hi, fun _ => .rfl⟩
        exact ⟨j, hj, ZFSet.ext fun z => (e z).symm⟩
      · obtain ⟨i, hi, e⟩ := (h _).2 ⟨j, hj, fun _ => .rfl⟩
        exact ⟨i, hi, ZFSet.ext e⟩
```

若$\tau$的某些项在`G`中的条件与$\sigma$的值相同，则名字$\sigma$属于$\tau$。

```lean
def Name.isIn {P : Type} (G : P → Bool) (σ : Name P) : Name P → Bool
  | mk _ t q => decide (∃ j, G (q j) ∧ σ.same G (t j))

theorem Name.isIn_iff {P : Type} (G : P → Bool) (σ : Name P) :
    ∀ τ : Name P, σ.isIn G τ ↔ σ.value G ∈ τ.value G
  | mk _ t q => by
    simp only [isIn, value, same_iff, decide_eq_true_eq, ZFSet.mem_range, Subtype.exists]
    exact ⟨fun ⟨j, hj, e⟩ => ⟨j, hj, e.symm⟩, fun ⟨j, hj, e⟩ => ⟨j, hj, e.symm⟩⟩

end Forcing
```
:::

::: answer chk:fpax-open
1. 没有。假设`h`就是结论。核接受它，因为“如果A，则A”为真。
2. 这由你选择。要证明$\mathbf{L}$中的 GCH，需要凝聚引理；在此之前，还需要把层级$L_\alpha$上的满足关系当作一个集合函数。要证明斯科特定理，需要类的超幂，并以 Łoś 定理作为模式。
:::

## 练习题

::: solution exr:fpax-tree-three
$n$的树的分支是$0, 1, \dots, n - 1$的树。当$n = 3$时，三个分支的点数分别为$1$、$2$、$4$，加上根共有$8$个点。通常共有$2^n$个点。由归纳法，点数为$1 + 2^0 + 2^1 + \cdots + 2^{n-1} = 2^n$。
:::

::: solution exr:fpax-tree-one
设$e$为没有分支的树。取索引类型`Unit`，它有一个元素和分支$e$；再取索引类型$\mathbb{N}$，其分支全为$e$。第一棵树的每个分支作为集合都等于第二棵树的分支$0$，而第二棵树的每个分支作为集合都等于第一棵树的唯一分支。两种情形中都比较$e$与$e$，并且两个条件都为空。
:::

::: solution exr:fpax-reflexive
$\lVert \emptyset \in \rho \rVert = (a \wedge 1) \vee (b \wedge \lVert \emptyset = \check{1} \rVert) = a \vee (b \wedge 0) = a$，且$\lVert \check{1} \in \rho \rVert = (a \wedge 0) \vee (b \wedge 1) = b$。所以$\lVert \rho \subseteq \rho \rVert = (a \Rightarrow a) \wedge (b \Rightarrow b) = 1$。

对所有名字，这是@prop:fpax-bvm-equality的第1部分。下面是第12.4节中类型`BSet`的 Lean 证明。

```lean
namespace BSet

variable {B : Type u} [CompleteBooleanAlgebra B]

theorem eq_refl : ∀ x : BSet B, x.eq x = ⊤
  | mk _ s p => by
    have h i : p i ≤ p i ⊓ (s i).eq (s i) := by rw [eq_refl (s i), inf_top_eq]
    refine top_le_iff.1 (le_inf (le_iInf fun i => ?_) (le_iInf fun i => ?_)) <;>
      exact le_himp_iff.2 (inf_le_right.trans ((h i).trans (le_iSup_of_le i le_rfl)))

end BSet
```
:::

::: solution exr:fpax-pairing-data
从内部看，变量$w, z, y, x$是$0, 1, 2, 3$。因此公理是$\forall\, \forall\, \exists\, \forall\, (0 \in 1 \leftrightarrow 0 = 3 \vee 0 = 2)$。没有$\exists$的话，就是$\forall\, \forall\, \neg \forall\, \neg \forall\, (0 \in 1 \leftrightarrow 0 = 3 \vee 0 = 2)$。共有四个量词。符号$\neg$不绑定任何变量，所以数字保持不变。
:::

::: solution exr:fpax-tree-ext
首先，每棵树作为集合都等于自身；这可对树归纳：对分支$x_i$，选分支$x_i$。所以每个分支$x_i$都是$x$的元素。

设$x = (x_i)_{i : \alpha}$与$y = (y_j)_{j : \beta}$有相同的元素。对$i : \alpha$，树$x_i$是$x$的元素，所以也是$y$的元素。这说明存在$j$，使得$x_i$与$y_j$作为集合相等。同样地，对每个$j$都存在$i$。这些正是@def:fpax-pset的两个条件。
:::

::: solution exr:fpax-three-atoms
我们有$\lVert \sigma = \emptyset \rVert = (\{1\} \Rightarrow 0) = \{2, 3\}$和$\lVert \sigma = \sigma \rVert = \{1, 2, 3\}$。所以
$$ \lVert \sigma \in \tau \rVert = (\{1, 2\} \cap \{2, 3\}) \cup \{2, 3\} = \{2, 3\}, \qquad \lVert \emptyset \in \tau \rVert = \{1, 2\} \cup (\{2, 3\} \cap \{2, 3\}) = \{1, 2, 3\} . $$
在世界 $1$ 中有 $\sigma = \{\emptyset\}$ 和 $\tau = \{\emptyset\}$，因此有 $\sigma \notin \tau$。在世界 $2$ 中有 $\sigma = \emptyset$，且根据两项记录，$\emptyset$ 位于 $\tau$ 中。在世界 $3$ 中有 $\sigma = \emptyset$ 和 $\tau = \{\sigma\} = \{\emptyset\}$。因此 $\emptyset \in \tau$ 出现在所有世界中，而 $\sigma \in \tau$ 出现在 $2$ 和 $3$ 这两个世界中。
:::

::: solution exr:fpax-eight-names
并的法则给出$\lVert \emptyset \in \sigma_T \rVert = \bar{T}$。所以$\lVert \sigma_S \subseteq \sigma_T \rVert = \bigwedge_{s \in S} (s \Rightarrow \bar{T}) = (\bar{S} \Rightarrow \bar{T})$，公式得证。

第一部分：$x \Rightarrow x$的值是$1$。第二部分：公式是对称的。第三部分：令$z$为$S, T$与$T, R$对应值的交。由@eq:fpax-implies，有$z \wedge \bar{S} \le \bar{T}$和$z \wedge \bar{T} \le \bar{R}$。所以$z \wedge \bar{S} \le \bar{R}$，同样有$z \wedge \bar{R} \le \bar{S}$。

$1$恰好当$\bar{S} = \bar{T}$时成立。$0$对应$\emptyset$，$a$对应$\{a\}$，$b$对应$\{b\}$，其余五个集合对应$1$。所以共有$1 + 1 + 1 + 25 = 28$对。
:::

::: solution exr:fpax-bounded
公式$\forall x \in \sigma\ \varphi(x)$是$\neg \exists x \in \sigma\ \neg \varphi(x)$。所以它的值是
$$ \neg \bigvee_{(\pi, a) \in \sigma} a \wedge \neg \lVert \varphi(\pi) \rVert = \bigwedge_{(\pi, a) \in \sigma} \neg a \vee \lVert \varphi(\pi) \rVert . $$
在例子中，$\lVert \emptyset \in \sigma \rVert = a$且$\lVert \check{1} \in \sigma \rVert = a \wedge \lVert \check{1} = \emptyset \rVert = 0$。所以值为$(1 \Rightarrow a) \wedge (b \Rightarrow 0) = a$。在世界$a$中，两个名字都是$\{\emptyset\}$；在世界$b$中，集合$\tau$不是$\sigma = \emptyset$的子集。
:::

::: solution exr:fpax-supremum
由@thm:fpos-completion的证明可知三件事。如果$q \le p$，则$e(q) \le e(p)$。有$p \perp q$当且仅当有$e(p) \wedge e(q) = 0$。每个$c \in \mathbb{B}$是所有$e(p) \le c$的并。所以对$c \ne 0$，存在$p$使$e(p) \le c$。若还$c \le e(p')$，则$p$与$p'$相容，且存在$r \le p, p'$使$e(r) \le c$。我们称此为（∗）。

*断言1.* 假设$e(p) \le \bigvee S$，并设$q \le p$。则$0 \ne e(q) = \bigvee_{s \in S} e(q) \wedge s$。所以存在$e(q) \wedge s \ne 0$，且由（∗），存在$r \le q$使$e(r) \le s$。反之，设该集合在$p$之下稠密，且假设$c = e(p) \wedge \neg \bigvee S \ne 0$。由（∗），存在$r \le p$使$e(r) \le c$。存在$q \le r$，使$e(q) \le s \le \bigvee S$。但$e(q) \le e(r) \le \neg \bigvee S$，矛盾。

*命题2.* 若$e(p) \le (v \Rightarrow w)$、$q \le p$和$e(q) \le v$，则$e(q) \le e(p) \wedge v \le w$。反之，假设$c = e(p) \wedge v \wedge \neg w \ne 0$。由（∗）可知存在一个$q \le p$满足$e(q) \le c$。因此$e(q) \le v$，且假设给出$e(q) \le w$。但$e(q) \le \neg w$，矛盾。

*关于$\in$和$=$的第1部分。* 用@def:fnam-star的归纳法。$\pi^e \in \tau^e$的值是$e(r) \wedge \lVert \pi^e = \rho^e \rVert$与$(\rho, r) \in \tau$的并。由断言1和假设，$e(p)$不超过它，当且仅当所有满足$e(q) \le e(r)$、$q \Vdash^* \pi = \rho$的$q$（对某个$(\rho, r) \in \tau$）组成的集合在$p$之下稠密。在$\Vdash^*$的分句中，用$q \le r$而非$e(q) \le e(r)$。这不影响稠密性：若$e(q) \le e(r)$，则$q$和$r$相容，可转到同时低于两者的条件。

对于$\sigma = \tau$我们首先证明
$$ \lVert \sigma^e = \tau^e \rVert = \bigwedge_{\pi} \bigl( \lVert \pi^e \in \sigma^e \rVert \Leftrightarrow \lVert \pi^e \in \tau^e \rVert \bigr) , $$
其中$\pi$遍历$\operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$，且$v \Leftrightarrow w$是$(v \Rightarrow w) \wedge (w \Rightarrow v)$。这里“$\le$”是@prop:fpax-bvm-equality的第5部分，“$\ge$”成立是因为对$(\pi, r) \in \sigma$有$e(r) \le \lVert \pi^e \in \sigma^e \rVert$。由断言2和假设，$e(p)$不超过右边，当且仅当对所有$\pi$和所有$q \le p$：$q \Vdash^* \pi \in \sigma$当且仅当$q \Vdash^* \pi \in \tau$。这就是该分句。

*公式的第1部分。* 对$\wedge$，结论是直接的。对$\neg$，用断言2和$w = 0$：没有$q$使$e(q) \le 0$。对$\forall x\, \varphi(x)$，分句要求所有$\mathbb{P}$名字$\rho$，而值是对所有$\mathbb{B}$名字取交。所以要证明每个$\mathbb{B}$名字$\rho$都满足$\lVert \rho = (\rho_-)^e \rVert = 1$。用归纳法。设$(\pi, a) \in \rho$。对每个满足$e(p) \le a$的$p$，配对$((\pi_-)^e, e(p))$属于$(\rho_-)^e$。这些$e(p)$的并为$a$，所以$a \le \lVert (\pi_-)^e \in (\rho_-)^e \rVert = \lVert \pi \in (\rho_-)^e \rVert$，由关于$\pi$的假设。反之$e(p) \le a \le \lVert \pi \in \rho \rVert = \lVert (\pi_-)^e \in \rho \rVert$。所以两个包含的值都是$1$，由命题第6部分，对所有$\mathbb{P}$名字$\rho$（关于$\rho^e$）取交，结果相同。

*第二部分* 这个值是它下方所有$e(p)$的合取，而根据第一部分，这些是具有$p \Vdash^* \varphi(\sigma)$的$e(p)$。
:::

::: solution exr:fpax-union
设 $\upsilon = \{(\rho, a \wedge b) : (\pi, a) \in \sigma,\ (\rho, b) \in \pi\}$。由 @lem:fpax-bounded及法则 $a \wedge \bigvee S = \bigvee \{a \wedge s : s \in S\}$，
$$ \lVert \exists y \in \sigma\ \xi \in y \rVert = \bigvee_{(\pi, a) \in \sigma} a \wedge \bigvee_{(\rho, b) \in \pi} b \wedge \lVert \xi = \rho \rVert = \bigvee_{(\pi, a) \in \sigma} \bigvee_{(\rho, b) \in \pi} a \wedge b \wedge \lVert \xi = \rho \rVert = \lVert \xi \in \upsilon \rVert . $$
这适用于每个名字$\xi$，所以“$\upsilon$是$\sigma$的并”的值为$1$。
:::

::: solution exr:fpax-maximum
$\lVert \varphi(\tau) \rVert$构成$\mathbb{B}$的子集。由选择公理，可写成$(v_\xi)_{\xi < \lambda}$。对每个$\xi$，选一个值为$v_\xi$且层级最小的名字$\tau_\xi$。设$v = \bigvee_\xi v_\xi = \lVert \exists x\, \varphi(x) \rVert$，并令$a_\xi$如提示所示。

对$\eta < \xi$，有$a_\eta \wedge a_\xi \le v_\eta \wedge \neg v_\eta = 0$。$a_\xi$的并为$v$。若不然，设$c = v \wedge \neg \bigvee_\xi a_\xi \ne 0$，并取满足$c \wedge v_\xi \ne 0$的最小$\xi$。则$c \wedge v_\xi \le a_\xi$，且$c \wedge a_\xi = 0$，矛盾。

设 $\tau = \{(\pi, a_\xi \wedge b) : \xi < \lambda,\ (\pi, b) \in \tau_\xi\}$。我们断言 $a_\xi \le \lVert \tau = \tau_\xi \rVert$。对 $(\pi, b) \in \tau_\xi$，有 $a_\xi \wedge b \le \lVert \pi \in \tau \rVert$，因此 $a_\xi \le \lVert \tau_\xi \subseteq \tau \rVert$。现在取 $\tau$ 的一个元素 $(\pi, a_\eta \wedge b)$。若 $\eta \ne \xi$，则 $a_\xi \wedge a_\eta \wedge b = 0$；若 $\eta = \xi$，则 $a_\xi \wedge b \le \lVert \pi \in \tau_\xi \rVert$。所以 $a_\xi \le \lVert \tau \subseteq \tau_\xi \rVert$。

由@prop:fpax-bvm-equality的第6条可知，对每个$\xi$成立$a_\xi = a_\xi \wedge v_\xi \le \lVert \varphi(\tau) \rVert$。因此$v \le \lVert \varphi(\tau) \rVert \le v$。
:::

::: solution exr:fpax-con
类型`ZFSet.{0}`属于`Type 1`。该证明用到了这个万有域。@thm:inc-second说：若ZFC相容，则ZFC不能证明自身的相容性。它没有谈到更强的理论，而Lean带有万有域，更强。同样，带有不可达基数$\kappa$的ZFC通过模型$V_\kappa$证明ZFC相容。

该定理对Lean本身也成立：若Lean相容，则它不能证明自身相容。Lean中的每个证明只用到有限多个宇宙，而多一个宇宙的理论可以证明这部分相容。所以对每个$n$，前$n$个宇宙可以处理，但不能同时处理所有宇宙。
:::

::: solution exr:fpax-atomic
对$I$的子集，我们有：$i \in \bigvee S$ 当且仅当 $i$ 属于 $S$ 的某个成员；$i \in (v \Rightarrow w)$ 当且仅当 $i \in v$ 蕴含 $i \in w$。交运算也同样成立。

*原子公式。* 按层次作归纳：$i \in \lVert \pi \in \tau \rVert$ 当且仅当存在$(\rho, B) \in \tau$，满足$i \in B$且$\pi_i = \rho_i$，因此当且仅当$\pi_i \in \tau_i$。其次，$i \in \lVert \sigma \subseteq \tau \rVert$ 当且仅当对每个$(\pi, A) \in \sigma$，若$i \in A$则$\pi_i \in \tau_i$，因此当且仅当$\sigma_i \subseteq \tau_i$。

*公式。* 对$\to$使用上面的规则。对$\forall x\, \varphi(x)$，$i$在值中成立当且仅当对每个名称$\rho$，$\varphi(\rho_i)$为真。每个集合$x$都有形式$\rho_i$，其中$\rho = \check{x}$。所以这是说，$\varphi(x)$对所有集合$x$成立。这是一个模式：对每个$\varphi$各有一个定理。

所以，不含名称的句子在$\mathbf{V}$中为真时，其值为$I = 1$；否则其值为$\emptyset = 0$。连续统假设CH尤其如此。这样的代数给出$\lvert I \rvert$个并列的$\mathbf{V}$的副本，在任何副本中都不会有新的句子为真。
:::

::: solution exr:fpax-foundation
公理说明：每一个非空集合$x$都存在一个元素$y$，使得$x$中没有元素。设$\sigma$为一个名称，设$c$为命题“$\sigma$有一个元素，且对每个$y \in \sigma$，都存在一个$z \in y$满足$z \in \sigma$”的值。我们证明$c = 0$。

假设$c \ne 0$。那么$c \le \bigvee_\pi \lVert \pi \in \sigma \rVert$，因此存在一个名称$\pi$，满足$c \wedge \lVert \pi \in \sigma \rVert \ne 0$。取层次最小的$\pi$，令$d = c \wedge \lVert \pi \in \sigma \rVert$。由该陈述的第二部分以及@lem:fpax-bounded，
$$ d \le \lVert \exists z \in \pi\ z \in \sigma \rVert = \bigvee_{(\rho, b) \in \pi} b \wedge \lVert \rho \in \sigma \rVert . $$
所以存在一个$\rho \in \operatorname{dom}(\pi)$，满足$d \wedge \lVert \rho \in \sigma \rVert \ne 0$。于是$c \wedge \lVert \rho \in \sigma \rVert \ne 0$，而$\rho$的层次小于$\pi$的层次。这是矛盾。该证明用到了$\mathbf{V}$中的基础公理，其形式为：每个非空序数类都有最小元素，每个名称都有一个层次。
:::

::: solution exr:fpax-ultrafilter
由@prop:fpax-bvm-equality可知，$\sim$是等价关系，且用等价名称替换名称时$E$不变。所以$\sim$可以充当相等。

我们对每个公式说明：$\varphi(\sigma)$ 在结构中为真当且仅当 $\lVert \varphi(\sigma) \rVert \in U$。对原子公式，这就是定义。超滤子恰好包含 $v$ 和 $\neg v$ 中的一个，而它包含 $v \wedge w$ 当且仅当它同时包含二者。这就给出了 $\neg$ 和 $\wedge$ 的步骤。对 $\exists x\, \varphi(x)$，假设值 $v$ 属于 $U$。由最大原理，存在名称 $\tau$，满足 $\lVert \varphi(\tau) \rVert = v \in U$，所以该陈述在结构中为真。这里需要用到该原理，因为 $U$ 不必包含它所含并集中的元素。反过来，$\lVert \varphi(\tau) \rVert \in U$ 低于 $\exists x\, \varphi(x)$ 的值。

所以ZFC的所有公理在结构中为真，而第12.6节代数中的CH在结构中为假。这又是一种模式。

关系$E$不必是良基的。设$(a_n)_{n \in \omega}$是两两不交的非零元素，它们的并为$1$，且$U$不含$a_n$。这样的$U$存在，因为$\neg a_n$的有限交都不是$0$。对$j \in \omega$，令$\nu_j = \{(\check{k}, \bigvee_{n > k + j} a_n) : k \in \omega\}$。对$n \ge j$，有$a_n \le \lVert \nu_j = \check{m} \rVert$，其中$m = n - j$。所以对$n > j$，有$a_n \le \lVert \nu_{j+1} \in \nu_j \rVert$。这些$a_n$的并为$\neg (a_0 \vee \cdots \vee a_j) \in U$。因此对所有$j$，$\nu_{j+1} \mathrel{E} \nu_j$成立，构成无穷下降链。
:::

::: solution exr:fpax-replacement
1. 取树$(F(x_i))_{i : \alpha}$。它的索引类型是$\alpha$，所以它是$\mathcal{U}$上的树。设$u$是$x$的元素。那么$u$是某个$x_i$的集合，$f(u)$是$F(x_i)$的集合。若$u$也是另一棵树$t$的集合，则$t$与$x_i$作为集合相等，$F(t)$与$F(x_i)$也一样。所以新树的集合恰好由满足$u \in x$的元素$f(u)$组成。没有做任何选择。
2. 对$i : \alpha$，令$T_i$为所有集合是$f(u)$的树组成的类型，其中$u$是$x_i$的集合。每个$T_i$都非空。由选择公理，存在函数，对每个$i$给出$T_i$中的树$y_i$。树$(y_i)_{i : \alpha}$的集合是$x$的像。
3. 我们仍知道对每个$i$，$T_i$中有一棵树。但索引类型为$\alpha$的树是$\alpha$上的*函数*。在Lean中，“对每个$i$，存在一个$y$”这一陈述不包含这样的函数，因为同一陈述的所有证明都算作相等。在阿克泽尔的类型理论[@aczel1978]中，“对每个$i$，存在一个$y$”的证明是一个以$y$为值的函数。在那里，索引类型的选择是一条定理。维尔纳[@werner1997]为他的模型给Coq的类型理论加了选择公理。
4. 一种答案是下面这条公理。设$\alpha$是$\mathcal{U}$中的类型，且类型$T_i$都非空。那么存在$\mathcal{U}$中的类型$\beta$，从$\beta$到$\alpha$上的满射函数$g$，以及对每个$j : \beta$给出$T_{g(j)}$中$y_j$的函数。树$(y_j)_{j : \beta}$的集合就是$x$的像，因为每个$i$都是某个$g(j)$。这条公理可以从同一个$T_i$中取多个元素。所以它不必作选择，只要求这个族留在$\mathcal{U}$内。它接近集合论中的收集公理。
:::

::: solution exr:fpax-table
有$256^2 = 65{,}536$组配对。值$0$、$a$、$b$和$1$分别出现$24{,}336$、$15{,}600$、$15{,}600$和$10{,}000$次。`examples/F9/boolean`中的测试计算这张表。共有$16$个类。

*为什么。* 一个名称，在值$1$的范围内，由它在世界$a$和$b$中的集合决定。在每个世界中，这个集合是$\{\emptyset, 1\}$的四个子集之一。所以共有$4 \cdot 4 = 16$个类。在世界$a$中，名称$\{(\emptyset, v)\}$对$v = a, 1$取值为$1$，对$v = 0, b$取值为$\emptyset$。所以函数$N_1 \to \mathbb{B}$在这个世界中给出$1$、$3$、$3$和$9$四种情况下的四个子集，共$16$种。对$256$个配对情况中的$1 + 9 + 9 + 81 = 100$个，两个名称在这个世界中相等。两个世界相互独立。所以值$1$出现$100 \cdot 100$次，$a$和$b$各出现$100 \cdot 156$次，$0$出现$156 \cdot 156$次。
:::

::: solution exr:fpax-delta-pairs
*情形1。* 某个点$x$属于不可数多个成员。设$D$为这些成员构成的族。两个不同的二元集合若都包含$x$，它们的交为$\{x\}$。所以$D$是以$\{x\}$为根的Δ系统。

*情形2。* 每个点只属于可数多个成员。由佐恩引理，取一个由两两不交的成员组成的极大族$D$。若$D$可数，则$D$的并也可数，所以只有可数多个成员与它相交。于是存在成员$A$，它与$D$中的所有成员都不交，从而$D \cup \{A\}$是更大的族。所以$D$不可数，其根为$\emptyset$。

```lean
import Mathlib.Order.Zorn
import Mathlib.Data.Set.Countable
import Mathlib.Data.Set.Pairwise.Lattice

theorem delta_pairs {α : Type*} [DecidableEq α] (F : Set (Finset α)) (hF : ¬ F.Countable)
    (h2 : ∀ A ∈ F, A.card = 2) :
    ∃ R, ∃ D ⊆ F, ¬ D.Countable ∧ ∀ A ∈ D, ∀ B ∈ D, A ≠ B → A ∩ B = R := by
  by_cases h : ∃ x, ¬ {A ∈ F | x ∈ A}.Countable
  · obtain ⟨x, hx⟩ := h
    refine ⟨{x}, {A ∈ F | x ∈ A}, fun A hA => hA.1, hx, fun A hA B hB hAB => ?_⟩
    have hsub : {x} ⊆ A ∩ B := by simp [hA.2, hB.2]
    refine (Finset.eq_of_subset_of_card_le hsub ?_).symm
    by_contra! hc
    have hA2 := h2 A hA.1
    have hB2 := h2 B hB.1
    have e₁ := Finset.eq_of_subset_of_card_le (Finset.inter_subset_left (s₁ := A) (s₂ := B))
      (by simp at hc; omega)
    have e₂ := Finset.eq_of_subset_of_card_le (Finset.inter_subset_right (s₁ := A) (s₂ := B))
      (by simp at hc; omega)
    exact hAB (e₁.symm.trans e₂)
  · have h : ∀ x, {A ∈ F | x ∈ A}.Countable := fun x => not_not.1 fun hx => h ⟨x, hx⟩
    obtain ⟨D, hD⟩ := zorn_subset {D | D ⊆ F ∧ D.PairwiseDisjoint id} fun c hc hch =>
      ⟨⋃₀ c, ⟨Set.sUnion_subset fun s hs => (hc hs).1,
        (Set.pairwiseDisjoint_sUnion hch.directedOn).2 fun s hs => (hc hs).2⟩,
        fun s => Set.subset_sUnion_of_mem⟩
    refine ⟨∅, D, hD.prop.1, fun hDc => ?_, fun A hA B hB hAB =>
      Finset.disjoint_iff_inter_eq_empty.1 (hD.prop.2 hA hB hAB)⟩
    have hU : (⋃ A ∈ D, ⋃ x ∈ A, {B ∈ F | x ∈ B}).Countable :=
      hDc.biUnion fun A _ => A.countable_toSet.biUnion fun x _ => h x
    obtain ⟨A, hA, hAU⟩ := Set.not_subset.1 fun hs => hF (hU.mono hs)
    have disj : ∀ B ∈ D, ∀ x ∈ B, x ∉ A := fun B hB x hxB hxA =>
      hAU (Set.mem_biUnion hB (Set.mem_biUnion hxB ⟨hA, hxA⟩))
    have hAD : A ∈ D := hD.le_of_ge ⟨Set.insert_subset hA hD.prop.1,
      hD.prop.2.insert fun B hB _ => Finset.disjoint_right.2 (disj B hB)⟩
      (Set.subset_insert A D) (Set.mem_insert A D)
    obtain ⟨x, hx⟩ := Finset.card_pos.1 (by rw [h2 A hA]; exact Nat.two_pos)
    exact disj A hAD x hx hx
```
:::
