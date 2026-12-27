---
title: Lean 中的基数
---

本节展示 Lean 和 Mathlib 如何表述本章的结果。和@sec:functions-in-lean一样，不运行 Lean 也能阅读，正文会解释每一行。所有代码都用 Lean 4 和 Mathlib 检验过。

## 双射作为数据

Mathlib 把两个类型`α`与`β`之间的双射写成一个等价，类型为`α ≃ β`。等价包含四样东西：从`α`到`β`的函数`toFun`，返回的函数`invFun`，以及证明这两个函数互为逆的`left_inv`和`right_inv`。在实际使用中，@thm:bijective-iff-inverse的这种形式最有用：要证明两个集合等势，给出一个函数和它的逆，再检验两个等式。

下面是@ex:card-even-numbers中的双射。在 Lean 中，偶数构成子类型`{n : ℕ // Even n}`，其元素是一对数：一个数，和它是偶数的证明。

```lean
def evenEquiv : ℕ ≃ {n : ℕ // Even n} where
  toFun n := ⟨2 * n, even_two_mul n⟩
  invFun m := m.1 / 2
  left_inv n := by
    show 2 * n / 2 = n
    omega
  right_inv m := by
    obtain ⟨k, hk⟩ := m.2
    ext
    show 2 * (m.1 / 2) = m.1
    omega

#eval (evenEquiv 7).1                    -- 14
#eval evenEquiv.symm ⟨10, by decide⟩     -- 5
```

函数`toFun`把`n`映成一对：`2 * n`和 Mathlib 中证明$2n$是偶数的`even_two_mul n`。逆函数`invFun`取出对`m`中的数`m.1`，除以 2。证明`left_inv`断言$2n / 2 = n$，@sec:functions-in-lean的 tactic`omega`证明了它，因为它知道自然数除以 2 的运算。证明`right_inv`必须说明，把偶数$m$除以 2 再乘以 2，会得回$m$。第`obtain ⟨k, hk⟩ := m.2`行把$m$是偶数的证明拆成$k$，其中包含`hk : m.1 = k + k`。第`ext`行把数对的等式化为数的等式，`omega`再用`hk`完成证明。名称`evenEquiv.symm`是反向的等价。

Mathlib 有许多现成的等价。例如，`Equiv.intEquivNat : ℤ ≃ ℕ`是整数与自然数之间的双射，如@ex:card-integers所示。

## 鸽巢原理

对于有限类型，Mathlib 给出元素的个数 `Fintype.card α`，而 `Fin n` 是具有 $n$ 个元素的类型 $\{0, 1, \dots, n - 1\}$。鸽巢原理（@cor:card-pigeonhole）是引理 `Fintype.exists_ne_map_eq_of_card_lt`：

```lean
example (f : Fin 5 → Fin 4) : ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```

这个引理需要假设`Fintype.card (Fin 4) < Fintype.card (Fin 5)`。策略`simp`利用引理`Fintype.card_fin`把两边化为 4 和 5，并验证$4 < 5$。

## 可数集合

Mathlib 中的`Countable α`说明存在从`α`到`ℕ`的单射函数，这是@prop:countable-iff-injection的第 2 种写法。对于集合`s : Set α`，该命题为`s.Countable`。Mathlib 知道许多类型可数，Lean 也能自己找到$\mathbb{Q}$可数的证明（@thm:rationals-countable）：

```lean
example : Countable ℚ := inferInstance

example : Countable (ℕ × ℕ) := by
  rw [countable_iff_exists_injective]
  exact ⟨Nat.pairEquiv, Nat.pairEquiv.injective⟩

example {α : Type} (A B : Set α) (hA : A.Countable) (hB : B.Countable) :
    (A ∪ B).Countable :=
  hA.union hB
```

单词`inferInstance`要求Lean在它已知的关于类型的事实列表中查找该事实。第二个证明遵循@prop:card-pairing：`countable_iff_exists_injective`将目标转化为“存在一个到`ℕ`的单射函数”，而配对`Nat.pairEquiv : ℕ × ℕ ≃ ℕ`提供了这样的函数。第三个证明是@prop:card-union-two，借助引理`Set.Countable.union`。

Mathlib 的配对`Nat.pair`不是@sec:countable-sets中的坎托配对。它按正方形层填满网格，而不是沿对角线：`Nat.pair 3 4`是 19，`Nat.unpair 100`是`(0, 10)`。两者都是双射，引理`Nat.unpair_pair`说明`Nat.unpair`是`Nat.pair`的逆。

## 对角线论证与康托尔定理

由 0 和 1 组成的序列是一个函数`ℕ → Bool`，其中`false`和`true`分别表示 0 和 1；这样的序列组成的列表是一个函数`f : ℕ → ℕ → Bool`。下面是@thm:cantor-diagonal：

```lean
theorem diagonal (f : ℕ → ℕ → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨k, hk⟩ := hf (fun n => !f n n)
  have h := congrFun hk k
  simp at h
```

证明与正文中的证明相同。要证明一个否定，`intro hf`假设`f`是满射，目标变为`False`。序列`fun n => !f n n`是$d$：符号`!`交换`true`和`false`，所以它的第$n$项是翻转后的对角元素$f(n)_n$。由于`f`是满射，`obtain`给出一个`k`，满足`hk : f k = fun n => !f n n`。把两边都作用于`k`，引理`congrFun`给出`h : f k k = !f k k`。任何布尔值都不等于它翻转后的值，而`simp`找到了这个矛盾。

康托尔定理（@thm:cantor-power-set）在 Mathlib 中就是`Function.cantor_surjective`。下面像正文一样，逐种情况手动证明：

```lean
theorem cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  by_cases h : a ∈ f a
  · have h' : a ∉ f a := by
      rw [ha] at h
      exact h
    exact h' h
  · have h' : a ∈ f a := by
      rw [ha]
      exact h
    exact h h'
```

逐行阅读。

- `obtain ⟨a, ha⟩ := hf {x | x ∉ f x}`给出一个元素$a$，满足`ha : f a = {x | x ∉ f x}`，即$f(a) = D$。
- `by_cases h : a ∈ f a`把证明分为正文中的两种情况。每种情况都以一个点开始。
- 在第一种情况下，`rw [ha] at h`把`h : a ∈ f a`改写为`a ∈ {x | x ∉ f x}`，即$a \notin f(a)$。于是我们同时有$a \in f(a)$和$a \notin f(a)$，`exact h' h`对原命题取反，从而证明`False`。
- 在第二种情况下，`h`表示$a \notin f(a)$。然后`rw [ha]`把目标`a ∈ f a`改写为`a ∈ {x | x ∉ f x}`，即`h`。我们再次得到一个命题及其否定。

用 Mathlib 的引理，证明只需一行，它结合可数集的列表形式，给出了 $\mathcal{P}(\mathbb{N})$ 的不可数性（@cor:card-power-nat-uncountable）：

```lean
example {α : Type} (f : α → Set α) : ¬ Function.Surjective f :=
  Function.cantor_surjective f

example : ¬ Countable (Set ℕ) := by
  intro h
  obtain ⟨f, hf⟩ := (countable_iff_exists_surjective).mp h
  exact Function.cantor_surjective f hf
```

## 施罗德-伯恩斯坦定理

Mathlib 证明@thm:schroeder-bernstein，对应`Function.Embedding.schroeder_bernstein`：

```lean
example {α β : Type} (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg
```

Mathlib 的证明把集合$C$看作集合上某个映射的不动点，而不是集合$C_n$的并集。这个集合和双射与原文相同：在$C$上用$f$，在其余部分上用$g$的逆。Mathlib 还用类型`Cardinal`表示@sec:continuum-choice的基数。在那里，康托尔定理是`Cardinal.cantor`，它说明对每个基数$\kappa$，都有$\kappa < 2^\kappa$。

::: check chk:card-lean
1. 在`evenEquiv`中，`evenEquiv.symm ⟨10, by decide⟩`的值是多少？定义的哪一行计算了它？
2. 在证明`diagonal`中，序列`fun n => !f n n`的第`n`项，按照文本的记号是什么？
3. 在证明`cantor`中，完成`intro hf`后仍需证明什么目标？
:::
