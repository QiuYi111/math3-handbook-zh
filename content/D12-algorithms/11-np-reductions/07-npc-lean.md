---
title: Lean中的复杂性
---

## Lean 中的问题与验证器 {#sec:npc-lean-link link=F4}

本节把本章与 F4 联系起来，本书其余部分不依赖本节。二进制字符串上的决策问题就是布尔列表上的谓词。该列表用这种方式定义`Problem`，并以@ex:npc-palindromes中的回文为例。由`DecidablePred`实例可以让`decide`计算答案，这样 Lean 就能求值。

```lean
def Problem := List Bool → Prop

def Palindrome : Problem := fun w => w = w.reverse

instance : DecidablePred Palindrome := fun w => inferInstanceAs (Decidable (w = w.reverse))

#eval decide (Palindrome [true, false, false, true])
-- true
#eval ((List.range 16).filter fun n =>
    decide (Palindrome ((Nat.toDigits 2 n).map (· == '1')))).length
-- 7
```

第二次求值把$0, \dots, 15$写成二进制，并数出其中的回文：0、1、11、101、111、1001 和 1111。

下一个列表用`SimpleGraph.fromRel`在5个顶点上构造一个图，使关系对称并去掉自环。两个顶点之和为奇数时相邻，0和2也相邻。函数`verifyClique`是该图的@alg:npc-verify-clique：它检查长度、各项是否互不相同，以及所有顶点对是否都相邻。

```lean
def G : SimpleGraph (Fin 5) :=
  SimpleGraph.fromRel fun i j => (i.val + j.val) % 2 = 1 ∨ (i.val = 0 ∧ j.val = 2)

instance : DecidableRel G.Adj := fun i j =>
  decidable_of_iff _ (SimpleGraph.fromRel_adj _ i j).symm

def verifyClique (k : ℕ) (c : List (Fin 5)) : Bool :=
  c.length == k && c.Nodup && c.all fun u => c.all fun v => u == v || decide (G.Adj u v)

#eval verifyClique 3 [0, 1, 2]
-- true
#eval verifyClique 3 [0, 1, 3]
-- false

theorem verifyClique_sound (k : ℕ) (c : List (Fin 5)) (h : verifyClique k c = true) :
    G.IsNClique k c.toFinset := by
  simp only [verifyClique, Bool.and_eq_true, beq_iff_eq, decide_eq_true_eq, List.all_eq_true,
    Bool.or_eq_true] at h
  obtain ⟨⟨hk, hd⟩, ha⟩ := h
  refine ⟨fun u hu v hv huv => ?_, by rw [List.toFinset_card_of_nodup hd, hk]⟩
  rcases ha u (by simpa using hu) v (by simpa using hv) with h | h
  · exact absurd h huv
  · exact h

example : ¬ ∃ s : Finset (Fin 5), G.IsNClique 4 s := by decide
```

定理`verifyClique_sound`证明验证器绝不会接受错误的证书：如果它返回`true`，那么这些项就按 Mathlib 的`SimpleGraph.IsNClique`构成$k$个顶点的团。最后一行用`decide`检查所有 32 个顶点子集，并证明该图中没有4个顶点的团。这就是@thm:npc-np-in-exp中对所有证书的搜索，由内核完成。

## Mathlib 中的多项式时间与归约

Mathlib 中有多种形式的图灵机。`Turing.TM0.Machine`是一台接近@def:npc-turing-machine的单带机，`Turing.TM2ComputableInPolyTime`说明：具有多个栈的机器可以在编码输入长度的多项式界限内计算一个函数。用有限字母表上的字符串对类型进行编码是`Computability.Encoding`，旧称`Computability.FinEncoding`。P、NP 两类以及多项式时间归约尚未收入 Mathlib。该列表在`TM2ComputableInPolyTime`的基础上定义了@def:npc-reduction的归约，并证明每个问题都可归约到自身。

```lean
def PolyReducible (A B : Problem) : Prop :=
  ∃ f : List Bool → List Bool,
    Nonempty (Turing.TM2ComputableInPolyTime (fun w : List Bool => w) (fun w => w) f) ∧
    ∀ w, A w ↔ B (f w)

theorem PolyReducible.refl (A : Problem) : PolyReducible A A :=
  ⟨id, ⟨Turing.idComputableInPolyTime _⟩, fun _ => Iff.rfl⟩

example {p q r : ℕ → Prop} (h₁ : ManyOneReducible p q) (h₂ : ManyOneReducible q r) :
    ManyOneReducible p r :=
  h₁.trans h₂
```

`PolyReducible.refl`的证明用到`Turing.idComputableInPolyTime`，即 Mathlib 中用于恒等映射的机器。@thm:npc-reduction-transitive的证明需要组合两台机器，这要费更多功夫。Mathlib 在可计算性理论的多一归约中有这样的组合功能，多一归约允许任意可计算函数：`ManyOneReducible.trans`可以组合它们，如最后一个例子所示。

@sec:npc-reductions中的图论事实在 Mathlib 中。`SimpleGraph.isClique_compl`是@prop:npc-independent-clique对顶点集的表述，而`SimpleGraph.Walk.IsHamiltonianCycle`是@def:hamiltonian-cycle的哈密顿回路，以闭合路径的形式给出。

```lean
example {V : Type} (H : SimpleGraph V) (s : Set V) : Hᶜ.IsClique s ↔ H.IsIndepSet s :=
  SimpleGraph.isClique_compl H

example {V : Type} [DecidableEq V] (H : SimpleGraph V) (a : V) (p : H.Walk a a) :
    p.IsHamiltonianCycle → p.IsCycle :=
  fun h => h.isCycle
```

有了这些，用 Lean 证明一个问题属于 NP，就需要给出验证器、相应的机器以及步数的界限。这些机器会让证明变得很长，而 Mathlib 目前还没有它们。
