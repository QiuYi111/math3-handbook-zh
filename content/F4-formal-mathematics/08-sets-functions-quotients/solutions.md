---
title: 答案与解法
---

## 检查题的答案

::: answer chk:sfq-sets
1. 它的类型是 `Set ℕ`。根据定义，`3 ∈ {x : ℕ | x < 5}`是陈述 `3 < 5`。
2. 每个集合都属于一种类型，其所有元素都是该类型的项。`1 : ℕ`和`{1} : Set ℕ`类型不同，因此没有一种类型同时包含两者。
3. 为新变量`x : α`设定目标`x ∈ s ↔ x ∈ t`。
:::

::: answer chk:sfq-images
1. 它引入`y`和`y ∈ f '' s`的证明，把该证明拆成`x`和`hx : x ∈ s`，并用`f x`替换`y`。目标变成`f x ∈ t`。
2. 两边展开后都得到谓词`fun x => f x ∈ t₁ ∧ f x ∈ t₂`，因此计算之后是同一个项。图像法则的两边形式分别为`∃ a, (a ∈ s₁ ∨ a ∈ s₂) ∧ f a = y`和`(∃ a ∈ s₁, f a = y) ∨ (∃ a ∈ s₂, f a = y)`，它们等价但为不同的项，等价性需要证明。
3. 如第8.2节所示，常值映射`fun _ : ℕ => 0`以`{0}`和`{1}`给出。另一个例子是`ℝ`上的平方映射，以`{-1}`和`{1}`给出，如 F1 的@ex:fun-image-intersection所示。
:::

::: answer chk:sfq-functions
1. `2 = 5`。由于这在`ℕ`中为假，满足`f 2 = f 5`的函数不是单射。
2. `F4.ofBij`从`Classical.choose`取得其逆，但后者没有可运行的代码。`F4.shift`把它的逆给出为公式`x - 1`。
3. 它是单射，因为$2a = 2b$可推出$a = b$。它不是满射：值$1$没有输入，因为$2n$是偶数。
:::

::: answer chk:sfq-finite
1. 它打印`2`。有限集`{3, 1, 3}`是`{1, 3}`，因为再次插入`3`没有任何变化。
2. 总和是将`+`折叠通过元素列表的过程。列表的每一种排列都会得到相同的结果，因为`+`具有结合性和交换性，所以总和与列表的顺序无关。第8.6节将其表述为从列表到多重集的提升。
3. `Finset ℕ`是一种数据类型。`Fintype ℕ`是一个类，也是一种数据类型；它没有项，因为`ℕ`是无限的。`Set.Finite s`是一个命题。
:::

::: answer chk:sfq-subtypes
1. `x.val : ℝ`是那个数，`x.2 : x.val ∈ s`是它在`s`中的证明。
2. `F4.sq`的一个值是该子类型的项，所以它是一个数对：一个数，加上证明该数非负的依据。作用在`ℝ`上的函数返回一个不带证明的实数。
3. 第二个。第一个是错误的，因为$(-1)^2 = 1^2$。
:::

::: answer chk:sfq-quotients
1. `Quotient.sound`由`a ≈ b`给出`⟦a⟧ = ⟦b⟧`。`Quotient.exact`方向相反，由`⟦a⟧ = ⟦b⟧`给出`a ≈ b`。
2. 升需要证明`a % 5 = b % 5 → a = b`，而这在$a = 0$和$b = 5$中是错误的。映射`fun a => a % 5`可以提升，且`a % 5`属于`a`类，因为`(a % 5) % 5 = a % 5`。
3. 不对。`⟨1, 2, _⟩`与`⟨2, 4, _⟩`相关，但它们的因母不同。
:::

::: answer chk:sfq-extensionality
1. 加法在第二个参数上递归定义。因此`x + 0`计算得到`x`，两个项就变得相同了。在`0 + x`中，第二个参数是变量`x`，计算就停在这里。
2. `Quot.sound`，因为`funext`是由它证明的。
3. 两个集合若有相同的元素，则它们在每个`x`处的谓词在`↔`意义下一致。`propext`把每个`↔`变为`=`，然后`funext`给出谓词的等式。
:::

## 解法

::: solution exr:sfq-membership
第一个命题是`6 % 3 = 0`，由`rfl`成立。第二个命题是`7 % 2 = 0`的否定。对于第三个命题，由假设`x < 3`可得`x < 5`。

```lean
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := rfl
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := by decide
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := fun h => absurd h (by decide)
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := by decide
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  have hx' : x < 3 := hx
  show x < 5
  omega
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  simp only [Set.mem_ofPred_eq] at hx ⊢
  omega
```

`decide`不适用于第三个命题，因为它要对整个`ℕ`作全称量化。
:::

::: solution exr:sfq-set-identities
```lean
example (α : Type) (s t : Set α) : s ∩ (s ∪ t) = s := by
  ext x
  constructor
  · rintro ⟨hs, _⟩
    exact hs
  · intro hs
    exact ⟨hs, Or.inl hs⟩

example (α : Type) (s t : Set α) : (s ∩ t)ᶜ = sᶜ ∪ tᶜ := by
  ext x
  simp only [Set.mem_compl_iff, Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : s \ t = s ∩ tᶜ := rfl
```

最后一个恒等式由定义成立：两边都是`{x | x ∈ s ∧ x ∉ t}`。第二个恒等式需要排中律，`tauto`用到了它。
:::

::: solution exr:sfq-finset-eval
```lean
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```

```text
{1, 5, 2}
3
{1, 3, 5}
14
{0, 1, 2}
```

有限集的打印顺序是其内部列表的顺序，且该顺序无意义。和为 $0 + 1 + 4 + 9 = 14$。
:::

::: solution exr:sfq-image-laws
```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂ := by
  rintro y ⟨x, ⟨h1, h2⟩, rfl⟩
  exact ⟨⟨x, h1, rfl⟩, ⟨x, h2, rfl⟩⟩

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := by
  constructor
  · intro h x hx
    exact h ⟨x, hx, rfl⟩
  · rintro h y ⟨x, hx, rfl⟩
    exact h hx

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := Set.image_subset_iff
```

名称`Set.image_subset_iff`按左边来读：一个集合的像是子集。
:::

::: solution exr:sfq-interval-images
```lean
example : (fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y - 1, ⟨by linarith, by linarith⟩, by ring⟩

example : (fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> nlinarith
  · rintro ⟨h0, h1⟩
    refine ⟨Real.sqrt y, ⟨?_, ?_⟩, Real.sq_sqrt h0⟩
    · linarith [Real.sqrt_nonneg y]
    · rw [Real.sqrt_le_one]
      exact h1
```

在第二个证明中，`nlinarith`由$-1 \le x \le 1$和乘积$(1 - x)(1 + x) \ge 0$证明$x^2 \le 1$。
:::

::: solution exr:sfq-comp-injective
```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (f ∘ g) := by
  intro c
  obtain ⟨b, rfl⟩ := hf c
  obtain ⟨a, rfl⟩ := hg b
  exact ⟨a, rfl⟩

example (α β γ : Type) (f : α → β) (g : β → γ)
    (h : Function.Injective (g ∘ f)) : Function.Injective f := by
  intro a₁ a₂ hf
  apply h
  show g (f a₁) = g (f a₂)
  rw [hf]
```

例如，令`f`把一个只有一个元素的类型中的那个元素映到`0 : ℕ`，并令`g : ℕ → ℕ`为常值函数。那么`g ∘ f`的定义域只有一个元素，所以它是单射，而`g`不是。
:::

::: solution exr:sfq-bool-equiv
```lean
def F4.boolFin : Bool ≃ Fin 2 where
  toFun b := if b then 1 else 0
  invFun k := decide (k = 1)
  left_inv b := by cases b <;> rfl
  right_inv k := by fin_cases k <;> rfl

#eval F4.boolFin true
#eval F4.boolFin.symm 0
```

```text
1
false
```

每种情况都是闭项的计算，因此`rfl`证明了它。
:::

::: solution exr:sfq-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

重写之后，目标是`k ^ 2 + (2 * k + 1) = (k + 1) ^ 2`，这是一个交换环的恒等式。
:::

::: solution exr:sfq-finite-set
```lean
example : {n : ℕ | n ^ 2 < 50}.Finite := by
  apply (Set.finite_lt_nat 8).subset
  intro n hn
  have hn' : n ^ 2 < 50 := hn
  show n < 8
  by_contra h
  have h8 : 8 ≤ n := not_lt.mp h
  nlinarith
```

若$n \ge 8$，则$n^2 \ge 64$，`nlinarith`找到`h8`与自身的这个乘积。
:::

::: solution exr:sfq-subtype-injon
```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0} := by
  intro x hx y hy h
  have hx' : x ≤ 0 := hx
  have hy' : y ≤ 0 := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x} := by
  intro x _
  show (0 : ℝ) ≤ x ^ 2
  positivity
```

第8.5节的例子涉及集合`{x | 0 ≤ x}`，而`Set.InjOn`对一个集合的说明对另一个集合并不适用。两个证明都用了同样的思路：$x^2 = y^2$给出$(x - y)(x + y) = 0$，而$x + y$只有在$x = y = 0$时才为零。
:::

::: solution exr:sfq-propext
```lean
theorem F4.or_false' (p : Prop) : (p ∨ False) = p :=
  propext ⟨fun h => h.elim id False.elim, fun h => Or.inl h⟩

theorem F4.or_false'' (p : Prop) : (p ∨ False) = p := by simp

#print axioms F4.or_false'
#print axioms F4.or_false''
```

```text
'F4.or_false'' depends on axioms: [propext]
'F4.or_false''' depends on axioms: [propext]
```

两个证明都用了`propext`：第一个直接用了它的名字，第二个是在simp集合中的引理`or_false`里用到的，该引理是一个命题的等式。
:::

::: solution exr:sfq-mod-add
第8.6节的定义先给出。

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a

def F4.Mod.add {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a + b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.add ha hb)

def F4.Mod.mul {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a * b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.mul ha hb)

example : F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
example : F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
```

`Quotient.lift₂`的假设取两组相关元素，`a₁ ≈ a₂`和`b₁ ≈ b₂`。在例子中，`Quotient.sound`需要`7 % 5 = 2 % 5`和`12 % 5 = 2 % 5`，而`rfl`同时计算两者。
:::

::: solution exr:sfq-frac-add
```lean
structure F4.Frac where
  num : ℤ
  den : ℤ
  den_ne : den ≠ 0

def F4.fracRel : Setoid F4.Frac where
  r p q := p.num * q.den = q.num * p.den
  iseqv := by
    refine ⟨fun p => rfl, fun h => h.symm, ?_⟩
    intro p q r h1 h2
    have hq := q.den_ne
    have : (p.num * r.den) * q.den = (r.num * p.den) * q.den := by
      linear_combination r.den * h1 + p.den * h2
    exact mul_right_cancel₀ hq this

def F4.Q : Type := Quotient F4.fracRel

def F4.Q.add : F4.Q → F4.Q → F4.Q :=
  Quotient.lift₂
    (fun p q => Quotient.mk F4.fracRel
      ⟨p.num * q.den + q.num * p.den, p.den * q.den, mul_ne_zero p.den_ne q.den_ne⟩)
    (by
      intro p₁ q₁ p₂ q₂ hp hq
      apply Quotient.sound
      change (p₁.num * q₁.den + q₁.num * p₁.den) * (p₂.den * q₂.den)
        = (p₂.num * q₂.den + q₂.num * p₂.den) * (p₁.den * q₁.den)
      have hp' : p₁.num * p₂.den = p₂.num * p₁.den := hp
      have hq' : q₁.num * q₂.den = q₂.num * q₁.den := hq
      linear_combination (q₁.den * q₂.den) * hp' + (p₁.den * p₂.den) * hq')
```

F1 一次改变一对，而 `Quotient.lift₂` 一次要求同时进行两处改变。`change` 行将目标表述为一组整数方程。两个假设分别乘以分母的相应乘积后相加等于该方程，且 `linear_combination` 用 `ring` 来验证这一点。
:::

::: solution exr:sfq-pigeonhole
```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 6) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ (5 : ℤ) ∣ (x : ℤ) - y := by
  have hc : (range 5).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 5 ∈ range 5 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  obtain ⟨x, hx, y, hy, hne, hxy⟩ := exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
  have h' : x % 5 = y % 5 := hxy
  exact ⟨x, hx, y, hy, hne, by omega⟩

example : ¬ ∃ x ∈ Finset.range 5, ∃ y ∈ Finset.range 5, x ≠ y ∧ x % 5 = y % 5 := by
  decide
```

这些空缺是五个余数。`omega`把余数的等式化为整除关系，因为它知道`%`和`∣`（数字）的值。在（b）中，每个小于5的数都是它自己的余数，`decide`检查了25对。
:::

::: solution exr:sfq-parity-equiv
这使用了@exr:sfq-mod-add解法中的定义。

```lean
def F4.parity : F4.Mod 2 ≃ Bool where
  toFun := Quotient.lift (fun a => decide (a % 2 = 1)) (by
    intro a b h
    have h' : a % 2 = b % 2 := h
    simp only [h'])
  invFun b := F4.Mod.mk 2 (if b then 1 else 0)
  left_inv q := by
    induction q using Quotient.ind with
    | _ a =>
      apply Quotient.sound
      show (if decide (a % 2 = 1) then (1 : ℤ) else 0) % 2 = a % 2
      rcases Int.emod_two_eq_zero_or_one a with h | h <;> simp [h]
  right_inv b := by
    cases b <;> rfl
```

对于`left_inv`，`a`类必须返回。`Quotient.sound`将其化为余数方程，而`a % 2`的两种情形完成证明。对于`right_inv`，提升运算作用于`0`和`1`的类。
:::

::: solution exr:sfq-multiset-sum
```lean
def F4.mlen : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.length) (by
    intro l₁ l₂ h
    exact List.Perm.length_eq h)

example : F4.mlen ([3, 1, 4] : Multiset ℕ) = 3 := rfl

example : ¬ ∀ l₁ l₂ : List ℕ, l₁.Perm l₂ → l₁.head? = l₂.head? := by
  intro h
  have := h [1, 2] [2, 1] (List.Perm.swap 2 1 [])
  simp at this
```

列表`[1, 2]`和`[2, 1]`给出同一个多重集，但它们的第一个元素分别是`1`和`2`。因此`Quotient.lift`无法证明，Mathlib中也没有多重集上的“第一个元素”函数。
:::

::: solution exr:sfq-funext
```lean
theorem F4.funext' {α : Type} {β : α → Type} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g := by
  let r : ((x : α) → β x) → ((x : α) → β x) → Prop := fun f g => ∀ x, f x = g x
  let app (q : Quot r) (x : α) : β x := Quot.lift (fun f => f x) (fun _ _ h => h x) q
  show app (Quot.mk r f) = app (Quot.mk r g)
  exact congrArg app (Quot.sound h)

#print axioms F4.funext'
```

```text
'F4.funext'' depends on axioms: [Quot.sound]
```

`show`这一行成立，因为`app (Quot.mk r f)`计算得到`fun x => f x`，而它就是`f`。该证明是Lean核心库中`funext`的证明，印在第8.7节中，《Lean 4中的定理证明》的商一章对此作了解释。
:::

::: solution exr:sfq-cantor
```lean
theorem F4.cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  have h1 : a ∈ f a ↔ a ∉ f a := by
    constructor
    · intro h
      rw [ha] at h
      exact h
    · intro h
      rw [ha]
      exact h
  by_cases h : a ∈ f a
  · exact (h1.1 h) h
  · exact h (h1.2 h)

#check @Function.cantor_surjective
```

```text
@Function.cantor_surjective : ∀ {α : Type u_1} (f : α → Set α), ¬Function.Surjective f
```

集合`{x | x ∉ f x}`就是F1中的集合$D$。如果`f a`是这个集合，那么`a ∈ f a`与它的否定等价，两种情况都会导出矛盾。Mathlib中的陈述与此相同，并适用于任意宇宙中的类型。
:::
